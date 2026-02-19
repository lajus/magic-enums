# magic-enums

[![PyPI - Version](https://img.shields.io/pypi/v/magic-enums.svg)](https://pypi.org/project/magic-enums)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/magic-enums.svg)](https://pypi.org/project/magic-enums)

-----

One day somebody told me "you should not use magic numbers". So I wrote some enums.

## Table of Contents

- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Installation

```console
pip install magic-enums
```

## Usage

```python
from magic_enums import NumbersOfSecondsIn

NumbersOfSecondsIn.ONE_MINUTE
NumbersOfSecondsIn.TWO_MINUTE
...
NumbersOfSecondsIn.ONE_HOUR
...
NumbersOfSecondsIn.ONE_DAY
...
```

For now we have `NumbersOfSecondsIn`, `NumbersOfMinutesIn`, `NumbersOfHoursIn` and `NumberOfDaysIn` that defines when applicable (e.g. round number):
 - `ONE_SECOND`, `TWO_SECONDS`, ..., `SIXTY_SECONDS` (`NumbersOfSecondsIn` only)
 - `ONE_MINUTE`, `TWO_MINUTES`, ..., `SIXTY_MINUTES` (`NumbersOfSecondsIn` and `NumbersOfMinutesIn` only)
 - `ONE_HOUR`, `TWO_HOURS`, ..., `TWENTY_FOUR_HOURS` (`NumbersOfSecondsIn`, `NumbersOfMinutesIn` and `NumbersOfHoursIn` only)
 - `ONE_DAY`, ..., `SEVEN_DAYS` (all)
 - `ONE_WEEK`, ..., `FIFTY_TWO_WEEKS` (all)
 - `ONE_MONTH_OF_{}_DAYS`, `{}` being `TWENTY_EIGHT`, `TWENTY_NINE`, `THIRTY` or `THIRTY_ONE` (all)
 - `JANUARY`, `FEBRUARY_IN_COMMON_YEAR`, `FEBRUARY_IN_LEAP_YEAR`, `MARCH`, `APRIL`, ..., `DECEMBER` (all)
 - `ONE_COMMON_YEAR`, `ONE_LEAP_YEAR`, `ONE_MILLENIAL_YEAR` (all)
 - `ONE_LEAP_DAY` (all)
 - `ONE_LEAP_SECOND` (`NumbersOfSecondsIn` only)

## License

`magic-enums` is distributed under the terms of the [MIT](https://spdx.org/licenses/MIT.html) license.
