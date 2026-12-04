# Makefile for kernel module
KERNEL_VERSION ?= $(shell uname -r)
KERNEL_PATH ?= /lib/modules/$(KERNEL_VERSION)/build

obj-m = m2sdr.o
m2sdr-objs = main.o liteuart.o

# Kernel API feature detection (evaluated by Kbuild, where $(srctree) is the kernel tree). Probing the
# headers rather than LINUX_VERSION_CODE also covers distribution kernels with backports.
# - ktime_get_snapshot() was replaced by ktime_get_snapshot_id(clockid, ...) (mainline 7.3, also
#   backported to RHEL/CentOS 10).
# - struct system_device_crosststamp gained the clock_id requested by the PTP core (mainline 7.3).
ifneq ($(srctree),)
M2SDR_TIMEKEEPING_H := $(srctree)/include/linux/timekeeping.h
ifneq ($(shell grep -s ktime_get_snapshot_id $(M2SDR_TIMEKEEPING_H)),)
ccflags-y += -DM2SDR_HAVE_KTIME_GET_SNAPSHOT_ID
endif
ifneq ($(shell grep -sE 'clockid_t[[:space:]]+clock_id;' $(M2SDR_TIMEKEEPING_H)),)
ccflags-y += -DM2SDR_HAVE_CROSSTSTAMP_CLOCK_ID
endif
endif

# Default target
all: m2sdr.ko

# Build the module
m2sdr.ko: main.c liteuart.c litepcie.h config.h csr.h soc.h litex.h
	make -C $(KERNEL_PATH) M=$(shell pwd) modules

# Install the module to the kernel directory, enable auto-load on boot, and install udev rule to set
# device permissions.
install:
	make -C $(KERNEL_PATH) M=$(shell pwd) modules_install
	@echo m2sdr | sudo tee /etc/modules-load.d/m2sdr.conf
	sudo depmod -a
	@echo 'KERNEL=="m2sdr*", MODE="0666"' | sudo tee /etc/udev/rules.d/99-m2sdr.rules
	sudo udevadm control --reload-rules && sudo udevadm trigger

# Uninstall the module and remove configuration files
uninstall:
	sudo rmmod m2sdr || true
	sudo rm -f /lib/modules/$(KERNEL_VERSION)/updates/m2sdr.ko
	sudo rm -f /etc/modules-load.d/m2sdr.conf
	sudo rm -f /etc/udev/rules.d/99-m2sdr.rules
	sudo depmod

# Clean up build artifacts
clean:
	make -C $(KERNEL_PATH) M=$(shell pwd) clean
	rm -f *~

.PHONY: all clean install uninstall
