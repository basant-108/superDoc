# SuperDoc Healthcare

SuperDoc Healthcare is an early-stage healthtech product currently in MVP development.

The product is being built as a mobile-first healthcare platform for doctors, small clinics, and patients in India. The current MVP focuses on appointment booking, token-based clinic flow, doctor availability, digital prescriptions, patient records, and multi-clinic management.

## Problem

Many small clinics still manage appointments, prescriptions, clinic slots, patient records, and follow-ups manually through paper registers, phone calls, or WhatsApp.

This creates problems such as scattered patient history, missed prescription records, unclear appointment status, difficulty managing tokens, and confusion when doctors operate from multiple clinic locations.

## Solution

SuperDoc provides a simple digital workflow for both patients and doctors.

Patients can search doctors, filter by location/category/availability, book appointments, view appointment history, upload prescriptions, and manage family patient profiles.

Doctors can manage clinics, weekly slots, daily appointments, token flow, patient prescription creation, clinic status, appointment movement between clinics, and completed appointment history.

## Core Features Built

- Patient and doctor OTP login
- First-time signup flow for both patient and doctor
- Role-based Patient and Doctor mobile app experience
- Patient profile and family patient management
- Doctor profile and category/speciality support
- Doctor clinic management with city, area, pincode, address, location, and weekly slots
- Location-based doctor search by city, area, and pincode
- Category-based doctor discovery
- Available-only doctor filtering
- Paginated doctor search with infinite scroll
- Doctor profile with clinic-wise availability
- Advance appointment booking from today to next 7 days
- Slot availability integration with backend
- Token-based appointment display
- Patient upcoming appointments and appointment details
- Patient appointment cancellation with confirmation
- Patient records with paginated appointment history
- Prescription upload for completed appointments
- Prescription preview with text/image view
- Doctor Today screen with clinic and appointment views
- Clinic active/inactive management
- Move appointments between clinics
- Doctor prescription creator
- Multiple symptoms, multiple diagnosis, medicines, advice, and follow-up
- Save prescription and complete appointment flow
- Doctor completed appointment history
- Lazy loading of detailed appointment and doctor information

## Target Users

SuperDoc is initially focused on doctors, small clinics, and patients in India, especially in Tier 2 and Tier 3 cities where clinics commonly depend on manual appointment, token, and prescription workflows.

## Current Stage

The product is currently in MVP development.

The frontend is built with Expo React Native and TypeScript. Backend integration with SuperDocBE is underway and already connected for major flows such as login, profiles, doctor search, clinics, availability, appointments, records, and prescriptions.

## Current Infrastructure Needs

- Backend application hosting
- PostgreSQL database
- Secure prescription/report file storage
- Push notifications for appointment and follow-up reminders
- Monitoring and backups as usage grows

## Planned AWS Usage

SuperDoc can use AWS for reliable and secure cloud infrastructure, including:

- Amazon EC2 for backend application hosting
- Amazon RDS for PostgreSQL database hosting
- Amazon S3 for prescription and report file storage
- AWS monitoring, backup, and security services as the product grows

## Founded

June 2026

## Industry

Healthcare Technology / HealthTech

## Status

MVP under active development.
