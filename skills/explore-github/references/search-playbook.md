# Search playbook

Queries for each source, and the fields to vet a candidate on. Swap `<terms>` for one
phrasing at a time; run several.

## GitHub (`gh`)

```bash
# Description and README, not only the name: catches projects with opaque names
gh search repos "<terms>" --match description,readme --sort stars --limit 20 \
  --json fullName,description,stargazersCount,pushedAt,isArchived,language

# By topic. Try the spelling variants: singular/plural, hyphenated or not
gh search repos --topic <topic> --sort stars --limit 20 --json fullName,description,stargazersCount
gh api 'search/topics?q=<word>' -q '.items[].name'       # which topic spellings exist

# Narrow when the constraints call for it
gh search repos "<terms>" --language rust --license mit --updated '>2025-01-01'

# Curated lists for the domain
gh search repos "awesome <domain>" --sort stars --limit 5
```

Vet a candidate in one call:

```bash
gh repo view <owner>/<repo> --json description,repositoryTopics,latestRelease,pushedAt,\
stargazerCount,isArchived,homepageUrl,licenseInfo \
  -q '{d:.description,t:[.repositoryTopics[].name],rel:.latestRelease.publishedAt,
       push:.pushedAt,stars:.stargazerCount,archived:.isArchived,home:.homepageUrl,
       license:.licenseInfo.spdxId}'
gh repo view <owner>/<repo>               # renders the README
```

`licenseInfo.spdxId` can come back null or `NOASSERTION` for a real license; read the
LICENSE file before calling a project unlicensed.

## Off GitHub

No auth needed for any of these:

```bash
curl -s "https://gitlab.com/api/v4/projects?search=<term>&order_by=star_count&per_page=20" \
  | jq -r '.[]|"\(.star_count)\t\(.path_with_namespace)\t\(.description)"'
curl -s "https://codeberg.org/api/v1/repos/search?q=<term>&sort=stars&order=desc&limit=20" \
  | jq -r '.data[]|"\(.stars_count)\t\(.full_name)\t\(.description)"'
curl -s "https://registry.npmjs.org/-/v1/search?text=<terms>&size=20" \
  | jq -r '.objects[].package|"\(.name)\t\(.description)"'
curl -s -A explore-github "https://crates.io/api/v1/crates?q=<terms>&per_page=20" \
  | jq -r '.crates[]|"\(.downloads)\t\(.name)\t\(.description)"'
# Show HN posts and discussions, often with "how does it compare to X" threads
curl -s "https://hn.algolia.com/api/v1/search?query=<terms>&tags=story&hitsPerPage=20" \
  | jq -r '.hits[]|"\(.points)\t\(.title)\t\(.url)"'
```

Codeberg throttles its search API at busy times: a plain-text HTTP 429 instead of JSON
makes `jq` fail. Fall back to web search (`site:codeberg.org <terms>`) then.

PyPI and pkg.go.dev have no usable search API; go through web search
(`site:pypi.org <terms>`, `site:pkg.go.dev <terms>`). sourcehut and the foundations
(Apache, CNCF landscape, GNOME, KDE) are also best reached by web search.

## Web search

Phrasings that surface what code search misses:

- `<category> alternative`, `open source alternative to <commercial product>`
- `self-hosted <category>`, `<category> comparison <year>`
- `site:alternativeto.net <product>`, `site:reddit.com/r/selfhosted <category>`
- `site:news.ycombinator.com <terms>`

Commercial products: the vendor's pricing page is the source for the price model.

## Reading the signals

- **Activity**: last release and last push matter more than stars. A finished,
  stable tool can push rarely; a project with open bug reports and no answers for a
  year is dead.
- **Stars**: rough, inflated by hype and by age. Compare within a field, not across.
- **Bus factor**: one contributor is a risk to note, not a disqualifier.
- **Scope check**: a README listing a feature is not the feature. For the core
  capability, look for docs, an example or an issue showing it in use.
- **Forks and renames**: a dead project often lives on as a fork or under a new name.
  Check the README banner and the most-starred forks before calling it dead.
