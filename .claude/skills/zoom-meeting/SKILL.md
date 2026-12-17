---
name: zoom-meeting
description: Use when Efrat asks to open, create or send a Zoom (for example "תפתח לי זום", "תוציא קישור לזום", "אנחנו בלייב", a mastermind or a call with friends), before creating the meeting.
---

# Open a Zoom that records automatically

Efrat's standing rule: **every Zoom you open for her records automatically**, so a summary and tasks are always possible afterwards. Do not wait for her to ask for the recording.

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

## When Efrat opens the Zoom herself
Efrat's standing instruction: when she opens a Zoom herself she will not record, and **Claude starts the recording**. You cannot see live meetings by yourself, so she must tell you ('תקליט' or 'אני בזום', plus the meeting number or link).
- Her message counts as authorization: do not ask again. Call `in_meeting_control` with `meetingId` and `method: "recording.start"` (cloud recording; the meeting must be live and she must be the host).
- Report only what the response says. If it does not confirm the state, say the request was sent and that you could not verify it.
- If it fails (meeting not started yet, not the host), say so in one line and tell her to start the recording herself: **Record, then Record to the Cloud**.
- One line to her: Zoom announces the recording to everyone, so she should tell the others.
- This was not tested on a live meeting when it was written.
- There is no tool here that turns on automatic recording for her whole Zoom account. She can set it once in Zoom: Settings, Recording, Automatic recording, Record in the cloud.

## After the meeting
Find the meeting with `search` (topic or date), then `get_meeting_assets` with its UUID. The transcript is in `meeting_transcript.transcript_items`, or, when that is empty, in `recording.transcripts[0].timeline`. Read all of it. Write a summary and tasks per person from what was said only. Never invent. If nothing was recorded, say so plainly and ask her to tell you what was agreed.

## Never
- Put links, passcodes, names or meeting content in this repo (it is public).
