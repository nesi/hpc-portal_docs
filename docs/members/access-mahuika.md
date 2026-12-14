---
title: Access Mahuika
description: Where project members go next to use Mahuika once they belong to a project.
created_at: '2026-11-13'
tags:
- how-to
- project-member
---

The HPC Portal manages your projects and resource allocations.
You run your work on Mahuika itself, through OnDemand or SSH.

## Before you start

- You need a role on a project that holds a Mahuika resource allocation.
  See [Accept a project invitation](accept-invitation.md).
- You do not apply for an HPC account.
  It is created for you when you join a project with a resource allocation.
  This can take a short while.
- Before you first connect, read
  [First Time Login](https://docs.nesi.org.nz/Getting_Started/Accessing_the_HPCs/First_Time_Login/).

## Find your Slurm account

Your project code is your Slurm account on Mahuika.
You need it to submit jobs, for example `#SBATCH --account=bsi0NNNN`.

The portal shows the project name, not the code.
Find the code in the resource name instead:

1. Log in to [https://hpc-portal.reannz.co.nz](https://hpc-portal.reannz.co.nz) with **Sign in with Tuakiri**.
2. Go to **Projects**, open your project and click the **Resources** tab.
3. Read the resource name.
   The project code is the part before the hyphen.
   For the resource name `bsi0NNNN-12345`, the project code and Slurm account is `bsi0NNNN`.

If the name does not start with a code like this, ask your project manager.
[TODO: confirm another place the code shows, for example a field on the resource page.]

On Mahuika, this lists the Slurm accounts you can use:

```sh
sacctmgr show associations user=$USER format=account
```

## Connect with OnDemand or Jupyter

OnDemand runs in your web browser. It is the easiest way to start.

1. Go to [https://ondemand.nesi.org.nz](https://ondemand.nesi.org.nz).
2. Log in with your institution account through Tuakiri.
3. Pick an app, for example **JupyterLab**, RStudio or a virtual desktop.

See the [OnDemand overview](https://docs.nesi.org.nz/Interactive_Computing/OnDemand/OnDemand_Overview/)
and the [JupyterLab guide](https://docs.nesi.org.nz/Interactive_Computing/OnDemand/Apps/JupyterLab/JupyterLab_Overview/).

## Connect with SSH

To use a terminal, set up SSH once.
Follow [Standard Terminal Setup](https://docs.nesi.org.nz/Getting_Started/Accessing_the_HPCs/Standard_Terminal_Setup/).
If you cannot connect, see [Login Troubleshooting](https://docs.nesi.org.nz/Getting_Started/Accessing_the_HPCs/Login_Troubleshooting/).

For other ways to connect, see
[Connecting to the Cluster](https://docs.nesi.org.nz/Getting_Started/Accessing_the_HPCs/Connecting_to_the_Cluster/).

## Get help

- Questions about your project, its members or its resource allocation: ask your project manager.
- Problems with Mahuika or the portal:
  [Contact our Support Team](mailto:support@nesi.org.nz?subject=HPC%20Portal%20Request).
- Outages and maintenance: see [System Status](https://docs.nesi.org.nz/Getting_Started/Getting_Help/System_Status/).

For more ways to get help, see [Contacting Support](https://docs.nesi.org.nz/Getting_Started/Getting_Help/Contacting_Support/).
