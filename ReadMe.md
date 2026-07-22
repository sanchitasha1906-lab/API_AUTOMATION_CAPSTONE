# Employee Management API Automation Framework

A Data-Driven REST API Automation Framework built using **Python**, **Pytest**, **Requests**, and **JSON Schema Validation**.

Key Features & Implementation
Data-Driven Testing (DDT): Request bodies are dynamically loaded from post_data.json and patch_data.json using custom loader utilities (data_loader.py).

API Chaining: Pytest module fixture (created_employee) sends a POST request, extracts the dynamic ID, and chains it sequentially to GET, PATCH, and DELETE requests.

Robust Assertions:

Status Code: Asserts numeric code (201 Created, 200 OK).

Status Reason: Asserts string status reason (Created, OK).

Response Time: Ensures response latency remains within SLA thresholds (< 3.0s).

Headers: Verifies presence and exact value of Content-Type: application/json.

JSON Schema Validation: Uses jsonschema library to strictly validate response structure and field data types.

Reporting: Automatically compiles test results into report.html via pytest-html.

---

## 📌 Project Architecture

```text
PythonProject7/
├── config/
│   └── config.py               # Framework configuration settings
├── test_data/
│   ├── post_data.json          # Payload for POST requests (DDT)
│   ├── patch_data.json         # Payload for PATCH requests (DDT)
│   ├── data_loader.py          # Utility to load external JSON files
│   └── schema_validators.py    # JSON Schemas for response validation
├── tests/
│   └── test_employee_api.py    # Main Pytest test execution file
├── db.json                     # Local mock database for json-server
├── pytest.ini                  # Pytest configuration settings
├── requirements.txt            # Python dependencies
└── report.html                 # Auto-generated execution report

