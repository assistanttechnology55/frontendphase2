# Todo Web Application

A modern, full-featured todo application with authentication and responsive design.

## Features

- User authentication (sign up, login, logout)
- Create, read, update, and delete tasks
- Mark tasks as complete/incomplete
- Filter tasks (All, Completed, Pending)
- Responsive design for desktop, tablet, and mobile
- Smooth animations and transitions
- Toast notifications for user feedback

## Tech Stack

- Next.js 16+ with App Router
- TypeScript
- Tailwind CSS
- Better Auth
- React Hooks
- Axios for API calls

## Getting Started

### Prerequisites

- Node.js 18 or higher
- npm or yarn package manager

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd todo-app
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Set up environment variables:
   Create a `.env.local` file in the root of your project with the following:
   ```
   NEXT_PUBLIC_BETTER_AUTH_URL=http://localhost:3000
   NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
   BETTER_AUTH_SECRET=your-super-secret-jwt-key-here-must-be-at-least-32-characters-long
   ```

4. Run the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

## Project Structure

```
my-app/
├── app/                    # Next.js App Router pages
│   ├── (auth)/            # Authentication pages
│   │   ├── login/
│   │   └── signup/
│   ├── dashboard/         # Main dashboard with tasks
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Home page
├── components/            # Reusable UI components
├── lib/                   # Utilities and API client
│   └── api-client.ts      # Centralized API client
├── styles/                # Styling and theme definitions
│   └── theme.ts           # Design system tokens
├── types/                 # TypeScript type definitions
└── public/                # Static assets
```

## Key Features Implementation

### Authentication Flow

The application uses Better Auth for authentication:

1. Users can sign up at `/auth/signup`
2. Users can log in at `/auth/login`
3. Sessions are automatically managed
4. Protected routes redirect unauthenticated users to login

### Task Management

The dashboard allows users to:

1. View all their tasks
2. Create new tasks
3. Update existing tasks
4. Delete tasks
5. Toggle task completion status
6. Filter tasks (All/Completed/Pending)

### API Integration

The application uses a centralized API client located at `lib/api-client.ts`:

- Automatically attaches JWT tokens to requests
- Handles authentication errors
- Provides type-safe API calls

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the application for production
- `npm start` - Start the production server
- `npm run lint` - Run the linter

## Learn More

To learn more about the technologies used in this project, check out the following resources:

- [Next.js Documentation](https://nextjs.org/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Better Auth Documentation](https://better-auth.com/docs)