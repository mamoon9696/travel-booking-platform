# Project #7: Travel Booking Platform — Complete Submission Guide

Everything for all 5 team members is built and ready in this folder.

## Member-by-Member Deliverables

| Member | Assigned Work | Ready Files in This Folder |
| :--- | :--- | :--- |
| **Member 1 — Ashwini** | Use Case Diagram (Draw.io) | `diagrams/Member1_Use_Case_Diagram.drawio` & `.png` (also Tab 1 of `Travel_Booking_Platform_Diagrams.drawio`) |
| **Member 2 — Kushal** | Class Diagram (Draw.io) | `diagrams/Member2_Class_Diagram.drawio` & `.png` (also Tab 2 of `Travel_Booking_Platform_Diagrams.drawio`) |
| **Member 3 — Mamoon** | Sequence Diagram + API Integration section of SRS | `diagrams/Member3_Sequence_Book_Holiday_Package.drawio` & `.png` (Tab 3) + Section 5 of `Travel_Booking_Platform_SRS.docx` |
| **Member 4 — Ritu** | Complete SRS Document + Git version history | `Travel_Booking_Platform_SRS.docx`, `Travel_Booking_Platform_SRS.pdf`, `docs/Travel_Booking_Platform_SRS.md`, and Git history (`v1.0` -> `v2.1`) |
| **Member 5 — Iqrar** | JIRA — Project board, epics, two sprints, velocity tracking | `jira/JIRA_Import_Project7_2Sprints.csv`, `jira/Member5_Velocity_Chart.png`, and `JIRA_Backlog_and_Sprint_Tracker.xlsx` |

---

## Quick 5-Minute Final Steps (Screenshots & Cloud Upload)

### 1. Export Diagrams as PNG/PDF (Ashwini, Kushal, Mamoon)
1. Go to [https://app.diagrams.net/](https://app.diagrams.net/) -> **Open Existing Diagram**.
2. Open `Travel_Booking_Platform_Diagrams.drawio` (contains all 3 tabs) or each individual file in `diagrams/`.
3. For each tab, click **File -> Export as -> PNG** (or PDF) to include in your presentation/submission.

### 2. View / Export SRS as PDF (Ritu — No MS Word Needed)
1. Go to [https://docs.google.com](https://docs.google.com) -> **Blank** -> **File -> Open -> Upload** -> select `Travel_Booking_Platform_SRS.docx`.
2. Review it (optional) and click **File -> Download -> PDF Document (.pdf)**.

### 3. Push Your Ready-Made Git History to GitHub (Ritu)
Your local Git history (`v1.0`, `v1.1` Post-Sprint 1 Review, `v2.0` Post-Sprint 2 Review) is **already created**!
1. Create an empty repo on GitHub named `travel-booking-platform` (do **not** add a README or .gitignore on GitHub).
2. Run these 3 commands in PowerShell inside this folder:
   ```powershell
   git remote add origin https://github.com/YOUR-USERNAME/travel-booking-platform.git
   git push -u origin main
   git push origin --tags
   ```
3. Take a screenshot of `git log --oneline --graph --all` and the GitHub Commits/Tags page.

### 4. Import into JIRA Cloud & Capture Velocity Chart (Iqrar)
1. Create a free **Scrum** project in JIRA Cloud ([atlassian.com/software/jira/free](https://www.atlassian.com/software/jira/free)).
2. Go to **Project Settings -> External System Import -> CSV** and upload `jira/JIRA_Import_Project7_2Sprints.csv` (map Summary, Issue Type, Epic Name/Link, Story Points, Sprint, Description).
3. In **Backlog**:
   - Start **Sprint 1** -> move `TBP-5` through `TBP-9` to **Done** (leave `TBP-10` in progress so it carries over to Sprint 2) -> click **Complete Sprint 1**.
   - Start **Sprint 2** -> move all remaining stories (`TBP-10`..`TBP-17`) to **Done** -> click **Complete Sprint 2**.
4. Open **Reports -> Velocity Chart** and take screenshots of the **Backlog/Epics**, **Sprint Board**, and **Velocity Chart**.
