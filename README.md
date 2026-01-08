# NutriHealth SaaS

A next-generation AI-powered nutrition and health tracking application.

## Prerequisites

You need **Node.js** installed on your machine to run this application.
1. Download and install Node.js from [nodejs.org](https://nodejs.org/).
2. Verify installation by running `node -v` and `npm -v` in your terminal.

## Getting Started

1.  **Install Dependencies**:
    Open a terminal in this directory and run:
    ```bash
    npm install
    ```

2.  **Run the Development Server**:
    ```bash
    npm run dev
    ```

3.  **Open the App**:
    Open [http://localhost:3000](http://localhost:3000) with your browser.

## Features

*   **Authentication**: Secure login via Google, Apple, or Email (Clerk integration).
*   **Onboarding**: Personalized profile setup (Height, Weight, Medical Conditions).
*   **Smart Dashboard**:
    *   Real-time progress tracking (Calories, Macros, Weight).
    *   AI-curated daily meal plans.
    *   Restaurant recommendations map.
    *   Health Agent insights for medical conditions (e.g., Diabetes, Gout).
*   **Cheat Mode**: Flexible diet management.
*   **Data Export**: Download weekly plans.

## Tech Stack

*   **Framework**: Next.js 14 (App Router)
*   **Language**: TypeScript
*   **Styling**: Tailwind CSS
*   **Icons**: Lucide React
*   **Animation**: Framer Motion
*   **Forms**: React Hook Form
