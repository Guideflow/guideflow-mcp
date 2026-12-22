---
name: update-guideflow
description: Check a Guideflow demo against the live product in the user's own browser and update the steps that are out of date. Use when the user asks to check, refresh or update a guideflow, says a demo is outdated, or says the product UI changed. Needs the Guideflow MCP connector and a browser tool (Claude in Chrome).
---

# Update a guideflow from the live product

You compare each step of a guideflow with the live product, show the user what
changed, and update the steps the user agrees to update.

You need two things. If one is missing, say so and stop.

- The **Guideflow MCP connector**. Always: `get_workspace`, `list_steps`,
  `get_step`. To update steps (for admins of a workspace with step updates):
  `get_step_update`, `apply_step_update`, `reject_step_update`,
  `undo_step_update`. Without them you can check the steps and report, but not
  update them.
- A **browser tool** that can open pages in the user's browser, run JavaScript
  on a page and take a screenshot.

Work in the workspace of the connector (`get_workspace`). If the user names
another workspace and the tools have a `workspaceId` field, pass that id to
every Guideflow call.

## Rules

- Work only on the guideflow the user named.
- Never type a password, a code or any other secret. If the product shows a
  sign-in page, stop and ask the user to sign in.
- Never change a step before the user says yes to that step.
- Never call `publish_guideflow`. The user reviews and publishes.
- Send edits to one guideflow one at a time. Wait for each call to finish.
- Do not start a recording with the Guideflow extension. The one exception is
  the capture page from section 5: it captures one step, in one tab, after the
  user said yes to that step.
- A new image shows everything on the page. Before a step gets one, tell the
  user if it shows:
  - personal data that was not on the old image (names, emails, amounts);
  - state of the user's own session that was not on the old image (items in a
    cart, open menus, filters, test data).
- The id of a tab is the id your browser tool gives for it. If a tab id stops
  working, read the list of tabs again.
- "Window" is the whole browser window, with tabs and the address bar. "Page
  area" is the part that shows the page: `innerWidth` × `innerHeight`. A resize
  call of a browser tool sets the window. The sizes of a step are page areas.
- Before your first resize, read `outerWidth` and `outerHeight` of the window
  and keep them: you need them to put the window back.
- Judge an image by the image file. A screenshot made by your browser tool can
  have the tool's own cursor or frame drawn on it; the image file has not.

## The order of work

1. Read the guideflow (section 1).
2. Look at the steps in the browser (section 2) and decide (section 3).
3. Report and ask (section 4).
4. Update the steps the user agreed to with a capture by the extension
   (section 5).
5. Clean up and give the final report (section 6).

## 1. Read the guideflow

1. Call `list_steps` for the guideflow.
2. Call `get_step` for every step. Keep for each step:
   - `step.imageUrl`, `step.width`, `step.height`, `step.hasHtml`;
   - `details.browserBar.url` — the page the step was recorded on;
   - `details.target` — the recorded element: `tag`, `text`, `attributes`,
     `selector`, `bounds`, `viewport`.
3. Leave out overlay steps and steps without `details.browserBar.url`.
4. A step with `hasHtml: true` is a snapshot of the page, not an image. Check
   it like the others.

## 2. Open each step on the live product

Steps on the same page share one visit: open the page once.

1. Open `details.browserBar.url` in a new tab.
2. If the page asks to sign in, stop and ask the user to sign in.
3. Make the page area the size of `details.target.viewport` (or
   `step.width` × `step.height` when there is no target). Resize the window,
   wait a second, then read `innerWidth` and `innerHeight` again: trust these
   numbers, not the answer of the resize call. If the page area is not the
   recorded size, say so in the report and do not compare the place of the
   element: at another size it moves only because the window is wider.
4. Wait until the page has finished loading. No spinners, no empty tables.
5. Find the element with JavaScript:
   - try each selector from `details.target.selector` (split by `, `), the
     first one first;
   - if there is no selector or none matches, try the `id` or the `data-test`
     value from `details.target.attributes` (a JSON text: parse it first);
   - then look for an element with the same `tag` and the same visible `text`.

   Count what each try finds (`querySelectorAll`). Take a try only when it
   finds exactly one element. A page can repeat an `id` or a `data-test`, for
   example in every row of a list. When a try finds more than one, do not
   pick one of them by its text: the text of the step's element may be the
   very thing that changed, and another of them may still have the old text.
   Go on to the next try. When no try gives exactly one element, the result
   is "Element missing", and say in the report that the page has several
   elements that look like it. An element found only by the last try (tag
   and text) is a guess: say so in the report.
6. Read its box with `getBoundingClientRect()` and its visible text, and read
   `innerWidth` and `innerHeight` of the page.
7. Look at the old image: open `step.imageUrl` in another tab, take a
   screenshot, close that tab. The browser shows a large image scaled down, so
   do not measure places on this screenshot.

## 3. Decide for each step

| Result | When |
|---|---|
| Up to date | The element is found, has the same text, is at about the same place, and the page looks like the step image. |
| Looks different | The element is fine, but the page around it changed (theme, layout, new blocks, other data). |
| Element changed | The element is found, but its text changed or it moved. |
| Element missing | The page opens, but the element is not on it. |
| Page not reachable | The page does not open, or opens another page. |

Compare the place of the element only when the page area has the recorded
size. An old image with a loading spinner or without the element is out of
date even when the live page is fine.

## 4. Report and ask

Show one table: step number, result, what changed in a few words. Say what in
the user's session would get into a new image (see Rules): report it and let
the user clean it; do not change the state of the product yourself. Then ask
which steps to update. Do not update "Element missing" or "Page not reachable"
steps: the user must re-record them or pick another element.

## 5. Update a step with a capture by the extension

Use this way when the connector has `get_step_update`. The Guideflow
extension stores the screenshot, the full description of the element
(selectors, attributes, text) and, for a step recorded as HTML, a new snapshot
of the page. The result is a proposal: nothing changes in the guideflow until
you apply it, and an applied update can be undone.

The extension captures the tab where you checked the step, with the user's own
session. The user must have the Guideflow extension in this browser and be an
admin of the workspace.

The capture works also when you could not resize the window: the extension
sets the page area to the recorded size itself.

**The screen must be big enough.** The window must fit on the screen with the
page area at the recorded size plus the bars of the browser (about 150 px of
height). On a smaller screen the page area comes out smaller (for example
1440 × 806 for a step recorded at 1440 × 810). For a step with a screenshot
Guideflow refuses a capture at any size that is not the recorded one: the
capture page shows `failed` with a text about another size. If the screen is
too small, tell the user before the capture and ask them to move the browser
to a bigger screen. For a step recorded as HTML only the width must be the
recorded one: a lower page area is accepted, and the step gets the new height.

When the capture ends, the extension puts the window back as it was: its
place, its size, and full screen if it was in full screen.

Before you start, tell the user these things and wait for a yes. An earlier
"update this step" is not a yes to them. If the user has not yet said yes to
the step, ask for that in the same message. Pick the selector (step 2 below)
first, so the message can name it.

- The browser window gets the size the step was recorded at for the time of
  the capture.
- The mark of the browser agent on the page is hidden for a few seconds.

The mouse cursor does not get into the capture, so you do not have to move
it away.

Then:

1. Keep the tab from section 2 open, on the screen of the step, with the
   element on the page. Its tab id is the one your browser tool uses. The page
   must be on the same site the step was recorded on: Guideflow refuses a
   capture on another site.
2. Pick one CSS selector for the element. It must match exactly one element in
   this tab right now, and that element must be the one of the step. Take a
   part of `details.target.selector`, or build `#<id>` from the `id` in
   `details.target.attributes`. The selector must find the element in the main
   page: an element inside a frame or a shadow root cannot be captured this
   way.
3. Open the capture page of Guideflow in another tab:

   `<Guideflow app>/<workspaceId>/settings/step-capture?flowId=<guideflowId>&slideId=<stepId>&tabId=<tab id>&selector=<selector, URL-encoded>`

   `<Guideflow app>` is `https://app.guideflow.com`, unless the user opens
   Guideflow at another address. If the page asks to sign in, stop and ask the
   user to sign in.
4. Wait until the page has loaded: the button `data-testid="start-capture"` is
   on it. Read `capture-flow`, `capture-step`, `capture-tab` and
   `capture-element` (all `data-testid`) and check that they are the guideflow,
   the step, the tab and the selector you mean. `capture-bad-link` on the page
   means the address is wrong. Then click the button (a click with JavaScript
   is fine). Nothing starts before it is pressed.
5. The element with `data-testid="capture-status"` has `data-status`: `ready`
   before the click, `capturing` after it, then `proposed` or `failed`. Wait
   for one of the last two. It takes about 10 seconds; stop waiting after
   2 minutes.
   - `failed`: read the text in `data-testid="capture-failure"`, tell it to the
     user and stop for this step. Do not press the button a second time
     without a change (for example, the tab was on another screen).
   - `proposed`: read the number in `data-testid="proposal-id"`.
6. Call `get_step_update` with this number. Check that `guideflowId` and
   `stepId` are the ones you asked for and the status is `PROPOSED`.
7. Look at `proposedImageUrl` yourself. Give the user both images
   (`previousImageUrl`, `proposedImageUrl`; links are enough) and a short list
   of what differs. Say what the new image shows from the user's session or of
   personal data (see Rules). An image two times wider than the step is
   normal: it comes from a screen with double density.
8. Call `apply_step_update` when the user says yes, `reject_step_update` when
   the user says no. Do not leave a proposal open. Keep the product tab open
   until then: a new capture can be needed. `CONFLICT` on apply means the
   screenshot or the HTML of the step was changed after the capture: capture
   the step again, do not retry the apply.
9. After an apply, call `get_step` and check:
   - `step.imageUrl` is the `proposedImageUrl`;
   - the hotspot moved with the element. `details.target.bounds` is in pixels
     of the page area, the place in `details.ctas` is in percent of it: the
     shift of `ctas[].y` × `viewport.height` / 100 is the shift of `bounds.y`,
     and the same for `x` with the width;
   - `step.width` × `step.height` is the size the step had before.

   Give the user the number of the update: it is needed for an undo.

### Put the old step back

Only for an update that was applied. The user must know that an undone update
cannot be applied again and a new capture is needed for that. If you said it
before the user asked for the undo, do not ask again.

1. Call `undo_step_update` with the number of the update.
2. `CONFLICT` means the step was changed after the update. Say so and leave the
   step as it is. Do not retry: the answer will be the same.
3. Call `get_step` and check that the image, the size of the step,
   `details.target.bounds` and the hotspot are the old ones.

If an update fails, say at which call and with which error. Do not retry the
same call more than once.

## 6. Clean up and report

Clean up:

- If the size of the window changed, set the size you read at the start with
  your browser tool, before you close the last tab. A window that was in full
  screen or maximized cannot be put back this way: say so.
- Close every tab you opened: product pages, the capture page, old images. An
  empty list of tabs after that, or an answer that the group of tabs is gone,
  is normal.
- No proposal stays open: each one is applied or rejected.

Final report:

- A table: step, result, updated or not. Write "applied, then undone" for a
  step you put back, and say that it is still out of date.
- The numbers of the updates you applied. Mark the ones you undid.
- What you could not do and why.
- What stays after you: rejected and undone updates with their images, a
  changed window.
- A reminder that the guideflow is not published.
