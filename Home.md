Welcome to the Excel-formula-s wiki!

1. Calculate Percentage between Buy and Sell Price
Formula: =(C2 - B2) / B2

Explanation:
This formula calculates the percentage change between the Buy (B2) and Sell (C2) prices. It subtracts the Buy price from the Sell price, divides that difference by the Buy price, and expresses the result as a percentage. This calculation helps visualize the change in prices, with positive changes highlighted in green and negative changes in red through conditional formatting.

2. Calculate Stop Loss based on Buy Price and Percentage
Formula: =F2 - (F2 * G2 / 100)

Explanation:
This formula calculates the Stop Loss price based on the Buy price (F2) and the provided percentage (G2). It deducts a percentage of the Buy price to determine the Stop Loss level. By entering the Buy price and the desired percentage into cells F2 and G2 respectively, the formula automatically computes the Stop Loss level.

3. Calculate Profit including Charges based on Buy, Sell, and Charges Prices
Formulas:

Total: =L2 - K2 - J2
Percentage: =(L2 - K2 - J2) / K2
Explanation:
The first formula calculates the total profit, including charges, from the Buy (K2), Sell (L2), and Charges (J2) prices. It subtracts the Buy price and Charges from the Sell price, providing the overall profit. The second formula calculates the percentage profit, considering the same parameters. Conditional formatting can be applied to these cells to highlight positive profits in green and negative profits in red, allowing for easy visualization.

Summary for Git Wiki Page
These formulas enable efficient calculations and analysis within the spreadsheet. They compute percentage changes between Buy and Sell prices, determine Stop Loss based on a given percentage, and calculate profits considering Buy, Sell, and Charges, thereby aiding in financial decision-making. Applying conditional formatting as described helps visually represent positive and negative changes, enhancing data interpretation.

![image](https://github.com/annamalairajendiran/Excel-formula-s/assets/137822149/8b504ce4-614d-49b4-92a3-6bd0a97ba96a)


The output like below  
