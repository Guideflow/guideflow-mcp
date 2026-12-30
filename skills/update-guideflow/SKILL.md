---
name: update-guideflow
description: Update the steps of a Guideflow demo from the live product in the user's own browser. Use when the user asks to update or refresh a guideflow, says a demo is outdated, or says the product UI changed. Needs the Guideflow MCP connector and a browser tool (Claude in Chrome).
---

# Update a guideflow from the live product

You go through the steps of a guideflow on the live product, in their order,
and give each step a new capture of its screen. When the user asks to update a
guideflow, start at once: do not ask for a mode or for a yes to start.

You need two things. If one is missing, say so and stop.

- The **Guideflow MCP connector** with `get_workspace`, `list_steps`,
  `get_step` and `undo_step_update`. Step updates are for admins of a
  workspace with step updates.
- A **browser tool** that can open pages in the user's browser, click and run
  JavaScript on a page. The user must have the Guideflow extension in this
  browser.

Work in the workspace of the connector (`get_workspace`). If the user names
another workspace and the tools have a `workspaceId` field, pass that id to
every Guideflow call.

## Rules

- Work only on the guideflow the user named.
- **The user keeps looking at the product.** Never bring a Guideflow page to
  the front, never take a screenshot of it, and never change the size of the
  browser window. The capture page (section 3) stays in a background tab: you
  work with it through JavaScript only.
- **Click in the product only the elements of the steps**, one click per step,
  to get from a step to the next one. A click in the live product does what it
  does for real. Stop and ask before a click when the element looks like it
  pays, sends, deletes or invites (for example "Pay", "Send", "Delete",
  "Invite"): name the element and the page. A click on anything that is not
  the element of a step also needs a yes.
- **A no to a click ends the run.** Do not go around the click by opening the
  next step's address: the state of the earlier steps would be lost.
- **Type only text the user gave you for that field.** Never type a password,
  a one-time code, a card or bank number, or the number of an identity
  document: ask the user to type these and to tell you when it is done.
- Never call `publish_guideflow`. The user reviews and publishes.
- Send edits to one guideflow one at a time. Wait for each call to finish.
- Do not start a recording with the Guideflow extension. The one exception is
  the capture page (section 3): it captures one step, in one tab.
- The id of a tab is the id your browser tool gives for it. If a tab id stops
  working, read the list of tabs again.

## 1. Read the guideflow

1. Call `list_steps` for the guideflow.
2. Call `get_step` for every step. Keep for each step:
   - `details.browserBar.url` — the page the step was recorded on;
   - `details.target` — the recorded element: `tag`, `text`, `attributes`,
     `selector`.
3. Overlay steps and steps without `details.browserBar.url` are not updated,
   but you go on to the next step after them.

## 2. Go through the steps in their order

The state of the product builds up from step to step: a filter, an item in a
cart, an open dialog. So you reach each step from the step before it, as the
user did when they recorded it. Open a page by its address only for the first
step, and when the way through the steps is broken (see below).

1. Open `details.browserBar.url` of the first step in a tab. If the page asks
   to sign in, stop and ask the user to sign in.
2. For each step, in order:
   1. Wait until the page has finished loading: no spinners, no empty tables.
   2. Check that the address of the tab is the step's `details.browserBar.url`
      (the path, without the query). If it is not, the way through the steps
      is broken: open the step's address directly and say so in the report.
   3. Find the element (section 2.1).
   4. Capture the step (section 3). The step is updated by the capture.
   5. Go to the next step: click this step's element once (Rules). If the next
      step needs text in a field, type the value the user gave for it, or ask
      the user to type it.

### 2.1 Find the element

Find it with JavaScript:

- try each selector from `details.target.selector` (split by `, `), the first
  one first;
- if there is no selector or none matches, try the `id` or the `data-test`
  value from `details.target.attributes` (a JSON text: parse it first);
- then look for an element with the same `tag` and the same visible `text`.

Count what each try finds (`querySelectorAll`). Take a try only when it finds
exactly one element. When no try gives exactly one element, the step is not
updated: the result is "Element missing". Go on with the next step by its
address.

Prefer the control the visitor clicks over a container around it. When the
element you found is a large wrapper (it covers more than a third of the
window, or has `aria-hidden="true"` or `tabindex="-1"`), look inside the same
block for a visible button or link:

- first one whose visible text is the text of the step's CTA
  (`details.ctas[0].text`, without the HTML tags);
- then one with the same `href` as the recorded element;
- then, when the block has one main button, that button.

Take it only when exactly one visible element matches, and use its selector
for the capture. When none matches, capture the wrapper and say so in the
report. If the text of the CTA no longer names anything on the page, say which
buttons the block has now and ask which one the step is for.

Keep the selector that found it: the capture needs it. It must find the
element in the main page: an element inside a frame or a shadow root cannot be
captured.

## 3. Capture a step

The Guideflow extension captures the product tab with the user's own session:
the screenshot, the description of the element and, for a step recorded as
HTML, a new snapshot of the page. The window keeps its size: the step takes
the size the page has. The step gets the capture at once: there is nothing to
apply and nothing to compare. The result is an update with a number.

The extension takes the screenshot through the Chrome debugger, only for that
moment. Chrome can show a "started debugging this browser" bar for a moment:
this is expected.

1. Open the capture page of Guideflow in a **background tab**, and keep the
   product tab in front:

   `<Guideflow app>/<workspaceId>/settings/step-capture?flowId=<guideflowId>&slideId=<stepId>&tabId=<tab id>&selector=<selector, URL-encoded>`

   `<Guideflow app>` is `https://app.guideflow.com`, unless the user opens
   Guideflow at another address. If the page asks to sign in, stop and ask the
   user to sign in. Reuse this tab for the next steps: change its address.
2. With JavaScript in that tab: wait for the button
   `data-testid="start-capture"` and click it. `capture-bad-link` means the
   address is wrong.
3. With JavaScript in that tab: read `data-status` of
   `data-testid="capture-status"`: `capturing`, then `updated` or `failed`.
   It takes about 10 seconds; stop waiting after 2 minutes.
   - `failed`: read `data-testid="capture-failure"`. The step is not updated;
     put the text into the report. Do not press the button again.
   - `updated`: the step has the new capture. Read the number of the update in
     `data-testid="update-id"` and keep it: it is needed for an undo.

Do not compare the old and the new screen and do not ask before a capture.

## 4. Put a step back

Only when the user asks.

1. Call `undo_step_update` with the number of the update.
2. `CONFLICT` means the step was changed after the update, by a person or by a
   newer update. Say so and leave the step as it is. When a step was updated
   several times, undo the newest update first.

If a call fails, say which call and which error. Do not retry the same call
more than once.

## 5. Clean up and report

- Close the capture tab and the product tabs you opened.
- A short table: step, updated or not (and why not), the number of the update.
- A reminder that the guideflow is not published, and that every update can be
  undone by its number.
