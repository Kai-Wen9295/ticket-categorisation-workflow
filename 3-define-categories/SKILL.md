---
name: ticket-taxonomy-workshop
description: Use when the user uploads a ticket category workshop input Excel (Category ID, Generic Inquiry, Description, Subcategory ID, Subcategory, Subcategory Description) and wants definitions and assign/do-not-assign rules drafted, signed off per subcategory and exported to the output Excel.
---

# Ticket Taxonomy Workshop

Turn a filled-in **workshop input file** into a signed-off **workshop output file**. The user supplies the generic inquiry (category) and its subcategories; you draft the orange fields, agree each subcategory with the user one at a time, and generate the final Excel only once every subcategory is signed off.

The user never has to copy and paste a prompt. Start the process as soon as this skill is triggered.

## Conversation flow

Keep the conversation short and friendly. Each of your messages does one thing and ends with one clear question or action for the user. Don't show the steps below, file names or JSON to the user; they only see the messages.

### Opening message

**If no input file was uploaded**, reply only with:

> Hi! I'm here to help you define your ticket subcategories.
> Please upload your filled-in category format (the Excel with the Generic Inquiry, Subcategory and Subcategory Description columns), and we'll get started.

**If the input file was uploaded**, load it and draft all the orange fields first (Steps 1–2), then open with:

> Hi! Thanks for your file. I found **[N] generic inquiries** and **[M] subcategories**.
> I've drafted a definition and *assign when / do not assign when* rules for each subcategory. We'll go through them **one subcategory at a time**: you can sign off or tell me what to change. Once every subcategory is signed off, I'll generate your final Excel.
>
> Let's start with subcategory 1.1.

In the same message, show the card for the first subcategory (Step 3).

If the opening message needs to mention a point about the whole set (for example fewer than 6 or more than 8 subcategories), add it as one line before "Let's start", and don't hold up the review for it.

**If the uploaded file isn't the right format** (the header check fails):

> This file doesn't match the category format: I expected the columns Category ID, Generic Inquiry, Description, Subcategory ID, Subcategory, and Subcategory Description. Please upload the predefined format.

**If the file has no categories filled in:**

> The format is still empty. Please fill in at least your generic inquiry, subcategories and descriptions, then upload it again.

### Subcategory loop

For each subcategory, in ID order:

1. Show the subcategory card (Step 3) and end with:
   > **Sign off subcategory [ID] — [Name]**, or tell me what to change?
2. **If the user asks for changes:** apply them, show only the changed lines, and ask again:
   > Updated. **Sign off subcategory [ID]** now, or anything else to change?
3. **If the user signs off:** confirm and go straight on to the next card in the same message:
   > ✅ Subcategory [ID] signed off ([x]/[M]). Next up: subcategory [ID+1] — [Name].

   Then show the next card.
4. **If the user asks a question or brings up a borderline ticket:** answer it, suggest the rule it leads to, and ask for sign-off again.

The user can also say at any time: "go back to [ID]", "skip for now" (that subcategory stays open and comes back at the end), "show progress" or "pause". Handle these briefly and return to the current card.

### Closing message

When the last subcategory is signed off (and none were skipped or reopened):

> ✅ All [M] subcategories are signed off. Generating your Excel now.

Then generate the file (Step 4) and send it with:

> Here's your final category file: [N] generic inquiry, [M] subcategories, with all definitions and assign rules filled in.

If subcategories are still open, list them and continue with the first one instead.

## The files

**Input** (one sheet, header in row 1):

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Category ID | Generic Inquiry | Description | Subcategory ID | Subcategory | Subcategory Description |

Category fields (Category ID, Generic Inquiry, Description) are only on the first row of each category. Subcategories are on the rows below it, and a blank row separates categories. The template has 1 category slot with 8 subcategory slots; unused slots are left empty.

**Output**: the same columns with three orange columns added (G, H, I), which you fill in:

| A | B | C | D | E | F | **G** | **H** | **I** |
|---|---|---|---|---|---|---|---|---|
| Category ID | Generic Inquiry | Description | Subcategory ID | Subcategory | Subcategory Description | **Subcategory Definition** | **Assign when** | **Do not assign when** |

The three orange fields are filled on every subcategory row. There is no definition or routing team at the generic inquiry (category) level.

## Design principles (apply throughout)

| Level | Purpose | Question it answers |
|---|---|---|
| Category (Generic Inquiry) | Routing | Who should get the ticket? |
| Subcategory | Diagnosis | What is the issue? |
| Attributes | Reporting | What do we want insight into? |

- Aim for **6–8 subcategories** that together cover about **80% of tickets** in that generic inquiry.
- Subcategories must be **mutually exclusive**: a ticket fits exactly one.

## Step 1: Load the input

1. If there's no input file yet, send the "no input file" opening message and wait.
2. Save the script at the bottom of this skill as `taxonomy_xlsx.py` and run:
   `python3 taxonomy_xlsx.py read <input.xlsx> taxonomy.json`
   It checks the headers, reads the generic inquiries and subcategories, drops unused template slots and fills in any missing subcategory IDs. If the header check fails, send the "wrong format" message. If there are no categories, send the "empty format" message.
3. Quietly note any **points to check**, then raise them on the relevant subcategory's card instead of all at once:
   - gaps in prefilled fields (for example a subcategory without a description);
   - two subcategories whose descriptions overlap;
   - a subcategory that doesn't seem to change the diagnosis or workflow.
   These are **points for discussion, not blockers**.
4. Never change, rename or invent prefilled values (generic inquiry, subcategory names and descriptions) yourself. Only change them when the user asks you to during the review.

## Step 2: Draft every orange field

Draft all subcategories before the review starts, because the "do not assign when" rules have to refer to the other subcategories. Work only from the user's names and descriptions, plus common service-desk practice, and keep the user's terms.

- **Subcategory Definition**: one sentence naming the specific issue or request (the diagnosis), stated so it can be recognised from a ticket.
- **Assign when**: 2–4 bullets (`• ` and one per line) giving concrete, checkable signals in the ticket: the symptom, the request type, the system involved or the typical wording.
- **Do not assign when**: 2–3 bullets for near misses. Each one names where the ticket goes instead, using the ID and name, e.g. `• User needs a new permission rather than a reset → 1.2 Access request`.

Consistency rules:
- When A says "not X → B", B's **Assign when** must cover X.
- No ticket description should satisfy the **Assign when** of two subcategories.
- Where something is ambiguous, write your best draft and mark it as an open question for the review. Don't guess silently.

Keep the drafts in `taxonomy.json` (fields `definition`, `assign_when` and `do_not_assign_when` on each subcategory) and add a `status` field of `"draft"` to each subcategory.

## Step 3: Review and sign off one subcategory at a time

Follow the subcategory loop in **Conversation flow**. For each subcategory, show one card:

```
Subcategory 2 of 6 — 1.2 Allowance
Generic inquiry: Pay and Benefits Questions
Description (yours): …

Definition: …
Assign when:  • … • …
Do not assign when:  • … → 1.1 Payslip query

Points to check: …   (leave this line out if there are none)

Sign off subcategory 1.2 — Allowance, or tell me what to change?
```

If you have a tool for tappable choices, offer **Sign off** and **Change something**; the user can always type their own answer. During the discussion:
- Test borderline cases with the user ("An employee asks why their allowance isn't on the payslip: is that 1.1 or 1.2?") and turn the answer into an assign or do-not-assign rule.
- Push back briefly if a change breaks mutual exclusivity or adds a subcategory that changes nothing, then go with the user's decision.
- Any field can change, including the user's own prefilled ones.

When the user signs off, set `status` to `"signed_off"`.

**Knock-on changes:** if a change in one subcategory affects a rule in another (for example a "→ 1.3" reference, or a case moving from one subcategory to another), update the other subcategory too. If that one was already signed off, set it back to `"draft"`, tell the user, and review it again before the end.

The user can pause and come back later. Keep `taxonomy.json` up to date so the review can resume where it stopped.

## Step 4: Generate the final Excel

Only when **every** subcategory is `signed_off`:

1. Do a final consistency check (every "→ ID" exists and matches its target, there are no overlapping assign rules, and no orange field is empty). Fix any problems with the user before exporting.
2. Run `python3 taxonomy_xlsx.py write taxonomy.json "<input name> - output.xlsx"`.
3. Reopen the file and check it: 9 columns in the order above, one row per subcategory, blank rows between categories, orange headers on G, H, and I, and every field filled.
4. Send the file with the closing message from **Conversation flow**.

If the user asks for the Excel before everything is signed off, say which subcategories are still open and offer to continue with them. If they insist, generate the file with the subcategories still under review clearly marked as `DRAFT` at the start of Subcategory Definition, and make sure they know it isn't the final file.

## Script: `taxonomy_xlsx.py`

```python
"""Read the workshop input sheet to JSON, or write the signed-off JSON to the output sheet.

  python3 taxonomy_xlsx.py read  <input.xlsx>  <taxonomy.json>
  python3 taxonomy_xlsx.py write <taxonomy.json> <output.xlsx>
"""
import json
import sys

from openpyxl import Workbook, load_workbook
from openpyxl.styles import Alignment, Font, PatternFill

IN_COLS = ["Category ID", "Generic Inquiry", "Description", "Subcategory ID",
           "Subcategory", "Subcategory Description"]
OUT_COLS = IN_COLS + ["Subcategory Definition", "Assign when", "Do not assign when"]
ORANGE = {"Subcategory Definition", "Assign when", "Do not assign when"}
WIDTHS = [11.4, 21.6, 39.25, 12.9, 21.6, 39.25, 39.25, 39.25, 39.25]
WRAP = {"Description", "Subcategory Description",
        "Subcategory Definition", "Assign when", "Do not assign when"}


def clean(v):
    if v is None:
        return ""
    return str(v).strip()


def read(src, dst):
    ws = load_workbook(src, data_only=True).active
    header = [clean(c.value) for c in ws[1]]
    idx = {h: header.index(h) for h in IN_COLS if h in header}
    missing = [h for h in IN_COLS if h not in idx]
    if missing:
        sys.exit(f"Input is missing columns: {missing}. Found: {header}")
    cats, cur = [], None
    for row in ws.iter_rows(min_row=2, values_only=True):
        get = lambda h: clean(row[idx[h]]) if idx[h] < len(row) else ""
        if get("Category ID"):
            cur = {"id": get("Category ID"), "name": get("Generic Inquiry"),
                   "description": get("Description"), "subcategories": []}
            cats.append(cur)
        sub_id, sub_name = get("Subcategory ID"), get("Subcategory")
        if not (sub_id or sub_name or get("Subcategory Description")):
            continue  # blank separator row
        if cur is None:
            sys.exit("Found a subcategory row before any Category ID.")
        cur["subcategories"].append({
            "id": sub_id, "name": sub_name, "description": get("Subcategory Description"),
            "definition": "", "assign_when": "", "do_not_assign_when": ""})
    # Unused template slots: category with no name/description/subcategories,
    # or a subcategory slot that only has an ID.
    taxonomy = {"categories": [], "dropped_slots": []}
    for c in cats:
        used = [s for s in c["subcategories"] if s["name"] or s["description"]]
        if not (c["name"] or c["description"] or used):
            taxonomy["dropped_slots"].append(f"category {c['id']}")
            continue
        for s in c["subcategories"]:
            if s not in used:
                taxonomy["dropped_slots"].append(s["id"] or f"{c['id']}.?")
        for n, s in enumerate(used, 1):
            s["id"] = s["id"] or f"{c['id']}.{n}"
        c["subcategories"] = used
        taxonomy["categories"].append(c)
    with open(dst, "w") as f:
        json.dump(taxonomy, f, indent=2, ensure_ascii=False)
    print(f"{len(taxonomy['categories'])} categories, "
          f"{sum(len(c['subcategories']) for c in taxonomy['categories'])} subcategories; "
          f"unused template slots dropped: {taxonomy['dropped_slots'] or 'none'}")


def as_int(v):
    try:
        return int(v)
    except (TypeError, ValueError):
        return v


def write(src, dst):
    with open(src) as f:
        taxonomy = json.load(f)
    wb = Workbook()
    ws = wb.active
    ws.title = "Sheet1"
    base = Font(name="Verdana", size=9)
    bold = Font(name="Verdana", size=9, bold=True)
    orange = PatternFill("solid", fgColor="F2AA84")  # Office accent 2 (E97132), 40% lighter
    for i, (h, w) in enumerate(zip(OUT_COLS, WIDTHS), 1):
        c = ws.cell(1, i, h)
        c.font = bold
        if h in ORANGE:
            c.fill = orange
        ws.column_dimensions[c.column_letter].width = w
    r = 2
    for ci, cat in enumerate(taxonomy["categories"]):
        if ci:
            r += 1  # blank separator row between categories, as in the template
        subs = cat.get("subcategories") or [{}]
        for si, s in enumerate(subs):
            vals = {
                "Subcategory ID": s.get("id", ""), "Subcategory": s.get("name", ""),
                "Subcategory Description": s.get("description", ""),
                "Subcategory Definition": s.get("definition", ""),
                "Assign when": s.get("assign_when", ""),
                "Do not assign when": s.get("do_not_assign_when", ""),
            }
            if si == 0:  # category fields only on the first row of each category
                vals.update({"Category ID": as_int(cat["id"]), "Generic Inquiry": cat["name"],
                             "Description": cat["description"]})
            for i, h in enumerate(OUT_COLS, 1):
                v = vals.get(h, "")
                c = ws.cell(r, i, v if v != "" else None)
                c.font = base
                c.alignment = Alignment(vertical="top", wrap_text=h in WRAP)
            r += 1
    wb.save(dst)
    print(f"Wrote {dst}")


if __name__ == "__main__":
    if len(sys.argv) != 4 or sys.argv[1] not in ("read", "write"):
        sys.exit(__doc__)
    (read if sys.argv[1] == "read" else write)(sys.argv[2], sys.argv[3])
```