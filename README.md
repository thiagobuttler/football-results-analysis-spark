# Football ETL Spark MinIO

Built an end-to-end data pipeline to ingest, transform and analyze international football match data using PySpark, Spark SQL, MinIO and a Bronze/Silver architecture.

This project was developed as the final assignment for the Distributed Data Engineering and Programming course in FIAP's MBA in Data Engineering.

## Technologies
- PySpark
- Spark SQL
- MinIO
- Parquet
- Python

## Dataset
- Source: Kaggle – International football results dataset
- Data: International men's football matches

## Project Architecture
- Bronze Layer: Raw CSV ingestion
- Silver Layer: Data cleansing and standardization in Parquet format
- Analytical Layer: SQL queries to answer business questions

## Analyses Performed
1. Total number of records in the dataset
2. Number of unique home teams
3. Number of home team victories
4. Number of away team victories
5. Number of drawn matches
6. Number of matches played in each country
7. Country with the highest number of matches
8. Match with the highest total number of goals
9. Largest goal difference recorded
10. Number of matches played in Brazil
11. Number of matches played by Brazil
12. Number of victories achieved by Brazil
13. Information about the oldest match in the dataset
14. Average number of goals per match
15. Total number of goals scored across the entire dataset



## Author

Thiago Buttler