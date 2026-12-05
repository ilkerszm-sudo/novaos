# NovaOS build system.  `make` -> kernel.elf, `make iso`, `make run`
ARCH_PREFIX ?= x86_64-elf-
CC   := $(ARCH_PREFIX)gcc
LD   := $(ARCH_PREFIX)ld
NASM := nasm
LIMINE_REPO ?= https://github.com/limine-bootloader/limine.git
LIMINE_BRANCH ?= v8.x-binary

CFLAGS := -std=gnu11 -O2 -g -Wall -Wextra -Wno-unused-parameter \
          -ffreestanding -fno-stack-protector -fno-pic -fno-pie \
          -fno-tree-loop-distribute-patterns \
          -mcmodel=kernel -mno-red-zone -mno-sse -mno-sse2 -mno-mmx -mno-80387 \
          -Ikernel/include
LDFLAGS := -nostdlib -static -z max-page-size=0x1000 -T linker.ld

C_SRCS   := $(wildcard kernel/src/*.c)
ASM_SRCS := $(wildcard kernel/src/*.asm)
OBJS := $(patsubst kernel/src/%.c,build/%.o,$(C_SRCS)) \
        $(patsubst kernel/src/%.asm,build/%.asm.o,$(ASM_SRCS))

.PHONY: all iso run run-uefi clean distclean
all: kernel.elf

kernel.elf: $(OBJS) linker.ld
	$(LD) $(LDFLAGS) $(OBJS) -o $@

build/%.o: kernel/src/%.c kernel/include/limine.h
	@mkdir -p build
	$(CC) $(CFLAGS) -c $< -o $@

build/%.asm.o: kernel/src/%.asm
	@mkdir -p build
	$(NASM) -f elf64 -g -F dwarf $< -o $@

# --- Limine: fetch binaries + header, build the `limine` host tool ---
limine/limine:
	git clone $(LIMINE_REPO) --branch=$(LIMINE_BRANCH) --depth=1 limine
	$(MAKE) -C limine

kernel/include/limine.h: limine/limine
	cp limine/limine.h $@

iso: novaos.iso
novaos.iso: kernel.elf limine.conf limine/limine
	rm -rf iso_root && mkdir -p iso_root/boot/limine iso_root/EFI/BOOT
	cp kernel.elf iso_root/boot/
	cp limine.conf limine/limine-bios.sys limine/limine-bios-cd.bin \
	   limine/limine-uefi-cd.bin iso_root/boot/limine/
	cp limine/BOOTX64.EFI iso_root/EFI/BOOT/
	xorriso -as mkisofs -R -r -J -b boot/limine/limine-bios-cd.bin \
	  -no-emul-boot -boot-load-size 4 -boot-info-table -hfsplus \
	  -apm-block-size 2048 --efi-boot boot/limine/limine-uefi-cd.bin \
	  -efi-boot-part --efi-boot-image --protective-msdos-label \
	  iso_root -o $@
	./limine/limine bios-install $@

QEMU_FLAGS := -M q35 -m 256M -cdrom novaos.iso -serial stdio -no-reboot -no-shutdown
run: novaos.iso
	qemu-system-x86_64 $(QEMU_FLAGS)
# UEFI boot needs OVMF (path varies by distro)
run-uefi: novaos.iso
	qemu-system-x86_64 $(QEMU_FLAGS) -bios /usr/share/OVMF/OVMF_CODE.fd

clean:
	rm -rf build iso_root kernel.elf novaos.iso
distclean: clean
	rm -rf limine kernel/include/limine.h
