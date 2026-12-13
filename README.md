# Hospital Appointment Scheduler

A frontend demonstration of a hospital appointment calendar built with Next.js, React, TypeScript, and Tailwind CSS. It presents sample doctor schedules in day and week views.

> **Demo scope:** The repository currently uses in-memory mock data. It is a frontend scheduling prototype, not a production appointment or patient-record system. Changes are not persisted to a backend database.

## Features

- Landing page with a link to the schedule.
- Doctor selection and doctor-specific appointment filtering.
- Day view and Monday-to-Sunday week view.
- Appointment cards with patient, doctor, time, and appointment-type information.
- Colour-coded appointment categories (checkup, consultation, follow-up, and procedure).
- Sample doctor, patient, and appointment data for development.

## Technology stack

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- date-fns for date and week calculations
- React Hooks for view state and appointment selection

## Run locally

### Prerequisites

- Node.js 18 or newer
- npm

### Install and start

```bash
git clone https://github.com/JILLELLARAGHUNATH/Hospital-Scheduler.git
cd Hospital-Scheduler
npm install
npm run dev
```

Open http://localhost:3000. The home page links to the schedule at http://localhost:3000/schedule.

## Available scripts

```bash
npm run dev
npm run build
npm run start
npm run type-check
```

- `dev`: starts the Next.js development server.
- `build`: creates the production build.
- `start`: serves the production build (run `npm run build` first).
- `type-check`: runs the TypeScript compiler without emitting files.

## Project structure

```text
Hospital-Scheduler/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   └── schedule/
│       └── page.tsx
├── components/
│   ├── AppointmentCard.tsx
│   ├── DayView.tsx
│   ├── DoctorSelector.tsx
│   ├── ScheduleView.tsx
│   └── WeekView.tsx
├── data/
│   └── mockData.ts
├── hooks/
│   └── useAppointments.ts
├── services/
│   └── appointmentService.ts
├── types/
│   └── index.ts
├── package.json
└── tsconfig.json
```

## How the application is organised

- **App Router pages:** `app/page.tsx` provides the landing page and `app/schedule/page.tsx` renders the schedule.
- **Components:** calendar views, doctor selection, and appointment cards are separated into reusable React components.
- **Hook:** `useAppointments` coordinates the selected doctor, date, view mode, loading state, and appointment list.
- **Service:** `appointmentService` reads the supplied mock data and provides doctor and appointment lookup methods.
- **Types:** `types/index.ts` defines doctor, patient, appointment, status, and calendar-view models.

## Data and privacy

The sample dataset in `data/mockData.ts` is intended for local demonstration. Do not add real patient names, contact details, medical information, or appointment records to this public repository. A production system would need authenticated access, server-side authorization, secure persistence, audit logging, and appropriate privacy safeguards.

## License

No license file is currently included. Add a license before granting permission for reuse or redistribution.
