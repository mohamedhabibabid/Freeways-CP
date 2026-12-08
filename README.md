# Competitive Programming Resources

A curated library of resources and study materials for learning competitive programming (CP). This document explains how the library is organized, how to use it, and how to add resources so the collection remains easy to browse and maintain.

## Contents

- [What is in this repository](#what-is-in-this-repository)
- [Library layout](#library-layout)
- [Featured platforms](#featured-platforms)
- [Featured books](#featured-books)
- [YouTube channels](#youtube-channels)
- [How to use the library](#how-to-use-the-library)
- [Adding a resource](#adding-a-resource)
- [Recommended study path](#recommended-study-path)
- [Resource notes template](#resource-notes-template)
- [Curation guidelines](#curation-guidelines)

## What is in this repository

The repository is the index and home for CP learning materials. The category indexes link to platforms, books, and channels; the collection is a practical starting list, not an endorsement of every item.

| Location | Intended contents | Current state |
| --- | --- | --- |
| `Resources/Books/` | Book notes, reading lists, and locally stored materials that may be redistributed | Index available |
| `Resources/Youtube-Channels/` | YouTube channel and playlist notes, links, and viewing recommendations | Index available |
| `Resources/Platforms/` | Practice platforms and contest sites | Index available |

Only add copies of materials when their license permits redistribution. For copyrighted books, prefer a short bibliographic record and a link to a legitimate publisher or library listing instead of committing a copy.

## Library layout

Keep the existing folders for their stated resource types. Each category has a `README.md` index. A resource record can be a Markdown file named for the resource, for example:

```text
Resources/
  Books/
    README.md
    cp-algorithms-notes.md
  Youtube-Channels/
    README.md
    channel-name.md
  Platforms/
    README.md
```

As the collection grows, additional folders may be introduced for distinct formats such as `Courses`, `Problem-Platforms`, or `Articles`. Keep each resource in one natural home and link to it from indexes rather than duplicating records.

## Featured platforms

See [`Resources/Platforms/README.md`](Resources/Platforms/README.md) for Codeforces, AtCoder, USACO, CSES, and LeetCode, plus structured resources such as the TLE Eliminators CP-31 sheet, the Ultimate Topic List, USACO Guide, and CP-Algorithms.

## Featured books

See [`Resources/Books/README.md`](Resources/Books/README.md) for Antti Laaksonen's *Competitive Programmer's Handbook* and Steven and Felix Halim's *Competitive Programming 3 (CP3)*, including edition and access notes.

## YouTube channels

See [`Resources/Youtube-Channels/README.md`](Resources/Youtube-Channels/README.md) for Coding BeTounsi and international channels including Errichto, William Lin, Colin Galen, and SecondThread. Channel recommendations are subjective; use the notes to choose by language, level, and format.

## How to use the library

1. Choose a topic or skill you want to improve, such as implementation, graph algorithms, or contest strategy.
2. Browse the relevant category index, or search the repository for the topic name.
3. Read the resource record before starting. It should tell you the intended level, useful sections, prerequisites, and any caveats.
4. Pair passive study with implementation and practice problems. Record useful exercises or takeaways in your own notes; a resource listing is not a substitute for practice.
5. Check links and version information before relying on a resource, especially for language references and online tutorials.

## Adding a resource

Create a concise Markdown record in the matching folder. Include enough context for another learner to decide whether and how to use it:

- **Title and creator** — use the official title and author, instructor, or channel name.
- **Link or citation** — prefer an official, stable source. For a book, include publisher and edition/year when known.
- **Format and language** — book, playlist, lecture series, article, and so on; note the spoken or written language.
- **Level and prerequisites** — beginner, intermediate, or advanced, plus any assumed programming or math background.
- **Topics** — use concrete subjects such as binary search, shortest paths, or dynamic programming.
- **How to use it** — identify useful chapters, videos, or a suggested order where possible.
- **Limitations** — mention outdated language versions, incomplete coverage, or other relevant caveats.
- **Last checked** — use an ISO date (`YYYY-MM-DD`) for online links or time-sensitive details.

After adding a record, add it to the category index (if one exists), use a descriptive filename, and check that its links work. Do not commit credentials, private course materials, or files that the contributor does not have permission to share.

## Recommended study path

This is a general sequence, not a required curriculum. Move forward when you can implement and explain the ideas, not just recognize their names.

1. **Programming fluency** — input/output, functions, arrays and strings, sorting, debugging, complexity, and using your chosen language's standard library.
2. **Core techniques** — prefix sums, two pointers, binary search, stacks and queues, greedy reasoning, and basic recursion.
3. **Fundamental data structures** — maps and sets, heaps, disjoint-set union, and range-query structures as needed.
4. **Graphs and trees** — traversals, connected components, topological ordering, shortest paths, spanning trees, and tree techniques.
5. **Dynamic programming** — state design, transitions, base cases, memoization, tabulation, and common optimization patterns.
6. **Contest practice** — solve problems regularly, upsolve problems you could not finish, and review correctness, complexity, and implementation mistakes.
7. **Advanced topics** — study specialized areas (for example, string algorithms, flows, geometry, or advanced data structures) when problem selection or goals call for them.

For each topic, a useful loop is: learn the idea, implement it from understanding, solve several problems of increasing difficulty, then revisit mistakes and edge cases.

## Resource notes template

Copy the relevant template into a new file and replace the prompts. Delete fields that do not apply.

### Book

```markdown
# Book title

- **Author(s):**
- **Publisher / edition / year:**
- **Official or library link:**
- **Language:**
- **Level:**
- **Prerequisites:**
- **Topics:**
- **Useful chapters:**
- **Notes:**
- **Last checked:** YYYY-MM-DD
```

### YouTube channel or playlist

```markdown
# Channel or playlist title

- **Creator:**
- **Channel / playlist link:**
- **Language:**
- **Level:**
- **Prerequisites:**
- **Topics:**
- **Suggested starting videos:**
- **Notes / limitations:**
- **Last checked:** YYYY-MM-DD
```

## Curation guidelines

- Prefer authoritative, understandable, and technically correct material.
- Describe what a resource covers rather than calling it “the best” without a clear reason.
- Label recommendations as opinions and explain who is likely to benefit from them.
- Preserve original titles and creator attribution; distinguish community notes from the source's own claims.
- Link to original or official pages where possible, and avoid dead or unauthorized mirrors.
- Add dates to notes about changing content. Update or flag a record when a link, edition, or recommendation becomes stale.
- Keep records focused: one resource per file when it has enough detail to benefit from its own notes; use an index for short entries.
