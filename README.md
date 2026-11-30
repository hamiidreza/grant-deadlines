# CS grant deadlines

Countdowns to research funding deadlines for computer science researchers, from the EU (ERC, MSCA, …) and Danish funders (DFF, Villum, …), with filters by region, career stage and grant type, and one-click calendar export.

Live site: https://hamiidreza.github.io/grant-deadlines/

## How it works

- `calls.yml` holds every call. It is the only file most contributors touch.
- `index.html` loads `calls.yml` in the browser and renders the countdowns. No build step.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Add or fix a call

Edit `calls.yml` and open a pull request. Only add calls that computer science researchers can apply for: calls open to all fields, or ones that explicitly cover computer science, data science, AI, security and similar. Each entry looks like this:

```yaml
- id: erc-cog-2027                 # unique, lowercase, used in links and calendar files
  title: ERC Consolidator Grant 2027
  funder: European Research Council
  region: eu                       # eu | dk
  kind: public                     # public | private
  type: individual                 # individual | consortium
  stage: [mid]                     # phd, postdoc, early, mid, senior; leave out if open to all
  deadline: 2027-01-12T17:00:00+01:00   # funder's local time with its UTC offset
  status: confirmed                # confirmed | indicative | estimated
  amount: Up to €2M for 5 years    # optional
  link: https://erc.europa.eu/apply-grant/consolidator-grant
  note: PhD defended 5–15 years before 1 January 2027.   # optional
```

Status rules:

- **confirmed**: the date appears in an official call text or work programme.
- **indicative**: the funder has published the date but marks it indicative or TBC.
- **estimated**: not announced yet; the date is a guess from previous years. Upgrade it as soon as the funder publishes.

Brussels deadlines are usually 17:00 CET (`+01:00`) in winter and 17:00 CEST (`+02:00`) in summer.

## Run locally

```sh
python3 -m http.server
# open http://localhost:8000
```

Opening `index.html` directly from disk will not work, because browsers block loading `calls.yml` from `file://`.

## Disclaimer

Dates can change. Always check the funder’s own call page before planning around a deadline.
