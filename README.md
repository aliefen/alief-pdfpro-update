# ALIEF PDF PRO - update server

Automatic updates of **ALIEF PDF PRO** (PT. Alief Energy Utama).

* `alief_pdfpro_update.json` - the current version, signed by PT. Alief Energy Utama (Ed25519).
* `ALIEF_PDFPRO_Setup_x.y.z.exe.partNN` - the installer in parts; ALIEF PDF PRO joins them and checks
  size and SHA-256 against the signed notice before installing.

ALIEF PDF PRO checks this repository by itself (Help > Check for updates). To install by hand, join the
parts in order (`copy /b ALIEF_PDFPRO_Setup_x.y.z.exe.part01 + ...part02 ALIEF_PDFPRO_Setup_x.y.z.exe`).
