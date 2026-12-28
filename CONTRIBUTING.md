# Contributing

Thanks for helping out. This repository records Puget Sound Energy (PSE) outage data with
[Git scraping](https://simonwillison.net/2021/Mar/5/git-scraping/): a scheduled GitHub Actions
workflow fetches PSE's public outage list about every 20 minutes and commits it to
`outages.json`. The commit history is the dataset.

## How to propose a change

1. Fork the repository and create a branch from the latest `main`.
2. Make your change and open a pull request against `richardsondev/pse-outages:main`.
3. Describe what the change does, why, and how you tested it. Screenshots help for anything
   visual.

The maintainer squash-merges pull requests.

## Keep `outages.json` out of your pull request

The scraper commits to `main` several times an hour, so your branch will fall behind quickly.
That is expected and does not need fixing. To avoid merge conflicts:

- Don't edit, reformat or regenerate `outages.json`.
- If your branch changed it, restore the upstream copy before you open the pull request:

  ```sh
  git fetch https://github.com/richardsondev/pse-outages.git main
  git checkout FETCH_HEAD -- outages.json
  ```

The scrape workflow only runs in `richardsondev/pse-outages`. In a fork it is skipped, so it
won't commit data to your branches even if you turn on Actions there.

## Pull requests from forks

GitHub asks the maintainer to approve any workflow run for a pull request from a fork.
A short wait before checks run is normal.

## Ideas that fit well

- Tools or pages that read `outages.json` or its history: maps, charts, summaries.
- Changes that make the scraper more reliable.
- Documentation fixes.

If the change is large, please open an issue first so we can agree on the approach.

## Data and branding

- The data belongs to PSE. See [LICENSE.md](LICENSE.md) and PSE's terms at
  <https://www.pse.com/pages/legal>.
- This project is not affiliated with PSE. Don't use PSE's logos or styling, or present anything
  here as an official PSE service. Link to the
  [official outage map](https://www.pse.com/outage/outage-map) as the source of truth.

## License

Code you contribute is released under the MIT License in [LICENSE.md](LICENSE.md).
