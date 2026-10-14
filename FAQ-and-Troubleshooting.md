# FAQ and Troubleshooting

## General

**Is MyFitnessPlan free?**
Yes. It's open source under the [MyFitnessPlan Community License](https://github.com/Klodizaur/MyFitnessPlan/blob/main/LICENSE): free for personal, educational and community use.

**Does it come with workout videos?**
No. MyFitnessPlan is a planner for **your own** videos: files you have, or [YouTube playlists](YouTube-Playlists). Use content you're allowed to use.

**Does it need the internet?**
Only for YouTube videos (they play from YouTube), a cloud AI provider if you use the [AI Plan Builder](AI-Plan-Builder), and checking for updates. Your own videos, plans and Log work offline.

**Where is my data?**
On your computer only:
- macOS: `~/Library/Application Support/MyFitnessPlan/data`
- Windows: `%APPDATA%\MyFitnessPlan\data`

Your video files stay in your own folder; MyFitnessPlan never moves or copies them.

**Can several people use it?**
Yes. Each person gets a [profile](Profiles) with their own plans and progress.

---

## Installing

**macOS says it can't check the app for malware / won't open it.**
The app isn't signed with an Apple certificate yet. Go to **System Settings → Privacy & Security** and click **Open Anyway**. See [Getting Started](Getting-Started#macos).

**Windows says "Windows protected your PC".**
Click **More info → Run anyway**. The installer isn't code-signed yet.

---

## Videos

**Scan didn't find my videos.**
- Check the **Video Library Path** in Settings → Workouts is the full path of the folder, and click **Scan** again.
- On macOS, if it asks whether MyFitnessPlan may access a folder (Documents, Desktop, an external drive…), click **Allow**.
- *"Some folders couldn't be read"* means part of the folder wasn't accessible, so nothing was removed from your library. Fix the access, then scan again.

**I added videos to the folder but they're not in the Library.**
Click **Scan** again in Settings → Workouts.

**A video says "Converting" and takes a moment to start.**
That device can't play the file as it is (an MKV on an iPad, for example), so it's converted while it plays. MP4 files play directly almost everywhere.

**Total time in the Log says "rescan library".**
Some videos have no length recorded. Click **Scan** in Settings → Workouts.

---

## YouTube

**The import fails.**
The playlist must be **Public** or **Unlisted**; YouTube blocks private ones. Paste the playlist link (with `list=`).

**YouTube videos don't play.**
They play from YouTube, so the computer (or phone, or TV) needs an internet connection.

---

## Plans and progress

**If I edit a plan, do I lose my progress?**
No. Days you've done stay done; only what's left changes. Your Log is never affected. See [Plans → Editing a plan](Plans-and-the-Plan-Builder#editing-a-plan).

**I need a break. Will I fall behind?**
Use **Freeze**: nothing is skipped, the plan simply moves back. See [Calendar → Freezing days](Calendar#freezing-days).

**How do I record a workout I did outside a plan?**
**Log → Log a workout**. See [Workout Log](Workout-Log).

---

## Phones, tablets and TV

**My phone can't open the address.**
- Sharing must be on: Settings → Devices, or the menu-bar/tray icon → Share on Local Network.
- The phone and computer must be on the **same Wi-Fi** (not a guest network).
- The computer must be awake with MyFitnessPlan running.
- If the computer's firewall asks about MyFitnessPlan, allow it.

**The TV app can't find my computer.**
Type the address shown under **TV** in Settings → Devices with the remote.

---

## Profiles and backups

**I forgot my PIN.**
On the **computer running MyFitnessPlan**, pick your profile and click **Forgot PIN?**. See [Profiles → PIN](Profiles#pin).

**How do I move to a new computer?**
Make a backup (Settings → My profile → **Back up now**), install MyFitnessPlan on the new computer, then on **Who's training?** → **Add profile**, restore the backup as a profile. Or use the tray's **Back Up Everything…** on the old computer and **Import Database** on the new one. Point Settings → Workouts at your videos on the new computer. See [Backups](Backups).

---

Still stuck? [Open an issue](https://github.com/Klodizaur/MyFitnessPlan/issues) and describe what you did, what you expected, and what happened, with a screenshot if you can.
