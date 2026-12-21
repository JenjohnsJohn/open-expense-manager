# open-expense-manager

Record category expenses and reverse entries by ID.

## Run and test

Use a clean checkout. CI runs the same commands.

```sh
python -m unittest -v
```

## Example

Run `python app.py` with Python 3.12 from a fresh working directory. Commands use shell-style quoting. Enter one per line.

`record ID CATEGORY AMOUNT | void ID | total CATEGORY`

```text
record A travel 90
record B travel 50
void A
total travel
show
backup
quit
```

Expected last application result before show — `50`. Restart in the same folder to reopen `open-expense-manager.json`. Use `backup` to replace the previous snapshot, then `restore` to replace current state with that snapshot. Restore only trusted local files.

## Limitations

One currency in integer minor units. Voided entries remain visible in show. One local writer. State and backup are plaintext. Keep private data and credentials out of both files.

[Contribute](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)
