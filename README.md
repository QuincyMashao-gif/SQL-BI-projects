# SQL-BI-projects
SQL &amp; BI-projects

# Kingdoms Database Project

## Description
The Kingdoms Database Project is a relational database designed to store and manage information about kingdoms, rulers, regions, and related entities. The system demonstrates database design concepts including table relationships, primary keys, foreign keys, and SQL queries for data retrieval.

## Key Features
- Store kingdom information
- Manage rulers and leadership details
- Track regions and territories
- Define relationships between tables
- Perform SQL queries for reporting
- Data normalization and integrity constraints

## Technologies Used
- SQL Server / MySQL
- SQL (DDL & DML)
- Database design principles

## Database Structure
The database includes tables such as:
- Kingdoms
- Rulers
- Regions
- Armies (optional)
- Resources (optional)

Relationships:
- One Kingdom can have multiple Regions
- One Kingdom has one Ruler
- Regions belong to a specific Kingdom

## Setup Instructions
1. Open SQL Server Management Studio or MySQL Workbench
2. Create a new database called `KingdomsDB`
3. Run the SQL script to create tables
4. Insert sample data
5. Execute queries to retrieve information

## Example Queries
- Retrieve all kingdoms
- List rulers with their kingdoms
- Show regions per kingdom
- Filter kingdoms by size or population

## Learning Outcomes
- Database schema design
- SQL querying
- Table relationships
- Data integrity enforcement

## Future Improvements
- Add stored procedures
- Add triggers
- Create reporting views
- Connect database to a C# application

 # Business Intelligence Dashboard

## Description
This project presents a Business Intelligence (BI) dashboard designed to visualize and analyze data for decision-making. The dashboard provides interactive charts, filters, and insights to help users understand trends, performance, and key metrics.

## Key Features
- Interactive charts and graphs
- Data filtering using slicers
- KPI indicators
- Trend analysis
- Drill-down capabilities
- Clean and user-friendly layout

## Technologies Used
- Power BI Desktop
- Excel / CSV data sources
- Data modeling
- DAX calculations

## Dashboard Components
The dashboard includes:
- Overview summary section
- Performance charts
- Category comparison visuals
- Trend line graphs
- KPI cards
- Filters and slicers

## Setup Instructions
1. Install Power BI Desktop
2. Open the `.pbix` file
3. Load or refresh the dataset
4. Interact with visuals using filters

## Usage
- Use slicers to filter data
- Click charts to drill down
- Analyze trends over time
- Compare categories and performance

## Insights Provided
- Performance tracking
- Data trends
- Comparative analysis
- Key metrics visualization

## Future Improvements
- Add real-time data connection
- Improve visual design
- Add more KPI metrics
- Publish to Power BI Service 
