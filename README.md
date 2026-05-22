# 💸 DMoney API Performance Testing Project

**Batch No:** 18  
**Topic:** Performance Testing with Apache JMeter  

---

## 👋 Project Overview (Simple Explanation)
In simple terms, this project simulates a digital wallet system (similar to PayPal or mobile banking applications). When multiple users log in and perform transactions at the same time, we need to ensure that the server can handle the traffic smoothly. To test this, an automated **JMeter Script (`dmoney.jmx`)** was created.

We generated artificial user traffic to test the system under the following real-world scenario:
1. **Agent Deposits:** 5 Agents performing cash deposits for 10 separate Customers.
2. **Customer Transfers:** 5 Customers sending money to another 10 Customers.
3. **Customer Payments:** 5 Customers making merchant payments to 2 separate Store Owners.

---

## 📁 Repository Structure
Your submission files are organized cleanly as follows:
* `dmoney.jmx` — The core JMeter performance test plan script.
* `Resources/` — The directory containing user credentials and target data lists:
  * `deposit.csv`
  * `sendMoney.csv`
  * `payment.csv`
* `README.md` — This project documentation guide.

---

## ⚙️ Test Script Design Highlights
* **Smart Token Management (Optimization):** To prevent server overload, the script does not log in repeatedly. It logs in *once* as an Agent and *once* as a Customer, extracts the security Bearer Token, and reuse it across all execution threads.
* **Transaction Amount Safety:** To prevent the testing accounts from running dry (`0 balance`) during iterative loops, we used a **Random Variable Controller** to generate tiny, dynamic transaction amounts.
* **120-Second Ramp-Up Time:** Load is not dropped on the server instantly. The virtual users scale up gradually over 120 seconds to replicate natural, real-world user traffic.
* **Assertions (Validation Checkpoints):** Response checkpoints are built into every single transaction to verify that responses return successful HTTP status codes (200/201 OK) and contain valid response structural formats.

---

## 📊 Test Execution Reports & Screenshots

As this is an automated performance script, manual test steps were not written in Excel. Instead, execution metrics have been captured directly from the generated JMeter HTML dashboard:

### 🎯 1. Request Summary (Pie Chart)
*This chart illustrates the distribution of total successful transactions versus failures during the load run.*

<img width="1625" height="416" alt="Screenshot from 2026-05-22 22-48-48" src="https://github.com/user-attachments/assets/acbc6a67-10c3-4081-b56a-58fcd65678de" />

### 📈 2. Statistics Report Table
*Detailed execution metrics showcasing Total Requests, Average Response Time (in milliseconds), Minimum/Maximum times, and the exact Error %.*

<img width="1626" height="448" alt="Screenshot from 2026-05-22 22-55-08" src="https://github.com/user-attachments/assets/22e7c0ee-6b5b-4721-988d-b83861026022" />

---

## 💻 How to Run This JMX File on Your PC

If you want to open and execute this performance testing script (`dmoney.jmx`) on your computer, please follow these simple steps:

### Step 1: Pre-requisites
1. Ensure **Java** and **Apache JMeter** are installed on your system.
2. The local DMoney application **Backend** (`http://localhost:5000`) and **Frontend Portal** (`http://localhost:3000`) must be active and running on your machine.

### Step 2: Running via JMeter (GUI Mode)
1. Launch Apache JMeter.
2. Go to **File > Open** and select the `dmoney.jmx` file downloaded from this repository.
3. Double-check that the file paths inside the **CSV Data Set Config** elements point correctly to your relative directory paths (e.g., `Resources/deposit.csv`).
4. Click the **Green Play Button (▶️)** at the top toolbar to start the test execution!

### Step 3: Generating the HTML Report (Non-GUI Mode)
If you wish to run the test via your command line and automatically compile the performance dashboard, open your terminal inside the project root directory and run:

### Step 3: Generating the HTML Report (Non-GUI Mode)

If you wish to run the test via your command line and automatically compile the performance dashboard, open your terminal inside the project root directory and run:

```bash
jmeter -n -t dmoney.jmx -l dmoney.jtl -e -o Reports
```

---

## ✨ Thank You for Visiting!

Thank you so much for taking the time to review my **dMoney API Performance Testing** project! 

Building and designing this performance framework has been an incredible learning journey, bridging the gap between core fintech infrastructure logic and robust software quality assurance practices.

*   🌟 **Show Your Support:** If you find this repository helpful or well-structured, please consider giving it a **Star**!
*   💬 **Let's Connect:** Have feedback, grading queries, or ideas for optimization? I'd love to learn from you! Let's connect and share ideas on **[LinkedIn](https://www.linkedin.com/in/md-rahad-mahmud-1b1464208/)**.

**Happy Testing!** 🚀
