# CodeBook

## Data
UCI HAR Dataset - Smartphone sensor data from 30 subjects doing 6 activities.

## Variables
- subject: 1 to 30, volunteer id
- activity: WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING
- Other 86 variables: Mean and Standard Deviation of Time and Frequency domain signals from Accelerometer and Gyroscope.

## Transformations
1. Merged train and test data
2. Extracted only mean and std measurements
3. Named activities using activity_labels.txt
4. Cleaned variable names
5. Created Final_Data.txt with average of each variable for each subject and activity (180 rows)