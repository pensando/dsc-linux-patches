This directory is a continuation of patches from patches-2026-11; applying
to a v6.12.92 kernel tree, to support the AMD Pensando Elba, Giglio and
Salina ASIC based cards.

## Commits
**0001-arm64-dts-amd-salina-xen-align-domU1-static-mem-with-linux.patch**<br>
```
arm64: dts: amd: salina-xen: align domU1 static-mem with linux
```
**0002-soc-pensando-add-secure_mode-support-to-bsm-and-salina-edac.patch**<br>
```
soc: pensando: add secure_mode support to bsm and salina edac

In secure_mode, ATF enables PRP security and the kernel can no longer
access secure registers directly; reads return a decode-error SError
that is ignored, leaving the drivers with bogus values. Port the
secure_mode detection from pensando-5.10 (#535) and use it in the BSM
and Salina EDAC drivers.

pen_secure: add pen_secure_mode_enabled(), which reads the
/secure_mode "enable" property that U-Boot adds to the device tree.
A missing node or property means non-secure. The header lives in
include/linux/soc/pensando/ so drivers outside drivers/soc/pensando
can use it, and the symbol is exported for modules.

bsm: in secure mode, read and write the BSM register through BL31
(PENFW_OP_GET_BSM_STATE / PENFW_OP_SET_BSM_STATE) instead of MMIO,
selecting the N1 or A35 BSM by physical address. Only ioremap the
register in non-secure mode. Skip an instance whose state cannot be
read instead of registering it with a bogus value. Requires BL31
support for GET_BSM_STATE returning the value in x1 with the BSM
selector in x2.

salina_edac: in non-secure mode, map the memory controller registers
and access them directly; keep the BL31 SMC path for secure mode.

Move PENFW_CALL_FID and PENFW_DICE_CALL_FID to penfw.h so cap_bsm.c
can issue the BSM SMCs directly.
```
**0003-soc-pensando-penfw-add-reset-cause-SMC-ops.patch**<br>
```
soc: pensando: penfw: add reset cause SMC ops

Add PENFW_OP_GET_RESET_CAUSE and PENFW_OP_SET_RESET_CAUSE and forward
them to BL31 from penfw_smc(), so they can be issued through the penfw
ioctl.
```
**0004-soc-pensando-cap_rstcause-Add-secure_mode-support-for-salina-reset-reason.patch**<br>
```
soc: pensando: cap_rstcause: Add secure_mode support for salina reset reason

The reset reason registers are secure. In secure_mode, access them
through BL31 SMC (PENFW_OP_GET_RESET_CAUSE / PENFW_OP_SET_RESET_CAUSE)
instead of the syscon regmap.
```
