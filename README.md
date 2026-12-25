# Blood Stock

A blood inventory tracker that shows which blood groups are available, which are running low and which units are close to expiry.

## Problem

When blood stock is recorded in registers or scattered spreadsheets, it is hard to see what is available right now. That can delay urgent requests and let units expire unused.

## Solution

Blood Stock keeps all units in one place, so staff can check availability and act on shortages early.

## Features

- Stock by blood group (A, B, AB, O; Rh+ and Rh-) and component
- Add, issue and discard units
- Low-stock alerts
- Expiry tracking, with the oldest usable units listed first
- Search for available units by blood group

## How it works

1. Staff record each unit with its blood group, component, collection date and expiry date.
2. The dashboard updates the available count.
3. Issued, expired or discarded units are removed from available stock.
4. An alert appears when a group falls below its minimum level.

## Future scope

- Donor registry and donation reminders
- Requests from hospitals
- Finding the nearest blood bank with available stock

## Note

This is a hackathon prototype and is not validated for clinical use. Compatibility testing and issue decisions must be made by qualified blood bank staff.
