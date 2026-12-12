# domainlocker for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for domainlocker 0.3.10,
packaged unmodified from the official upstream Docker image.
Official site: https://domain-locker.com
Help / documentation: https://github.com/lissy93/domain-locker
Source repository: https://github.com/fe2131-art/tos-domainlocker
Publisher: fe2131-art

## Package contents

The submitted package (`domainlocker-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `domainlocker-fe2131art.lang`, `domainlocker-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-domainlocker#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-domainlocker (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: to fetch and refresh domain data, Domain Locker connects out to WHOIS / RDAP servers, DNS resolvers and the domains you track (SSL and uptime checks), sending the domain names you add, on its built-in schedule. Notification webhooks (ntfy / Discord / Apprise) and subdomain lookups (Shodan / DNSDumpster) are not configured and only happen if you set them up. The served web pages load the upstream author's Plausible analytics script from no-track.as93.net, so your browser sends page-view data (page URL, IP address, user agent) there; block that host if you do not want this. This package runs self-hosted with SQLite only: no Supabase or PostgreSQL is configured. Your domains, history and the generated password stay in the app data folder only. Root-start exemption: the container starts as root only so the wrapper can create the generated password file and fix data folder ownership for the image's unprivileged appuser (uid 100, gid 101); it then drops privileges with su and the Domain Locker server runs as appuser, the image's own USER.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: to fetch and refresh domain data, Domain Locker connects out to WHOIS / RDAP servers, DNS resolvers and the domains you track (SSL and uptime checks), sending the domain names you add, on its built-in schedule. Notification webhooks (ntfy / Discord / Apprise) and subdomain lookups (Shodan / DNSDumpster) are not configured and only happen if you set them up. The served web pages load the upstream author's Plausible analytics script from no-track.as93.net, so your browser sends page-view data (page URL, IP address, user agent) there; block that host if you do not want this. This package runs self-hosted with SQLite only: no Supabase or PostgreSQL is configured. Your domains, history and the generated password stay in the app data folder only.
