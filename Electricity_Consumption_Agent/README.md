# Electricity Consumption Agent

An AI agent that answers plain-English questions about household electricity. It chooses and runs Python tools to calculate units, estimate a slab-tariff bill and compare usage month on month, then explains the results. Built with the free Groq API (OpenAI-compatible) and Semantic Kernel.

> Course activity: Build Your Own Intelligent AI Agent Using a Free API

## Problem
Most households see only a single figure on their electricity bill. They don't know which appliance drives it. They also don't know that slab tariffs make each extra unit cost more, or whether their usage is rising. A plain chatbot would guess the numbers. This agent uses the LLM only for language and lets Python do all the maths.

## Features
| Native function | Input | Output |
|---|---|---|
| calculate_energy_consumption | appliances (watts, hours/day, quantity), days | total kWh, daily average, per-appliance breakdown, highest consumer |
| estimate_electricity_cost | units (kWh), fixed charge | slab-wise breakdown, total bill (Rs), effective rate per unit |
| compare_usage | previous kWh, current kWh | difference, % change, trend, bill impact (Rs) |

- A JSON schema for each function, with OpenAI-style function calling through Groq
- Input validation (negative numbers, text instead of numbers, hours over 24, empty lists, bad JSON, unknown functions)
- API errors handled with try/except; the agent stops after 5 tool steps
- Semantic Kernel: a native plugin, kernel.invoke(), and a prompt-based semantic function that writes the final report

## Architecture
![Architecture](architecture.png)

## How to run
1. Open Electricity_Consumption_Agent.ipynb in Google Colab.
2. Get a free key at https://console.groq.com/keys.
3. In Colab, go to Secrets, add GROQ_API_KEY and turn on notebook access.
4. Choose Runtime → Run all.

The setup cell picks the first model your key can use from a preferred list (tested with openai/gpt-oss-20b). Edit PREFERRED to change the order.
The slab rates in DEFAULT_SLABS are indicative; change them to your state DISCOM's tariff.

## Sample interaction
Query: "I run a 1500 W AC for 6 hours a day, a 200 W fridge all day, and 3 fans of 75 W for 10 hours a day. How many units will I use in 30 days and what will my bill be?"

1. The LLM calls calculate_energy_consumption(...), which returns 481.5 kWh (AC 270, fridge 144, fans 67.5). The AC is the highest consumer.
2. The LLM calls estimate_electricity_cost(481.5). Slabs: 300 + 450 + 600 + 1361.25 = 2711.25, plus the Rs 50 fixed charge, for a total of Rs 2761.25.
3. The LLM explains the result and suggests one saving tip.

![Sample output](screenshots/03_sample_interaction.png)

## Testing (Activity 5)
See [TESTING.md](TESTING.md) for the full table and screenshots.

| # | Scenario | Actual result (openai/gpt-oss-20b) | |
|---|---|---|---|
| 1 | Single function: bill for 250 units | estimate_electricity_cost → Rs 1100.00 | ✅ |
| 2 | Multiple functions: consumption, cost and comparison | 3 tools chained → 414 kWh, Rs 2255.00, +8.95% | ✅ |
| 3 | Invalid input: −120 units | rejected and asked for a valid value | ✅ |
| 4 | Missing info: "How much does my AC use?" | asked for wattage and hours | ✅ |
| 5 | Outside scope: cricket question | polite refusal plus a list of capabilities | ✅ |

**Key finding:** the semantic report made up numbers in its saving tips (it claimed ~30 kWh saved; the real figure is 90 kWh). See TESTING.md for this and the other improvements.

## Reflection
Answers to the Activity 6 questions are in [REFLECTION.md](REFLECTION.md) and at the end of the notebook.

## Repository contents
```
Electricity_Consumption_Agent/
├── Electricity_Consumption_Agent.ipynb
├── README.md
├── TESTING.md
├── REFLECTION.md
├── architecture.png
├── Report.pdf
├── .gitignore
└── screenshots/
```

## Security
The API key is read from Colab Secrets and is never stored in the notebook. Clear any outputs that might show a key before you push.
