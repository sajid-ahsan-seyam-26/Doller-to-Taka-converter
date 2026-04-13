# Doller-to-Taka-converter
# Dollar to Taka Converter

This is a very simple Python project for beginners.

It converts US Dollar (USD) into Bangladeshi Taka (BDT).

## How it works

- The user enters an amount in Dollar
- The program multiplies it by the exchange rate
- Then it shows the amount in Taka

## Python Code

```python
print("Dollar to Taka Converter")

usd_to_bdt_rate = 122

dollar = float(input("Enter Dollar amount: "))
taka = dollar * usd_to_bdt_rate

print("Converted amount:", taka, "Taka")
Dollar to Taka Converter
Enter Dollar amount: 10
Converted amount: 1220.0 Taka
