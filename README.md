# Stoic: an AI email agent for college inboxes

My college inbox buries the mails that matter. Assignment deadlines and hackathons sit under circulars and promotions, and by the time I see them it is often too late.

Stoic reads every new mail, decides what it is, and puts it where I will actually see it. It is built in n8n.

![The full Stoic workflow in n8n](images/workflow.png)

## What it does

| Mail type | What happens |
|---|---|
| Deadline | Added to Google Calendar and listed in the daily digest. If it is due within 24 hours, a Telegram alert is sent too |
| Urgent | Sent to Telegram straight away |
| Opportunity (hackathons, internships, events) | Listed in the daily digest |
| Everything else | Logged in Google Sheets and counted in the digest |

PDF and Word attachments are saved to Google Drive, in a folder for each subject. The digest arrives on Telegram at 8 PM.

## How it works

```mermaid
flowchart LR
    A[Gmail] --> B[Gemini reads and labels the mail]
    B -->|deadline| C[Google Calendar]
    B -->|urgent| D[Telegram alert]
    B -->|opportunity or other| E[Google Sheets log]
    C --> E
    C -->|due within 24h| D
    E --> F[8 PM digest on Telegram]
    A -->|PDF or Word file| G[Gemini picks the subject]
    G --> H[Google Drive subject folder]
```

The AI only reads and labels. Normal n8n nodes do the actions, so the AI cannot send, delete or change anything on its own.

## A real test run

I sent my college inbox a test mail with a deadline and a Word file attached.

![Test mail with a deadline and an attachment](images/test-mail.png)

The workflow ran on its own and finished in 19.5 seconds.

![The successful run in n8n](images/successful-run.png)

**Telegram:** the alert arrived with the deadline and the line it came from.

<img src="images/telegram.png" alt="Telegram alerts and digest from Stoic" width="360">

**Google Drive:** the file was saved in the right subject folder.

![The file saved in the Machine Learning folder](images/drive-file.png)

![Subject folders in Google Drive](images/drive-folders.png)

**Google Sheets:** every deadline and opportunity is logged for the digest.

![The log sheet](images/log-sheet.png)

## How it started

I planned it in my notebook before building anything. The first version is simpler than the plan: it uses Telegram only, with four categories.

| Problem | Mail types | Pipeline |
|---|---|---|
| ![Notebook page with the problem statement](images/notebook-1.jpg) | ![Notebook page with the mail types](images/notebook-2.jpg) | ![Notebook page with the refined pipeline](images/notebook-3.jpg) |

## Design choices

- **No guessed dates.** If a mail has no clear date, it is not treated as a deadline.
- **The source sentence is kept.** Calendar events include the exact line the date came from, so it can be checked.
- **Mail is treated as data.** The prompt tells the AI to ignore instructions written inside an email.

## What I learned

- My first test mail landed in Spam, which the workflow does not check.
- Running the folder setup twice made duplicate folders, so it now checks which ones already exist.
- The first version saved only PDFs, so I added Word files.
- A file called `os_module` turned out to be about Python's `os` module, not Operating Systems. The AI read the content and filed it under a programming subject.

## Known limits

- It runs only while n8n is running.
- Mails in Spam are not read.
- Word files and scanned PDFs are sorted by file name and mail subject only, because their text is not read.
- Urgent mails go to Telegram but are not saved in the log sheet.
- Mail text is sent to the Gemini API, so think about that before using it on a private inbox.

## Run it yourself

Import `workflow.json` into n8n and follow [SETUP.md](SETUP.md). You will need your own accounts and keys. None are included here.

## Built with

n8n, Gemini, Gmail, Google Calendar, Google Drive, Google Sheets and Telegram, with help from Claude.
