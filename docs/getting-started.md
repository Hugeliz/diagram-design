# Getting started: install and use Diagram Design, step by step

This guide assumes nothing. Follow the steps in order and copy each command exactly. It is written for Claude Code on macOS or Windows.

**What you get:** you describe a diagram in plain words, and Claude writes one `.html` file you open by double-clicking. Nothing is sent anywhere: the skill works only on your computer.

---

## Step 1: Install the fonts (once)

Diagrams use three free fonts. Without them they still work, but they look plainer, because your computer's standard fonts are used instead.

| Font | Used for | Download |
|---|---|---|
| **Instrument Serif** | Titles and callouts | [fonts.google.com/specimen/Instrument+Serif](https://fonts.google.com/specimen/Instrument+Serif) |
| **Geist** | Box names and body text | [fonts.google.com/specimen/Geist](https://fonts.google.com/specimen/Geist) |
| **Geist Mono** | Small labels, ports, arrow labels | [fonts.google.com/specimen/Geist+Mono](https://fonts.google.com/specimen/Geist+Mono) |

For each of the three:

1. Open the link and click **Get font**, then **Download all**. A `.zip` file downloads.
2. Double-click the `.zip` to unpack it.
3. Install the font files inside:
   - **macOS:** select all the `.ttf` files (the `static` folder has them, if there is one), double-click, and click **Install** in Font Book.
   - **Windows:** select all the `.ttf` files, right-click, and choose **Install for all users** (or **Install**).
4. Quit and reopen your browser so it sees the new fonts.

**Check it worked:** after Step 4 below, open a diagram. The title should be in a thin, elegant serif (Instrument Serif), not Times New Roman.

> Installing the fonts is what keeps the skill fully offline. The skill never downloads fonts itself unless you ask it to use Google Fonts.

---

## Step 2: Install the skill in Claude Code (once)

Open Claude Code and type these lines one at a time, pressing Enter after each:

```text
/plugin marketplace add Hugeliz/diagram-design
/plugin install diagram-design@diagram-design
/reload-plugins
```

- The first line tells Claude Code where the skill lives (this fork on GitHub).
- The second installs it.
- The third loads it right away. Starting a new Claude Code session works too.

**If you already installed Cathryn's original version** (`cathrynlavery/diagram-design`), remove it first, so the two don't clash:

```text
/plugin marketplace remove diagram-design
```

Then run the three lines above.

---

## Step 3: Make your first diagram with the wizard

1. In Claude Code, type `/diagram-design` and press **Enter**. If a list pops up, pick **diagram-design** from it.
2. Answer the questions. Click an option, or type your answer:
   1. **What do you want to show?** Pick a family, such as *Processes & workflows*.
   2. **Which type?** Reply with a number or a name, such as `2` or `swimlane`.
   3. **Which look?** *Standard*, *Dark*, *White background*, or *Print, black and white*.
   4. **Where will it go?** A document, a slide, a printed page, or a social post.
   5. **What should it show?** Describe it in your own words, for example: *"Order process: Sales takes the order, Warehouse packs it, Billing sends the invoice."*
3. Claude tells you its plan, then writes a file such as `order-process.html` in the folder you're working in.
4. Find that file in Finder or File Explorer and **double-click it**. It opens in your browser.

**Want changes?** Just say them in the same chat: *"Make Billing the highlighted box"*, *"Add a step for returns"*, *"Shorter labels"*.

---

## Step 4: Skip the wizard once you know what you want

Type the whole request in one sentence instead:

- *"Make a swimlane of our order process on a white background."*
- *"Draw our app architecture (web app, API, database, cache), print-friendly black and white, for an A4 page."*
- *"Create a Gantt chart of the Q1 project plan."*

The [gallery](https://cathrynlavery.github.io/diagram-design/) shows an example of every type, so you can pick one by eye.

---

## Step 5: Export to PNG, PDF, or SVG (optional)

You need this only for an image or a PDF; the `.html` file already works on its own.

**One-time setup** for PNG and PDF. In a terminal (macOS: Terminal; Windows: PowerShell):

```text
pip install playwright
playwright install chromium
```

SVG needs no setup.

**Then, in Claude Code:**

```text
/diagram-design:export-diagram order-process.html
```

That saves `order-process.svg` and `order-process.png` next to the HTML. Other options:

| You want | Type |
|---|---|
| Only a PNG | `/diagram-design:export-diagram order-process.html --png-only` |
| A sharper PNG | `/diagram-design:export-diagram order-process.html --png-only --scale=3` |
| A PDF for printing on A4 | `/diagram-design:export-diagram order-process.html --pdf-only --page-size=a4` |
| A PDF for US Letter | `/diagram-design:export-diagram order-process.html --pdf-only --page-size=letter` |

You can also just ask: *"Export this diagram as a PNG."*

---

## Step 6: Keep it up to date

When the fork gets new changes, run in Claude Code:

```text
/plugin marketplace update diagram-design
/reload-plugins
```

---

## If something goes wrong

| Problem | Fix |
|---|---|
| `/diagram-design` doesn't appear | Run `/reload-plugins`, or start a new Claude Code session. Check `/plugin` lists **diagram-design** as installed. |
| The title is in Times New Roman or a plain font | The fonts aren't installed, or the browser was open while you installed them. Redo Step 1 and restart the browser. |
| Labels are in a plain monospace font | Geist Mono is missing. Install it as in Step 1. |
| PNG or PDF export says Playwright is missing | Run the two setup lines in Step 5. |
| Claude asks about a "style guide" or brand on the first diagram | Answer *keep default*, or give your website address to match its colors. The wizard's **Which look?** step answers this for you. |
| Anything else | Run `/diagram-design:doctor`; it checks your setup and says what's missing. |
