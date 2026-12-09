<p align="center">
  <img src="assets/logo2.png" alt="Local Lineage logo" width="300" height="300">
</p>

<h1 align="center">Local Lineage</h1>

<p align="center">
  <b>A private, local family tree & history archive.</b><br>
  Mac · Windows · Linux
</p>

---

Local Lineage is a fully offline family tree and history archive: open source, and simple enough for any family to use for generations. No accounts, no cloud, no internet. Your family stays on your own computer.

There are two ways to work with your family, and you can use either or both: the app to see and edit your family visually, or the `family.yaml` text file in any text editor, including the one built into the app. They're the same family, so a change made in one shows up in the other.

<p align="center">
  <img src="assets/tree.gif" alt="Moving around the tree" width="100%">
</p>

This is a tool for Humans. 

## The Family Book

The YAML text file (`family.yaml`) is the most important part. Your whole family lives in this one plain text file, and it reads like the book for the family: each person's details, their story, their custom sections, and then their parents (each id with the name written beside it), siblings, partners and children, with a divider after each person.

```yaml
  - id: P0007
    name: Eddard Stark
    also_known_as: [Ned]
    born:
      date: "263"
      place: Winterfell
    family:
      parents:
        - { id: P0001, relationship: biological } # Rickard Stark
        - { id: P0002, relationship: biological } # Lyarra Stark
    # Siblings: Brandon Stark, Lyanna Stark, Benjen Stark
    # Partners: Catelyn Tully
    # Children: Theon Greyjoy, Jon Snow, Robb Stark, Sansa Stark, Arya Stark,
    #           Bran Stark, Rickon Stark
    # ────────────────────────────────────────────────────────────────────────
```

This book plugs into the Local Lineage app, which reads it and turns it into the visual tree and the **inner circle** for every person. The text is the family's record; the app is how you see it.

<p align="center">
  <img src="assets/screenshot-text.png" alt="The family file in the built-in text editor" width="100%">
</p>

## The Keeper

The keeper is a role that can be passed down. It's the person who maintains and learns the system: making the tree and upkeeping it, keeping it safe and saved, and making sure the info is accurate and up to date.

The app opens on the keeper, with a small dot in their circle, but they get no special treatment: anything that works for the keeper works for everyone.

## A Tree Built For Readability

Readability is the most important thing. The main tree is drawn for readability and clarity first, not to be exact about ages or where each sibling stands. It's a family tree, let it be.

<p align="center">
  <img src="assets/screenshot-tree.png" alt="The whole family tree" width="100%">
</p>

That's what the **inner circle** is for. Everything is still there to see exactly, so the tree itself can stay easy to read.

- Couples keep their left and right places the way you entered them: whichever partner comes first in the file stands on the left, and the other on the right. To swap their left and right places, move one partner's entry above the other's in the file.
- Hiding is only a way to make the tree more readable: hide someone's side of the family or their descendants, and a dotted line marks where to show them again. Your file never changes. Just because we hide someone doesn't mean they don't exist: they still show everywhere else.
- Every list shows in full, sixty cousins and all, because that's how the family is.

## The Inner Circle

The **inner circle** is its own screen. Click anyone and they sit in the middle of their close family: parents on top, partners on the left, siblings on the right, children below, everyone in order of birth.

<p align="center">
  <img src="assets/screenshot-circle.png" alt="The inner circle" width="100%">
</p>

At the same time, their **Personal Info Panel** slides in beside it, with their story and custom sections. Below them, everyone in the family connected to that person shows up, each under their own heading: parents, siblings, children, grandparents, aunts and uncles, cousins and more, all worked out from the family links.

<p align="center">
  <img src="assets/screenshot-panel.png" alt="The Personal Info Panel" width="100%">
</p>

The **minimap** in the corner shows where you are in regards to the entire tree, so you never get lost, and you can click it to jump anywhere.

<p align="center">
  <img src="assets/screenshot-full.png" alt="Eddard Stark with the minimap" width="100%">
</p>

## Every Relationship Counts

The app is as gender neutral as possible, and no relationship is made lesser than another.

- Relationships are never gendered: always siblings, parents, partners, children and guardians.
- Half-siblings are siblings. They're drawn with the same solid line as any sibling, never a dotted one, and listed with everyone else, with "half" beside their name.
- Guardians are drawn with the same solid line as any parent, never a dotted one.
- Gender identity is something each person enters in their own words, to celebrate it, never a label the app puts on them.

## Distant Relatives

Has someone in your family sworn you're related to royalty, or that Napoleon is your great-great-something-grandfather? Whether it's true or just makes you feel better about yourself, you can put them in! Add them as a distant ancestor and they sit in their own section above the main tree, so they don't interact with the tree itself, but they're still there.

Distant descendants work the same way, in their own section below the main tree.

## Custom Sections

Every person comes with two sections: their **Story**, and **Notes** for remarks about their record, like "birth year is a guess".

On top of those, you can add as many sections as you want, each with your own title and text, for any info you want to keep: gender, favourite song, education, faith, places they've travelled. They show in whatever order you put them.

<p align="center">
  <img src="assets/screenshot-editor.png" alt="Editing a person" width="100%">
</p>

## Themes

- **Bloodlines:** a light grey background, white circles and red lines.
- **Sub Zero:** a black background, blue circles and purple lines.
- **Ecology:** a very light beige background, green circles and brown lines, like a real tree.
- **Back In Black:** a black background, with everything drawn in white.

<table>
  <tr>
    <td align="center"><b>Bloodlines</b><br><img src="assets/screenshot-tree.png" alt="Bloodlines theme" width="100%"></td>
    <td align="center"><b>Sub Zero</b><br><img src="assets/theme-subzero.png" alt="Sub Zero theme" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><b>Ecology</b><br><img src="assets/theme-ecology.png" alt="Ecology theme" width="100%"></td>
    <td align="center"><b>Back In Black</b><br><img src="assets/theme-backinblack.png" alt="Back In Black theme" width="100%"></td>
  </tr>
</table>

## Roadmap

- [ ] Version 1.0 Release on 12/18/26: Mac, Windows and Linux downloads
- [ ] Photos: each person can have multiple photos, kept separately alongside the file, something a keeper can maintain themselves
- [ ] Family mosaic: a design your family makes, typed once at the top of the file, that becomes the divider for each person's section. Like the decorated borders and margins in old manuscripts and religious books, it's your family's own digital mosaic and crest
- [ ] Adding trees for left and right side, for pets, etc. 
- [ ] Stats: data about the family
- [ ] Timeline: see the births of people in order
- [ ] Goals: Readable Targaryen Family Tree

## Updates

12/8/26:
Today I worked through a few dilemmas. I considered dedicated Education and Work sections so stats could be added later, but dropped them, since stats have no real use in a family book and they made the file harder to read. I also dropped the fixed section formats (lists, timelines, quotes) and went back to plain sections. But I wanted people to have more than just the two-line format of a title with writing under it, so I added a one-line option for short answers like "Gender: Male". For the order of people, I weighed alphabetical against birth order and went with birth order, since it's a family book, with anyone missing a birth date listed alphabetically at the end. For photos, I chose a folder per person, named with their name and id so each folder is unique.

## Open Source

Streamlined, rigid, open-source code, so families can keep using it for generations. MIT license, see [LICENSE](LICENSE).
