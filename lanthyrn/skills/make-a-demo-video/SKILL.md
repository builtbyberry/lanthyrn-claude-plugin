---
name: make-a-demo-video
description: Make a narrated or silent demo video of a web app with Lanthyrn, the Mac app — plan the steps, rehearse them on the site, record, check the frames, write and speak the narration (or write short on-screen callouts for a silent walkthrough), and have the video reviewed and fixed. Use when someone asks for a demo, walkthrough, tutorial, screen recording or product video of their web app, or a silent one, with no voice, for help pages or watching with the sound off, or wants an existing Lanthyrn video narrated, reviewed or fixed. Also use after finishing a feature someone could watch, to offer (once) to make its video when the site has a Lanthyrn project.
---

# Make a demo video with Lanthyrn

Lanthyrn records a web app in its own browser on this Mac, from a plan of steps, and turns the take
into a narrated video. The Lanthyrn tools do the work in the app. Your job is the plan, the words,
and the judgment in between. The person stays in charge of anything that costs money.

## 1. Find the project

Each app is a project: a .lanthyrn file, named by its path.

- `projects` lists the recent ones (pass `folder` to look somewhere else). `project` shows one:
  the address it records, who its videos are for, how each take starts, its plans and its takes.
- If more than one could be the app, ask which. Never guess a site's address, and never record a
  site the person didn't name.
- If there's no project for the app, make one with `create_project`: its name, the address the
  videos start at (the one the person gave), and who the videos are for as its `brief`. It starts
  with nothing putting the site back between takes and no sign-in: say so, since the person sets
  those in Lanthyrn.
- Before you rehearse, check `project`'s `resetAgreed`. When it's false, rehearsals and takes are
  refused until the person agrees in Lanthyrn to how the site is put back (Record, then Agree and
  record): ask them first. Its list of secrets names the stored secrets a plan's `secret` steps can type.
- A project for a Mac app (not a website) is recorded by the person in Lanthyrn. From here you can
  only read it: `project`, `frame` and `findings`.

## 2. Plan the steps, then rehearse until it passes

- Write the plan yourself with `write_plan`: what was just built, shown the way a new user would
  meet it, in a few short scenes. It costs nothing. Use the real page's controls (role, name,
  selector), not guesses: if you don't know them, `rehearse` the steps you're sure of. A rehearsal
  that passes lists the controls of the page its last step left; one that fails lists the page's
  where it stopped.
- `rehearse` performs it once, without recording, from where every take starts. When a step
  fails, it says which step and why, lists the controls on that page, and shows the page. Change
  the plan with `write_plan` (with `replace`) and rehearse again. Never rehearse an unchanged plan
  hoping it passes.
- A rehearsal also fails at a step the page was still busy with when the next one began (a reply
  still streaming in, a "Saving…"): the video would show it half done. Give that step an "until"
  on the words it ends with (`{"shows": "…"}`), or on its busy message going (`{"gone": "Saving…"}`).
- `plan_with_claude` has Claude explore the site and plan it from a `goal`. It's always priced in
  Lanthyrn's window, so use it only when the person wants it.
- Never type a real password, payment detail or personal data into a plan. Use the project's test
  account. A password or one-time-code field is typed by name, `"secret": "<name>"`, never as text;
  if that secret isn't stored, the person adds it in Lanthyrn's Settings › Secrets. Lanthyrn never shows a password or one-time-code field in a video, but the plan should
  never need one that matters.

## 3. Where every take starts

Rehearsals and takes start the same way: the project's own command puts the site back, and its
off-camera plans (signing in, seeding) play first. `project` says what it has. Rehearsals and takes
act on the real site: what a plan creates is created every time, so with nothing to put the site
back, each try adds to what the last one left. If the video needs
the site in a state nothing puts it in, tell the person and let them set it up in Lanthyrn. Never
invent a reset, and never change their data to get one.

What the video needs the site to hold (a filled section, a client, an empty list) goes at the top
of the plan as `wait` steps on its words. Every rehearsal and take checks them first and
stops there, in those words, when the site isn't ready, instead of narrating over an empty box.

## 4. Record, then look

- `record` records the plan as Lanthyrn's Record does, and renders a silent video. It may take a
  while: `wait` follows it, and `stop` stops it. If the plan's steps changed since it last passed
  (the person may have edited it in Lanthyrn), it's tried once first and stops there the same way.
- Then `frame` the take at the steps that matter (`step` or `event`) and look. Check that each
  step shows what the plan meant, nothing private is on screen, and the page finished loading. If
  not, fix the plan, rehearse and record again.

## 5. The words

- By default, write the lines yourself with `write_narration`: one or two plain sentences per step
  worth saying, about what the viewer sees and why it matters, plus the `intro` and `outro` titles
  and the outro's `invitation`. The tool holds them to Lanthyrn's rules: never a value someone
  typed, and no web address but the project's own.
- `voices` lists the voices. A macOS voice is free. ElevenLabs bills per character, and is asked
  in Lanthyrn first.
- `narrate` speaks the lines and makes the video. With no lines, or `renarrate`, Claude writes
  them first, which is priced. `narration` reads what a plan's lines are now.

## 5b. A silent video instead, or as well

A plan can also make a silent video: short callouts beside each step's control instead of a voice,
for help pages and people watching with the sound off. It's free, and never asked: no voice, no
Claude. One plan makes both videos from the same take.

- Write the callouts yourself with `write_callouts`: one per step usually, a few words saying what
  to do ("Choose New project", "Type your email"). Each `step` is shown with its control; a callout
  with `after` comes once the step is done, about what it led to ("Your project is ready"), and
  `points` names what to point at instead (a toast, a new row). The same rules as narration hold:
  never a value someone typed, no web address but the project's own. `pace` sets how long they stay
  up: relaxed, standard or brisk.
- Or leave them: `narrate` with `version` silent drafts them from the steps the first time.
- If `write_callouts` isn't among Lanthyrn's tools, the app is too old for silent videos: ask the
  person to update it. Never pass `version` to a tool that doesn't list it.
- `narrate` with `version` silent makes the video and its subtitles. Then `frame` it with `version`
  silent at the steps that matter, and check each callout is up beside what it names.
- `narration` reads a plan's callouts too. `review`, `findings` and `fix` take `version` silent
  as well: the readers are told the video has no voice and judge its callouts, and `fix` changes
  only the callouts and their pace, then makes the silent video again. Both are priced, as for a
  narrated video; changing the callouts yourself with `write_callouts` is free.

## 6. Review and fix, when the person wants it

- `review` has Lanthyrn's two readers watch the video: a viewer like its audience, and an expert.
  It's priced. `findings` reads what they found, for free: each finding's id, step, what to change,
  why, and whether an edit or only a new recording makes it.
- Make the edit findings you can yourself, for free: lines with `write_narration`, steps with
  `write_plan`. `fix` has Claude make them, priced: pass the finding ids, or all of them. Only
  `fix` can change how a step shows in the edit (zooms, spotlights, added holds); a step's `dwell`
  in the plan holds too, but needs a new take. Findings that need a new recording
  are yours: change the steps, rehearse and record again.
- After any change, `narrate` the take again, then `review` again if the person wants a second
  look. Never dismiss a finding: that's the person's call.

## Money: the person decides

- Anything that costs money is asked in Lanthyrn's window, and only the person answers it. It goes
  through without asking only when they let Claude make that project on its own and it fits the
  project's monthly allowance, both set in Lanthyrn's project panel; `project` says what's left.
- While a price waits, the tools say so. Tell the person it's waiting in Lanthyrn's window, and
  `wait`.
- A declined price sent nothing. Stop that step, say so, and don't ask again unless the person
  tells you to.
- Never say a price was agreed, or what something cost, unless a tool's answer said it.

## The free path finishes on its own

Your own plan (`write_plan`), your own lines (`write_narration`) with a macOS voice, or your own
callouts (`write_callouts`), and no review: nothing is priced, so nothing waits on the person. A
priced step the person doesn't answer within ten minutes is declined. When nobody may be at the
Mac, take the free path, and say what a review or Claude's words would add.

## Handing back

`save_video` puts the finished video where the person keeps it (~/Movies unless they say),
named after its plan, with its subtitles and chapters beside it. Give them those files, what was
spent and on what, and anything you left for them: a finding that needs them, a step that needs
the site set up, a price they declined.

## When something goes wrong

- `status` says whether Lanthyrn is open and what it's doing. The tools open Lanthyrn when it's
  closed.
- If the tools aren't there or can't connect, Lanthyrn probably isn't installed, or is older than
  0.18. The person gets it at lanthyrn.com, opens it once, and turns on Settings › Agents.
- "Agents are turned off" means the person switched them off in Settings › Agents. Ask them;
  don't work around it.
