# bignbit regression report: sandbox

**Verdict: FAILED.** 0 of 24 case(s) run passed, 24 failed, 0 mismatched and 35 skipped.

| Total | Passed | Failed | Mismatched | Skipped |
| ---: | ---: | ---: | ---: | ---: |
| 59 | 0 | 24 | 0 | 35 |

A case passes when its workflow execution succeeds and the browse image checksums in the CNM messages it produced match the reference. *Failed* counts cases whose workflow did not succeed (including timeouts and errors raised by the suite); *mismatched* counts cases whose workflow succeeded but whose results differ.

## Run details

| | |
| --- | --- |
| Started | 2026-12-21 19:43:08 UTC |
| Duration | 28m 19s |
| Maximum parallel cases | 8 |
| Venue | sandbox |
| Region | us-east-1 |
| Resource prefix | `gitc-sandbox` |
| State machine | `gitc-sandbox-BrowseImageWorkflow` |
| CMR environment | UAT |
| Deployed bignbit version | `0.10.1a3+2b489cf` |
| Suite commit | [`08370df81342`](https://github.com/nasa-gibs/bignbit/commit/08370df8134297fb3859922b850ea40b9aea5774) |
| Actions run | [50883375345](https://github.com/nasa-gibs/bignbit/actions/runs/50883375345) |

## Cases that did not pass (24)

<details>
<summary><code>GAMSSA_28km-ABOM-L4-GLOB-v01</code> / <code>20231127120000-ABOM-L4_GHRSST-SSTfnd-GAMSSA_28km-GLOB-v02.0-fv01.0</code>: comparison ERROR</summary>

Execution: `reg-GAMSSA_28km-ABOM-L4-GLOB-v01-20261221T194310-7e9`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_AQUA_L3_SST_MID-IR_8DAY_4KM_NIGHTTIME_V2019.0</code> / <code>AQUA_MODIS.20260125_20260201.L3m.8D.SST4.sst4.4km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_AQUA_L3_SST_MID-IR_8DAY_4KM_NIGHTTIME_V2019_0-20261221T194310-3c0`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_AQUA_L3_SST_MID-IR_8DAY_9KM_NIGHTTIME_V2019.0</code> / <code>AQUA_MODIS.20250720_20250727.L3m.8D.SST4.sst4.9km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_AQUA_L3_SST_MID-IR_8DAY_9KM_NIGHTTIME_V2019_0-20261221T194310-7a2`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_AQUA_L3_SST_MID-IR_DAILY_4KM_NIGHTTIME_V2019.0</code> / <code>AQUA_MODIS.20260604.L3m.DAY.SST4.sst4.4km.NRT</code>: comparison ERROR</summary>

Execution: `reg-MODIS_AQUA_L3_SST_MID-IR_DAILY_4KM_NIGHTTIME_V2019_0-20261221T194310-892`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_AQUA_L3_SST_THERMAL_8DAY_4KM_NIGHTTIME_V2019.0</code> / <code>AQUA_MODIS.20250720_20250727.L3m.8D.NSST.sst.4km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_AQUA_L3_SST_THERMAL_8DAY_4KM_NIGHTTIME_V2019_0-20261221T194310-4b4`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_AQUA_L3_SST_THERMAL_8DAY_9KM_DAYTIME_V2019.0</code> / <code>AQUA_MODIS.20250720_20250727.L3m.8D.SST.sst.9km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_AQUA_L3_SST_THERMAL_8DAY_9KM_DAYTIME_V2019_0-20261221T194310-3b9`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_AQUA_L3_SST_THERMAL_DAILY_4KM_NIGHTTIME_V2019.0</code> / <code>AQUA_MODIS.20260604.L3m.DAY.NSST.sst.4km.NRT</code>: comparison ERROR</summary>

Execution: `reg-MODIS_AQUA_L3_SST_THERMAL_DAILY_4KM_NIGHTTIME_V2019_0-20261221T194310-1e0`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_AQUA_L3_SST_THERMAL_DAILY_9KM_DAYTIME_V2019.0</code> / <code>AQUA_MODIS.20260604.L3m.DAY.SST.sst.9km.NRT</code>: comparison ERROR</summary>

Execution: `reg-MODIS_AQUA_L3_SST_THERMAL_DAILY_9KM_DAYTIME_V2019_0-20261221T194310-115`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_TERRA_L3_SST_MID-IR_8DAY_4KM_NIGHTTIME_V2019.0</code> / <code>TERRA_MODIS.20260125_20260201.L3m.8D.SST4.sst4.4km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_TERRA_L3_SST_MID-IR_8DAY_4KM_NIGHTTIME_V2019_0-20261221T194420-b89`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_TERRA_L3_SST_MID-IR_8DAY_9KM_NIGHTTIME_V2019.0</code> / <code>TERRA_MODIS.20250720_20250727.L3m.8D.SST4.sst4.9km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_TERRA_L3_SST_MID-IR_8DAY_9KM_NIGHTTIME_V2019_0-20261221T194420-9f7`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_TERRA_L3_SST_MID-IR_DAILY_4KM_NIGHTTIME_V2019.0</code> / <code>TERRA_MODIS.20260604.L3m.DAY.SST4.sst4.4km.NRT</code>: comparison ERROR</summary>

Execution: `reg-MODIS_TERRA_L3_SST_MID-IR_DAILY_4KM_NIGHTTIME_V2019_0-20261221T194420-9eb`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_TERRA_L3_SST_THERMAL_8DAY_4KM_NIGHTTIME_V2019.0</code> / <code>TERRA_MODIS.20250720_20250727.L3m.8D.NSST.sst.4km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_TERRA_L3_SST_THERMAL_8DAY_4KM_NIGHTTIME_V2019_0-20261221T194420-742`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_TERRA_L3_SST_THERMAL_8DAY_9KM_DAYTIME_V2019.0</code> / <code>TERRA_MODIS.20250720_20250727.L3m.8D.SST.sst.9km</code>: comparison ERROR</summary>

Execution: `reg-MODIS_TERRA_L3_SST_THERMAL_8DAY_9KM_DAYTIME_V2019_0-20261221T194420-f99`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_TERRA_L3_SST_THERMAL_DAILY_4KM_NIGHTTIME_V2019.0</code> / <code>TERRA_MODIS.20260604.L3m.DAY.NSST.sst.4km.NRT</code>: comparison ERROR</summary>

Execution: `reg-MODIS_TERRA_L3_SST_THERMAL_DAILY_4KM_NIGHTTIME_V2019_0-20261221T194430-4bb`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MODIS_TERRA_L3_SST_THERMAL_DAILY_9KM_DAYTIME_V2019.0</code> / <code>TERRA_MODIS.20260604.L3m.DAY.SST.sst.9km.NRT</code>: comparison ERROR</summary>

Execution: `reg-MODIS_TERRA_L3_SST_THERMAL_DAILY_9KM_DAYTIME_V2019_0-20261221T194430-578`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MUR-JPL-L4-GLOB-v4.1</code> / <code>20260309090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1</code>: comparison ERROR</summary>

Execution: `reg-MUR-JPL-L4-GLOB-v4_1-20261221T194431-54c`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>MUR25-JPL-L4-GLOB-v04.2</code> / <code>20260317090000-JPL-L4_GHRSST-SSTfnd-MUR25-GLOB-v02.0-fv04.2</code>: comparison ERROR</summary>

Execution: `reg-MUR25-JPL-L4-GLOB-v04_2-20261221T194451-6e5`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>NISAR_L2_GCOV_BETA_V1</code> / <code>NISAR_L2_PR_GCOV_023_165_D_132_4005_SHSH_A_20260625T161727_20260625T161803_P05023_N_F_J_001</code>: comparison ERROR</summary>

Execution: `reg-NISAR_L2_GCOV_BETA_V1-20261221T194451-92f`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>OPERA_L3_DSWX-HLS_V1</code> / <code>OPERA_L3_DSWx-HLS_T32VMJ_20250920T103741Z_20250922T082308Z_S2A_30_v1.0</code>: comparison ERROR</summary>

Execution: `reg-OPERA_L3_DSWX-HLS_V1-20261221T194451-c4b`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>OPERA_L3_DSWX-S1_V1</code> / <code>OPERA_L3_DSWx-S1_T30UXE_20251013T061500Z_20251120T104002Z_S1A_30_v1.0</code>: comparison ERROR</summary>

Execution: `reg-OPERA_L3_DSWX-S1_V1-20261221T194451-44c`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>PREFIRE_SAT2_2B-FLX</code> / <code>PREFIRE_SAT2_2B-FLX_S07_R00_20210721044449_03042.nc.G00.tif</code>: comparison ERROR</summary>

Execution: `reg-PREFIRE_SAT2_2B-FLX-20261221T194451-489`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>SMAP_JPL_L3_SSS_CAP_8DAY-RUNNINGMEAN_V5</code> / <code>SMAP_L3_SSS_20250528_8DAYS_V5.0</code>: comparison ERROR</summary>

Execution: `reg-SMAP_JPL_L3_SSS_CAP_8DAY-RUNNINGMEAN_V5-20261221T194501-6db`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>TEMPO_NO2_L3</code> / <code>TEMPO_NO2_L3_V04_20260520T010534Z_S014.nc</code>: comparison ERROR</summary>

Execution: `reg-TEMPO_NO2_L3-20261221T194501-846`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

<details>
<summary><code>TEMPO_O3TOT_L2</code> / <code>TEMPO_O3TOT_L2_V04_20260525T102504Z_S001G01.nc</code>: comparison ERROR</summary>

Execution: `reg-TEMPO_O3TOT_L2-20261221T194521-41c`

```text
AttributeError: 'str' object has no attribute 'get'
```

</details>

## Results

| Collection | Granule UR | Workflow | Comparison | Duration |
| --- | --- | --- | --- | ---: |
| `GAMSSA_28km-ABOM-L4-GLOB-v01` | `20231127120000-ABOM-L4_GHRSST-SSTfnd-GAMSSA_28km-GLOB-v02.0-fv01.0` | SUCCEEDED | **ERROR** | 1m 11s |
| `MODIS_AQUA_L3_SST_MID-IR_8DAY_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260125_20260201.L3m.8D.SST4.sst4.4km` | SUCCEEDED | **ERROR** | 1m 21s |
| `MODIS_AQUA_L3_SST_MID-IR_8DAY_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20250720_20250727.L3m.8D.SST4.sst4.9km` | SUCCEEDED | **ERROR** | 1m 11s |
| `MODIS_AQUA_L3_SST_MID-IR_ANNUAL_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20230101_20231231.L3m.YR.SST4.sst4.4km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_MID-IR_ANNUAL_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20230101_20231231.L3m.YR.SST4.sst4.9km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_MID-IR_DAILY_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260604.L3m.DAY.SST4.sst4.4km.NRT` | SUCCEEDED | **ERROR** | 1m 21s |
| `MODIS_AQUA_L3_SST_MID-IR_DAILY_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260604.L3m.DAY.SST4.sst4.9km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_MID-IR_MONTHLY_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260501_20260531.L3m.MO.SST4.sst4.4km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_MID-IR_MONTHLY_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260501_20260531.L3m.MO.SST4.sst4.9km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_8DAY_4KM_DAYTIME_V2019.0` | `AQUA_MODIS.20250720_20250727.L3m.8D.SST.sst.4km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_8DAY_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20250720_20250727.L3m.8D.NSST.sst.4km` | SUCCEEDED | **ERROR** | 1m 21s |
| `MODIS_AQUA_L3_SST_THERMAL_8DAY_9KM_DAYTIME_V2019.0` | `AQUA_MODIS.20250720_20250727.L3m.8D.SST.sst.9km` | SUCCEEDED | **ERROR** | 1m 11s |
| `MODIS_AQUA_L3_SST_THERMAL_8DAY_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20250720_20250727.L3m.8D.NSST.sst.9km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_ANNUAL_4KM_DAYTIME_V2019.0` | `AQUA_MODIS.20230101_20231231.L3m.YR.SST.sst.4km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_ANNUAL_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20230101_20231231.L3m.YR.NSST.sst.4km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_ANNUAL_9KM_DAYTIME_V2019.0` | `AQUA_MODIS.20230101_20231231.L3m.YR.SST.sst.9km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_ANNUAL_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20230101_20231231.L3m.YR.NSST.sst.9km` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_DAILY_4KM_DAYTIME_V2019.0` | `AQUA_MODIS.20260604.L3m.DAY.SST.sst.4km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_DAILY_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260604.L3m.DAY.NSST.sst.4km.NRT` | SUCCEEDED | **ERROR** | 1m 11s |
| `MODIS_AQUA_L3_SST_THERMAL_DAILY_9KM_DAYTIME_V2019.0` | `AQUA_MODIS.20260604.L3m.DAY.SST.sst.9km.NRT` | SUCCEEDED | **ERROR** | 1m 11s |
| `MODIS_AQUA_L3_SST_THERMAL_DAILY_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260604.L3m.DAY.NSST.sst.9km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_MONTHLY_4KM_DAYTIME_V2019.0` | `AQUA_MODIS.20260501_20260531.L3m.MO.SST.sst.4km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_MONTHLY_4KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260501_20260531.L3m.MO.NSST.sst.4km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_MONTHLY_9KM_DAYTIME_V2019.0` | `AQUA_MODIS.20260501_20260531.L3m.MO.SST.sst.9km.NRT` | SKIPPED | - | - |
| `MODIS_AQUA_L3_SST_THERMAL_MONTHLY_9KM_NIGHTTIME_V2019.0` | `AQUA_MODIS.20260501_20260531.L3m.MO.NSST.sst.9km.NRT` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_MID-IR_8DAY_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20260125_20260201.L3m.8D.SST4.sst4.4km` | SUCCEEDED | **ERROR** | 31s |
| `MODIS_TERRA_L3_SST_MID-IR_8DAY_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20250720_20250727.L3m.8D.SST4.sst4.9km` | SUCCEEDED | **ERROR** | 31s |
| `MODIS_TERRA_L3_SST_MID-IR_ANNUAL_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20230101_20231231.L3m.YR.SST4.sst4.4km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_MID-IR_ANNUAL_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20230101_20231231.L3m.YR.SST4.sst4.9km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_MID-IR_DAILY_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20260604.L3m.DAY.SST4.sst4.4km.NRT` | SUCCEEDED | **ERROR** | 30s |
| `MODIS_TERRA_L3_SST_MID-IR_DAILY_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20260604.L3m.DAY.SST4.sst4.9km.NRT` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_MID-IR_MONTHLY_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20250701_20250731.L3m.MO.SST4.sst4.4km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_MID-IR_MONTHLY_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20250701_20250731.L3m.MO.SST4.sst4.9km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_8DAY_4KM_DAYTIME_V2019.0` | `TERRA_MODIS.20250720_20250727.L3m.8D.SST.sst.4km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_8DAY_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20250720_20250727.L3m.8D.NSST.sst.4km` | SUCCEEDED | **ERROR** | 30s |
| `MODIS_TERRA_L3_SST_THERMAL_8DAY_9KM_DAYTIME_V2019.0` | `TERRA_MODIS.20250720_20250727.L3m.8D.SST.sst.9km` | SUCCEEDED | **ERROR** | 30s |
| `MODIS_TERRA_L3_SST_THERMAL_8DAY_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20250720_20250727.L3m.8D.NSST.sst.9km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_ANNUAL_4KM_DAYTIME_V2019.0` | `TERRA_MODIS.20230101_20231231.L3m.YR.SST.sst.4km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_ANNUAL_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20230101_20231231.L3m.YR.NSST.sst.4km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_ANNUAL_9KM_DAYTIME_V2019.0` | `TERRA_MODIS.20230101_20231231.L3m.YR.SST.sst.9km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_ANNUAL_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20230101_20231231.L3m.YR.NSST.sst.9km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_DAILY_4KM_DAYTIME_V2019.0` | `TERRA_MODIS.20260604.L3m.DAY.SST.sst.4km.NRT` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_DAILY_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20260604.L3m.DAY.NSST.sst.4km.NRT` | SUCCEEDED | **ERROR** | 30s |
| `MODIS_TERRA_L3_SST_THERMAL_DAILY_9KM_DAYTIME_V2019.0` | `TERRA_MODIS.20260604.L3m.DAY.SST.sst.9km.NRT` | SUCCEEDED | **ERROR** | 30s |
| `MODIS_TERRA_L3_SST_THERMAL_DAILY_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20260604.L3m.DAY.NSST.sst.9km.NRT` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_MONTHLY_4KM_DAYTIME_V2019.0` | `TERRA_MODIS.20250701_20250731.L3m.MO.SST.sst.4km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_MONTHLY_4KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20250701_20250731.L3m.MO.NSST.sst.4km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_MONTHLY_9KM_DAYTIME_V2019.0` | `TERRA_MODIS.20250701_20250731.L3m.MO.SST.sst.9km` | SKIPPED | - | - |
| `MODIS_TERRA_L3_SST_THERMAL_MONTHLY_9KM_NIGHTTIME_V2019.0` | `TERRA_MODIS.20250701_20250731.L3m.MO.NSST.sst.9km` | SKIPPED | - | - |
| `MUR-JPL-L4-GLOB-v4.1` | `20260309090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1` | SUCCEEDED | **ERROR** | 6m 42s |
| `MUR25-JPL-L4-GLOB-v04.2` | `20260317090000-JPL-L4_GHRSST-SSTfnd-MUR25-GLOB-v02.0-fv04.2` | SUCCEEDED | **ERROR** | 41s |
| `NISAR_L2_GCOV_BETA_V1` | `NISAR_L2_PR_GCOV_023_165_D_132_4005_SHSH_A_20260625T161727_20260625T161803_P05023_N_F_J_001` | SUCCEEDED | **ERROR** | 26m 37s |
| `OPERA_L3_DSWX-HLS_V1` | `OPERA_L3_DSWx-HLS_T32VMJ_20250920T103741Z_20250922T082308Z_S2A_30_v1.0` | SUCCEEDED | **ERROR** | 30s |
| `OPERA_L3_DSWX-S1_V1` | `OPERA_L3_DSWx-S1_T30UXE_20251013T061500Z_20251120T104002Z_S1A_30_v1.0` | SUCCEEDED | **ERROR** | 30s |
| `PREFIRE_SAT2_2B-FLX` | `PREFIRE_SAT2_2B-FLX_S07_R00_20210721044449_03042.nc.G00.tif` | SUCCEEDED | **ERROR** | 50s |
| `SMAP_JPL_L3_SSS_CAP_8DAY-RUNNINGMEAN_V5` | `SMAP_L3_SSS_20250528_8DAYS_V5.0` | SUCCEEDED | **ERROR** | 41s |
| `SMAP_JPL_L3_SSS_CAP_MONTHLY_V5` | `SMAP_L3_SSS_202312_MONTHLY_V5.0` | SKIPPED | - | - |
| `TEMPO_NO2_L3` | `TEMPO_NO2_L3_V04_20260520T010534Z_S014.nc` | SUCCEEDED | **ERROR** | 1m 21s |
| `TEMPO_O3TOT_L2` | `TEMPO_O3TOT_L2_V04_20260525T102504Z_S001G01.nc` | SUCCEEDED | **ERROR** | 1m 51s |
