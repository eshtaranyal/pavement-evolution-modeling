# Data (not included)

This repository does not include any raw data. To run the workflow, provide local input files that
conform to the schemas described below.

## Required inputs

Place your private files anywhere on your machine and point to them in `config/config.yaml`.

### 1) Panel (time-series pavement condition data)
**File:** `panel.csv` (or parquet)  
**One row per section-year (or section-survey-date if you store dates).**

**Required columns**
- `section_id` (string): stable identifier for a homogeneous road section
- `year` (int) OR `survey_date` (date): observation time
- `structure_type` (string): pavement structure code (we use AF only)

**Condition indicators (AF scope)**
- `DWC` (float): coefficient of lateral friction (skid resistance)
- `SD` (float): rut depth (mm)
- `VC2_5` (float): longitudinal flatness coefficient, wavelength 2.5 m
- `VC10` (float): longitudinal flatness coefficient, wavelength 10 m
- `VC40` (float): longitudinal flatness coefficient, wavelength 40 m
- `cracked_surface_pct` (float): cracked surface percentage (visual inspection)

**Optional columns**
- `lane_count` (int), `width_m` (float), `length_m` (float)
- `construction_year` (int), `last_rehab_year` (int)
- any metadata needed for filtering or stratification

### 2) Maintenance records
**File:** `maintenance.csv`  
**One row per maintenance action (event-level).**

**Required columns**
- `section_id` (string)
- `event_date` (date)
- `maintenance_code` (string): e.g., AAO01, AAI04, AAI20
- `structure_type` (string) OR derivable from panel (workflow uses AF only)

**Recommended columns**
- `length_m` (float), `lane_count` (int), `treated_area_m2` (float)
- `notes` (string)

### 3) Traffic data
**File:** `traffic.csv`  
**One row per section (or section-year if available).**

**Required columns**
- `section_id` (string)
- `aadt` (float) OR `annual_traffic` (float)
- `truck_pct` (float): percentage of heavy vehicles
- `growth_rate_pct` (float) OR `growth_rate` (float)

**Optional columns**
- `annual_trucks` (float): if already computed
- `cumulative_trucks` (float): if already computed

## Assumptions
- Sections are homogeneous with consistent structure type, layer structure/thickness, age, width, and lane count.
- Traffic loading is represented via cumulative trucks with optional annual growth.
- Thresholds and index mappings are defined in `config/config.yaml` and dictionaries under `config/dictionaries/`.
