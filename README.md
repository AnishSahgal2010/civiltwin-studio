# CivilTwin Studio — Structural Analysis & Engineering Digital Twin
Created by Anish Kumar. Educational B.Tech Civil Engineering project.

## Live Demo
https://anishsahgal2010.github.io/civiltwin-studio/

## Run
Open folder in VS Code and run `index.html` with Live Server. No dependencies/API/backend required.

## Modules
- Dashboard and parametric structural frame preview
- Structural grid/storey/bay model parameters
- Gravity-load calculator with assumptions, wind pressure indicator and seismic coefficient indicator
- Simply-supported beam solver (UDL + central point load): moment, shear, deflection, elastic stress
- Column screening: area, axial stress, slenderness indicator
- Quantity takeoff: slab, beam, column concrete, masonry, steel allowance, brick count, plaster
- Cost planning with editable rates, MEP and contingency allowances
- Project notes, localStorage persistence, history, CSV and JSON export, restore, print
- Light/dark theme

## Engineering limitations
All calculations are preliminary/educational. The beam solver assumes ideal simply supported behavior, linear elastic material, and small deflection. Load calculations are illustrative. Column checks are screening indicators only and do not design reinforcement or verify capacity. Quantity takeoff uses simplified assumptions (e.g. steel allowance 100 kg/m³ and brick count 500/m³). Not for construction or code compliance. Professional review and applicable standards required.
