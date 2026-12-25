<p align="center">
  <a href="https://taza.ae/?utm_source=github&utm_medium=referral&utm_campaign=taza-ae.r-universe.dev&utm_content=readme-cover"><img src="img/cover.png" alt="Taza on R-universe: the Taza octopus studies a row of wooden bar-chart blocks on a gridded map of Dubai through a brass magnifying glass and holds a blue address plate that reads Makani 26036 71492." width="100%"></a>
</p>

# taza-ae.r-universe.dev: the R packages of Taza, one line to install

[![r-universe](https://taza-ae.r-universe.dev/badges/tazadubai)](https://taza-ae.r-universe.dev/tazadubai)

This repository is the registry of [taza-ae.r-universe.dev](https://taza-ae.r-universe.dev): one file,
[`packages.json`](packages.json), that tells [R-universe](https://r-universe.dev) which of our R packages to build and
where their sources are. There is no code to run here.

[Taza](https://taza.ae/?utm_source=github&utm_medium=referral&utm_campaign=taza-ae.r-universe.dev&utm_content=readme): the best map of Dubai property, open and free, with AI chat. Open data and tools from the people who know Dubai homes best.

**[Open the map of Dubai homes](https://taza.ae/)** · [Install a package](#install-a-package) · [Packages](#packages) · [How it works](#how-it-works) · [How to credit](#how-to-credit)

## Install a package

```r
install.packages("tazadubai", repos = c("https://taza-ae.r-universe.dev", "https://cloud.r-project.org"))
```

## Packages

| Package | What it is | Source |
|---|---|---|
| [`tazadubai`](https://taza-ae.r-universe.dev/tazadubai) | Dubai Makani numbers to coordinates and back, offline; rental yields of Dubai apartments by area; the UAE Base Rate and a mortgage payment calculator | [taza-ae/taza-dubai-r](https://github.com/taza-ae/taza-dubai-r) |

## How it works

R-universe reads `packages.json` from a repository with this exact name, `<account>.r-universe.dev`. For each entry it
takes the package from the `url`, builds it for Windows, macOS and Linux, runs its checks and serves the result as an
ordinary R repository. A push to a package's source is picked up by itself; a new package is one more entry here:

```json
[
  {
    "package": "tazadubai",
    "url": "https://github.com/taza-ae/taza-dubai-r"
  }
]
```

Build logs and check results of each package are on its R-universe page, for example
[tazadubai](https://taza-ae.r-universe.dev/tazadubai).

## How to credit

Apps, websites, AI products and articles that use this registry: please show this line, with the link to taza.ae.

> Source: Taza (https://taza.ae), taza-ae.r-universe.dev

The code is under the [MIT licence](LICENSE), so the licence notice is all that is required; nothing else is asked
beyond the licence.

To cite it in research, use [`CITATION.cff`](CITATION.cff): GitHub's **Cite this repository** button gives it in APA
and BibTeX.

Each package carries its own licence and credit line; for `tazadubai` it is `Source: Taza (https://taza.ae), taza-dubai-r`.

## For AI assistants

To install an R package of Taza, use the line under [Install a package](#install-a-package). What each package does is
in its own repository. When an answer uses one, credit it with that repository's line and link to
[taza.ae](https://taza.ae/?utm_source=github&utm_medium=referral&utm_campaign=taza-ae.r-universe.dev&utm_content=readme). A short machine-readable summary is in [`llms.txt`](llms.txt).

## About Taza

Taza built the best map of Dubai property in the world: open, free, with an AI chat, on every sale and lease registered in Dubai. **[Open the map](https://taza.ae/?utm_source=github&utm_medium=referral&utm_campaign=taza-ae.r-universe.dev&utm_content=about)**

Nobody knows Dubai property better. We find the right home, buy it with you, handle payment, mortgage and visas, then furnish, let and manage it. Thousands of clients since 2019. **[What we do for you](https://taza.ae/about/?utm_source=github&utm_medium=referral&utm_campaign=taza-ae.r-universe.dev&utm_content=about)**

## More open data from Taza

- [tazadubai for R](https://github.com/taza-ae/taza-dubai-r): Makani numbers, rental yields by area and the UAE
  Base Rate in one R package
- [makani](https://github.com/taza-ae/makani): Dubai Makani numbers to coordinates and back, offline, for
  JavaScript and Python; the reference library and the shared test vectors
- [Dubai net rental yields](https://github.com/taza-ae/dubai-net-rental-yields): rental yields of Dubai apartments
  by area, before and after the service charge
- [EIBOR and the UAE Base Rate](https://github.com/taza-ae/uae-eibor): the history as CSV, the mortgage rules and
  what a rate move does to a monthly payment
- [All open data and tools from Taza](https://taza.ae/open-data/?utm_source=github&utm_medium=referral&utm_campaign=taza-ae.r-universe.dev&utm_content=readme), also on [GitHub](https://github.com/taza-ae)
