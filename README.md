# JMBG Validator

A small browser form that checks a Serbian JMBG (*jedinstveni matični broj građana*, the unique master citizen number) against the entered date of birth, place of birth and sex, and verifies its control digit. Written in plain JavaScript with an ES6 class and jQuery for DOM access. The UI is in Serbian.

## How it works

A JMBG has 13 digits in the form `DDMMYYYRRBBBK`. The `Validacija` class in `JMBG_class.js` checks each part:

| Digits | Meaning | Check in this app |
| --- | --- | --- |
| 1–7 (`DDMMYYY`) | Date of birth (day, month, last three digits of the year) | Must match the date picker |
| 8–9 (`RR`) | Region of birth | Must match the code of the selected place (Serbia, Vojvodina and Kosovo, codes 71–96) |
| 10–12 (`BBB`) | Serial number: 000–499 male, 500–999 female | First digit must match the selected sex |
| 13 (`K`) | Control digit | Checksum below |

The control digit is calculated from the first 12 digits `a1…a12`:

```text
m = 11 − ((7·(a1+a7) + 6·(a2+a8) + 5·(a3+a9) + 4·(a4+a10) + 3·(a5+a11) + 2·(a6+a12)) mod 11)
K = m        if m is 1–9
K = 0        if m is 10 or 11
```

The form also checks that the JMBG has exactly 13 digits and that the name is entered as a capitalized first and last name. The result is shown in green or red, and an alert lists every check that failed.

**Known limitation:** when `m` is 10 or 11, the code tries to reassign a `const`, which throws an error, so numbers whose control digit should be 0 are not validated.

## Usage

Open `JMBG_Validacija.html` in a browser. jQuery and the fonts are loaded from CDNs, so an internet connection is needed.

| File | Contents |
| --- | --- |
| `JMBG_Validacija.html` | Form and styles |
| `JMBG_class.js` | `Validacija` class and event handlers |

## Background

Built in 2019 as a JavaScript learning exercise (classes, regular expressions, jQuery). It is not an official validator. Kept as a record of early work and not actively maintained.

## License

No license has been specified; all rights reserved by the author.
