# Case Study: Healthcare Patient Tracking Analysis using Power BI

**Aim**

To analyze a healthcare patient tracking dataset using Power BI, perform data preparation and exploratory analysis, create suitable calculations and visualizations, and develop an interactive dashboard to support patient monitoring and operational decision-making.

**Case Study Overview**

A healthcare organization maintains patient tracking information such as patient status, admission and discharge dates, approved days, insurance details, authorization information, and extension requirements.

As a data analyst, analyze the given dataset and develop a Power BI dashboard that helps hospital staff understand the current patient situation and identify cases that may require attention.

**Procedure**

**1. Import the Dataset**

Import the given Healthcare Patient Tracking Excel dataset into Power BI.

**2. Data Preparation**

Open Power Query and perform the necessary data-cleaning operations based on the dataset, such as:

- Removing unnecessary columns
- Renaming columns
- Correcting data types (set Admission Date and Discharge Date to Date format, Approved Days to Whole Number)
- Handling missing or incorrect values (blank Discharge Dates indicate currently active patients)
- Filtering unnecessary records (remove duplicate patient IDs or test entries)

**3. Understand and Analyze the Data**

Explore the available fields and identify important information related to:

- Patient status (Active, Discharged, Pending)
- Admission and discharge dates
- Approved days and patient stay length
- Insurance provider and coverage details
- Authorization status
- Extension requirements and approval status
- Other relevant patient information (diagnosis, department, attending physician, etc.)

**4. Create Required Calculations**

Create appropriate DAX measures or calculated columns wherever required for the analysis.

**Measures:**

Total Patients
```dax
Total Patients = DISTINCTCOUNT('PatientTracking'[PatientID])
```

Active Patients
```dax
Active Patients = CALCULATE([Total Patients], 'PatientTracking'[PatientStatus] = "Active")
```

Discharged Patients
```dax
Discharged Patients = CALCULATE([Total Patients], 'PatientTracking'[PatientStatus] = "Discharged")
```

Average Length of Stay
```dax
Average Length of Stay = AVERAGE('PatientTracking'[LengthOfStay])
```

Pending Extensions
```dax
Pending Extensions = CALCULATE([Total Patients], 'PatientTracking'[ExtensionStatus] = "Pending")
```

**Calculated Columns:**

Length of Stay
```dax
Length of Stay = 
IF(
    ISBLANK('PatientTracking'[DischargeDate]), 
    DATEDIFF('PatientTracking'[AdmissionDate], TODAY(), DAY), 
    DATEDIFF('PatientTracking'[AdmissionDate], 'PatientTracking'[DischargeDate], DAY)
)
```

Days Variance
```dax
Days Variance = 'PatientTracking'[Length of Stay] - 'PatientTracking'[ApprovedDays]
```

Stay Status
```dax
Stay Status = 
IF('PatientTracking'[Days Variance] > 0, "Overstay", 
IF('PatientTracking'[Days Variance] < 0, "Understay", "Within Approved"))
```

**5. Perform Exploratory Analysis**

- Determine total patient count and breakdown by status (active vs. discharged).
- Calculate average length of stay across all patients.
- Identify patients whose actual stay exceeds approved days (overstay cases).
- Analyze the distribution of patients across insurance providers.
- Review pending authorizations and extension requests.
- Examine admission trends over time (monthly/quarterly).
- Identify departments or physicians with the highest patient volume.

**6. Develop an Interactive Dashboard**

Create a single report page containing the following visuals:

- KPI Cards: Total Patients, Active Patients, Average Length of Stay, Pending Extensions
- Donut Chart: Patient Status Distribution (Active vs. Discharged vs. Pending)
- Bar Chart: Total Patients by Insurance Provider
- Column Chart: Monthly Admissions Trend
- Table/Matrix: Cases Requiring Attention (patients with overstay or pending extension status, highlighted using conditional formatting)
- Slicers: Patient Status, Insurance Provider, Admission Date Range

**7. Identify Insights and Recommendations**

- Analyze the percentage of patients exceeding approved days and recommend discharge process improvements.
- Identify insurance providers with the highest pending authorizations and suggest dedicated follow-up.
- Highlight departments or periods with unusually high patient volumes and recommend resource allocation.
- Review extension approval turnaround and recommend process improvements if delays are found.

**Output**
<img width="1058" height="568" alt="image" src="https://github.com/user-attachments/assets/2ad7e9ce-fd58-4d2c-ab32-ccd65ce0f7a6" />


**Result**

Thus, the healthcare patient tracking data was successfully analyzed using Power BI, and an interactive dashboard was developed to identify important patient patterns, cases requiring attention, and operational insights for healthcare management.
