# 🏈 Football Team Management Database (SQL Project)
---

## WHAT
- Designed and implemented a fully normalized relational database for a professional football team.
- Built a 10-table SQL database to manage players, coaches, contracts, games, practices, injuries, statistics, attendance, positions, and equipment.
- Developed an Entity-Relationship (ER) diagram and translated it into a working relational schema.
- Implemented and queried the database using SQL in a relational database management system (RDBMS).
- Project completed as the culminating assessment for advanced database design coursework.

---
## DATABASE DESIGN (ER DIAGRAM)

The Entity-Relationship Diagram (ERD) below illustrates the logical structure of the database, including primary keys, foreign keys, and relationship cardinalities (1:1, 1:M, M:N).

![Database Design ER Diagram](database-design.png)

**Design Highlights:**
- Clearly defined primary and foreign key relationships
- Junction tables used to resolve many-to-many relationships
- Normalized to Third Normal Form (3NF)
- Business rules enforced through relational constraints

---
## WHY
- Professional sports teams generate large volumes of operational and performance data.
- Real-time updates (injuries, contracts, game statistics) directly impact strategic decisions.
- A properly structured database ensures:
  - Data integrity and normalization
  - Efficient querying
  - Elimination of redundancy and anomalies
  - Scalable design for dynamic team operations

This project demonstrates the ability to design and implement a production-ready database system aligned with real-world organizational needs.

---

## TOOLS & TECHNOLOGIES
- **SQL** – Data Definition Language (DDL) and Data Manipulation Language (DML)
- **Relational Database Management System (RDBMS)** – Schema creation and query execution
- **Entity-Relationship Modeling**
- **Normalization (1NF, 2NF, 3NF)**
- **Primary Keys, Foreign Keys, Composite & Surrogate Keys**
- **Joins, Aggregations, Subqueries**

---

## GOAL
To design and build a relational database that supports the operational, performance, and logistical needs of a professional football organization.

**Core Objectives:**
- Model complex relationships between players, positions, games, and contracts.
- Support real-time updates for injuries and player availability.
- Track detailed player performance metrics per game.
- Ensure database integrity and eliminate anomalies.
- Enable meaningful SQL queries for reporting and decision-making.

---

## DATABASE STRUCTURE

### Total Tables: 13

1. PLAYER  
2. COACH  
3. CONTRACT  
4. INJURY  
5. GAME  
6. STATISTIC  
7. PRACTICE  
8. ATTENDANCE  
9. POSITION  
10. EQUIPMENT  
11. PLAYER_POSITION
12. PRACTICE_EQUIPMENT
13. GAME_EQUIPMENT

---

## KEY DESIGN FEATURES

### Many-to-Many Player–Position Relationship
- Implemented via junction table to allow players to play multiple roles.
- Supports modern football dynamics (e.g., WR + Kick Returner).

### Real-Time Performance Tracking
- STATISTIC table records per-game performance:
  - Passing yards
  - Rushing yards
  - Touchdowns
  - Tackles
  - Interceptions

### Injury Tracking System
- Tracks:
  - Injury type
  - Start date
  - Estimated recovery
  - Actual recovery date
- Supports real-time player availability updates.

### Contract Management
- Stores salary, bonuses, signing date, expiration date.
- Links contracts to both players and coaches.

### Practice & Attendance Monitoring
- Attendance status:
  - Full
  - Partial
  - Absent
- Enables availability reporting before games.

### Equipment Asset Tracking
- Tracks:
  - Equipment type
  - Quantity
  - Condition
- Supports inventory auditing.

---

## SAMPLE SQL CAPABILITIES

The database supports advanced queries such as:

- Identify players currently injured and unavailable.
- Calculate total touchdowns per player per season.
- Retrieve players who play multiple positions.
- Determine average rushing yards per game.
- List contracts expiring within the current year.
- Analyze practice attendance trends.
- Track equipment inventory shortages.

---

## QUANTIFIABLE RESULTS

- 10+ fully normalized tables
- 10+ primary keys and 15+ foreign key constraints
- Multiple relationship types implemented (1:1, 1:M, M:N)
- 50+ total attributes across all entities
- 5+ rows per table populated with diverse data types
- 20+ SQL queries written to validate relational integrity and extract insights
- Zero redundancy and no update/delete anomalies (3NF compliance)

---

## THE IMPACT

- Demonstrated ability to translate business requirements into relational database architecture.
- Designed a scalable schema capable of handling real-time operational data.
- Applied normalization principles to eliminate redundancy.
- Implemented complex relationship structures common in enterprise systems.
- Strengthened expertise in:
  - Database modeling
  - SQL querying
  - Data integrity enforcement
  - Relational schema implementation

---

## SKILLS DEVELOPED

- Relational Database Design
- ER Diagram Development
- SQL (DDL & DML)
- Primary & Foreign Key Constraints
- Composite Keys
- Junction Tables
- Query Optimization
- Business Rule Implementation in Schema Design