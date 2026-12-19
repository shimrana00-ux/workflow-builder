# Visual Workflow Builder

A tiny pipeline builder for messy text. Paste a list, stack a few steps — trim, dedupe, sort, reformat — and watch the result update live on the right. It handles the kind of cleanup jobs that are too small for a spreadsheet and too annoying to do by hand.

**Play:** https://shimrana00-ux.github.io/workflow-builder/

![Visual Workflow Builder demo](demo.svg)

## What it does

- 18 steps you can combine in any order: trim whitespace, remove empty lines, remove duplicates, sort A–Z or Z–A, reverse, shuffle, change case (upper, lower, Title), add numbers or bullets, add a prefix or suffix, find & replace, keep only lines containing a word, strip leading numbers, and join everything into one comma-separated line
- Reorder steps with the arrow buttons, remove them with one click — the output recalculates instantly
- One-click presets: clean a list, tidy names, or make a numbered list
- Line, word, and character counts for both input and output
- Copy the result, download it as a `.txt` file, or feed it back in as the new input
- Your pipeline is remembered between visits

## Run it locally

Open `index.html` in any browser. No build step, no dependencies.

## Built with

Plain HTML, CSS, and JavaScript in a single file.

Built by Shimran Alam.
