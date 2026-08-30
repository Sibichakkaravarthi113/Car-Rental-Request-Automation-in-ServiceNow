# 🚗 Car Rental Request Automation in ServiceNow

A ServiceNow-based automation project that streamlines the **car rental request process** using Service Catalog, Flow Designer, approvals, vehicle reservation, and automated Catalog Task creation.

---

## 📌 Project Overview

The **Car Rental Request Automation** project demonstrates how ServiceNow can be used to convert a manual car rental process into a structured and automated workflow.

Users can submit a car rental request through a **Service Catalog item** by providing details such as:

- Requested date
- Pickup location
- Drop location
- Vehicle type
- Preferred vehicle
- Number of passengers
- Rental duration

Once the request is submitted, the configured **Flow Designer** automation processes the request through the required approval and fulfillment stages.

The workflow automatically creates the required **Catalog Task** for the transport team, allowing them to view and process vehicle assignment requests directly from the **Catalog Tasks** module.

---

## 🎯 Objectives

The main objectives of this project are:

- Automate the car rental request process.
- Provide a structured Service Catalog request form.
- Capture all required rental information in a standardized format.
- Automate approval and fulfillment activities.
- Validate vehicle availability before assignment.
- Automatically create vehicle assignment tasks.
- Maintain request and task traceability.
- Reduce manual coordination between requesters and the transport team.
- Demonstrate practical ServiceNow development and automation capabilities.

---

## 🏗️ Project Architecture

```text
                ┌──────────────────────┐
                │      End User        │
                │  Service Portal /    │
                │   Service Catalog    │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   Car Rental Request │
                │    Catalog Item      │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   Catalog Variables  │
                │                      │
                │ • Vehicle Type       │
                │ • Preferred Vehicle  │
                │ • Requested Date     │
                │ • Pickup Location    │
                │ • Drop Location      │
                │ • Passengers         │
                │ • Rental Duration    │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │     Flow Designer    │
                │      Automation      │
                └──────────┬───────────┘
                           │
                 ┌─────────┴─────────┐
                 ▼                   ▼
        ┌────────────────┐   ┌──────────────────┐
        │    Approval    │   │ Vehicle / Rental │
        │    Process     │   │ Availability     │
        └───────┬────────┘   └────────┬─────────┘
                │                     │
                └──────────┬──────────┘
                           ▼
                ┌──────────────────────┐
                │ Vehicle Assignment   │
                │       Task           │
                │     (sc_task)        │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   Transport Team     │
                │ Reviews Catalog Task │
                │ & Assigns Vehicle    │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   Request Completed  │
                └──────────────────────┘
