# BrightTv_Analysis
# BrightTV Viewership Analysis

Exploratory analysis to help BrightTV's Customer Value Management (CVM) team grow the subscription base this financial year.

## Business questions

1. What are the user and usage trends?
2. What factors influence consumption?
3. What content could lift consumption on low days?
4. What initiatives could grow the user base?

## Data

| File | Rows | Contents |
|---|---|---|
| `1692560945596_User_Profiles.xlsx` | 5,375 users | ID, name, email, gender, race, age, province, social handle |
| `1890Viewership_Analysis.xlsx` | 118,534 records | Date, customer ID, watch time, platform, play type, title |

Viewing data covers **1 November 2020 to 16 April 2021** and 929 customer IDs.

> **The raw data is not included in this repository.** The profile file holds personal information. Do not commit it; add `data/` to `.gitignore`.

## Key findings

### Usage

- Monthly active viewers rose from 399 in January to 500 in March 2021.
- Weekends lead. Watch time is 12% above the daily average on Sunday and 8% above on Saturday.
- **Monday is the weakest day**, 10% below average, followed by Wednesday at 6% below. Monday's viewer count is normal, so people watch less rather than staying away.
- Live TV accounts for 81% of watch time, Catch Up for 11%.
- Leanback accounts for 68% of watch time, Web 23%, Android 7% and iOS 3%.
- Viewing is concentrated: the top 10% of viewers generate 55% of watch time.

Weekday comparisons use 1 January to 16 April 2021, to limit the effect of the early ramp-up. Other shares use the full period.

### Users

These describe the profile file only, excluding missing values.

- 88% of users with a recorded gender are male.
- The median recorded age is 32, and 43% are aged 25 to 34.
- Gauteng (38%), Western Cape (18%) and KwaZulu-Natal (11%) are the largest provinces.

## Proposed actions

These are hypotheses to test, not proven effects.

| Goal | Action | Measure |
|---|---|---|
| Lift Monday and Wednesday viewing | Schedule popular reality, local drama and sport highlights, with reminders | Watch time per viewer against a control group |
| Keep heavy viewers | Loyalty rewards and early access for the top 10% | Retention rate |
| Grow mobile use | App onboarding and mobile-friendly clips | Android and iOS active viewers |
| Reach under-represented users | Test content and offers aimed at women | New sign-ups and activation by gender |
| Acquire new users | Referral offer, starting in the largest provinces | Referred sign-ups and 30-day retention |

## Data limitations

- **The two files cannot be joined.** `UserID` is numeric, `CustomerID` is a 28-character string, and none match. Consumption cannot be broken down by age, gender or province without a mapping table.
- **There is no time of day.** Only the date is supplied, so conversion from UTC to South African time and hourly analysis are not possible. Some viewing near midnight may fall on a different local date.
- **Titles are often missing.** `Unknown` makes up 33% of watch time, all of it Live TV.
- **9,873 rows are exact duplicates.** They are kept, because without a session ID or timestamp they may be genuine repeat sessions.
- **The unit of `TotalTimeWatched` is not documented**, so results are shown as shares and relative differences.
- **Profiles are incomplete.** 920 users have an age of 0, treated here as missing. Gender and province are blank for 920 each.

## Reproducing the usage figures

Requires Python with `pandas` and `openpyxl`. Place the viewing file in `data/`.

```python
import pandas as pd

v = pd.read_excel("data/1890Viewership_Analysis.xlsx")
v["date"] = pd.to_datetime(v["DateID"].astype(str))

# Weekday watch time against the daily average
daily = v[v["date"] >= "2021-01-01"].groupby("date")["TotalTimeWatched"].sum()
print(daily.groupby(daily.index.day_name()).mean() / daily.mean() - 1)

# Share of watch time by platform and play type
for column in ["Platform", "PlayEventType"]:
    print(v.groupby(column)["TotalTimeWatched"].sum() / v["TotalTimeWatched"].sum())
```

## Next steps

- Obtain a `UserID` to `CustomerID` mapping.
- Request session start times in UTC and convert them to `Africa/Johannesburg`.
- Fix missing titles in the Live TV feed.
