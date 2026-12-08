# OpenFOAM v2406 build change log

Date: 2026-11-25

## Target and baseline

- Local installation: `/usr/lib/openfoam/openfoam2406`.
- OpenFOAM version: `v2406`, build `_1653fa08-20260127` (patch `260127`).
- Configuration: `linux64GccDPInt32Opt`, double precision, 32-bit labels.
- Toolchain: GCC/G++ 15.2.0 and CMake 3.25.0, using C++14.
- The original library and both utilities compiled successfully in Release mode.
  No OpenFOAM C++ API changes were needed for those targets.
- A fresh Debug configuration failed because `tests/Catch2` is an
  uninitialized submodule. Catch2 v3.7.1 is already installed on this machine.

## Changes

1. **`CMakeLists.txt`: configure after compiler detection.** Move
   `GNUInstallDirs` and the GNU compiler version check after `project()` so
   compiler and architecture information is available. This removes the
   install-directory warning and makes the compiler check effective.
2. **`CMakeLists.txt`: clarify environment setup.** The missing-environment
   error now tells users to source OpenFOAM's `etc/bashrc`.
3. **`CMakeLists.txt`: tolerate missing Git tags quietly.** Suppress the
   expected `git describe` error in an untagged checkout; retain the existing
   `0.0` version fallback.
4. **`CMakeLists.txt`: provide `WM_ARCH_OPTION`.** v2406 does not export this
   variable locally. Derive it from the compiler's pointer size when absent,
   rather than passing an empty preprocessor definition. Preserve an explicitly
   exported value.
5. **`CMakeLists.txt`: add `BUILD_TESTING`.** Tests default to off for Release
   and on otherwise, matching previous behavior on a fresh configuration.
   Users can explicitly enable or disable them independently of build type;
   the option persists in the CMake cache.
6. **`tests/CMakeLists.txt`: resolve Catch2 before test targets.** Use the
   initialized submodule if available, otherwise find an installed Catch2 v3
   package. Report actionable setup instructions if neither is available.
7. **`tests/src/main.C`: fix OpenFOAM argument storage.** Replace the
   single-pointer heap allocation and unterminated executable name with a
   null-terminated name and a stack array large enough for MPI arguments and
   the terminating null pointer. This removes an out-of-bounds write during
   parallel test startup and the leaked allocation.
8. **`Allwmake`: preserve CMake argument boundaries.** Quote the forwarded
   argument array so values containing spaces remain intact.
9. **`README.md`: document the verified v2406 target and build commands.**
   Explain environment setup, installation locations, Catch2 setup, the cached
   `BUILD_TESTING` option, and the force flag needed on a modified `master`
   checkout. Link this change log.
10. **`OPENFOAM2406_CHANGES.md`: add this root-level change log.** Record
    every source/build/documentation change, the local target, validation,
    and installed artifacts.

## Validation

All checks below completed successfully against the local v2406 installation.

| Check | Result |
| --- | --- |
| Release build with `BUILD_TESTING=ON` | Built `libWENOEXT.so`, both utilities, `WENO_TEST`, the performance executable, and test support libraries. |
| Fresh Debug configuration with `BUILD_TESTING=ON` | Configured successfully using installed Catch2 v3.7.1; the Debug binaries were not built. |
| Configuration with `BUILD_TESTING=OFF` | Succeeded without looking for Catch2. |
| Missing Catch2 with tests enabled | Failed with the intended installation/submodule/disable-tests instructions. |
| Serial base, geometry, math, List3D, matrix database, and I/O tests | 18,243,841 assertions passed in 7 test cases. |
| WENO upwind interpolation/divergence integration test | 4 assertions passed in 1 test case. |
| MPI global mesh reconstruction | All 8 processes passed, with 875 assertions per process. |
| Cavity tutorial, serial | Completed through time `0.1`. |
| Cavity tutorial, 2 MPI processes | Completed through time `0.1`. |
| Wedge tutorial, serial | Completed through time `0.1`. |
| Full `Allwmake` build and installation | Completed successfully with tests enabled. |
| Installed utilities | Both `-help` commands succeeded; `ldd` resolved `libWENOEXT.so` from the v2406 user library directory. |
| Installed library loaded by `icoFoam` | Cavity completed through time `0.1` with only the standard sourced v2406 environment. |
| Shell syntax and patch whitespace | `bash -n Allwmake` and `git diff --check` passed. |

The complete build/install command used was:

```bash
source /usr/lib/openfoam/openfoam2406/etc/bashrc
./Allwmake -f -j 6 -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
```

Serial test selections were `[baseTest],[IOTest],[2DMesh]` (the invocation also
included an unmatched `[List3D]` selector; List3D is already tagged `[baseTest]`)
and `[upwindFitTest]`. The MPI test command, run from the decomposed case, was:

```bash
mpirun -np 8 /home/soul/Projects/WENOEXT/build/tests/src/WENO_TEST '[parallel]' --parallel
```

Test meshes and tutorial runs used copies under `build/v2406-validation/`,
leaving the supplied case files unchanged. Detailed configuration, build,
installation, and runtime logs are saved under
`build/v2406-validation/logs/` (ignored build output).

MPI validation ran outside the execution sandbox because MPI needs local
sockets. Nonfatal existing warnings remain: deprecated OpenFOAM APIs,
overloaded virtual methods in OpenFOAM headers, the KDTree CMake minimum
version, and legacy `writeCompression uncompressed` in test cases. These did
not prevent compilation or successful runs.

## Installed artifacts

- Library:
  `/home/soul/OpenFOAM/soul-v2406/platforms/linux64GccDPInt32Opt/lib/libWENOEXT.so`.
- Utilities:
  `/home/soul/OpenFOAM/soul-v2406/platforms/linux64GccDPInt32Opt/bin/writeStencilCells`
  and `writeWENOStats` in the same directory.
- Headers, Blaze headers, generated compatibility/version headers, and CMake
  export files: `build/installed/`.
- Test executables: `tests/src/WENO_TEST` and
  `tests/Cases/performanceTest/src/performanceRun.exe` (ignored build outputs).

Verification applies to this machine's double-precision, 32-bit-label v2406
configuration. Other OpenFOAM installations and precision/label settings were
not rebuilt as part of this task.
