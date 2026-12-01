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
