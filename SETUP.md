# Setup

You need a running n8n, a Google account, a Gemini API key and a Telegram account.

## 1. Import the workflow

In n8n, create a new workflow, open the **⋯** menu, choose **Import from file** and pick `workflow.json`.

## 2. Google

1. In [Google Cloud Console](https://console.cloud.google.com), create a project.
2. Enable the Gmail, Calendar, Drive and Sheets APIs.
3. Set up the app as **External** and add your Gmail address as a test user.
4. Create an OAuth client of type **Web application**.
5. Copy the **OAuth Redirect URL** from the n8n credential into **Authorized redirect URIs**. It must match exactly, including `localhost` or `127.0.0.1`, with nothing extra at the end.
6. Add the client ID and secret in n8n and sign in for Gmail, Calendar, Drive and Sheets.

## 3. Gemini

Add your API key as the credential in the **Gemini Model** node.

## 4. Telegram

1. Create a bot with **@BotFather** and add its token as the Telegram credential.
2. Send your bot a message, then find your chat ID.

## 5. Google Sheet

Create a sheet with a tab named `Log` and these headers in the first row:

```
id | date | route | title | deadline | summary | sent
```

## 6. Replace the placeholders

| Placeholder | Where | What to put |
|---|---|---|
| `YOUR_CHAT_ID` | Send Telegram, Send Digest | Your Telegram chat ID |
| `YOUR_SHEET_ID` | Save for Digest, Read Log, Mark as Sent | The long ID in your sheet's URL |
| `YOUR_CALENDAR_ID` | Create Event | Your calendar ID, usually your Gmail address |

## 7. Your subjects

The subject list appears in three nodes: **Pick Subject**, **Set Folder** and **Subject Names**. Change all three so they match, then run **Run Once to Make Folders**.

## 8. Test and publish

1. Mail yourself something like "Quiz submission due 8 Jan, 5 PM" with a PDF attached. Use a future date.
2. Run the workflow and check Calendar, Telegram, Drive and the sheet.
3. Publish the workflow so it runs on its own.

The digest time is set to 8 PM in `Asia/Kolkata`. Change it in **Every Evening** and in the workflow settings. If you change the timezone, also update it in **AI Agent** and **Build Digest**.

Never upload your own exported workflow without removing your IDs and email address first.
