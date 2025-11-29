Welcome to the MTGFlaskApp wiki!

*Warning this is a work in progress and meant for me to learn Flask, there will be bugs*

# MTGFlask - Commander Stats Tracker


A Flask web application to track Magic: The Gathering Commander game statistics for casual playgroups. Log games, track win rates, analyze deck performance, and visualize stats with an interactive dashboard.

## ✨ Features

- **Game Logging**: Add/edit game sessions with player placements, decks, win conditions, and elimination details
- **Player & Deck Stats**: Win rates, placement distribution, most-played decks, performance trends
- **Mobile Responsive** (development): Works on desktop, tablet, and phone browsers
- **Data Migration** (development): Import existing Excel/CSV game logs into SQLAlchemy database
- **Admin Interface** (development) : Full CRUD operations for all data models
- **VPS Deployable** (development): Production-ready with SQLite/PostgreSQL support
- **Interactive Dashboard** (planned): KPI cards, charts, and responsive tables built with Bootstrap 5
- **Scryfall Integration** (planned): Hover-over card details for deck visualization

## 🎮 Demo Stats Dashboard

```
Top KPIs:                    Recent Trends:
┌─────────────────────────┐ ┌─────────────────────────┐
│ Win Rate: 42%           │ │ Player Win Trends       │
│ Total Games: 156        │ │ [Chart: Line graph]     │
│ Top Deck: Niv-Mizzet    │ │ [Chart: Pie chart]      │                │
├─────────────────────────┤ └─────────────────────────┘
│ Deck Placement Dist.    │                │
└─────────────────────────┘ 

Player Rankings Table    Game Session History
[Responsive Bootstrap table] [Nested results tables]
```

## 🛠 Tech Stack

```
Backend:     Flask + SQLAlchemy + Flask-WTF + Flask-Migrate
Frontend:    Bootstrap 5 + Jinja2 + Chart.js + SCSS
Database:    SQLite (dev) / mySQL (prod)
Deployment:  VPS (Ubuntu) + Gunicorn + Nginx + UFW
Extras:      Scryfall API + APScheduler (future cron jobs)
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8+

### Installation
```bash
git clone https://github.com/mrkeyan/mtgflaskapp.git
cd mtgflaskapp
python -m venv env
source env/bin/activate

pip install -r requirements.txt
```

### Setup Database
```bash
flask db init
flask db migrate -m "Initial migration"
flask db upgrade
```

### Run Development Server
```bash
flask run
```
Visit `http://127.0.0.1:5000`

## 📁 Project Structure

```
mtgflask/
├── app/
│   ├── main/           # Blueprints & routes
│   ├── models/         # SQLAlchemy models (Player, Deck, GameSession, GameResult)
│   ├── forms/          # WTForms (CombinedGameEntryForm, etc.)
│   ├── templates/      # Jinja2 + Bootstrap 5
│   └── static/         # SCSS, JS, CSS
├── migrations/         # Alembic migrations
├── requirements.txt
└── README.md
```

## 🧪 Example Stats Queries

Your app supports these powerful analytics out of the box:

```python
# Player win rate
player.win_rate = player.wins / player.total_games

# Deck performance by placement
deck_stats = db.session.query(Deck).join(GameResult).group_by(Deck.id)

# Recent 10 game trend
recent_games = GameSession.query.order_by(GameSession.date.desc()).limit(10)
```


## 📄 Models Overview

| Model | Key Fields | Relationships |
|-------|------------|---------------|
| `Player` | name, wins, total_games, win_rate | 1:M GameResult |
| `Deck` | name, owner_id, archetype | 1:M GameResult |
| `GameSession` | date, game_number | 1:M GameResult |
| `GameResult` | finish_place, eliminated_by, wincon | M:1 Player, Deck, GameSession |

## 🔮 Future Features

- [ ] APScheduler for weekly stats reports
- [ ] Export to CSV/PDF
- [ ] Import from CSV/Excel
- [ ] Interactive dashboard
- [ ] Scryfall integration
- [ ] Multi-league support

## 📞 Support

- Found a bug? [Open an issue](https://github.com/yourusername/mtgflask/issues)
- Feature request? [Discussion](https://github.com/yourusername/mtgflask/discussions)
- Questions? Check [Wiki](https://github.com/yourusername/mtgflask/wiki)

**Built with ❤️ for Commander playgroups everywhere!** 🧙‍♂️⚔️

***

