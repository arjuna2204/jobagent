# Job Agent

**Find fresh, entry-level roles at the companies you care about. Runs on your own computer. Your data stays with you.**

Job Agent checks the public job boards of hundreds of companies (Greenhouse, Lever, Ashby, Workday and more). It keeps only the postings that fit your roles, cities and experience level, and gives you a clean shortlist with direct apply links. It also remembers what you've applied to, so the same job never shows up twice.

Built by [Arjun Agarwal](https://iamarjunagarwal.com/jobagent).

---

## Why run it locally

- **Private by design.** Your resume, criteria and application history never leave your machine. Nothing is uploaded and there are no accounts.
- **No setup cost.** Python 3 only, with no packages to install.
- **Yours to tune.** Every filter is a plain setting in `config.json`.

## Quickstart (5 minutes)

You need **Python 3.10+**. Check with `python3 --version`.

```bash
git clone https://github.com/arjuna2204/jobagent.git
cd jobagent

python3 finder.py detect   # one-time: works out which job board each company uses
python3 finder.py poll     # checks every company for new matching roles
```

Open **`data/open_matches.csv`** in Excel or Google Sheets. That's your shortlist: company, title, location, posted date and a direct link to apply.

The first run creates `config.json` from `config.example.json`. Edit it to match what you're looking for, then run:

```bash
python3 finder.py rescore  # re-applies your new filters to everything already found
```

## Daily use

| Command | What it does |
|---|---|
| `python3 finder.py poll` | Check all companies for new matches |
| `python3 finder.py export` | Rebuild the shortlist CSV |
| `python3 finder.py add "Ramp" "Mercury"` | Add companies by name (board found automatically) |
| `python3 finder.py add --url https://jobs.ashbyhq.com/somecompany` | Add a company from its careers link |
| `python3 finder.py import-urls links.txt` | Pull companies out of any text file of job links |
| `python3 finder.py check-links links.csv` | Check a CSV of job links: still open? posted when? years asked? |
| `python3 finder.py applied "Company" "Job title"` | Log a job you applied to, so it's never shown again |
| `python3 finder.py applied --list` | See everything you've applied to |
| `python3 finder.py discover --commoncrawl` | Find new companies from the public Common Crawl archive |

## Settings (`config.json`)

| Setting | Meaning |
|---|---|
| `title_include` / `title_exclude` | Words a job title must / must not contain |
| `locations`, `location_exclude`, `remote_ok` | Where you want to work |
| `location_priority` | Cities sorted to the top of the shortlist |
| `max_age_days` | Only postings newer than this (default 7) |
| `max_years_required` | Skip postings that ask for more experience than this |
| `industry_keywords`, `industry_min_hits` | Keep only companies in your industry (e.g. finance/fintech) |
| `brave_api_key` | Optional, for `discover --search` |

The example config targets entry-level finance, fintech and go-to-market roles in major US cities and London. Swap in your own titles, cities and industry words for any field.

## Applying

Job Agent finds and organizes. **You stay in control of every application.**

1. Open the shortlist and pick the roles you want.
2. Copy `profile/answers.example.md` to `profile/answers.md` and fill in your standard answers (work authorization, links, short "why this company" notes). The `profile/` folder is git-ignored, so it stays private.
3. Apply from the direct links, or use a browser AI assistant to fill forms from your answers file. Review every form before you submit it.
4. Log each one with `python3 finder.py applied "Company" "Title"`.

## Run it on a schedule (optional)

`.github/workflows/jobagent.yml` runs `poll` twice a day in **your own private copy** of this repo, using GitHub Actions. Make a private repository, push this code to it, and enable Actions. Results are saved back to your repo. Don't do this on a public fork, because your shortlist and applied list would be public.

## Good-citizen rules built in

- Uses only public job-board APIs, with modest request rates.
- Never applies twice to the same job.
- Doesn't touch CAPTCHAs, logins or verification steps. Those are always yours.
- Respect each company's own application limits.

## Privacy

Everything Job Agent creates lives in `data/` and `profile/` on your computer. Both are git-ignored. No analytics, no telemetry, no server.

## License

MIT. See [LICENSE](LICENSE). Provided as-is. Job postings belong to their employers. Check each listing on the employer's site before applying.
