# aero-containers

Solver containers of the
[aero-research-platform](https://github.com/ernesto01louis/aero-research-platform), published as release
assets so that anyone can rerun its checks with the exact file its results were computed with.

| Release | File | sha256 |
|---|---|---|
| [`sif-openfoam-esi-c9d7f329`](https://github.com/ernesto01louis/aero-containers/releases/tag/sif-openfoam-esi-c9d7f329) | `openfoam-esi.sif`, OpenFOAM v2412 (Apptainer) | `c9d7f32974c66bfbc924d407193bbf488fa165b2b35b01ee21ed9fdf9606e91c` |

- **A release is never changed.** Its tag names the start of the file's sha256. A rebuilt container is a
  new file under a new tag.
- **Check the file before you use it.** The full digest is also in the platform's
  [`containers/SHA256SUMS`](https://github.com/ernesto01louis/aero-research-platform/blob/main/containers/SHA256SUMS).
- **Licences.** The definition files are GPL-3.0, like the platform. Each release's notes state the
  licences of the software inside the container and where its source is.
- Questions and issues belong in the
  [platform's repository](https://github.com/ernesto01louis/aero-research-platform/issues).
