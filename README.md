I'm cooking up something fun.
```
⣇⠈⠙⣛⢿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡿⠿⠟⠛⣿⣿⣿
⣿⣦⠀⢻⣷⣮⡻⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠿⣫⣵⣶⠀⢀⣾⣿⣿⣿
⣿⣿⣷⣜⢿⣿⣿⣮⡻⣿⣿⣿⣿⣿⣿⣿⣿⣿⢟⣵⣾⣿⣿⠏⣠⣿⣿⣿⠿⠿
⣿⣿⣿⣿⣷⣝⠻⣿⢷⣭⣵⣶⣾⣿⣷⣶⣮⣥⣿⣿⠿⣫⡵⠟⣛⣭⣵⣶⣿⢣
⣿⣿⣿⣿⣿⣿⣿⢂⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣖⢫⣵⣾⣿⣿⣿⣿⣿⣿⣸
⣿⣿⣿⣿⣿⣿⣿⢸⡟⢛⡻⣿⣿⣿⣿⣿⢟⡛⠻⣿⢸⣿⣿⣿⣿⣿⣿⣿⡏⣿
⣿⣿⣿⣿⣿⣿⡿⣸⣆⣀⣠⣿⣿⣛⣿⣿⣄⣀⣠⣿⠸⣿⣿⢿⣟⣻⣭⣵⣾⣿
⣿⣿⣿⣿⣿⣿⡇⠀⠀⢹⣿⣏⣛⣩⣙⣋⣿⡿⠉⠀⠀⣿⣦⡻⣿⣿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⡄⠀⣼⣿⣿⣿⣿⣿⣿⣿⣷⣀⢀⣤⡻⣿⣿⣎⠻⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⣿⡇⣷⣬⣙⣿⠿⠿⠿⣿⢟⣋⣵⣆⢡⠾⣛⣭⣶⣿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣿⠟⣼⣿⣿⣿⣿⢳⣶⣶⢛⣿⣿⣿⣿⡄⣀⣹⣿⣿⣿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣏⣾⢿⣿⣿⣿⣿⡇⣿⡏⣼⣿⣿⣿⡟⣿⡜⣿⣿⣿⣿⣿⣿⣿⣿
⣿⣿⣿⡉⠨⣘⢿⡌⣿⣿⣿⣿⡇⠿⠇⣿⣿⣿⡿⢣⣿⠇⡛⠉⣿⣿⣿⣿⣿⣿
⣿⣿⣿⣷⣄⠀⠙⠷⠘⢿⣿⣿⡇⠀⠀⣿⣿⡿⠃⢿⠗⠀⢀⣾⣿⣿⣿⣿⣿⣿
⣿⣿⣿⣿⣿⣷⣄⣀⣀⣬⣻⣛⣧⣶⣦⣛⡿⣁⣀⠀⣠⣴⣿⣿⣿⣿⣿⣿⣿⣿
```
name: Update contribfolio cards

on:
  schedule:
    - cron: "17 18 * * *"
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: contribfolio-${{ github.ref }}
  cancel-in-progress: false

jobs:
  update-cards:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6
      - uses: kiimyjun/contribfolio@a367b3e1dfce2209fc7b675a5b6f9da58ac471db
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          username: "kiimyjun"
          config: WzEsIk9wZW4gU291cmNlIENvbnRyaWJ1dGlvbnMiLFtbInByOmphbWVzb25kaC9jaGltZXJhLXZvY2FsLXN5bnRoIzIzNyIsIlNwZWFrOiB0ZXh0IHN0b3BwZWQgd2hpbGUgdGhlIGF1ZGlvIHN0YXJ0ZWQgb3IgdGhlIGRpY3Rpb25hcnkgbG9hZGVkIHN0YXlzIHVuc2FpZCIsIiJdLFsicHI6aHVnZ2luZy1mYWNlLWtyZXcvbGlnaHRldmFsIzciLCJ0ZXN0KGlmZXZhbC1rbyk6IGdlbmVyYXRlIHJlcHJvZHVjaWJsZSBRd2VuIHJlc3BvbnNlcyBmb3IgdGhlIGZ1bGwgc3BsaXQiLCIiXSxbInByOmh1Z2dpbmctZmFjZS1rcmV3L2xpZ2h0ZXZhbCM1IiwidGVzdChpZmV2YWwta28pOiBhZGQgcmVwcm9kdWNpYmxlIFF3ZW4gcmVzcG9uc2UgZ2VuZXJhdGlvbiBmb3IgMjMgcHJvbXB0cyIsIiJdXV0
      - name: Commit card images
        run: |
          git add -- profile-contribfolio
          if git diff --cached --quiet; then
            exit 0
          fi
          git -c user.name="github-actions[bot]" -c user.email="41898282+github-actions[bot]@users.noreply.github.com" commit -m "chore: update contribfolio cards"
          git push
