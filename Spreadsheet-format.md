- The first row is the header row and contains column names.
- All other rows each represent a run and must specify a category and a value. Additional run metadata can be optionally specified.
- Rows that are missing a category or value are ignored.

## Columns

### Category

- **At least one category column is required.**
- Multiple columns are allowed and are used to specify subcategories.
- Column name must be any of the following:
  - Category (or shortened to "Cat")
  - Chart
  - Game
  - Segment (or shortened to "Seg")
  - Split
- Subcategories can also be specified using " / " (space, slash, space) as a separator within a single column.

A category serves two purposes:

1.  A category can have runs. In this case, it acts like a traditional speedrun category (in general, a ruleset).
2.  A category can have subcategories. In this case, a category functions like a folder or group. You can organize runs and categories in any arbitrary way.

<details>
<summary>Example: basic list</summary>

| Category                            | Time  |
| ----------------------------------- | ----- |
| Super Mario Bros. - Any%            | 4:56  |
| Super Mario Bros. - Any% (warpless) | 20:00 |

</details>

<details>
<summary>Example: group by game</summary>

| Game              | Category        | Time  |
| ----------------- | --------------- | ----- |
| Super Mario Bros. | Any%            | 4:56  |
| Super Mario Bros. | Any% (warpless) | 20:00 |

</details>

<details>
<summary>Example: arbitrary hierarchy</summary>

| Game              | Category                               | Time  |
| ----------------- | -------------------------------------- | ----- |
| Super Mario Bros. | Individual levels / 1-1                | 370   |
| Super Mario Bros. | Speedruns / Any%                       | 4:56  |
| Super Mario Bros. | Speedruns / Any% (warpless)            | 20:00 |
| Super Mario Bros. | Speedruns / Misc. / Minus world ending | 3:00  |

</details>

### Value

- **At least one value column is required.**
- Multiple columns are allowed.
- Column name must either:
  - Contain any of the following words:
    - Points
    - Score
    - Time
    - Value
  - Or, be any of the following:
    - GT
    - IGT
    - JRTA
    - PB
    - RT
    - RTA
    - TA
- Numbers, times (durations), and strings are accepted as values.
  - Values are not reformatted (e.g., `1000` to `1,000`) automatically. What you see in the CSV is what gets displayed.
- Number format:
  - `1234`
  - `1.2345` (decimals are allowed)
  - `.123` (leading zero is optional)
  - `+1234` or `-1234` (signs are allowed)
  - `12xx` or `12??` ("x" or "?" as digits are approximate numbers)
  - `1,234,567` or `0.123,456` (commas are ignored)
  - `x 1234` or `1234 cm` (prefixes and suffixes are ignored)
  - `100000 "one hundred thousand"` (arbitrary string with a numeric value provided)
- Time format:
  - `1:23` (minutes, seconds)
  - `1:23:45` (hours, minutes, seconds)
  - `120:90` (more than 59 minutes/seconds are allowed)
  - `1:2:3` (leading zeroes are optional)
  - `1:23:45.678` (decimals are allowed)
  - `+1:23` or `-1:23` (signs are allowed)
  - `1:2x` or `1:2?` ("x" or "?" as digits are approximate times)
  - `RTA 1:23` or `1:23 RTA` (prefixes and suffixes are ignored)
  - `10:00:00 "ten hours"` (arbitrary string with a time provided)
  - `0:57.9 "57.9"` (unambiguously specify a seconds-only time)
  - `1:20:00 "1:20"` (unambiguously specify an HH:MM time)

Specifies a run's value which can either be a number (e.g., score), a time (e.g., speedrun), or any arbitrary string. Numbers and times are used to draw charts displaying the value over time and are also used by the sum feature.

A run can have multiple values. One value is considered the "main" value of a run and the others are alternative values. The main value is shown more prominently than the others in a couple ways:

1. Tables will show all values, but only the main value will be a link if a run has a link.
2. Run details will show the main value first and more prominently than other values.

For example, speedruns often have multiple timing methods (such as real time and game time) and you can choose to list any of them in your spreadsheet. Usually one timing method is preferred over the others when comparing runs and you can mark that one as the main value of the run.

The main value is the first (leftmost), non-empty value in the spreadsheet by default. You can manually specify which column contains the main value using the Main column.

<details>
<summary>Example: single value column</summary>

| Game              | Category      | Score/Time |
| ----------------- | ------------- | ---------- |
| Super Mario Bros. | Any%          | 4:56       |
| Super Mario Bros. | High score    | 2,000,000  |
| Some Game         | Rank          | SSS        |
| Some Game         | Best distance | 50 m       |

</details>

<details>
<summary>Example: multiple time columns</summary>

| Game        | Category | RTA   | IGT   |
| ----------- | -------- | ----- | ----- |
| Mega Man 8  | Any%     | 55:00 |       |
| Mega Man 9  | Any%     | 35:00 | 24:00 |
| Mega Man X5 | Any%     |       | 30:00 |

</details>

### Main

- Optional run metadata.
- Value must be either empty or the name of a value column in the spreadsheet.

Specifies which value column contains the main value of a run. See the Value column for more information.

<details>
<summary>Example</summary>

| Game        | Category | RTA     | IGT   | Main |
| ----------- | -------- | ------- | ----- | ---- |
| Mega Man 8  | Any%     | 55:00   |       |      |
| Mega Man 9  | Any%     | 35:00   | 24:00 |      |
| Mega Man X5 | Any%     | 1:00:00 | 30:00 | IGT  |

</details>

### Badge

- Optional run metadata.
- Column name can be anything and it must contain one of the following tags to indicate that it is a badge column:
  - `#badge` (default grey colour)
  - `#badge:blue`
  - `#badge:green`
  - `#badge:red`
  - `#badge:yellow`
  - `#badge:teal`
  - `#badge:white`
  - `#badge:black`
- True, false, and strings are accepted as values.
- Boolean value format (case-insensitive):
  - True: `t`, `true`, `y`, `yes`
  - False: `f`, `false`, `n`, `no`, or an empty string
- Multiple columns are allowed.

Allows you to add arbitrary tags to a run, displayed as coloured badges.

- If the value is true, then the badge is displayed with the column name as its contents.
- If the value is false, then the badge is not displayed.
- If the value is any other string, then the badge will be displayed with the string.

<details>
<summary>Example</summary>

| Game               | Category                 | Time    | Deaths #badge:red | Blue balls #badge:blue |
| ------------------ | ------------------------ | ------- | ----------------- | ---------------------- |
| Super Mario Bros.  | Any% (warpless)          | 20:00   | TRUE              |                        |
| A Link to the Past | Any% (no major glitches) | 1:30:00 |                   | 5                      |

</details>

### Platform

- Optional run metadata.
- Column name must be any of the following:
  - Console (or shortened to "Con")
  - Platform (or shortened to "Plat")
  - System (or shortened to "Sys")

Specifies the platform that a run was performed on.

### Version

- Optional run metadata.
- Column name must be any of the following:
  - Region (or shortened to "Reg")
  - Version (or shortened to "Ver")

Specifies the version of the game that was used for a run.

### Emulator

- Optional run metadata.
- Column name must be "Emulator" (or shortened to "Emu").

Specifies the emulator that was used for a run.

### Date

- Optional run metadata.
- Column name can be anything containing the word "Date".
- Format:
  - `1987` (year only)
  - `1987-12` or `12-1987` (year and month)
  - `1987-12-17` (year, month, day)
  - `12-17-1987` (month, day, year; assumed)
  - `01-02-18` (month, day, 2-digit year; 20xx assumed)
  - `2018-1-2` (leading zeroes are optional)
  - `2018/01/02` (slashes accepted as a separator)

Specifies the date that a run was performed on.

Month and day are optional so that runs without a known exact date can roughly be placed on a timeline. January and 1 will be the assumed month and day if not specified.

### Comment

- Optional run metadata.
- Column name must be any of the following (singular or plural):
  - Details
  - Comments
  - Notes
- Markdown and HTML are accepted.

Anything you want to write about a run.

### Link

- Optional run metadata.
- Column name must be any of the following:
  - Image (or shortened to "Img")
  - Link
  - Proof
  - URL
  - Video (or shortened to "Vid")
  - VOD
- Must be a URL starting with `http://` or `https://`.

Most likely a video link, but you can link a run to any URL.

If specified, the "primary" value of the run will be linked. See the Value and Primary columns for more information.

### Sum

- Optional run metadata.
- Value is a comma-separated list of named sums that the run will be added to.

When viewing a table of categories, a sum of values can be displayed in the footer of the table. Multiple sums can also be displayed. This column specifies which sums a run will contribute to.

For example, this could be used to display a list of best splits with a sum of best at the bottom. If a category has multiple routes, multiple sums could be used to display the sum of best for each route.

<details>
<summary>Example: sum of best</summary>

| Split   | Time | Sum   |
| ------- | ---- | ----- |
| Stage 1 | 2:00 | Total |
| Stage 2 | 2:30 | Total |
| Stage 3 | 3:00 | Total |

</details>

<details>
<summary>Example: multiple routes</summary>

| Split                | Time | Sum        |
| -------------------- | ---- | ---------- |
| Stage 1              | 2:00 | Easy, Hard |
| Stage 2 (easy route) | 2:30 | Easy       |
| Stage 2 (hard route) | 1:30 | Hard       |
| Stage 3              | 3:00 | Easy, Hard |

</details>

### Config

- Optional configuration settings.
- Values must be in `name=value` format.
- Available settings:
  - `title`: sets the top heading text and page title
  - `categoriesTab`: sets the text of the Categories tab
  - `yearsTab`: sets the text of the Years tab

Configuration is specified in its own column and doesn't affect any runs beside it.

<details>
<summary>Example</summary>

| Category | Time  | Config                  |
| -------- | ----- | ----------------------- |
| Any%     | 20:00 | title=My Personal Bests |
|          |       | categoriesTab=My Games  |
|          |       | yearsTab=Timeline       |

</details>