# 🕹️ Steam Game Database Website

## 🎯 Project Overview
The **Steam Game Database Website** is a data analysis and visualization platform that allows users to explore, search, and compare games from the Steam store.

It connects a structured **MySQL database** hosted on **Google Cloud SQL (GCP)** with a Python-based analytical and visualization interface.

### 👥 Users can:
- 🔎 Search games by **name, genre, or features** (e.g., free-to-play)
- 📊 View detailed information about each game (prices, ratings, developer count, player counts, etc.)
- ⚖️ Compare games side by side
- 📈 Generate **interactive visualizations** for genres, sales, and MetaCritic scores

---

## 🧰 Tools & Technologies

| Tool | Purpose |
|------|----------|
| **Google Cloud SQL (MySQL)** | Cloud-hosted relational database for game data |
| **Python (pandas, SQLAlchemy)** | Query execution and data analysis |
| **Plotly / Matplotlib** | Interactive and static visualizations |
| **Google Colab** | Notebook environment for coding and cloud integration |
| **GCP IAM & Cloud SDK** | Authentication, access control, and API setup |

---

## 🗄️ Database Schema

🧩 Genre Table
CREATE TABLE Genre (
  NonGame BOOLEAN,
  Indie BOOLEAN,
  Action BOOLEAN,
  Adventure BOOLEAN,
  Casual BOOLEAN,
  Strategy BOOLEAN,
  RPG BOOLEAN,
  Simulation BOOLEAN,
  EarlyAccess BOOLEAN,
  FreeToPlay BOOLEAN,
  Sports BOOLEAN,
  Racing BOOLEAN,
  MassivelyMultiplayer BOOLEAN,
  GameID INT NOT NULL,
  PRIMARY KEY(GameID),
  CONSTRAINT Genre_ibfk_1 FOREIGN KEY (GameID) REFERENCES Game(ID)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
🗒️ Other tables (e.g. Features) are used for advanced queries involving free games and feature flags.

☁️ GCP Setup
1️⃣ Authenticate and Set Project
from google.colab import auth
auth.authenticate_user()
project_id = "steam-mini"
!gcloud config set project {project_id}
2️⃣ Grant SQL Client Role & Enable APIs
gcloud projects add-iam-policy-binding steam-mini \
    --member=user:YOUR_EMAIL \
    --role="roles/cloudsql.client"

gcloud services enable sqladmin.googleapis.com
3️⃣ Connect to Cloud SQL Instance
from google.cloud.sql.connector import Connector, IPTypes
import sqlalchemy
connector = Connector(ip_type=IPTypes.PUBLIC)
engine = sqlalchemy.create_engine("mysql+pymysql://", creator=getconn)
🔍 Example Queries
🔹 Search Game by Name
SELECT Name, ID
FROM Game
WHERE LOWER(Name) LIKE LOWER('%league%')
ORDER BY ID;
🔹 Update MetaCritic Score
UPDATE Game
SET MetaCritic = 95
WHERE ID = 312920;
🔹 Advanced Query 1 – Price & Score Analysis
Shows games both more expensive than average and with above-average MetaCritic scores.
SELECT Name, FinalPrice, MetaCritic
FROM Game
WHERE FinalPrice >= (SELECT AVG(FinalPrice) FROM Game WHERE DLCcount > 1)
INTERSECT
SELECT Name, FinalPrice, MetaCritic
FROM Game
WHERE MetaCritic >= (SELECT AVG(MetaCritic) FROM Game WHERE DeveloperCount > 1)
ORDER BY MetaCritic DESC, Name
LIMIT 15;
🔹 Advanced Query 2 – Best Free Games
SELECT g.Name, g.MetaCritic
FROM Game g JOIN Features f ON (g.ID = f.GameID)
WHERE f.Free = TRUE
  AND g.MetaCritic >= (SELECT AVG(MetaCritic)
                       FROM Game g JOIN Features f ON (g.ID = f.GameID)
                       WHERE f.Free = TRUE)
ORDER BY MetaCritic DESC, Name
LIMIT 15;
📊 Interactive Visualizations
🎨 1. Genre Correlation Heatmap
Displays average MetaCritic score combinations between genres.
fig = px.imshow(data, labels=dict(x="Second Genre", y="First Genre", color="Average Metacritic"))
fig.update_layout(title_text='MetaCritic Score Heatmap by Game Genre')
💰 2. Genre Sales Distribution
Compares total sales (in millions of dollars) by primary and secondary genre using log-scale box plots.
fig = px.box(inter, x="Type", y="TotalSales", log_y=True)
fig.update_layout(title_text='Total Sales Numbers by Genre Combination')
⚙️ Index Optimization
To improve query performance:
CREATE INDEX idx_game_metacritic ON Game (MetaCritic);
CREATE INDEX idx_game_finalprice ON Game (FinalPrice);
These indices significantly reduce query execution time for rating and price filters.
📁 Output Files
File	Description
Genreinteractive.html	Interactive heatmap for genre relationships
[Genre]Sales.html	Box plot of sales by genre
steam-erd.png	Entity-Relationship Diagram
👩‍💻 Author
Eminenur Sarikaya
Bachelor of Science, Computer Engineering
University of Illinois Urbana-Champaign
Tools: Python • SQL • Google Cloud • Plotly • Pandas
⭐ Notes
Designed for educational and analytical purposes.
Works seamlessly on Google Colab with GCP MySQL backend.
Replace credentials and project IDs before running in your environment.
