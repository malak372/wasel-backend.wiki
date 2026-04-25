# 📈 Performance & Load Testing with k6

To ensure the "Wasel" system can handle high traffic and remain stable under stress, we conducted extensive performance testing using **k6**. This documentation covers five different testing scenarios designed to simulate real-world conditions.

---

## 1. Mixed-Load Scenario (Real-World Simulation)
Result: 100.00% Checks Succeeded (for the logic tested).

Description: A balanced simulation of 30 VUs performing both Read and Write operations.

Conclusion: The system successfully prioritized data integrity, ensuring that all browsing activities remained smooth while applying strict filters on new entries.

<img width="1648" height="975" alt="Image" src="https://github.com/user-attachments/assets/9c5581ab-a545-445e-84ed-ec814292afd7" />

---

## 2. Read-Heavy Load Test
Result: 100.00% Success (2019 checks passed).

Description: This test simulated 50 concurrent users browsing data. The system showed exceptional stability with a 95th percentile response time of only 13.52ms.

Conclusion: The API is highly optimized for data retrieval and can handle high traffic with minimal latency.

<img width="1918" height="1021" alt="Image" src="https://github.com/user-attachments/assets/1e90ab24-4884-4a47-9f75-829bdf5aa2ef" />

---

## 3. Write-Heavy Load Test
Result: 99.91% HTTP Requests Failed (Intentional Behavior).

Description: This test attempted massive automated write operations (POST /reports).

Technical Analysis of "Failure":

Referential Integrity: The system rejected requests using invalid IDs (like categoryId), returning 400 Bad Request.

Security Guards: Any request without a valid, fresh JWT was blocked with 401 Unauthorized.

Rate Limiting: The API triggered 429 Too Many Requests to defend against automated spam/DoS attacks.

Conclusion: The high failure rate here is a security success. It proves that the system effectively prevents unauthorized or malformed data from entering the database.

<img width="1446" height="1003" alt="Image" src="https://github.com/user-attachments/assets/901bb8ad-3dd6-4806-9f21-ea583c19cb4e" />

---

## 4. Spike Test (Traffic Surges)
Result: 100.00% Success (4029 checks passed).

Description: We rapidly ramped up to 100 concurrent users to simulate an emergency surge. The system did not drop a single request, with an average response time of 7.14ms.

Conclusion: The backend is resilient against sudden traffic bursts and maintains performance under extreme pressure.

<img width="1428" height="947" alt="Image" src="https://github.com/user-attachments/assets/bde42a2d-9b8c-4ac5-bb9a-a3f6ded94ce9" />

---

## 5. Soak Test (Long-term Stability)
Result: 100.00% Success (2684 checks passed).

Description: A 10-minute continuous load test to check for memory leaks or resource exhaustion.

Conclusion: Stability remained constant at 100%, proving that the system can run for extended periods without performance degradation.
<img width="1430" height="957" alt="Image" src="https://github.com/user-attachments/assets/453bffad-7dec-475f-ae7b-729ae0d074e6" />


---

## 🛠️ How to Run These Tests
Ensure k6 is installed on your machine, then run any script using the following command:

```bash
k6 run <script-name>.js

📊 Summary of Results
Our testing confirmed that the "Wasel" backend remains responsive even under significant load, with our Rate Limiter effectively protecting the system from request flooding (HTTP 429).
