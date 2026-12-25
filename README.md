# SolarROI Studio Free for Windows

Compare solar power, battery storage and grid electricity for a GPU workload over the next 12 months. The desktop app uses English and USD. Free requires no account.

[Download V3.exe](https://github.com/guiyangyu/solarroi-studio/releases/download/v3.0.0/V3.exe) · [Release notes and checksum](https://github.com/guiyangyu/solarroi-studio/releases/tag/v3.0.0)

![SolarROI Studio Free workspace with Energy and Earnings available](workspace.png)

## First forecast

1. Download **V3.exe** from Releases. This portable Windows build uses .NET Framework 4.8 and is unsigned. Compare the output of `Get-FileHash .\V3.exe -Algorithm SHA256` in PowerShell with **SHA256SUMS.txt**.
2. Open **01 Energy & Earnings**. Choose a city and set **Grid price** to your own electricity tariff. The starting $0.10/kWh is an example.
3. Set GPU model, quantity and power. Add groups to the GPU library to combine models. When the library contains groups, only those groups count toward the forecast.
4. Choose PV capacity, losses, storage and operating hours. Select **Earnings & data** to compare your custom setup, the recommendation and grid-only operation. Use **Workspace** to return.

## Editions

| Plan | Modules | Availability |
| --- | --- | --- |
| Free | 01 Energy & Earnings | Available now |
| Pro | 01 and 02 System Design | Planned |
| Max | 01, 02 and 03 Investment & Payback | Planned |

Only 01 ships with this release. The other cards are placeholders. The displayed annual prices are proposals. There is no checkout or subscription in this build.

## How to read the results

Net earnings deduct purchased electricity from estimated GPU revenue. Equipment, construction, financing and taxes are excluded. Battery savings are included in net earnings. The separate cumulative storage chart isolates the difference from the same PV installation without storage.

A 5% monthly decline multiplies the preceding period's daily revenue by 0.95. Each period uses its own duration. Historical solar averages and GPU estimates cannot predict actual earnings. The app only calculates estimates and does not mine cryptocurrency.

## Data and privacy

- The app includes monthly hourly averages derived from 2023–2025 [NASA POWER](https://power.larc.nasa.gov/) data and filtered city records with search aliases from [GeoNames](https://www.geonames.org/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Opening 01 requests GPU estimates from [Hashrate.no](https://hashrate.no/gpus). The app requests updates hourly while running and when you change or refresh a GPU profile. Requests can identify the selected hardware and coin. Estimates may become stale or unavailable. You can enter daily earnings and power manually.
- GPU groups and settings are stored locally under `%LOCALAPPDATA%\SolarROI-Studio-Free`. The app reuses Free settings and may import compatible legacy GPU and solar settings on first use. Close the workspace to exit.
- This repository hosts downloads and documentation. To report an issue, describe the steps and your Windows version. Remove personal data from screenshots.
