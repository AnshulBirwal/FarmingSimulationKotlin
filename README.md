# Saardew Valley – Organic Farming Simulation  
A Kotlin-based simulation project developed as part of the Software Engineering Lab at Saarland University.  
The simulator models organic farming over multiple years, including crops, plantations, machinery movement, environmental effects, and incident handling.

##  Project Overview
This simulator reproduces a dynamic farming environment using tick-based time progression.  
It supports:
- A mixed octagonal–square tile map
- Farms with machines, fields, plantations, and farmsteads
- Plant life cycles with sowing, irrigation, weeding, mowing, cutting, pollination, and harvesting
- Cloud movement, sunlight modeling, rainfall, soil moisture
- Multiple incident types (animal attacks, droughts, bee-related effects, cloud creation, etc.)
- Complex prioritization and action scheduling for machines
- Comprehensive system, integration, and unit tests

---

##  Features
###  Farming & Plants
- Annual crops: **Potato, Wheat, Oat, Pumpkin**
- Perennial plants: **Apple, Grape, Almond, Cherry**
- Full plant growth cycle simulation, including:
  - Sowing plans  
  - Blooming & pollination  
  - Moisture & sunlight effects  
  - Time-dependent harvesting windows  
  - Yield reduction rules  

###  Environmental Simulation
- Cloud movement with airflow and merging logic  
- Sunlight calculation per tick  
- Rainfall affecting soil moisture  
- Soil moisture depletion based on plant type  

### Machine Logic
- Machines perform SOWING, IRRIGATING, WEEDING, MOWING, CUTTING, HARVESTING  
- Tile reachability checks  
- Action continuation within the same tick  
- Automatic return to sheds  
- Full priority-based action scheduling  

###  Incident Handling
- Animal attacks  
- Bee population changes  
- Droughts  
- Cloud creation  
- Other environment-driven events  

---

## Tech Stack
- **Kotlin**
- **Gradle** (with wrapper included)
- **Detekt** for code quality checks  
- **JUnit** for unit, integration & system testing  
