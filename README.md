# Honey - Personal Assistant

A professional personal assistant app that helps you manage tasks, schedules, and notes with intelligent notifications and reminders.

## Framework

Vanilla JavaScript with Tailwind CSS (CDN)

## Features

### 1. Task Management
- Add tasks with title, description, date, time, and category
- Three categories: Work 💼, Personal 🏠, Social 👥
- Edit and delete tasks
- Color-coded categories for easy identification

### 2. Smart Notifications & Alarms
- Automatic notifications at scheduled task times
- Professional notification message: "Sir, your task is due: [Task Title]"
- Browser notifications (with permission)
- Snooze options: 5, 10, or 15 minutes
- Reliable notification system with 30-second check intervals

### 3. Multiple Views
- **Daily View**: All tasks scheduled for today
- **Weekly View**: All tasks for the current week, grouped by date
- **Notes View**: Personal diary entries and notes
- **Completed View**: Archive of completed tasks

### 4. Task Status Management
- Mark tasks as Done ✓
- Snooze tasks to a later time ⏰
- Restore completed tasks if needed
- Visual indicators for past due tasks

### 5. Advanced Features
- **Repeat Tasks**: Set tasks to repeat daily or weekly
- **Dark Mode**: Toggle between light and dark themes
- **Local Storage**: All data persists in browser
- **Responsive Design**: Works on desktop and mobile

### 6. Professional UX
- Clean, modern interface with soft shadows and rounded corners
- Smooth transitions and hover effects
- Clear visual hierarchy
- Intuitive navigation
- Color-coded categories
- Empty states with helpful messages

## User Flow

1. Open Honey app
2. Click "Add Task" button
3. Fill in task details:
   - Title (required)
   - Description (optional)
   - Date and Time (required)
   - Category: Work, Personal, or Social
   - Repeat: None, Daily, or Weekly
4. Task appears in Daily view if scheduled for today
5. At scheduled time, receive notification
6. Choose to mark as Done or Snooze (5/10/15 minutes)
7. View all upcoming tasks in Weekly view
8. Add personal notes in Notes view
9. Review completed tasks in Completed view

## Theme

Clean Light theme with:
- White backgrounds with soft gray borders
- Subtle drop shadows for depth
- Category-specific accent colors:
  - Blue for Work
  - Green for Personal
  - Purple for Social
- Professional typography with clear hierarchy
- Responsive grid layouts

## Data Persistence

All tasks and notes are automatically saved to browser localStorage:
- Tasks persist across browser sessions
- Notes are saved immediately
- Theme preference is remembered
- No server or account required

## Browser Permissions

For best experience, allow browser notifications when prompted. This enables desktop notifications for task reminders even when the app is in the background.