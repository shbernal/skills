---
name: explore-github
description: Survey the open-source ecosystem, plus a short look at commercial products, for what already does what the user describes, searched live rather than recalled, then judge the user's idea against what exists. Use when asked to explore what exists for a project doing X and Y, before building or choosing a tool.
argument-hint: for a project doing <X and Y>
disable-model-invocation: true
---

Explore the ecosystem for: $ARGUMENTS

The user wants to build this or to use it, and wants to know what already exists.
Your training data is the starting point, not the answer: projects appear, die and get
renamed after your cutoff, and the useful ones often have names that say nothing about
what they do. Everything you report comes from a live check, made today.

Use the GitHub CLI (`gh`) and web search, and whatever else reaches a source: package
registries, GitLab, Codeberg, distro repos. GitHub is the main place to look but not the
only one. `references/search-playbook.md` has the queries and the vetting fields.

## 1. Pin down the ask

From the request, work out:

- **Build or use.** If it is not clear, assume both and cover both.
- **The capabilities**, split into the core (without it, a project is not a match) and
  the extras.
- **Constraints**: language, license, self-hosted or SaaS, platform, scale, offline.
- **The field's own vocabulary.** The user's words are often not the ones the field
  uses ("read-it-later", "ETL", "headless CMS", "TUI"). Find the established terms
  before searching, or the search misses the projects that matter.

Ask one short question only if the core capability is ambiguous. Otherwise state your
reading in one line and go.

## 2. Search wide

Search with several phrasings per capability, in the user's words and the field's.
Do not stop at the first good hit.

- **Search descriptions and READMEs, not only names.** Run
  `gh search repos ... --match description,readme`. A project called `karakeep` is a
  bookmark manager; a name search for "bookmark" misses it.
- **Snowball.** For each strong hit, read its topics and search them (spelling variants
  too: `bookmark-manager`, `bookmarks-manager`). Read its README for "Alternatives",
  "Comparison" or "Inspired by" sections, and check whether it appears in an awesome-list.
- **Off GitHub.** Look at GitLab, Codeberg, sourcehut, foundation projects (Apache, CNCF,
  GNOME, KDE), the package registries of the likely language, and web search
  ("X alternative", "self-hosted X", Hacker News, r/selfhosted, alternativeto.net).
- **Adjacent tools.** A feature, a plugin or an extension point of something established
  (an editor, a database, a workflow engine) is often the real answer, and it never shows
  up under the user's project description.
- **Commercial.** Name the main products and what they cost, to map the space. Keep it
  short: the focus is open source.

## 3. Vet the candidates

Open every candidate you intend to report, rather than trusting the search snippet:
README, the topics, the latest release, the last push, archived or not, the license,
stars as a rough signal only. Check that the project does the core capabilities rather
than mentions them. Say when a project is dead, a demo, or one person's weekend repo.

## 4. Judge the idea

The user asked for a critical view, so give one, plainly, even if it is unwelcome.

- **A mature project already does it**: say so, name it, and say what building again
  would cost compared with using it or contributing to it.
- **It is a feature, not a project**: say which tool it belongs in, and whether that tool
  takes plugins or contributions.
- **Ill-conceived**: the hard part is somewhere the user did not mention, the premise
  misreads how the field works, or the use case does not need software. Say which.
- **The gap is real**: say so too, and say what exactly is missing from the existing
  projects. An idea is not weak because it resembles something else; it is weak when it
  adds nothing to it.

Back each judgment with the project or fact that supports it. No flattery, no hedging
into mush.

## 5. Report

1. **Verdict** in two or three sentences: does this exist, and should the user build,
   use, contribute or rethink.
2. **Open-source landscape**: a table of the strongest 5 to 10 projects, closest first,
   with columns name (linked), what it does in a line, how it matches the core, language,
   license, activity (last release or push), stars.
3. **Notable misses**: projects that look related and are not, in a line each, so they
   are not re-suggested.
4. **Commercial**: a few lines, product and price model.
5. **Gaps and recommendation**: what nothing covers, and the next step.

Mark anything you could not verify as unverified. Give the date of the survey.
