# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/bid-management/test-plans/tender-process/bid-supply-chain-management.spec.ts >> BID-SCM — BID: Supply Chain Management >> TC-03: Publish Tender
- Location: projects/bid-management/test-plans/tender-process/bid-supply-chain-management.spec.ts:1015:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('row').filter({ hasText: 'REF2027-0805' }).filter({ hasText: 'Publish Tender' }).first()
Expected: visible
Timeout: 30000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('row').filter({ hasText: 'REF2027-0805' }).filter({ hasText: 'Publish Tender' }).first() with timeout 30000ms
  - waiting for getByRole('row').filter({ hasText: 'REF2027-0805' }).filter({ hasText: 'Publish Tender' }).first()

```

```yaml
- complementary:
  - menu:
    - menuitem "menu-unfold SupplyChain Management":
      - img "menu-unfold"
      - text: SupplyChain Management
    - menuitem "container Bid Management":
      - img "container"
      - text: Bid Management
    - menuitem "file-text Contract Management":
      - img "file-text"
      - text: Contract Management
    - menuitem "account-book Requisition":
      - img "account-book"
      - text: Requisition
    - menuitem "apartment Workflows":
      - img "apartment"
      - text: Workflows
    - menuitem "setting Configurations":
      - img "setting"
      - text: Configurations
    - menuitem "tool Administration":
      - img "tool"
      - text: Administration
  - img "menu-unfold"
- banner:
  - button "edit":
    - img "edit"
  - paragraph: Shesha/header v9
  - text: Live
  - img "close"
  - link:
    - /url: /
    - img
  - text: Live Mode
  - switch "Switch to Edit mode"
  - img "block"
  - text: Latest Tumisang Modula
  - img "down"
  - img "user"
- main:
  - button "edit":
    - img "edit"
  - paragraph: Shesha.Workflow/workflows-inbox v7
  - text: Live
  - img "close"
  - heading "Incoming Items" [level=4]
  - textbox
  - button "search":
    - img "search"
  - button "filter":
    - img "filter"
  - button "sliders":
    - img "sliders"
  - list:
    - listitem: 1-10 of 222 items
    - listitem "Previous Page":
      - button "left" [disabled]:
        - img "left"
    - listitem "1"
    - listitem "2"
    - listitem "3"
    - listitem "Next 3 Pages":
      - img "double-right"
      - text: •••
    - listitem "23"
    - listitem "Next Page":
      - button "right":
        - img "right"
    - listitem:
      - combobox "Page Size"
      - text: 10 / page
  - button "reload":
    - img "reload"
  - button "download Export":
    - img "download"
    - text: Export
  - table:
    - row "Ref No Initiator Type Name Action Required Received Date Target Date Status Period In Possession":
      - columnheader
      - columnheader "Ref No":
        - text: Ref No
        - separator
      - columnheader "Initiator":
        - text: Initiator
        - separator
      - columnheader "Type":
        - text: Type
        - separator
      - columnheader "Name":
        - text: Name
        - separator
      - columnheader "Action Required":
        - text: Action Required
        - separator
      - columnheader "Received Date":
        - text: Received Date
        - separator
      - columnheader "Target Date":
        - text: Target Date
        - separator
      - columnheader "Status":
        - text: Status
        - separator
      - columnheader "Period In Possession":
        - text: Period In Possession
        - separator
    - rowgroup:
      - row "search REF2026-1308 Maand-awe Mamathuntsha Tender Process Tender REF2026-1308 - TC-01 Automated Draft Tender run-myb78pf0 - 90/10 Compulsory Hybrid Consolidate Responses 31/12/2026 Advertised 1 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=1b2af0dc-1fe1-479e-a3af-812055e3538e&todoid=be905731-acbb-4ce8-a23b-626c22fe1a0b
            - img "search"
        - cell "REF2026-1308"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1308 - TC-01 Automated Draft Tender run-myb78pf0 - 90/10 Compulsory Hybrid"
        - cell "Consolidate Responses"
        - cell "31/12/2026"
        - cell
        - cell "Advertised"
        - cell "1 day(s) ago"
      - row "search REF2026-1300 Maand-awe Mamathuntsha Tender Process Tender REF2026-1300 - TC-01 Automated Draft Tender run-my9rekvu - 90/10 Compulsory Hybrid Upload Appointment letter 30/12/2026 Adjudicate In Progress 2 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=cdbc18b5-277a-403f-89f5-6b844f4f9202&todoid=32d7938e-3ff6-4f21-8a3e-74c80fdf669e
            - img "search"
        - cell "REF2026-1300"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1300 - TC-01 Automated Draft Tender run-my9rekvu - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "30/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "2 day(s) ago"
      - row "search REF2026-1296 Maand-awe Mamathuntsha Tender Process Tender REF2026-1296 - TC-01 Automated Draft Tender run-my9hagbu - 90/10 Compulsory Hybrid Upload Appointment letter 30/12/2026 Adjudicate In Progress 2 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=8923fb41-12f0-424f-aea5-d614d42c8514&todoid=2ce67c8e-29eb-40d4-b993-9c1e0ff36780
            - img "search"
        - cell "REF2026-1296"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1296 - TC-01 Automated Draft Tender run-my9hagbu - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "30/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "2 day(s) ago"
      - row "search REF2026-1284 Maand-awe Mamathuntsha Tender Process Tender REF2026-1284 - TC-01 Automated Draft Tender run-my825lz2 - 90/10 Compulsory Hybrid Upload Appointment letter 29/12/2026 Adjudicate In Progress 3 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=f9072a4d-8481-4cfb-b955-a9aebfa77430&todoid=f0aad831-adab-4b21-aaef-a557198d1046
            - img "search"
        - cell "REF2026-1284"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1284 - TC-01 Automated Draft Tender run-my825lz2 - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "29/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "3 day(s) ago"
      - row "search REF2026-1279 Maand-awe Mamathuntsha Tender Process Tender REF2026-1279 - TC-01 Automated Draft Tender run-my6v6r91 - 90/10 Compulsory Hybrid Upload Appointment letter 28/12/2026 Adjudicate In Progress 4 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=fd946705-d1d8-494d-ad8c-07a73decf64c&todoid=9723ea55-d54d-4246-b61b-abf98e87850d
            - img "search"
        - cell "REF2026-1279"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1279 - TC-01 Automated Draft Tender run-my6v6r91 - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "28/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "4 day(s) ago"
      - row "search REF2026-1275 Maand-awe Mamathuntsha Tender Process Tender REF2026-1275 - TC-01 Automated Draft Tender run-my6mkpvj - 90/10 Compulsory Hybrid Upload Appointment letter 28/12/2026 Adjudicate In Progress 4 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=acb7848c-a071-4551-a93b-2378464dfaa7&todoid=bf562dc6-d606-4035-b030-8eb345238f38
            - img "search"
        - cell "REF2026-1275"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1275 - TC-01 Automated Draft Tender run-my6mkpvj - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "28/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "4 day(s) ago"
      - row "search REF2026-1270 Maand-awe Mamathuntsha Tender Process Tender REF2026-1270 - TC-01 Automated Draft Tender run-my5esylf - 90/10 Compulsory Hybrid Upload Appointment letter 27/12/2026 Adjudicate In Progress 5 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=0988e179-d735-4203-8257-1574cf4556ab&todoid=52153b27-e3b6-4482-bec2-9a3c22bef30d
            - img "search"
        - cell "REF2026-1270"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1270 - TC-01 Automated Draft Tender run-my5esylf - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "27/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "5 day(s) ago"
      - row "search REF2026-1265 Maand-awe Mamathuntsha Tender Process Tender REF2026-1265 - TC-01 Automated Draft Tender run-my5741ma - 90/10 Compulsory Hybrid Upload Appointment letter 27/12/2026 Adjudicate In Progress 5 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=5dcf2a21-619a-47e4-aba9-532e4c95dd06&todoid=a8e388fe-e263-4c8b-bedd-d9ff16a6b162
            - img "search"
        - cell "REF2026-1265"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1265 - TC-01 Automated Draft Tender run-my5741ma - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "27/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "5 day(s) ago"
      - row "search REF2026-1259 Maand-awe Mamathuntsha Tender Process Tender REF2026-1259 - TC-01 Automated Draft Tender run-my403oyu - 90/10 Compulsory Hybrid Upload Appointment letter 26/12/2026 Adjudicate In Progress 6 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=c9033024-aab6-49dc-b179-2c238676ebe7&todoid=76b7eda0-fa99-4bbd-b359-3e3e510420eb
            - img "search"
        - cell "REF2026-1259"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1259 - TC-01 Automated Draft Tender run-my403oyu - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "26/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "6 day(s) ago"
      - row "search REF2026-1254 Maand-awe Mamathuntsha Tender Process Tender REF2026-1254 - TC-01 Automated Draft Tender run-my3rqa2n - 90/10 Compulsory Hybrid Upload Appointment letter 26/12/2026 Adjudicate In Progress 6 day(s) ago":
        - cell "search":
          - link "search":
            - /url: /shesha/workflow-action?id=8bde2bd7-217f-442b-b72b-ed90349ebebd&todoid=7868c6ab-4f31-4efc-b86c-c1115dee9960
            - img "search"
        - cell "REF2026-1254"
        - cell "Maand-awe Mamathuntsha"
        - cell "Tender Process"
        - cell "Tender REF2026-1254 - TC-01 Automated Draft Tender run-my3rqa2n - 90/10 Compulsory Hybrid"
        - cell "Upload Appointment letter"
        - cell "26/12/2026"
        - cell
        - cell "Adjudicate In Progress"
        - cell "6 day(s) ago"
- alert
```

# Test source

```ts
  930  |     // ---- Step 2 → 3: Response Documents (pre-populated list) ---------------------
  931  |     // Signature: the "Instructions" column header is unique to this step.
  932  |     await advance(page.getByRole('columnheader', { name: 'Instructions' }));
  933  | 
  934  |     // ---- Step 3 → 4: Technical Evaluation ---------------------------------------
  935  |     await advance(page.getByText('Technical Evaluation Criteria'));
  936  | 
  937  |     // Add one criterion. Scope to the eval-criteria table (the one with a "Max Points"
  938  |     // column) so we don't hit the Response-Documents add-row, which looks similar.
  939  |     const evalTable = page.getByRole('table').filter({ has: page.getByRole('columnheader', { name: 'Max Points' }) });
  940  |     const addRow = evalTable.getByRole('row').filter({ has: page.getByRole('button', { name: 'plus-circle' }) });
  941  |     await addRow.getByRole('textbox').nth(0).fill('TEC-01');
  942  |     await addRow.getByRole('textbox').nth(1).fill('Technical Capability');
  943  |     await addRow.getByRole('textbox').nth(2).fill('Demonstrated technical capability and relevant experience');
  944  |     await addRow.getByRole('spinbutton').fill('100');
  945  |     await addRow.getByRole('button', { name: 'plus-circle' }).click();
  946  |     await expect(page.getByRole('cell', { name: 'TEC-01' })).toBeVisible({ timeout: 10000 });
  947  |     await formItem(page, 'Minimum score required').getByRole('spinbutton').fill('60');
  948  | 
  949  |     // ---- Step 4 → 5: Summary → Submit -------------------------------------------
  950  |     const submit = page.getByRole('button', { name: 'Submit', exact: true });
  951  |     await advance(submit);
  952  |     await expect(submit).toBeEnabled({ timeout: 15000 });
  953  |     await submit.click();
  954  | 
  955  |     // ASSERT (BLOCKING) submit succeeds and returns to the My Items workflow list
  956  |     await page.waitForURL(/workflows-my-items/, { timeout: 30000 });
  957  |     await expect(page.getByRole('cell', { name: 'Tender Process' }).first()).toBeVisible({ timeout: 15000 });
  958  |   });
  959  | 
  960  |   // ADO Test Case #57497: https://dev.azure.com/boxfusion/PD-SupplyChainManagement/_workitems/edit/57497
  961  |   // Happy path: the reviewer (MhlotiM) opens a submitted tender from the Inbox, reviews the
  962  |   // read-only tabs, approves it and submits — the item then leaves the Review-and-Approve inbox.
  963  |   // Targets a tender created by the TC-01 spec ("TC-01 Automated Draft Tender ...") so the test
  964  |   // is self-supplying and re-runnable (each run consumes one such item; TC-01 replenishes them).
  965  |   test('TC-02: Review and Approve', async ({ page }) => {
  966  |     test.setTimeout(120_000);
  967  |     await loginAs(page, REVIEWER);
  968  |     await openInbox(page);
  969  | 
  970  |     // ASSERT Inbox list and Export button are shown
  971  |     await expect(page.getByRole('heading', { name: 'Incoming Items' })).toBeVisible({ timeout: 30000 });
  972  |     await expect(page.getByRole('button', { name: /export/i })).toBeVisible({ timeout: 30000 });
  973  | 
  974  |     // STEP: open a "Review and Approve" tender (one of our TC-01 test tenders) via its
  975  |     // magnifying-glass link. Dismiss the Workflows flyout first so it can't intercept the click.
  976  |     await page.getByRole('heading', { name: 'Incoming Items' }).click();
  977  |     const targetRow = page.getByRole('row')
  978  |       .filter({ hasText: tenderMatch() })
  979  |       .filter({ hasText: 'Review and Approve' })
  980  |       .first();
  981  |     await expect(targetRow).toBeVisible({ timeout: 30000 });
  982  |     // Open the row by navigating to its href, not a positional click: the Workflows accordion
  983  |     // flyout ("My Items" nav-link) can overlap the table and intercept the click. goto avoids that.
  984  |     const rowHref = await targetRow.getByRole('link').first().getAttribute('href');
  985  |     await page.goto(rowHref.startsWith('http') ? rowHref : `${APP_URL.replace('/login', '')}${rowHref}`);
  986  | 
  987  |     // ASSERT (BLOCKING) the item opens on the "Review and Approve" page
  988  |     await expectOnPage(page, 'Review and Approve Tender Details');
  989  | 
  990  |     // NEGATIVE (opt-in SEND_BACKS): send this stage back to "Capture Tender Details", have that actor re-action
  991  |     // it, then return here and carry on with the happy path — the chain still completes.
  992  |     await sendBackAndReturn(page, { stageNo: 2, stage: 'Review and Approve Tender Details', previous: 'Capture Tender Details', actor: REVIEWER });
  993  | 
  994  |     // STEP: review read-only details on the Tender Details tab, then the Publication tab
  995  |     await expect(page.getByText('Evaluation Criteria', { exact: true })).toBeVisible({ timeout: 15000 });
  996  |     await expect(page.getByText(EVAL_CRITERIA).first()).toBeVisible();
  997  |     await page.getByRole('tab', { name: 'Publication' }).click();
  998  |     await expect(page.getByText('Hybrid').first()).toBeVisible({ timeout: 15000 });
  999  | 
  1000 |     // STEP: approve the tender, then submit (Submit enables once a response is chosen)
  1001 |     await page.getByRole('button', { name: 'check-circle Approve' }).click();
  1002 |     const submit = page.getByRole('button', { name: 'Submit', exact: true });
  1003 |     await expect(submit).toBeEnabled({ timeout: 15000 });
  1004 |     await submit.click();
  1005 | 
  1006 |     // ASSERT (BLOCKING) the approval submits and returns to a workflow list (out of the inbox)
  1007 |     await page.waitForURL(/workflows-(my-items|inbox)/, { timeout: 30000 });
  1008 |   });
  1009 | 
  1010 |   // ADO Test Case #57500: https://dev.azure.com/boxfusion/PD-SupplyChainManagement/_workitems/edit/57500
  1011 |   // Happy path: the publisher (TumisangM) opens an approved tender from the Inbox, reviews the
  1012 |   // read-only details, selects a publication method, confirms and submits — the tender becomes
  1013 |   // Advertised and advances to the Consolidate Responses stage. Targets a TC-01 test tender
  1014 |   // (supplied by a prior TC-02 approval), so it's self-supplying and re-runnable.
  1015 |   test('TC-03: Publish Tender', async ({ page }) => {
  1016 |     test.setTimeout(120_000);
  1017 |     await loginAs(page, PUBLISHER);
  1018 |     await openInbox(page);
  1019 | 
  1020 |     // ASSERT Inbox list and Export button are shown
  1021 |     await expect(page.getByRole('heading', { name: 'Incoming Items' })).toBeVisible({ timeout: 30000 });
  1022 |     await expect(page.getByRole('button', { name: /export/i })).toBeVisible({ timeout: 30000 });
  1023 | 
  1024 |     // STEP: open a "Publish Tender" tender (one of our TC-01 test tenders) via its magnifying-glass.
  1025 |     await page.getByRole('heading', { name: 'Incoming Items' }).click();
  1026 |     const targetRow = page.getByRole('row')
  1027 |       .filter({ hasText: tenderMatch() })
  1028 |       .filter({ hasText: 'Publish Tender' })
  1029 |       .first();
> 1030 |     await expect(targetRow).toBeVisible({ timeout: 30000 });
       |                             ^ Error: expect(locator).toBeVisible() failed
  1031 |     // Open the row by navigating to its href, not a positional click: the Workflows accordion
  1032 |     // flyout ("My Items" nav-link) can overlap the table and intercept the click. goto avoids that.
  1033 |     const rowHref = await targetRow.getByRole('link').first().getAttribute('href');
  1034 |     await page.goto(rowHref.startsWith('http') ? rowHref : `${APP_URL.replace('/login', '')}${rowHref}`);
  1035 | 
  1036 |     // ASSERT (BLOCKING) the item opens on the "Publish Tender" page
  1037 |     await expectOnPage(page, 'Publish Tender');
  1038 | 
  1039 |     // NEGATIVE (opt-in SEND_BACKS): send this stage back to "Review and Approve Tender Details", have that actor re-action
  1040 |     // it, then return here and carry on with the happy path — the chain still completes.
  1041 |     await sendBackAndReturn(page, { stageNo: 3, stage: 'Publish Tender', previous: 'Review and Approve Tender Details', actor: PUBLISHER });
  1042 |     await expect(page.getByText(EVAL_CRITERIA).first()).toBeVisible({ timeout: 15000 });
  1043 | 
  1044 |     // STEP: select a publication method (mandatory) and tick the confirmation checkbox.
  1045 |     // The confirmation checkbox has no accessible name; find the innermost block that holds
  1046 |     // both the confirm text and a checkbox (the app text uses "l" typos, so match a safe substring).
  1047 |     await page.getByRole('checkbox', { name: 'Supplier Portal' }).check();
  1048 |     await page.locator('div')
  1049 |       .filter({ hasText: 'publish the Tender' })
  1050 |       .filter({ has: page.getByRole('checkbox') })
  1051 |       .last()
  1052 |       .getByRole('checkbox')
  1053 |       .check();
  1054 | 
  1055 |     // STEP: submit to publish the tender
  1056 |     const submit = page.getByRole('button', { name: 'Submit', exact: true });
  1057 |     await expect(submit).toBeEnabled({ timeout: 15000 });
  1058 |     await submit.click();
  1059 | 
  1060 |     // ASSERT (BLOCKING) the tender is published and advances (Consolidate Responses) or returns to a list
  1061 |     await expect(async () => {
  1062 |       const advanced = await page.getByText('Consolidate Responses').first().isVisible().catch(() => false);
  1063 |       const listed = /workflows-(my-items|inbox)/.test(page.url());
  1064 |       expect(advanced || listed).toBeTruthy();
  1065 |     }).toPass({ timeout: 30000 });
  1066 |   });
  1067 | 
  1068 |   // ADO Test Case #57551: https://dev.azure.com/boxfusion/PD-SupplyChainManagement/_workitems/edit/57551
  1069 |   // Happy path: TumisangM opens an advertised tender at the Consolidate-Responses stage, captures
  1070 |   // three manual supplier responses (each with the mandatory documents attached), confirms the
  1071 |   // responses are consolidated and submits — the tender advances to the Review Compliance stage.
  1072 |   // Self-supplying: targets a TC-01 test tender advertised by a prior TC-03 run.
  1073 |   test('TC-04: Consolidate Supplier Responses', async ({ page }) => {
  1074 |     test.setTimeout(240_000);
  1075 |     await loginAs(page, PUBLISHER); // TumisangM also consolidates responses
  1076 |     await openInbox(page);
  1077 | 
  1078 |     // ASSERT Inbox list and Export button are shown
  1079 |     await expect(page.getByRole('heading', { name: 'Incoming Items' })).toBeVisible({ timeout: 30000 });
  1080 |     await expect(page.getByRole('button', { name: /export/i })).toBeVisible({ timeout: 30000 });
  1081 | 
  1082 |     // STEP: open a "Consolidate Responses" tender (one of our TC-01 test tenders)
  1083 |     await page.getByRole('heading', { name: 'Incoming Items' }).click();
  1084 |     const targetRow = page.getByRole('row')
  1085 |       .filter({ hasText: tenderMatch() })
  1086 |       .filter({ hasText: 'Consolidate Responses' })
  1087 |       .first();
  1088 |     await expect(targetRow).toBeVisible({ timeout: 30000 });
  1089 |     // Open the row by navigating to its href, not a positional click: the Workflows accordion
  1090 |     // flyout ("My Items" nav-link) can overlap the table and intercept the click. goto avoids that.
  1091 |     const rowHref = await targetRow.getByRole('link').first().getAttribute('href');
  1092 |     await page.goto(rowHref.startsWith('http') ? rowHref : `${APP_URL.replace('/login', '')}${rowHref}`);
  1093 | 
  1094 |     // ASSERT (BLOCKING) the item opens on the Consolidate Responses page
  1095 |     await expectOnPage(page, 'Consolidate Responses');
  1096 | 
  1097 |     // NEGATIVE (opt-in SEND_BACKS): send this stage back to "Publish Tender", have that actor re-action
  1098 |     // it, then return here and carry on with the happy path — the chain still completes.
  1099 |     await sendBackAndReturn(page, { stageNo: 4, stage: 'Consolidate Responses', previous: 'Publish Tender', actor: PUBLISHER });
  1100 | 
  1101 |     // STEP: capture three different manual supplier responses, each with the mandatory docs attached
  1102 |     await addSupplierResponse(page, { supplier: 'A & A Stationers', method: 'Email', price: '30000' });
  1103 |     await addSupplierResponse(page, { supplier: 'BOXFUSION', method: 'Physical', price: '40000' });
  1104 |     await addSupplierResponse(page, { supplier: 'Telkom', method: 'Email', price: '50000' });
  1105 |     await expect(page.getByText('A & A Stationers').first()).toBeVisible({ timeout: 15000 });
  1106 |     await expect(page.getByText('BOXFUSION').first()).toBeVisible();
  1107 |     await expect(page.getByText('Telkom').first()).toBeVisible();
  1108 | 
  1109 |     // REGRESSION GUARD (opt-in via CHECK_SUPPLIER_DEDUPE=1): a captured supplier must not be re-offered
  1110 |     // in the Add-Response dropdown. Runs AFTER all three adds so its dialog open/close can't disrupt the
  1111 |     // add sequence, and is OFF by default so it never destabilises the lifecycle chain. Covers the
  1112 |     // SEPARATE dropdown-dedup defect, not the functionality-score duplication. See
  1113 |     // test-reports/bugs/2026-06-04-bid-supply-chain-management-evaluate-duplicate-supplier.md.
  1114 |     if (process.env.CHECK_SUPPLIER_DEDUPE === '1') {
  1115 |       await assertCapturedSupplierNotReselectable(page, 'A & A Stationers', 'Coca-cola');
  1116 |     }
  1117 | 
  1118 |     // STEP: confirm the responses are consolidated, then submit
  1119 |     await page.locator('div')
  1120 |       .filter({ hasText: 'received and consolidated' })
  1121 |       .filter({ has: page.getByRole('checkbox') })
  1122 |       .last()
  1123 |       .getByRole('checkbox')
  1124 |       .check();
  1125 |     const submit = page.getByRole('button', { name: 'Submit', exact: true });
  1126 |     await expect(submit).toBeEnabled({ timeout: 15000 });
  1127 |     await submit.click();
  1128 | 
  1129 |     // ASSERT (BLOCKING) consolidation submits and advances (Review Compliance) or leaves the page
  1130 |     await expect(async () => {
```