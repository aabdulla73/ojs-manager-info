<p align="center"><img src="images/logo.svg" alt="OJS Manager logo" width="96"></p>

# OJS Manager

**More than 100 tools for OJS journals in one plugin, led by a safer way to update OJS.**

OJS Manager is a plugin and a companion tool for [Open Journal Systems](https://pkp.sfu.ca/software/ojs/) 3.3, 3.4 and 3.5. It works as a separate layer: you do not have to edit the OJS core, and features you switch on can be switched off again.

It is an independent project by Dr. Aziz I. Abdulla. It is not affiliated with or endorsed by the Public Knowledge Project (PKP).

> **This page has no code or download.** It is here to show what the tool does and to collect feedback. [Tell us what you think](../../issues/new/choose).

![OJS Manager overview page, with the results of the last security and site health scans](images/manager-overview.png)

## Update OJS with a way back at every stage

Updating is the job that worries journal managers most. OJS Manager does it from the browser, without SSH, on ordinary shared hosting.

| Stage | What happens |
|---|---|
| **1. Check** | PHP, permissions, database, missing files, mail and plugins are checked before anything changes. Known blockers are listed, and some have a fix button. |
| **2. Rehearse** | The real OJS upgrade runs on a copy of your database. The live site stays open and unchanged. You see the result and how long the site is likely to be closed. |
| **3. Back up** | The database is backed up and the old files are kept. |
| **4. Update** | New files, known bug fixes and the database upgrade run in short steps. If the connection drops, open the page again and it continues. |
| **5. Verify** | The version and the site are checked before it reopens to readers. |
| **6. Roll back, if you need to** | The previous files and database are put back from the same screen. |

![Pre-flight check before an update: the server, database and background tasks pass, with three notes to read](images/upgrade-check.png)

![A rehearsal of an update from OJS 3.4.0.13 to 3.5.0.7, passed on a copy, with the same number of submissions, publications, issues and users](images/upgrade-rehearsal.png)

It has been used to move working journals from OJS 3.3 to 3.4. On the test site in these pictures, an update from 3.4.0-13 to 3.5.0-7 and the rollback both completed with every submission in place.

**No tool can promise that every update will be free of problems.** Each site has its own plugins, theme and history. What OJS Manager offers is to find problems early, on a copy, and to give you a way back. Two things to know:

- After a move to a new branch, such as 3.3 to 3.4, other plugins and themes must be installed again in versions made for it.
- A rollback returns the site to the moment of the backup, so anything added after it is lost.

## The tools

OJS Manager 1.85.2 has 102 tools in 15 groups, not counting its own licence and support pages. You switch on what your journal needs.

| Group | Tools | What is in it |
|---|---|---|
| **Updates and backups** | 7 | OJS update and rollback, Backups and log, Upgrade rehearsal, Restore from the offsite copy, Offsite backups, Manager updates, Fleet actions |
| **Security** | 9 | Security scan, Intrusion tracer, Intrusion prevention, File guard, Plugins against their originals, Sign-in and emergency password, Hardening, Spam accounts, Sign-in and registration protection |
| **Site health and speed** | 13 | Site health, Scan and maintenance dashboard, Site health score, First-run wizard, Speed and hosting, Diagnostics, Free disk space, Scheduled maintenance, Page content clean-up, Settings undo, Continuity monitor, Activity log, Background jobs |
| **Editorial work** | 13 | Editorial insights, Decision draft, Needs attention, Incomplete submissions clean-up, Editorial reports, Editor digest, Editor-in-chief monthly report, Submission tasks, Response to reviewers, Transfer between journals, COPE notices, Bilingual metadata, Board history |
| **Manuscript checks** | 8 | Manuscript checks, Reference check, Language check, Similarity with published papers, Technical check, Citation integrity, Integrity signals, Reference style |
| **Publishing and production** | 17 | Quick publish, Word to HTML and JATS, Typesetting in the journal template, Issue book PDF, Styled PDF, Publication certificate, Pre-publication doctor, File doctor, Issue planner, Crossref readiness and Crossmark, IASJ export, Archive import, Archive lists, Image check, Special issues, Transparency card, Public metrics page |
| **Reviewers** | 7 | Reviewer finder, Alternate reviewers, Reviewer availability, Reviewer performance, Reviewer certificates, Reviewer recognition, My reviews |
| **Authors and readers** | 6 | Co-author confirmation, Author tracking, Arabic search, Accessibility, Privacy tools, Interface translation |
| **Indexing and preservation** | 7 | Indexing and visibility, Crossref and DOI doctor, Retracted references, Mail doctor, Digital preservation, Privacy centre, Citation analysis |
| **Themes and design** | 4 | Themes, Editorial board in themes, Dashboard design, White label |
| **Notifications** | 4 | Mail test, Newsletter, Telegram notifications, WhatsApp notifications |
| **Users** | 3 | Duplicate accounts and merge, User invitations, Log in as |
| **AI** | 2 | Researchers' questions bot, Initial editorial screening assistant |
| **Hosting** | 1 | cPanel integration |
| **Fees** | 1 | Fees and invoices |

## A closer look

### Know when something is wrong

- Compares every OJS file with the official release.
- Scans for web shells, injected code and files in places where OJS never keeps code.
- Watches for changed files and new administrator accounts.
- Adds two-step sign-in, and a lock on plugin installation.
- Reads error logs and points to the plugin or setting behind a fault.

![Site health result: 18,422 files match the official release](images/site-health.png)

### See what each submission is waiting for

Overdue reviews, submissions without an editor and decisions that are due appear in one list. There are also reviewer suggestions, reviewer certificates and editorial reports.

![The Needs attention list, with overdue reviews at the top](images/needs-attention.png)

### Check manuscripts and publish

- Reference checks against Crossref, including retracted references.
- Comparison with published papers, using open data.
- Technical checks before review.
- DOI and Crossref health, and Google Scholar readiness.
- Word to HTML and JATS XML.
- A readiness report for indexes such as DOAJ and Scopus. It is our own estimate, not an evaluation by those services.

![Indexing readiness for a demo journal, with the missing items listed](images/indexing-readiness.png)

### Work in Arabic and other right-to-left languages

The interface is in Arabic and English. There is Arabic-aware search, support for bilingual metadata, and fixes for right-to-left pages.

![The same overview page in Arabic](images/manager-overview-ar.png)

<details>
<summary>More screenshots</summary>

**Submissions page with status cards**

![Submissions page with counts of active, unassigned, in review and published items](images/submissions.png)

**Editorial reports**

![Editorial reports with submissions, decisions and review times](images/editorial-reports.png)

**Article page in one of the reader themes**

![Article page with article information, metrics and citation formats](images/article-page.png)

</details>

All screenshots come from a test site running OJS 3.4.0-13 and OJS Manager 1.85.2. The journal, people and articles in them are invented.

## Why it exists

It grew out of running several journals on shared hosting, where the same problems kept returning: updates without command-line access, no simple way back when one fails, little warning when files change or mail stops, and many editorial checks done by hand.

## Compatibility

| OJS | Status |
|---|---|
| 3.3 | The update wizard and maintenance tools are supported. Some editorial features need 3.4. |
| 3.4 | The most complete support. |
| 3.5 | Maintenance, update and security tools work. **Eight tools inside the submission page do not appear yet:** manuscript checks, AI editorial assistant, tasks, reference style, decision draft, citation integrity, response to reviewers and editorial insights. |

It needs PHP 8.0 or later and MySQL or MariaDB.

## Limits you should know

- It lowers risk, but it cannot guarantee security. The scanner looks for known patterns and for differences from the official release, so it can miss something new.
- Try it on a copy of your site first, and keep your own backups.
- The cPanel integration has been tested mainly against a simulated cPanel server.
- The AI and similarity results are aids for an editor. They do not decide anything.

## Your data

OJS Manager asks before it sends any site report to the developer. Until you answer, it sends none. Licence checks and signed updates do contact the developer's server. Tools that use an outside service, such as Crossref, OpenAlex or an AI provider, send it what that check needs. AI tools are off until you add your own key.

## Price and licence

There is a free basic plan, which includes the security scan and two-step sign-in, and there are paid plans for the advanced tools. The software is distributed under the GNU GPL v3, and everyone who receives a copy receives its source code. The text and images on this page are © Dr. Aziz I. Abdulla.

## Try it, or tell us what is missing

- **Live demo:** in preparation. This page will link to it.
- **Test copy:** a small number of journals can [ask to test it](../../issues/new?template=test-request.yml).
- **Feedback:** [share an idea or a doubt](../../issues/new?template=feedback.yml). These three questions help most:
    1. Which maintenance task costs you the most time in OJS?
    2. Which of these tools would help your journal most?
    3. Does any of them repeat something that OJS 3.5 or an existing plugin already does well?

Issues here are public. Please do not post passwords, e-mail addresses, manuscripts or details of a security problem. For security, see [SECURITY.md](SECURITY.md).

---

**بالعربية:** مدير OJS إضافة مستقلة تضم أكثر من 100 أداة لمجلات OJS، وفي مقدمتها تحديث OJS من المتصفح مع بروفة على نسخة ونسخة احتياطية وإمكانية التراجع، طوّرها الدكتور عزيز ابراهيم عبدالله. هذه الصفحة للتعريف وجمع الملاحظات، ولا تحتوي على كود أو ملفات للتنزيل. يمكنك كتابة ملاحظتك بالعربية.
