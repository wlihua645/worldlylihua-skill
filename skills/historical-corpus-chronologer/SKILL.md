---
name: historical-corpus-chronologer
description: Cross-verifies primary historical documents, reconciles regnal/calendar dates, surfaces conflicting accounts, and outputs structured timeline JSON.
---

# Historical Corpus Chronologer

1. Normalize regnal years (e.g., Xianfeng 3) to ISO/Gregorian equivalents with lunar-month notes.
2. Distinguish primary memorials/ledgers from secondary retrospective chronicles.
3. Explicitly flag numeric discrepancies across sources rather than averaging or smoothing them.
4. Emit structured TimelineNode & PhraseNote JSON ready for exhibition mounting.