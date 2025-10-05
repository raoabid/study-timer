# Study Timer

A comprehensive offline study schedule timer with dual timeline views and smart activity management.

## Features

### ⏰ **Smart Timer Management**
- **Real-time countdown** with MM:SS display
- **Auto-advance** through scheduled activities
- **Manual navigation** with Previous/Next controls
- **Smart slot detection** based on current time
- **Break period handling** with special styling

### 📅 **Dual Timeline Views**
- **Horizontal Timeline**: Card-based layout with detailed descriptions
- **Vertical Timeline**: Condensed list view showing full day overview
- **Toggle between views** with a single click
- **Progress tracking** showing completed vs total activities

### 🎯 **Schedule Management**
- **Weekly schedule** with different activities per day
- **12-hour time format** (4:15 PM instead of 16:15)
- **Duration display** showing minutes for each activity
- **Break detection** with visual styling (Namaz breaks)
- **Activity descriptions** with detailed instructions

### 🎨 **User Experience**
- **Responsive design** works on desktop and mobile
- **Keyboard shortcuts** (Space, N, P, R, F, M)
- **Audio chimes** with mute toggle
- **Fullscreen mode** for distraction-free studying
- **Asia/Karachi timezone** support

### 🔧 **Technical Features**
- **Single HTML file** - works completely offline
- **No dependencies** - just double-click to run
- **LocalStorage** for preferences (mute state, selected day)
- **Tab sleep recovery** - resumes correctly when tab becomes active
- **Midnight rollover** - automatically switches to new day

## Usage

1. **Open `index.html`** in any modern web browser
2. **Select your day** using the day buttons (Mon-Sun)
3. **Choose timeline view** (Horizontal or Vertical)
4. **Click Start** to begin the timer
5. **Use controls** or keyboard shortcuts as needed

## Keyboard Shortcuts

- **Space**: Start/Pause timer
- **N**: Next activity
- **P**: Previous activity  
- **R**: Reset to current day
- **F**: Toggle fullscreen
- **M**: Toggle mute

## Schedule Structure

Each day contains activities with:
- **Start/End times** in 24-hour format
- **Title** and **description** for each activity
- **Type** field for breaks (adds special styling)
- **Duration** automatically calculated and displayed

## Customization

Edit the `SCHEDULE` object in the JavaScript section to modify:
- Activity times and durations
- Titles and descriptions
- Break periods
- Daily schedules

## Browser Compatibility

Works in all modern browsers:
- Chrome/Chromium
- Firefox
- Safari
- Edge

## File Structure

```
study-timer/
├── index.html          # Complete application (HTML + CSS + JS)
├── schedule.json       # Original schedule data (reference)
└── README.md          # This file
```

## Development

The application is built as a single HTML file containing:
- HTML structure
- CSS styling with responsive design
- JavaScript logic with timer management
- Schedule data embedded inline

## License

MIT License - Feel free to use and modify for your study needs.

---

**Note**: This is an offline-first application designed for personal study management. No internet connection required after initial download.
