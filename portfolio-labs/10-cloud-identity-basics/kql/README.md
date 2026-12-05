# Entra ID sign-in analysis with KQL

I used Azure Data Explorer to investigate two questions: how many `50126`
events belonged to each account and IP, and when the first successful
sign-in occurred for the account I reviewed.

[Run the two KQL queries](signin-timeline.kql) · [View the eight synthetic source events](../tests/fixtures/synthetic_signins.csv)

## 1. Count events by account and IP

I filtered for error code `50126` and grouped the results by account and
source IP. Four events matched. Three belonged to `analyst@training.invalid`
at `2001:db8::10`. The fourth belonged to a different account at a different IP.

![KQL result showing three events for one account and IP and one for another](../screenshots/01-kql-50126-count-by-user-ip.png)

## 2. Reconstruct the sign-in timeline

I filtered for `analyst@training.invalid` and `2001:db8::10`, converted the
Unix timestamps to UTC, and sorted the seven matching events by time.

The third `50126` event occurred at 08:00:10 UTC. A `50140` event followed
at 08:00:11. The first successful sign-in was to OfficeHome at 08:00:20,
exactly 10 seconds after the third `50126` event.

![Seven sign-in events sorted by UTC time, showing the ten-second interval](../screenshots/02-kql-signin-timeline.png)

## Scope

These results describe the synthetic CSV. The event order in the original
TryHackMe dataset remains unverified.
