# Assignment 1 | Introduction to Unix

## Programmer Information
- Programmer Name: VIGNESH GUTTA
- Language of the Script: Unix / Bash
- Date Submitted: 09/12/2024

## Description
This Unix script (`assignment_script.sh`) is designed to:  
1. Retrieve all secondary assemblies for human chromosome 1 from the UCSC Genome Browser  
2. Unzip the downloaded files  
3. Create a summary file (`data_summary.txt`)  
4. Append detailed information about each file, including:  
   - File name, size, and permissions  
   - The first 10 lines of each assembly  
   - Total number of lines in each assembly  

It automates the process so users can quickly view and analyze chromosome 1 data without manually opening each file.

## Requirements
1. `wget` → For downloading chromosome 1 assemblies from UCSC (tested with version 1.21.5)  
2. `gunzip` → For unzipping downloaded `.gz` files  

## Steps to Execute the Script
1. Download the repository to the system and name it `UnixASG.sh`  
2. Open the terminal window  
3. Navigate to the directory where the script is saved using the `cd` command  
4. To run the script use: `./UnixASG.sh`  

## Generated Files
- `Informatics_573` → All downloaded and unzipped chromosome assemblies are stored  
- `data_summary.txt` → Contains a list of files, the first 10 lines of each file, the name of the file, and the total number of lines it contains  

## How to Check if It Worked
1. `ls Informatics_573/` → Check downloaded data  
2. `cat data_summary.txt` → View the summary file  

If the files exist and the summary shows proper details, the script worked correctly.
