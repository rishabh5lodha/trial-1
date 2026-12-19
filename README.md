# trial-1
This ia repo made for 1st experiments

## Bill details (credit card bill payment)

`bill-details/` is the bill details screen, built from the Figma frame with the Blitz design system tokens. It is plain HTML, CSS and JavaScript with no build step: open `bill-details/index.html` in a browser.

- Total Due, Minimum Due and Custom switch the amount; typing switches to Custom.
- Continue is disabled when the amount is empty.
- CheQ Chips: 1% of the amount (1 chip per ₹100), capped at 10,000 chips. Below ₹100 the line reads "Earn 1% CheQ Chips".
- Bill data (`bill.total`, `bill.min`) is sample data at the top of the script.
- Basier Circle is not bundled; Figtree stands in until the licensed font files are added.
