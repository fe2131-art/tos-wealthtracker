# wealthtracker for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for wealthtracker 5.0.0,
packaged unmodified from the official upstream Docker image.
Official site: https://fund.lovejade.cn/
Help / documentation: https://github.com/nicejade/wealth-tracker
Source repository: https://github.com/fe2131-art/tos-wealthtracker
Publisher: fe2131-art

## Package contents

The submitted package (`wealth-tracker-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `wealth-tracker-fe2131art.lang`, `wealth-tracker-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-wealthtracker#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-wealthtracker (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry, no analytics and no update check in this package. The shipped image's built index.html carries an empty Google Analytics key (GA_KEY = ''), so no analytics script is loaded; the page only preconnects to Google Fonts and loads no font from it. No telemetry or update-check calls were found in the built client bundle. Financial data stays in the SQLite database in the app data folder. AI advice is off unless you enter an API key: when you use it, your prompt and asset summary are sent to api.openai.com (default, model gpt-4o-mini) or to the base URL you configure (OPENAI_BASE_URL), using the key you provide (OPENAI_API_KEY). Exchange-rate and Bitcoin price lookups contact exchangerate-api.com and api.api-ninjas.com only when you enter API keys for them; without keys they are skipped. The upstream demo site and the commercial GainMore service are not contacted by this package.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry, no analytics and no update check in this package. The shipped image's built index.html carries an empty Google Analytics key (GA_KEY = ''), so no analytics script is loaded; the page only preconnects to Google Fonts and loads no font from it. No telemetry or update-check calls were found in the built client bundle. Financial data stays in the SQLite database in the app data folder. AI advice is off unless you enter an API key: when you use it, your prompt and asset summary are sent to api.openai.com (default, model gpt-4o-mini) or to the base URL you configure (OPENAI_BASE_URL), using the key you provide (OPENAI_API_KEY). Exchange-rate and Bitcoin price lookups contact exchangerate-api.com and api.api-ninjas.com only when you enter API keys for them; without keys they are skipped. The upstream demo site and the commercial GainMore service are not contacted by this package.
