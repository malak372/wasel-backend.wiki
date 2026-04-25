
# Wasel Backend System Wiki

## Overview
Wasel Backend is a smart routing and incident management system.  
It allows users to report incidents, calculate routes, and receive alerts based on real-time data and external APIs.

## Tech Stack
- NestJS (Backend Framework)
- Prisma ORM
- PostgreSQL
- Docker
- External APIs (Weather / Maps)
- graphql (Bouns)

## Architecture
The system follows a layered architecture:
- Controllers → handle requests
- Services → business logic
- Prisma → database access

## Main Modules
- Routes Module
- Incidents Module
- Alerts Module
- Checkpoints Module
- Citizen Reports Module
- Auth Module

## Wiki Sections
- [Architecture](Architecture)
- [Database](Database)
- [API Endpoints](API)
- [External APIs](External-APIs)
- [Design Patterns](Design-Patterns)
- [Bouns](Bouns)
- [K6 Testing](K6 Testing)

