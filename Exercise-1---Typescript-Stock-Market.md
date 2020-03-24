# Exercise 1 - Stock Market
## Description
Write a typescript application that follows a collection of stock values and simulates some trading sycles. 

## Steps
### Step 1 - Create app
Create a typescript application, add classes: Market, Stock and a main program
- Stock has 3 properties: `code: string`, `displayName: string`, `value: number`
- Market has 1 property: `stocks: Stock[]`

### Step 2 - Stock 
With the `Stock` class do the following:
- Add a `display` method , so that it displays the name and code of the stock.
- Use `npm` to install the `colors` package
- Use the package you installed to display the value of the stock in red color if it is negative, or green if it is possitive

### Step 3 - Market
With the `Market` class do the following:
- `add` method, that accepts a parameter of type `Stock` that adds the stock to the collection
- `doCycle` method that loops through all the stocks, and changes each value randomly. Do this by adding a random number between -2 and 2 to the current value of each one.
- `display` method that loops through the stocks and displays all of them

### Step 4 - Main Program
Write a main script that does the following
- Creates a market and add 4-5 stocks to it with initial value of 0
- Use `setTimeout` to run 10 cycles with 1 second interval between them. Display the entire market after each cycle
