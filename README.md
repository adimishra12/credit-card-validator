# Credit Card Validator

A simple web-based credit card validator that uses the Luhn algorithm to check card numbers, detect card type (Visa, Mastercard, Amex, Discover), and show a live, masked card preview.

## Features

- Luhn algorithm validation for card numbers
- Card type detection from number patterns
- Secure masking of card numbers in the UI
- Live card preview with status (valid / invalid)
- Validation history with masked entries

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (no frameworks)

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/adimishra12/credit-card-validator.git
   cd credit-card-validator
   ```
2. Open `index.html` in your browser:
   - On Mac, you can just double-click `index.html`, or
   - Use a live server extension in VS Code for auto reload.

## Project Structure

```text
.
├── index.html      # Main UI and logic
├── README.md       # Project documentation
└── .gitignore      # Git ignore rules (e.g., .DS_Store)
```

## Future Improvements

- Show more detailed card network information
- Add tests for the Luhn implementation
- Support more card providers and BIN ranges

## Author

Created by Aditya Mishra.
