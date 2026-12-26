# SimpleOTA Starter ESP-IDF

## What this repo is

This repository is a GitHub template for starting your own ESP-IDF project with [SimpleOTA](https://simpleota.com), a hosted service that delivers firmware updates to ESP32 boards over Wi-Fi. Rather than working in this repository directly, you click **Use this template** to make your own copy, add your SimpleOTA and Wi-Fi settings, and flash the board once over USB. From then on, pushing a version tag ships new firmware.

Your copy comes with three pieces that already work together:

- `main/` is an ESP-IDF application that joins your Wi-Fi and uses the [wassie-dev/simpleota](https://components.espressif.com/components/wassie-dev/simpleota) component to check SimpleOTA for new firmware, install it, and confirm it after the board restarts.
- `.github/workflows/firmware.yml` builds the project on every push to `main` and every pull request, and when you push a tag such as `v1.0.1` it uploads that build to your SimpleOTA project with [simpleOTA-actions](https://github.com/wassie-dev/simpleOTA-actions).
- `scripts/build.sh` builds the same firmware on your computer for the first USB flash.

The firmware uses the [wassie-dev/simpleota](https://components.espressif.com/components/wassie-dev/simpleota) component at version 1.3.0 and checks in with [simpleota.com](https://simpleota.com). This starter does not sign firmware, so the release workflow uploads the application binary unsigned and the release action records it as security `basic`, which is what the Actions summary shows.

## Before you start

You need all of the following.

1. An ESP32 board with 4 MB of flash, because the project sets the flash size to 4 MB and the partition table holds two 1700 KB application slots, which a board with less flash cannot use.
2. A USB cable that connects the board to your computer.
3. A [SimpleOTA](https://simpleota.com) account.
4. ESP-IDF, with `idf.py` available in the terminal you use for the steps below. This repository's CI builds with ESP-IDF v5.5.5, which is the tested version, and [Espressif's get-started guide for v5.5.5](https://docs.espressif.com/projects/esp-idf/en/v5.5.5/esp32/get-started/index.html) covers the install.

## Create your repository

1. On this repository's GitHub page, click **Use this template** and create your own repository.
2. Clone that repository and move into it, since every later command assumes it is your current directory.

```bash
git clone https://github.com/YOUR_USER/YOUR_REPO.git
cd YOUR_REPO
```

## Set up SimpleOTA

Create one project, then collect three values: the registration token, which goes in `sdkconfig.secrets` and in GitHub, and the API token and project ID, which go in GitHub only. The [first project](https://wiki.simpleota.com/getting-started/first-project/) guide covers creating the project and finding its ID, the [registration and device tokens](https://wiki.simpleota.com/guides/device-tokens/) guide covers the registration token, and the [tokens](https://wiki.simpleota.com/dashboard/tokens/) page explains the API token's scopes.

### Create the project

1. Sign in and open the dashboard.
2. Click **Projects**, then **New project**.
3. Give the project a name. SimpleOTA generates the slug from the name and adds a short random suffix, so `Office Thermostat` becomes something like `office-thermostat-3f9a2c`.
4. Save.

You cannot change the name or the slug later, because the only way to do that is to delete the project and create it again, which also deletes the project's devices, artifacts, and build counter.

### Copy the project ID

Open the project and copy the **Project ID**, the UUID under the project name, with its copy button. It goes in the `SIMPLEOTA_PROJECT_ID` repository variable (a variable, not a secret), because API calls address the project by this UUID and the slug is only a label for people.

### Create the registration token

The firmware carries one registration token, the same one for every board, and it can only register boards. On its first check a board registers with it, receives a device token of its own, and stores that in its NVS flash partition for every later check-in, so you never handle a device token and no device token is in the firmware.

1. Open the project.
2. Under **Registration tokens**, click **New**, then **Create registration token**.
3. Copy the token right away, because it is shown once. You can use the same one for every board.
4. Leave **Accept new boards** on, so a new board can register by itself.

The token starts with `soto_reg_` and is the value for `CONFIG_EXAMPLE_SIMPLEOTA_REGISTRATION_TOKEN` in `sdkconfig.secrets` and for the `SIMPLEOTA_REGISTRATION_TOKEN` repository secret.

### Create the API token

The upload needs a project API token, which can upload firmware and manage deployments. This token never goes on the board, because the firmware uses the registration token above.

1. Open the project.
2. Click **Issue API token**.
3. Give the token a name you will recognize later, such as `ci-upload`, and click **Issue**.
4. Copy the token right away, because it is shown once and SimpleOTA stores only a hash.

The token starts with `soto_proj_` and is the value for the `SIMPLEOTA_API_TOKEN` repository secret.

## Choose the chip

This starter accepts these chip names:

`esp32`, `esp32s2`, `esp32s3`, `esp32c3`, `esp32c6`, `esp32h2`

The default is `esp32`, so pick the name that matches your board and pass it to the `idf.py set-target` command in the flash section once `sdkconfig.secrets` is filled in.

Use the same name for the `SIMPLEOTA_CHIP` repository variable in the GitHub section below. The board reports the chip family it was compiled for, and a tag build compiles `SIMPLEOTA_CHIP` (or `esp32` when that variable is empty) and labels the upload with that chip, so the local target and `SIMPLEOTA_CHIP` both have to be the chip on the board you ship, or the rollout is for a different chip than the one you flashed.

## Add local secrets

The project reads the Wi-Fi credentials and the registration token from `sdkconfig.secrets`, which is gitignored. Copy the example, then replace the three placeholders:

```bash
cp sdkconfig.secrets.example sdkconfig.secrets
```

The example contains these lines:

```
CONFIG_EXAMPLE_WIFI_SSID="your-ssid"
CONFIG_EXAMPLE_WIFI_PASSWORD="your-password"
CONFIG_EXAMPLE_SIMPLEOTA_REGISTRATION_TOKEN="your-registration-token"
```

| Option | What to put in the quotes |
| --- | --- |
| `CONFIG_EXAMPLE_WIFI_SSID` | The Wi-Fi network name. In menuconfig this option is **Wi-Fi SSID**. |
| `CONFIG_EXAMPLE_WIFI_PASSWORD` | The Wi-Fi password. In menuconfig this option is **Wi-Fi password**. |
| `CONFIG_EXAMPLE_SIMPLEOTA_REGISTRATION_TOKEN` | The registration token (`soto_reg_...`). In menuconfig this option is **SimpleOTA registration token**. |

Fill in this file before you run `idf.py set-target` in the flash section, because ESP-IDF applies `sdkconfig.defaults` and `sdkconfig.secrets` only when it creates `sdkconfig` and does not re-read them after that. If you change `sdkconfig.secrets` later, delete `sdkconfig` and run `idf.py set-target` again with the same chip.

A release build uses `scripts/secrets.sh` to accept or reject this file. Blank lines are allowed, and so is a comment line whose first non-whitespace character is `#`, but every other line must be one of the three options above with its value wrapped in double quotes. The script rejects anything else:

- A line that is not one `CONFIG_...=` setting is rejected with `sdkconfig.secrets contains a line other than the Wi-Fi SSID, Wi-Fi password, and registration token options.`
- Any other `CONFIG_` name is rejected with `sdkconfig.secrets must not set <name>.`
- A value that is not wrapped in double quotes is rejected with `sdkconfig.secrets has a malformed <name> line.`
- An empty value, or a value that is only spaces, is rejected with `sdkconfig.secrets sets a blank <name>.`
- A value that is still `your-ssid`, `your-password`, or `your-registration-token` is rejected with `sdkconfig.secrets uses a placeholder value.`
- A registration token that does not start with `soto_reg_`, such as a device token or a project token, is rejected with `The registration token must start with soto_reg_.`
- A file that omits any of the three options is rejected with `sdkconfig.secrets does not set the Wi-Fi and registration token options.`

If a release check runs and the file is not there, the script stops with `Release build is missing sdkconfig.secrets.` Running the script without `write` or `check` prints `Usage: secrets.sh write|check`. The workflow calls `write` on a tag, and `scripts/build.sh` calls `check` on a release build.

A normal local `idf.py build` does not run that script, but a tag build does, so fill in real values now and the first flash and the later release will use the same credentials.

## Flash over USB

You only do this once per board. Replace `esp32` with the chip you chose and `PORT` with the board's serial port.

1. Set the target, which needs `sdkconfig.secrets` to exist already:

```bash
idf.py set-target esp32
```

`idf.py set-target` writes `sdkconfig`, and that file is gitignored, so the choice stays on your machine.

2. Build:

```bash
idf.py build
```

3. If this board has run other firmware before, erase it before flashing:

```bash
idf.py -p PORT erase-flash
```

`idf.py flash` writes the bootloader, the partition table, the OTA data, and the app, and leaves the rest of the flash alone, so an older layout can leave a SimpleOTA build number behind in NVS. The server then treats the board as already running that build and will not offer the update you just flashed. `idf.py erase-flash` clears the chip so the new table and a build number of 0 start clean, and a board that has never been flashed can skip the erase. The erase also removes the board's stored device token, so a board that your project already has waits for your permission to register again, as described under Troubleshooting.

4. Flash the firmware and open the serial monitor:

```bash
idf.py -p PORT flash monitor
```

This first flash installs the bootloader, the rollback setting inside it, and the partition table from `partitions.csv`, and over-the-air updates cannot change any of those because they only replace the application in the inactive slot. The table has two slots, `ota_0` and `ota_1`, and a serial flash boots `ota_0`, after which updates alternate between the two.

A healthy first boot on a board you erased logs these lines, shown here without the level letter and timestamp the monitor prints in front of each one. `my-network` is whatever SSID you configured, the version is `PROJECT_VER` from `CMakeLists.txt`, and the build number is 0. The `device=` value is the id the board registers under, which is its Wi-Fi station MAC.

```
wifi: connecting to my-network ...
wifi: got IP
simpleota: running an image SimpleOTA did not install; reporting build 0
simpleota: init: device=aa:bb:cc:dd:ee:ff chip=esp32 build=0 keys=0 rollback=1
example: version 1.0.0, build 0; OTA task started
simpleota: registered
simpleota: check: no update (no_active_deployment)
```

`chip=` is the target you built, `keys=0` means this build has no pinned signing key, and `rollback=1` means a new image runs as a trial that can return to the previous one, which this project turns on with the bootloader rollback setting in `sdkconfig.defaults`. `registered` appears once, when the board receives its own device token, and the board then shows up in the project's **Devices** list. The words in parentheses on the last line are the server's status, which is `no_active_deployment` until your project has a release to roll out, and `up_to_date` once the board is already running the latest one. The registration and the check run in the background, so they can show up just before or just after the version line.

The warning on the third line is normal after a USB flash. SimpleOTA didn't install this firmware, so the board reports build 0, which lets the server offer it the release you publish. If you later flash release files over USB, for example at a factory, see [When to set `image_build`](https://github.com/wassie-dev/simpleOTAClient-ESP-IDF/blob/v1.3.0/simpleota/README.md#when-to-set-image_build) in the component's README.

The program waits until Wi-Fi has an IP address before it starts the client. Leave the board powered if you want to watch the first release arrive, and quit the monitor with Ctrl+] when you are done.

## Add the GitHub secrets and variables

The workflow in `.github/workflows/firmware.yml` reads four repository secrets and two repository variables. In your repository, open **Settings**, then **Secrets and variables**, then **Actions**, and add each one on the **Secrets** or **Variables** tab to match the Kind column in the table below.

`SIMPLEOTA_PROJECT_ID` and `SIMPLEOTA_CHIP` are variables, which the workflow reads with `vars` rather than `secrets`, so adding either one on the Secrets tab leaves the variable the workflow reads empty. An empty chip builds `esp32`, and an empty project ID skips the upload when the API token is set.

| Name | Kind | Required | What it does | Where to get it | Example |
| --- | --- | --- | --- | --- | --- |
| `SIMPLEOTA_WIFI_SSID` | Secret | Required on a version tag | Wi-Fi network name compiled into the tag build | The network the board should join | `my-network` |
| `SIMPLEOTA_WIFI_PASSWORD` | Secret | Required on a version tag | Wi-Fi password compiled into the tag build | That network's password | the real password |
| `SIMPLEOTA_REGISTRATION_TOKEN` | Secret | Required on a version tag | Registration token compiled into the tag build | **Registration tokens**, **New**, **Create registration token** | `soto_reg_...` |
| `SIMPLEOTA_API_TOKEN` | Secret | Required only to upload | Project token the release action uses to upload and start the rollout | **Issue API token** on the project page | `soto_proj_...` |
| `SIMPLEOTA_PROJECT_ID` | Variable | Required only to upload | Project UUID the release action uploads into | **Project ID** on the project page | a UUID |
| `SIMPLEOTA_CHIP` | Variable | Optional | Chip the tag build, pull requests, and pushes to `main` compile | The same chip you passed to `idf.py set-target` | `esp32s3` |

On a pull request or a push to `main`, the workflow copies `sdkconfig.secrets.example` and builds that, so it does not need the Wi-Fi secrets, the registration token, or the API token, though it still uses `SIMPLEOTA_CHIP` when that variable is set.

On a tag whose name starts with `v`, the workflow writes `sdkconfig.secrets` from `SIMPLEOTA_WIFI_SSID`, `SIMPLEOTA_WIFI_PASSWORD`, and `SIMPLEOTA_REGISTRATION_TOKEN`, then builds, so the two Wi-Fi secrets must match the network the board uses or the OTA image will not reconnect. If any of those three is missing, the build fails with `Missing secret <name>.` and nothing is uploaded. The same failure happens when a secret contains a newline (`Secret <name> contains a newline.`) or is still a placeholder from the example file (`Secret <name> is still a placeholder.`), which means its value is `your-ssid`, `your-password`, or `your-registration-token`. A `SIMPLEOTA_REGISTRATION_TOKEN` that does not start with `soto_reg_` also fails, with `The registration token must start with soto_reg_.`

If `SIMPLEOTA_CHIP` is empty or unset, the build uses `esp32`. If it is anything other than the six chips listed above, the build fails with `Unsupported SIMPLEOTA_CHIP '<value>'. Supported chips: esp32, esp32s2, esp32s3, esp32c3, esp32c6, esp32h2.`

If `SIMPLEOTA_API_TOKEN` is empty, the tag still builds, the job stays green, and the job summary heading is `SimpleOTA upload skipped`. The paragraph under it says: `The SIMPLEOTA_API_TOKEN secret is not set. This tag built the firmware and did not upload it or start a rollout.`

If the API token is set and `SIMPLEOTA_PROJECT_ID` is empty, the job also stays green, and the summary uses that same heading. The paragraph says: `SIMPLEOTA_API_TOKEN is set, but the SIMPLEOTA_PROJECT_ID repository variable is empty. The release action requires both, so nothing was uploaded.` That second check runs only when the API token is present, so if both are missing the summary mentions only the API token.

When both are set, the workflow uploads `build/simpleota_starter.bin` and starts a rollout without passing a signing key, which is why the release action records the build as security `basic`. A successful tag run uses the job summary heading `SimpleOTA release`, and the table under it lists Build, Version, Security (`basic`), and Channel (`stable` at 100%).

## Cut a release

The version the device reports is `PROJECT_VER` in `CMakeLists.txt`, and the workflow reads whatever version string is inside `set(PROJECT_VER "...")`, recognizing the line only when the quotes and the spaces match that form. The file starts as:

```
set(PROJECT_VER "1.0.0")
```

1. Change the version inside the quotes and leave the rest of the line as it is. In this example the new version is `1.0.1`:

```
set(PROJECT_VER "1.0.1")
```

2. Commit that change, tag it, and push the tag, which is the letter `v` followed immediately by the same version text, so `v1.0.1` matches `1.0.1`.

```bash
git add CMakeLists.txt
git commit -m "Release 1.0.1"
git tag v1.0.1
git push origin HEAD
git push origin v1.0.1
```

`git add CMakeLists.txt` stages only the version bump, so commit any other changes you want in this release before you tag it. Pushing the `v1.0.1` tag starts the release, and the workflow removes that one leading `v` and compares the rest to `PROJECT_VER`, so the two texts have to be identical. A tag pushed while the file still says `1.0.0` fails the Build job with `Tag v1.0.1 does not match PROJECT_VER 1.0.0.` and nothing is uploaded. If the `PROJECT_VER` line is missing, or it is no longer `set(PROJECT_VER "...")` with your version string in the quotes, the job fails with `PROJECT_VER was not found in CMakeLists.txt.`

Watch the run under the **Actions** tab on GitHub, where the workflow is named **Firmware** and the job is named **Build**. A green run on a pull request or a push to `main` only means that chip compiled, because the upload runs on the tag, so open the tag's job summary to see whether the upload ran or was skipped.

## The over-the-air update

A tag run that had both the API token and the project ID uploads the binary and starts the rollout, and the release action sends it to the channel named `stable` at 100 percent, which is the channel devices belong to by default.

To see what was uploaded, open the project and switch on **Advanced** mode with the toggle at the top right, which shows firmware artifacts and deployments. The uploaded build is listed on the **Firmware artifacts** page with its build number, version label, framework, and chip family, and the rollout is listed on the **Deployments** page. An active rollout also stays on the deployments summary card on the project page, and the deployment detail page shows its check-in counts, including how many confirmed and how many failed or rolled back. Those cards refresh on their own.

The device checks in when it starts, including after a reset, and then about once an hour, with the first check running once Wi-Fi has an IP address. If the rollout is already active, you can reset the board to make it look right away instead of waiting for the hour.

With the monitor open, a download logs these lines. The offer line names the build number SimpleOTA assigned and the release's version label, the byte counts show how much of the image has been written out of its full size, and this project logs progress at each new 10 percent mark through `downloading: 100%`, which the sample shortens to the first and last. The `status` lines are the same steps the dashboard records.

```
simpleota: check: offer build=2 1.0.1
example: update available: build 2
simpleota: status download_started build 2
example: downloading: 10% (17000/170000 bytes)
...
example: downloading: 100% (170000/170000 bytes)
simpleota: status downloaded build 2
simpleota: status flashed build 2
simpleota: status validated build 2
simpleota: build 2 flashed
simpleota: status reboot build 2
wifi: disconnected; retrying
```

The component checks the SHA-256 checksum right after the `downloaded` status line and prints nothing when it matches, so the log goes straight on to the `flashed`, `validated` and `build 2 flashed` lines above and the board reboots. As it goes down, this project's Wi-Fi code logs one `wifi: disconnected; retrying`, which is normal at this point and isn't the network problem described under Troubleshooting. If the checksum doesn't match, these lines follow `simpleota: status downloaded build 2` instead, and the board stays on the firmware it was already running:

```
simpleota: update failed: checksum_mismatch
simpleota: status failed build 2 checksum_mismatch
example: update failed: checksum_mismatch
```

On the next boot the same Wi-Fi lines appear first, and then the new image runs as a trial, which the component logs and this project echoes before the init and version lines:

```
simpleota: trial of build 2; confirm within 300 s
example: trial boot of build 2 (unconfirmed)
simpleota: init: device=aa:bb:cc:dd:ee:ff chip=esp32 build=2 keys=0 rollback=1
example: version 1.0.1, build 2; OTA task started
```

The new image confirms itself on the first successful check-in after that trial boot. The monitor then shows:

```
simpleota: build 2 confirmed
simpleota: status confirmed build 2
example: build 2 confirmed
```

The same check-in also logs `simpleota: check: no update (up_to_date)` right after those lines, because the board is now on the latest build.

The board keeps its device token through updates and rollbacks, so `registered` does not appear again. If a trial image has to register and is told to wait for your permission (`approval_required`), the component confirms it too, because it reached SimpleOTA with a valid registration token.

The bootloader rollback setting from the first USB flash is what makes that trial safe. A new image gets exactly one attempt until it is confirmed, and if it crashes or loses power before then, the next boot returns to the previous application, which is still in the other OTA slot. The component also gives the new image 300 seconds, the window in the trial line above, to finish a successful check-in, and if it stays running but never confirms in that window, the monitor shows `simpleota: confirm_timeout: rolling back to build 0` and the board reboots into the previous application, which here is the build 0 image from your first USB flash. The boot that comes back logs `simpleota: back on the previous image (confirm_timeout)`, and because the previous build number is restored, a later fixed release can be offered again.

## Moving from a device token

Use these steps if your boards run an earlier copy of this starter, with a device token compiled in. The [moving guide](https://wiki.simpleota.com/guides/moving-to-registration-tokens/) covers the details.

1. Update your copy to this version of the starter. Registration needs `wassie-dev/simpleota` 1.3.0, which `main/idf_component.yml` sets.
2. Create a registration token as described under Set up SimpleOTA.
3. In `sdkconfig.secrets`, replace `CONFIG_EXAMPLE_SIMPLEOTA_TOKEN` with `CONFIG_EXAMPLE_SIMPLEOTA_REGISTRATION_TOKEN` and set it to the registration token. Then delete `sdkconfig` and run `idf.py set-target` again.
4. In GitHub, add the `SIMPLEOTA_REGISTRATION_TOKEN` secret, which replaces `SIMPLEOTA_DEVICE_TOKEN`.
5. Try one board before you push a tag, because a tag rolls out to every board on the `stable` channel. Do one of these:
   - Over USB: first pause or complete every active deployment on the **Deployments** page, which **Advanced** mode shows, and do not resume it. A USB-flashed board reports build 0, so an active deployment would put the old firmware back as soon as the board registers. Then build and flash the board.
   - Over the air: upload a new build and deploy it to one board or a small percentage, as the moving guide describes.
6. The board is marked **Waiting to register** in the **Devices** list. Select it and click **Allow registration**, then reset the board so it asks again right away.
7. Leave **Accept new boards** turned on, push a release tag, and allow the other boards the same way after they update. If several boards shared a device token, those whose device ID is not in the project register as new devices instead of showing **Waiting to register**.

## Troubleshooting

These are the failures the scripts and the workflow print.

`sdkconfig.secrets is missing. Copy sdkconfig.secrets.example to sdkconfig.secrets and fill it in.` `scripts/build.sh` stops when the file is not there, and because the project also lists that file in `SDKCONFIG_DEFAULTS`, `idf.py` cannot configure the project until it exists either. Copy the example as described under Add local secrets.

When `scripts/secrets.sh` rejects the file, the message is one of the lines listed under Add local secrets, which explains each one.

The three secret errors below quote `SIMPLEOTA_WIFI_SSID`, and the same wording applies to `SIMPLEOTA_WIFI_PASSWORD` and `SIMPLEOTA_REGISTRATION_TOKEN`.

`Missing secret SIMPLEOTA_WIFI_SSID.` The tag build stops and nothing is uploaded, which also happens when the secret exists but is empty, so add or fill in the secret on the **Secrets** tab.

`Secret SIMPLEOTA_WIFI_SSID contains a newline.` One of the three release secrets contains a line break, so enter it again as a single line.

`Secret SIMPLEOTA_WIFI_SSID is still a placeholder.` The secret still holds `your-ssid`, `your-password`, or `your-registration-token`, so replace it with the real network name, password, or registration token.

`The registration token must start with soto_reg_.` The value is another kind of token, such as a device token or a project token. Create a registration token as described under Set up SimpleOTA.

`Unsupported SIMPLEOTA_CHIP 'esp32c2'. Supported chips: esp32, esp32s2, esp32s3, esp32c3, esp32c6, esp32h2.` The chip variable is not one of those six names, so fix `SIMPLEOTA_CHIP` on the **Variables** tab or remove it to build `esp32`. This check runs on tags, pull requests, and pushes to `main`.

`PROJECT_VER was not found in CMakeLists.txt.` The version line is missing, or it is no longer `set(PROJECT_VER "...")` with your version string inside the quotes, so put it back in that shape and keep the tag as `v` followed by that string.

`Tag v1.2.0 does not match PROJECT_VER 1.0.0.` The tag is not `v` followed by the version string you set, so the job stops and nothing is uploaded. Delete the bad tag, or make the version string and the tag the same text, then push the matching tag.

The job summary heading `SimpleOTA upload skipped` means the tag compiled but was not uploaded, and the paragraph under it names either a missing `SIMPLEOTA_API_TOKEN` secret or an empty `SIMPLEOTA_PROJECT_ID` variable. The job is green on purpose in both cases. A successful tag run shows the heading `SimpleOTA release` instead, with a table listing Build, Version, Security (`basic`), and Channel (`stable` at 100%).

`wifi: disconnected; retrying` The board cannot join the network compiled into this firmware, which comes from `sdkconfig.secrets` on a USB flash and from `SIMPLEOTA_WIFI_SSID` and `SIMPLEOTA_WIFI_PASSWORD` on a tag build. The version line does not appear until `wifi: got IP`, so check the SSID and password, then flash again.

`simpleota: server rejected the token (HTTP 401)` If `registration failed` or `not registered` follows, see those entries below. For example, a board whose device token was revoked logs `not registered (approval_required)` and needs **Allow registration**, not a new flash. If neither follows, check the token in `sdkconfig.secrets`. A local `idf.py build` does not run `scripts/secrets.sh`, so a leftover placeholder or another value that does not start with `soto_reg_` is sent as a check-in token instead of registering the board, and SimpleOTA rejects it unless it is an older token that still works for check-ins. Put the registration token in `sdkconfig.secrets`, delete `sdkconfig`, run `idf.py set-target` again with the same chip, then build and flash.

`simpleota: registration failed (HTTP 401)` SimpleOTA does not know the registration token, or it was revoked. Check the token compiled into this firmware, or create a new one.

`simpleota: not registered (approval_required)` The registration token works, but the project already has a device with this id and the board could not show that device's token. That happens after `erase-flash`, after a USB flash with a different registration token, or when an update moves a board from firmware with a compiled-in device token. The board keeps running and keeps asking, but gets no updates until you allow it. While it waits, `check: failed (HTTP 200)` or `check: failed (HTTP 401)` is normal. If you erased, reflashed, or moved this board yourself, open the device, which is marked **Waiting to register** in the **Devices** list, and click **Allow registration**. Otherwise leave the request, because it may come from another board that uses the same id.

`simpleota: not registered (registration_closed)` The board is new and **Accept new boards** is off on the project page. For any other status in the parentheses, see [When a device does not register](https://github.com/wassie-dev/simpleOTAClient-ESP-IDF/blob/v1.3.0/simpleota/README.md#when-a-device-does-not-register) in the component's README.

`example: update failed: checksum_mismatch` The download did not match the checksum, so the board stayed on its current firmware. The component logs `simpleota: update failed: checksum_mismatch` and `simpleota: status failed build 2 checksum_mismatch` for the same failure, with the offered build number in place of 2. Other failures use the same `example: update failed:` line with a different reason.

## Help

See the [SimpleOTA documentation](https://wiki.simpleota.com/).

## Related

- [simpleOTA-starter-arduino](https://github.com/wassie-dev/simpleOTA-starter-arduino) is the same starter for ESP32 Arduino projects.
- [SimpleOTAClient on PlatformIO](https://registry.platformio.org/libraries/wassie-dev/SimpleOTAClient) is the client library for PlatformIO projects.
- [simpleOTA-cli](https://github.com/wassie-dev/simpleOTA-cli) signs, uploads, and rolls out firmware from your terminal.

## License

MIT. See [LICENSE](LICENSE).
