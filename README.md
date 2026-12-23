# SAP ABAP Security for Splunk

**Download:** [sap_abap_security_for_splunk-1.0.0.tgz](https://github.com/zmour/sap_abap_security_for_splunk/raw/main/dist/sap_abap_security_for_splunk-1.0.0.tgz)

![Overview, with demo data](.github/overview.png)

Security of ECC, S/4HANA and BW: logons, critical transactions, user and role changes, debugger, audit log, system log. No ABAP transport.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: SAP ABAP Audit Add-on for Splunk

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The audit log must be on (RSAU_CONFIG)
- Dumps and change documents that only ABAP can read are not covered
- SAP is a trademark of SAP SE, which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- sap_index: index IN (main, sap)

## License

Apache-2.0. Bundled libraries keep their own license.
