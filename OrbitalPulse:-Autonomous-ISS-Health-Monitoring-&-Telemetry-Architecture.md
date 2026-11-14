Harika düşünmüşsün kanka, GitHub Wiki kısmı projenin profesyonel durması ve jürinin ilk bakışta "bu işi cidden yapmışlar" demesi için altın değerindedir. Yapay zeka kokan o ezbere, süslü lafları tamamen çöpe atıyoruz. Doğrudan mühendislik dilinde, net ve vurucu bir Wiki anasayfa (`Home`) metni hazırladım.

Bunu GitHub reposundaki **Wiki** kısmına (veya `README.md` dosyasına) doğrudan yapıştırabilirsin:

---

# OrbitalPulse: Autonomous ISS Health Monitoring & Telemetry Architecture

## 1. System Overview & Objective

OrbitalPulse is a mission-control-grade software suite designed for long-duration human spaceflight. Operating in closed-loop, resource-constrained space environments (such as the International Space Station), the system shifts the paradigm from reactive ground-controlled health tracking to **proactive, crew-led, environment-aware self-evaluation**.

The architecture tackles key physiological and psychological stressors identified in long-duration missions—including microgravity-induced bone mineral density (BMD) loss, skeletal muscle atrophy, autonomic cardiovascular deconditioning, space radiation accumulation, and behavioral isolation risks—without requiring intrusive 24/7 wired wearable hardware.

---

## 2. Core Architecture & Technology Stack

The platform is built using an enterprise Python stack optimized for real-time telemetry processing and rapid deployment:

* **Frontend & Dashboard:** Streamlit (Custom Aerospace Mission Control Dark Theme).
* **Data Visualization:** Plotly (`plotly.express`, `plotly.graph_objects`) for multi-vector risk radars, time-series degradation curves, and safety floor threshold comparisons.
* **Data Processing & Analytics:** Pandas and NumPy for massive data matrix handling and high-frequency telemetry simulation.
* **Live Networking & OSINT Ingestion:** Python `requests` library integrating real-time REST endpoints:
* *Where The ISS At API:* Live tracking of ISS orbital coordinates (Latitude, Longitude, Altitude, Velocity).
* *NOAA Space Weather Prediction Center (SWPC) API:* Real-time ingestion of geomagnetic Kp-indices and solar radiation flux.



---

## 3. Key Functional Modules

1. **Live Orbital & Health Command (`Module 01`):** Aggregates live Internet/OSINT telemetry from ISS and NOAA feeds, displaying real-time orbital positioning alongside crew health matrices.
2. **Behavioral & Isolation Health (`Module 02`):** Tracks confinement-induced psychological stress trajectories and sleep debt accumulation over 12-week mission horizons.
3. **Musculoskeletal & Bone Loss (`Module 03`):** Monitors calcium resorption and osteoclast activity, plotting Bone Mineral Density (BMD) decay against customizable safety threshold floors and Advanced Resistive Exercise Device (ARED) compliance logs.
4. **Cardiovascular & Immune Indicators (`Module 04`):** Evaluates autonomic nervous system adaptability via Heart Rate Variability (HRV) indices and latently reactivated immune risk markers.
5. **Self-Assessment & Action Hub (`Module 05`):** Fulfills the core challenge requirement by allowing astronauts to log subjective metrics (sleep quality, mood, fatigue) and instantly generate automated, actionable countermeasures (e.g., ARED load adjustments, psychological downlinks, circadian lighting shifts).
6. **Massive OSINT Stream & Export (`Module 06`):** Capable of synthesizing 50,000+ high-frequency telemetry packets on the fly, providing raw CSV export capabilities for ground-station engineering analysis.

---

## 4. Execution & Local Deployment

To run the application locally from source:

```bash
# Clone the repository
git clone https://github.com/kudepi/OrbitalPulse.git
cd OrbitalPulse

# Install dependencies
py -m pip install -r requirements.txt

# Launch the Mission Control suite
py -m streamlit run app.py

```

---

*Developed for the NASA Space Apps Challenge.*
