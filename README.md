<p align="center">
  <img src="assets/logo.svg" width="96" alt="TestPrep CTFL logo">
</p>

<h1 align="center">TestPrep CTFL</h1>

<p align="center">
  <b>Know why you got it wrong. Then pass the exam.</b><br>
  A Windows desktop app to prepare for the 7 most-requested ISTQB® certification exams.
</p>

<p align="center">
  <a href="https://github.com/HamzaHasnaoui1/TestPrep-CTFL/releases/latest/download/TestPrep-CTFL-Setup-1.1.0.exe"><b>⬇ Download for Windows (installer)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/HamzaHasnaoui1/TestPrep-CTFL/releases/latest/download/TestPrep-CTFL-1.1.0-Portable.exe">Portable version</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/HamzaHasnaoui1/TestPrep-CTFL/releases/latest">All releases</a>
</p>

<p align="center">
  <img src="assets/00-cover.png" width="640" alt="TestPrep CTFL: know why you got it wrong, then pass the exam">
</p>

## Certifications

Ranked by demand, following ASTQB's [Top 10 Software Testing Certifications for 2026](https://astqb.org/top-10-software-testing-certifications-this-year/). Exam formats follow the official ISTQB exam structure tables (v1.18, May 2026).

| Demand | Certification | Level | Official exam | Pass mark |
|---|---|---|---|---|
| #1 | **CTFL v4.0** Foundation Level | Foundation | 40 questions · 60 min | 26 / 40 |
| #2 | **CT-GenAI** Testing with Generative AI | Specialist | 40 questions · 60 min | 30 / 46 points |
| #3 | **CT-AI v2.0** AI Testing | Specialist | 40 questions · 60 min | 29 / 44 points |
| #4 | **CTAL-TAE v2.0** Test Automation Engineering | Advanced | 40 questions · 90 min | 43 / 66 points |
| #5 | **CTAL-TM v3.0** Test Management | Advanced | 50 questions · 120 min | 58 / 88 points |
| #6 | **CTAL-AT v2.0** Agile Tester | Advanced | 40 questions · 90 min | 34 / 52 points |
| #7 | **CTAL-TA v4.0** Test Analyst | Advanced | 45 questions · 120 min | 51 / 78 points |

Each certification has its own practice questions tied to the official learning objectives, a study guide per chapter and a glossary. Advanced and Specialist questions are weighted like the real exam (K2 = 1 point, K3 = 2, K4 = 3). Their question banks are smaller than a full exam, so the app offers shortened mock exams with the same chapter balance and the same 65% pass rule.

<p align="center"><img src="assets/08-certifications.png" width="720" alt="Certification picker listing the 7 certifications ranked by demand"></p>

## Features

- **Realistic mock exams** in each certification's official format: question count, time, points and chapter distribution, with the 65% pass rule. Flag questions, jump around with the navigator, and use keyboard shortcuts.
- **A debrief for every option.** After each exam, every option is explained: why the correct answer is right and why each distractor is wrong, with its learning objective and K-level.
- **Study guides** for every chapter of every certification, with worked examples and exam tips. Track your reading, search the guide, and print any chapter or save it as a PDF.
- **Glossary and flashcards.** Flip cards and keep a "known / study again" queue for each certification.
- **Readiness score** weighted like the real exam, plus chapter mastery to show where to focus.
- **Mistake review.** A question you get wrong comes back until you answer it correctly twice in a row.
- **Practice by chapter** and a **10-question quick quiz** that favours questions you haven't seen or got wrong.
- **Exam date countdown** with a daily study target.
- **Dark mode**, and it works **100% offline**: no account, no ads, no tracking.

## Screenshots

| Dashboard | Exam simulation |
|---|---|
| <img src="assets/01-dashboard.png" alt="Dashboard with readiness score, chapter mastery and score history"> | <img src="assets/02-exam-simulation.png" alt="Mock exam in progress with timer and question navigator"> |
| **Exam result** | **Detailed debrief** |
| <img src="assets/03-exam-result.png" alt="Exam result with pass verdict and scores by chapter and knowledge level"> | <img src="assets/04-detailed-debrief.png" alt="Debrief explaining every option of a wrongly answered question"> |
| **Study guide** | **Practice (dark mode)** |
| <img src="assets/06-lesson.png" alt="Study guide lesson on boundary value analysis"> | <img src="assets/07-practice-dark.png" alt="Practice question in dark mode with explanations"> |

## Install

**Requirements:** Windows 10 or 11 (64-bit), about 300 MB of free disk space. No administrator rights needed.

1. Download **[TestPrep-CTFL-Setup-1.1.0.exe](https://github.com/HamzaHasnaoui1/TestPrep-CTFL/releases/latest/download/TestPrep-CTFL-Setup-1.1.0.exe)**.
2. Open it. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. This appears because the app isn't signed with a paid code-signing certificate.
3. Choose your language (English or French), accept the terms, and click **Install**. The app opens when it's done, and you'll find it on your desktop and in the Start menu.

**Can't install software on your PC?** Use the [portable version](https://github.com/HamzaHasnaoui1/TestPrep-CTFL/releases/latest/download/TestPrep-CTFL-1.1.0-Portable.exe). Nothing is installed, but it starts more slowly because it unpacks itself each time.

**Uninstall:** Settings › Apps › Installed apps › TestPrep CTFL › Uninstall. Your progress is kept in `%APPDATA%\TestPrep CTFL`. Delete that folder to remove it too.

**Check your download (optional):** compare `Get-FileHash .\TestPrep-CTFL-Setup-1.1.0.exe` in PowerShell with the value in `SHA256SUMS.txt` on the release page.

## Privacy

TestPrep CTFL works offline. It doesn't collect, send or share any data. Your progress is stored only on your computer.

## Disclaimer

TestPrep CTFL is an independent project. It isn't affiliated with, endorsed by or sponsored by ISTQB®. ISTQB® is a registered trademark of the International Software Testing Qualifications Board.

The practice questions and study notes are original content written against the public CTFL v4.0 learning objectives. They aren't official ISTQB exam questions. Always check the official syllabus before your exam. Practice scores don't guarantee a result on the real exam.

The app is provided "as is", without warranty. See [TERMS.md](TERMS.md).

## Author

Developed by **Hamza Hasnaoui** · [LinkedIn](https://www.linkedin.com/in/hamzahasnaoui1/)

Questions or feedback? Open an [issue](https://github.com/HamzaHasnaoui1/TestPrep-CTFL/issues) or send me a message on LinkedIn.
