## Chat Migration Test Plan

### 1. Purpose and Goals

Backend for chat-related functionality was migrated from a monolith to a
distributed microservice architecture. The goal of testing is to ensure:

#### 1.2 Primary Objectives

*   No regressions in 1:1 chat between iOS (client) and NebulaX (expert)
*   Realtime communication remains stable and consistent
*   Message storage and history integrity is preserved
*   Status propagation (Start Work / Busy) works reliably
*   System stays stable under normal expected load
*   The release is safe for production rollout

#### 1.3 Success Criteria

*   0 Blocker, 0 Critical defects
*   No message loss, duplication, or ordering issues
*   Socket reconnection works without breaking realtime sync
*   P95 latency acceptable for all critical flows
*   Gradual rollout shows stable metrics

### 2. Prerequisites

*   Chat migrated from monolith to microservices:
	+ chat-service
	+ socket-service
	+ status-service
	+ experts-service
*   Sprint duration: 2 weeks
*   Team size: 3 QA engineers
*   Engineer allocation: 100% of engineering time (requested to not have any other allocation except regular sprint ceremonies)

### 3. Concerns

*   There is only one Sprint for the migration when all services are ready
*   Service creation should be covered as separate unit within development sprints to avoid last hour hustle
*   Integration sprint can be the last one (not the only one)
*   No Automation and Performance tools

### 4. Test Plan

#### Services Involved

*   chat-service
*   socket-service
*   status-service
*   experts-service

#### Test Plan Structure

*   Will cover:
	+ iOS app customer chat functionality as separate unit
	+ Expert portal WEB (NebulaX) functionality as separate unit
	+ Integration between units

#### High Level Functional Checklist

##### **iOS**

*   Chats list loads
*   Unread counters
*   Pin/Archive
*   Open chat
*   Send/receive
*   History load
*   ordering
*   Read receipts
*   Expert status
*   Quick questions
*   Push notifications
*   Offline scenarios
*   App lifecycle

##### **NebulaX**

*   Chats list
*   Search
*   Unread badges
*   Sound notifications
*   Send/receive
*   Read receipts
*   Start work / Busy
*   Client details
*   Notes
*   Multi-chat switching

##### **Integration**

*   Sync iOS NebulaX
*   ordering
*   Read receipts sync
*   Status propagation
*   Reconnect (iOS + NebulaX)
*   Error handling

### 5. Execution Timeline

##### **Day 1-2, QA 1-3**

*   Environment validation
*   Smoke tests
*   Prepare accounts
*   Prepare test artifacts (checklist, test data, etc.)

#### **Day 3-4**

*   QA 1: Functional testing: iOS
*   QA 2,3: Functional testing: NebulaX
*   QA 1-3: Bug reporting and fix validation

#### **Day 5, Swap to fresh eyes**

*   QA 2: Functional testing: iOS
*   QA 1,3: Functional testing: NebulaX
*   QA 1-3: Bug reporting and fix validation

#### **Day 6-7**

*   QA 1: Cross-platform flows
*   QA 2: Rapid message exchange
*   QA 1,2: Status propagation
*   QA 3: Request and support team involvement on the alpha level

#### **Day 8-9**

*   QA 1: Socket reconnect
*   QA 3: Offline/online
*   QA 2: Quick performance checks
*   QA 1,3: Exploratory testing
*   QA 1-3: Bug reporting and fix validation

#### **Day 10**

*   QA 1-2: App regression, e2e flows
*   QA 3: Prepare Test Report

### 6. Risks

*   Android app chat functionality is not covered
*   All API endpoints were tested only via UI
*   Quick performance check only

### 7. Mitigation Plan

*   Gradual rollout to production (1%-5%-10%-20% etc.) to avoid huge impact on the customer base
*   If possible not route Android app to the updated chat service till iOS will be GAED
*   Automated monitoring and reporting for performance and error metrics (latency, error rates, socket disconnects/reconnects, message delivery lag, etc.) via Sentry, Grafana

### 8. Deliverables

*   Test Plan (this document)
*   Test execution results
*   Test Report