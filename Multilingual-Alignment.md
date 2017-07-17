# Overview:
To fully understand the basis of the proposal, the following problems respective solutions are fundamental.

## The previous mindset
- Quotes come from the tool's resources.
- The quotes come from and confirmed with each release of the ULB.
- Alignment data from ULB => UGNT => UDB used to generate quotes.
  - For UGNT, reference ULB => UGNT alignment data to get which UGNT word(s) to highlight.
  - For UDB, reference UGNT => UDB alignment data to get which UDB words(s) to highlight.
- The tW articles for each word include Strongs numbers that could be used for highlighting/confirming UGNT.

## Problems and Solutions
1. Problem: Complicated mapping of languages.
    - Solution: Pivot on UGNT.
2. Problem: Dual workflows for English and Gateway languages is just way too complicated.
    - Solution: Treat English as a Gateway Language, so there is only one workflow.
3. Problem: English isn't treated like Gateway languages because all checks are based on it.
    - Solution: Base all checks off of UGNT and treat English as a Gateway Language.
4. Problem: English is being elevated and treated as the source when it really is a gateway.
    - Solution: Base all checks off of UGNT and treat English as a Gateway Language.
5. Problem: English ULB is changing at a steady pace and invalidates checks when updated.
    - Solution: Base all checks off of UGNT and treat English as a Gateway Language.
6. Problem: Basing checks off of UGNT requires alignment data.
    - Solution: Align the ULB to UGNT and then confirm the checks are valid.

## What the future could hold
Now imagine that tC based all of its checks off of the UGNT. 
Here are the steps to add any language reference Bible as the Gateway Language for checking.
1. Base checks off of UGNT.
2. Align the Gateway Language Reference Bible to the UGNT.
3. Validate that the checks that are aligned make sense in the Gateway Language to check from.
4. Translate the Supplemental resources such as notes and articles for the checking tools.
5. Translate the User Interface Strings.
6. Package and Release as a Gateway Language Resource Pack.

## How do we get there?

### Base all checks from UGNT.
1. Align English ULB to UGNT.
2. Generate UGNT checking quotes via alignment data.
3. Validate all UGNT quotes used in checks.
4. Update all checks to be based off of UGNT.
5. Consider English ULB to be a Gateway Language (Primary) Reference Bible just like Hindi ULB.
6. Align UDB to UGNT.
7. Generate UDB checking quotes via alignment data.
8. Consider English UDB to be a Gateway Language (Secondary) Reference Bible just like Hindi UDB.

### To Get UGNT quotes from ULB via Alignment data.
1. Take the word(s) in the ULB quote of the contextId.
2. Generate the occurrence(s) of each word in the quote of the ULB.
3. Look up the quoted UGNT word occurrence(s) that correspond with the ULB word occurrence(s).
4. Validate the generated quotes Greek quotes are valid for checking from.

### Get UDB quotes from UGNT via Alignment data.
1. Align the UDB to the UGNT.
2. Generate the occurrence(s) of each word in the quote of the UGNT.
2. Look up the quoted UDB word occurrence(s) that correspond with the UGNT word occurrence(s).
3. Pass the quoted UDB word occurrence(s) with the UDB verse text in the scripture pane.

## Once we arrive
Now that we have the checks based off of the UGNT, how do we highlight?

### Highlighting UGNT
1. Use the quotes in the checks since we now base it off of UGNT.

### Highlighting English/Gateway ULB/UDB Reference Bibles
1. Use the UGNT quotes
2. Generate ULB quotes by mapping words via UGNT=>ULB alignment data.
3. Perform check on Reference Bible to override alignment data.
4. tC uses checking data of Reference Bible to highlight quotes.