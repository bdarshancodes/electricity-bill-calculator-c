# Electricity Bill Calculator in C

This is a simple **Electricity Bill Calculator** written in C.  
The program calculates the electricity bill for **Residential**, **Commercial**, and **Industrial** users based on their consumption (in Kwh) and tariff rules.

---

## Features
- Accepts **Account Number**, **Customer Code** (`R`, `C`, `I`), and **Consumption in Kwh**.
- Residential:
  - Fixed charge of Rs. 6
  - Plus Rs. 0.052 per unit
- Commercial:
  - First 1000 units = Rs. 60 fixed
  - After 1000 units = Rs. 0.045 per unit extra
- Industrial:
  - Peak hours (option `1`):
    - First 1000 units = Rs. 76 fixed
    - After 1000 units = Rs. 0.065 per unit
  - Off-peak hours (option `2`):
    - First 1000 units = Rs. 40 fixed
    - After 1000 units = Rs. 0.028 per unit

---

## How to Run
1. Compile the program:


by bdarshancodes
 MCA Student | Exploring C, C++, DSA, AI, and Algorithmic Trading
   ```bash
   gcc electricity_bill.c -o electricity_bill
