# Xiaomi alioth Kernel for LineageOS 24

This project builds the Linux 4.19.325 kernel for Xiaomi alioth (SM8250) for
use with LineageOS 24 ([`lineage-24.0`](https://github.com/dchristl/android_kernel_xiaomi_sm8250/tree/lineage-24.0)).

## KernelSU Next

The project evaluates two KernelSU Next integration methods as separate
kernel builds:

- **[Kprobes branch](https://github.com/dchristl/android_kernel_xiaomi_sm8250/tree/kprobe_kernelsu):**
  an experimental variant using KernelSU Next's tracepoint/kretprobe hooks.
- **[Manual hooks branch](https://github.com/dchristl/android_kernel_xiaomi_sm8250/tree/manually_kernelsu):**
  a separate integration with hooks added directly to the kernel at the
  required syscall paths.

The kprobes variant enables `CONFIG_KSU`, `CONFIG_KPROBES`,
`CONFIG_KPROBE_EVENTS`, and `CONFIG_KSU_KPROBES_HOOK`; manual hook mode is
disabled. The KernelSU Next source is pinned to
[`v3.4.0-legacy-21-g0b17f242`](https://github.com/KernelSU-Next/KernelSU-Next/tree/0b17f242).
The manual-hook integration has been build-verified in the alioth `boot.img`.

The [non-GKI integration guide](https://kernelsu-next.github.io/webpage/pages/how-to-integrate-for-non-gki.html)
lists kprobe and manual integration as options and suggests manual integration
if kprobes do not work or the kernel is older than 4.14. Separately, the pinned
source's `kernel/Kconfig`, under `KSU_KPROBES_HOOK`, warns: "This should not
be used on kernel below 5.10." This warning is specific to KernelSU Next's
tracepoint/kretprobe hook mode; it is not a statement that Linux kprobes
themselves are unavailable on 4.19. Because the guide and this Kconfig warning
differ in scope, the kprobe build should be treated as experimental on this
4.19 kernel until verified on-device.

The two hook methods are alternatives and should not be enabled together.
Successful image creation verifies build integration only; runtime behavior
must still be tested on the device.
