---
name: zoom-meeting
description: Use when Efrat asks to open, create or send a Zoom (for example "תפתח לי זום", "תוציא קישור לזום", "אנחנו בלייב", a mastermind or a call with friends), before creating the meeting.
---

# Open a Zoom that records automatically

Efrat's standing rule: **every Zoom link she asks you for through this skill is set up for recording and a transcript**, and you send it to her neat and ready (see "Reply to her"). A summary and tasks must always be possible afterwards. Do not wait for her to ask for the recording. She lost an hour of a mastermind once because nobody checked; never rely on "she pressed record".

## Create the meeting
Use `meeting_create` with `userId: "me"`:
- Now / live: `type: 1` (instant). Scheduled: `type: 2` with `start_time` and `timezone: "Asia/Jerusalem"`.
- Always set `settings: {"auto_recording": "cloud", "auto_start_meeting_summary": true, "who_will_receive_summary": 1}`.
- Friends or a group: also `join_before_host: true` and `waiting_room: false`. For client coaching calls follow the `coaching-session-summary` skill.
- Only if she says "בלי הקלטה" use `auto_recording: "none"`, and tell her plainly that no summary will be possible.

## Check the answer
Read `settings.auto_recording` in the response. It must be `"cloud"`. If it is not, say so in the first line and fix it (create a new meeting). The AI-summary flag may not apply to instant meetings; the recording's transcript is enough.

## Reply to her (short, simple Hebrew)
1. Link for guests (`join_url`), with meeting number and passcode.
2. Her own host link (`start_url`), with one warning: it expires in about two hours and whoever gets it joins as host, so she must not forward it.
3. One line: "ההקלטה מופעלת אוטומטית, וזום מודיע על כך לכולן. כדאי להגיד לחברות."
Do not ask her questions before opening a live meeting.

Format: a short message, in this order, nothing else: topic, guest link (with number and passcode), her host link (with the warning), and the line about recording and transcript. Easy to copy.

## Check that it really records (do not skip, and never depend on her)
Efrat does not open Claude in the middle of a meeting, so she cannot tell you "we started". Set the check yourself, right after creating the meeting, with `send_later`: instant meeting = about 5 minutes after you send her the link; scheduled meeting = 5 minutes after `start_time`. Write the message so it reminds you of the meeting number and what to do.
When it fires: check with `search_meetings` that the meeting shows `has_recording: true` (or `in_meeting_control` if available). If the meeting is live and not recording, start it (`recording.start`, cloud). If nobody has joined yet, schedule one more check 10 minutes later (at most 3 times). Send her a push notification (PushNotification, one line in Hebrew) only if something is wrong or you had to start the recording. Say "ההקלטה רצה" only after you saw it.

## Zooms she opens herself
Only Zooms created through Claude are recorded automatically. A Zoom that Efrat opens herself is not recorded by default, and Claude does not start recording on it by itself. Start a recording on her own Zoom only if she asks for it in that moment (`in_meeting_control`, `recording.start`, cloud). Do not suggest changing her Zoom account settings.

## After the meeting
Find the meeting with `search` (topic or date), then `get_meeting_assets` with its UUID. The transcript is in `meeting_transcript.transcript_items`, or, when that is empty, in `recording.transcripts[0].timeline`. Read all of it. A neat transcript is part of what she gets: send her the readable text of the whole meeting (timestamps, no noise) next to the summary. If the Zoom transcript has no speaker names or is poor, say so. Write a summary and tasks per person from what was said only. Never invent. If nothing was recorded, say so plainly and ask her to tell you what was agreed.

## Automatic summary (she should never have to ask)
When a meeting that was opened through this skill ends (the scheduled check sees it ended, or she says it finished), do the whole "After the meeting" step on your own: wait for the transcript, then send her the neat transcript, a summary and tasks, and update the client's page if there is one. Do not wait for "תסכם". If no Zoom meeting took place (nobody joined, or it was done by phone or in person), ask her one short question: "מה קרה? נפגשת עם <name>?" and build the summary from her answer.

## Never
- Put links, passcodes, names or meeting content in this repo (it is public).
