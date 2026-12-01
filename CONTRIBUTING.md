# Contributing

Bug reports, sample copybooks and pull requests are welcome.

## Reporting a bug

Open an issue with the copybook, a few records of the data file (made up or anonymised, never real customer data), the command or code you ran, and what you expected. Security problems go through the private report described in [SECURITY.md](SECURITY.md), not a public issue.

## Making a change

1. Install the .NET SDK with the .NET 8 and .NET 10 runtimes.
2. Build and test:

   ```bash
   dotnet build
   ```

   ```bash
   dotnet test
   ```

3. Add a test that fails without your change.
4. If you change decoding or parsing, also run the mutation check, which needs Python 3:

   ```bash
   python scripts/mutation-check.py
   ```

5. Add a line to [CHANGELOG.md](CHANGELOG.md) under a new "Unreleased" heading.

CI runs the build and tests on Ubuntu and Windows for every pull request.
