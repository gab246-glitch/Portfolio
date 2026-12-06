---
layout: project
title: Automobile Air-Conditioning Refrigerant Redesign (R-134a to R-1234yf)
description: Thermodynamic analysis and component sizing evaluation for converting a 6.50 kW automotive vapor-compression air-conditioning system from R-134a to R-1234yf.
technologies:
  - Thermodynamics
  - Vapor-Compression Cycle Analysis
  - Property Table Interpolation
  - System Sizing
featured: true
image: /assets/images/Thermo-Portfolio-image-page-6.jpg
imagealt: Final thermodynamic summary and component sizing conclusions for the R-134a to R-1234yf automotive air-conditioning redesign
---

In this project, we tested the thermodynamic and hardware effects of replacing R-134a refrigerant with a new R-1234yf refrigerant in an automobile air conditioning system, while maintaining constant evaporating and condensing temperatures. Using R-1234yf saturation tables, we were able to determine all four cycle states and calculate important values like mass flow rate, compressor power, coefficient of performance, and condenser heat rejection. Comparing these results with the existing R-134a refrigerant showed minimal operating pressure changes, but R-1234yf's lower refrigerating effect required a 33.7% increase in mass flow rate, a 14.5% larger displacement volume, and a larger expansion valve.

### Scanned Notebook Pages

![Notebook Page 1]({{ "/assets/images/Thermo-Portfolio-image-page-1.jpg" | relative_url }}){: style="width: 450px"}

![Notebook Page 2]({{ "/assets/images/Thermo-Portfolio-image-page-2.jpg" | relative_url }}){: style="width: 450px"}

![Notebook Page 3]({{ "/assets/images/Thermo-Portfolio-image-page-3.jpg" | relative_url }}){: style="width: 450px"}

![Notebook Page 4]({{ "/assets/images/Thermo-Portfolio-image-page-4.jpg" | relative_url }}){: style="width: 450px"}

### Engineering Discussion

To convert the air conditioning system from R-134a to R-1234yf while maintaining the same 6.50 kW cooling capacity and saturation temperatures, the results hold very similar operating pressures. The evaporation pressure between the two rises slightly by 2.87% to get from 3.626 bar abs to 3.73 bar abs, while the condenser pressure decreases by 1.28% to go from 13.189 bar abs to 13.02 bar abs. These changes are minimal enough for the existing heat exchangers and refrigerant lines to uphold, and generally no major redesigns are necessary. Conversely, R-1234yf does have a 25.18% lower refrigerating effect per unit mass compared to R-134a, which will cause a 33.65% increase in refrigerant mass flow rate of 0.06724 kg/s to maintain the same cooling load. This large increase in mass flow will require new hardware components. While the R-1234yf vapor is slightly denser at the compressor inlet, the needed volumetric flow rate increases by 14.5%, which requires a replacement compressor with a 14.5% larger internal displacement volume in order to maintain compressor speed and volumetric efficiency to pump the new refrigerant. Similarly, the expansion valve must resize to accommodate for the 33.65% increase in mass flow rate across a slightly smaller pressure differential. Lastly, with the compressor power increasing by 10.53%, the cooling COP decreasing by 9.49%, and the condenser needing to reject 2.27% more heat, some airflow or fan adjustments may need to be made under elevated surrounding temperature conditions.
