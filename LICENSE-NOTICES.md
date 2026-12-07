# License Notices

This file summarizes the third-party components identified in the
`wine-11.21-staging-bo7-r6` binary archive. It is an inventory based on the
archive's included `README.txt`, `BASE.txt`, patch files, bundled component
layout, and the upstream project licensing information referenced below.
It is not a complete source-level license audit or legal advice.

## Important distribution and source-availability disclosure

This release is distributed as precompiled binaries. The corresponding
source code and complete build materials for the modified Wine components
are not being provided with this release.

The maintainers acknowledge that the package contains modified Wine and
Wine Staging components licensed under LGPL-2.1-or-later, and that the
required corresponding source and related materials are not supplied here.
This release is therefore **not represented as compliant with the applicable
LGPL source-distribution requirements**. This notice is a disclosure only:
it does not waive any copyright holder's rights, satisfy missing license
conditions, or cure the source-availability deficiency.

Recipients and rights holders should not interpret the presence of these
notices as confirmation that every distribution obligation has been met.
The maintainers make no claim that this binary package is an officially
authorized, complete, or fully license-compliant redistribution of every
component it contains.

## Components identified in this archive

| Component | Version / identification in archive | License identified | Notes |
|---|---|---|---|
| Wine | Wine 11.21; commit `2528aff26208257fdbf980666a4f0e66d47563ce`; base commit `57bbd12c6faecb7ddf2249c73b44e71993f3b505` | LGPL-2.1-or-later | Modified Wine binaries are included. |
| Wine Staging | v11.21; commit `04414fee61f7d283072d40905816b928875b2d4b` | LGPL-2.1-or-later | Staging patches are applied to the Wine base. |
| VKD3D-Proton | v3.1; upstream commit `4522cc1a`; build notes identify additional `dxil-spirv` commit `114e664e` and resulting build commit `24eabc8b` | LGPL-2.1-or-later | Bundled D3D12 DLLs are in `extra/vkd3d-proton/`. |
| DXVK | 3.1.1 | zlib | Bundled DLLs are in `extra/dxvk/`. |
| DXVK-NVAPI | 0.9.3 | MIT | Bundled NVAPI compatibility DLLs are in `extra/dxvk-nvapi/`. |
| Local Wine patches | `0001-ntoskrnl-driver-hosting`, `0002-ntoskrnl-randgrid-workarounds`, `0003-ntdll-dispatcher-shape-and-sysinfo` | Not independently established from this archive | `BASE.txt` identifies these patches but says their patch files are not included in this archive. |
| HAGS compatibility patch | `extra/r6-hags/0004-win32u-WDDM_2_7_CAPS-HAGS.patch` | Not independently established from this archive | The patch file is present; this notice does not assign a license to its authors' contribution. |
| Other custom binaries | Includes modified/replaced Wine-related files such as `bcrypt.dll`, `ci.dll`, `ntoskrnl.exe`, `ntdll` components and `win32u.so` | Not independently established for the custom changes | The archive alone does not establish the authorship or licensing terms of every custom modification. |

The versions and commit identifiers above are taken from `README.txt` and
`BASE.txt` inside the supplied archive. They describe the components as
packaged; they are not a guarantee that every bundled file is unmodified
upstream code.

## License texts included

The `THIRD-PARTY-LICENSES/` directory contains:

- `LGPL-2.1.txt` — GNU Lesser General Public License, version 2.1. This is
  relevant to Wine, Wine Staging, and VKD3D-Proton as identified above.
- `ZLIB-DXVK.txt` — zlib license text and copyright notices for DXVK.
- `MIT-DXVK-NVAPI.txt` — MIT license text and copyright notice for
  DXVK-NVAPI.

These license texts are supplied for reference and do not imply that the
package satisfies all obligations under those licenses.

## Other files and runtime components

The archive's README states that NVIDIA NGX runtime DLLs are located from
the user's installed NVIDIA driver and are not bundled in this distribution.
It also states that the game's DLSS/Streamline libraries remain in the
user's game installation and are not copied into this package.

The archive does not include the game's executable or game assets, according
to the included project README. This statement describes the package as
documented by its maintainers; users should independently check the contents
of any release they download.

## Upstream project references

- Wine: https://www.winehq.org/
- Wine source repository: https://gitlab.winehq.org/wine/wine
- Wine Staging: https://github.com/wine-staging/wine-staging
- VKD3D-Proton: https://github.com/HansKristian-Work/vkd3d-proton
- DXVK: https://github.com/doitsujin/dxvk
- DXVK-NVAPI: https://github.com/jp7677/dxvk-nvapi

## Warranty and affiliation

All third-party components remain the property of their respective authors
and copyright holders and are provided under their respective license terms.
Except where an upstream license states otherwise, this project provides the
package without warranties or guarantees.

This is an independent community compatibility distribution. It is not
affiliated with, endorsed by, or supported by the Wine, Wine Staging,
VKD3D-Proton, DXVK, DXVK-NVAPI, NVIDIA, Activision, or Kronos development
teams.
