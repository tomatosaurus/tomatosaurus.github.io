---
title: 'Types of Software Testing and When to Run Them: Preventing Duplicate Payments'
description: 'One duplicate-payment scenario, used to walk through the scope of unit, integration, system, and E2E tests, the order to run them in CI/CD, and how to pick performance and failure tests.'
pubDate: 2026-12-26T12:49:00Z
category: engineering
tags: ['testing', 'ci-cd', 'e2e', 'payments', 'idempotency']
---

A customer clicks the pay button. The payment is approved, but the screen doesn't change. The customer clicks the button again, and two payment notifications arrive for the same order.

The function that calculates the amount is correct, and saving the order and approving the payment each work fine on their own. So why did the customer pay twice?

Suppose the first payment succeeded, but its result never reached the screen. If the payment service then treats the second request as a new payment, it can charge the same order twice.

Where should you test for this? Split the question in two, **how much of the system runs together** and **what you check**, and the tests you need and the order to run them in become clear.

## 1. Test scope widens from one function to the whole user journey

Software testing is usually described as starting with unit tests and widening to integration tests and then system tests. For the same payment problem, each scope can confirm different facts.

| Type | Scope | What to check in the payment service |
| --- | --- | --- |
| Unit test | A single function or class | If the order is already paid, does it skip creating a new approval request? |
| Integration test | Interaction between several components | On retry, does the payment service correctly read the approval result it stored? |
| System test | The whole system | Even when the approval result arrives late, do the order status and the charges match? |

An **end-to-end (E2E) test** follows a task the user started all the way to the end. After retrying on the payment screen, it checks that the order history shows the payment as complete and that only one payment record exists.

Checking only the screen can miss a duplicate charge. The order history may show one order while the payment service approved the payment twice. That is why, in this example, the test must also check the payment records.

## 2. One test can serve several purposes

Suppose the team agreed on this condition during planning:

> Even if the payment response for an order is slow and the customer retries, the customer is charged only once.

An E2E test that verifies this condition can go by different names, depending on its purpose:

- **Functional test**: checks that showing the existing payment result on retry works as specified.
- **Acceptance test**: checks that the agreed condition, charging the customer only once, is met.
- **Regression test**: checks that a duplicate-payment bug from the past doesn't come back after a code change.

Three names don't mean you run the same scenario three times. Nor does every acceptance test need to be an E2E test.

For example, a condition like "the discount is capped at 5,000 won per order" can be verified with the calculation function alone. You only need a wider scope to check that the order screen shows the same amount.

There is also **user acceptance testing** (UAT), where real users or business owners walk through the workflow themselves. Unlike an automated acceptance test, it relies on a person judging whether the system fits the actual work.

## 3. Run order is chosen so failures show up early

If the payment screen won't even open, simulating thousands of people paying at once won't measure capacity accurately. The short check you run first, to catch that kind of failure, is a **smoke test**.

Unit tests run at build time, a smoke test confirms basic behavior, and then performance and acceptance tests follow. Here is an example of that flow applied to the payment service's CI/CD pipeline:

| When | What runs | Criteria to move to the next stage |
| --- | --- | --- |
| Right after a code change | Static analysis, unit tests | An already-paid order is not processed as a new payment. |
| After connecting the payment service and its datastore | Integration tests | On retry, the stored approval result is read. |
| Right after deploying the new version to a test environment | Smoke tests | The payment screen opens and a basic payment can be completed. |
| After basic behavior is confirmed | E2E tests, automated acceptance tests | A retry after a slow response still results in only one charge. |
| A staging environment close to production | Performance tests, load tests | Expected order volume is handled, and charge records still match after a failure. |
| During a gradual rollout to production | Canary deployment and monitoring | Payment failure rate and duplicate-charge rate are no worse than the previous version. |

Regression tests are not saved up for a separate final stage. If the bug you want to prevent shows up inside a function, add the test to the unit tests. If it only shows up when the service talks to the datastore, add it to the integration tests.

## 4. Features that work normally can behave differently under load and failure

A customer paying twice in a row is different from two requests arriving at almost the same moment. In the second case, both requests can read the order status before the first approval result is saved.

For this case, an integration test that sends two requests for the same order concurrently and checks that only one approval record remains is useful. That is a different check from sending lots of requests to the whole service.

When checking capacity and recovery, pick the test type based on what you want to learn. The numbers below are examples.

| Type | What it checks | Payment service example |
| --- | --- | --- |
| Performance test | Do response time and throughput meet the target? | 95% of payment requests complete within 500 ms. |
| Load test | Can it handle the expected usage? | The response-time target holds at 1,000 requests per second. |
| Stress test | Where is the limit, and how does it behave past it? | Increase the request rate and find the point where the failure rate spikes. |
| Soak test | Does performance hold under sustained load? | Watch memory usage and response times over 24 hours. |
| Failover test | Does it switch to a backup system on failure? | After the primary datastore fails, payment history can still be read from the backup. |
| Disaster recovery test | Does it recover within the allowed time and data-loss window? | Measure how long recovery took and the timestamp of the last recovered payment record. |

**Chaos engineering** means first deciding which behavior must hold even during a failure, then confirming that assumption with a controlled experiment. In the payment case, the hypothesis to test is "even when the approval response is delayed, there are no duplicate charges."

## 5. The testing pyramid

As a starting point for the overall test mix, roughly 70% unit, 20% integration, and 10% E2E works well. Tests lower in the pyramid are faster and cheaper; tests higher up are closer to the real user experience but slower and more brittle.

When you find a new bug, look for **the smallest scope** that can reproduce it. Prevent the regression at that scope, and confirm the critical user journeys with E2E tests.

For duplicate payments, that means reproducing the moment the requests overlap in an integration test, and using an E2E test to check that the customer's order history matches the actual charge records.
