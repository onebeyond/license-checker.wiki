# Overview

This document aims to provide a guide for users upgrading from v1 to v2. Since this library is in an early stage, we might implement some breaking changes in order to make it more convenient to use, based on users' feedback. Apologies in advance for the possible inconvenience.

## :bomb: Breaking changes

### `failOn` option no longer needs commas

On v1, you needed to provide the licenses to the `failOn` option as a list of comma-separated values:

```sh
npx @guidesmiths/license-checker --failOn license1,license2
```

We thought that it would be handier to get rid of the comma and accept several licenses in this fashion:

```sh
npx @guidesmiths/license-checker --failOn license1 license2
```

:exclamation: Please, be aware that if you continue passing the comma-separated values on v2, it will be handled as a **unique license name**, which is probably something you do not want.

:exclamation: Licenses have to be valid [SPDX](https://spdx.org/licenses/)

## :sparkles: Other changes

### `checkLicense` command to validate valid SPDX licenses

```sh
npx @guidesmiths/license-checker --checkLicense MIT
```
will output:
```sh
License MIT is SPDX compliant
```
while 
```sh
npx @guidesmiths/license-checker --checkLicense NOTSPDX
```
will output:
```sh
Error: License "NOTSPDX" is not SPDX compliant. Please visit https://spdx.org/licenses/ for the full list
```

check if a license is SPDX compliant. It is intended to be used as a standalone command. More info at [https://spdx.org](https://spdx.org/licenses/)

### Double license support

if a package accepts LISENCE1 or LISENCE2 and check for LISENCE1, it will succeed