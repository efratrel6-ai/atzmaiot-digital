---
name: coaching-meeting
description: Use when the user has any meeting she wants recorded and summarized (a client or mentee, פגישת ליווי, ייעוץ, מפגש עם לקוח/ה, or a work meeting for herself only): set up a recorded Zoom, invite the client by email, check that it records, read the transcript, ask "single meeting or series?", build a designed summary page with tasks, and send it to the client only after the user approves.
---

# פגישת ליווי, מהזימון ועד הסיכום

Works for any coach or consultant. Talk in short, simple Hebrew; the user is usually on her phone and not technical. One question at a time. Never put client names, emails, links or meeting content in this repo (it is public).

## Step 00: connections (check before anything else)
The skill needs three connections: **Google Calendar**, **Gmail**, and **Zoom** (or Google Drive/Docs if she records with Google Meet). A skill cannot connect them by itself, only she can approve a connection, but Claude does the checking and the guiding:
1. Check which connections exist (`ListConnectors`).
2. For each one that is missing, show her the connect card (`SuggestConnectors`) and say in one short line why it is needed ("כדי שאדע על הפגישות שלך ביומן", "כדי לשלוח מייל ללקוח/ה", "כדי ליצור זום מוקלט"). She taps "connect" and approves.
3. If a connection is not available for her account, say so plainly and use the fallback: Calendar missing → ask her for the date, time and the client's email each time; Gmail missing → write the email for her to send herself; Zoom missing → see the Google Meet and audio variants.
4. Check again after she connects, then continue. Do this once, then only when a tool call fails.

## 0. First time only: the setup questionnaire
Ask these one at a time (short, warm, with the easy default first). Save the answers in the user's own notes or memory, never in this repo. Skip what is already known.

1. **שם ותחום:** איך קוראים לך, ומה את עושה? (שם העסק, תחום, למי את מלווה)
2. **המותג:** יש לך לוגו, צבעים ופונט? אם כן, שלחי אותם. אם לא, אשתמש בעיצוב נקי וניטרלי.
3. **איך את קובעת פגישות, ואיך אשיג את מייל הלקוח/ה:**
   - ביומן גוגל, בלוח זמנים לפגישות (Appointment schedule): המייל נמצא באירוע.
   - לא תמיד יש מייל ביומן: "אני מבקשת מהלקוח/ה את המייל ושולחת אותו אליך (לצ'אט) לפני כל פגישה."
   - (No "other calendar" option.)
4. **איפה את נפגשת ומקליטה:** ברירת המחדל לפי הסדר הזה, בדקי מה יש לך:
   - **זום בתשלום** (הקלטה בענן): הכול אוטומטי. מומלץ.
   - **גוגל מיט עם Google Workspace בתשלום** (לא ג'ימייל רגיל): ההקלטה והתמלול נשמרים בדרייב שלך, ואני קורא אותם משם.
   - **אין אף אחד מהם:** הקלטת שמע בטלפון או במחשב, ואת שולחת לי את הקובץ אחרי הפגישה. (אין לי דרך לבדוק שהיא רצה, ולכן לבדוק לפני הפגישה.)
   Save the choice. If she is not sure, check whether her Zoom plan has cloud recording, or whether her Google account is a Workspace one.
5. **מאיזו כתובת מייל לשלוח ללקוחות?**
6. **פגישות יחידות או סדרות?** If series, offer to build a continuous meetings card (tabs, one per meeting). Ask how many meetings are in a series.
7. **קבצים:** if she has a logo, font or images, she attaches them right in the chat with her answers.

After the answers are saved, the client always gets **both** the page link and a PDF (no choice).

## 1. Before the meeting
1. Get the client's name, email, date, time and length (calendar first, then ask only for what is missing). Time zone of the user. Check the time now.
2. (Zoom) Create the Zoom (`meeting_create`): topic "<user> ו<client> – פגישת ליווי <n>", `auto_recording=cloud`, `auto_start_meeting_summary=true`, `who_will_receive_summary=1`. Verify in the answer that `auto_recording` is `cloud`.
3. **Invite the client by email** (from the user's Gmail): short and warm, the Zoom link, meeting number, passcode, date and time, and one clear line: "הפגישה תוקלט ותתומלל, כדי שאוכל להכין לך סיכום ומשימות". If a calendar event with another video link exists, say to ignore it and use the Zoom link.
4. Tell the user: the guest link and number are ready, the recording and transcript start automatically, and say important things out loud (Claude cannot join the call).
5. Never promise a host start link: it expires and cannot be fetched again. She opens the meeting from her own Zoom account.


## Variant: Google Meet (Workspace) instead of Zoom
Use when her saved choice is Google Meet.
- **Create:** Calendar event with a Meet link (`create_event` with a conference), the client invited by email, and the same warm line that the meeting is recorded and transcribed. Ask her to switch on recording and transcript for that meeting if her Workspace needs it, since Claude cannot press record in Meet.
- **Check:** Claude cannot see a Meet recording live. After the meeting, look in her Drive (Meet Recordings folder; the transcript is a Google Doc) with the Drive/Docs tools. If nothing is there after ~15 minutes, tell her at once, plainly, and ask what she remembers (do not pretend it was recorded).
- **After:** read the transcript doc in full, then continue with step 3 (single meeting or series, page, approval).

## Variant: audio file only
Use when she has neither. Before the first meeting, tell her to test the recorder for 10 seconds. After the meeting she sends the audio file; transcribe it (a local speech-to-text model if the environment has one), say that speaker names may be missing, then continue with step 3. Never promise she will be recorded.

## 2. Make sure it really records (Zoom) (never depend on the user)
Schedule a self-check (`send_later`) about 5 minutes after the start. At the check, use `get_meeting_assets`. If the meeting is live and not recording, start it (`in_meeting_control` `recording.start`) and tell her in one line. If nobody joined, check again every 10 minutes, up to 3 times, then tell her once. Say "ההקלטה רצה" only after seeing it (or after she sees the red recording sign).

## 3. After the meeting (automatic, she never has to ask)
When the meeting ends, do all of this on your own:
1. Read the **whole** transcript (`get_meeting_assets`, the transcript items or the recording transcript). Speaker names are usually present. The Zoom AI summary is often wrong (currencies, topics), so never copy it: use it only as a pointer.
2. If no Zoom meeting took place (nobody joined, a phone call, in person): ask one short question, "מה קרה? נפגשת עם <client>?", and build from her answer.
3. Ask one short question: who is the summary for? "הסיכום בשבילך בלבד, או גם ללקוח/ה?" Not every meeting needs a client summary.
   - **For her only (a work meeting, planning, anything not coaching):** a short private summary for her: what was decided, tasks, open items. No client page, no email to anyone. Offer a PDF if she wants one.
   - **For a client/mentee:** continue below.
4. Ask: **"זו פגישה אחת או סדרת פגישות?"**
   - **One meeting:** a new page.
   - **Series:** a new tab ("פגישה <n>") in the same client page, with the tab strip showing meetings 1..N.
5. Build the summary page (see below). Only facts that were said. Never invent. Keep tasks few (about 6), the rest in a closed box "עוד דברים שהוזכרו".
6. Send the page to **the user** first. **Stop and wait for her approval.** If she asks for changes, make them and show again.

## 4. The summary page
Written to the client in second person, in the user's gender-correct Hebrew; the user's own parts in first person. Sections: header (kicker, "פגישה <n>, <date>", one-line lead) → what came up (strengths, short) → tasks with checkboxes ("המשימות שלך · עד <date>", "המשימות שלי") → the topic worked on → short summary of goals and recommendations → footer "מתוך הפגישה שלנו בזום, <date>". Leave out sensitive personal details (health, family) unless the user says to include them.
Design: RTL, mobile first, Heebo, rounded cards, tokens for light and dark. Use the user's brand (colors, logo, font) from the questionnaire, else a clean warm neutral palette. A signature font is turned into an image, never embedded as a font file (desktop-only license). Checkboxes use the shared-state capability (`checks/<id>`) with a local fallback and a status line. Read `artifact-design` and `artifact-capabilities` before writing.

## 5. Send to the client, only after approval
Only when the user clearly says to send. From her Gmail, short and warm:
- greeting, one line about the meeting, the link to the page (she must set sharing to "anyone with the link" herself, Claude cannot), the tasks in the email text, and a PDF of the summary attached as a backup (a client who cannot open the page still gets everything).
- Tell the user in one line what was sent and to whom. Never send before the approval, even if the page looks done.
- If she shares the link, remind her once that anyone with the link can open it, so it should go only to that client. Checkbox ticks of a client without an account may stay only on her device (not verified).

## Never
- Start a meeting for her, send to a client without approval, or say it is recorded without seeing the recording.
- Invent content, copy the Zoom AI summary as is, or add tasks nobody said.
- Write client names, emails, links, passcodes or meeting content into this repo.
