# 0002 — Shut down Gimme Gimme

Date: 2027-01-01
Status: Accepted

## Decision
The project is closed. The GitHub Actions workflow "Gimme Gimme" is disabled.

## Why
It keeps failing and the digests are no longer needed. In the last failed run checked
(2027-01-01), every Reddit source of the Mystery Maker monitor returned 404 through
ScrapingBee, and the failure email was rejected by Resend (unverified sending domain).

## To restart
`gh workflow enable "Gimme Gimme"`, after fixing the failures above.
