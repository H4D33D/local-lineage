<p align="center">
  <img src="assets/local-lineage-logo.png" alt="Local Lineage Logo" width="300" height="300">
</p>

<h1 align="center">Local Lineage</h1>

<p align="center">
  <b>A private, local family tree & history archive.</b><br><br>
  <img height="24" src="https://img.shields.io/badge/macOS-gray?style=flat&logo=apple&logoColor=white" alt="macOS">
  <img height="24" src="https://img.shields.io/badge/Windows-0078D4?style=flat&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxyZWN0IHg9IjIiIHk9IjIiIHdpZHRoPSI5LjUiIGhlaWdodD0iOS41Ii8%2BPHJlY3QgeD0iMTIuNSIgeT0iMiIgd2lkdGg9IjkuNSIgaGVpZ2h0PSI5LjUiLz48cmVjdCB4PSIyIiB5PSIxMi41IiB3aWR0aD0iOS41IiBoZWlnaHQ9IjkuNSIvPjxyZWN0IHg9IjEyLjUiIHk9IjEyLjUiIHdpZHRoPSI5LjUiIGhlaWdodD0iOS41Ii8%2BPC9zdmc%2B" alt="Windows">
  <img height="24" src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" alt="Linux"><br>
  <img height="24" src="https://img.shields.io/github/v/release/H4D33D/local-lineage?style=flat&label=release" alt="Latest release">
  <img height="24" src="https://img.shields.io/github/downloads/H4D33D/local-lineage/total?style=flat&label=downloads" alt="Downloads">
</p>

---

Local Lineage is a fully offline family tree and history archive: simple enough for any family to use. No accounts, no cloud, no internet. Your family stays on your own computer.

At its heart is a book: one plain text file holding your whole family, readable by anyone, on any computer, for generations. Open it in Local Lineage and that book becomes a family tree you can explore. Write in the book and the tree grows; add someone to the tree and they're written into the book.

<p align="center">
  <img src="assets/screenshots/tree.gif" alt="Moving around the tree" width="100%">
</p>

## A Tool For Humans

I've always wanted to make a family tree, but I never felt comfortable putting photos of my family, or any of my family's information, on some company's server. I wanted somewhere to keep it that was truly ours. Family is complicated, and the people you surround yourself with are what matter, so a family's history should belong to that family alone: their data, accessible only to them.

I approached this from a social informatics perspective, designing around the people who use it, not just the code. There's no server, no outside party, nothing to breach. If I ever decide to step back from the project, no family should lose access to their own history, so everything stays local, something people own and keep on their own.

The family file has to be human readable, not just for the keeper but for anyone in the family, so skills are never a barrier. Not just readable in a code sense, but written almost like the family's own record, so anyone can open it and understand it.

How a family is shown matters too. Step-parents, guardians, children from other marriages and adopted children are all family, and no one is labeled "husband 1" or "husband 2". No one should be seen as less because of how they appear on a tree, and no one should ever be presented as property. Just because we hide someone doesn't mean they don't exist.

This is a tool for Humans.

## Download & Install

Download the latest version for your computer from the [Releases](../../releases) page.

Local Lineage isn't signed by Apple or Microsoft (that costs money every year), so your computer will warn you the first time you open it. It's 100% safe. Here's how to get past it:

- **Mac:** for Apple Silicon Macs (M1 or newer), macOS 13 Ventura or newer. Open the .dmg and drag Local Lineage into Applications. The first time you open it, macOS will block it. Go to System Settings > Privacy & Security, scroll down, and click **Open Anyway**.
- **Windows:** run the installer. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
- **Linux:** download the .AppImage, right-click it > Properties > allow it to run as a program (or `chmod +x` it), then open it.

Your archives are kept in **Documents/Local Lineage**, but you can save one anywhere you want.

## The Family Book

The YAML text file (`family.yaml`) is the most important part. Your whole family lives in this one plain text file, and it reads like the book for the family: each person's details, their story, their custom sections, and then their parents (each id with the name written beside it), siblings, partners and children, with a divider after each person.

```yaml
  - id: P0022
    name: "Suleiman the Magnificent"
    also_known_as: [Suleiman I, Kanuni]
    photos: [Suleiman the Magnificent P0022/suleiman.jpg]
    born:
      date: "1494"
      place: Trabzon
    died:
      date: "1566"
      resting_place: Istanbul
    gender: Male
    home: Istanbul
    family:
      parents:
        - { id: P0020, relationship: biological } # Selim I
        - { id: P0021, relationship: biological } # Hafsa Sultan
    story: |
      Ruled for 46 years, longer than any other sultan, leading the
      Ottoman Empire to a golden age of territorial expansion, legal
      reform, and cultural achievement. He took Belgrade, Rhodes and
      Baghdad, and defeated Hungary at Mohács, but his siege of Vienna in
      1529 failed, the furthest he ever reached into Europe. At home he
      wrote the laws that earned him the name Kanuni, the Lawgiver, and
      his architect Sinan built him the Süleymaniye Mosque in Istanbul. He
      wrote love poems to Hürrem and broke tradition by marrying her. But
      he also had his eldest son Mustafa strangled in his own tent, and
      later his son Bayezid and Bayezid's sons. He died in 1566 while
      besieging a castle in Hungary, and his death was kept secret for
      weeks so the army wouldn't fall apart.
    sections:
      - Title: Sultan
      - Known for: Law, poetry and architecture
      - Portrait: Venetian, around 1530 (Kunsthistorisches Museum, Vienna)
    # Siblings: Beyhan Sultan, Fatma Sultan, Hatice Sultan, Şah Sultan
    # Partners: Mahidevran, Hürrem Sultan
    # Children: Mustafa, Mehmed, Mihrimah Sultan, Selim II, Bayezid, Cihangir
# ────────────────────────────────────────────────────────────────────────
```

This book plugs into the Local Lineage app, which reads it and turns it into the visual tree and the **inner circle** for every person. The text is the family's record; the app is how you see it.

<p align="center">
  <img src="assets/screenshots/screenshot-texteditor.png" alt="The family file in the built-in text editor" width="100%">
</p>

## Tree & Book Side by Side

The **switch** in the top bar slides the text editor in over the tree, so you can go from seeing your family to reading its book in one click (⌘E / Ctrl+E). Turn on side by side and the tree sits on the left with the book on the right.

<p align="center">
  <img src="assets/screenshots/screenshot-sidebyside.png" alt="The tree and the family book side by side" width="100%">
</p>

Type in the book and the tree changes as you write. If something's wrong in the file, the line is marked in red and the app tells you what's wrong, so the file is never left broken.

## The Keeper

The keeper is a role that can be passed down. It's the person who maintains and learns the system: making the tree and upkeeping it, keeping it safe and saved, and making sure the info is accurate and up to date.

The keeper also decides the titles of custom sections and keeps them the same for everyone, so the whole book reads as one.

When the role is passed down, every keeper is remembered in order. The current keeper is marked on the tree (a small dot in their circle, or a ring when photos are shown), and earlier keepers show as "Past keeper of this archive" in their **Profile Panel**. But the keeper gets no special treatment: anything that works for the keeper works for everyone.

## A Tree Built For Readability

Readability is the most important thing. The main tree is drawn for readability and clarity first, not to be exact about ages or where each sibling stands. It's a family tree, let it be.

<p align="center">
  <img src="assets/screenshots/screenshot-maintree.png" alt="The whole family tree" width="100%">
</p>

That's what the **inner circle** is for. Everything is still there to see exactly, so the tree itself can stay easy to read.

- Hiding is only a way to make the tree more readable: hide someone's side of the family or their descendants, and a dotted line marks where to show them again. Your file never changes. Just because we hide someone doesn't mean they don't exist: they still show everywhere else.
- Every list shows in full, sixty cousins and all, because that's how the family is.

## The Inner Circle

The **inner circle** is its own screen. Click anyone and they sit in the middle of their close family: parents on top, partners on the left, siblings on the right, children below, everyone in order of birth.

<p align="center">
  <img src="assets/screenshots/screenshot-innercircle.png" alt="The inner circle" width="100%">
</p>

At the same time, their **Profile Panel** slides in beside it, with their story and custom sections. Below them, everyone in the family connected to that person shows up, each under their own heading: parents, siblings, children, grandparents, aunts and uncles, cousins and more, all worked out from the family links.

<p align="center">
  <img src="assets/screenshots/screenshot-profilepanel.png" alt="The Profile Panel" width="100%">
</p>

The **minimap** in the corner shows where you are in regards to the entire tree, so you never get lost, and you can click it to jump anywhere.

<p align="center">
  <img src="assets/screenshots/screenshot-minimap.png" alt="Inner Circle with minimap" width="100%">
</p>

## Using the App

### Finding Your Way

The top bar has everything you need to move around: the **switch** between the tree and the book, **Search**, **Hide**, **Back**, **Forward** and **Home**.

<table align="center">
  <tr>
    <td align="center"><img src="assets/buttons/switch.svg" height="50" alt="Switch"></td>
    <td align="center"><img src="assets/buttons/search.svg" height="50" alt="Search"></td>
    <td align="center"><img src="assets/buttons/hide.svg" height="50" alt="Hide"></td>
    <td align="center"><img src="assets/buttons/back.svg" height="50" alt="Back"></td>
    <td align="center"><img src="assets/buttons/forward.svg" height="50" alt="Forward"></td>
    <td align="center"><img src="assets/buttons/home.svg" height="50" alt="Home"></td>
  </tr>
  <tr>
    <td align="center">Switch</td>
    <td align="center">Search</td>
    <td align="center">Hide</td>
    <td align="center">Back</td>
    <td align="center">Forward</td>
    <td align="center">Home</td>
  </tr>
</table>

- **Search** finds anyone by name, nickname or id. Type "keeper" to find the keeper. The tree glides to them and highlights them.
- **Home** takes you back to the family tree at your last location. Press it again to zoom out and see the entire tree again.
- **Back and Forward** work like a web browser, and so do the back and forward buttons on your mouse.
- **Click anyone** to open their inner circle and their **Profile Panel**. The **minimap** in the corner shows where they are in the whole family tree.
- **Zoom** with your trackpad, mouse or the zoom level at the bottom. The buttons in the bottom right fit everything on screen, zoom in on the keeper (or the person you're looking at), and add a new person.

<table align="center">
  <tr>
    <td align="center"><img src="assets/buttons/fit.svg" height="50" alt="Fit to screen"></td>
    <td align="center"><img src="assets/buttons/zoom-in.svg" height="50" alt="Zoom in"></td>
    <td align="center"><img src="assets/buttons/add-person.svg" height="50" alt="Add person"></td>
  </tr>
  <tr>
    <td align="center">Fit to screen</td>
    <td align="center">Zoom in</td>
    <td align="center">Add person</td>
  </tr>
</table>

### Adding and Editing People

Add someone with the **+** button, or from someone's **Profile Panel** with **+ Parent**, **+ Partner**, **+ Child** or **+ Sibling**, so they're already connected.

The pencil in the **Profile Panel** opens their edit window: their details, family links, custom sections and photos. **+ Add sibling** saves them and starts their brother or sister straight away, with the same parents. Made a mistake? **Undo** takes back the last change.

### Settings

- **Themes:** Bloodlines, Sophisticated, Last Fantasy, and Inque, from the Format menu bar or Settings.
- **Date format:** month/day/year by default, or day/month/year or year/month/day. Every date in the app follows it, and BC dates work too.
- **Startup archive:** pick an archive to open every time the app starts.

### Shortcuts

| Tool | Mac | Windows / Linux |
|---|---|---|
| Search | ⌘F | Ctrl+F |
| Tree / Book | ⌘E | Ctrl+E |
| Save | ⌘S | Ctrl+S |
| Undo | ⌘Z | Ctrl+Z |
| Back / Forward | ⌘[ / ⌘] | Ctrl+[ / Ctrl+] |
| Open Archive | ⌘O | Ctrl+O |
| Settings | ⌘, | Ctrl+, |

## Custom Sections

Every person comes with two sections: their **Story**, and **Notes** for remarks about their record, like "birth year is a guess".

On top of those, you can add as many sections as you want, each with your own title and text, for any info you want to keep: pronouns, favourite song, education, faith, places they've travelled. They show in whatever order you put them.

A section can also be a one-liner, like "Pronouns: She/Her"

<p align="center">
  <img src="assets/screenshots/screenshot-UIeditor.png" alt="Custom Sections UI Editor" width="100%">
</p>

## Every Relationship Counts

The app is as gender neutral as possible, and no relationship is made lesser than another.

- Relationships are never gendered: always siblings, parents, partners, children and guardians.
- Half-siblings are siblings. They're drawn with the same solid line as any sibling, never a dotted one, and listed with everyone else, with "half" beside their name.
- Adoption uses positive language: an adopted child is simply a child, and adoptive parents are simply parents. The birth side is only named when both are recorded.
- Guardians are drawn with the same solid line as any parent, never a dotted one.
- Gender identity is something each person enters in their own words, in its own text box, to celebrate it, never a label the app puts on them. Pronouns and sexuality can be shared as one-line custom sections, only if the person chooses to.

## Distant Relatives

Has someone in your family sworn you're related to royalty, or that Napoleon is your great-great-something-grandfather? Whether it's true or just makes you feel better about yourself, you can put them in! Add them as a distant ancestor and they sit in their own section above the main tree, so they don't interact with the tree itself, but they're still there.

<p align="center">
  <img src="assets/screenshots/screenshot-ancestor.png" alt="Distant Ancestor Example" width="100%">
</p>

Distant descendants work the same way, in their own section below the main tree.

<p align="center">
  <img src="assets/screenshots/screenshot-descendent.png" alt="Distant Descendant Example" width="100%">
</p>

## Photos

Every person can have as many photos as you want. Their first photo becomes their circle on the tree, and when you add it, you place the circle where you want it, usually on their face.

<p align="center">
  <img src="assets/screenshots/screenshot-photos.png" alt="A portrait in the Profile Panel" width="100%">
</p>

In the **Profile Panel** their photo is shown big. Click it to see all their photos, full window.

Photos are never kept in the YAML file. They're copied into the archive's photos folder, in a folder for each person (named with their name and id), so the keeper can look after them. Every photo is cleaned when it's added: where it was taken, the camera, dates and tags are all stripped out, and it's saved as a JPEG so any computer or phone can open it.

Photos show on the tree by default, and you can turn them off in the View menu.

## Family Mosaics

Like the decorated borders and margins in old manuscripts and religious books, every family can have its own mosaic: a pattern you design once at the top of the file, which becomes the divider between every person in the book. It's your family's own digital mosaic and crest.

```yaml
archive:
  title: "The Doe Family"
  mosaic: |
    ◆ ◇ ◆ ◇ ◆ ◇ ◆ ◇ ◆ ◇ ◆ ◇ ◆
```

Leave it blank and the book uses a plain line.

## The Sample Family: The Ottomans

On the start screen you can explore a sample archive: the Ottoman family, from Mehmed I down to the children of Suleiman the Magnificent, with every sultan as a keeper, in order.

<p align="center">
  <img src="assets/screenshots/walkthrough.gif" alt="Walking down the sultans in the inner circle" width="100%">
</p>

It's honestly a great history lesson. Every person has their real story, the drama and everything. Some of them wrote poems, and those are in their custom sections, in the original Ottoman Turkish with English translations! Every portrait is a real painting from their era or close to it, with a section stating which painting it is and where it's from. Walk from Mehmed I to Selim II in the inner circle and you can watch the portrait art style change as the time goes on!

Want to write your family by hand? On the start screen, the **switch** opens a starter file with the Doe family, so you can see how everything is written, then replace them with your own. New Archive (on the start screen or in the File menu bar) starts you with an empty one.

## Privacy & Your Files

No accounts, no cloud, no internet. Everything stays on your computer.

An archive is just a folder: the family.yaml plain-text-file book, a photos folder and a backups folder. Copy it, email it, keep it on a USB stick: it's yours.

```
Documents/Local Lineage/
|
└── The Doe Family/
    |
    ├── family.yaml                         ← the book: your whole family, in plain text
    |
    ├── photos/
    │   ├── circles.yaml                    ← where each circle sits on its photo
    |   |
    │   ├── John Doe P0001/
    │   │   ├── johndoePortrait1.jpg
    │   │   └── johndoePortrait2.jpg
    |   |
    │   └── Jane Doe P0002/
    │       └── janedoePortrait.jpg
    |
    └── backups/
        ├── family 2026-12-18 10.30.00.yaml
        └── family 2026-12-18 11.15.42.yaml
```

- **Backups:** before the file is changed, the app saves a copy in the backups folder (at most one every 10 minutes, keeping the last 30). You can also File > Back Up Now, and File > Restore Backup puts an older copy back.
- **PDF:** export the whole tree, or just what's on your screen as a PDF, and share!
- **Nothing left behind:** File > Uninstall removes the app and its settings from your computer. Your archives in Documents/Local Lineage are always kept.

## Themes

- **Bloodlines:** a light grey background, white circles and red lines. Color scheme inspired by Ubisoft's franchise, Assassin's Creed.
- **Sophisticated:** a very light beige background, green circles and brown lines, like a real tree. Took inspiration from a certain fashion house. (Creator's favorite)
- **Last Fantasy:** a black background, blue circles and purple lines. Inspired by the Final Fantasy X/X-2 cover.
- **Inque:** a black background, with everything drawn in white. Created with OLED and hyperlegibility in mind. 

<table>
  <tr>
    <td align="center"><b>Bloodlines</b><br><img src="assets/screenshots/screenshot-profilepanel.png" alt="Bloodlines theme" width="420"></td>
    <td align="center"><b>Sophisticated</b><br><img src="assets/screenshots/theme-sophisticated.png" alt="Sophisticated theme" width="420"></td>
  </tr>
  <tr>
    <td align="center"><b>Last Fantasy</b><br><img src="assets/screenshots/theme-lastfantasy.png" alt="Last Fantasy theme" width="420"></td>
    <td align="center"><b>Inque</b><br><img src="assets/screenshots/theme-inque.png" alt="Inque theme" width="420"></td>
  </tr>
</table>

## Roadmap

- [x] Version 1.0 Release on 12/18/26: Mac, Windows and Linux downloads!
- [ ] Multiple Language Support.
- [ ] Intel Mac support.

## Updates

What's changed, day by day: [UPDATES.md](UPDATES.md)

## License

Local Lineage is free to download and use for you and your family. The code is not public. All rights reserved. See [LICENSE](LICENSE).

## Credits

Local Lineage is built with [Electron](https://www.electronjs.org), [React](https://react.dev) and [yaml](https://eemeli.org/yaml/), and uses four fonts, one for each theme:

- [Inter](https://rsms.me/inter/): Bloodlines (outside macOS)
- [Bodoni Moda](https://github.com/indestructible-type/Bodoni): Sophisticated
- [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono): Last Fantasy
- [Atkinson Hyperlegible](https://www.brailleinstitute.org/freefont/): Inque

They're all free and open source, each under its own license. See [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.md).

Special Thanks to: Dheeb, Khalida, Mariam, & Meraj.

## Feedback

Found a problem, or have an idea? Open an [issue](../../issues).