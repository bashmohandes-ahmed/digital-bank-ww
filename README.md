# Digital Bank Worldwide

Online banking for a global audience — multi-currency accounts and cross-border transfers with transparent pricing.

## Features

- **Accounts & balances** — Create an account and track balances with a clear, auditable history.
- **Transfers** — Move money between accounts with instant confirmation and reference numbers.
- **Multi-currency** — Hold and convert balances across major currencies at transparent rates.
- **Security first** — Session protection, input validation and least-privilege design throughout.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```


## Validation

```bash
python3 tests/validate.py
```

Checks the page structure, accessibility hooks and colour palette of
`index.html` (no blue or white backgrounds) and fails on insecure links.

## Author

**Ahmed Farag** — Computer & Telecommunication Engineering student, Mansoura National University.
[GitHub](https://github.com/bashmohandes-ahmed) · [Portfolio](https://bashmohandes-ahmedgithubio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ahmed-f-208266329/)

## License

MIT — see [LICENSE](LICENSE).
