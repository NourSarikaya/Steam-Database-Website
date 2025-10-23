# 🕹️ Steam Game Database Website

The **Steam Game Database Website** is a data analysis and visualization platform that allows users to explore, search, and compare games from the Steam store. It connects a structured **MySQL database** hosted on **Google Cloud SQL (GCP)** with a Python-based analytical and visualization interface. Users can search games by name, genre, or features (like free-to-play), view detailed statistics such as prices, developer count, ratings, and player counts, and generate dynamic, interactive visualizations for genres, sales, and MetaCritic scores.

---

## 🧰 Tools & Technologies

- **Google Cloud SQL (MySQL)** — Cloud-hosted relational database  
- **Python (pandas, SQLAlchemy)** — Data querying and analysis  
- **Plotly / Matplotlib** — Interactive and static visualizations  
- **Google Colab** — Notebook development environment  
- **GCP IAM & Cloud SDK** — Authentication and API management  

---

## ☁️ Google Cloud Setup

Authentication and configuration are done through Google Colab:

```python
from google.colab import auth
auth.authenticate_user()
project_id = "steam-mini"
!gcloud config set project {project_id}
Grant Cloud SQL client roles and enable APIs:
gcloud projects add-iam-policy-binding steam-mini \
    --member=user:YOUR_EMAIL \
    --role="roles/cloudsql.client"

gcloud services enable sqladmin.googleapis.com
Connect to Cloud SQL instance and build the SQLAlchemy engine:
from google.cloud.sql.connector import Connector, IPTypes
import sqlalchemy

connector = Connector(ip_type=IPTypes.PUBLIC)
def getconn():
    return connector.connect(
        "steam-mini:us-central1:steam-mini-db",
        "pymysql",
        user="app",
        password="AppDemo123!",
        db="classicmodels"
    )

engine = sqlalchemy.create_engine("mysql+pymysql://", creator=getconn)
🗄️ Database Design
The database contains multiple tables that store structured data about Steam games, their genres, and their characteristics. Each table is linked through foreign key relationships that maintain referential integrity.
-- Game Table
CREATE TABLE Game (
  ID INT NOT NULL,
  NAME VARCHAR(255) NOT NULL,
  DeveloperCount INT,
  DLCcount INT,
  MetaCritic INT,
  Recommendation INT,
  SteamSpyOwner BIGINT,
  SteamSpyPlayer BIGINT,
  InitialPrice REAL,
  FinalPrice REAL,
  PRIMARY KEY (ID)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- Genre Table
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
Other tables (like Features) store flags such as whether a game is free-to-play or early-access.
🔍 SQL Operations and Queries
Search for a game by keyword:
SELECT Name, ID
FROM Game
WHERE LOWER(Name) LIKE LOWER('%league%')
ORDER BY ID;
Update a game’s MetaCritic score:
UPDATE Game
SET MetaCritic = 95
WHERE ID = 312920;
Advanced Query 1 — High Price & High MetaCritic
Returns games that are both more expensive than average and have above-average MetaCritic scores:
SELECT Name, FinalPrice, MetaCritic
FROM Game
WHERE FinalPrice >= (SELECT AVG(FinalPrice) FROM Game WHERE DLCcount > 1)
INTERSECT
SELECT Name, FinalPrice, MetaCritic
FROM Game
WHERE MetaCritic >= (SELECT AVG(MetaCritic) FROM Game WHERE DeveloperCount > 1)
ORDER BY MetaCritic DESC, Name
LIMIT 15;
To optimize this query:
CREATE INDEX idx_game_metacritic ON Game (MetaCritic);
CREATE INDEX idx_game_finalprice ON Game (FinalPrice);
Advanced Query 2 — Best Free Games
Displays free-to-play games with above-average MetaCritic scores compared to other free games:
SELECT g.Name, g.MetaCritic
FROM Game g JOIN Features f ON (g.ID = f.GameID)
WHERE f.Free = TRUE
  AND g.MetaCritic >= (SELECT AVG(MetaCritic)
                       FROM Game g JOIN Features f ON (g.ID = f.GameID)
                       WHERE f.Free = TRUE)
ORDER BY MetaCritic DESC, Name
LIMIT 15;
📊 Interactive Visualizations
The project includes dynamic Plotly visualizations generated in Colab.
Genre Correlation Heatmap:
Displays average MetaCritic scores across combinations of genres.

fig = px.imshow(data,
                labels=dict(x="Second Genre", y="First Genre", color="Average Metacritic"),
                x=label, y=label)
fig.update_layout(title_text='MetaCritic Score Heatmap by Game Genre')
fig.show()
Genre Sales Distribution:
Shows total sales (in million $) by primary and secondary genre using log-scale box plots.
fig = px.box(inter, x="Type", y="TotalSales", log_y=True)
fig.update_layout(title_text='Total Sales Numbers by Genre Combination',
                  yaxis_title='Total Sales (M$)',
                  xaxis_title='Game Genre (Primary + Secondary)')
fig.show()
📁 Output Files
File	Description
Genreinteractive.html	Interactive heatmap for genre relationships
[Genre]Sales.html	Box plot for total sales by genre combination
steam-erd.png	Entity Relationship Diagram
🧱 Project Structure
steam_game_database/
│
├── steam_min.ipynb          # Main Google Colab notebook
├── steam-erd.png            # ER diagram
├── Genreinteractive.html    # Genre heatmap visualization
├── [Genre]Sales.html        # Sales plot
└── README.md                # Project documentation
👩‍💻 Author
Eminenur Sarikaya
Bachelor of Science — Computer Engineering
University of Illinois Urbana-Champaign
Skills: Python • SQL • Google Cloud • Plotly • Pandas • Data Analysis
📧 Contact: (add your email if you wish to share)

⭐ Notes
This project was designed for educational and analytical purposes.
Works with Google Colab connected to Google Cloud SQL (MySQL).
Replace credentials and project IDs with your own before running.
Run pip install cloud-sql-python-connector["pymysql"] before connecting.
🧾 License
This project is for academic demonstration purposes.
You may fork, modify, or reference it with credit to Eminenur Sarikaya.
