---
title: Track an order
description: How project managers check the status of an order and know when a resource is ready.
created_at: '2026-11-13'
tags:
- how-to
- project-manager
- allocation
---

An order is a request to create or change a resource allocation:

- a new resource allocation; see [Order a resource allocation](order-allocation.md);
- a limit change; see [Change resource allocation limits](change-limits.md);
- a new end date; see [Extending a request](extend-request.md).

Each order goes to an organisation owner at your institution for approval,
then REANNZ reviews it and makes recommendations if need be.

This page is for project managers.
Project members cannot see orders; ask your project manager.

## Find your orders

The portal has no orders tab on the project. Use one of these instead.

**All your orders.**

1. Click **REANNZ Marketplace** in the sidebar.
2. Click the **Orders** tab.
3. To see one project only, filter by **Project**.

**Waiting requests at a glance.**
The **Pending requests** view on the **REANNZ allocations** page shows who each request is waiting for.
See [Check resource allocation usage](allocation-usage.md#see-your-waiting-requests).

**Orders for one resource.**

1. Open the resource: go to **Projects**, open your project, click the **Resources** tab and select the resource allocation.
2. Click the **Resource metadata** tab, then **Order history**.

## Order states

| State | Meaning |
| --- | --- |
| Pending consumer approval | Waiting for an organisation owner at your institution. |
| Pending provider approval | Approved by your institution. REANNZ is reviewing it. |
| Pending start date | Approved by your institution and REANNZ. Waiting for the start date you chose. |
| Executing | The change is being applied. |
| Done | The change is in place. |
| Rejected | Declined. The portal does not email you; ask your organisation owner why. |
| Canceled | Withdrawn. Nothing changed. |
| Erred | Something went wrong. [Contact our Support Team](mailto:support@nesi.org.nz?subject=HPC%20Portal%20Request) or [raise a support request](../getting-started/get-help.md). Quote your project code and resource allocation name. |

If an order waits too long for your institution,
ask an organisation owner there to check it.
They approve orders as described in [Approve an order](../access-enablers/approve-requests.md#approve-an-order).

## Orders with a start date

If you set a start date when you placed the order,
it shows **Pending start date** once approved, until that date.
Setup then starts automatically.
While it waits, the new resource already shows **Creating**.
This does not mean setup has started. Check the order state.
See [Choose a start date](order-allocation.md#choose-a-start-date).

## When the resource is ready

The portal does not email you when REANNZ finishes its review or marks the order done.
Check the resource instead.

| Resource state | Meaning |
| --- | --- |
| Creating | A new resource allocation is being set up, or is waiting for its start date. |
| Updating | A limit change is being applied. |
| OK | The resource allocation is ready, with the limits shown. |
| Erred | Something went wrong. [Contact our Support Team](mailto:support@nesi.org.nz?subject=HPC%20Portal%20Request). Quote your project code and resource allocation name. |

When a new resource allocation shows **OK**, your team can use it.
Point them to [Access Mahuika](../members/access-mahuika.md).
