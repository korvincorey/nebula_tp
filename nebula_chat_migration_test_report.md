# Test Report — Nebula Chat Migration (iOS + NebulaX)

**Sprint:** 14 days  
**QA Team:** 3 engineers  
**Scope:** 1:1 chat after migration from monolith to microservices  
**Services involved:** chat-service, socket-service, status-service, experts-service  
**Environment:** Production (live app)

---

## 1. Test Scope & Approach

This report summarizes the testing of Nebula 1:1 chat after backend migration from a monolithic architecture to microservices. Testing was performed end-to-end via:

- **Nebula iOS app** (client side)
- **NebulaX** (expert panel)

The goal was to validate that:
- core chat functionality remains stable,
- real-time messaging and history are consistent across platforms,
- microservice interactions (chat-service, socket-service, status-service, experts-service) behave correctly,
- no critical regressions or breaking changes were introduced.

As the application is already live in production, testing focused on confirming stability, identifying edge-case issues, and validating readiness for continued rollout with known, manageable risks.

---

## 2. Summary of Test Execution

Testing was executed according to the Nebula Chat Migration Test Plan.

| Category | Planned | Executed | Passed | Failed | Notes |
|---------|---------|----------|--------|--------|-------|
| iOS Functional | 24 | 24 | 23 | 1 | Paste menu missing (Issue #1) |
| NebulaX Functional | 18 | 18 | 17 | 1 | Incorrect read state when app minimized (Issue #2) |
| Cross-Platform Sync | 14 | 14 | 12 | 2 | Read status inconsistencies; message count mismatch (Issues #2, #6) |
| Socket / Reconnection | 6 | 6 | 5 | 1 | Delayed socket teardown on iOS (Issue #5) |
| History & Ordering | 8 | 8 | 8 | 0 | Stable ordering & pagination |
| Notifications | 5 | 5 | 4 | 1 | No push if expert sends after user leaves chat (Issue #3) |
| Quick Performance Checks | 4 | 4 | 4 | 0 | All endpoints within acceptable baseline |
| UI/UX | 10 | 10 | 9 | 1 | Scroll jump after closing waiting screen (Issue #4) |

**Total:** 89 executed / 82 passed / 7 issues  
**Defects by severity:** 0 Blocker, 0 Critical, 0 High, 7 Medium/Minor.  
All tests were executed according to the high‑level checklist defined in the Test Plan.  
Coverage includes functional, cross‑platform, real‑time, notification, and UI/UX categories.

---

## 3. Alignment With Test Plan

Testing fully aligns with the high‑level checklist created in Task 2:
- All functional areas identified in the Test Plan were executed.
- Real‑time messaging, socket flows, notifications, and read‑status logic were covered as planned.
- Cross‑platform verification (iOS ↔ NebulaX) was executed for all relevant cases.
- Non‑functional checks (latency baseline, reconnection behavior) were performed at a lightweight level.
- All discovered issues directly map to checklist categories and system components outlined in the Test Plan.

---

## 4. Key Findings

### ✔ Functional Stability
- Core messaging flow works reliably across both platforms.
- Message history loads correctly with no gaps or duplicates.
- Ordering remains consistent across iOS and NebulaX.
- Expert status changes (Start Work / Busy) propagate as expected.
- Quick Questions are delivered and displayed without issues.

### ✔ Cross-Platform Real-Time Behaviour
- Real-time sync between iOS and NebulaX is stable under normal usage.
- No message loss observed during active sessions or reconnect scenarios.
- Delivery latency is within acceptable bounds.
- **However:** two cross-platform inconsistencies were identified:
  - Messages may appear as read on NebulaX when the iOS app is only minimized (Issue #2).
  - iOS may show an extra message after cold-start if messages were sent while the app was closed (Issue #6).

### ✔ Socket & Reconnect
- Socket reconnect after network change takes ~1–2 seconds, which is acceptable for production.
- Reconnect does not cause message loss or duplicate delivery.
- **However:** iOS does not immediately terminate the socket after the app is force-closed, causing false read events on the expert side (Issue #5).

### ✔ Notifications
- Standard iOS push notifications operate as expected while the user is active in the app.
- Opening a chat via notification works properly.
- **Exception:** if the user leaves the chat session, pushes for new expert messages are not delivered (Issue #3).

### ✔ UI/UX Behaviour
- No blocking UI issues discovered.
- A minor but repeatable UX issue exists: closing the “waiting for expert acceptance” screen scrolls the chat several messages upward instead of keeping the view at the latest message (Issue #4).

---

## 5. Issues Discovered

### 1) iOS: Unable to paste text into chat input (Minor)
### 2) NebulaX marks messages as read when iOS app is minimized (Medium)
### 3) iOS does not receive push notifications after leaving the chat (Medium)
### 4) iOS chat scroll jumps after closing waiting screen (Minor)
### 5) iOS socket remains active briefly after app is force‑closed (Medium)
### 6) iOS shows +1 incorrect message count after cold‑start (Medium)

---

## 6. Conclusions

- Core 1:1 chat functionality is **stable** on production for both iOS and NebulaX.
- Critical flows (send/receive, history, statuses, realtime sync) work as expected.
- No blocker, critical, or high-severity defects were found.
- All discovered issues are **Medium/Minor** and relate mostly to read-status accuracy, notification edge cases, and minor UI/UX problems.
- Microservice-based architecture (chat-service, socket-service, status-service, experts-service) behaves correctly under normal usage, with only edge-case inconsistencies identified.
- During testing, migration‑related risks from the Test Plan were actively addressed through repeated cross‑platform validation, lifecycle testing, socket reconnect cycles, burst‑message scenarios, and rotation of QA ownership (“fresh eyes”). Since backend microservices could only be tested through app-level behaviour, deeper exploratory testing, multi-device comparison, and verification of message ordering, presence propagation, and socket lifecycle helped compensate for limited API‑level access. These activities significantly reduced the impact of identified risks and increased overall confidence in system readiness.
Overall, the system is suitable for continued production use and gradual rollout, with clear visibility into known limitations.

---

## 7. Recommendations & Next Steps

1. **Read Status & Presence Accuracy**  
   - Investigate and adjust logic for read receipts when the iOS app is backgrounded or terminated (Issues #2 and #5).  
   - Clarify the intended behaviour with Product/UX and align implementation accordingly.

2. **Notification Reliability**  
   - Fix the missing push notifications when experts send messages after the client leaves the chat (Issue #3).  
   - Re-test notification flows including edge cases (app killed, app in background, user out of chat).

3. **Cross-Platform Consistency**  
   - Address the message count mismatch after cold-start (Issue #6).  
   - Add additional logging/metrics around message counters and history sync.

4. **UI/UX Improvements**  
   - Fix the scroll jump after closing the “waiting for expert acceptance” screen (Issue #4).  
   - Optionally, run a small usability review of the chat screens after fixes.

5. **Monitoring During Rollout**  
   - Continue monitoring latency, error rates, socket disconnects, read-status anomalies, and notification delivery in production.  
   - Define simple alerts for spikes in 5xx/timeout rates or abnormal reconnect patterns.
