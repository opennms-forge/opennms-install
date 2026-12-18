![Alt](https://repobeats.axiom.co/api/embed/4b0810273f8add2b2bb65098f840a29d66932b70.svg "Repobeats analytics image")

# 🚀 OpenNMS Quick Installer ✨

[![Integration Tests](https://github.com/opennms-forge/opennms-install/actions/workflows/integration-tests.yml/badge.svg)](https://github.com/opennms-forge/opennms-install/actions/workflows/integration-tests.yml)
[![Mirrors](https://github.com/opennms-forge/opennms-install/actions/workflows/mirrors.yml/badge.svg)](https://github.com/opennms-forge/opennms-install/actions/workflows/mirrors.yml)
[![Latest release](https://img.shields.io/github/v/release/opennms-forge/opennms-install)](https://github.com/opennms-forge/opennms-install/releases/latest)
[![License](https://img.shields.io/github/license/opennms-forge/opennms-install)](LICENSE)
[![OpenNMS Horizon](https://img.shields.io/badge/OpenNMS_Horizon-37-4c9d45)](https://docs.opennms.com/horizon/37/releasenotes/whatsnew.html)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-19-336791)](https://docs.opennms.com/horizon/37/deployment/core/system-requirements.html)

This script is a convenient bootstrap script to install OpenNMS on Debian or CentOS systems.
The script executes the steps documented in [Installation and Configuration guide](https://docs.opennms.com/horizon/latest/deployment/core/install.html).

The scripts install a certified combination, shown in the badges above: the pinned OpenNMS Horizon major and PostgreSQL version are what the CI matrix validates.
The package repositories keep only the newest Horizon release, so the scripts install the newest release of the pinned major.
The certified combo is tested on, each on x86_64 and arm64:

* Ubuntu 24.04 (Noble Numbat)
* Ubuntu 26.04 (Resolute Raccoon)
* Debian 13 (Trixie)
* CentOS Stream 9/10
* Rocky Linux 9/10
* AlmaLinux 9/10

PostgreSQL 19 is newer than the range Horizon documents (14.x to 18.x).
The installer pins it on purpose so you can test it early.
Horizon's installer rejects PostgreSQL 19, so the scripts skip its database version check with `install -Q`.
Report what you find in the [issue tracker](https://github.com/opennms-forge/opennms-install/issues).

The OpenNMS package repositories ship arm64 builds of all native packages (jrrd2, jicmp, jicmp6), so the scripts work unmodified on both architectures; the CI matrix verifies every distro on both.

[![asciicast](docs/asciicast.svg)](https://asciinema.org/a/dCzY67dR6Ph07X2XLEdoGe9FC)

💁‍♀️ If you want to learn in detail, take a look at the deployment section in our documentation for [OpenNMS Horizon](https://docs.opennms.com/horizon/latest/) or [OpenNMS Meridian](https://docs.opennms.com/meridian/latest/).
We have also started to work on Ansible roles for the Ubuntu-based operating systems, which you can find at https://github.com/opennms-forge/ansible-opennms.

## 🎯 Scope

* Bootstrap a single-node OpenNMS system on RPM or DEB-based systems quickly with the newest stable release of the certified Horizon major shown in the badges.
* Installation procedure follows best practices from our official docs.
* Scripts can't be used to upgrade an existing installations.
* Scripts don't configure or install Minions, Sentinels, or distributed time series storage like Prometheus, Mimir, Thanos or Cortex.
* Users can use the installed system to learn and investigate how to configure OpenNMS Horizon.

## 🏆 Goal

* Give people a way to install OpenNMS Horizon on their system to get familiar with OpenNMS Horizon quickly on a bare metal system or a virtual machine.
* Remove the need to know Docker or Ansible to quickly bootstrap an OpenNMS Horizon system.
* Keep it simple and support operating systems based on official packages using RPM and DEB.

## 🕹️ Usage

Download the script for your distro family from the latest release and run it.

On an RPM-based system (AlmaLinux, Rocky Linux, CentOS Stream 9/10):

```bash
curl -fsSLO https://github.com/opennms-forge/opennms-install/releases/latest/download/bootstrap-yum.sh
sudo bash bootstrap-yum.sh
```

On a DEB-based system (Debian, Ubuntu):

```bash
curl -fsSLO https://github.com/opennms-forge/opennms-install/releases/latest/download/bootstrap-debian.sh
sudo bash bootstrap-debian.sh
```

Optionally, verify the download against the release checksums before running it:

```bash
curl -fsSLO https://github.com/opennms-forge/opennms-install/releases/latest/download/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

For full signature and provenance verification with cosign, see [Verifying artifacts](RELEASING.md#verifying-artifacts) in RELEASING.md.

## 👋 Say hello
You are very welcome to join us to make this repo a better place.
You can find us at:

* Public OpenNMS [Mattermost Chat](https://chat.opennms.com/opennms/channels/opennms-discussion)
* If you have longer discussions to share ideas, use our [OpenNMS Discourse](https://opennms.discourse.group) and tag your post with `opennms-installer`

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute, [SUPPORT.md](SUPPORT.md) for where to ask questions, and [RELEASING.md](RELEASING.md) for how releases are cut.

## 📜 License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
