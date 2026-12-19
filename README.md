# Module B: Inventory model for plant maintenance items (Excel-compatible workbook)

**All inputs are SIMULATED (made-up numbers for practice). Results show the method, not real plant costs.**

## Question
For 5 maintenance items, when should we reorder, how much should we order each time, and what does it cost to stock them?

## What I built
- Reorder point = daily usage x lead time + safety stock
- Inventory value at reorder point = reorder point x unit cost
- Economic order quantity (EOQ) = square root of (2 x annual demand x order cost / holding cost)
- Orders per year, annual stocking cost at EOQ, and handling cost per unit
- A test: ordering 2x EOQ instead of EOQ

## Results (simulated data)
- Reorder points: 38, 57, 20, 12, 104 units
- EOQ: 80.55, 233.99, 81.06, 36.99, 132.36 units
- Total annual stocking cost at EOQ: 2961.30 USD
- Costliest item: Lube oil drum, 810.56 USD a year (about 27% of the total)
- Ordering 2x EOQ raises annual cost by exactly 25% for every item, because at EOQ ordering cost equals holding cost

## Limits
- Data is simulated; no real plant demand or prices were used
- EOQ assumes steady demand, fixed lead time, and no bulk discounts
- Safety stock was set by hand, not calculated from demand variability

## Files
- ModuleB_inventory.xlsx: the model (tabs: Inputs, Calc, Formulas)

## Tools
Excel formulas (SQRT, SUM, MAX, MATCH, cross-sheet references), delivered as an .xlsx workbook.
