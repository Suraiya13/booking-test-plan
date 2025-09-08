# Dmoney API Load & Stress Testing

This project contains **load and stress testing** for the Dmoney booking API using **Apache JMeter**. It includes the JMeter test plan and Excel report with test results.

---

## Overview
The project aims to:

- Evaluate API performance under normal and peak loads (**Load Testing**).  
- Determine breaking points and system limits (**Stress Testing**).  
- Measure response times, throughput, and errors to ensure reliability.

---

## Prerequisites
Before running the tests, make sure you have:

- **Apache JMeter 5.6.3** installed ([Download](https://jmeter.apache.org/download_jmeter.cgi))  
- **Java with LTS** installed  
- Basic understanding of running JMeter test plans  

---

## Instructions to Run Tests

1. **Open JMeter GUI**  
   Launch Apache JMeter.

2. **Load Test Plan**  
   - Open the file `login.jmx` in JMeter.

3. **Run the Test**  
   - Click the green **Start** button in JMeter GUI.  
   - Or run from terminal (non-GUI mode):
     ```bash
     jmeter -n -t login.jmx -l dmoney.jtl -e -o Reports
     ```
     - `-n` → Non-GUI mode  
     - `-t` → Path to test plan  
     - `-l` → Save results in `.jtl` file  
     - `-e -o Reports` → Generate HTML report

4. **Generate Excel Report**  
   - Export test results to Excel using JMeter 
5. **Run Stress Test**  
   - Increase the number of users and reduce ramp-up time in JMeter.  
   - Run test and generate report similarly.

---

## Test Reports
- **Load Test Report** → https://docs.google.com/spreadsheets/d/1WrkY8WLU9Locf7PzqzdwymejJTVK8nXyzAJuk5loPMw/edit?usp=sharing 
- **Stress Test Report** → Same Excel file 
---

## Screenshots

### Load Test
** Summary Report:**  
![Load Test Request Summary](load-request-summary.png)  

**HTML Report Statistics:**  
<img width="1919" height="944" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/3ca66d65-303d-4ec0-ab13-5637bcf665b0" />





