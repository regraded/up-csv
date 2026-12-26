# up-csv

Export your [Up](https://up.com.au) bank transactions to CSV, for any date range.

```sh
./up-csv --from 2024-07-01 --to 2025-06-30
```

- Export all your accounts, or only the ones you choose
- One Python file, with nothing else to install

Built on the [Up API](https://developer.up.com.au/).

> [!NOTE]
> This is an unofficial tool, not affiliated with Up. It exports transactions, not official bank statements.

## Setup

You need macOS or Linux, Python 3.9 or later, and an Up account.

### 1. Get the code

```sh
git clone https://github.com/regraded/up-csv.git
cd up-csv
```

### 2. Create your Up token

On your computer, go to **[api.up.com.au/getting_started](https://api.up.com.au/getting_started)** and follow the steps. Have your phone with the Up app handy.

Only one token can be active at a time, so generating a new one expires the old one.

### 3. Run it

1. List your accounts to check that everything works:

   ```sh
   ./up-csv --list-accounts
   ```

2. When it asks for your token, paste it and press Enter. Nothing appears as you paste, which keeps your token hidden.

Your token is never saved, so the tool asks each time you run it.

**Optional: enter it once per terminal window**

Run this command exactly as it is, then paste your token at the `Up token:` prompt:

```sh
printf "Up token: "; read -rs UP_TOKEN; export UP_TOKEN; echo
```

## Usage

**Export every account**

```sh
./up-csv --from 2024-07-01 --to 2025-06-30
```

**Export one account**

```sh
./up-csv --from 2024-07-01 --account Spending
```

**Export several accounts**

```sh
./up-csv --from 2024-07-01 --account Spending --account "Holiday Fund"
```

**Choose the file name**

```sh
./up-csv --from 2024-07-01 --output transactions.csv
```

### Options

| Option | Description | Default |
| :--- | :--- | :--- |
| `--from YYYY-MM-DD` | First day to include | Required |
| `--to YYYY-MM-DD` | Last day to include | Today |
| `--account NAME_OR_ID` | Account to export; repeat for several | All accounts |
| `--output FILE` | Where to save the CSV | `up_FROM_to_TO.csv` |
| `--force` | Overwrite an existing file | Off |
| `--list-accounts` | Show your accounts and IDs, then exit | |
| `--help` | Show help, then exit | |

## Output

You get a CSV with one row per transaction, oldest first.

### CSV columns

| Column | Description |
| :--- | :--- |
| `date` | Date the transaction was made |
| `time` | Time the transaction was made |
| `account` | Account name |
| `description` | Merchant or payer |
| `message` | Payment message |
| `amount` | Negative for money out |
| `currency` | Currency of `amount` |
| `status` | `SETTLED`, or `HELD` if pending |
| `settled_date` | Date it settled; blank if pending |
| `type` | Method, such as a purchase or BPAY payment |
| `category` | Up category |
| `tags` | Your tags, separated by semicolons |
| `transfer_account` | The other account, for transfers between Up accounts |
| `foreign_amount` | Amount in the foreign currency, if any |
| `foreign_currency` | The foreign currency, if any |
| `raw_text` | Original bank text |
| `note` | Your note |
| `account_id` | Up's ID for the account |
| `transaction_id` | Up's ID for the transaction |

### Good to know

- **Dates:** both days are included in full, in your computer's timezone. Transactions are selected by when they were made, not when they settled.
- **Transfers between Up accounts:** these can appear once for each account. Filter on `transfer_account` before adding up your spending.
- **Pending transactions:** these are included, and their amounts can still change.
- **Privacy:** your data goes straight from Up to your computer. The tool only reads from Up and contacts no other service.

## Troubleshooting

| Error | Fix |
| :--- | :--- |
| `No Up token given` | Run it again and paste your token when asked, or set `UP_TOKEN` |
| `Up rejected the token` | Check your token, or [create a new one](https://api.up.com.au/getting_started). If you set `UP_TOKEN`, set it again |
| `already exists` | Add `--force`, or pick another name with `--output` |
| `matches 2 accounts` | Use the account's ID from `--list-accounts` |

## Links

- [Up API documentation](https://developer.up.com.au/)
- [Up API acceptable use policy](https://up.com.au/api-acceptable-use-policy/)

## Licence

Released under the [MIT Licence](LICENSE).
