Coupled Urban Expansion–Ecosystem Services–Economic Development Model(UEEEI Integrated Modeling Framework)
This repository provides a four-component coupled modeling framework designed to simulate and assess how urban expansion influences ecosystem services and economic development. The framework integrates the following components:

1.System Dynamics (SD) Model

2.PLUS Model (Patch-generating Land Use Simulation Model)

3.InVEST Model (Integrated Valuation of Ecosystem Services and Tradeoffs)

4.Coupling Coordination Degree (CCD) Model

Only the SD model, which was fully constructed by the authors, is included in this repository. The other components adopt well-established external models, as described below.

Model Components
1. System Dynamics (SD) Model
This repository includes all source files and configuration data for the custom-built SD model, which simulates dynamic feedbacks among economy, population, and land systems and provides future scenario projections.

2. PLUS Model
The project uses the open-source PLUS Model, developed by other scholars, to simulate land-use changes based on a patch-generating mechanism.
Official GitHub Repository:
https://github.com/HPSCIL/Patch-generating_Land_Use_Simulation_Model
Users may follow the official documentation to install and run PLUS, and then import its outputs into the coupled modeling framework.

3. InVEST Model
To quantify ecosystem services under different urban expansion scenarios, the project adopts the widely used InVEST Model, developed by the Natural Capital Project.
Software Download and Documentation:
https://naturalcapitalproject.stanford.edu/software/invest
Outputs from InVEST serve as key inputs for the ecological subsystem in the integrated framework.

4. Coupling Coordination Degree (CCD) Model
The CCD model evaluates the coordination level between ecosystem services and economic development.
The CCD model is implemented using Excel-based calculations.

All formulas, variable definitions, and calculation procedures are provided in the associated research paper.
Additionally, all data sources required for the paper are provided in the Data Resource section to ensure reproducibility.
