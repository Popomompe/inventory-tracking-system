# Inventory Tracking System

A stock tracker built in Microsoft Excel using formulas, drop-down lists, conditional formatting, and a dashboard. It keeps a record of every stock movement and works out what is left, what it is worth, and what needs re-ordering.

All items, prices, and movements in the file are **sample data**.

## What it does

- **Items sheet:** one row per product, with unit cost, reorder level, and opening stock. Units in, units out, current stock, stock value, and status are calculated automatically.
- **Movements sheet:** record each stock IN or OUT. SKU and type come from drop-down lists, and quantities must be whole numbers above 0.
- **Dashboard sheet:** total items, total units, total stock value, items to reorder, items out of stock, and stock value by category with a chart.
- **Status colours:** green for OK, amber for Reorder, red for Out of stock.

## Excel features used

- `SUMIFS`, `COUNTIF`, `COUNTIFS`, `INDEX`, `MATCH`, `IF`, and `IFERROR`
- Data validation (drop-down lists and number rules)
- Conditional formatting
- Cross-sheet formulas
- A chart linked to the dashboard table

## How the numbers work

```
Current stock = Opening stock + Units in - Units out
Stock value   = Current stock x Unit cost
Status        = Out of stock if stock <= 0
                Reorder if stock <= reorder level
                OK otherwise
```

## How to use it

1. Download `Inventory_Tracking_System.xlsx` and open it in Excel.
2. Read the **Guide** sheet.
3. Replace the sample items with your own. Blue cells are inputs and black cells are formulas.
4. Add a row to **Movements** every time stock comes in or goes out.
5. Open **Dashboard** to see the totals.

## What I learned

- Planning a spreadsheet as a small system with inputs, calculations, and outputs
- Linking sheets with formulas instead of typing numbers
- Stopping bad data with validation rules

## Dashboard Preview
Below is a preview of the Excel inventory dashboard showing stock values and automatic reorder alerts:
<img width="1920" height="1080" alt="Screenshot (204)" src="https://github.com/user-attachments/assets/9d6be1b7-572c-4e30-b245-fc2c8600d81c" />
<img width="1920" height="1080" alt="Screenshot (203)" src="https://github.com/user-attachments/assets/0c0b48f1-eeba-4e57-8519-6c0cb3acdef8" />
<img width="1920" height="1080" alt="Screenshot (202)" src="https://github.com/user-attachments/assets/f0b912fa-13b5-482c-9166-14b0348d156b" />
<img width="1920" height="1080" alt="Screenshot (201)" src="https://github.com/user-attachments/assets/43256efd-d6aa-4dc7-af4d-9e360ca84e93" />



