# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: projects/bid-management/test-plans/tender-process/bid-supply-chain-management.spec.ts >> BID-SCM — BID: Supply Chain Management >> TC-09: Capture Functionality Score
- Location: projects/bid-management/test-plans/tender-process/bid-supply-chain-management.spec.ts:1421:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('.ant-modal-content').getByRole('row').filter({ hasText: 'TEC-01' }).locator('button:has(.anticon-edit)').first()
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('.ant-modal-content').getByRole('row').filter({ hasText: 'TEC-01' }).locator('button:has(.anticon-edit)').first() with timeout 15000ms
  - waiting for locator('.ant-modal-content').getByRole('row').filter({ hasText: 'TEC-01' }).locator('button:has(.anticon-edit)').first()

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
  - text: Nelly Tears
  - img "down"
  - img "user"
- main:
  - button "edit":
    - img "edit"
  - paragraph: Shesha.SupplyChainManagement/tender-wf-capturefunctionalityscores v13
  - text: Live
  - img "close"
  - heading "Capture Functionality Scores:" [level=5]
  - tablist:
    - tab "Tender Details" [selected]
    - tab "Evaluation Criteria"
  - tabpanel "Tender Details": Tender No REF2026-1300 Tender Name TC-01 Automated Draft Tender run-my9rekvu - 90/10 Compulsory Hybrid Description Automated TC-01 draft tender created via Playwright on the QA site. Evaluation Criteria 90/10
  - img "right"
  - text: My Score
  - table:
    - row "Supplier Score":
      - columnheader "Supplier":
        - text: Supplier
        - separator
      - columnheader "Score":
        - text: Score
        - separator
    - rowgroup:
      - row "Telkom Evaluate":
        - cell "Telkom"
        - cell "Evaluate":
          - button "Evaluate"
      - row "A & A Stationers loading Evaluate":
        - cell "A & A Stationers"
        - cell "loading Evaluate":
          - button "loading Evaluate":
            - img "loading"
            - text: Evaluate
      - row "BOXFUSION Evaluate":
        - cell "BOXFUSION"
        - cell "Evaluate":
          - button "Evaluate"
- alert
- dialog "Tender Response Evaluation":
  - button "Close":
    - img "close"
  - text: Tender Response Evaluation
  - button "edit":
    - img "edit"
  - paragraph: Shesha.SupplyChainManagement/tender-wf-tenderresponseevaluationdialog v20
  - text: Live
  - img "close"
  - text: "Supplier : unknown Total : 0"
  - tablist:
    - tab "Evaluation Form" [selected]
    - tab "Response Documents"
  - tabpanel "Evaluation Form":
    - table:
      - row "Ref Criteria Description Max Points Point Awarded Supporting Comments":
        - columnheader "Ref"
        - columnheader "Criteria":
          - text: Criteria
          - separator
        - columnheader "Description":
          - text: Description
          - separator
        - columnheader "Max Points":
          - text: Max Points
          - separator
        - columnheader "Point Awarded":
          - text: Point Awarded
          - separator
        - columnheader "Supporting Comments":
          - text: Supporting Comments
          - separator
        - columnheader
      - rowgroup:
        - heading "No Data" [level=4]
        - text: No data is available for this table
    - button "Cancel"
    - button "Finalise Score"
```

# Test source

```ts
  639 |     await expect(async () => {
  640 |       if (!(await box.evaluate((el) => el.classList.contains('ant-checkbox-checked')))) {
  641 |         await box.locator('input[type="checkbox"]').click();
  642 |       }
  643 |       await expect(box).toHaveClass(/ant-checkbox-checked/, { timeout: 3000 });
  644 |     }).toPass({ timeout: 20000 });
  645 |   }
  646 | 
  647 |   // STEP: answer every checklist question N/A (the checklist loads async — wait before counting).
  648 |   const nas = dlg.getByRole('radio', { name: 'N/A' });
  649 |   await expect(nas.first()).toBeVisible({ timeout: 15000 });
  650 |   const count = await nas.count();
  651 |   for (let j = 0; j < count; j++) await nas.nth(j).check();
  652 | 
  653 |   // STEP: Compliance status = Compliant (the one visibly-required field).
  654 |   await dlg.getByRole('radio', { name: 'Compliant', exact: true }).check();
  655 | 
  656 |   // STEP: Compliance Comments — optional (verified), filled for a realistic audit trail.
  657 |   await dlg.locator('textarea').first()
  658 |     .fill('All mandatory documents received and verified compliant. Supplier meets the compliance requirements.');
  659 | 
  660 |   // STEP: the confirmation is the LAST checkbox (after the per-document "Is Compliant?" ones).
  661 |   await dlg.getByRole('checkbox').last().check();
  662 | 
  663 |   const finalise = dlg.getByRole('button', { name: 'Finalise Compliance' });
  664 |   await expect(finalise).toBeEnabled({ timeout: 15000 });
  665 |   await finalise.click();
  666 |   await expect(dlg).toBeHidden({ timeout: 15000 });
  667 | }
  668 | 
  669 | // Recorded live: the "Invite BEC members" Attendees/Evaluators table. Search the add-row Name
  670 | // combobox for a user, select the match (Job Title + Email auto-fill), then click plus-circle to
  671 | // add the row. Each add resets the add-row for the next evaluator.
  672 | // NOTE (2026-06-03): verified live via MCP, but NOT yet green as an automated spec. The Shesha
  673 | // inline editable-grid "add" reads the row's bound Name from the combobox; under automation the
  674 | // selected value doesn't commit to the row model before plus-circle fires, so the add reports
  675 | // "This field is required" / "Create failed". The live drive only worked because the natural
  676 | // pauses between MCP steps let the value commit + blur. The keyboard select + blur below is the
  677 | // current best-effort commit; it still needs a verifying run (held off per request).
  678 | // `markPresent` (2026-07-30, per the test lead): on the Confirm-Attendance grid the app now REQUIRES
  679 | // "Is Present?" to be ticked in the pending add-row before the row will commit. Adding an absent
  680 | // person is no longer supported — that is the new requirement, not the inline-grid flakiness this
  681 | // helper was previously blamed for. On Invite-BEC-members (TC-07) the add-row has no such checkbox,
  682 | // so the flag is opt-in per call site.
  683 | async function addBecEvaluator(page: Page, searchTerm: string, fullName: string, markPresent = false) {
  684 |   // Idempotent: skip if this evaluator is already in the table (so a retry doesn't re-add).
  685 |   if (await page.getByRole('cell', { name: fullName }).first().isVisible().catch(() => false)) return;
  686 |   const addRow = page.getByRole('row').filter({ has: page.getByRole('button', { name: 'plus-circle' }) });
  687 |   const combo = addRow.getByRole('combobox');
  688 |   const option = page.locator('.ant-select-item-option').filter({ hasText: fullName }).first();
  689 |   // The Name field is an async (server-side) search combobox feeding a Shesha inline editable-grid.
  690 |   // Under automation, `Enter` doesn't reliably commit the highlighted option to the row model, so:
  691 |   // type the term character-by-character (fires the search handler like real typing), then CLICK the
  692 |   // exact option (a real selection event the grid binds), and verify the commit via the auto-filled
  693 |   // Job Title / Email textboxes (the combobox value itself doesn't render as row text). Retry the
  694 |   // whole select if the auto-fill doesn't land, then add the row.
  695 |   await expect(async () => {
  696 |     await combo.click();
  697 |     await combo.fill('');
  698 |     await combo.pressSequentially(searchTerm, { delay: 60 });
  699 |     await expect(option).toBeVisible({ timeout: 8000 });
  700 |     await option.click();
  701 |     // Commit signal: selecting the evaluator auto-fills Job Title + Email in the add-row.
  702 |     await expect(addRow.getByRole('textbox').first()).not.toHaveValue('', { timeout: 5000 });
  703 |   }).toPass({ timeout: 30000 });
  704 |   // NEW REQUIREMENT (Confirm Attendance): tick "Is Present?" in the add-row — the grid refuses to
  705 |   // commit an attendee who isn't marked present. Do it AFTER the name is selected, since selecting the
  706 |   // evaluator re-renders the add-row and would drop an earlier tick.
  707 |   if (markPresent) {
  708 |     const presentBox = addRow.getByRole('checkbox').first();
  709 |     await expect(presentBox).toBeVisible({ timeout: 10000 });
  710 |     await presentBox.check();
  711 |     await expect(presentBox).toBeChecked({ timeout: 5000 });
  712 |   }
  713 |   // The COMMIT needs retrying too — this was the missing half. A single plus-circle click sometimes
  714 |   // leaves the entry sitting in the add-row: observed 2026-07-29 on TC-08, where the snapshot showed
  715 |   // "Maand-awe Mamathuntsha" still rendered as a `columnheader` inside the pending add-row (with its
  716 |   // Job Title and Email correctly auto-filled) while the three committed attendees rendered as `cell`.
  717 |   // Re-check before each click so a merely-slow commit is never double-added.
  718 |   await expect(async () => {
  719 |     if (await page.getByRole('cell', { name: fullName }).first().isVisible().catch(() => false)) return;
  720 |     await addRow.getByRole('button', { name: 'plus-circle' }).click();
  721 |     await expect(page.getByRole('cell', { name: fullName }).first()).toBeVisible({ timeout: 8000 });
  722 |   }).toPass({ timeout: 40000 });
  723 | }
  724 | 
  725 | // Recorded live: on the Confirm-Attendance page each attendee row's "Is Present?" checkbox is
  726 | // read-only until the row is put into edit mode. Edit the row, tick Is Present, then save.
  727 | async function markAttendeePresent(page: Page, fullName: string) {
  728 |   const displayRow = page.getByRole('row').filter({ hasText: fullName }).filter({ has: page.getByRole('button', { name: 'edit' }) });
  729 |   await displayRow.getByRole('button', { name: 'edit' }).click();
  730 |   const editRow = page.getByRole('row').filter({ hasText: fullName }).filter({ has: page.getByRole('button', { name: 'save' }) });
  731 |   await editRow.getByRole('checkbox').check();
  732 |   await editRow.getByRole('button', { name: 'save' }).click();
  733 |   await expect(editRow.getByRole('button', { name: 'save' })).toHaveCount(0, { timeout: 15000 });
  734 | }
  735 | 
  736 | // Recorded live: Shesha toolbar buttons (Evaluate, row edit/save pencils, Finalise Score, Sign In)
  737 | // do NOT respond to Playwright's positional click — fire their handler with a DOM click.
  738 | async function domClick(locator: Locator) {
> 739 |   await expect(locator.first()).toBeVisible({ timeout: 15000 });
      |                                 ^ Error: expect(locator).toBeVisible() failed
  740 |   await locator.first().evaluate((el: HTMLElement) => el.click());
  741 | }
  742 | 
  743 | // Click a workflow action button ONCE, then wait (patiently) for the page to advance — WITHOUT
  744 | // re-clicking. The old pattern re-clicked the button every poll until the page navigated, which on
  745 | // the slow QA app fired the server-side action many times. For "Open Evaluation" that created dozens
  746 | // of duplicate RfxResponseEvaluation rows → the "one supplier ×N" symptom on the functionality-score
  747 | // table (see test-reports/bugs/2026-06-04-bid-supply-chain-management-evaluate-duplicate-supplier.md).
  748 | // A real user clicks once; so do we now. If a single click is genuinely swallowed the wait times out
  749 | // and the step fails loudly — preferable to silently corrupting data with repeat submits.
  750 | async function clickOnceAndAwait(action: Locator, hasAdvanced: () => Promise<boolean>, label: string) {
  751 |   await action.click();
  752 |   await expect(async () => {
  753 |     if (await hasAdvanced()) return;
  754 |     throw new Error(`still on ${label} after a single click`);
  755 |   }).toPass({ timeout: 90000 });
  756 | }
  757 | 
  758 | // Switch evaluator: clear auth, reload /login, sign in (Sign In needs a DOM click).
  759 | async function loginViaStorage(page: Page, creds: { user: string; password: string }) {
  760 |   await page.goto(APP_URL).catch(() => {});
  761 |   await page.evaluate(() => { try { localStorage.clear(); sessionStorage.clear(); } catch (e) {} });
  762 |   await page.goto(APP_URL);
  763 |   await page.getByPlaceholder('Username').fill(creds.user);
  764 |   await page.getByPlaceholder('Password').fill(creds.password);
  765 |   await domClick(page.getByRole('button', { name: 'Sign In' }));
  766 |   await page.waitForURL(url => !url.href.includes('/login'), { timeout: 30000 });
  767 | }
  768 | 
  769 | // Recorded live: the "Tender Response Evaluation" dialog. Score one supplier on the single
  770 | // criterion: Evaluate -> edit pencil -> type Point Awarded -> save -> Finalise Score.
  771 | async function scoreSupplier(page: Page, supplier: string, score: string) {
  772 |   // Idempotent: a retry re-enters this loop from the FIRST evaluator/supplier, but a supplier whose
  773 |   // score was already finalised no longer offers an "Evaluate" button — its row shows the score and a
  774 |   // "View" link instead. Without this guard one transient failure mid-loop becomes a permanent one on
  775 |   // retry. Observed 2026-08-03 on REF2026-0811 (80/20): attempt 1 died on the TEC-01 edit pencil inside
  776 |   // the dialog, attempt 2 then died hunting an Evaluate button that no longer existed — so a recoverable
  777 |   // blip halted the whole chain. Mirrors the TC-04 addSupplierResponse() guard.
  778 |   // Decide on the VISIBILITY of the row's own controls, never on `filter({ hasText: 'View' })`.
  779 |   // `hasText` is a case-insensitive substring match over textContent and therefore MATCHES HIDDEN TEXT,
  780 |   // and this form family leaves conditionally-hidden controls mounted (cf. the latent duplicate
  781 |   // "Cancel Tender" in TC-19 and the orphaned hidden Motivation textarea in TC-26). An unscored row
  782 |   // still carries a mounted-but-invisible "View" link, so a hasText guard reports every supplier as
  783 |   // already finalised and silently scores nothing — that is exactly how the first version of this guard
  784 |   // failed 3/3 on REF2026-0811 while Thabitha's BOXFUSION row plainly showed "Evaluate".
  785 |   const supRow = page.getByRole('row').filter({ hasText: supplier });
  786 |   await supRow.first().waitFor({ state: 'visible', timeout: 30000 }).catch(() => {});
  787 |   const canEvaluate = await supRow.getByRole('button', { name: 'Evaluate' }).first()
  788 |     .isVisible().catch(() => false);
  789 |   const hasView = await supRow.getByRole('button', { name: 'View' }).first()
  790 |     .isVisible().catch(() => false);
  791 |   if (!canEvaluate && hasView) {
  792 |     // Not a silent skip: the caller asserts the row shows the expected score right after this returns,
  793 |     // so a wrong pre-existing score still fails the test.
  794 |     console.log(`[SCORE] ${supplier}: already finalised — skipping re-score`);
  795 |     return;
  796 |   }
  797 |   const row = page.getByRole('row').filter({ hasText: supplier }).filter({ hasText: 'Evaluate' });
  798 |   await domClick(row.getByRole('button', { name: 'Evaluate' }));
  799 |   const dlg = page.locator('.ant-modal-content');
  800 |   await expect(dlg.getByText('Tender Response Evaluation')).toBeVisible({ timeout: 15000 });
  801 |   const critRow = dlg.getByRole('row').filter({ hasText: 'TEC-01' });
  802 |   await domClick(critRow.locator('button:has(.anticon-edit)'));
  803 |   const pts = dlg.locator('.ant-input-number-input');
  804 |   await pts.click();
  805 |   await page.keyboard.press('ControlOrMeta+a');
  806 |   await pts.fill(score);
  807 |   await domClick(dlg.locator('button:has(.anticon-save)'));
  808 |   await expect(critRow).toContainText(score, { timeout: 15000 });
  809 |   await domClick(dlg.getByRole('button', { name: 'Finalise Score' }));
  810 |   await expect(dlg).toBeHidden({ timeout: 15000 });
  811 | }
  812 | 
  813 | test.describe('BID-SCM — BID: Supply Chain Management', () => {
  814 | 
  815 |   // ADO Test Case #57475: https://dev.azure.com/boxfusion/PD-SupplyChainManagement/_workitems/edit/57475
  816 |   test('TC-01: Draft Tender', async ({ page }) => {
  817 |     // The QA app's dynamic pages load slowly; the full 5-step create + submit
  818 |     // legitimately needs more than the default per-test budget.
  819 |     test.setTimeout(180_000);
  820 | 
  821 |     // Drop any REF persisted by a PREVIOUS chain run before creating a new tender: if this TC-01 dies
  822 |     // before it captures its own REF, the downstream TCs must fail loudly on an unpinned chain rather
  823 |     // than quietly continue against yesterday's leftover tender.
  824 |     try { fs.rmSync(CHAIN_REF_FILE, { force: true }); } catch { /* nothing to clear */ }
  825 | 
  826 |     // loginAsAdmin also switches the view mode to "Latest" so the Draft-Tender form
  827 |     // renders its latest configured fields (see switchToLatest).
  828 |     await loginAsAdmin(page);
  829 | 
  830 |     // STEP: open Workflows → My Items. The accordion can need a re-click if the side menu
  831 |     // is still re-rendering after the Latest switch.
  832 |     await openMyItems(page);
  833 | 
  834 |     // ASSERT My Items list is shown. The dynamic list page can be slow to render its toolbar,
  835 |     // so wait on the heading first, then the Create New button we actually use (longer timeout).
  836 |     await expect(page.getByRole('heading', { name: 'My Items' })).toBeVisible({ timeout: 30000 });
  837 |     const createNew = page.getByRole('button', { name: /create new/i });
  838 |     await expect(createNew).toBeVisible({ timeout: 30000 });
  839 |     await expect(page.getByRole('button', { name: /export/i })).toBeVisible({ timeout: 30000 });
```