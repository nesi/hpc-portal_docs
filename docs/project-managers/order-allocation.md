---
title: Order a resource allocation
description: How project managers order a Mahuika resource allocation for a new or existing project, with an optional start date.
created_at: '2026-12-14'
tags:
- how-to
- project-manager
- allocation
---

<!-- DRAFT: replace every [TODO: ...] with the label shown in the portal, then delete this comment. -->

A resource allocation gives your project compute and storage on Mahuika.
Order one for a new project, or add another to an existing project.
To change a resource allocation you already have, see [Change resource allocation limits](change-limits.md).

## Before you start

- You need the **Project manager** role on the project.
  Project members cannot order; ask your project manager.
- The project needs a project code.
  A sync job assigns it, usually within an hour of creating the project.
  The portal shows the project name, not the code.
  To check the code is ready, use **Suggest name** in step 5.
  To find a project by its code, type the code in [TODO: search control label].
- Decide how much you need.
  Compute is in RSU and storage in TiB.
  Resource allocations are subject to the size and duration limits in force at the time.
  See [Project Extensions and New Allocations on Existing Projects](https://docs.nesi.org.nz/Getting_Started/Allocations/Allocations_and_Extensions/).

## Place the order

1. Log in to [https://hpc-portal.reannz.co.nz](https://hpc-portal.reannz.co.nz) with **Sign in with Tuakiri**.
2. Go to **Projects** and open your project.
3. [TODO: exact route to the order form from the project, for example **REANNZ Marketplace** in the sidebar.
   Confirm whether the form picks up the project or has a **Project** field to set.]
4. Find the **Mahuika** offering and click [TODO: button label, for example **Order**].
5. Next to the resource name, click **Suggest name**.
   The name should start with your project code.
   For example, the name `bsi0NNNN-1` starts with the project code `bsi0NNNN`.
   If it starts with your project name instead, the code is not ready yet.
   Leave the form and try again later.
   Keep the code at the start of the name.
   On Mahuika, the project code is your Slurm account,
   and the resource name is where your team finds it.
6. Enter your limits:
   - [TODO: compute field label] in RSU;
   - [TODO: storage field label] in TiB.
7. Under **Final configuration**, set a **Start date** if the resource allocation should wait.
   Leave it blank to have it set up as soon as the order is approved.
   See [Choose a start date](#choose-a-start-date).
8. Click [TODO: submit button label].

## Choose a start date

The **Start date** field is optional.
You cannot change it after you submit the order, so choose before you submit.

**No start date.**
Setup starts as soon as REANNZ finishes its review.

**With a start date.**
The order still needs both approvals first.
Once approved, it shows **Pending start date** until that date.
Setup then starts automatically. You do not need to do anything.

- The earliest start date is tomorrow.
  It cannot be after your project's end date.
- The portal counts dates in UTC and checks every two hours.
  Setup starts on the start date from about 1 pm in summer (NZDT) or midday in winter (NZST).
- If approval comes after the start date, setup starts as soon as REANNZ finishes its review.
- To change the start date after you submit,
  [contact our Support Team](mailto:support@nesi.org.nz?subject=HPC%20Portal%20start%20date).
  Quote your project code and resource allocation name.

## What happens next

1. An organisation owner at your institution approves or declines the order.
2. REANNZ then reviews it and makes recommendations if need be.
3. The resource allocation is set up after that review, or on the start date if you set one.

The portal sends no email at these steps, nor when an order is declined.
Ask your organisation owner if you need the outcome.
To follow the order, see [Track an order](track-order.md).
