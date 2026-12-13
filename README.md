# AI-Assisted E2E Test Generation

Supplementary research materials for the doctoral thesis *Toward Continuous Modernization of Large-Scale Legacy Systems: A Framework for Addressing Engineering Bottlenecks*, Section 6.3.2, Figures 6.6 and 6.7.

This example illustrates the transformation of a prepared industrial E2E test case (C1382) and parameterized input data into generalized Test Actions in JSON format.

## Files

| File | Description |
| --- | --- |
| `01_Input_Data_C1382.xlsx` | C1382 worksheet extracted from the original Excel input workbook, with identifying values replaced. |
| `02_Prepared_Test_Case_C1382.txt` | Prepared Japanese test case, preserved byte-for-byte. |
| `03_Input_Data_C1382.json` | Common and C1382-specific input data extracted from the original JSON, with identifying values replaced. |
| `04_Generated_Test_Actions_C1382.json` | Original recorded sequence of 27 Test Actions, including the case identifier and recorded hash, preserved byte-for-byte. |

## Reading the example

Step 4 of the prepared test case uses the variable `%計上日From%`. The Excel worksheet (A4:B4) and JSON input specify `2025/11/28`. The recorded actions include a `fill` operation targeting `condition06From`, a `press` operation for Tab, and an `assert_state` operation verifying the expected value. These correspond to the example in Figures 6.6 and 6.7. The source variable name has no space before `From`.

## Data preparation and scope

Only C1382 and its common input values are included. Company name, plant name and slip identifier have been replaced consistently with illustrative values in both input files. The date and other input values are retained. The original JSON contains an alternating quantity (`50.000 | 60.000`), whereas the Excel source contains `50.000`; this difference is preserved. The original JSON documentation describes alternating values for repeated modification tests.

The raw TestRail API response, application source code, Test Runner and execution environment are not included. These materials illustrate the transformation and are not a standalone runnable reproduction. The prepared test case and recorded actions retain application-specific terminology and identifiers. Publication requires the appropriate organizational approval.
