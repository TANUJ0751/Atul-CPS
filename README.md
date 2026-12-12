![City Clothing Guide · Streamlit · Requests](docs/assets/readme/hero.svg)

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#read-the-recommendation"><strong>Weather panel</strong></a> &nbsp; · &nbsp;
  <a href="app.py"><strong>Source</strong></a>
</p>

# City clothing guide

**Created by Atul Singh Dhakad.** This Streamlit app takes a city name, retrieves current conditions and offers a clothing suggestion. The author credit follows the [application](app.py).

## Read the rules in order

The first matching rule determines the suggestion. For example, a 22 °C reading can produce rain protection when precipitation is present.

| First matching condition | Suggestion |
| --- | --- |
| Rain above zero or weather code 61, 80 or 95 | Umbrella or waterproof clothing |
| Below 10 °C | Warm layers |
| 10 °C up to 20 °C | Light hoodie or jacket |
| 20 °C up to 30 °C | Breathable cotton |
| 30 °C and above | Shorts |

At the boundary, 20 °C enters the cotton branch and 30 °C enters the last branch. Wind speed is available to the function but does not change the current decision.

## Quickstart

Run these commands from the repository root on macOS or Linux. In PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`.

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt streamlit
```

### 2. Start the app

```bash
python -m streamlit run app.py
```

Enter a city, choose **Get Recommendation** and check the city and country in the result. If the lookup fails, check the spelling and internet connection. An empty field should prompt you for a city.

## Read the recommendation

![Enter city → Weather lookup → Clothing rules](docs/assets/readme/workflow.svg)

The weather panel displays temperature, apparent temperature, humidity, precipitation, cloud cover and wind. Compare the observations with the branches in `recommend_clothing`. The apparent temperature is shown for context. The rules use the measured temperature.

The input is a city name. Conditions come from the weather service and may change between runs.
