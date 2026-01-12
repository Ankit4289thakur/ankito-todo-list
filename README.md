# Ankito To-Do List

A productivity app focusing on consistency, scheduling, and digital wellbeing with voice and message integration.

## Features

### Home Page
- Personalized greeting: "Hi Ankito, Stay consistent today!"
- User avatar/photo display
- Three main action buttons: Set Schedule, Add Voice, Add Message
- Quick Schedule section for rapid task creation
- Active tasks list with countdown timers

### Scheduling
- **Set Schedule**: Create recurring tasks with customizable durations (7 days, 30 days, 1 year)
- **Quick Schedule**: One-off tasks with duration timers (minutes/hours)
- Filter tasks by duration range
- Consistency tracking with streak indicators

### Voice & Messages
- **Voice Recording**: Record, pause, play, and save personalized voice notes
- **Custom Messages**: Add motivational text to reminders
- Web Audio API integration for voice capture

### Digital Wellbeing
- Floating warning notifications with fire icon
- App usage tracking
- Alerts for prolonged usage

## Tech Stack

- **Frontend**: React + Vite
- **Storage**: LocalStorage for data persistence
- **Audio**: Web Audio API
- **Notifications**: Browser Notification API
- **Styling**: Tailwind CSS
- **State Management**: React Context API

## Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Steps

1. Clone the repository:
```bash
git clone https://github.com/Ankit4289thakur/ankito-todo-list.git
cd ankito-todo-list
```

2. Install dependencies:
```bash
npm install
```

3. Run development server:
```bash
npm run dev
```

4. Open in browser:
```
http://localhost:5173
```

## Build & Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Netlify

#### Method 1: Using Netlify CLI
```bash
npm install -g netlify-cli
netlify deploy --prod
```

#### Method 2: GitHub Integration
1. Push code to GitHub
2. Connect repository to Netlify
3. Set build command: `npm run build`
4. Set publish directory: `dist`
5. Deploy automatically on push

## Project Structure

```
ankito-todo-list/
├── src/
│   ├── components/
│   │   ├── Layout.tsx          # Main layout wrapper
│   │   ├── VoiceRecorder.tsx   # Voice recording component
│   │   ├── SetScheduleModal.tsx # Schedule modal
│   │   ├── QuickScheduleModal.tsx # Quick task modal
│   │   ├── WellbeingWidget.tsx  # Digital wellbeing display
│   │   └── QuickTasksList.tsx   # Active tasks list
│   ├── pages/
│   │   ├── Home.tsx            # Home page
│   │   └── Schedule.tsx         # Schedule view page
│   ├── context/
│   │   └── AppContext.tsx       # Global state management
│   ├── hooks/
│   │   └── useAudioRecorder.ts # Audio recording hook
│   ├── services/
│   │   └── storageService.ts   # LocalStorage service
│   ├── constants.ts            # App constants
│   ├── types.ts                # TypeScript types
│   ├── App.tsx                 # Main app component
│   ├── index.tsx               # React entry point
│   └── index.html              # HTML template
├── package.json
├── vite.config.ts
└── tsconfig.json
```

## Usage

### Creating a Schedule
1. Click "Set Schedule" button
2. Select duration (7 days, 30 days, 1 year)
3. Choose days and time slots
4. Optionally add voice note or message
5. Save schedule

### Quick Task
1. Enter task description in "What's next?" field
2. Select duration (minutes or hours)
3. Click "Start"
4. Complete task when timer expires

### Voice Recording
1. Click "Add Voice"
2. Click "Record" to start
3. Speak your message
4. Click "Stop" to finish
5. Click "Play" to preview
6. Click "Save" to attach to task

## Browser Requirements

- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge
- Requires microphone permission for voice recording

## Live Demo

App deployed at: (Netlify URL will be added after deployment)

## License

MIT License

## Author

Created by Ankit4289thakur using Google AI Studio

## Support

For issues and feature requests, please create an issue on GitHub.
