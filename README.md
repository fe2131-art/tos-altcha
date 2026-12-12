# altcha for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for altcha 0.7.1,
packaged unmodified from the official upstream Docker image.
Official site: https://epicsoft.one/products/altcha/
Help / documentation: https://github.com/epicsoft-llc/altcha
Source repository: https://github.com/fe2131-art/tos-altcha
Publisher: fe2131-art

## Package contents

The submitted package (`altcha-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `altcha-fe2131art.lang`, `altcha-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-altcha#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-altcha (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: ALTCHA Service (epicsoft) sends nothing to third-party APIs in this package: no SMTP server and no Notifuse account are configured, so mailing a submitted form and newsletter sign-up stay off, and there is no telemetry, analytics or update check. Your form visitors' browsers fetch the widget and challenges from the public port http://<NAS>:19066/ and your own backend may call its /verify endpoint. There is no fixed default password: on first start a random administrator password is generated into admin-password.txt in the app data folder; sign in as admin at http://<NAS>:18966/ with that password. Keep the admin port on a trusted LAN only and never forward it; reach the public port through your own domain and TLS reverse proxy. This service is by epicsoft LLC and is not affiliated with or endorsed by the ALTCHA project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: ALTCHA Service (epicsoft) sends nothing to third-party APIs in this package: no SMTP server and no Notifuse account are configured, so mailing a submitted form and newsletter sign-up stay off, and there is no telemetry, analytics or update check. Your form visitors' browsers fetch the widget and challenges from the public port http://<NAS>:19066/ and your own backend may call its /verify endpoint. There is no fixed default password: on first start a random administrator password is generated into admin-password.txt in the app data folder; sign in as admin at http://<NAS>:18966/ with that password. Keep the admin port on a trusted LAN only and never forward it; reach the public port through your own domain and TLS reverse proxy. This service is by epicsoft LLC and is not affiliated with or endorsed by the ALTCHA project.
