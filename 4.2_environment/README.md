
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
= This report examines the environmental impacts of Google as a data-centre operator and YouTube as a digital platform. Both depend on large-scale digital infrastructure that consumes electricity and water.
Google's 2025 environmental data shows that its data centres consumed approximately 42.42 million MWh of electricity, while its location-based Scope 2 emissions reached 15.15 million tonnes of CO₂e [1]. Despite significant renewable-energy investments, increasing electricity demand remains a major environmental challenge. The most important improvement for Google would be to increase hourly, region-specific carbon-free electricity procurement.
YouTube depends on Google's data centres and networks to store, process and stream videos. However, YouTube does not publish a separate environmental footprint. Its most important improvement would be carbon-aware scheduling of non-urgent computing tasks, reducing emissions without interrupting video streaming. Both companies should improve environmental transparency, particularly regarding electricity consumption, carbon emissions and water usage.


## 2) Case A — Data‑centre operator: Data-centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
Google publishes its environmental performance through its annual Environmental Report. Its latest report covers 2025.
Energy consumption
Google's data centres consumed 42,415,800 MWh (42.42 TWh) of electricity in 2025, compared with 30,637,100 MWh in 2024 [1].
Total electricity consumption across Google's data centres, offices and other facilities reached 43,586,600 MWh in 2025 [1].
Google contracted more than 12 GW of additional clean energy during 2025 [2].
Google matched 100% of its annual global electricity consumption with renewable-energy purchases for the ninth consecutive year. However, annual matching does not mean that every location uses carbon-free electricity every hour [1].
Carbon emissions
Emissions category
2025 emissions
Scope 1
86,100 tCO₂e
Scope 2 (location-based)
15,148,700 tCO₂e
Scope 2 (market-based)
2,815,000 tCO₂e
Scope 3 (GHG Protocol-aligned)
15,946,000 tCO₂e
Scope 3 (ambition-based)
11,572,000 tCO₂e
Source: Google Environmental Report 2026 [1].
Scope 1: Direct emissions from sources controlled by Google, including fuel combustion and refrigerant leakage.
Scope 2: Indirect emissions associated with purchased electricity, heating and cooling.
Scope 3: Other indirect emissions, including purchased goods, equipment, transportation and business travel.
Google's ambition-based total carbon footprint was approximately 14.47 million tonnes CO₂e in 2025 [1].
Water consumption
Google's data centres withdrew approximately 13,562 million US gallons of water in 2025 [1].
Data-centre water consumption reached approximately 10,523 million US gallons in 2025 [1].
Across its operations, Google replenished approximately 7,717 million US gallons of freshwater, equivalent to 78% of its freshwater consumption [2].
Approximately 13% of freshwater withdrawals came from sources classified as having high water-depletion or scarcity risk [1].
Google invests in water-replenishment projects and considers local water availability when developing data-centre cooling systems. Its reporting includes regional water information, although comparable WUE figures should also be published to make cooling efficiency easier to evaluate

### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions calculate electricity-related emissions using the average carbon intensity of the electricity grid in the region where a data centre operates. Market-based (MB) emissions account for contractual electricity purchases, renewable-energy certificates and power-purchase agreements. Google's 2025 Scope 2 emissions were 15.15 million tonnes CO₂e using LB accounting, compared with 2.82 million tonnes using MB accounting [1]. LB is particularly important for engineering decisions because it shows the environmental impact of using electricity in a specific region and helps engineers choose cleaner locations and operating times. Google's Cloud Carbon Footprint tool also helps customers understand emissions associated with their cloud usage

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Choosing a data-centre location involves balancing electricity carbon intensity, water availability, network latency and operating costs. Locating a facility close to users can reduce latency and improve service performance, but the local electricity grid may have higher carbon emissions. Moving workloads to regions with cleaner electricity can reduce emissions, although this may increase network delays and data-transfer requirements. Cooling systems also create environmental trade-offs. Evaporative cooling can reduce electricity consumption but requires significant water, while air-cooled systems can reduce direct water consumption but may increase electricity demand in hot climates. Peak summer temperatures can increase cooling requirements and cause higher water demand during periods when local supplies are already under pressure. The International Energy Agency estimates that total water consumption associated with data centres reached approximately 885 billion litres in 2025, including direct and indirect water use [4]. Google should therefore consider both electricity carbon intensity and local water stress when choosing locations and cooling technologies.
## 3) Case B — Digital platform: < YouTube>

### 3.1 What’s public (policies, metrics)
YouTube is owned by Google and relies on Google's data centres, cloud infrastructure and global internet networks to deliver video content. YouTube does not publish a separate annual environmental report showing its individual electricity consumption and carbon emissions. Therefore, Google's corporate environmental figures provide useful information about the infrastructure supporting YouTube, but should not be treated as YouTube's own emissions.
The following information is publicly available:
Google aims to achieve net-zero emissions across its operations and value chain and operate using 24/7 carbon-free energy by 2030 [1].
Google contracted more than 12 GW of additional clean energy in 2025 [2].
Google's data centres consumed approximately 42.42 TWh of electricity in 2025 [1].
Google reported 15.15 million tonnes of location-based Scope 2 emissions in 2025 [1].
Google invests in energy-efficient computing equipment, renewable electricity and improved data-centre cooling systems [1].
YouTube benefits from these initiatives because its video-streaming infrastructure depends on Google's computing and storage facilities.
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
YouTube's main workload is video streaming, which involves storing videos, processing and encoding content, operating recommendation systems and delivering videos to users around the world. Streaming requires electricity from data centres, telecommunications networks and users' devices. Higher video resolutions can also increase data-transfer requirements. The International Energy Agency explains that the energy consumption of video streaming depends on factors such as viewing devices, network connections and video resolution [5]. One realistic improvement would be for YouTube to introduce carbon-aware scheduling for non-urgent activities, such as video encoding, background analytics and selected recommendation-system updates. These workloads could be moved to regions or times when electricity has lower location-based carbon intensity. This would reduce emissions without affecting live streaming, video availability or normal user experience.
### 3.3 Water awareness (3–5 sentences)
YouTube depends on Google's data centres, which require water for certain cooling systems. Google's data centres consumed approximately 10.52 billion US gallons of water in 2025 [1]. However, Google does not publish a separate water-consumption figure for YouTube, so its individual water footprint cannot currently be calculated accurately. Water consumption may also vary between facilities depending on their cooling technologies and local climate. YouTube should work with Google to report estimated water consumption associated with its services, including regional WUE figures, cooling methods and peak-day water demand.

## 4) Two concrete recommendations (≈150–200 words total)
Recommendation 1 — Google (data-centre operator)
Google should expand hourly, location-based carbon reporting across its data-centre regions to help engineers identify when and where electricity has the highest carbon intensity. It should prioritise additional clean-energy procurement in regions with carbon-intensive electricity grids and introduce carbon-aware scheduling for flexible computing workloads. Google should also publish more detailed regional WUE figures and peak-day water-consumption information. These improvements are achievable using its existing environmental monitoring systems and would help reduce electricity emissions while protecting local water resources.

Recommendation 2 — YouTube (digital platform)
YouTube should introduce carbon-aware scheduling for non-urgent computing activities, including video encoding, background analytics and recommendation-system updates. These workloads could be scheduled during periods when electricity is cleaner or transferred to regions with lower grid carbon intensity. This would reduce emissions without interrupting video streaming or reducing video quality. YouTube should also publish an annual environmental report containing estimated electricity consumption, carbon emissions and water usage separately from Google's overall corporate figures. This would improve transparency and allow users to better understand the environmental impact of online video streaming.


## References (numbered list with links)
[1] Google (2026). Google Environmental Report 2026.
Official report covering energy consumption, greenhouse-gas emissions, water usage and sustainability targets for 2025.

Read Google Environmental Report 2026 (PDF) 
[2] Google (2026). Our 2026 Environmental Report — Key Highlights.
Information about clean-energy procurement and environmental initiatives.

Google Sustainability — 2026 Report 
[3] Google Cloud. Carbon Footprint Reporting Methodology.
Explains location-based and market-based emissions calculations and cloud carbon reporting.

Google Cloud Carbon Footprint Methodology 
[4] International Energy Agency (2026). World Energy Outlook 2026.
Information about data-centre electricity demand, cooling systems and water consumption.

IEA World Energy Outlook 2026 (PDF) 
[5] International Energy Agency (2020). The Carbon Footprint of Streaming Video: Fact-checking the Headlines.
Research explaining the electricity consumption of video streaming and the influence of devices, networks and resolution.

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
Glossary
Term
Meaning
LB
Location-based emissions, calculated using the average carbon intensity of the local electricity grid.
MB
Market-based emissions, calculated using contractual electricity purchases and associated instruments.WUE
Water Usage Effectiveness, measuring data-centre water consumption relative to IT energy use.
Scope 1
Direct emissions from sources owned or controlled by a company.
Scope 2
Indirect emissions from purchased electricity, heating and cooling.
Scope 3
Other indirect emissions throughout the company's value chain.
Data extraction notes
Google's 2026 Environmental Report was used for 2025 energy, emissions and water statistics.
Google's Cloud Carbon Footprint documentation was used to explain LB and MB emissions.
IEA research was used to discuss data-centre water consumption and video-streaming energy requirements.
YouTube-specific environmental figures were not available separately. Google's figures are therefore used as infrastructure context rather than attributed directly to YouTube.
Final selection:
Case A: Google — Data-centre operator.
Case B: YouTube — Digital platform.

