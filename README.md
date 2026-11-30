# MMM-GoodWe

A solar monitoring module for MagicMirror² that integrates with GoodWe SEMS and SEMS+ to display solar power production, energy statistics, inverter information and alarm notifications.

**Version: v12.1.1**

## Features

- GoodWe SEMS+ API integration.
- Compact solar monitoring dashboard.
- Current combined solar power production.
- Individual inverter power production.
- Inverter production indicators based on rated power.
- Daily, weekly, monthly, yearly and lifetime energy statistics.
- Daily and lifetime energy production per inverter.
- Display of the three most recent alarm entries from the received alarm list.
- Independent solar data and alarm polling intervals.
- Secure server-side credential management.
- Support for the classic gauge-based layout.
- Custom gauge colors for the classic layout.
- Improved API error reporting and individual energy request error handling.

## Requirements

- A [MagicMirror²](https://github.com/MagicMirrorOrg/MagicMirror) installation.
- A GoodWe SEMS Portal account.
- A valid GoodWe power station ID.
- Node.js with native fetch support (Node.js 18 or later recommended for this module; follow the requirements of your MagicMirror² version).

## Installation

Navigate to your MagicMirror modules directory:

```bash
cd ~/MagicMirror/modules
```

Clone the repository:

```bash
git clone https://github.com/marcovanwoudenberg/MMM-GoodWe.git
```

Configure your GoodWe credentials and add the module to your MagicMirror configuration as described below.

## Secure Credentials

GoodWe account credentials should be provided through environment variables instead of being stored in the client-side MagicMirror configuration.

### Environment variables

| Variable | Description |
|---|---|
| `GOODWE_USERNAME` | GoodWe account email address |
| `GOODWE_PASSWORD` | GoodWe account password |
| `GOODWE_SEMSPLUS_UUID` | UUID used by the SEMS+ authentication and API requests |

### Create an environment file

```bash
mkdir -p ~/.config/magicmirror
nano ~/.config/magicmirror/goodwe.env
```

Add your credentials:

```bash
GOODWE_USERNAME="your-email@example.com"
GOODWE_PASSWORD="your-password"
```

The module also supports `GOODWE_SEMSPLUS_UUID`. If your SEMS+ setup requires an explicitly configured UUID, add the appropriate value to the same environment file.

Protect the environment file:

```bash
chmod 600 ~/.config/magicmirror/goodwe.env
```

Load the environment variables before starting MagicMirror:

```bash
set -a
source ~/.config/magicmirror/goodwe.env
set +a
```

When using PM2 or another process manager, make sure these environment variables are available to the MagicMirror process.

**Important:** Never commit your credentials, authentication tokens or environment files to Git.

## Configuration

Add the module to your MagicMirror `config/config.js` file.

### Recommended SEMS+ dashboard configuration

```javascript
{
    module: "MMM-GoodWe",
    position: "bottom_right",
    config: {
        powerstationId: "your-powerstation-id",
        totalCapacity: 5600,
        updateIntervalMinutes: 5,
        dashboardLayout: true,
        basicHeader: false
    }
},
```

Replace `your-powerstation-id` with your own GoodWe power station ID and adjust `totalCapacity` to match your installation in watts.

### Classic dashboard configuration

The original gauge-based layout remains available.

```javascript
{
    module: "MMM-GoodWe",
    position: "bottom_right",
    config: {
        powerstationId: "your-powerstation-id",
        totalCapacity: 5600,
        updateIntervalMinutes: 5,
        dashboardLayout: false,
        basicHeader: false,
        showInverterGauges: true,
        showBottomTotalGauge: true,
        showInterverDetail: true,
        enableCustomGaugeColors: false,
        customGaugeColors: {
            innerCircleColor: "#3a455e",
            outerCircleColor: "transparent",
            currentValueRingColor: "green"
        }
    }
},
```

Some classic layout elements depend on the availability of SEMS+ power data.

## Configuration Options

| Option | Default | Description |
|---|---|---|
| `powerstationId` | Not set | GoodWe power station ID. |
| `totalCapacity` | Set explicitly | Total installation capacity in watts. |
| `dashboardLayout` | `true` | Enables the SEMS+ dashboard. Set to `false` for the classic layout. |
| `refInterval` | `300000` | Solar data refresh interval in milliseconds. |
| `updateIntervalMinutes` | Not set | Overrides the solar refresh interval when set to 1 or higher. |
| `basicHeader` | `false` | Enables the standard GoodWe PV module header. |
| `showInverterGauges` | Not set | Enables classic inverter gauges when SEMS+ power data is unavailable. |
| `showBottomTotalGauge` | Not set | Enables the classic total power gauge, subject to the applicable rendering conditions. |
| `showInterverDetail` | Not set | Enables classic inverter details when SEMS+ power data is unavailable. |
| `enableCustomGaugeColors` | Not set | Enables custom colors for classic gauges. |
| `customGaugeColors` | Not set | Defines custom gauge colors. |

The original spelling of `showInterverDetail` is retained for backwards compatibility.

### Custom Gauge Colors

The following properties are supported when `enableCustomGaugeColors` is enabled:

| Property | Description |
|---|---|
| `innerCircleColor` | Background color of the inner gauge circle. |
| `outerCircleColor` | Background color of the outer gauge ring. |
| `currentValueRingColor` | Color representing the current production value. |

These settings apply to the classic gauge-based layout.

## SEMS+ Dashboard

The SEMS+ dashboard is enabled by default and provides a compact overview of solar production and inverter information.

### Power Monitoring

- Current combined solar power.
- Current power per inverter.
- Automatic display in watts or kilowatts.
- Production indicators relative to inverter rated power.

### Energy Monitoring

The following energy production periods are supported:

| Period | Unit |
|---|---|
| Today | kWh |
| This week | kWh |
| This month | kWh |
| This year | kWh |
| Lifetime | kWh |

Daily and lifetime production values are also displayed individually for each inverter.

Since v12.1.1, the module retrieves energy counters using separate SEMS+ telecounting requests. This resolves API error A0400 encountered when requesting all energy groups together.

Unavailable energy values are displayed as a dash instead of being presented as zero production.

### Alarm Monitoring

The dashboard displays up to three alarm entries, including:

- Alarm description.
- Alarm timestamp, when available.
- Number of displayed alarm entries.

If no alarm entries have been received, the dashboard displays a corresponding message. This does not necessarily confirm that the installation is free of faults.

Alarm monitoring is independent of the solar data refresh interval.

### Refresh Intervals

| Data | Default interval | Configurable |
|---|---|---|
| Solar power and energy | 5 minutes | Yes |
| Alarm monitoring | 5 minutes | No |

Use `updateIntervalMinutes` to configure the solar data refresh interval.

## Additional Options

The `goodwe-options.json` file allows additional information fields to be enabled or disabled in the classic layout.

To enable or disable a field, change its `enabled` property to `true` or `false`.

Available field definitions include:

- Device name.
- Serial number.
- Checkcode.
- Indoor temperature.

The availability of individual values depends on the inverter and API response.

Restart MagicMirror after changing this file.

## Updating

Before updating, make sure any local modifications have been committed or backed up.

```bash
cd ~/MagicMirror/modules/MMM-GoodWe
git status
git pull --ff-only
```

Restart MagicMirror after updating.

For installations using PM2 with a process named `mm`:

```bash
pm2 restart mm
```

No configuration changes are required when upgrading from v12.1 to v12.1.1.

## Troubleshooting

### Authentication fails

- Verify your GoodWe username and password.
- Verify that the environment variables are available to the MagicMirror process.
- Check your SEMS+ UUID configuration if applicable.
- Restart MagicMirror after changing credentials.

### No inverter data is displayed

- Verify your power station ID.
- Check whether your inverters are visible in the GoodWe SEMS Portal.
- Verify your internet connection.
- Check the MagicMirror server logs for API errors.

### Energy counters are missing

- Make sure MMM-GoodWe v12.1.1 or later is installed.
- Allow the next solar data refresh to complete.
- Check the server logs for individual energy request failures.

Energy request errors are logged with the following identifiers:

```text
[SEMS-PLUS][ENERGY-REQUEST]
[SEMS-PLUS][ENERGY-V10]
```

### Viewing logs

For installations using PM2 with a process named `mm`:

```bash
pm2 logs mm --lines 80 --nostream
```

Never include passwords, authentication tokens or other sensitive account information when reporting an issue.

## Tested Environment

The v12.1.1 energy counter fix was functionally tested using:

- Raspberry Pi 4.
- MagicMirror² v2.38.0.
- Node.js v22.
- PM2.
- GoodWe GW1500XS inverter.
- GoodWe GW3000D inverter.

Compatibility with other GoodWe inverter models has not been independently verified.

## Known Limitations

- The SEMS+ dashboard currently uses Dutch labels and Dutch number formatting.
- The dashboard contains model-specific fallback labels for the first two inverters.
- Some classic layout elements depend on the availability of SEMS+ data.
- Alarm polling currently uses a fixed five-minute interval.
- Email alarm notifications are not currently supported.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history, bug fixes and improvements.

## Credits

This project is based on the original [MMM-GoodWe](https://github.com/hugoz7/MMM-GoodWe) module developed by [hugoz7](https://github.com/hugoz7).

Further development and SEMS+ integration by [marcovanwoudenberg](https://github.com/marcovanwoudenberg).

## Disclaimer

This module is an independent community project and is not officially affiliated with GoodWe.

The availability and functionality of the module depend on the GoodWe SEMS and SEMS+ APIs. Changes to these APIs may affect module functionality.