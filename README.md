# Space Disaster Guidance Engine (SDGE)

<p align="left">
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT" />
  </a>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB.svg?style=flat-square&logo=python&logoColor=white" alt="Python Version" />
  </a>
  <a href="https://www.un-spider.org/">
    <img src="https://img.shields.io/badge/Framework-UN--SPIDER%20%7C%20Sendai-2ea44f.svg?style=flat-square" alt="Framework Alignment" />
  </a>
  <a href="https://www.credential.net/67d7cec9-80f1-4b45-8885-1f94b71e0f4a">
    <img src="https://img.shields.io/badge/Ethics-IEEE%20Ethically%20Aligned%20Design%20(EAD)-7B1FA2.svg?style=flat-square" alt="IEEE SA EAD Recognition" />
  </a>
</p>

An open-source decision support engine designed to bridge space-based Earth Observation (EO) technologies with frontline disaster risk reduction (DRR) and humanitarian response operations.

---

## Executive Overview
Frontline emergency agencies often lack vendor-neutral tools to determine which satellite resources, sensor bands, and actions to mobilize during crises. The **Space Disaster Guidance Engine (SDGE)** automates the mapping between multi-hazard triggers and validated space resources across all disaster phases: **Mitigation, Preparedness, Response, and Recovery**.

---

## Multi-Hazard Operational Matrix
* **Floods:** SAR (C-band, L-band), High-Res Optical -> Inundation extent vectors.
* **Earthquakes:** InSAR, Sub-meter Optical -> Damage Proxy Maps (DPM).
* **Wildfires:** Short-Wave Infrared (SWIR), Thermal (TIR) -> Active fire perimeters.
* **Droughts:** Optical/Near-Infrared (NDVI/NDWI), Soil Moisture -> Drought severity indices.
* **Tropical Cyclones:** Passive Microwave, Scatterometer, GEO-IR -> Impact buffer zones.
* **Landslides:** InSAR, Digital Elevation Models (DEM) -> Risk zoning corridors.
* **Volcanic Crises:** Thermal Infrared, SAR Amplitude -> Ash-cloud advisories.
* **Complex Emergencies:** VHR Optical, Nighttime Lights -> Logistics corridors.

---

## Standards & Ethical Governance
* **Disaster Management:** Aligned with the **UN Sendai Framework** and **UN-SPIDER** practices.
* **Interoperability:** Structured for Common Alerting Protocol (CAP v1.2) and OGC standards.
* **Ethically Aligned Design:** Integrated under socio-technical frameworks aligned with **IEEE Ethically Aligned Design (EAD)** principles for autonomous systems.

---

## Roadmap
* [x] **Milestone 1:** Open Source Licensing (MIT) and Architecture Baseline.
* [ ] **Milestone 2:** Machine-readable knowledge schema for all 8 disaster categories.
* [ ] **Milestone 3:** Rule-based decision routing engine (Python Core).
* [ ] **Milestone 4:** Automated EO data source connector (STAC / Open Catalogs).
* [ ] **Milestone 5:** Web-based operational guidance dashboard and API endpoints.

---

## License
This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
