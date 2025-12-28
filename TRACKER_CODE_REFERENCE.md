# 📝 Tracker Code Samples & Reference

## Quick Code Reference Guide

### 🎯 How to Call Tracker Functions from Anywhere

If you want to programmatically interact with the tracker:

```javascript
// Save a mood programmatically
appData.dailyMoodEntries.push({
    mood: "4-Good",
    timeOfDay: "morning",
    notes: "Manual entry",
    date: new Date().toISOString().split('T')[0],
    timestamp: new Date().getTime()
});
saveData();
displayMoodHistory();

// Save a routine programmatically
appData.dailyRoutines.push({
    routine: "Meditation",
    status: "completed",
    score: 8,
    notes: "30 minute session",
    date: new Date().toISOString().split('T')[0],
    timestamp: new Date().getTime()
});
saveData();
displayDailyRoutines();

// Switch to tracker tab
navigateTo('tracker', event.target);
switchTrackerTab('mood-tracker'); // or 'productivity-tracker' or 'calendar'

// Get mood data for a month
const monthData = getMoodDataForMonth(2025, 11); // December 2025
console.log(monthData);

// Trigger tab switching
switchTrackerTab('calendar');
```

---

## 🔌 HTML Button Event Handlers

### How buttons are wired up:

```html
<!-- Mood Selection -->
<button class="mood-btn" onclick="selectMood('1-Very Bad')">😢</button>
<button class="mood-btn" onclick="selectMood('2-Bad')">😕</button>
<button class="mood-btn" onclick="selectMood('3-Okay')">😐</button>
<button class="mood-btn" onclick="selectMood('4-Good')">🙂</button>
<button class="mood-btn" onclick="selectMood('5-Excellent')">😄</button>

<!-- Time Selection -->
<button class="status-button" data-time-btn="morning" onclick="selectTimeOfDay('morning')">🌅 Morning</button>
<button class="status-button" data-time-btn="afternoon" onclick="selectTimeOfDay('afternoon')">☀️ Afternoon</button>
<button class="status-button" data-time-btn="evening" onclick="selectTimeOfDay('evening')">🌆 Evening</button>
<button class="status-button" data-time-btn="night" onclick="selectTimeOfDay('night')">🌙 Night</button>

<!-- Status Selection -->
<button class="status-button active" data-status-btn="not-started" onclick="setStatus('not-started')">⏱️ Not Started</button>
<button class="status-button" data-status-btn="in-progress" onclick="setStatus('in-progress')">🔄 In Progress</button>
<button class="status-button" data-status-btn="completed" onclick="setStatus('completed')">✅ Completed</button>

<!-- Save Buttons -->
<button class="btn btn-primary btn-full" onclick="saveDailyMood()">Save Mood Entry</button>
<button class="btn btn-primary btn-full" onclick="saveDailyRoutine()">Save Routine</button>

<!-- Tab Buttons -->
<button class="nav-tab active" onclick="switchTrackerTab('mood-tracker')">📊 Mood</button>
<button class="nav-tab" onclick="switchTrackerTab('productivity-tracker')">⚡ Productivity</button>
<button class="nav-tab" onclick="switchTrackerTab('calendar')">📅 Calendar</button>

<!-- Calendar Navigation -->
<button class="btn btn-secondary" onclick="previousMonth()">←</button>
<button class="btn btn-secondary" onclick="nextMonth()">→</button>
```

---

## 📊 Data Format Examples

### Mood Entry Example
```javascript
{
    mood: "4-Good",                    // "1-Very Bad" to "5-Excellent"
    timeOfDay: "morning",              // morning, afternoon, evening, night
    notes: "Feeling energized after workout",
    date: "2025-12-20",                // YYYY-MM-DD format
    timestamp: 1734681234567           // Unix timestamp
}
```

### Routine Entry Example
```javascript
{
    routine: "Morning Exercise",       // User-entered text
    status: "completed",               // not-started, in-progress, completed
    score: 8,                          // 1-10 scale
    notes: "30 min run, felt great",
    date: "2025-12-20",                // YYYY-MM-DD format
    timestamp: 1734681234567           // Unix timestamp
}
```

---

## 🎨 CSS Class Reference

### Container Classes
```css
.tracker-content {
    display: none;  /* Hidden by default */
}

.tracker-content.active {
    display: block;
    animation: fadeIn 0.5s ease-out;
}
```

### Button Classes
```css
.status-button {
    padding: 10px 16px;
    border: 2px solid #E8E8E8;
    border-radius: 8px;
    background: white;
    cursor: pointer;
    font-weight: 600;
    transition: all 0.3s ease;
}

.status-button.active {
    border-color: #667eea;
    background: #F0F4FF;
    color: #667eea;
}
```

### Routine Classes
```css
.routine-item {
    background: white;
    padding: 15px;
    margin: 10px 0;
    border-radius: 10px;
    border-left: 4px solid #667eea;
    display: flex;
    justify-content: space-between;
    align-items: center;
    animation: slideUp 0.3s ease-out;
}

.routine-item.completed {
    border-left-color: #10B981;
    opacity: 0.8;
}

.routine-item.in-progress {
    border-left-color: #F59E0B;
}

.routine-status.completed {
    background: #D1FAE5;
    color: #065F46;
}

.routine-status.in-progress {
    background: #FEF3C7;
    color: #92400E;
}

.routine-status.not-started {
    background: #F3F4F6;
    color: #374151;
}
```

### Calendar Classes
```css
.calendar-day {
    aspect-ratio: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
}

.calendar-day.good {
    background: #D1FAE5;  /* Green */
    color: #065F46;
}

.calendar-day.medium {
    background: #FEF3C7;  /* Yellow */
    color: #92400E;
}

.calendar-day.low {
    background: #FEE2E2;  /* Red */
    color: #991B1B;
}

.calendar-day.today {
    border: 2px solid #667eea;
    box-shadow: 0 0 8px rgba(102, 126, 234, 0.3);
}
```

---

## 🔍 Debugging & Inspection

### How to Inspect Data in Browser Console

```javascript
// View all mood entries
console.log(appData.dailyMoodEntries);

// View all routines
console.log(appData.dailyRoutines);

// Get today's moods
const today = new Date().toISOString().split('T')[0];
const todaysMoods = appData.dailyMoodEntries.filter(m => m.date === today);
console.log(todaysMoods);

// Get today's routines
const todaysRoutines = appData.dailyRoutines.filter(r => r.date === today);
console.log(todaysRoutines);

// Get moods for a specific month
const monthMoods = appData.dailyMoodEntries.filter(m => m.date.startsWith('2025-12'));
console.log(monthMoods);

// Calculate average mood
const moodValues = appData.dailyMoodEntries.map(m => parseInt(m.mood));
const average = moodValues.reduce((a,b) => a+b, 0) / moodValues.length;
console.log('Average mood:', average);

// Count completed routines
const completed = appData.dailyRoutines.filter(r => r.status === 'completed').length;
console.log('Completed routines:', completed);

// Export all data as JSON
console.log(JSON.stringify(appData, null, 2));

// Check if browser supports LocalStorage
console.log('LocalStorage available:', typeof(Storage) !== 'undefined');

// View what's in LocalStorage
console.log(localStorage.getItem('mindwellData'));
```

---

## 📱 Mobile-Specific CSS

The tracker is fully responsive. Here's how it adapts:

```css
/* Mobile (< 480px) */
@media (max-width: 480px) {
    /* Single column layouts */
    .mood-options {
        flex-wrap: wrap;
    }
    
    .status-button {
        width: 100%;
    }
    
    /* Calendar becomes more compact */
    .calendar-day {
        font-size: 12px;
    }
}

/* Tablet (480px - 768px) */
@media (min-width: 480px) and (max-width: 768px) {
    /* Two column layouts */
    grid-template-columns: 1fr 1fr;
}

/* Desktop (> 768px) */
@media (min-width: 768px) {
    /* Full layouts */
    grid-template-columns: repeat(4, 1fr);
}
```

---

## 🔔 Toast Notifications

The app uses toast messages to give user feedback:

```javascript
// Show a toast (auto-hides after 3 seconds)
showToast('😊 Mood saved successfully!');

// Custom toast examples
showToast('✅ Routine saved successfully!');
showToast('⚠️ Please select a mood');
showToast('📅 No data for this day');
showToast('🎉 Great job on completing your routine!');
```

---

## 🎯 Common Tasks & Code

### Add a Mood Programmatically
```javascript
const newMood = {
    mood: "5-Excellent",
    timeOfDay: "evening",
    notes: "Had a great day!",
    date: new Date().toISOString().split('T')[0],
    timestamp: new Date().getTime()
};
appData.dailyMoodEntries.push(newMood);
saveData();
displayMoodHistory();
showToast('😊 Mood added!');
```

### Add a Routine Programmatically
```javascript
const newRoutine = {
    routine: "Reading",
    status: "completed",
    score: 7,
    notes: "Read 30 pages",
    date: new Date().toISOString().split('T')[0],
    timestamp: new Date().getTime()
};
appData.dailyRoutines.push(newRoutine);
saveData();
displayDailyRoutines();
showToast('✅ Routine added!');
```

### Get Statistics for a Month
```javascript
function getMonthStats(year, month) {
    const start = new Date(year, month, 1);
    const end = new Date(year, month + 1, 0);
    
    const moods = appData.dailyMoodEntries.filter(m => {
        const d = new Date(m.date);
        return d >= start && d <= end;
    });
    
    const routines = appData.dailyRoutines.filter(r => {
        const d = new Date(r.date);
        return d >= start && d <= end;
    });
    
    const moodValues = moods.map(m => parseInt(m.mood));
    const avgMood = moodValues.length ? 
        (moodValues.reduce((a,b) => a+b) / moodValues.length).toFixed(1) : 0;
    
    const completed = routines.filter(r => r.status === 'completed').length;
    
    const scores = routines.map(r => r.score);
    const avgScore = scores.length ? 
        (scores.reduce((a,b) => a+b) / scores.length).toFixed(1) : 0;
    
    return {
        moodEntries: moods.length,
        avgMood: avgMood,
        completedTasks: completed,
        avgProductivity: avgScore
    };
}

// Usage
const stats = getMonthStats(2025, 11); // December 2025
console.log(stats);
```

### Filter Moods by Time of Day
```javascript
const morningMoods = appData.dailyMoodEntries.filter(m => m.timeOfDay === 'morning');
const afternoonMoods = appData.dailyMoodEntries.filter(m => m.timeOfDay === 'afternoon');
const eveningMoods = appData.dailyMoodEntries.filter(m => m.timeOfDay === 'evening');
const nightMoods = appData.dailyMoodEntries.filter(m => m.timeOfDay === 'night');
```

### Get Routines by Status
```javascript
const notStarted = appData.dailyRoutines.filter(r => r.status === 'not-started');
const inProgress = appData.dailyRoutines.filter(r => r.status === 'in-progress');
const completed = appData.dailyRoutines.filter(r => r.status === 'completed');
```

---

## 🧩 Integration with Other App Features

### How Tracker Integrates with Home Screen
```javascript
// The home screen shows basic mood from appData.moods[]
// The tracker uses appData.dailyMoodEntries[]
// Both are preserved and don't conflict

// Access home moods
appData.moods.forEach(m => console.log(m));

// Access tracker moods
appData.dailyMoodEntries.forEach(m => console.log(m));
```

### How to Access Tracker from Games
```javascript
// From a game, you can navigate to tracker
function goToTracker() {
    navigateTo('tracker', event.target);
    switchTrackerTab('productivity-tracker');
}
```

### Combine Game Progress with Productivity Tracker
```javascript
// After game completion, auto-add routine
if (colorGameScore > 70) {
    appData.dailyRoutines.push({
        routine: `Color Matching Game - Score: ${colorGameScore}`,
        status: "completed",
        score: Math.min(10, Math.floor(colorGameScore / 10)),
        notes: "Played from games section",
        date: new Date().toISOString().split('T')[0],
        timestamp: new Date().getTime()
    });
    saveData();
}
```

---

## 📚 Function Signatures & Parameters

```javascript
// Mood Functions
selectMood(mood)                          // mood: "1-Very Bad" to "5-Excellent"
selectTimeOfDay(time)                     // time: "morning" | "afternoon" | "evening" | "night"
saveDailyMood()                          // No parameters, uses currentMoodSelection & currentTimeSelection
displayMoodHistory()                      // No parameters

// Routine Functions
setStatus(status)                         // status: "not-started" | "in-progress" | "completed"
saveDailyRoutine()                       // No parameters, uses form inputs
displayDailyRoutines()                   // No parameters

// Calendar Functions
switchTrackerTab(tabName)                // tabName: "mood-tracker" | "productivity-tracker" | "calendar"
previousMonth()                          // No parameters, uses currentMonthView
nextMonth()                              // No parameters, uses currentMonthView
generateCalendar(year, month)            // year: number, month: 0-11
getMoodDataForMonth(year, month)         // year: number, month: 0-11, Returns: object with dates as keys
updateMonthlyStats(year, month)          // year: number, month: 0-11
showDayDetails(dateStr)                  // dateStr: "YYYY-MM-DD"

// Utility Functions
showToast(message)                       // message: string, shows for 3 seconds
getMoodEmoji(mood)                       // mood: number or string, Returns: emoji
initializeTrackerData()                  // No parameters
```

---

## ✅ Testing Code Snippets

### Test Mood Saving
```javascript
// Clear and reset
appData.dailyMoodEntries = [];
saveData();

// Add test mood
currentMoodSelection = '4-Good';
currentTimeSelection = 'morning';
saveDailyMood();

// Check result
console.log(appData.dailyMoodEntries);
```

### Test Routine Saving
```javascript
// Clear and reset
appData.dailyRoutines = [];
saveData();

// Add test routine
document.getElementById('routineInput').value = 'Test Exercise';
currentStatusSelection = 'completed';
saveDailyRoutine();

// Check result
console.log(appData.dailyRoutines);
```

### Test Calendar Rendering
```javascript
// Force December 2025
currentMonthView = new Date(2025, 11);
generateCalendar(2025, 11);

// Check calendar elements
console.log(document.querySelectorAll('.calendar-day').length); // Should be 35-42
```

---

**Document Version**: 1.0  
**Date**: December 2025  
**Status**: Complete Reference Guide ✅
