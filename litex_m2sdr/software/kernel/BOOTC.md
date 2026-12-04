# Shipping the m2sdr Kernel Module in a bootc Image

bootc images are immutable at runtime: you can't run `make install` on the target. Build the
module at image build time and copy it into the image instead. `Containerfile` in this directory
does the build and produces a small `scratch` image (a "kmod layer") that holds only the files to
copy:

```
/usr/lib/modules/<kver>/extra/m2sdr.ko     the module, built for <kver>
/usr/lib/modules-load.d/m2sdr.conf         loads m2sdr at boot
/usr/lib/udev/rules.d/99-m2sdr.rules       /dev/m2sdr* readable/writable by all users (0666)
```

Everything is under `/usr`, which bootc manages, so the module and its config are updated and
rolled back with the image.

## 1. Build the kmod layer

From `litex_m2sdr/software/kernel/`:

```sh
# Fedora 45 (default base)
podman build -t m2sdr-kmod:45 .

# Fedora 44
podman build -t m2sdr-kmod:44 --build-arg BASE_IMAGE=quay.io/fedora/fedora-bootc:44 .

# Your own bootc base (recommended: guarantees the same kernel, see below)
podman build -t m2sdr-kmod:my-os --build-arg BASE_IMAGE=registry.example.com/my-os-base:latest .
```

The build stage:

1. starts from `BASE_IMAGE` and reads its kernel version from `/usr/lib/modules`;
2. installs `gcc`, `make` and the `kernel-devel` that matches that kernel exactly. If the Fedora
   repositories have already moved to a newer kernel, it downloads the matching RPM from Koji;
3. builds `m2sdr.ko` and prints its `modinfo` (check `vermagic` in the build log);
4. copies the result into an empty `scratch` image (about 1 MB).

To share it with other builders or CI, push it to a registry:

```sh
podman push m2sdr-kmod:45 registry.example.com/m2sdr-kmod:45
```

## 2. Use it in your bootc image

```dockerfile
FROM quay.io/fedora/fedora-bootc:45

COPY --from=m2sdr-kmod:45 / /
RUN [ "$(ls /usr/lib/modules | wc -l)" -eq 1 ] || \
    { echo "m2sdr-kmod was built for another kernel:"; ls /usr/lib/modules; exit 1; }
RUN depmod -a "$(ls /usr/lib/modules)" && \
    modinfo -k "$(ls /usr/lib/modules)" m2sdr && \
    bootc container lint
```

- `COPY --from=<image> / /` merges the layer's `/usr` tree into your image. It works with a local
  tag or a registry reference (`registry.example.com/m2sdr-kmod:45`).
- the first `RUN` stops the build if the layer was built for another kernel (see section 3).
- `depmod` regenerates `modules.dep` so `modprobe m2sdr` and `modules-load.d` can find the module.
- `modinfo -k` fails the build if the module is missing or `depmod` didn't index it.

### Module options

To change the DMA ring geometry (see the Usage section of `README.md`), add a `modprobe.d` file in
your image:

```dockerfile
RUN echo "options m2sdr dma_buffer_size=8192,512 dma_buffer_per_irq=8,1" \
      > /usr/lib/modprobe.d/m2sdr.conf
```

### Restricting device access

The bundled udev rule gives every user access to `/dev/m2sdr*`. To restrict it, override it in
your image with a file of the same name in `/etc/udev/rules.d/`:

```dockerfile
RUN echo 'KERNEL=="m2sdr*", GROUP="sdr", MODE="0660"' > /etc/udev/rules.d/99-m2sdr.rules
```

(The `sdr` group must exist in the image, for example via `sysusers.d`.)

## 3. Keep the kernels in sync

A kernel module only loads into the exact kernel it was built for (`vermagic`). The layer and
your image must therefore come from bases with the **same kernel**:

- build the layer with `BASE_IMAGE` set to the base of your bootc image, pinned to the same tag or
  digest;
- rebuild the layer whenever that base changes kernel. A plain `:45` tag moves with every kernel
  update.

A pinned pair looks like this:

```sh
BASE=quay.io/fedora/fedora-bootc@sha256:<digest>
podman build -t m2sdr-kmod:pinned --build-arg BASE_IMAGE=$BASE litex_m2sdr/software/kernel
podman build -t my-os --build-arg BASE=$BASE .     # FROM ${BASE} + COPY --from=m2sdr-kmod:pinned
```

On a mismatch, `/usr/lib/modules` ends up with two directories: your image's kernel, and the one
the layer brought. Catch it at build time, before `depmod`:

```dockerfile
COPY --from=m2sdr-kmod:45 / /
RUN [ "$(ls /usr/lib/modules | wc -l)" -eq 1 ] || \
    { echo "m2sdr-kmod was built for another kernel:"; ls /usr/lib/modules; exit 1; }
```

## 4. Check it on the target

After `bootc switch`/`bootc upgrade` and a reboot:

```sh
lsmod | grep m2sdr                 # loaded by modules-load.d
ls -l /dev/m2sdr*                  # one node per DMA channel, mode from the udev rule
dmesg | grep -i m2sdr              # probe messages
```

## Secure Boot

The module isn't signed. With Secure Boot enabled the kernel refuses to load it
(`Key was rejected by service`). Either disable Secure Boot, or sign the module with a key you
enroll as a MOK (`mokutil --import`). To sign it in the build stage, run the kernel's `sign-file`
after `make`, with the key passed as a build secret so it never ends up in a layer:

```sh
/usr/src/kernels/${KVER}/scripts/sign-file sha256 /run/secrets/mok.key /run/secrets/mok.der /src/m2sdr.ko
```

## Supported kernels

The Makefile probes the kernel headers for API changes, not the version number, so distribution
backports are handled. Tested with this Containerfile:

| Base image                      | Kernel                | Result                                    |
|---------------------------------|-----------------------|-------------------------------------------|
| `fedora-bootc:45`               | 7.3.6-300.fc45        | OK                                        |
| `fedora-bootc:44`               | 7.3.6-200.fc44        | OK                                        |
| `fedora-bootc:43`               | 7.3.6-100.fc43        | OK                                        |
| `centos-bootc:stream10`         | 6.12.0-284.el10       | Fails: `from_timer` missing (`liteuart.c`) |
