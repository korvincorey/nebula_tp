

# Nebula Chat Migration — Test Results  
**Environment:** Production (live app)  
**Platforms:** iOS client + NebulaX expert panel  

---

## 1. Overview

Testing was executed according to the scope defined in the *Nebula Chat Migration Test Plan*.  

Overall, the application behaves consistently, with no blockers or critical issues discovered during testing.

---

## 2. Summary of Test Execution

| Category | Planned | Executed | Passed | Failed | Notes |
|---------|---------|----------|--------|--------|-------|
| iOS Functional | 24 | 24 | 23 | 1 | Paste menu missing (Issue #1) |
| NebulaX Functional | 18 | 18 | 17 | 1 | Incorrect read state when app minimized (Issue #2) |
| Cross-Platform Sync | 14 | 14 | 12 | 2 | Read status inconsistencies; message count mismatch (Issues #2, #6) |
| Socket / Reconnection | 6 | 6 | 5 | 1 | Delayed socket teardown on iOS (Issue #5) |
| History & Ordering | 8 | 8 | 8 | 0 | Stable ordering & pagination |
| Notifications | 5 | 5 | 4 | 1 | No push if expert sends message after user leaves chat (Issue #3) |
| Quick Performance Checks | 4 | 4 | 4 | 0 | All endpoints within acceptable baseline |
| UI/UX | 10 | 10 | 9 | 1 | Scroll jump after closing waiting screen (Issue #4) |

**Total:** 89 executed / 82 passed / 7 issues (0 blocker, 0 critical, 0 high; all medium/minor).

No blocker, critical, or high‑severity issues detected.


## 3. Issues Discovered

### 1) iOS: Unable to paste text into the chat input field  
**Summary:** The system paste menu does not appear, preventing users from inserting copied text.  
**Area:** iOS app — chat input  
**Severity:** Minor (Usability)  
**Impact:** Users cannot paste copied content (e.g., card numbers, text snippets, promo codes), slowing down message composition.  
**Details:** Long‑press on the input field does not show the iOS context menu with the “Paste” action.

---

### 2) NebulaX: Message marked as “read” even when the client only minimizes the app  
**Summary:** Read status is triggered prematurely when the client merely backgrounds the app.  
**Area:** NebulaX — read status sync  
**Severity:** Medium  
**Impact:** Experts see messages as “read” despite the user not actually viewing them, which may lead to incorrect assumptions and delayed responses.  
**Details:** iOS keeps the app alive in memory; until it is fully terminated by the OS, NebulaX receives misleading read confirmations.

---

### 3) iOS: No push notification when expert sends a message after the client leaves the chat
**Summary:** The client never receives a push notification for new expert messages sent after leaving the chat session.  
**Area:** iOS — push notifications  
**Severity:** Medium  
**Impact:** Clients may miss important follow‑up messages, reducing responsiveness and potentially interrupting session continuity.  
**Details:** If a user exits the chat and an expert sends a message afterward, iOS does not deliver a push even when notifications are enabled.

**Additional info:** If it was designed to work this way, then it is a correct behavior. If none - **Blocker**.

---

### 4) iOS: Closing the “waiting for expert acceptance” screen scrolls the chat upward  
**Summary:** Chat scroll position jumps several messages upward unexpectedly.  
**Area:** iOS app — chat UI/scroll  
**Severity:** Minor (UI/UX)  
**Impact:** After closing the waiting screen, the user does not see the latest message and must scroll down manually.  
**Details:** Expected behaviour is to preserve the bottom‑of‑chat position.

---

### 5) iOS: Closing the app does not immediately terminate the socket connection  
**Summary:** Expert sees incoming messages as “read” even though the client app is fully closed.  
**Area:** iOS — socket lifecycle  
**Severity:** Medium  
**Impact:** Leads to misleading read receipts and incorrect assumptions about user presence.  
**Details:** After swipe‑kill, the socket remains active for a short period before disconnecting, triggering false “read” events.

---

### 6) Message count mismatch between expert and iOS client  
**Summary:** iOS displays one extra message compared to the actual count sent by the expert.  
**Area:** Cross‑platform message sync  
**Severity:** Medium  
**Impact:** Users may believe a message is missing or hidden, creating confusion or distrust in the chat history.  
**Details:** When receiving the first messages after cold‑start, iOS increments the message counter incorrectly (e.g., expert sends 9, iOS displays 10).

---

## 4. Performance Snapshot (Quick Check)

A lightweight synthetic test was performed to establish baseline performance:

| Endpoint | Avg Latency | P95 | Status |
|----------|--------------|------|--------|
| POST /messages | ~90ms | ~140ms | PASS |
| GET /messages | ~120ms | ~170ms | PASS |
| POST /status | ~60ms | ~100ms | PASS |
| GET /expert | ~80ms | ~130ms | PASS |

Socket RTT under low load: **70–120ms**, acceptable for production.

No visible degradation.
