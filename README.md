# Manual Testing — E-commerce Web Application (DemoBlaze)

A self-driven QA practice project: manual functional, UI, and negative testing performed on the live demo e-commerce site [DemoBlaze](https://www.demoblaze.com), covering Login/Registration, Product Browsing, Cart, and Checkout modules.

## Objective
To practice and demonstrate core manual QA skills — test case design, execution, defect reporting, and test summary documentation — on a real, publicly available e-commerce application.

## Scope
- **Application Under Test:** https://www.demoblaze.com
- **Modules Covered:** Login/Registration, Product Browsing, Cart, Checkout, Navigation/UI
- **Test Types:** Functional, UI, Negative
- **Test Levels:** Smoke, Sanity, Regression
- **Environment:** Google Chrome (latest), Windows 10

## What's in this repo
| File | Description |
|---|---|
| `Manual_Testing_Ecommerce_DemoBlaze.xlsx` | Full test suite: 23 test cases, 5 bug reports, and a test summary report (all in one workbook, 3 tabs) |
| `screenshots/` | Evidence screenshots for each logged bug |

## Summary of Results
- **23 test cases executed** across Smoke, Sanity, and Regression levels
- **20 Passed / 3 Failed**
- **5 defects logged**, including:
  - **High severity:** Checkout completes successfully even when all required fields (Name, Country, City, Card, Month, Year) are left blank — no client-side validation
  - **Medium severity:** Credit card field accepts alphabetic characters instead of only numbers
  - **Low severity:** Adding the same product twice creates a duplicate cart row instead of incrementing quantity (no quantity control exists)

## How to reproduce
1. Open https://www.demoblaze.com
2. Follow the steps in the "Test Cases" tab of the Excel file, test case by test case
3. Compare your result against the "Expected Result" column

## Tools Used
Manual testing only — no automation framework — to focus on core testing fundamentals: test case design, exploratory testing, defect logging with severity/priority, and reporting.

## Author
Sugandha Rani
[GitHub](https://github.com/Sugandha53) · [LinkedIn](#)
