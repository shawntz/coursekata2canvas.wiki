# Configuration Guide

## Config Panel

The webapp includes an **Advanced Configuration** panel that allows you to customize:

### 1. Canvas Assignment IDs

These are the full assignment names with their Canvas IDs in parentheses. Each assignment should be on a new line.

**Default values:**

```
CourseKata: Pre-Chapter 1 Modules (including survey) (637734)
CourseKata: Chapter 1 Modules (637723)
CourseKata: Chapter 2 Modules (637727)
CourseKata: Chapter 3 Modules (637728)
CourseKata: Chapter 4 Modules (637729)
CourseKata: Chapter 5 Modules (637730)
CourseKata: Chapter 6 Modules (637731)
CourseKata: Chapter 7 Modules (637732)
CourseKata: Chapter 9 Modules (637733)
CourseKata: Chapter 10 Modules (637724)
CourseKata: Chapter 11 Modules (637725)
CourseKata: Chapter 12 Modules (637726)
```

**How to find your Canvas IDs:**

1. Export your Canvas gradebook
2. Look at the column headers - the ID is in parentheses at the end
3. Copy the entire column header including the ID

### 2. Chapter Prefixes

These correspond to the chapters in your CourseKata progress report. Enter them separated by commas.

**Default values:**

```
pre, ch_1, ch_2, ch_3, ch_4, ch_5, ch_6, ch_7, ch_9, ch_10, ch_11, ch_12
```

**Notes:**

- `pre` = Pre-chapter modules
- `ch_1` through `ch_12` = Chapter 1 through 12 (note: ch_8 is skipped)
- The order matters! It should match the order of your Canvas Assignment IDs

## How to Use the Configuration Panel

1. **Access the panel:** Click the `Show/Hide Advanced Configuration` button
2. **Edit values:** Modify the Canvas Assignment IDs or Chapter Prefixes as needed
3. **Process:** Click `Process Gradebook` - the app will use your custom configuration
4. **Hide when done:** Click the button again to hide the panel

<img width="800" alt="Screenshot 2025-10-03 at 6 18 07 PM" src="https://github.com/user-attachments/assets/ae94e22f-8955-4c82-8556-9299f7047e30" />

## When to Update Configuration

You should update the configuration when:

- **Canvas IDs change:** If you recreate assignments in Canvas, the IDs will be different
- **New chapters are added:** Add new chapter prefixes to the list
- **Different course structure:** Adapt for a different course that uses CourseKata
- **Testing:** Experiment with different configurations

## Validation

The app will automatically:

- Remove empty lines from Canvas IDs
- Remove empty entries from chapter prefixes
- Trim whitespace from all entries

Make sure:

- The number of Canvas IDs matches the number of chapter prefixes
- Each Canvas ID includes the full text with ID in parentheses
- Chapter prefixes match the column naming in your CourseKata report