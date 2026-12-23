---
name: update-guideflow
description: Check a Guideflow demo against the live product in the user's own browser and update the steps that are out of date. Use when the user asks to check, refresh or update a guideflow, says a demo is outdated, or says the product UI changed. Needs the Guideflow MCP connector and a browser tool (Claude in Chrome).
---

# Update a guideflow from the live product

You go through the steps of a guideflow on the live product, in their order,
find out which steps changed, show the user what changed, and update the steps
that need it.

You need two things. If one is missing, say so and stop.

- The **Guideflow MCP connector** with `get_workspace`, `list_steps`,
  `get_step`, `get_step_update`, `apply_step_update`, `reject_step_update` and
  `undo_step_update`. The step update tools are for admins of a workspace
  with step updates. Without them you can only check the steps by eye and
  report (section 3, without the capture); say so to the user.
- A **browser tool** that can open pages in the user's browser, click, run
  JavaScript on a page and take a screenshot. The user must have the Guideflow
  extension in this browser.

Work in the workspace of the connector (`get_workspace`). If the user names
another workspace and the tools have a `workspaceId` field, pass that id to
every Guideflow call.

## Rules

- Work only on the guideflow the user named.
- **Click in the product only what the user said yes to.** A click in the live
  product does what it does for real: it can save, send, pay or delete. The
  clicks of the recording are the elements of the steps, one click per step.
  You list them before the start (section 0). In automatic mode the yes to
  that list covers them all. In manual mode you also ask before every click.
  A click on anything else needs its own yes in both modes: name the element
  and the page, and say what the click is likely to do.
- **A no to a click ends the run.** Do not go around the click by opening the
  next step's address: the state of the earlier steps would be lost. Clean up
  and report (section 6).
- **Type only text the user gave you for that field.** When a step needs text
  in a field, ask the user for the value, or use the one they gave at the
  start. Never type a password, a one-time code, a card or bank number, or the
  number of an identity document: ask the user to type these and to tell you
  when it is done.
- Never call `publish_guideflow`. The user reviews and publishes.
- Send edits to one guideflow one at a time. Wait for each call to finish.
- Do not start a recording with the Guideflow extension. The one exception is
  the capture page (section 4): it captures one step, in one tab.
- A new image shows everything on the page. Before a step gets one, check if
  it shows personal data or state of the user's own session that was not on
  the old image (names, emails, amounts, items in a cart, open menus, test
  data). Such a step is never updated without a yes for it, also in automatic
  mode.
- The id of a tab is the id your browser tool gives for it. If a tab id stops
  working, read the list of tabs again.
- "Window" is the whole browser window, with tabs and the address bar. "Page
  area" is the part that shows the page: `innerWidth` × `innerHeight`. The
  sizes of a step are page areas.
- Decide by the comparison of Guideflow (section 3), not by how the
  screenshots look to you. Use your own eyes only to explain what changed.

## 0. Ask first

Read the guideflow first (section 1): this changes nothing. Then, before you
open the product, tell the user these things and ask two questions in one
message:

- You will go through the steps in their order, as a person would. To get
  from one step to the next you click the element of the step. List these
  clicks: the step, the text of the element and its page. Mark the clicks
  whose element looks like it saves, sends, pays or deletes (for example
  "Save", "Send", "Pay", "Delete", "Invite"). List the fields that need text
  too, and ask for their values.
- For each step the Guideflow extension makes a capture: the browser window
  gets the size the step was recorded at for a few seconds and then goes back.
  The mark of the browser agent on the page is hidden for those seconds.
- A capture changes nothing in the guideflow until it is applied, and an
  applied update can be undone.

1. **Mode.** *Manual*: for each changed step you show the change and the user
   says yes or no. *Automatic*: you apply the updates of changed steps
   yourself and show all of them at the end, and the yes to the start is the
   yes to every click of the list. In manual mode you ask before each click.
2. **Start.** May you start, with these clicks? An earlier "update this
   guideflow" is not a yes to the points above. The user can take a click out
   of the list: the run then ends before that click.

If the user does not choose, use the manual mode.

## 1. Read the guideflow

1. Call `list_steps` for the guideflow.
2. Call `get_step` for every step. Keep for each step:
   - `step.imageUrl`, `step.width`, `step.height`, `step.hasHtml`;
   - `details.browserBar.url` — the page the step was recorded on;
   - `details.target` — the recorded element: `tag`, `text`, `attributes`,
     `selector`, `bounds`, `viewport`.
3. Overlay steps and steps without `details.browserBar.url` are not checked,
   but you go on to the next step after them.
4. Before your first resize, read `outerWidth` and `outerHeight` of the window
   and keep them: you need them at the end.

## 2. Go through the steps in their order

The state of the product builds up from step to step: a filter, an item in a
cart, an open dialog. So you reach each step from the step before it, as the
user did when they recorded it. Open a page by its address only for the first
step, and when the way through the steps is broken (see below).

1. Open `details.browserBar.url` of the first step in a new tab. If the page
   asks to sign in, stop and ask the user to sign in.
2. For each step, in order:
   1. Wait until the page has finished loading: no spinners, no empty tables.
   2. Check that the address of the tab is the step's `details.browserBar.url`
      (the path, without the query). If it is not, the way through the steps
      is broken: say so, and ask if you may open the step's address directly.
      Say that the state of the earlier steps can then be missing.
   3. Find the element (section 2.1) and check the step (section 3).
   4. Go to the next step: click this step's element once, on the element you
      found. In manual mode ask for a yes first. The click must be the one of
      your list: when the element you found has another text or stands on
      another page than you listed, ask again. A no ends the run (Rules). If
      the next step needs text in a field, type the value the user gave for
      it, or ask the user to type it (Rules).
3. Keep the product tab: the capture page (section 4) brings its own tab to
   the front, so switch back to the product tab before the next click.

### 2.1 Find the element

Find it with JavaScript:

- try each selector from `details.target.selector` (split by `, `), the first
  one first;
- if there is no selector or none matches, try the `id` or the `data-test`
  value from `details.target.attributes` (a JSON text: parse it first);
- then look for an element with the same `tag` and the same visible `text`.

Count what each try finds (`querySelectorAll`). Take a try only when it finds
exactly one element. A page can repeat an `id` or a `data-test`, for example in
every row of a list. When a try finds more than one, do not pick one of them by
its text: the text of the step's element may be the very thing that changed.
Go on to the next try. When no try gives exactly one element, the result is
"Element missing"; say that the page has several elements that look like it.
An element found only by the last try (tag and text) is a guess: say so.

Keep the selector that found it: the capture needs it. It must find the
element in the main page: an element inside a frame or a shadow root cannot be
captured, and such a step can only be checked by eye.

## 3. Check a step

1. "Element missing" and "Page not reachable" (the page does not open, or opens
   another page) need no capture: the user must re-record the step or pick
   another element.
2. Otherwise capture the step (section 4) and read `comparison` from
   `get_step_update`. Guideflow measures it, it is not seen by a model:
   - `screenshot.changedArea` — where the window changed, in percent of the
     window; `null` when nothing changed;
     `screenshot.changedPercent` — how much of the window changed, 0–100. Do not
     decide by this number: one changed word is far below 1;
   - for a step recorded as HTML, `html`: `addedTexts`, `removedTexts`,
     `addedElements`, `removedElements` and `changedStyles` (the element, the
     CSS property, its value before and after). A list has at most 30 items; the
     counts (`addedTextCount`, `changedStyleCount` and so on) say how many there
     are;
   - `screenshot.sameDensity` is `false` when the step was recorded on a screen
     with another pixel density (for example Retina against a normal monitor).
     The comparison is rough then: it can miss a small change, and it can show
     a change of a few percent that is not there. Look at both screenshots too, decide
     by what you see, and say so;
   - `screenshot` or `html` itself is `null` when it could not be compared: then
     decide this part by eye and say so. It does not mean "no change".
   - When only `changedStyles` has items and `screenshot.changedArea` is `null`,
     a stylesheet may not have loaded during the comparison. Capture the step
     once more and decide by the second result.
3. Decide:

| Result | When |
|---|---|
| Up to date | `screenshot.changedArea` is `null` (with `sameDensity: false`: you see no change in the screenshots), and for an HTML step all the counts in `html` are 0. |
| Only data changed | Everything that changed is data of the user's session: the added and removed texts are numbers, dates, times, names or counts, the added and removed elements only hold such data (for example rows of a table), no style changed, and the changed area is where they are. |
| Changed | Anything else: the layout, the texts of the interface, the styles, the element. |
| Element missing | See above. |
| Page not reachable | See above. |

4. Then:
   - **Up to date**: call `reject_step_update`. The proposal and its files are
     removed.
   - **Only data changed**: manual mode: show it and ask (section 5).
     Automatic mode: do not apply; list it in the report.
   - **Changed**: manual mode: show it and ask (section 5). Automatic mode:
     apply it (section 5, step 3), unless it shows personal data (Rules).

## 4. Capture a step

The Guideflow extension captures the product tab with the user's own session:
the screenshot, the full description of the element and, for a step recorded
as HTML, a new snapshot of the page. The result is a proposal with a number.

**The screen must be big enough.** The window must fit on the screen with the
page area at the recorded size plus the bars of the browser (about 150 px of
height). For a step with a screenshot Guideflow refuses a capture at any other
size; the capture page then shows `failed` with a text about another size. Ask
the user to move the browser to a bigger screen. For a step recorded as HTML
only the width must be the recorded one.

1. Open the capture page of Guideflow in another tab:

   `<Guideflow app>/<workspaceId>/settings/step-capture?flowId=<guideflowId>&slideId=<stepId>&tabId=<tab id>&selector=<selector, URL-encoded>`

   `<Guideflow app>` is `https://app.guideflow.com`, unless the user opens
   Guideflow at another address. If the page asks to sign in, stop and ask the
   user to sign in. Reuse this tab for the next steps: change its address.
2. Wait for the button `data-testid="start-capture"`. Check that
   `capture-flow`, `capture-step`, `capture-tab` and `capture-element` (all
   `data-testid`) are the guideflow, the step, the tab and the selector you
   mean. `capture-bad-link` means the address is wrong. Click the button (a
   click with JavaScript is fine). This click is in Guideflow, not in the
   product: it needs no yes of its own.
3. `data-testid="capture-status"` has `data-status`: `capturing`, then
   `proposed` or `failed`. It takes about 10 seconds; stop waiting after
   2 minutes.
   - `failed`: read `data-testid="capture-failure"`, tell it to the user and
     check this step by eye. Do not press the button again without a change.
   - `proposed`: read the number in `data-testid="proposal-id"`.
4. Call `get_step_update` with this number. Check that `guideflowId` and
   `stepId` are the ones you asked for and the status is `PROPOSED`.

## 5. Show a change and apply it

1. **Show it on one picture.** The capture page now shows the old and the new
   screenshot side by side (`data-testid` `update-previous-image` and
   `update-proposed-image`). When `screenshot.changedArea` is set, draw it on
   the new screenshot with JavaScript: a red frame, absolutely placed in the
   parent of the image, at `left: x%`, `top: y%`, `width: width%`,
   `height: height%` of the image. Scroll so both images are in view and take
   a screenshot of this tab. Give the user this picture and, in a few words,
   what changed: the texts, elements and styles from `comparison.html`, and what
   you see in the frame. Give both image links too (`previousImageUrl`, `proposedImageUrl`).
2. Manual mode: ask yes or no for this step. A no is `reject_step_update`.
3. Call `apply_step_update`. `CONFLICT` means the screenshot or the HTML of the
   step was changed after the capture: capture the step again, do not retry.
4. Call `get_step` and check:
   - `step.imageUrl` is the `proposedImageUrl`;
   - the hotspot moved with the element: `details.target.bounds` is in pixels
     of the page area, the place in `details.ctas` is in percent of it;
   - `step.width` is the width the step had before.

Do not leave a proposal open: each one is applied or rejected. Keep the number
of every applied update: it is needed for an undo.

### Put a step back

Only for an applied update. An undone update cannot be applied again; a new
capture is needed for that.

1. Call `undo_step_update` with the number of the update.
2. `CONFLICT` means the step was changed after the update. Say so and leave the
   step as it is. Do not retry: the answer will be the same.
3. Call `get_step` and check that the image, `details.target.bounds` and the
   hotspot are the old ones.

If a call fails, say which call and which error. Do not retry the same call
more than once.

## 6. Clean up and report

Clean up:

- If the size of the window changed, set the size you read at the start with
  your browser tool. A window that was in full screen or maximized cannot be
  put back this way: say so.
- Close every tab you opened: product pages and the capture page.
- No proposal stays open.

Final report:

- A table: step, result, updated or not, and how the step was reached (by the
  click of the step before, or by its address).
- In automatic mode: the picture of section 5 for each step you applied.
- The numbers of the updates you applied. Mark the ones you undid.
- What you could not do and why, and the steps that wait for the user (only
  data changed, personal data, element missing, page not reachable).
- What the clicks did in the product, as far as you could see it.
- A reminder that the guideflow is not published.
