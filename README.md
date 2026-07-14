# Bochs TPM2 Simulator Wrapper

Bochs hypervisor with TPM 2.0 support via Microsoft's reference implementation and TSS.MSR.

## Structure
- `ms-tpm-20-ref/` – TPM 2.0 reference implementation (Microsoft)
- `tss.msr/` – TSS.MSR library (Microsoft)
- `bochs_tpm2_wrapper/` – Wrapper Dll that connects bochs to simulator

## Building
See [BUILD.md](BUILD.md)

## License
See [LICENSES/](LICENSES/)