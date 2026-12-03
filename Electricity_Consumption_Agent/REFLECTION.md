## Activity 6: Critical thinking and reflection

**1. How does your AI agent differ from a conventional chatbot?**
A normal chatbot only generates text from what it learned in training, so it can get calculations wrong or make up numbers. My agent can *act*: it decides which Python tool is needed, gets real computed results (units, slab-wise bill, % change) and only then answers. The language model handles understanding and explanation, and Python handles the facts and the maths.

**2. How does the LLM identify the appropriate function?**
With every request I send a list of tools. Each one has a name, a description and a JSON schema for its parameters. The model compares the user's intent with these descriptions. For example, "what will my bill be" matches estimate_electricity_cost. It then fills in the arguments from the query in the schema's format. Clear descriptions and parameter names make the choice much more accurate.

**3. Does the LLM execute Python functions directly?**
No. The model only returns a tool call: the function name plus JSON arguments. My code (execute_tool) checks the name, parses the arguments, runs the real Python function and sends the result back as a tool message. The model then writes the final answer from that result. This keeps execution under the program's control, which is also safer.

**4. What happens when an incorrect function is selected?**
If the name does not exist, execute_tool returns {"error": "Unknown function"} instead of crashing. If a real function gets wrong or missing arguments, validation returns a clear error message. The error goes back to the model, which can retry with a better call or ask the user for the missing data. If a valid but *wrong* function is chosen (for example comparison instead of cost), the answer will be off-topic. Better descriptions, a focused system prompt and testing reduce this.

**5. How does Semantic Kernel improve code reusability?**
The same three functions are wrapped once in a plugin class (ElectricityPlugin) with @kernel_function. After that, any kernel, agent or planner can call them by name through kernel.invoke(). They are not tied to one script. The AI service is also plugged in separately (add_service), so I can switch from Groq to another provider without changing the plugin or the prompt.

**6. What is the difference between native and semantic functions?**
A native function is ordinary Python code. It is deterministic, needs no API key, and always gives the same result for the same input (for example the slab calculation). A semantic function is a prompt template ({{$consumption}}, {{$bill}} …) that is filled in and sent to an LLM. Its output is natural language and can vary. In my project, native functions give exact numbers and the semantic function turns them into a readable report with saving tips.

**7. How can your agent be made more reliable?**
- Strict input validation (already added: negatives, text in place of numbers, hours over 24, empty lists).
- temperature=0 and a system prompt that forces tool use and tells the model to ask when information is missing.
- Retry with back-off for rate limits and network errors; a limit on tool-calling steps.
- Automated tests for every function, plus logging of every tool call.
- Making the tariff configurable per state instead of hard-coded.

**8. What limitations did you observe while using the free API?**
- Rate limits (requests and tokens per minute or day) can cause HTTP 429 errors during repeated testing.
- Models can be deprecated or renamed, so the model ID has to be updated.
- llama-3.3-70b-versatile returned a 404 model not found error for my key, so I had to switch to openai/gpt-oss-20b.
- The semantic report sometimes invents numbers in its tips: it said a 2-hour AC cut saves ~30 kWh, but the real figure is 90 kWh.
- The output wording changes between runs, so the semantic report is not perfectly reproducible.
- An internet connection and a valid key are needed; the native functions are the only part that works offline.
