# 🧠 Ulcer Classification System

A role-based web application for managing the ulcer image classification workflow. Admins manage doctors and patients, while doctors upload ulcer images for classification and open the resulting reports.

## 🎥 Demo

![Ulcer Classification System demo](./src/assets/images/demo.gif)

## 💡 Features

- **Two role-based panels:** separate Admin and Doctor experiences, with routes protected by the Next.js proxy
- **Authentication:** persistent login, token validation on app load, and OTP-based password reset
- **Doctor management:** create, edit, delete, and activate or deactivate doctors, with a confirmation step before destructive actions
- **Patient management:** create, edit, delete, and assign patients to a doctor
- **Search, filters and pagination:** available on every list, including a status filter for doctors and a doctor filter for patients
- **Ulcer image classification:** doctors upload a JPEG image for a patient and the backend classifies it
- **Patient reports:** open a patient's report straight from the patients list
- **Dashboards:** statistics and charts for both roles
- **Profile management:** update personal details and change password
- **Instant feedback:** toast notifications for every create, update and delete action, with validated forms built on React Hook Form and Zod
- **Responsive interface:** collapsible sidebar and layouts that work on desktop and mobile

## 🛠️ Tech Stack

![Next.js](https://img.shields.io/badge/Next.js-000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Material UI](https://img.shields.io/badge/MUI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-593D88?style=for-the-badge&logo=redux&logoColor=white)
![RTK Query](https://img.shields.io/badge/RTK_Query-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-FC4445?style=for-the-badge&logo=chart.js&logoColor=white)

## 🚀 Getting Started

### Prerequisites

- Node.js 20 or later
- npm
- The Ulcer Classification backend API, running locally or deployed

### Installation

```bash
git clone https://github.com/Umairulislam/ulcer-classification.git
cd ulcer-classification
npm install
```

### Configuration

Create a `.env` file in the project root:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api/v1
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

- `NEXT_PUBLIC_API_URL`: base URL of the backend API, including the `/api/v1` path
- `NEXT_PUBLIC_APP_URL`: public URL of this app, used for page metadata

### Run the app

```bash
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

To create and run a production build:

```bash
npm run build
npm run start
```
