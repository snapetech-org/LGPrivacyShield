# LGPrivacyShield

<p align="center">
  <a href="https://github.com/snapetech-org/LGPrivacyShield/releases/latest"><img src="https://img.shields.io/github/v/release/snapetech-org/LGPrivacyShield?sort=date&amp;label=version&amp;color=007ec6" alt="Latest release"></a>
  <a href="https://github.com/snapetech-org/LGPrivacyShield/releases"><img src="https://img.shields.io/github/downloads/snapetech-org/LGPrivacyShield/total?color=007ec6" alt="Release downloads"></a>
  <a href="https://github.com/snapetech-org/LGPrivacyShield/releases/latest"><img src="https://img.shields.io/badge/webOS-IPK-a50034?logo=lg&amp;logoColor=white" alt="webOS IPK"></a>
  <a href="https://github.com/snapetech-org/LGPrivacyShield/releases/latest"><img src="https://img.shields.io/badge/Homebrew-manifest-32699b?logo=lg&amp;logoColor=white" alt="Homebrew manifest"></a>
  <br>
  <a href="#install-and-help"><img src="https://img.shields.io/badge/install-guide-3767a2" alt="install guide"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-de5a32" alt="license AGPL-3.0"></a>
  <a href="https://github.com/snapetech-org/LGPrivacyShield/issues"><img src="https://img.shields.io/badge/support-issues-5865F2?logo=github&amp;logoColor=white" alt="support issues"></a>
</p>

### Make your LG TV’s privacy controls easier to see and manage.

See Live Plus and voice status, adjust the controls your TV supports, and save settings to restore later.

[Install](https://github.com/snapetech-org/LGPrivacyShield/releases) · [User guide](docs/APP-GUIDE.md) · [Effects of each control](docs/FEATURE-IMPACT.md) · [Compatibility](docs/DEVICE-COMPATIBILITY.md) · [Test your TV](docs/TEST-ON-YOUR-TV.md)

**Before changing a setting**, read the current values and record the TV model and webOS version. Check what each control affects, change one setting and read it back on the TV. A missing control can indicate a model-specific limitation.

## Contents

- [Screenshots](#screenshots)
  - [Overview](#overview)
  - [Controls](#controls)
  - [LG agreements](#lg-agreements)
  - [About](#about)
- [Local operation and privacy](#local-operation-and-privacy)
- [Expected TV support](#expected-tv-support)
- [Compatibility feedback](#compatibility-feedback)
- [Install and help](#install-and-help)

## Local operation and privacy

**Local-first:** LGPrivacyShield runs on your TV and uses local webOS services. The app sends no data during normal use.

The app does not record audio or screenshots, run a background service, inspect encrypted network traffic, or upload TV settings or viewing activity. Network destination history requires separate router or DNS logs. A software voice switch does not disconnect a physical microphone if the TV does not expose a verified microphone-disconnect control to this app.

The TV's system software and other apps may still use the network. LGPrivacyShield does not monitor or block their traffic. See the [security notes](SECURITY.md) for the app's trust boundary and review limits.

## Install and help

Install the [latest release](https://github.com/snapetech-org/LGPrivacyShield/releases/latest) with [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop). Homebrew Channel on a rooted TV enables local setting access.

See the [installation guide](docs/TEST-ON-YOUR-TV.md), [setting effects](docs/FEATURE-IMPACT.md), [LG agreement effects](docs/LG-AGREEMENT-EFFECTS.md), and [model compatibility](docs/DEVICE-COMPATIBILITY.md).

## Screenshots

Click an image to enlarge. Dark mode is the default, and your light-theme choice is saved on the TV.

### Overview

Check TV software, Live Plus and voice status. **Review controls** opens supported settings.

<p><a href="docs/screenshots/overview-dark.png"><img src="docs/screenshots/overview-dark.png" width="49%" alt="Overview in dark theme"></a> <a href="docs/screenshots/overview-light.png"><img src="docs/screenshots/overview-light.png" width="49%" alt="Overview in light theme"></a></p>

### Controls

Apply recommended settings or adjust switches. Save readable settings for later; if you have no saved point, the first change saves the starting values. Changes are checked on the TV.

The top shows actions and first settings. Scroll down for the rest and your position in the list.

<p><a href="docs/screenshots/controls-top-dark.png"><img src="docs/screenshots/controls-top-dark.png" width="49%" alt="Controls, top, in dark theme"></a> <a href="docs/screenshots/controls-top-light.png"><img src="docs/screenshots/controls-top-light.png" width="49%" alt="Controls, top, in light theme"></a></p>

<p><a href="docs/screenshots/controls-bottom-dark.png"><img src="docs/screenshots/controls-bottom-dark.png" width="49%" alt="Controls, lower settings, in dark theme"></a> <a href="docs/screenshots/controls-bottom-light.png"><img src="docs/screenshots/controls-bottom-light.png" width="49%" alt="Controls, lower settings, in light theme"></a></p>

### LG agreements

Review saved choices and their documented effects. Open LG User Agreements to change them.

<p><a href="docs/screenshots/agreements-top-dark.png"><img src="docs/screenshots/agreements-top-dark.png" width="49%" alt="LG agreements, top, in dark theme"></a> <a href="docs/screenshots/agreements-top-light.png"><img src="docs/screenshots/agreements-top-light.png" width="49%" alt="LG agreements, top, in light theme"></a></p>

<p><a href="docs/screenshots/agreements-bottom-dark.png"><img src="docs/screenshots/agreements-bottom-dark.png" width="49%" alt="LG agreements, lower section, in dark theme"></a> <a href="docs/screenshots/agreements-bottom-light.png"><img src="docs/screenshots/agreements-bottom-light.png" width="49%" alt="LG agreements, lower section, in light theme"></a></p>

### About

Find the app version, license and source code, plus the support QR code and [Ko-fi link](https://ko-fi.com/snapetech).

<p><a href="docs/screenshots/about-dark.png"><img src="docs/screenshots/about-dark.png" width="49%" alt="About in dark theme"></a> <a href="docs/screenshots/about-light.png"><img src="docs/screenshots/about-light.png" width="49%" alt="About in light theme"></a></p>

## Expected TV support

We expect LGPrivacyShield to support LG OLED model families B1–B6, C1–C6, and G1–G6 on webOS 6.x and webOS 22–26.

| TV generation | OLED model families | Launch webOS |
|---|---|---|
| 2021 | B1, C1, G1 | 6.x |
| 2022 | B2, C2, G2 | 22 |
| 2023 | B3, C3, G3 | 23 |
| 2024 | B4, C4, G4 | 24 |
| 2025 | B5, C5, G5 | 25 |
| 2026 | B6, C6, G6 | 26 |

The table groups models by generation and shows their launch webOS version. We expect the listed families to work across webOS 6.x and 22–26; the app selects its settings map using the TV's family and installed webOS version, so an updated TV uses its current software profile. Available controls vary by model, region, firmware, and Homebrew access. A setting appears only when the TV returns a recognized current value, and changes are verified by reading the requested value back. Physical testing has been on one C6 (`OLED77C6HUP`) running webOS 26 (firmware `43.21.79`). See the [model compatibility maps](docs/DEVICE-COMPATIBILITY.md) for details.

## Compatibility feedback

If a model is missing or a control cannot be read, choose **Prepare compatibility report** in Controls and scan the QR code. It opens GitHub's compatibility form with a report prefilled in the link. The report includes the TV model, software and firmware, profile and service access, and whether each of the 17 controls could be read. It excludes current setting values and LG agreement choices.

Add the TV's region or a menu-path observation, then submit the form to create a public issue. These owner reports give maintainers feedback across models, software versions, and regions so we can find coverage gaps and improve the model maps.

## License

LGPrivacyShield is licensed under the GNU Affero General Public License, version 3. See [LICENSE](LICENSE).
