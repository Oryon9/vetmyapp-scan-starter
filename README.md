# VetMyApp scan starter

The small workflow that starts a [VetMyApp](https://vetmyapp.com) scan in your own GitHub repository.

You don't copy this file. VetMyApp's Connect page gives you a short `.github/workflows/vetmyapp.yml` that calls it at a
fixed commit. For each run it:

1. shows VetMyApp GitHub's signed token for that run and gets VetMyApp's scan for that run only, from VetMyApp's own
   address (written into the file; nothing you pass can change it);
2. runs that scan only if it is exactly the version this commit names (its SHA-256 is written in the file);
3. checks out your code, read-only, and runs the scan on your own GitHub Actions minutes;
4. sends VetMyApp only what it found: rule names, file paths, line numbers and package versions. Never your code, and
   never a key's value.

Which checks run is VetMyApp's answer for your project. GitHub's signed token is how VetMyApp knows a report came from a
real run in your repository.

A clean report means these checks found nothing on that date. It is not a guarantee: keep testing and reviewing your app.

This is not open source. It may be used only with a VetMyApp account: see [LICENSE](LICENSE).

Questions: appsup@oryon9.com
