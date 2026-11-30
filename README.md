FHIR Healthcare Analytics using Microsoft Fabric

1. Project Overview

An end-to-end healthcare data engineering project built using Microsoft Fabric and the public HAPI FHIR R4 API.

The solution extracts healthcare data, stores raw API responses, transforms data using the Medallion architecture, and prepares analytics-ready datasets.

2. Technologies Used

* Microsoft Fabric
* PySpark
* Fabric Lakehouse
* Delta Tables
* Dataflow Gen2
* Fabric Data Pipelines
* Power BI
* REST API

3. Data Source

HAPI FHIR R4 API

https://hapi.fhir.org/baseR4

FHIR resources:

* Patient
* Encounter
* Observation
* Condition

4. Project Architecture

Raw -> Bronze -> Silver -> Gold -> Power BI

Layer	Purpose
Raw	Stores original API JSON responses
Bronze	Stores ingested data in Delta format
Silver	Cleans and standardizes data
Gold	Prepares analytics-ready datasets

5. Key Features

* REST API integration using PySpark.
* Pagination-based data extraction.
* Incremental ingestion with a three-day lookback window.
* Raw JSON response preservation.
* Delta MERGE for incremental loading.
* Data cleansing and transformation.
* ETL metadata tracking.
* Audit logging and execution status tracking.
* Fabric pipeline orchestration.

6. Pipeline Orchestration

Pipeline: PL_FHIR_Healthcare_Orchestration

Execution sequence:

1. Patient ingestion
2. Encounter ingestion
3. Observation ingestion
4. Condition ingestion
5. Patient Dataflow Gen2 transformation

7. Final Data Validation

Resource	Bronze	Silver	Gold
Patient	1,468	1,468	1,468
Encounter	401	401	401
Observation	4,615	4,615	4,615
Condition	300	300	300
Total	        6,784	6,784	6,784

8. Execution Status

* Pipeline execution: SUCCESS
* ETL audit status: SUCCESS
* Bronze, Silver and Gold count validation: PASSED

9. Project Outcome

Successfully implemented a healthcare analytics data pipeline using Microsoft Fabric, covering API ingestion, incremental processing, data transformation, audit logging, and orchestration.