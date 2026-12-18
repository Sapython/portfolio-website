---
title: "DevWorx: What My First IDE Taught Me"
date: 2026-12-18
description: "A retrospective on DevWorx, the first editor I built for myself, how it was put together, what I would cut now, and some tips from the mess."
author: Kumar Saptam
tags:
- career
- technology
featured: false
social: [
    {
        icon: "ri-twitter-fill",
        path: "https://twitter.com/kumar_saptam",
    },
    {
        icon: "ri-linkedin-fill",
        path: "https://www.linkedin.com/in/kumar-saptam/",
    },
    {
        icon: "ri-github-fill",
        path: "https://github.com/sapython",
    }
]
---

# DevWorx: What My First IDE Taught Me

DevWorx was my first real project. Not a tutorial app, not a college assignment. A code editor I built because the editors I used did not feel like home.

I wanted Sublime Text 3 behavior with everything I thought an IDE should have. Shortcuts, snippets, auto-sorting, auto-commenting, syntax highlighting, server hooks, graph generation, a debugger. Multiple explorer panes. Multi-window editing. Music playback inside the editor.

I did not start with an architecture. I started with a list of annoyances from the IDEs I used. That list got long.

## How it was built

Python and Tkinter. That was the stack.

Tkinter was a bad fit for a code editor. I picked it because it was the easiest way to get a GUI in Python, and I was learning Python while building DevWorx. So I picked what I could start with and spent around eight months pushing it. The UI ended up looking much closer to PyCharm than a default Tkinter window. I could open files and projects, edit them, switch panes, view output as a graph, and play music while working.

What was actually in it:

- File and project handling loaded files into editor panes and kept them open in the workspace.
- An explorer tree showed files and folders. I had multiple explorer panes because I wanted different folders visible at the same time.
- Snippets expanded repeated text. If I type the same block often, the editor should produce it for me.
- Keyboard shortcuts handled actions I used constantly. Moving around the editor should not need menu clicks.
- Syntax highlighting read lines and applied colors with regular expressions instead of a parser.
- A graph view showed program output in a visual format instead of only text.
- Server hooks and a debugger were part of the bigger IDE plan.
- Music playback lived inside the editor because I wanted one window for everything.

The syntax highlighter was the obvious weak point later. It was roughly this:

```python
for line in lines:
    for pattern, token_type in highlight_rules:
        for match in pattern.finditer(line):
            apply_color(line_number, match.start(), match.end(), token_type)
```

That is a sketch from memory, not the old code. No parser, no syntax tree, no tree-sitter. Just loops and regexes.

Small files were fine. Then I used DevWorx on an actual project and opened a large file. Scrolling got sluggish. The highlighter ran too often over too much text. Technically the feature worked. The experience did not.

I did not know about parsers or tree-sitter then. I only knew the app felt slow, and I did not know why in a technical way. That was the first time I hit the gap between a demo and a tool someone can actually use.

## Why I kept adding stuff

I think the reason was FOMO, honestly. Not about other editors, but about my own workflow.

Every time I hit a small annoyance, I added a feature. I did not ask if the editor should own that feature. I asked if I could build it.

Snippets? Useful, so I built them. Shortcuts? More shortcuts. Compare folders? Extra explorer panes. More room? Multi-window editing. See output visually? Graph view. Music? Embed a player.

Each decision made sense alone. Together they made the editor do too many things.

No mentor, no tests. I was learning Python while building it. The code worked for me, but it was hard to keep stable, and I did not know how to judge if my code was good. Design patterns were not something I had learned yet.

The repo is broken today. Mostly the README and license are left. I am not pretending it shipped. It still matters because it was the first project I actually wanted to finish.

## What was worth keeping

Snippets still make sense. They remove typing, not thinking. If I write the same block ten times a day, expanding it from a short trigger saves time. I would build this again, but simpler, with snippets in a proper storage format.

Shortcuts are worth it. They are boring to implement compared to the flashy stuff, but they decide whether an editor feels fast or gets in the way. Keep them.

The project view and explorer were some of the main reasons I wanted my own editor. Multiple panes are still good. Multiple windows are not. Keep panes inside one window.

Syntax highlighting was the right feature with the wrong implementation. Regex loops got slow because they ran over lines without understanding code structure. Use a parser or something like tree-sitter. The feature is not overrated. One implementation choice made it slow.

Graph output was fun sometimes. It helped with certain output, but I would not put it in v1 now. It took attention away from editing. Useful for a specific workflow, not core editor work.

## What I would cut

Music inside the editor. No. It sounded cool in planning. One window for everything. Why open a music player when the editor can play music while you code?

The thing is, an editor does not need audio state. Once music is in the IDE, the IDE has media controls, playback bugs, and a distraction built into the place where you should focus. A separate music player already does this better. Remove it.

Multi-window editing. Sounds flexible. Want two files side by side? Two windows. Another project? Another window. Then you manage window state, focus, saving, and layout across all of them. One workspace with split panes and tabs is simpler for the user and much simpler to maintain. I confused flexibility with good UX.

Auto-sorting and auto-commenting felt smart. The editor would clean things up so I did not have to. But automatic edits are surprising. If the editor sorts code or adds comments without me asking, it fights my formatting, makes diffs noisy, or changes something I did not intend. Formatting should run when I ask, or through a configured lint/format pipeline. Not silently while I work. Make it explicit and opt-in.

Server hooks and a debugger were too much for a first editor. A debugger alone is a serious project. Server hooks were vague in my head. I knew I wanted the editor to connect to things, but I had no clear boundary for what it should do. Do not start with either in v1.

The real bad idea was the everything app mindset. I treated the IDE as a place to collect every idea. Snippets, audio, graph view, debugger, multiple windows, server hooks. Every feature had a reason, and the whole set had no focus. I could have spent that time making editing faster and highlighting correct on large files.

## Stuff I would tell myself

Test with a big file on day one. Not 50 lines. A real file with thousands of lines. Scroll it. If it lags, fix it before adding anything else. Why? Regex loops look fine on small files and die on real ones. I did not do this early enough.

Pick the parsing strategy early. Regex highlighting is fine for a small experiment. If you want a real editor, plan for a parser or an incremental parser like tree-sitter. Retrofitting it later means rewriting how the editor thinks about text.

Keep v1 small. File editing, project tree, search, shortcuts. That is already a useful editor. Add snippets after the basics work. They are worth it, but easier when open, edit, and save are reliable.

Ask if the feature belongs in the editor. Why does it exist? If the answer is "it would be cool to have it in one place," that is usually a bad reason. Music was that kind of feature. A separate player solves it better and the editor stays focused.

Use panes, not a pile of windows. Multi-window sounds flexible until you manage state across windows. Tabs and split panes cover most of the same workflow and are easier to keep correct.

Make formatting explicit. Give the user a command or config. Do not change code behind their back.

Do not build a debugger first. It is a product inside the product. Server hooks and debuggers come later, after the editor handles a large file without stuttering.

Get feedback and test the boring cases. I built DevWorx alone with no tests and no mentor, so judging the code was hard. Even a manual test list would have shown the performance problem. If someone else tries it and says it feels slow, listen.

If I rebuilt DevWorx now I would start with file editing, project view, search, and shortcuts. Use tree-sitter for highlighting. Keep snippets simple. Make formatting explicit. Keep one window with panes. Leave music, graph view, server hooks, and the debugger until the core editor can open a large file without lag.

DevWorx was my first real project and it taught me more than any tutorial. A feature list is not a product. Performance problems are part of the feature. Some things sound good in your head until you try to use them. The repo is broken now. I still keep it as the start of the path.
