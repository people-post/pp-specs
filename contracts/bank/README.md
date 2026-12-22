# The bank's contract

What a bank and its customers both make and check: the small profile of
[programs/bank](../../programs/bank/README.md) (BA001–BA018), implemented by pp-bank (the engine and its host) and by
the client, in pp-bank until it moves to pp-cpp-core's payment capability with pp-ledger's shared formats.

| File | What it holds | Status |
|---|---|---|
| [FORMATS.md](FORMATS.md) | Names, periods, the journal entry, the receipt, the period's tree, the series, vault and bond, faults and claims, parameters | Accepted (Hongwei, 2026-12-21) |
| [CALLS.md](CALLS.md) | Each call's signed bytes, request and answer; the order a bank checks them; refusals; the HTTPS and Amp bindings | Accepted (Hongwei, 2026-12-22) |

The vectors are [`vectors/bank_vectors.json`](../../vectors/bank_vectors.json), written by pp-bank's contract tests;
every case in one of pp-ledger's shared formats is made by pp-ledger's code.
