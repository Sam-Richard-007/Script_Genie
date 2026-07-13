# ScriptGenie AI — Quick Instructions

Simple steps to set up the plugin and run a basic auto-correlation + script generation pass.

## 1. Requirements

- Apache JMeter 5.6.3+
- Java 17+
- A free API key from [Groq](https://console.groq.com/keys) or [Google Gemini](https://aistudio.google.com/apikey)

## 2. Install the plugin

1. Download `genai-jmeter-plugin-1.0.0-jmeter.jar` from the [Releases page](https://github.com/Sam-Richard-007/Smart-GenAI-Powered-JMeter/releases).
2. Copy it into `<JMETER_HOME>/lib/ext/`.
3. Restart JMeter.
4. Check **Tools** menu → you should see **ScriptGenie AI - Plugin**.

## 3. Add your AI provider key

1. Go to **Tools → ScriptGenie AI - Plugin**.
2. Click **⚙ AI Settings**.
3. Paste your API key (Groq or Gemini recommended — both free).
4. Pick a model from the dropdown.
5. Click **Test Active Provider** — confirm it replies OK.
6. Close the dialog.

## 4. Add the listener to your test

1. Open or record your `.jmx` script in JMeter.
2. Right-click your **Thread Group** → `Add → Listeners → ScriptGenie AI Listener`.
3. Run the test once (**Ctrl+R**) so every sampler's response is captured.

## 5. Auto-Correlate (find dynamic values automatically)

1. In the listener toolbar, click **⚡ Auto-Correlate (AI)**.
2. Wait for the proposal list to appear — it shows every suggested extractor with a priority:
   - **ESSENTIAL** (red) — script will break without it
   - **IMPORTANT** (amber) — needed for realistic flows
   - **HANDY** (blue) — optional, nice to have
3. ESSENTIAL and IMPORTANT rows are pre-checked. Review and untick anything you don't want.
4. Click **✓ Apply Selected to JMX**.
5. Press **Ctrl+S** in JMeter to save the script.

That's it — your correlations (tokens, IDs, session values) are now added as extractors under the correct samplers.

## 6. Generate a script element via AI Chat

1. Open the **AI Chat** sidebar (toolbar button if collapsed).
2. Click a captured row so the AI has a response to work from (or click **📦 Attach All** to give it every response).
3. Type what you want in plain English, for example:
   - *"Extract the order ID from the Checkout response into `${order_id}`"*
   - *"Add a Response Assertion on the Login sampler that checks for the welcome text"*
   - *"Add a JSR223 PostProcessor that logs the response time"*
4. Press **Enter** to send.
5. Review the proposed change in the popup dialog, then click **✓ Apply Selected to JMX**.
6. Press **Ctrl+S** to save.

## 7. Re-running later

- Running Auto-Correlate again on the same script is safe — extractors that already exist are flagged as duplicates and left unchecked by default.

## Troubleshooting

| Problem | Fix |
|---|---|
| Plugin not in Tools menu | Make sure you copied the **fat** jar (`genai-jmeter-plugin-1.0.0-jmeter.jar`, ~4.7 MB) and restarted JMeter |
| "No AI provider configured" | Go back to AI Settings, paste your key, click Test Active Provider |
| Auto-Correlate finds nothing | Run the test first so responses are captured — the Captured Results table must not be empty |

For the full walkthrough with all features, see [WALKTHROUGH.md](WALKTHROUGH.md).
