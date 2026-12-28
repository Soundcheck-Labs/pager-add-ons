# Pager Add-on Specification

**Add-on format:** 1 · **Listing format:** 1

[Pager](https://github.com/Soundcheck-Labs/pager) is a writing studio for novelists. An add-on gives it color themes, streak icons, word lists, book templates, page templates, reminders or small scripts made by someone else. This document defines:

- **[Part 1: The add-on file](#part-1-the-add-on-file)**, for people making add-ons and programs reading them.
- **[Part 2: The catalog](#part-2-the-catalog)**, for the public repository that lists add-ons and feeds the marketplace in Pager.

**Must** marks a requirement and **should** a strong recommendation. A *reader* is any program that loads an add-on, such as Pager.

This specification may be copied and adapted under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Principles

1. **The writing is private.** No add-on can see a book or go online. Everything is plain data except a [script](#scripts), which runs boxed in and does nothing until the writer agrees to what it needs.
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

Pager can also write this file for you: the theme maker, the icon painter and your own book templates all have **Save a copy to share**.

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
| `books` | no | Up to 30 [book templates](#book-templates) |
| `templates` | no | Up to 50 [page templates](#page-templates) |
| `reminders` | no | Up to 30 [reminders](#reminders) |
| `script` | no | One [script](#scripts), up to 100,000 characters |
| `needs` | no | What the script [asks for](#what-a-script-can-ask-for) |

Every theme, icon, word list and template has a `name` of 1–60 characters. Names must be unique within their list. Keep them the same between updates, because a person's chosen theme or icon is remembered by name.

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

A theme can also change the fonts of the app itself. The writer still chooses the font they write in.

```yaml
format: 1
name: Typed
themes:
  - name: Typed
    colors:
      background: "#f3efe6"
      page: "#fbf8f1"
      text: "#2b2622"
      accent: "#8a3f2b"
    fonts:
      titles: Baskerville
      app: Typewriter
```

| Key in `fonts` | Used for |
|---|---|
| `titles` | The name on the home page, book names and headings |
| `app` | Menus, buttons, side panels and notes |

- Both are optional. Each is a font's name, up to 80 letters, digits, spaces and `. & _ -`.
- `Book`, `Clean` and `Typewriter` are the reader's own fonts and always work. Any other name must be a font on the writer's computer. If it isn't there, the reader uses its usual font.
- A theme can't bring a font file with it.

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

### Icons that grow and move

An icon can change as a streak gets longer, and each look can be animated. Add `stages`:

```yaml
format: 1
name: Seedling
icons:
  - name: Seedling
    colors:
      g: "#4d8f4a"
      b: "#8a5a3b"
    picture: |
      .g.g.
      ..g..
      bbbbb
    stages:
      - days: 0
        frames:
          - |
            .....
            .....
            bbbbb
      - days: 3
        speed: 600
        frames:
          - |
            .g...
            ..g..
            bbbbb
          - |
            ...g.
            ..g..
            bbbbb
```

| Key in a stage | Required | Value |
|---|---|---|
| `days` | yes | 0–3650. The stage shows from this many days in a row until the next one begins. |
| `frames` | yes | 1–12 pictures, shown in order and repeated |
| `speed` | no | How long each frame stays, 100–5000 thousandths of a second. The default is 500. |

- An icon can have up to 10 stages, in order, each with more days than the one before.
- Every frame follows the same rules as `picture` and uses the same `colors`.
- A streak shorter than the first stage shows no icon. Start at `days: 0` to show one before a streak begins.
- `picture` is still required. Readers that don't know about stages show it instead.
- Readers must hold still for people who ask their computer for less motion.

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

## Book templates

A book template is the start of a whole book: how it's laid out, what its parts are called, and what's already in it.

```yaml
format: 1
name: Lab manual
books:
  - name: Lab manual
    description: Experiments with a method and results.
    titles: true
    words:
      chapter: Experiment
      scene: Section
    goals:
      daily: 300
      target: 20000
    chapters:
      - title: Measuring gravity
        part: Mechanics
        scenes:
          - title: Method
            about: What will you do, step by step?
          - title: Results
            text: |
              The time to fall is $`t = \sqrt{2h/g}`$.
    pages:
      - name: Equipment
        for: notebook
        text: What needs to be on the bench?
```

| Key | Required | Value |
|---|---|---|
| `name` | yes | 1–60 characters |
| `description` | no | Up to 400 characters |
| `layout` | no | `prose` (the default) or `screenplay` |
| `titles` | no | `true` prints scene titles in the finished book. The default is `false`. |
| `words` | no | What to call a `chapter` and a `scene`, each up to 30 characters, such as `Unit` and `Lesson` |
| `goals` | no | `daily` words (up to 100,000) and a `target` for the whole book (up to 10,000,000) |
| `chapters` | no | Up to 200, in order |
| `pages` | no | Up to 50 planning pages, written as [page templates](#page-templates) |

Each chapter has a `title` of up to 200 characters, an optional `part` to group it under, and up to 100 `scenes`. Each scene has:

| Key | Required | Value |
|---|---|---|
| `title` | yes | Up to 200 characters |
| `about` | no | A note to the writer, up to 2,000 characters. It appears on the scene's card and never in the finished book. |
| `text` | no | Words already on the page, up to 20,000 characters |

- `text` is Markdown. Math is [LaTeX](https://www.latex-project.org/): put it between two `$$` lines to stand alone, or in ``$`…`$`` inside a sentence.
- A reader that doesn't know a `layout` must treat it as `prose`. That way new layouts don't break older readers.
- A template can't hold pictures.
- A book started from a template is an ordinary book. Later changes to the template never reach it.

## Page templates

A page template is a starting point for a new planning page. The page takes the template's name as its title.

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

## Reminders

A reminder is one line: when, a colon, and what to say. It shows up quietly while someone is writing.

```yaml
format: 1
name: Gentle nudges
reminders:
  - "after 500 words: Lovely start."
  - "every 45 minutes: Stand up and stretch."
  - "at 22:30: Time for bed."
  - "at my goal: That's today done!"
```

| Start with | Says it |
|---|---|
| `after 500 words` or `after 20 minutes` | Once in each sitting |
| `every 250 words`, `every 45 minutes` or `every hour` | Again and again |
| `at 22:30` or `at 10:30 pm` | Once a day, on the writer's own clock |
| `at my goal` | When the day's word goal is reached |

- Put each one in quotes, because YAML uses colons too.
- A reminder can say up to 200 characters of plain text.
- A sitting starts when a book is opened. Cutting words and writing them again doesn't count twice.
- A time that passed while the computer was asleep is skipped.
- People can write their own in the same words, under **Settings → Reminders**.

## Scripts

A script is a small program in [TypeScript](https://www.typescriptlang.org/) or JavaScript. It can show one line with a few buttons at the bottom of the window, including in focus mode.

```yaml
format: 1
name: Word garden
description: Grows a flower for every hundred words.
needs: [progress, messages]
script: |
  pager.show("Ready when you are");

  pager.onWords((words) => {
    const flowers = Math.floor(words.sitting / 100);
    pager.show("✿".repeat(Math.min(flowers, 20)) || "Seeds are in");
    if (flowers === 10) pager.say("A thousand words. What a garden!");
  });
```

Everything a script can do is in `pager`. There's no page, network, file or module to reach.

```ts
interface Pager {
  /** Replaces this add-on's line. Text up to 140 characters, at most 6 buttons. */
  show(what: string | { text: string; buttons?: Button[] }): void;
  hide(): void;

  /** Seconds, at least 1. Up to 20 timers. Call what it returns to stop one. */
  every(seconds: number, run: () => void): () => void;
  after(seconds: number, run: () => void): () => void;

  /** Kept on this computer for this add-on only, up to 50 KB. */
  save(name: string, value: unknown): Promise<void>;
  load(name: string): Promise<any>; // null if nothing was saved

  /** Needs "messages". Up to 200 characters, 20 seconds apart. */
  say(text: string): Promise<void>;

  /** Needs "progress". Runs at the start, and when the count changes. */
  onWords(run: (words: { sitting: number; today: number; goal: number; book: number }) => void): void;

  /** Needs "music". */
  music: {
    now(app: App): Promise<{ state: "closed" | "stopped" | "paused" | "playing"; title: string; artist: string; volume: number }>;
    play(app: App): Promise<void>; // opens the app if it's closed
    pause(app: App): Promise<void>;
    next(app: App): Promise<void>;
    previous(app: App): Promise<void>;
    volume(app: App, level: number): Promise<void>; // 0 to 100
  };
}
type App = "spotify" | "music"; // Spotify, or Apple's Music
interface Button { icon?: Icon; label: string; click: () => void }
type Icon = "play" | "pause" | "next" | "previous" | "stop" | "louder" | "quieter" | "heart" | "star" | "check" | "refresh";
```

- Always give a button a `label`. It's what screen readers say, and what shows if there's no icon.
- `await` works anywhere, including outside functions. A promise that fails carries a sentence that's fit to show.
- Music control works on a Mac for now, and fails with a message elsewhere.
- `console.log` writes to the developer console.

[The Spotify add-on](https://github.com/Soundcheck-Labs/pager-add-ons/blob/main/addons/spotify/pager.yaml) is a complete example.

### What a script can ask for

List each one in `needs`. The writer is shown these words and must press **Allow** before the script starts.

| In `needs` | What the writer reads |
|---|---|
| `music` | See what's playing, and control Spotify or Music on this computer |
| `messages` | Show you short messages |
| `progress` | Know how many words you've written, but never the words themselves |

If an update asks for something more, the script stays off until the writer agrees again.

### Limits

Pager stops a script that:

- takes longer than 1.5 seconds to start, or 1 second to answer a click or a timer
- uses more than 8 MB of memory
- calls Pager more than 60 times in one go

It also refuses more than 40 requests in 10 seconds. A stopped script says why in **Settings → Add-ons**, where it can be started again.

## Rules for readers

A reader must:

- Check the whole file before using any of it, and reject it all if any part breaks a rule.
- Ignore keys it doesn't know.
- Refuse a file whose `format` is higher than it supports, and say that a newer version of the app is needed.
- Treat every value except `script` as plain text, never as HTML, a script, a command, a file path or an address to open.
- Show the name, the author, where it came from and what it contains before adding or updating it.
- Update only when the person agrees.
- Download only over `https://`, or from a folder the person picks. It must not offer sign-in details, and must not unpack or run anything else in the repository.
- Limit the download. Pager stops at 50 MB.

A reader doesn't have to support scripts. One that does must also:

- Run a script only in an isolated engine with nothing in it but `pager`. It must not reach the page, files, the network, other add-ons or anything written in a book.
- Show what the script needs, in words, and wait for a yes. A need the reader doesn't know means the script stays off.
- Check every request against `needs` outside the engine.
- Stop scripts that run too long or use too much, and let the writer switch any script off.
- Show what a script says as plain text, marked with the add-on's name.

## Changing the format

| Change | New format number? |
|---|---|
| Add an optional key, or a new top-level list such as `sounds` | No. Older readers ignore it. |
| Add a value to an existing choice, such as another `for` or `category` | **Yes.** Older readers reject the whole file. |
| Add something to `pager`, or a new kind of `needs` | No. Older readers leave the script off, or it gets an error it can catch. |
| Add another `layout` for book templates | No. Older readers treat it as `prose`. |
| Require something new, raise a limit, or change what a key means | Yes |

To try out an idea before it's part of the format, start its key with `x-`, such as `x-sounds`. Readers ignore these, and this specification will never define one.

---

# Part 2: The catalog

The catalog is a public Git repository holding a copy of every listed add-on: [Soundcheck-Labs/pager-add-ons](https://github.com/Soundcheck-Labs/pager-add-ons). The marketplace in Pager is a view of it. There's no server and no account.

The catalog keeps copies rather than links, so that:

- What was reviewed is exactly what people get.
- A listing still works if its author's own repository disappears.
- Authors can contribute one file without running a repository.

## Layout

```text
spec.md
README.md
addons/
  moonlit/
    pager.yaml          the add-on itself (Part 1)
    listing.yaml        optional: facts about the listing
```

The folders are the list. There's no index to maintain: adding a folder lists an add-on. Readers ignore everything else in the repository.

The folder name is the add-on's **id**. It must be 3–40 characters of `a`–`z`, `0`–`9` and single hyphens, starting and ending with a letter or digit. Readers skip folders with any other name. An id never changes and is never reused, even after its add-on is withdrawn.

## listing.yaml

This file is optional, and holds what isn't part of the add-on itself. New listings should have one, so that the license is clear.

```yaml
listing: 1
license: CC-BY-4.0
tags: [dark, calm]
maintainers: [your-github-name]
source: https://github.com/someone/moonlit
```

| Key | Required | Value |
|---|---|---|
| `listing` | yes | The number `1` |
| `license` | no | An [SPDX license identifier](https://spdx.org/licenses/), up to 60 characters, that allows sharing copies |
| `tags` | no | Up to 5 words to search by, each up to 20 characters |
| `maintainers` | no | GitHub usernames allowed to approve changes. Used in review, not shown in Pager. |
| `source` | no | The add-on's own repository. Used in review, not shown in Pager. |
| `withdrawn` | no | Why it was withdrawn, up to 200 characters. Its presence withdraws the add-on. |

The name, author and description come from `pager.yaml` and aren't repeated here.

## How Pager syncs

1. When the person opens **Add-ons** or presses **Refresh**, Pager downloads the newest commit of the catalog over `https://`. The limit of 50 MB applies to the whole catalog.
2. It reads `pager.yaml` and `listing.yaml` from each folder in `addons/`, and applies every rule in Part 1. If one add-on breaks a rule, that one is left out and the rest still appear.
3. It keeps the last good copy, so that browsing works offline.
4. For each add-on that's added, it remembers the catalog's address, the id and the Git blob id of `pager.yaml`. That blob id changes only when the file does, so add-ons need no version numbers.
5. When the blob id differs, it offers an update and shows what the new version contains.
6. If an add-on the person has was withdrawn, Pager says so and gives the reason. Whether to remove it is up to the person.

Syncing only downloads. Pager doesn't send the person's name, books, searches or list of add-ons. The catalog's host can still see an ordinary download request, including its network address.

## Adding or updating a listing

1. Open a pull request that adds or changes one folder in `addons/`.
2. Someone who looks after the catalog reviews it. For an update, one of the listed maintainers should also have written or approved it.
3. Once it's merged, people see it the next time they open **Add-ons**.

### Checks

These can be done by hand at first and automated later:

- Both files follow this specification, and the folder holds nothing else.
- The id is valid and has never belonged to another add-on.
- The add-on contains at least one theme, icon, word list, book template, page template, reminder or script.
- Names are unique within each list.
- Themes meet the contrast levels in Part 1. These are recommendations for add-ons shared directly, but required here.

Pull requests come from strangers. Automated checks must treat their files only as data and run without access to secrets.

### Review

Reviewers confirm that the add-on:

- Does what its name and description say.
- Is the contributor's to share, under the license given.
- Doesn't pretend to come from another person, company or Pager itself.
- Contains no harassment, hate, private information or advertising.

A script needs a closer look. Reviewers read all of it and confirm that it:

- Is written to be read, not squeezed or disguised.
- Asks only for what it uses.
- Does nothing its description leaves out.

## Withdrawing an add-on

Add `withdrawn` to its `listing.yaml` and keep the folder, so the id stays taken. If the content itself must go, such as after a copyright complaint, delete `pager.yaml` too. An older copy remains in the Git history unless that's cleaned separately.

An author can ask for this at any time. Catalog maintainers can do it when an add-on breaks these rules.

---

# Still to decide

| Question | Starting suggestion |
|---|---|
| Who reviews listings, and how do people report one? | Repository maintainers, through GitHub issues, with a private address for sensitive reports |
| Can people use other catalogs? | Yes, later, by pasting an address. The format already allows it. |
| How do people preview an add-on? | Pager draws themes and icons from the file, so no screenshots are needed |
| Ratings, download counts, payments? | Leave out. Each needs a server or an account. |
| What kinds could come next? | Export styles, name lists and writing prompts, all as data |
| What could scripts do next? | Whatever writers ask for most. Seeing the words of a book or going online would need a much stronger design first. |
