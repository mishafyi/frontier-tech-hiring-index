# Frontier Tech Hiring Index

A monthly count of open US roles at space, defense, AI, robotics and other frontier-tech employers, by sector, clearance and company, from [Zero G Talent](https://zerogtalent.com/?utm_source=github&utm_medium=referral&utm_campaign=hiring-index-2026-11).

| Edition | As of | Open US roles | Employers | Write-up | Data |
| --- | --- | ---: | ---: | --- | --- |
| December 2026 | 2026-12-19 | 30,992 | 1,570 | [Read](https://zerogtalent.com/blog/frontier-tech-hiring-index-2026-12?utm_source=github&utm_medium=referral&utm_campaign=hiring-index-2026-12) | [data/2026-12](data/2026-12) |
| November 2026 | 2026-11-02 | 29,998 | 1,622 | [Read](https://zerogtalent.com/blog/frontier-tech-hiring-index-2026-11?utm_source=github&utm_medium=referral&utm_campaign=hiring-index-2026-11) | [data/2026-11](data/2026-11) |

## Files

| File | One row per | Columns |
| --- | --- | --- |
| `sectors.csv` | Sector, plus `All` | `open_roles`, `employers`, `clearance_held_at_least`, `clearance_obtainable_at_least`, `open_180_days_or_more_at_least`, `open_180_days_or_more_pct` |
| `clearance.csv` | Sector and clearance level, plus `All` | `open_roles_at_least` |
| `employers.csv` | Employer | `sector`, `open_roles`, `clearance_held_at_least`, `clearance_obtainable_at_least` |

## Method

- **Source.** Postings come straight from employers' applicant-tracking systems, rechecked daily. A posting closes when the system drops it or after 72 hours unseen.
- **Measure.** Open roles on the day, a stock rather than a flow.
- **Scope.** US postings at employers, with remote US roles included. Federal postings from USAJobs and venture-capital firms' own job boards are out. Each employer, title and location counts once.
- **Clearance.** Read from each posting by an LLM parser. A named level counts as labelled, since it matches the posting's text 97% to 100% of the time. "Can be obtained after hire", "Level not named" and "Public Trust" count only when the text backs the label. A blank can mean unread, so every count is a minimum.
- **180 days.** Counted from the earliest proof a posting was up: its system's posted date, or the day we first saw it. A repost resets some systems' dates, so each share is a floor. Reported by sector, never by employer.
- **Who's missing.** Lockheed Martin, General Dynamics and L3Harris have no open postings in the data, and Northrop Grumman, Boeing and RTX show far fewer than they hire for.

- **Comparing editions.** Compare the same employers: a company can enter or leave because we started or stopped tracking it. Count xAI and Cursor with SpaceX, which bought both in 2026 and lists their jobs since December. Don't compare clearance counts between November and December: a newer parser read every posting again in between, and separates holding a clearance from obtaining one more strictly.

The write-up has the full method and limits.

## Sector corrections

Each employer has one sector from our classifier. These are corrected by hand:

- **To Space:** Apex, Axiom Space, Vantor, Voyager Space, Northwood Space, Solestial, Inflection Space Systems, World View, General Astronautics, ArianeGroup
- **To AI:** Sierra AI, Qualitate, Cerebras
- **To Robotics:** Waymo, Mind Robotics
- **To Other:** Menta, Tulip, Base Power Company, OpenGov, Sandbox VR, Kalshi, Corgi Insurance, Figma, Legion Health, Athelas, Just Appraised

## Using the data

[CC BY 4.0](LICENSE): use it for anything, with credit. Cite as: Zero G Talent, Frontier Tech Hiring Index, December 2026.
