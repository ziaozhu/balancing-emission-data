# Model Input Data for 12 Representative Days

## Dataset Information

### Dataset Overview

This dataset contains all model input data corresponding to the 12 representative days used in the study. It includes provincial-level power generation and energy storage capacities, capacity expansion potential, hourly wind and solar capacity factors, and electricity demand data for 30 provinces in China.

### Methodology & Sources

The dataset was compiled and processed from multiple authoritative sources. Data on existing power generation and energy storage capacities, as well as net interprovincial electricity transmission, were obtained from the China Electricity Council and the National Energy Administration of China. Capacity expansion potential and hourly renewable energy capacity factor data were collected from published literature. Provincial electricity demand data were obtained from the National Development and Reform Commission. Detailed information on data sources, processing procedures, and assumptions can be found in the associated research article.

## Data Files

| File | Description |
| --- | --- |
| `input_data_12d_2025.xlsx` | Model input data for the 12 representative days in 2025. |
| `input_data_12d_2030.xlsx` | Model input data for the 12 representative days in 2030. |
| `input_data_12d_2035.xlsx` | Model input data for the 12 representative days in 2035. |

Each workbook contains the following sheets: `exist`, `thermal`, `potential`, `power_output`, `RPS`, `load`, `cf_pv`, and `cf_wind`.

## Data Description

### Abbreviation

| Abbreviation | Province |
| --- | --- |
| BJ | Beijing |
| TJ | Tianjin |
| HE | Hebei |
| SX | Shanxi |
| NM | Inner Mongolia |
| LN | Liaoning |
| JL | Jilin |
| HL | Heilongjiang |
| SH | Shanghai |
| JS | Jiangsu |
| ZJ | Zhejiang |
| AH | Anhui |
| FJ | Fujian |
| JX | Jiangxi |
| SD | Shandong |
| HA | Henan |
| HB | Hubei |
| HN | Hunan |
| GD | Guangdong |
| GX | Guangxi |
| HI | Hainan |
| CQ | Chongqing |
| SC | Sichuan |
| GZ | Guizhou |
| YN | Yunnan |
| XZ | Xizang (Tibet) |
| SN | Shaanxi |
| GS | Gansu |
| QH | Qinghai |
| NX | Ningxia |
| XJ | Xinjiang |

### Variable Description

| Sheet Name | Column Name | Description |
| --- | --- | --- |
| exist | wind_exist | installed capacity of wind power, MW |
| exist | pv_exist | installed capacity of pv power, MW |
| exist | ps_exist | installed capacity of pumped-storage hydropower, MW |
| exist | bat_exist | installed capacity of battery storage, MW |
| exist | export | hourly net export, MW |
| thermal | cf | annual average capacity factor for thermal power |
| thermal | cap | installed capacity of thermal power, MW |
| potential | wind | wind power capacity potential, MW |
| potential | pv | pv capacity potential, MW |
| potential | pump_storage | pumped-storage hydropower capacity potential, MW |
| power_output | hydro | hourly hydropower generation, MW |
| power_output | nuclear | hourly nuclear power generation, MW |
| power_output | hydro_capacity | installed capacity of hydropower, MW |
| power_output | hydro_cf | annual average capacity factor for hydropower |
| power_output | nuclear_capacity | installed capacity of nuclear power, MW |
| power_output | nuclear_cf | annual average capacity factor for nuclear power |
| RPS | non-hydro | non-hydropower renewable portfolio standard (RPS) target |
| load | - | hourly electricity demand for the 12 representative days, MW |
| cf_pv | - | hourly PV capacity factors for the 12 representative days |
| cf_wind | - | hourly wind power capacity factors for the 12 representative days |

## Suggested Data Availability Statement

The model input data corresponding to the 12 representative days used in this study are publicly available at GitHub: https://github.com/ziaozhu/balancing-emission-data.
