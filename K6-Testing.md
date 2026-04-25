# 📈 Performance & Load Testing with k6

To ensure the "Wasel" system can handle high traffic and remain stable under stress, we conducted extensive performance testing using **k6**. This documentation covers five different testing scenarios designed to simulate real-world conditions.

---

## 1. Mixed-Load Scenario (Real-World Simulation)
This test simulates realistic user behavior where 100% of users browse incidents, but only 20% proceed to submit a report.

**Key Features:**
- **Probabilistic Logic:** Simulates real user decision-making.
- **Think Time:** Added delays to mimic human interaction.
<img width="1648" height="975" alt="Image" src="https://github.com/user-attachments/assets/9c5581ab-a545-445e-84ed-ec814292afd7" />

---

## 2. Read-Heavy Load Test
Focuses on high-frequency data retrieval. We ramped up to **50 concurrent users** to verify database query performance and API response times.

**Performance Goals (Thresholds):**
- 95% of requests must complete within **500ms**.
- Failure rate must be below **1%**.

<img width="1918" height="1021" alt="Image" src="https://github.com/user-attachments/assets/1e90ab24-4884-4a47-9f75-829bdf5aa2ef" />

---

## 3. Write-Heavy Load Test
Evaluates the server's ability to process a high volume of POST requests (report submissions) and database writes simultaneously.

**Performance Goals (Thresholds):**
- 95% of requests must complete within **1000ms**.
- Failure rate must be below **5%**.

<img width="1446" height="1003" alt="Image" src="https://github.com/user-attachments/assets/901bb8ad-3dd6-4806-9f21-ea583c19cb4e" />

---

## 4. Spike Test (Traffic Surges)
Verifies system resilience during sudden, extreme increases in traffic (e.g., a sudden road closure or crisis). We surged to **100 concurrent users** in just 10 seconds.

**Objective:** Observe how the system handles immediate stress and its recovery speed.

<img width="1428" height="947" alt="Image" src="https://github.com/user-attachments/assets/bde42a2d-9b8c-4ac5-bb9a-a3f6ded94ce9" />

---

## 5. Soak Test (Long-term Stability)
Runs a consistent, moderate load over an extended period (**10 minutes**) to identify memory leaks or performance degradation over time.

**Objective:** Ensure the system maintains a 200 OK status throughout persistent connections.

<img width="1430" height="957" alt="Image" src="https://github.com/user-attachments/assets/453bffad-7dec-475f-ae7b-729ae0d074e6" />


---

## 🛠️ How to Run These Tests
Ensure k6 is installed on your machine, then run any script using the following command:

```bash
k6 run <script-name>.js

📊 Summary of Results
Our testing confirmed that the "Wasel" backend remains responsive even under significant load, with our Rate Limiter effectively protecting the system from request flooding (HTTP 429).
