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

An open-source, vendor-neutral decision support engine designed to bridge space-based Earth Observation (EO) technologies with frontline disaster risk reduction (DRR) and humanitarian response operations.

---

## Executive Overview
Frontline emergency agencies often lack vendor-neutral tools to determine which satellite resources, sensor bands, and actions to mobilize during crises. The **Space Disaster Guidance Engine (SDGE)** automates the mapping between multi-hazard triggers and validated space resources across all disaster phases: **Mitigation, Preparedness, Response, and Recovery**.

---

## Quickstart & Architecture Preview

```python
from sdge_engine import SpaceDisasterGuidanceEngine

# Initialize the guidance engine
engine = SpaceDisasterGuidanceEngine()

# Query operational guidance for an active flood crisis
guidance = engine.evaluate_hazard(hazard_type="flood", phase="response")
print(guidance["recommended_sensors"])
# Output: ['SAR (C-band)', 'SAR (L-band)', 'High-Resolution Optical']
