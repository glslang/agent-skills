# disarm decoder coverage

Read this before trusting a decode of floating point, SIMD, a recent Arm extension, or any immediate that is signed.

These results were measured on the build compiled December 17, 2026 (help banner `BER4-a`). Each word was decoded alone and compared with `llvm-objdump --mattr=+all` from Apple clang 21. `disarm -h` prints the compile date. Measure again when it changes.

## Read the placeholders

- `<CLASS> (Not yet)`, for example `DPI (Not yet)`, `L/S (Not yet)`, `SIMD (Not yet)` or `UNKNOWN? (Not yet)`, is an instruction the build recognizes but does not decode. It is not data. Linear disassembly continues past it.
- `DCD 0x...` is a word the build cannot classify. Some Apple-specific instructions still print this way.
- `disarm opcodes` lists the mnemonics the build knows. `disarm msrs` lists the system registers it names.

## Decoded correctly

| Feature | Instructions checked |
|---|---|
| FEAT_CSSC | `CTZ`, `CNT`, `ABS`; `SMAX`/`SMIN`/`UMAX`/`UMIN` in register and immediate form, 32- and 64-bit. Signed immediates are wrong: see below |
| FEAT_CPA | `ADDPT`, `SUBPT`, `MADDPT` |
| FEAT_PAuth_LR | `PACIASPPC`, `PACIBSPPC`, `PACNBIASPPC`, `AUTIASPPC`, `AUTIBSPPC`, `RETAASPPC`, `RETABSPPC`, `RETAASPPCR`, `RETABSPPCR` |
| FEAT_SYSREG128 | `MRRS` only (`MSRR` is not decoded) |
| Others from the changelog | `TENTER`, `TCHANGEB`; `MRS` of `TINDEX_EL0` and `TPIDR2_EL0` |
| Older features | `PACIBSP`, `RETAB`, `BRAA`, `BTI`, `BC.cond`, `IRG`, `STG`, `LDAPR`, `CLRBHB`, `LDADDAL`; of FEAT_LSE's `CAS` family, `CASB`, `CASAB`, `CASALB`, `CASH`, `CASAH`, `CASALH` and the 32-bit `CASA` and `CASL` |
| Logical (bitmask) immediates | five `AND`/`ORR`/`EOR`/`ANDS` patterns, with elements of 2, 16, 32 and 64 bits. The December 2 build's help warned that `decodeBitMasks` was incomplete; this build's help no longer does |
| Apple | `GENTER`, which llvm does not decode |

## Decoded wrongly: always cross-check

| Word | llvm | disarm | Problem |
|---|---|---|---|
| `0x91c3fc20` | `smax x0, x1, #-0x1` | `SMAX X0, X1, #255` | `SMAX`/`SMIN` immediates are signed, but disarm prints them unsigned. `UMAX`/`UMIN` are correct |
| `0x1e6e1000` | `fmov d0, #1.0` | `FMOV D0, #3.750000` | Every `FMOV` immediate tested printed the wrong value (6 of 6, single and double precision) |
| `0xc8e07c41` | `casa x0, x1, [x2]` | `CASA W0, W1, [X2]` | 64-bit `CASA` and `CASL` print 32-bit registers. An iOS kernelcache had about 5,800 of them |
| `0x88a2fe9f` | `casl w2, wzr, [x20]` | `CASL W2, W31, [X20]` | Register 31 prints as `W31`, not `WZR` |
| `0xd6ff03e0` | `texit` | `BLR X31` | Decoded as a different instruction |
| `0xf8e00041` | `ldaddal x0, x1, [x2]` | `LDADDAL X0, X1, X2` | The address operand's brackets are missing |
| `0xd503251f` | `chkfeat x16` | `HINT #0x28` | The alias is not applied. The hint number is correct |
| `0xd503477f` | `smstart` | `MSR ?, #7` | The SME alias is not applied |

## Not decoded

- Six of FEAT_LSE's 16 `CAS` forms: `CAS` and `CASAL` (32- and 64-bit), `CASLB` and `CASLH`. An iOS kernelcache had about 550 of them.
- FEAT_SYSREG128 `MSRR` and `SYSP`. Both print `MSRR (Not yet)`, although the changelog lists `MSRR`.
- `TCHANGEF` (`UNKNOWN? (Not yet)`), `PACM`, `GCSPUSHM`, `WFET`.
- FEAT_MOPS (`CPYFP`, `SETP`), FEAT_LSE128 (`LDCLRP`, `SWPP`), FEAT_RCPC3 (`LDIAPP`, `STILP`), FEAT_THE (`RCWCAS`) and FEAT_LS64 (`LD64B`).
- Floating point and Advanced SIMD in general: `FADD`, `FMADD`, `FCVTZS`, vector `SMAX` and `ADDV` all print `SIMD (Not yet)`. The help's known-issues list says FP/SIMD is still in progress.

Each failure above except the `SMAX`/`SMIN` sign was the same in the December 2, 2026 build. The sign bug arrived with this build, because the December 2 build did not decode those instructions at all.

## Cross-check a word with llvm

Xcode's `llvm-objdump` rejects `-b binary`, so wrap the word in an object first:

```bash
printf '.text\n.inst 0x91c3fc20\n' > w.s
xcrun clang -c -target arm64-apple-macos w.s -o w.o
xcrun llvm-objdump -d --mattr=+all w.o
```

Apple clang 21's assembler does not accept the PAuth_LR extension, but its disassembler decodes those instructions. Write their words with `.inst`.
