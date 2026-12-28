# Pager Add-on Specification

**Add-on format:** 1 (in use) · **Catalog format:** 1 (draft)

[Pager](https://github.com/Soundcheck-Labs/pager) is a writing studio for novelists. An add-on gives it color themes, streak icons, word lists or templates made by someone else. This document defines:

- **[Part 1: The add-on file](#part-1-the-add-on-file)**, for people making add-ons and programs reading them. Pager supports this today.
- **[Part 2: The catalog](#part-2-the-catalog)**, for the public repository that lists add-ons and feeds the marketplace. This is a draft and Pager doesn't read it yet.

**Must** marks a requirement and **should** a strong recommendation. A *reader* is any program that loads an add-on, such as Pager.

## Principles

1. **Data, never code.** An add-on can't run anything, see a book or go online.
2. **One readable file.** A writer can make one without being a programmer.
3. **Nothing changes by surprise.** People see what's inside before adding or updating an add-on.
4. **The writing stays.** Removing an add-on never removes anything written with it.

---

# Part 1: The add-on file

An add-on is one [YAML 1.2](https://yaml.org/spec/1.2.2/) file named `pager.yaml`, saved as UTF-8 and no larger than 256 KB.

To share one directly, put it at the top level of a public Git repository. People paste the repository's `https://` address into **Settings → Add-ons**. Pager reads the newest commit on the default branch and ignores every other file.

## A small, complete add-on

```yaml
format: 1
name: Moonlit
author: Your name
description: A quiet blue theme for writing at night.
themes:
  - name: Moonlit
    colors:
      background: "#161c2c"
      page: "#1c2438"
      text: "#dfe4f0"
      accent: "#9db8ff"
```

Pager can also write this file for you: the theme maker and the icon painter both have **Save a copy to share**.

## Top level

| Key | Required | Value |
|---|---|---|
| `format` | yes | The number `1` |
| `name` | yes | 1–60 characters |
| `author` | no | Up to 80 characters |
| `description` | no | Plain text, up to 400 characters |
| `themes` | no | Up to 30 [color themes](#color-themes) |
| `icons` | no | Up to 50 [streak icons](#streak-icons) |
| `checks` | no | Up to 30 [word lists](#word-lists) |
| `templates` | no | Up to 50 [templates](#templates) |

Every item in these lists has a `name` of 1–60 characters. Names must be unique within their list. Keep them the same between updates, because a person's chosen theme or icon is remembered by name.

## Color themes

| Key in `colors` | Required | Used for |
|---|---|---|
| `background` | yes | The area around the page |
| `page` | yes | The page itself |
| `text` | yes | Words |
| `accent` | yes | Buttons and links |
| `sidebar` | no | The side panel |
| `quiet` | no | Small notes |
| `lines` | no | Borders and dividers |

- A color is `#` and six hexadecimal digits. It must be in quotes, because YAML treats an unquoted `#` as a comment.
- The reader works out any optional color that's left out. It decides whether a theme is light or dark from `page`.
- `text` should have a [WCAG contrast ratio](https://www.w3.org/TR/WCAG22/#dfn-contrast-ratio) of at least 4.5 against both `page` and `background`. `accent` should have at least 3 against both.

## Streak icons

A streak icon appears beside a writer's count of days in a row. It's a small picture typed in letters, one per square.

```yaml
format: 1
name: Heart
icons:
  - name: Heart
    colors:
      r: "#c9523a"
    picture: |
      .rr.rr.
      rrrrrrr
      .rrrrr.
      ..rrr..
      ...r...
```

- `colors` gives each letter a color. A "letter" is any single character except a space or a dot. Capitals and small letters are different.
- In `picture`, a dot or a space is an empty square. Start rows with dots instead of spaces, because YAML uses leading spaces for structure.
- A picture must be at most 32 squares wide, 32 tall and 2,000 characters in all. It must have at least one filled square, and every letter in it must be in `colors`.
- The reader centers the picture in a square.

## Word lists

Pager's Review points out these words and phrases when it finds them.

```yaml
format: 1
name: Filter words
checks:
  - name: Filter words
    category: style
    words: [noticed, realized, seemed to]
```

| Key | Required | Value |
|---|---|---|
| `name` | yes | Shown in the note, so say what the list is for |
| `category` | no | `repetition`, `clarity` or `style` (the default) |
| `words` | yes | 1–500 words or phrases, each up to 80 characters |

- Only whole words match. Capitals don't matter, curly and straight quotes count as the same, and any spacing between the words of a phrase is accepted.
- Other forms don't match. To catch both `notice` and `noticed`, list both.
- Entries are plain text, not patterns.
- The reader writes the note. A list can't supply its own message or suggest replacements.

## Templates

A template is a starting point for a new planning page. The page takes the template's name as its title.

```yaml
format: 1
name: Story starters
templates:
  - name: Three-act outline
    for: notebook
    text: |
      Act one

      What breaks the ordinary day?
  - name: Reluctant hero
    for: character
    fields:
      role: Pulled in against their will
```

| `for` | What to fill in |
|---|---|
| `notebook` | `text` |
| `research` | `text` |
| `character` | `fields`: any of `role`, `wants`, `description`, `history` |
| `place` | `fields`: any of `description`, `mood`, `details` |

`text` can be up to 20,000 characters, and each field up to 5,000. Readers ignore fields they don't know.

## Rules for readers

A reader must:

- Check the whole file before using any of it, and reject it all if any part breaks a rule.
- Ignore keys it doesn't know.
- Refuse a file whose `format` is higher than it supports, and say that a newer version of the app is needed.
- Treat every value as plain text, never as HTML, a script, a command, a file path or an address to open.
- Show the name, the author, where it came from and what it contains before adding or updating it.
- Update only when the person agrees.
- Download only over `https://`, or from a folder the person picks. It must not offer sign-in details, and must not unpack or run anything else in the repository.
- Limit the download. Pager stops at 50 MB.

## Changing the format

| Change | New format number? |
|---|---|
| Add an optional key, or a new top-level list such as `sounds` | No. Older readers ignore it. |
| Add a value to an existing choice, such as another `for` or `category` | **Yes.** Older readers reject the whole file. |
| Require something new, raise a limit, or change what a key means | Yes |

To try out an idea before it's part of the format, start its key with `x-`, such as `x-sounds`. Readers ignore these, and this specification will never define one.

---

# Part 2: The catalog

> **Draft.** Nothing in this part is built yet, so it can still change freely.

The catalog is a public Git repository holding a reviewed copy of every listed add-on. The marketplace in Pager is a view of it. There's no server and no account.

The catalog keeps copies rather than links, so that:

- What was reviewed is exactly what people get.
- A listing still works if its author's repository disappears.
- Authors can contribute one file without running a repository.

## Layout

```text
spec.md
README.md
index.json              made by a script, never edited by hand
addons/
  moonlit/
    listing.yaml        about the add-on
    pager.yaml          the add-on itself (Part 1)
```

The folder name is the add-on's **id**. It must be 3–40 characters of `a`–`z`, `0`–`9` and single hyphens, starting and ending with a letter or digit. An id never changes and is never reused, even after its add-on is withdrawn.

## listing.yaml

```yaml
listing: 1
maintainers: [your-github-name]
license: CC-BY-4.0
language: en
tags: [dark, calm]
source: https://github.com/someone/moonlit
```

| Key | Required | Value |
|---|---|---|
| `listing` | yes | The number `1` |
| `maintainers` | yes | 1–5 GitHub usernames allowed to approve changes |
| `license` | yes | An [SPDX license identifier](https://spdx.org/licenses/) that allows sharing copies |
| `language` | no | A [BCP 47](https://www.rfc-editor.org/info/bcp47) tag such as `en` or `pt-BR`, for word lists and templates |
| `tags` | no | Up to 5, following the same spelling rules as an id but 2–20 characters |
| `source` | no | The `https://` address of the add-on's own repository |
| `withdrawn` | no | Why it was withdrawn, up to 200 characters. Its presence withdraws the add-on. |

The name, author and description come from `pager.yaml` and aren't repeated here.

## index.json

A script builds this file from the folders, and it's what Pager reads first. The same folders must always produce the same file, with add-ons sorted by id.

```json
{
  "catalog": 1,
  "addons": [
    {
      "id": "moonlit",
      "name": "Moonlit",
      "author": "Your name",
      "description": "A quiet blue theme for writing at night.",
      "license": "CC-BY-4.0",
      "language": "en",
      "tags": ["dark", "calm"],
      "source": "https://github.com/someone/moonlit",
      "contains": { "themes": 1, "icons": 0, "checks": 0, "templates": 0 },
      "file": "addons/moonlit/pager.yaml",
      "sha256": "<64 hexadecimal digits>"
    }
  ],
  "withdrawn": [
    { "id": "old-addon", "reason": "The author asked for it to be removed." }
  ]
}
```

- `sha256` is the SHA-256 of the exact bytes of `pager.yaml`. A different value means there's an update, so add-ons need no version numbers.
- Optional values that weren't given are left out.
- A withdrawn add-on appears only in `withdrawn`.

## How Pager syncs

1. When the person opens the marketplace or asks to refresh, download the newest commit of the catalog over `https://`.
2. Read `index.json`. If `catalog` is higher than Pager supports, say that a newer Pager is needed.
3. Keep the last good copy, so that browsing works offline.
4. When an add-on is chosen, read its `file`, check the `sha256`, then apply every rule in Part 1. If either check fails, don't add it. `file` must be exactly `addons/<id>/pager.yaml`.
5. Remember the catalog's address, the id and the `sha256` of each add-on added from it.
6. On later syncs, offer an update when the `sha256` differs.
7. If an installed add-on has been withdrawn, say so and give the reason. Leave the choice to remove it with the person.

Syncing only downloads. Pager must not send the person's name, books, searches or installed add-ons. The catalog's host can still see an ordinary download request, including its network address.

## Adding or updating a listing

1. Open a pull request that adds or changes one folder in `addons/`. Leave `index.json` alone.
2. Automatic checks run.
3. Someone who looks after the catalog reviews it. For an update, one of the listed maintainers must also have written or approved it.
4. After it's merged, a script rebuilds `index.json`.

### Automatic checks

- Both files follow this specification, and the folder holds nothing else.
- The id is valid and has never belonged to another add-on.
- The add-on contains at least one theme, icon, word list or template.
- Names are unique within each list.
- Themes meet the contrast levels in Part 1. These are recommendations for add-ons shared directly, but required here.

Pull requests come from strangers. Checks must treat their files only as data and run without access to secrets.

### Review

Reviewers confirm that the add-on:

- Does what its name and description say.
- Is the contributor's to share, under the license given.
- Doesn't pretend to come from another person, company or Pager itself.
- Contains no harassment, hate, private information or advertising.

## Withdrawing an add-on

Add `withdrawn` to its `listing.yaml` and keep the folder, so the id stays taken. If the content itself must go, such as after a copyright complaint, delete `pager.yaml` too. An older copy remains in the Git history unless that's cleaned separately.

An author can ask for this at any time. Catalog maintainers can do it when an add-on breaks these rules.

---

# Still to decide

| Question | Starting suggestion |
|---|---|
| What license covers this specification and the catalog's own scripts? | Choose before accepting contributions |
| Who reviews listings, and how do people report one? | Repository maintainers, through GitHub issues, with a private address for sensitive reports |
| Can people use other catalogs? | Yes, later, by pasting an address. The format already allows it. |
| How do people preview an add-on? | Pager draws themes and icons from the file, so no screenshots are needed |
| Ratings, download counts, payments? | Leave out. Each needs a server or an account. |
| What kinds could come next? | Export styles, name lists, writing prompts and plot structures, all as data |
| Will add-ons ever contain code? | Not in this format. It would need its own specification and security design. |
