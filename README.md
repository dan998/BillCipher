# BillCipher

BillCipher is a Python command-line website and IP information-gathering toolkit. Its menu groups common DNS, WHOIS, GeoIP, subnet, port-scanning, HTTP-header, URL, and related reconnaissance utilities, with several functions delegated to companion tools or external services.

## Requirements

- Python 3
- Packages listed in requirements.txt (including requests and dnspython)
- Some menu options depend on external command-line tools or third-party APIs; check the selected module before use.

## Setup

~~~bash
python -m pip install -r requirements.txt
python billcipher.py
~~~

Run from the repository root so the modules directory and supporting files can be found.

## Responsible use

Use the toolkit only on systems, domains, and IP addresses that you own or are explicitly authorized to assess. Some menu options perform active scanning or enumerate exposed services. Confirm local laws and obtain written permission before testing third-party systems.

## Project layout

- billcipher.py — main interactive menu and command dispatch.
- modules/ — supporting reconnaissance tools.
- requirements.txt — Python package list.
- update/ and websource/ — update and supporting scripts.

## Status

This is a legacy multi-tool project that includes bundled third-party modules. Review dependencies and module behavior before running it; not every menu option has been independently tested.
