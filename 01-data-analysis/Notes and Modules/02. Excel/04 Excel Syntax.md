# 🧮 Excel Syntax

## What Is a Formula?

A formula performs a calculation in Excel. **Every formula starts with an equal sign (`=`)**, followed by numbers, cell references, or operators.

<div style="background-color:#fff8db; border-left:5px solid #e0a800; padding:12px; margin:12px 0;">
  <strong style="color:#946c00;">⭐ Important:</strong>
  <span style="color:#333;">Select a cell and type <code>=</code> to begin entering a formula.</span>
</div>

## Create a Formula

1. Select a cell where you want the result to appear.
2. Type the equal sign (`=`).
3. Select another cell or type a number.
4. Enter an arithmetic operator.
5. Select another cell or type another number.
6. Press **Enter**.

For example, `=1+1` calculates **2**.

![Excel formula syntax](./04%20Excel%20Syntax/image.png)

<div style="background-color:#e8f1ff; border-left:5px solid #2673d9; padding:12px; margin:12px 0;">
  <strong style="color:#185abc;">💡 Cell reference:</strong>
  <span style="color:#333;">A cell’s reference is its column letter and row number. For example, <code>A1</code> refers to the cell in column A, row 1.</span>
</div>

## Use Formulas with Cells

You can enter values into cells, then use their references in formulas.

Enter these values into the corresponding cells:

| Cell | Value |
|---|---:|
| A1 | 309 |
| A2 | 320 |
| B1 | 39 |
| B2 | 35 |

![Example values entered in cells](./04%20Excel%20Syntax/image2.png)

<div style="background-color:#f0eaff; border-left:5px solid #7541c8; padding:12px; margin:12px 0;">
  <strong style="color:#5b2da3;">📝 Note:</strong>
  <span style="color:#333;">To enter a value, select a cell and type the number—for example, <code>309</code>. Use <code>=</code> when you are entering a formula.</span>
</div>

### Example 1: Subtract values

Enter a formula in **C1** to subtract the value in B2 from the value in A1:

1. Select cell **C1**.
2. Type `=`.
3. Select **A1**.
4. Type `-`.
5. Select **B2**.
6. Press **Enter**.

You can also type the formula directly: `=A1-B2`. The result in C1 should be **274**.

![Subtracting cell values in a formula](./04%20Excel%20Syntax/image3.png)

<div style="background-color:#e8f7ed; border-left:5px solid #218739; padding:12px; margin:12px 0;">
  <strong style="color:#176b2c;">✅ Check your result:</strong>
  <span style="color:#333;"><code>309 - 35 = 274</code></span>
</div>

### Example 2: Subtract another pair of values

Enter `=A2-B1` in **C2**. You can type the formula directly or select the cells and operator in order, then press **Enter**.

The result in C2 should be **281**.

![Another subtraction formula](./04%20Excel%20Syntax/image4.png)

<div style="background-color:#e8f7ed; border-left:5px solid #218739; padding:12px; margin:12px 0;">
  <strong style="color:#176b2c;">✅ Check your result:</strong>
  <span style="color:#333;"><code>320 - 39 = 281</code></span>
</div>

## Arithmetic Operators

Excel uses these four operators for basic arithmetic:

| Operation | Operator | Example | Result |
|---|:---:|---|---:|
| Addition | `+` | `=2+4` | 6 |
| Subtraction | `-` | `=4-2` | 2 |
| Multiplication | `*` | `=2*4` | 8 |
| Division | `/` | `=2/4` | 0.5 |

<div style="background-color:#e8f1ff; border-left:5px solid #2673d9; padding:12px; margin:12px 0;">
  <strong style="color:#185abc;">➡️ Coming up next:</strong>
  <span style="color:#333;">Learn about ranges and how data can be moved around a sheet.</span>
</div>

---


---
<table width="100%">
  <tr>
    <td align="left" width="50%">
      <a href="./03. Excel Overview.md">
        <img src="https://img.shields.io/badge/%E2%86%90%20Previous-blue?style=for-the-badge" alt="Previous" />
      </a>
    </td>
    <td align="right" width="50%">
      <a href="./05. Excel Ranges.md">
        <img src="https://img.shields.io/badge/Excel%20Fill%20%E2%86%92-green?style=for-the-badge" alt="Excel Ranges →" />
      </a>
    </td>
  </tr>
</table>