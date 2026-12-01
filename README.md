# HVAC tools

Free calculation tools for HVAC engineers, published at https://longphan-amateur.github.io/hvac-tools/

| Tool | Path | What it does |
|---|---|---|
| Room dew point & supply air temperature | `/` | Condensation check on cold surfaces; supply air temperature from sensible/latent load; room sensible heat ratio line and ADP on the psychrometric chart; ADP from coil bypass factor and chilled water temperature |
| AHU process, selection & schedule | `/ahu/` | AHU sections with diagram (return/100% fresh air, energy recovery wheel, plate HX, run-around coil, heat pipe, desiccant wheel, pre/reheat coils, humidifier, fans), process on the psychrometric chart, coil/fan/size/weight estimate, AHU schedule and coordination tables |
| Chilled water supply temperature (ASHRAE) | `/chw-temperature/` | Apparatus dew point (bypass factor, chart line, or direct) and coil entering water temperature t_w = 2·t_ad − t_wb (ASHRAE HVAC Systems & Equipment 2016, Ch. 13, Eq. 11) |
| HVAC design basis (BOD) builder | `/bod/` | Room-by-room design basis data sheet per floor (area, height, volume, equipment / lighting gains, people, classification, summer / winter inside conditions, pressure, outdoor air and exhaust notes); reads room no, name, area, L × W and height from DXF, PDF or image layouts (OCR, calibration, room fill between wall lines); revision history with change and impact analysis (Δ area, volume, outdoor air, exhaust, internal gain per room, floor and AHU); Excel export in the BOD template layout and PDF |
| Chilled water system volume & buffer tank | `/pipe-volume/` | Water volume of pipe runs (ID from ASME B36.10M / B36.19M, EN 10255, ASTM B88 schedules or typed) and equipment, with fittings allowance and mass; imports pipe sizes and lengths from DXF, PDF or image drawings (layers / line style, size labels such as DN150, Ø168, 6", length text L=…, calibration, tracing); imports Excel take-off sheets; buffer tank check (L/kW rule, minimum compressor run time, flow × time) by number of chillers running; Excel and PDF export |
| Cold room refrigeration load & equipment schedule | `/cold-room/` | Cold-store / freezer / blast-freezer / processing-room loads by ASHRAE Refrigeration 2022 Ch.24: transmission (layered U-values, sun allowance, insulation check), product (Ch.19 food properties, freezing, pull-down, packaging, respiration), people / lights / motors / forklifts, door infiltration (Gosney–Olama, protective devices), fans and defrost (Eq. 21–22); design capacity from daily energy and pull-down; coil TD / SST / airflow (Ch.14); reads rooms from DXF, PDF or image layouts; evaporator, condensing unit, compressor rack, condenser and packaged unit schedules by system type; Excel and PDF export |

Each tool is a single self-contained HTML file. Inputs and room summaries are saved in the browser (localStorage) and shared between the tools: the chilled water and AHU tools can link data from the dew point tool (all / by Room ID / by AC equipment). Summaries export to Excel (.xlsx) and PDF.

Website: https://hochvacsbs.wordpress.com/calculation/
