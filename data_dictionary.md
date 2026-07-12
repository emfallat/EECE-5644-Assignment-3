# Data Dictionary — WheelsBazaar Used Car Listings (Cleaned)

(2,057 rows, 81 model features after dropping 2 rows with a data-entry-error `Kilometer` reading, dropping `Year`/`Model`/`Owner`/`Engine`/`Max Power`/`Max Torque`/`Drivetrain`/`Location`/`Color` (raw versions replaced by cleaned columns), filling missing values, and one-hot encoding `Make`, `Fuel Type`, `Transmission`, `Seller Type`, `Location_Grp`, and `Color_Grp`)

| Column | Type | Values | Description |
|---|---|---|---|
| `Price` | int64 (continuous) | 49,000–35,000,000 | Seller's asking price, in rupees. Not used as a model input and is what `log_price` is calculated from. |
| `log_price` | float64 (continuous) | 10.80–17.37 | **Target variable.** `log1p(Price)`. Used instead of raw `Price` because Price is heavily right-skewed (700x range) |
| `Car_Age` | int64 (discrete) | 1–35 | Car's age in years, computed as `2023 − Year`, since no real listing date exists. **Predictor.** |
| `Kilometer` | int64 (continuous) | 0–440,000 | Odometer reading, in km. Two extreme outliers (2,000,000 km and 995000) were removed as a row, not filled. **Predictor.** |
| `Engine_cc` | float64 (continuous) | 624–6,592 | Engine displacement in cc, got from the free-text `Engine` column and converted `"1591 cc"` to `1591.0`. 80 missing values filled with the median `Engine_cc` for that car's `Make` (falling back to the overall median if an entire Make had no data). **Predictor.** |
| `Max_Power_bhp` | float64 (continuous) | 35–660 | Peak engine power in bhp. Same as Engine_cc and was taken from the free-text `Max Power` column and converted `"122 bhp @ 6400 rpm"` to `122.0`. Missing values were filled the same Make-median way as `Engine_cc`. **Predictor.** |
| `Max_Torque_Nm` | float64 (continuous) | 48–780 | Peak torque in Nm, extracted from the free-text `Max Torque` column the same way as `Max_Power_bhp`. Missing values filled the same Make-median way. **Predictor.** |
| `Length` | float64 (continuous) | 3,099–5,569 | Vehicle length in mm. Missing values filled with the median `Length` for that car's `Make`. **Predictor.** |
| `Width` | float64 (continuous) | 1,475–2,220 | Vehicle width in mm. Filled the same way as `Length`. **Predictor.** |
| `Height` | float64 (continuous) | 1,165–1,995 | Vehicle height in mm. Filled the same way as `Length`. **Predictor.** |
| `Seating Capacity` | float64 (discrete) | 2–8 | Number of seats. Filled the same Make-median way. **Predictor.** |
| `Fuel Tank Capacity` | float64 (continuous) | 15–105 | Fuel tank size in liters. Filled the same Make-median way. **Predictor.** |
| `Owner_Number` | int64| 0–5 | `Owner` converted to a number so "more owners" reads as an ordered trend: `UnRegistered Car`=0, `First`=1, `Second`=2, `Third`=3, `Fourth`=4, `4 or More`=5. **Predictor.** |
| `Drivetrain_FWD` | bool (binary) | 0 / 1 | One-hot flag: front-wheel drive. 136 missing `Drivetrain` values filled with the mode (`FWD`) before encoding. `AWD` is the dropped baseline category (both `_FWD` and `_RWD` = 0). **Predictor.** |
| `Drivetrain_RWD` | bool (binary) | 0 / 1 | One-hot flag: rear-wheel drive. **Predictor.** |
| `Seller_Type_Corporate` | bool (binary) | 0 / 1 | One-hot flag: sold by a corporate seller. `Commercial Registration` is the dropped baseline category. **Predictor.** |
| `Seller_Type_Individual` | bool (binary) | 0 / 1 | One-hot flag: sold by an individual seller. **Predictor.** |
| `Transmission_Manual` | bool (binary) | 0 / 1 | One-hot flag: manual transmission. `Automatic` is the dropped baseline category (0 = Automatic). **Predictor.** |
| `Fuel_Type_Diesel` | bool (binary) | 0 / 1 | One-hot flag: diesel fuel. `CNG` is the dropped baseline category. **Predictor.** |
| `Fuel_Type_Electric` | bool (binary) | 0 / 1 | One-hot flag: electric fuel. **Predictor.** |
| `Fuel_Type_Hybrid` | bool (binary) | 0 / 1 | One-hot flag: hybrid fuel. **Predictor.** |
| `Fuel_Type_LPG` | bool (binary) | 0 / 1 | One-hot flag: LPG fuel. **Predictor.** |
| `Fuel_Type_Petrol` | bool (binary) | 0 / 1 | One-hot flag: petrol fuel. **Predictor.** |
| `Make_*` (32 columns) | bool (binary) | 0 / 1 | One-hot flags, one per car brand (e.g. `Make_Toyota`, `Make_BMW`, `Make_Maruti Suzuki`, ... 32 total). `Audi` is the dropped baseline category (all 32 = 0). **Predictors.** |
| `Location_Grp_*` (20 columns) | bool (binary) | 0 / 1 | One-hot flags for the top 20 listing cities by volume (e.g. `Location_Grp_Mumbai`, `Location_Grp_Delhi`, ... plus `Location_Grp_Other` for the remaining ~57 lower-volume cities bucketed together). `Ahmedabad` is the dropped baseline category. **Predictors.** |
| `Color_Grp_*` (8 columns) | bool (binary) | 0 / 1 | One-hot flags for the top 8 colors by volume (White, Silver, Grey, Blue, Black, Red, Brown, Maroon) plus `Color_Grp_Other` for the rest (Gold, Bronze, Green, Orange, Others, Yellow, Beige, Purple, Pink). `Black` is the dropped baseline category. **Predictors.** |

## Columns dropped during cleaning (and why)

| Column | Reason dropped |
|---|---|
| `Year` | Superseded by `Car_Age` which makes more sense for determining how old the car is. |
| `Model` | 1,050 unique strings across ~2,000 rows so it was far too sparse to encode directly (would add ~1,000 one-hot columns, most representing a single row). |
| `Owner` | Superseded by the numeric `Owner_Number` which maps owner to a number. |
| `Engine`, `Max Power`, `Max Torque` | Raw free-text versions, superseded by the number extracted columns: `Engine_cc` / `Max_Power_bhp` / `Max_Torque_Nm`. |
| `Drivetrain` | Raw text version, superseded by the `Drivetrain_FWD` / `Drivetrain_RWD` one-hot columns. |
| `Location` | Raw version (77 distinct cities); superseded by the bucketed `Location_Grp`, which was itself one-hot encoded and dropped in the same step. |
| `Color` | Raw version (17 distinct colors); superseded by the bucketed `Color_Grp`, which was itself one-hot encoded and dropped in the same step. |

## Rows dropped during cleaning (and why)

| Index | Reason |
|---|---|
| 1125 (Renault Duster, 2016) | `Kilometer` = 2,000,000 which seemed impossible and also super high in comparison to other cars.|
| 1866 (Hyundai Verna, 2018) | `Kilometer` = 925,000 also very high but not physically impossible; and it was dropped bc it was still double the second highest car and would skew the data. |

## Predictors used in the Ridge/Linear Regression model (`X` / `FEATURES`)

All columns in the table above marked **Predictor**, i.e. every column except `Price`, `log_price`, and the raw columns listed in "dropped during cleaning."

## Target variable (`y` / `TARGET`)

```
log_price
```

Convert model predictions back to actual rupees with `np.expm1(prediction)` before interpreting or reporting them.