# Duafe: Beauty and Salon Services Marketplace App

**Case study** of a client product I built as the core developer at AuraTek AI (Lahore, Pakistan).

> Duafe is owned and used by AuraTek AI's client. Its source code is private. This repository contains no proprietary code; it describes the product and my contribution.

## Problem

Beauticians and salons need a simple way to present their services and take bookings, and customers need one place to find services and book them.

## Solution

A Flutter mobile marketplace with two sides:

- **Service providers** (beauticians and salon owners) create a profile or store, then list and manage their services.
- **Customers** browse services and book appointments.
- **Payments** through Stripe, including Apple Pay and Google Pay.
- **Firebase** for authentication, user management and backend functionality.

```mermaid
flowchart LR
    SP[Beauticians and salons] -->|profiles, stores,<br/>services| APP[Flutter app]
    CU[Customers] -->|browse and book| APP
    APP <--> FB[Firebase<br/>auth, users, data]
    APP --> ST[Stripe<br/>Apple Pay, Google Pay]
```

## My role

Core developer of the app: the Flutter client, Firebase integration and the Stripe, Apple Pay and Google Pay payment flows.

## Stack

Flutter, Dart, Firebase (Authentication and backend services), Stripe, Apple Pay, Google Pay.

## What is not here

No source code, client data, keys or screenshots of the client's product.

## Related

- Profile and other case studies: [github.com/msamiullah123](https://github.com/msamiullah123)
- LinkedIn: [linkedin.com/in/muhammad-samiullah-0025a9241](https://www.linkedin.com/in/muhammad-samiullah-0025a9241/)
