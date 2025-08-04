# 🎯 Complete Application Reproduction Prompt

Create a **Popular Snacks Poll** web application with the following exact specifications:

## 🏗️ **Core Architecture**
- **Backend**: ASP.NET Core 6.0 Web API with Entity Framework Core + SQLite
- **Frontend**: Pure vanilla JavaScript (no frameworks), HTML5, CSS3
- **Database**: SQLite with automatic migration and seeding
- **No Authentication**: Direct access, no login required

## 📊 **Data Model**
Create a `Snack` model with:
- `Id` (int, primary key)
- `Name` (string, required, max 100 chars)
- `Description` (string, required, max 500 chars) 
- `ImageUrl` (string, required, max 200 chars)
- `VoteCount` (int, default 0)

## 🗄️ **Database Setup**
- Use Entity Framework Core with SQLite
- Connection string: `"Data Source=snacks.db"`
- Auto-create database on startup
- Seed with exactly these 5 snacks:
  1. **Cookies** - "Delicious chocolate chip cookies." - `/cookies.jpg`
  2. **Popcorn** - "Light and fluffy movie theater snack." - `/popcorn.jpg`
  3. **Potato Chips** - "Crispy and crunchy comfort snack." - `/potato_chips.jpg`
  4. **Pretzels** - "Twisted and salted snack for sharing." - `/pretzels.jpg`
  5. **Tortilla Chips** - "Perfect for dipping with salsa." - `/tortilla_chips.jpg`

## 🔌 **API Endpoints**
Create REST API with:
- `GET /api/snacks` - Return all snacks with vote counts
- `POST /api/snacks/{id}/vote` - Increment vote count for snack
- `GET /api/snacks/{id}` - Get specific snack details
- Include vote throttling (2-second cooldown per IP)
- Add error handling and logging
- Enable Swagger documentation

## 🎨 **Frontend Layout**
**HTML Structure:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Popular Snacks Poll</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <div class="container">
        <header><h1>Popular Snacks Poll</h1></header>
        <div class="subtitle">Choose your favorite snack and vote!</div>
        <div class="snacks-grid" id="snacksGrid"><!-- Dynamic snack cards --></div>
        <div class="vote-section">
            <button id="mainVoteBtn" disabled><i class="fas fa-vote-yea"></i> VOTE</button>
        </div>
        <div class="results-summary">
            <h2><i class="fas fa-chart-bar"></i> Current Results</h2>
            <div id="resultsContainer"><!-- Dynamic results --></div>
        </div>
    </div>
    <div id="toast" class="toast"></div>
</body>
</html>
```

## 🎨 **CSS Design Specifications**

**Layout Requirements:**
- **Container**: Max-width 1200px, centered
- **Snacks Grid**: 
  - Display all 5 snacks in one horizontal row
  - Card width: 160px each
  - Gap: 1.5rem (24px) between cards
  - Total span: 896px (5×160px + 4×24px)
- **Results Section**: 
  - Max-width: 896px (exactly matches snack grid span)
  - Centered alignment

**Visual Design:**
- **Color Scheme**: 
  - Primary blue: #007AFF
  - Light blue: #E8F4FD  
  - Dark text: #333333
  - Background: #F5F5F5
  - Cards: White with subtle shadows
- **Typography**: System fonts (-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto)
- **Cards**: 
  - White background, 12px border radius
  - Hover effect: lift 3px with enhanced shadow
  - Selected state: blue border (#007AFF)
  - Image: 120px × 120px, object-fit cover, rounded
- **Vote Button**: 
  - Disabled state: gray (#CCCCCC)
  - Enabled state: blue (#007AFF) with white text
  - Icon: Font Awesome vote icon

**Results Visualization:**
- **Bar Charts**: Horizontal progress bars with:
  - Height: 28px
  - Background: #f8f9fa with inset shadow
  - Fill: Blue gradient with shimmer animation
  - Ranking emojis: 🥇🥈🥉📊 for positions
- **Total Votes**: Highlighted counter at top
- **Percentages**: Blue badges on right side

**Responsive Design:**
- **Desktop**: 5 cards in row, 896px results width
- **1280px**: Scale to 1000px container, 769px results
- **1024px**: Scale to 900px container, 764px results  
- **768px**: Stack cards vertically, full-width results
- **Mobile**: Optimized spacing and typography

## ⚡ **JavaScript Functionality**

**Core Features:**
- **Snack Selection**: Click card to select (blue highlight), enable vote button
- **Voting**: POST to API, show success toast, update UI immediately
- **Real-time Results**: Auto-refresh after voting with animated bar charts
- **Error Handling**: Toast notifications for failures
- **Vote Throttling**: Prevent spam voting

**Key Functions:**
```javascript
class SnackVotingApp {
    constructor() {
        this.snacks = [];
        this.selectedSnackId = null;
    }
    
    async loadSnacks() { /* Fetch from /api/snacks */ }
    renderSnacks() { /* Create snack cards with images */ }
    selectSnack(id) { /* Highlight selected, enable vote button */ }
    async submitVote() { /* POST vote, update UI */ }
    updateResults() { /* Render bar charts with rankings */ }
    showToast(message, type) { /* Success/error notifications */ }
}
```

**Dynamic Elements:**
- Snack cards with click handlers
- Vote count badges on cards
- Animated progress bars in results
- Toast notifications (success/error)
- Real-time percentage calculations

## 🔧 **Backend Configuration**

**Program.cs Setup:**
- Add Entity Framework with SQLite
- Enable CORS for all origins
- Serve static files from wwwroot
- Add Swagger in development
- Auto-create and seed database on startup
- Map fallback to index.html

**Controller Features:**
- Async/await patterns
- Comprehensive error handling
- Request validation
- Vote throttling with ConcurrentDictionary
- Structured logging

## 📱 **User Experience Flow**
1. **Load Page**: See 5 snack cards in horizontal row
2. **Select Snack**: Click any card (highlights blue, enables vote button)
3. **Vote**: Click VOTE button (shows success toast, updates immediately)
4. **View Results**: See animated bar chart with rankings and percentages
5. **Repeat**: Select different snack and vote again

## 🎯 **Key Quality Requirements**
- **Performance**: < 1 second load time, < 50MB memory usage
- **Responsive**: Works on desktop, tablet, mobile
- **Accessibility**: Semantic HTML, proper ARIA labels
- **Professional**: Clean design, smooth animations, error handling
- **No Dependencies**: Pure vanilla JavaScript, no frameworks
- **Real-time**: Immediate UI updates after voting

## 📦 **Project Structure**
```
SnackVotingApp/
├── Controllers/SnacksController.cs
├── Data/SnackContext.cs  
├── Models/Snack.cs
├── wwwroot/
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   └── [5 snack images].jpg
├── Program.cs
├── SnackVotingApp.csproj
└── appsettings.json
```

## 🚀 **Startup Requirements**
- Run with `dotnet run`
- Access at `http://localhost:5000`
- Auto-create SQLite database
- Serve static files and API endpoints
- Display startup message with URL

**Result**: A polished, professional snack polling application with custom AI-generated images, real-time voting, animated results visualization, and responsive design that works perfectly across all devices.
