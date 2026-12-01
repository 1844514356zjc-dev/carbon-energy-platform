# Carbon Energy Platform

[English](README.md) · [Chinese](README.zh-CN.md)

A Streamlit application for enterprise carbon-emissions accounting and energy-efficiency analysis, designed for energy and thermal-engineering demonstrations. Enter energy-consumption data to calculate emissions, convert energy use to standard-coal equivalents, benchmark intensity, estimate waste-heat recovery potential, and explore carbon-price sensitivity.

## Features

- **Carbon accounting:** built-in emission factors commonly used in China, with direct (Scope 1) and indirect (Scope 2) emissions reported separately.
- **Energy-efficiency indicators:** tonnes of standard-coal equivalent (tce), energy use per CNY 10,000 of output value, and carbon intensity per unit of product.
- **Visualization:** KPI dashboard, emissions breakdown by energy source, and Scope 1/2 bar charts.
- **Reduction recommendations:** rule-based suggestions for distributed solar PV, flue-gas waste-heat recovery, and boiler-efficiency assessment.
- **Industrial waste-heat assessment:** estimate recoverable heat using Q = ṁ · cp · ΔT, annual standard-coal savings, and avoided emissions; estimate overall heat-transfer coefficients and suggest heat-exchanger types.
- **Boiler efficiency by the heat-loss method:** estimate efficiency using η = 100 − q2 − q3 − q4 − q5 and assess savings from lower exhaust temperatures.
- **Carbon-price sensitivity:** compliance-cost curves across carbon-price scenarios.
- **What-if reduction scenarios:** sliders for green-electricity substitution, waste-heat utilization, and future carbon prices update emissions, compliance costs, and illustrative 2026–2030 reduction trajectories. A local rule engine produces structured strategies and diagnostic reports.
- **Virtual power plant (VPP) peak shaving:** estimate time-of-use arbitrage revenue, payback, and indirect emissions reductions for electricity/thermal storage, with typical-day 24-hour charge/discharge and tariff plots.
- **Product life-cycle carbon-footprint sandbox:** account for raw materials, production, and transport; identify emission hotspots and provide illustrative EU CBAM carbon-cost warnings.
- **Carbon assets and ESG decision support:** marginal abatement cost curves (MACC), allowance balances and financial exposure, environmental-disclosure summaries, and Scope 3 supply-chain analysis.
- **Scenario presets:** load illustrative datasets for a gas-fired combined heat and power plant, an electronics factory, or a large shopping mall.
- **Report exports:** download accounting data as CSV, diagnostic reports as Markdown, and plain-text summaries.

## Quick start

From the repository directory:

```bash
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

macOS / Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit. Use the sample-data button in the sidebar to explore the demonstration. The application interface currently uses Chinese labels.

## Run tests

```bash
python -m unittest discover -s tests -t . -v
```

## Project structure

```text
carbon-energy-platform/
├── app.py                 # Streamlit application
├── engine.py              # Independently testable calculation engine
├── requirements.txt
├── README.md
├── DEPLOY.md              # Deployment instructions
├── LICENSE                # MIT License
├── .streamlit/config.toml # Theme configuration
└── tests/test_engine.py   # Unit tests
```

## Scope and limitations

The built-in emission factors and standard-coal conversion coefficients are compiled from commonly used values in China. This application is intended for teaching and project demonstrations. For formal inventories, verification, compliance, or carbon trading, check the applicable standards, local guidance, and measured enterprise data before using the results.

## License

[MIT License](LICENSE).
