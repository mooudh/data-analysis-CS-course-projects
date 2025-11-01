# Dog Adoption Dataset Analysis Project

A comprehensive data analysis project focusing on dog adoption patterns, breed statistics, and travel records using Python and pandas. This project was developed as part of a computer science foundations course.

## Project Overview

This project performs in-depth analysis on a dataset containing information about dogs available for adoption, their breeds, status, locations, and travel records. The analysis includes 12 distinct analytical tasks that explore various aspects of the dataset, from breed distributions to state-level statistics.

## Source

This project is based on a computer science problem proposed in the [Foundations CS course repository](https://github.com/gdv/foundationsCS/blob/main/progetti/students/project-2022.ipynb).

## Dataset Structure

The project requires the following CSV files to be placed in a `dataset/` directory:

- **`dogs.csv`**: Main dataset containing dog information including:
  - Dog IDs, names, and status (adoptable/not adoptable)
  - Breed information (primary and secondary breeds)
  - Age, size, sex
  - Location data (contact state)
  - Posted timestamps
  - Stay duration and stay cost
  - Descriptions

- **`dogTravel.csv`**: Dataset tracking dog travel records including:
  - Dog IDs
  - Manual and found state fields
  - Contact state information

- **`NST-EST2021-POP.csv`**: Population data by state for calculating travel-to-population ratios

## Dependencies

The project requires the following Python libraries:

```python
import pandas as pd
import numpy as np
import re
```

Install dependencies using:
```bash
pip install -r requirements.txt
```

Or install individually:
```bash
pip install pandas numpy jupyter
```

## Analysis Tasks

The notebook contains 12 analytical tasks:

### 1. **Filter Non-Adoptable Dogs**
   - Extracts all dogs with status that is not "adoptable"
   - Identifies 33 non-adoptable dogs from the dataset

### 2. **Count Dogs by Primary Breed**
   - Determines the number of dogs for each primary breed
   - Uses `value_counts()` to generate breed distribution statistics

### 3. **Mixed Breed Ratio Analysis**
   - Calculates the ratio between Mixed Breed and non-Mixed Breed dogs
   - Groups by primary and secondary breeds to identify:
     - 4,348 Mixed Breed dogs
     - 16,473 Non-Mixed Breed dogs
   - Identifies Pit Bull Terrier as the most common breed with Mixed Breed secondary classification (1,151 dogs)

### 4. **Breed Posting Timeline**
   - Determines the earliest and latest posted timestamps for each primary breed
   - Provides temporal analysis of when different breeds were posted to the adoption system

### 5. **State Sex Imbalance Analysis**
   - Computes the difference between male and female dogs for each state
   - Identifies **Ohio (OH)** as the state with the largest sex imbalance (208 dogs difference: 1,439 males vs 1,231 females)

### 6. **Stay Duration and Cost by Age and Size**
   - Calculates average stay duration (in days) for each age-size combination
   - Calculates average stay cost for each age-size combination
   - Results show stay durations ranging from ~87-90 days
   - Stay costs range from ~232-245 dollars across different combinations

### 7. **Dogs with Multiple Travels**
   - Identifies dogs involved in at least 3 travels
   - Lists breed information for these frequently traveling dogs
   - German Shepherd Dogs and Alaskan Malamutes appear frequently in this analysis
   - Maximum recorded travels: 11 (for German Shepherd Dogs)

### 8. **Travel Table State Correction**
   - Fixes the travel table to compute correct state information
   - Uses manual field as primary source; falls back to found field if manual is missing
   - Implements data quality improvement using NumPy's conditional selection

### 9. **Travel-to-Population Ratio by State**
   - Computes the ratio between number of travels and state population
   - Normalizes results per million population (ratio10e6)
   - Provides insights into travel patterns relative to state population sizes

### 10. **Days from Posted to Last Access**
   - Computes the number of days from posted day to last access day for each dog
   - Uses the `stay_duration` field for this calculation

### 11. **Partition Dogs by Weeks**
   - Partitions dogs according to the number of weeks from posted day to last access
   - Converts stay duration from days to weeks (rounded)
   - Allows for temporal grouping of dogs by their length of stay

### 12. **Duplicate Detection** (In Progress)
   - Attempts to find duplicates in the dogs dataset
   - Criteria: Same breeds and sex, plus at least 90% word overlap in description field
   - Currently implements grouping by breed and sex as a preliminary step

## Usage

1. Ensure all required datasets are placed in the `dataset/` folder:
   - `dataset/dogs.csv`
   - `dataset/dogTravel.csv`
   - `dataset/NST-EST2021-POP.csv`

2. Open the Jupyter notebook:
   ```bash
   jupyter notebook cs-project.ipynb
   ```

3. Run cells sequentially or execute the entire notebook

4. Configure pandas display options (set in the notebook) to view full results:
   ```python
   pd.set_option('display.max_rows', None)
   pd.set_option('display.max_columns', None)
   ```

## Key Findings

- **33 non-adoptable dogs** were identified in the dataset
- **Ohio** has the highest sex imbalance (208 more males than females)
- **Pit Bull Terriers** with Mixed Breed secondary classification are the most common combination (1,151 dogs)
- Average stay duration is approximately **87-90 days** across all age-size combinations
- Average stay cost ranges from **$232-$245** depending on age and size
- Some dogs have up to **11 recorded travels**
- German Shepherd Dogs and Alaskan Malamutes are overrepresented among dogs with frequent travels

## Project Structure

```
computer-science-project/
├── cs-project.ipynb      # Main analysis notebook
├── README.md             # This file
├── requirements.txt      # Python dependencies
└── dataset/              # Dataset directory (must be created)
    ├── dogs.csv
    ├── dogTravel.csv
    └── NST-EST2021-POP.csv
```

## Notes

- The notebook uses pandas extensively for data manipulation and analysis
- Some analysis tasks are complete while others (like duplicate detection) are still in development
- All timestamp fields are stored in ISO 8601 format
- The dataset appears to contain data spanning from 2003 to 2019 based on posted timestamps

## Future Improvements

- Complete the duplicate detection algorithm with refined text similarity matching
- Implement more sophisticated text analysis for description field comparison
- Add data visualization for better understanding of distributions and patterns
- Expand analysis to include temporal trends over time
