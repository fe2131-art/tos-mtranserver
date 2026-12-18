# mtranserver for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mtranserver 5,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/xxnuo/MTranServer
Help / documentation: https://github.com/xxnuo/MTranServer
Source repository: https://github.com/fe2131-art/tos-mtranserver
Publisher: fe2131-art

## Package contents

The submitted package (`mtranserver-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mtranserver-fe2131art.lang`, `mtranserver-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-mtranserver#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-mtranserver (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) Update check: at startup the server fetches https://github.com/xxnuo/MTranServer/releases (HTML) to compare versions and logs only; disabled in this package (MT_CHECK_UPDATE=false). (2) Translation models: on first use of a language direction the server downloads that direction's model files (about 36 MB compressed per direction) from Mozilla's Firefox translations service (https://firefox.settings.services.mozilla.com and https://firefox-settings-attachments.cdn.mozilla.net); translation itself runs locally and no text is sent to any external service. (3) Optional Hy-MT3 models: only if you select a Hy-MT3 variant, model weights (about 1 GB for 1.8b; about 16 GB for 30b-a3b, not used in this package) are downloaded from Hugging Face (https://huggingface.co/xxnuo/mtran-hy-mt3, with hf-mirror.com and modelscope.cn mirrors); inference runs locally. (4) No telemetry, no analytics. Note: the built-in settings API (/ui/api/settings) is unauthenticated upstream even when MT_API_TOKEN is set — it can read and change server settings including the token — so keep this app on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the MTranServer project.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) Update check: at startup the server fetches https://github.com/xxnuo/MTranServer/releases (HTML) to compare versions and logs only; disabled in this package (MT_CHECK_UPDATE=false). (2) Translation models: on first use of a language direction the server downloads that direction's model files (about 36 MB compressed per direction) from Mozilla's Firefox translations service (https://firefox.settings.services.mozilla.com and https://firefox-settings-attachments.cdn.mozilla.net); translation itself runs locally and no text is sent to any external service. (3) Optional Hy-MT3 models: only if you select a Hy-MT3 variant, model weights (about 1 GB for 1.8b; about 16 GB for 30b-a3b, not used in this package) are downloaded from Hugging Face (https://huggingface.co/xxnuo/mtran-hy-mt3, with hf-mirror.com and modelscope.cn mirrors); inference runs locally. (4) No telemetry, no analytics. Note: the built-in settings API (/ui/api/settings) is unauthenticated upstream even when MT_API_TOKEN is set — it can read and change server settings including the token — so keep this app on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the MTranServer project.
