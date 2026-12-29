# heimdall for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for heimdall 2.8.9,
packaged unmodified from the official upstream Docker image.
Official site: https://heimdall.site/
Help / documentation: https://github.com/linuxserver/docker-heimdall
Source repository: https://github.com/fe2131-art/tos-heimdall
Publisher: fe2131-art

## Package contents

The submitted package (`heimdall-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `heimdall-fe2131art.lang`, `heimdall-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-heimdall#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-heimdall (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. On first start and on database updates it queries the GitHub API to refresh metadata for the apps you have added; apps you have not added are never updated. Website lookups, favicons and enhanced-app stats fetch only URLs you supply, through SafeUrlFetcher, which refuses private/reserved addresses unless ALLOW_INTERNAL_REQUESTS is set (this package leaves it unset). The search bar sends your query to the search engine you choose only when you search. No authentication by default: anyone on your LAN can view and edit the dashboard until you set an admin password in Users settings, so use it on a trusted LAN only. It runs as a non-root user (1000:1000). Plain HTTP by design; port 443 serves the same dashboard over self-signed HTTPS and is not published.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. On first start and on database updates it queries the GitHub API to refresh metadata for the apps you have added; apps you have not added are never updated. Website lookups, favicons and enhanced-app stats fetch only URLs you supply, through SafeUrlFetcher, which refuses private/reserved addresses unless ALLOW_INTERNAL_REQUESTS is set (this package leaves it unset). The search bar sends your query to the search engine you choose only when you search. No authentication by default: anyone on your LAN can view and edit the dashboard until you set an admin password in Users settings, so use it on a trusted LAN only. It runs as a non-root user (1000:1000). Plain HTTP by design; port 443 serves the same dashboard over self-signed HTTPS and is not published.
