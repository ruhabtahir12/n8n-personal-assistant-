# Personal Assistant (n8n AI Agent)

A personal assistant built in [n8n](https://n8n.io) as an AI Agent. You send it a message through a webhook, and it decides which tool to use: email, calendar, expenses, notes, web search or a calculator.

**Model:** Google Gemini Flash-Lite (`models/gemini-flash-lite-latest`)

## What it can do

| Tool group | Tools | What it does |
|---|---|---|
| Gmail | Get_single_message, Get_many_messages, Send_message | Read and send email |
| Google Calendar | Create_calendar_events, Get_single_calendar_event, Get_many_calendar_events | Create and read events |
| Expenses (Google Sheets) | Add_expenses, Get expenses | Add a row and read all rows from a spreadsheet |
| Notes (Google Docs) | Create note, Update notes, Get notes | Create, add to and read notes |
| Web search | Google Search (SerpApi) | Search the web |
| Calculator | Calculator | Do math |

The agent also has **Simple Memory**, so it remembers the last few messages in a conversation.

## How it works

```
Webhook (POST) -> AI Agent -> Respond to Webhook
                     |
                     +-- Chat Model: Google Gemini Flash-Lite
                     +-- Memory: Simple Memory
                     +-- Tools: Gmail, Calendar, Sheets, Docs, SerpApi, Calculator
```

1. You send a POST request with a message.
2. The AI Agent reads the message and picks the tools it needs.
3. The answer is sent back through Respond to Webhook.

## Requirements

- n8n (self-hosted, for example with Docker)
- A Google account
- A Google Cloud project with OAuth credentials (for Gmail, Calendar, Sheets and Docs)
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)
- A SerpApi key (optional, for web search)

## Setup

### 1. Import the workflow
1. Open n8n and create a new workflow.
2. Click the three dots (...), then **Import from file**.
3. Choose `personal-assistant-workflow.json`.

### 2. Google Cloud (Gmail, Calendar, Sheets, Docs)
1. Create a project at [console.cloud.google.com](https://console.cloud.google.com).
2. Enable these APIs: Gmail API, Google Calendar API, Google Sheets API, Google Docs API, Google Drive API.
3. Set up the OAuth consent screen. Publish the app, or add yourself as a test user. In Testing mode the login expires every 7 days.
4. Create credentials: **OAuth client ID**, type **Web application**.
5. Add the redirect URI that n8n shows in the credential window (for local use it is usually `http://localhost:5678/rest/oauth2-credential/callback`).
6. Copy the Client ID and Client Secret into each Google credential in n8n, then click **Sign in with Google**.

### 3. Gemini model
1. Create an API key in Google AI Studio.
2. In n8n, open the **Google Gemini Chat Model** node and create a credential with your key.
3. Set **Model** to `models/gemini-flash-lite-latest`.
4. Set **Maximum Number of Tokens** to `4096`.

### 4. Expenses spreadsheet
1. Use any Google Sheet you like, with any name.
2. Put column headers in row 1. For example: `Date`, `Description`, `Type`, `Category`, `Amount`. You can use your own columns.
3. In **Add_expenses** and **Get expenses**, select your spreadsheet and sheet tab.
4. In **Add_expenses**, click **refresh columns** and set every column to **Defined by agent** (the sparkle icon).
5. Describe your columns in the **Tool Description**, so the agent knows what to put in each one.

### 5. Notes document
1. Use any Google Doc you like, with any name, and type one line in it.
2. Copy its link.
3. In **Update notes** and **Get notes**, paste the link in **Doc ID or URL** (Fixed mode).
4. In **Create note**, set **Title** to **Defined by agent**.

### 6. Search (optional)
Add your SerpApi key in the **Google Search** node credential. If you don't want web search, delete that node.

## Usage

While building, use the **Test URL** from the Webhook node. Click **Execute workflow** in n8n first, because the test URL listens for one request at a time. Then send a message from PowerShell:

```powershell
Invoke-RestMethod -Method Post -Uri "<your Test URL>" -ContentType "application/json" -Body '{"message":"Use the Calculator tool to compute 1847 * 392"}'
```

After you click **Publish** in n8n, use the **Production URL** from the Webhook node. It needs no Execute click:

```powershell
Invoke-RestMethod -Method Post -Uri "<your Production URL>" -ContentType "application/json" -Body '{"message":"Show all my expenses"}'
```

### Example messages

| Message | Tool used |
|---|---|
| `Use the Calculator tool to compute 1847 * 392` | Calculator |
| `Add an expense: lunch, food, 250 rupees, today` | Add_expenses |
| `Show all my expenses` | Get expenses |
| `Create a calendar event on coming Saturday at 10 am titled test` | Create_calendar_events |
| `What events do I have this week?` | Get_many_calendar_events |
| `Show my 3 most recent emails` | Get_many_messages |
| `Add to my note: launch in March` | Update notes |
| `Search the web for the latest n8n version` | Google Search |

## Testing tips

- Test one tool at a time and check the **Logs** panel for a green check on the tool.
- Check the real service too (the sheet, the calendar, the doc, your inbox).
- Unpin the Webhook node. A pinned webhook reuses old test data.
- Use `Use the <tool name> tool to ...` in your message while testing.
- Test the safe read-only tools first, then the ones that change data (Send, Create, Add, Update).

## Troubleshooting

| Problem | Fix |
|---|---|
| "Credential needs to be reconnected" | Reconnect the Google credential. Publish your OAuth app so the login does not expire every 7 days. |
| "Too many requests" or quota exceeded | You hit the free API limit. Wait a few minutes, set **Max Iterations** to 3 and **Context Window Length** to 3, and disable tools you are not testing. |
| "Resource could not be found" (404) | The model name is not available for your key. Pick another model from the list. |
| Agent does not call a tool | Give the tool a clear description, add a system message, and put the tool name in your message. |
| "At least one value has to be added under Values to Send" | In Add_expenses, set the column fields to **Defined by agent**. |
| "Insert text requests must specify text to insert" | In Update notes, use one **Insert** action and set its **Text** to **Defined by agent**. |
| Responses are slow | Use fewer tools, lower Max Iterations, and keep the system message short. |

## Notes

- Free tier limits can change. Check the current limits in Google AI Studio.
- On the Gemini free tier, Google may use your prompts to improve its products. Do not send private data you want to keep out of that.
- The webhook URL uses `localhost`, so it only works on your computer unless you use a tunnel or a server.
- Keep n8n running with a saved volume (`-v n8n_data:/home/node/.n8n`) so your workflow and credentials stay after a restart.

## Security

- Never commit API keys, Client Secrets, `client_secret*.json`, `.env` files or your n8n data folder.
- Remove `pinData` and your own document IDs from the exported workflow before you share it.
- If a key is ever leaked, delete it in the provider's console and create a new one.

## Version

`v1.0` - First release: AI agent with Gmail, Calendar, Sheets expenses, Docs notes, web search and calculator.

## License

Add a license of your choice (for example MIT) before sharing publicly.
