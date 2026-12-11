
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**



Data-centre Operator: Google Data Centers
Digital Platform: YouTube
---

## 1) Executive summary (≈150 words)
*Google Data Centers are among the world's most energy-efficient facilities, achieving an average Power Usage Effectiveness (PUE) of 1.10 and operating with 66% carbon-free energy across their global operations in 2023 [1][2]. However, increasing demand for cloud computing and artificial intelligence continues to drive higher electricity consumption and greenhouse-gas emissions.

YouTube relies on Google's data-centre infrastructure to deliver billions of hours of video content globally. Although Google uses increasingly efficient infrastructure and renewable energy, large-scale video streaming, content storage, and AI-powered recommendation systems still require substantial computing resources [1].

The most impactful improvement for Google Data Centers would be publishing more detailed region-level location-based (LB) emissions and water-use information. This would help customers make informed deployment decisions. For YouTube, implementing carbon-aware scheduling for non-urgent computing tasks such as analytics and machine-learning training would reduce emissions without affecting user experience. Both measures would improve transparency and reduce environmental impacts while supporting continued digital growth.

---

## 2) Case A — Data‑centre operator: <Google data center>

### 2.1 What they report (energy, carbon by scope, water)
*

Google aims to achieve net-zero emissions across its operations and value chain by 2030 [1].

Google is working towards operating on 24/7 Carbon-Free Energy (CFE) in every grid where it operates by 2030 [1].

Google's operations achieved an average of 66% carbon-free energy in 2023, compared with 64% in 2022 [1].

Google reported that overall greenhouse-gas emissions remain above its 2019 baseline due to the rapid expansion of AI and data-centre capacity [1].

Google's data centres achieved an average PUE of 1.10 in 2023, significantly better than the industry average of approximately 1.58 [2].

Google reports Scope 1, Scope 2, and Scope 3 emissions in its Environmental Report, with Scope 3 emissions representing the largest share of total emissions because of supply-chain activities and infrastructure expansion [1].

Google reported consuming approximately 6.1 billion gallons of water in 2023, primarily for data-centre cooling and office operations [1].

Google continues investing in water stewardship and replenishment projects to reduce pressure on local water resources [1].

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)

*Location-based (LB) emissions are calculated using the actual carbon intensity of the electricity grid supplying a facility. Market-based (MB) emissions use renewable-energy contracts and certificates to account for purchased electricity.

LB emissions are more useful for engineering decisions because they show the real-world impact of running workloads in a specific location and time period. A workload hosted in a region powered mostly by renewable energy will generally produce fewer LB emissions than the same workload operating in a carbon-intensive region. Google's Cloud Carbon Footprint tools help customers measure emissions associated with cloud resources and identify opportunities to reduce environmental impacts.*

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*

*Google must balance performance, carbon intensity, and water availability when choosing data-centre locations. Locating facilities near users improves performance and reduces latency, but some regions may rely on electricity grids with higher carbon intensity. Moving workloads to cleaner regions can reduce LB emissions but may increase latency or create regulatory challenges. Cooling systems also involve environmental trade-offs. Evaporative cooling reduces electricity consumption but requires significant amounts of water, especially during hot weather. Air-cooled systems reduce water use but can require more energy. As AI services continue expanding, concerns about peak-day water demand and local water stress are becoming increasingly important. Therefore, transparent reporting of both energy and water performance remains essential.*

---

## 3) Case B — Digital platform: <youtube>

### 3.1 What’s public (policies, metrics)
*


*YouTube does not publish separate sustainability reports. Instead, environmental impacts are reported through its parent company, Google.

Google has committed to achieving net-zero emissions by 2030 [1].

Google's operations achieved 66% carbon-free energy in 2023 [1].

Google continues investing in large-scale renewable-energy projects to support its 24/7 carbon-free energy goal [1].

Google reports increasing emissions pressure from expanding AI infrastructure, cloud services, and digital platforms such as YouTube [1].

Google operates highly efficient data centres with an average PUE of 1.10, helping reduce the energy required to support YouTube and other services [2].

Google has invested in energy-efficient AI hardware, including Tensor Processing Units (TPUs), to improve computing efficiency.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*


*YouTube's primary workload is video streaming, which requires large-scale video storage, content delivery networks, recommendation systems, advertising systems, and machine-learning infrastructure. Video playback must occur in real time and therefore cannot easily be delayed. However, background workloads such as recommendation-model training, data analytics, content processing, and indexing are more flexible. A practical carbon-aware strategy would be to schedule these non-urgent workloads during periods when more carbon-free electricity is available or move them to cloud regions with lower carbon intensity. This approach can reduce location-based emissions while maintaining the same viewing experience for users. Google's existing carbon-footprint monitoring capabilities make this strategy technically achievable.*

### 3.3 Water awareness (3–5 sentences)
*


YouTube depends entirely on Google's global data-centre infrastructure and therefore shares the environmental impacts associated with cooling those facilities. Data centres can require substantial water resources, particularly when evaporative cooling is used. Google's Environmental Report highlights increasing water consumption associated with expanding AI and digital services [1]. Although Google publishes company-level water-use data, more detailed reporting on Water Usage Effectiveness (WUE) and peak-day water demand would improve transparency. Such information would help local communities understand the environmental impact of nearby facilities.

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Google should publish region-level location-based carbon-intensity data and Water Usage Effectiveness (WUE) metrics for every major cloud region. This recommendation is feasible because Google already collects operational sustainability data and provides carbon-reporting tools to customers. More granular transparency would allow organisations to select lower-carbon deployment regions and better understand local environmental impacts. Google should also publish peak-day water demand figures for facilities in water-stressed regions.*
- **For the platform**: *YouTube should introduce automatic carbon-aware scheduling for non-urgent background operations such as machine-learning training, analytics processing, and content indexing. These workloads could be shifted to periods or regions where carbon-free energy availability is highest, reducing LB emissions without affecting streaming performance. Additionally, YouTube should publish service-specific sustainability indicators, such as estimated emissions from video streaming and data processing. Greater transparency would encourage efficiency improvements and help users understand the environmental impacts of digital media consumption.*

---

## References (numbered list with links)
*Google. 2024 Environmental Report. Available at: https://sustainability.google/reports/google-2024-environmental-report/

Google. Our 2024 Environmental Report. Available at: https://blog.google/company-news/outreach-and-initiatives/sustainability/2024-environmental-report/*

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
