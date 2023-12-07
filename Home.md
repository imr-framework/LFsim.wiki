# Setting up LFsim to run low-field simulations 

## Requirements
Please install all the required Python dependencies using the requirements.txt file. 
Also, keep the keaDataProcessing.py file in the same folder. (We cannot provide this file in the repository due to proprietary issues.)

## Data Preparation
Create directories with your data in the following way:

**phantom_data folder** - This directory should contain the 3T/1.5T phantom scans that you want to simulate (Either DICOM or IMA type of files).

**NHP_data folder** - This directory should contain the 3T/1.5T NHP scans that you want to simulate (Either DICOM or IMA DICOM type of files).

**data_for_noise folder** - This directory should contain the 0.05T scans provided by the author (Not available publicly). This is a preview of its sub-directories. 

![image](https://github.com/imr-framework/LFsim/assets/105731201/09e16f5c-5726-4374-bb6f-5407e0830c51)

## Simulation of phantom and NHP images
Open the LF_sim_phantom_v5.py file. Under the "User Input" heading, change the input variables as per the following: (also applicable to LF_sim_NHP_v5.py file)

![image](https://github.com/imr-framework/LFsim/assets/105731201/bcd8052b-3511-454e-ae37-7877fcd9247d)

Now, give paths to the following variables: (same applies to NHP data)

![image](https://github.com/imr-framework/LFsim/assets/105731201/6ee9bc49-dbc5-4e64-98cc-0b1ec087f234)



That's all! Now click on **Run** and view your simulations!

