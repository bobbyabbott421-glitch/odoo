# Odoo CRM offline test rerun

Detached HEAD was `e21b8020e0b2f8309c96bac6dde686e7d1994154`. `git status --porcelain` produced zero bytes. The preflight process list contained no Odoo, Chromium or test process. [HEAD](git-rev-parse-head.txt) · [Status](git-status-porcelain.txt) · [Processes](processes-before.txt)

The suites ran sequentially using `/workspace/odoo/odoo-bin` and its built-in timeouts. The standard command installed the 31 baseline modules and their dependencies with demo data on the new `crm_rerun_e21b802` database. [Modules](installed-modules.log) · [Exact commands, UTC start and end times, and exits](commands.jsonl)

## First runs

| Suite | Collected | Run¹ | Passed | Failed | Errors | Skipped | TODO | Exit |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Standard Python, including tours | 865 | 865 | 837 | 22 | 3 | 3 | 0 | 1 |
| Nonstandard Python | 35 | 35 | 15 | 17 | 3 | 0 | 0 | 1 |
| Desktop JavaScript | 8116 | 8116 | 8106 | 8 | 0 | 0 | 2 | 1 |
| Mobile JavaScript | 4068 | 4068 | 4061 | 5 | 0 | 0 | 2 | 1 |
| Embedded livechat | 44 | 44 | 44 | 0 | 0 | 0 | 0 | 0 |

¹ Run counts Odoo method starts, including skips, and HOOT case starts, including its expected-failure cases (`todo`). HOOT ran both TODO cases on desktop and mobile and excluded them from its native passed and failed totals. Python counts use distinct method IDs. Odoo also counts failed subtests separately in its native summary. Odoo’s loader independently confirmed collection of all 865 standard and 35 nonstandard method IDs. The three JavaScript wrapper outcomes matched their baseline JSONL records.

| Suite | UTC start | UTC end | Native summary | Per-ID results |
|---|---|---|---|---|
| Standard Python, including tours | 2026-12-01T18:30:24.366Z | 2026-12-01T19:14:02.075Z | `22 failed, 3 error(s) of 865 tests when loading database 'crm_rerun_e21b802'` | [IDs](standard-tests.jsonl) · [Log](standard.log) |
| Nonstandard Python | 2026-12-01T19:14:02.580Z | 2026-12-01T19:48:47.361Z | `27 failed, 3 error(s) of 35 tests when loading database 'crm_rerun_e21b802'` | [IDs](nonstandard-tests.jsonl) · [Log](nonstandard.log) |
| Desktop JavaScript | 2026-12-01T19:48:47.362Z | 2026-12-01T20:11:40.121Z | `[HOOT] Failed 8 tests (8106 passed, total time: 00:22:37)` | [IDs](desktop-tests.jsonl) · [Log](desktop.log) |
| Mobile JavaScript | 2026-12-01T20:11:40.123Z | 2026-12-01T20:21:58.925Z | `[HOOT] Failed 5 tests (4061 passed, total time: 00:10:02)` | [IDs](mobile-tests.jsonl) · [Log](mobile.log) |
| Embedded livechat | 2026-12-01T20:21:58.926Z | 2026-12-01T20:22:32.954Z | `[HOOT] Passed 44 tests (311 assertions, total time: 00:00:16)` | [IDs](embedded-tests.jsonl) · [Log](embedded.log) |

## Offline Python tests

| Test ID (prefix `odoo.addons.`) | Result |
|---|---|
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_visited_lead` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_signed_out_device` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_revisit_after_http_denial` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_offline_form_edit` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_offline_followup` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_pending_note_on_a_shared_device` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_lost_create_acknowledgement` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflineRead.test_create_offline` | pass |
| `crm.tests.test_crm_offline.TestCrmOfflinePhone.test_cold_launch` | error |
| `crm.tests.test_crm_offline.TestOfflineSession.test_enrollment_survives_soft_rotation_and_ends_after_access_change` | pass |
| `crm.tests.test_offline_receipt.TestOfflineReceipt.test_repeated_create_and_edit` | pass |
| `web.tests.test_offline.TestOfflineConnection.test_disconnect_and_reconnect` | pass |

## Per-ID baseline comparison

The Python comparison combines the original and resumed baseline event files. The JavaScript comparison uses the full case names from the baseline browser logs. Each result file links matching cases to their baseline log lines. [All differences by ID](comparison.json)

**Passed at baseline, now nonpassing (6)**

- Standard Python, including tours · `crm.tests.test_crm_ui.TestUi.test_email_and_phone_propagation_edit_save` · pass → fail
- Desktop JavaScript · `@web/views/list/list_view/editable target, handle widget locks and unlocks on sort` · pass → fail
- Mobile JavaScript · `@web/views/calendar/calendar_view/calendar should show date information on header` · pass → fail
- Mobile JavaScript · `@web/views/calendar/calendar_view/Scale: scale default is fetched from localStorage` · pass → fail
- Mobile JavaScript · `@web/views/calendar/calendar_view/save selected date during view switching` · pass → fail
- Mobile JavaScript · `@web/views/calendar/calendar_view/check if active fields are fetched in addition to field names in record data(search_read rpc)` · pass → fail

**Failed or errored at baseline, now passing (1)**

- Standard Python, including tours · `mail.tests.test_mail_template.TestMailTemplateUI.test_mail_template_dynamic_field_tour` · fail → pass

**Baseline IDs missing here (0)**

None.

**New IDs (28)**

- Standard Python: all 12 IDs listed in the offline test table above.
- desktop, mobile · `@web/core/l10n/translation/a lost refresh can use an already saved language` · pass
- desktop · `@web/core/network/rpc/a live HTTP 401 remains an access failure when the response is HTML` · pass
- desktop · `@web/core/network/rpc/a live HTTP 403 remains an access failure when the response is HTML` · pass
- desktop, mobile · `@crm/crm_offline/offline storage follows the database, rep and active companies` · pass
- desktop, mobile · `@crm/crm_offline/a denied read clears stored history and ongoing snapshot writes` · pass
- desktop, mobile · `@crm/crm_offline/the saved order survives enrichment and an unreadable pending row` · pass
- desktop, mobile · `@crm/crm_offline/an online save can finish when this device is full` · pass
- desktop, mobile · `@crm/crm_offline/a busy sender leaves a new save queued without waiting for the network` · pass
- desktop, mobile · `@crm/crm_offline_access/offline enrollment explains a mismatched passphrase and leaves it editable` · pass

### Browser tours and HOOT framework self-tests

- Standard Python tours recorded 82 passes and 10 failures across 92 invocations. The baseline recorded 81 passes and 11 failures.
  - `mail.tests.test_mail_template.TestMailTemplateUI.test_mail_template_dynamic_field_tour#mail_template_dynamic_field_tour`: fail → pass
- The single nonstandard Python tour failed in both runs.
- HOOT framework self-tests inside standard Python: [HOOT] Passed 198 tests (981 assertions, total time: 00:00:05). 0 per-ID changes.

[Tour and self-test comparisons](nested-comparison.jsonl) · [HOOT self-test results](hoot-self-tests.jsonl)

### Parameterized Python subtests

0 differing outcomes among the 69 separately identifiable subtests. The comparison covers each clickbot app and every other subtest with a recorded failure. [Subtest IDs](subtest-comparison.jsonl)

## Failure and error text

Python IDs below omit the common `odoo.addons.` prefix. Each entry gives the exception or failed assertion. The linked diagnostic files preserve the complete messages, tracebacks and subtest parameters.

### Standard Python, including tours

[Full error text](standard-errors.txt)

- `web.tests.test_reports.TestReports.test_report_error_cleanup` — `AssertionError: 0 != 1`
- `web.tests.test_reports.TestReports.test_report_icon_is_a_glyph` — `odoo.exceptions.UserError: Unable to find the pdf engine on this system. The PDF can not be created.`
- `web.tests.test_reports.TestReports.test_report_session_cookie` — `odoo.exceptions.UserError: Unable to find the pdf engine on this system. The PDF can not be created.`
- `crm.tests.test_crm_lead.TestCRMLead.test_crm_lead_partner_sync_email_phone (login='user_sales_manager')` — `AssertionError: '202 555 0888' != '+1 202-555-0888'`
- `crm.tests.test_crm_lead.TestCRMLead.test_crm_lead_partner_sync_email_phone_corner_cases (login='user_sales_manager')` — `AssertionError: True is not false : Formatting-only change should not trigger write`
- `crm.tests.test_crm_lead.TestCRMLead.test_crm_lead_update_contact (login='user_sales_leads')` — `AssertionError: False != 'correct'`
- `crm.tests.test_crm_lead.TestCRMLead.test_phone_mobile_update (login='user_sales_manager')` — `AssertionError: '+1 202 555 0122' != '+12025550122'`
- `crm.tests.test_crm_lead_duplicates.TestCRMLead.test_assert_initial_values` — `AssertionError: '+1 202 555 0123' != '+12025550123'`
- `crm_sms.tests.test_crm_lead.TestCRMLead.test_phone_mobile_update (login='user_sales_manager')` — `AssertionError: '+1 202 555 0122' != '+12025550122'`
- `event_crm.tests.test_event_crm_flow.TestEventCrmFlow.test_event_crm_flow_per_attendee_single_wpartner (email=False, phone='+32485112233', base_partner=res.partner(455,), company_name=False, login='user_eventregistrationdesk')` — `AssertionError: res.partner() != res.partner(455,)`
- `test_website_modules.tests.test_performance.TestWebsiteAllPerformance.test_perf_sql_queries_shop` — `AssertionError: Expected 44 queries but 45 where ran:`
- `crm.tests.test_crm_offline.TestCrmOfflinePhone.test_cold_launch` — `TimeoutError: Runtime.evaluate({'expression': "try { !!document.querySelector('.o_kanban_record') } catch {}", 'awaitPromise': True})`
- `crm.tests.test_crm_ui.TestUi.test_email_and_phone_propagation_edit_save` — `AssertionError: False != 'test@example.com' : Should have propagated the lead email on the partner`
- `crm.tests.test_sales_team_ui.TestUi.test_crm_team_members_mono_company (login='salesmanager')` — `AssertionError: FAILED: [9/15] Tour create_crm_team_tour → Step div.modal-dialog tr:contains("Test Salesman") input.form-check-input. TIMEOUT step failed to complete within 10000 ms.`
- `mail.tests.discuss.test_discuss_channel_as_guest.TestMailPublicPage.test_discuss_channel_public_page_call_public` — `AssertionError: FAILED: [1/8] Tour discuss_channel_call_public_tour.js → Step Close the microphone permission dialog (trigger: .o_dialog .modal-header .btn-close). TIMEOUT step failed to complete within 10000 ms.`
- `mail.tests.discuss.test_rtc.TestChannelRTC.test_70_call_invitation_ui` — `AssertionError: FAILED: [10/16] Tour discuss_call_invitation.js → Step .o-discuss-CallPermissionDeniedDialog. TIMEOUT step failed to complete within 10000 ms.`
- `mail.tests.discuss.test_ui.TestUi.test_04_meeting_view_tour` — `AssertionError: FAILED: [1/26] Tour discuss.meeting_view_public_tour → Step .modal:has(button:text('Use microphone')) .btn-close. TIMEOUT step failed to complete within 10000 ms.`
- `test_event_full.tests.test_wevent_register.TestWEventRegister.test_internal_user_register` — `AssertionError: Script timeout exceeded`
- `test_event_full.tests.test_wevent_register.TestWEventRegister.test_register` — `AssertionError: Script timeout exceeded`
- `test_main_flows.tests.test_flow.TestUiMobile.test_01_main_flow_tour_mobile` — `AssertionError: OwlError: Cannot run a callback in a destroyed scope`
- `test_website_modules.tests.test_performance.TestWebsiteAllPerformanceShop.test_perf_sql_queries_shop` — `AssertionError: Expected 47 queries but 50 where ran:`
- `web.tests.test_click_everywhere.TestMenusAdminLight.test_02_click_apps_menus_as_admin_offline` — `AssertionError: Error found: Timeout when: clicking on open form view from list, it took more than 30 seconds to load`
- `website_crm_partner_assign.tests.test_partner_assign.TestPublish.test_01_admin` — `AssertionError: Script timeout exceeded`
- `website_crm_partner_assign.tests.test_partner_assign.TestPublish.test_02_reditor_salesman` — `AssertionError: Script timeout exceeded`
- `website_crm_partner_assign.tests.test_partner_assign.TestPublish.test_04_not_reditor_salesman` — `AssertionError: Script timeout exceeded`

### Nonstandard Python

[Full error text](nonstandard-errors.txt)

- `test_crm_full.tests.test_performance.TestCrmPerformance.test_lead_create_batch_mixed (login='user_sales_leads')` — `AssertionError: Query count more than expected for user user_sales_leads: 194 > 192 in test_lead_create_batch_mixed at test_crm_full/tests/test_performance.py:47`
- `test_crm_full.tests.test_performance.TestCrmPerformance.test_lead_create_form_address (login='user_sales_leads')` — `AssertionError: can't write on invisible field 'country_id'`
- `test_crm_full.tests.test_performance.TestCrmPerformance.test_lead_create_single_partner (login='user_sales_leads')` — `AssertionError: Query count more than expected for user user_sales_leads: 31 > 30 in test_lead_create_single_partner at test_crm_full/tests/test_performance.py:126`
- `test_event_full.tests.test_performance.TestEventPerformance.test_event_create_single_notype (login='event_user')` — `AssertionError: Query count more than expected for user event_user: 52 > 31 in test_event_create_single_notype at test_event_full/tests/test_performance.py:173`
- `test_event_full.tests.test_performance.TestEventPerformance.test_event_create_single_wtype (login='event_user')` — `AssertionError: Query count more than expected for user event_user: 64 > 52 in test_event_create_single_wtype at test_event_full/tests/test_performance.py:201`
- `test_event_full.tests.test_performance.TestRegistrationPerformance.test_registration_create_form_customer (login='event_user')` — `ValueError: NameError("name 'true' is not defined") while evaluating`
- `test_event_full.tests.test_performance.TestRegistrationPerformance.test_registration_create_form_partner (login='event_user')` — `ValueError: NameError("name 'true' is not defined") while evaluating`
- `test_event_full.tests.test_performance.TestRegistrationPerformance.test_registration_create_form_partner_nolead (login='event_user')` — `ValueError: NameError("name 'true' is not defined") while evaluating`
- `test_event_full.tests.test_performance.TestRegistrationPerformance.test_registration_create_single_customer (login='event_user')` — `AssertionError: Query count more than expected for user event_user: 137 > 122 in test_registration_create_single_customer at test_event_full/tests/test_performance.py:348`
- `test_event_full.tests.test_performance.TestRegistrationPerformance.test_registration_create_single_partner (login='event_user')` — `AssertionError: Query count more than expected for user event_user: 143 > 121 in test_registration_create_single_partner at test_event_full/tests/test_performance.py:362`
- `test_event_full.tests.test_performance.TestRegistrationPerformance.test_registration_create_single_partner_nolead (login='event_user')` — `AssertionError: Query count more than expected for user event_user: 51 > 39 in test_registration_create_single_partner_nolead at test_event_full/tests/test_performance.py:377`
- `test_event_full.tests.test_performance.TestRegistrationPerformance.test_registration_create_single_website (login='event_user')` — `AssertionError: Query count more than expected for user event_user: 144 > 126 in test_registration_create_single_website at test_event_full/tests/test_performance.py:392`
- `test_event_full.tests.test_performance.TestOnlineEventPerformance.test_event_page_event_manager (<subtest>)` — `AssertionError: Query count more than expected for user __system__: 40 > 35 in test_event_page_event_manager at test_event_full/tests/test_performance.py:440`
- `test_event_full.tests.test_performance.TestOnlineEventPerformance.test_event_page_public (<subtest>)` — `AssertionError: Query count more than expected for user __system__: 36 > 25 in test_event_page_public at test_event_full/tests/test_performance.py:448`
- `test_event_full.tests.test_performance.TestOnlineEventPerformance.test_events_browse_event_manager (<subtest>)` — `AssertionError: Query count more than expected for user __system__: 45 > 43 in test_events_browse_event_manager at test_event_full/tests/test_performance.py:456`
- `test_event_full.tests.test_performance.TestOnlineEventPerformance.test_events_browse_public (<subtest>)` — `AssertionError: Query count more than expected for user __system__: 40 > 39 in test_events_browse_public at test_event_full/tests/test_performance.py:464`
- `test_event_full.tests.test_performance.TestOnlineEventPerformance.test_register_public` — ``HootInteractionError: cannot call `edit()`: target should be editable``
- `web.tests.test_assets.TestAssetsGenerateTime.test_assets_generate_time` — `AssertionError: 2.467010974884033 not less than 2 : Bundle 'mass_mailing.assets_inside_builder_iframe.css' took more than 2 sec`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Invoicing')` — `The action “account_accountant.action_journal_create_wizard” does not exist.`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Project')` — `AssertionError: Error found: Timeout when: clicking on open form view from kanban, it took more than 30 seconds to load`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Timesheets')` — `AssertionError: Error found: Timeout when: clicking on open form view from list, it took more than 30 seconds to load`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Website')` — `AssertionError: Error found: Timeout when: clicking on open form view from list, it took more than 30 seconds to load`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Email Marketing')` — `AssertionError: Error found: Timeout when: clicking on open form view from list, it took more than 30 seconds to load`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='SMS Marketing')` — `AssertionError: Error found: Timeout when: clicking on open form view from list, it took more than 30 seconds to load`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Employees')` — `AssertionError: Error found: No element "go back to list view (from record view)" found.`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Attendances')` — `AssertionError: Error found: Timeout when: clicking on open form view from kanban, it took more than 30 seconds to load`
- `web.tests.test_click_everywhere.TestMenusAdmin.test_01_click_everywhere_as_admin (app='Live Chat')` — `AssertionError: Error found: No element "go back to kanban view (from record view)" found.`
- `web.tests.test_click_everywhere.TestMenusDemo.test_01_click_everywhere_as_demo (app='Website')` — `AssertionError: Error found: Timeout when: clicking on open form view from list, it took more than 30 seconds to load`
- `web.tests.test_click_everywhere.TestMenusDemo.test_01_click_everywhere_as_demo (app='Time Off')` — `You do not have enough rights to access the field "contract_date_start" on Employee Contract (hr.version). Please contact your system administrator.`
- `web.tests.test_click_everywhere.TestMenusDemo.test_01_click_everywhere_as_demo (app='Live Chat')` — `AssertionError: Error found: No element "go back to kanban view (from record view)" found.`

### Desktop JavaScript

[Full error text](desktop-errors.txt)

- `@web/core/utils/timing/throttleForAnimationScrollEvent/scroll loses target` — `2. [verifySteps] expected the following steps`
- `@web/views/list/list_view/editable target, handle widget locks and unlocks on sort` — `test "editable target, handle widget locks and unlocks on sort" timed out after 15000 milliseconds`
- `@mail/discuss/call/call_integration/Can join a call in p2p` — `test "Can join a call in p2p" timed out after 15000 milliseconds`
- `@mail/discuss/call/peer_to_peer/basic peer to peer connection` — `test "basic peer to peer connection" timed out after 15000 milliseconds`
- `@mail/discuss/call/peer_to_peer/mesh peer to peer connections` — `test "mesh peer to peer connections" timed out after 15000 milliseconds`
- `@mail/discuss/call/peer_to_peer/connection recovery` — `test "connection recovery" timed out after 15000 milliseconds`
- `@mail/discuss/call/peer_to_peer/can broadcast a stream and control download` — `test "can broadcast a stream and control download" timed out after 15000 milliseconds`
- `@mail/discuss/call/peer_to_peer/can broadcast arbitrary messages (dataChannel)` — `test "can broadcast arbitrary messages (dataChannel)" timed out after 15000 milliseconds`

### Mobile JavaScript

[Full error text](mobile-errors.txt)

- `@web/views/calendar/calendar_view/calendar should show date information on header` — `test "calendar should show date information on header" timed out after 15000 milliseconds`
- `@web/views/calendar/calendar_view/Scale: scale default is fetched from localStorage` — `4. [verifySteps] expected the following steps`
- `@web/views/calendar/calendar_view/save selected date during view switching` — `1. [toHaveText] expected at least 1 element and got 0 elements matching ".o_calendar_header h5"`
- `@web/views/calendar/calendar_view/check if active fields are fetched in addition to field names in record data(search_read rpc)` — `1. [toHaveText] expected 1 element matching ".o_calendar_header h5" to have the given text`
- `@mail/discuss/call/call_integration/Can join a call in p2p` — `test "Can join a call in p2p" timed out after 15000 milliseconds`

### Embedded livechat

None.

## Isolated timeout reruns

Each command below selected one ID. The first-run counts above retain their original outcomes. [Selectors, reasons and full repeat diagnostics](isolated-tests.jsonl) · [Resource samples](resource-samples.jsonl)

| Test ID | First | Isolated | Isolated error text |
|---|---|---|---|
| `crm.tests.test_crm_offline.TestCrmOfflinePhone.test_cold_launch` | error | [fail](isolated-01.log) | `AssertionError: False is not true` |
| `test_event_full.tests.test_wevent_register.TestWEventRegister.test_internal_user_register` | fail | [fail](isolated-02.log) | `AssertionError: Script timeout exceeded` |
| `test_event_full.tests.test_wevent_register.TestWEventRegister.test_register` | fail | [fail](isolated-03.log) | `AssertionError: Script timeout exceeded` |
| `web.tests.test_assets.TestAssetsGenerateTime.test_assets_generate_time` | fail | [fail](isolated-04.log) | `AssertionError: 2.139357089996338 not less than 2 : Bundle 'web.assets_web_dark.css' took more than 2 sec` |
| `@web/views/list/list_view/editable target, handle widget locks and unlocks on sort` | fail | [pass](isolated-05.log) | — |
| `@web/views/calendar/calendar_view/calendar should show date information on header` | fail | [pass](isolated-06.log) | — |

The cold-launch browser wait and the desktop list and mobile calendar timeouts overlapped CPU quota throttling. Both event-registration tours used most of their script budget navigating between pages. The asset test exceeded its two-second wall-clock limit.

The other timed waits reproduced baseline symptoms. The CRM and Discuss tours waited on the same controls, the three partner-publishing tours stopped at the same Unpublish step, and the clickbot waited for the same views in the same apps. The WebRTC cases hit their 15-second limits on the same peer-to-peer operations at baseline. These waits showed no new indication of load.
