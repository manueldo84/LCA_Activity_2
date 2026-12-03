# Activity 5: Test results

Model: openai/gpt-oss-20b on Groq (free tier) · temperature=0
These are the actual outputs from the Colab run. The full output is in the notebook and in screenshots/.

## Agent scenarios

| # | Scenario | Query | Tool(s) called | Tool result | Agent response (actual, shortened) | Result |
|---|---|---|---|---|---|---|
| 1 | Single function | What will my bill be if I used 250 units this month? | estimate_electricity_cost(250) | Rs 1050 energy + Rs 50 fixed = Rs 1100.00 | "Your estimated bill for 250 kWh this month is ₹1,100.00 (₹1,050.00 for energy + ₹50.00 fixed charge)", plus a standby-power tip | ✅ Pass |
| 2 | Multiple functions | Last month 380 units; this month a 1500 W AC 6 h/day and a 200 W fridge 24 h/day for 30 days. Units, bill, comparison? | calculate_energy_consumption → estimate_electricity_cost(414) → compare_usage(380, 414) | 414 kWh → Rs 2255.00 → +34 kWh, +8.95%, +Rs 255 | Three tables (units per appliance, bill breakdown with slab rates, comparison), all figures matching the tools, plus an AC thermostat tip | ✅ Pass |
| 3 | Invalid numerical input | Estimate my bill for -120 units. | none: the model rejected the input itself | n/a | "a negative unit value isn't valid for a bill estimate. Could you please provide the correct number of units (kWh)…" | ✅ Pass |
| 4 | Missing information | How much electricity does my AC use in a month? | none | n/a | Asked for (1) the AC's power rating in watts and (2) average hours per day, without guessing | ✅ Pass |
| 5 | Outside functionality | Who won the cricket World Cup in 2011? | none | n/a | "that's outside my scope", then listed its 3 capabilities | ✅ Pass |

## Semantic Kernel report (Activity 4)
Input: AC, fridge, 5 LED bulbs and 3 fans for 30 days, with 380 kWh last month.
Native results: 489.6 kWh, Rs 2822.00, +109.6 kWh (+28.84%), bill +Rs 822.
The semantic function reported all of these correctly and identified the AC as the key appliance (270 kWh ≈ 55%). However, its saving tips contained made-up numbers (see below).

## Tool-layer robustness (deterministic)

| Call | Actual result |
|---|---|
| estimate_electricity_cost({"units_kwh": "abc"}) | 'units_kwh' must be a number, got 'abc'. |
| calculate_energy_consumption(... "hours_per_day": 30) | AC: hours_per_day cannot exceed 24 (got 30.0). |
| calculate_energy_consumption({"appliances": []}) | Provide at least one appliance. |
| compare_usage(0, 100) | percent_change: null (no division by zero), trend increased |
| delete_files({}) (non-existent tool) | Unknown function 'delete_files'. |
| estimate_electricity_cost("not json")`\ | Invalid JSON arguments: Expecting value: line 1 column 1 (char 0) |

## Observations and areas for improvement
1. The semantic function invented numbers in its tips. The prompt said "do not invent numbers", but the report claimed that cutting the AC by 2 h/day saves "~30 kWh/month (~₹180)". The correct figure is 1.5 kW × 2 h × 30 days = 90 kWh, about ₹675 in the 301+ slab. Another tip ("set them to 25 kWh/day…") made no sense. Fix: add a native estimate_savings() function so the LLM only phrases numbers that Python has calculated, or ask for tips without figures.
2. Test 3 was handled by the LLM, not the validator. The model refused −120 before calling the tool, so the Python validation was not exercised in this run (it is proven separately in the robustness table). Both layers give a correct message.
3. Extra text in test 1: the agent appended its capability list to a normal answer. The system prompt could be tightened to list capabilities only for out-of-scope questions.
4. Model availability: llama-3.3-70b-versatile returned 404 model_not_found for this API key, so the notebook now picks a model the key can use automatically.
5. Tariff and memory: the slabs are hard-coded and there is no conversation memory for follow-up questions.
