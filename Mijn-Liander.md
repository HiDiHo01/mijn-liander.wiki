# Mijn Liander

The **Mijn Liander** integration brings your Liander energy account into [[Home Assistant](https://www.home-assistant.io/)](https://www.home-assistant.io/), allowing you to monitor the information available through your Mijn Liander account directly from your smart home dashboard.

## Features

- **Electricity monitoring:** Access available electricity contract and meter-related information.
- **Gas monitoring:** Access gas-related information when your account has an active gas contract.
- **Automatic entity management:** Gas entities are created or removed according to the gas contract status reported by your account.
- **Home Assistant integration:** Manage the integration through the standard Home Assistant integration configuration interface.

The available entities depend on your account, contracts, and the data provided by Liander.

## Installation

The recommended installation method is [[HACS](https://hacs.xyz/)](https://hacs.xyz/).

1. Open HACS in Home Assistant.
2. Find **Mijn Liander** and download the integration.
3. Restart Home Assistant.
4. Navigate to **Settings → Devices & services → Add integration**.
5. Search for **Mijn Liander** and follow the setup instructions.

See the [[repository README](https://github.com/HiDiHo01/mijn-liander#install-via-hacs)](https://github.com/HiDiHo01/mijn-liander#install-via-hacs) for detailed installation instructions, including manual installation.

## Configuration

After installation, add the integration through **Settings → Devices & services → Add integration** and select **Mijn Liander**. Follow the prompts to authenticate with your Mijn Liander account.

The integration retrieves the information available to your account. Gas-related entities are provided only when an active gas contract is detected.

## Troubleshooting

If the integration does not load correctly or expected entities are missing:

- Verify that your Mijn Liander account is accessible.
- Check whether the relevant electricity or gas contract is active.
- Review the Home Assistant logs for errors related to `mijn_liander`.
- Check the repository for known issues and fixes.

Report bugs or request improvements through [[GitHub Issues](https://github.com/HiDiHo01/mijn-liander/issues)](https://github.com/HiDiHo01/mijn-liander/issues).

## Support and development

- **Source code:** [[HiDiHo01/mijn-liander](https://github.com/HiDiHo01/mijn-liander)](https://github.com/HiDiHo01/mijn-liander)
- **Issue tracker:** [[GitHub Issues](https://github.com/HiDiHo01/mijn-liander/issues)](https://github.com/HiDiHo01/mijn-liander/issues)
- **Installation guide:** [[Repository README](https://github.com/HiDiHo01/mijn-liander#install-via-hacs)](https://github.com/HiDiHo01/mijn-liander#install-via-hacs)

Contributions, bug reports, and suggestions are welcome.