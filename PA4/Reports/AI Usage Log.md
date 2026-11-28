# F \- AI Usage Report 
Performed by: Nguyễn Hoàng Gia, Trịnh Văn Thành, Lê Đức Thịnh, Nguyễn Công Kiên, Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền


Follow the structure already used in the PA3 AI Usage Report, but record only AI usage relevant to the PA4 work period.

Proposed work split: Each member provides an accurate PA4 AI-use declaration and usage log for their own tasks. Huyền consolidates and standardizes the report. Gia checks completeness and consistency; do not infer or copy usage that has not been reported.

Requirements:  
\- Each member declares whether AI tools were used during PA4.  
\- If used, add a detailed, truthful log of relevant AI-assisted work according to the course guidelines.  
\- Clearly identify the member, task, use of AI, and the member's own contribution/review as required by the reporting format.  
\- Do not copy old PA3 usage entries as if they occurred in PA4.

Submit: Consolidated PA4 AI Usage Report in Markdown.

## PA4 Huyen
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

## **1\. AI Usage Declaration**
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Member: Phan Thị Thanh Huyền

Did this member use AI tools during the PA4 work period? Yes.

Scope: Frontend coverage review against the PA3 use-case diagrams and UI prototypes, revision of the PA4 use-case model and change log, preparation of the C4 Level 2 frontend container diagram, alignment with the existing Level 3 component views, and cleanup of both frontend architecture documents. This log covers my own AI usage.

Tool/model/platform: OpenAI Codex for repository inspection, Markdown and Mermaid editing, and diagram verification. Exact historical model versions and session settings were unavailable.

## **2\. Detailed AI Usage Logs**
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

### **Record 1: Frontend Coverage Review**
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: To compare the PA3 use-case diagrams and UI prototypes with the Chạm Tech frontend.

Prompt excerpts (paraphrased in English): “Create a frontend coverage review for PA4. Compare the PA3 diagrams and prototype evidence with the current frontend, document coverage gaps, and propose corrections to the diagrams.”

AI Output Summary: Created a review by functional group. It distinguished flows with API calls in the source from previews, placeholders, and flows without UI evidence in the inspected branches. It also identified conflicting Wishlist IDs and a missing Review & Rating group.

Human Contribution/Review: I supplied the PA4 requirements and confirmed the frontend coverage review as my individual deliverable.

### **Record 2: Revised Use-Case Model and Change Log**
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: To produce the revised Mermaid use-case diagrams and record changes from PA3.

Prompt excerpts (paraphrased in English): “Use the frontend coverage review and available specifications to revise the PA4 use-case diagrams in Mermaid. Document the changes from PA3 and their rationale in `Changes.md`.”

AI Output Summary: Revised and rendered 10 Mermaid diagrams covering 55 documented use cases. The revision corrected use-case IDs and actor associations, moved discount code application to Checkout, and updated checkout, payment, and refund relationships. Review against TA feedback and the final PA4 specifications remained pending.

Human Contribution/Review: I requested the two shared deliverables and supplied the revision criteria.

### **Record 3: C4 Level 2 Frontend Container Diagram**
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: To document the frontend container and its interactions with the Backend API and supporting services.

Prompt excerpts (paraphrased in English): “Create the frontend portion of the C4 Level 2 container diagram in Mermaid. Describe the web application’s responsibilities and technologies, and label its communication protocols with the Backend API and supporting services.”

AI Output Summary: Created and rendered a Mermaid diagram showing REST requests over HTTP(S), Google sign-in through browser redirects, and direct avatar uploads using presigned URLs. Codex checked the container boundaries against the source repositories and Thành’s backend diagram. Comparison with the completed Level 1 diagram remained pending.

Human Contribution/Review: I defined the frontend scope and supplied the requirements for container responsibilities, technologies, and protocols.

### **Record 4: C4 Level 2 and Level 3 Alignment**
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: To align the new Level 2 frontend container with the existing Level 3 component views.

Prompt excerpts (paraphrased in English): “Use the existing Level 3 frontend component diagrams as context when defining the Level 2 frontend container and its API boundary.”

AI Output Summary: Checked that the React/Vite frontend and Backend API boundaries matched across the two documents. During the initial revision, Codex updated the Level 3 introduction to reference the new Level 2 diagram.

Human Contribution/Review: I provided the existing Level 3 document as workspace context and requested the frontend portion of Level 2\.

### **Record 5: Frontend Architecture Document Cleanup**
Performed by: Phan Thị Thanh Huyền | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: To trim both frontend architecture documents to the material required for submission.

Prompt excerpts (paraphrased in English): “Remove unnecessary links, redundant explanations, and material outside the submission requirements from both frontend architecture documents. Retain the Mermaid diagrams and the descriptions needed to understand them.”

AI Output Summary: Removed hyperlinks, maintenance notes, and repeated explanations. The final files kept the Level 2 diagram, container descriptions, and communication flows, along with the three Level 3 diagrams and short explanations. Codex verified that all four Mermaid blocks were still present.

Human Contribution/Review: I identified excess material and asked Codex to trim both files to the submission requirements.

# PA4 AI Usage Notes — Trinh Van Thanh
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

## 1\. AI Usage Declaration
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Member**: Trinh Van Thanh

Scope: Backend-SWE Spec Kit workflows and direct implementation, regression and API-documentation follow-ups recorded 17–21 November 2026, after the Cart work disclosed in PA3. The original PA3 Cart implementation is excluded; its later business-rule revision is disclosed separately. This is one member’s log, not a declaration for the whole team. Standalone Git operations, general knowledge questions and other projects are excluded.

**Tool/model/platform**: OpenAI Codex, local desktop coding sessions using Backend-SWE and repository-local Spec Kit skills. Exact model/version is not exposed in the retrieved turn history and remains unverified; the PA3 model label is not assumed for PA4.

Access-time convention: All times below are Asia/Saigon (UTC+7), derived from recorded turn timestamps and rounded to the minute. Ranges summarize related turns and include possible gaps; they do not measure continuous usage. Prompts are original excerpts, not a claim to reproduce every full prompt. Retained chat history is the full evidence source.

## 2\. Detailed AI Usage Logs
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

### Record 1: Customer Order Management — Specification, Planning and Analysis
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 17 November 2026, 20:05–21:10 (UTC+7).

**Purpose**: To define customer order browsing, historical details and eligible cancellation.

**Original prompt excerpts**: “Specify Customer Order Management for the existing Backend-SWE single-vendor application.”; “Also allow CONFIRMED; reason optional”; “when cancellation repeats on an already-CANCELLED order, return \*\*204 success\*\*”; “Use a count-first shortcut. Calculate the offset using \`long\` arithmetic.”

**AI Output Summary**: Generated English specification, repository context, checklist, plan, research, data model, API/internal contracts and 49 tasks through specify, plan, tasks and analyze. Analysis identified pagination overflow and inconsistent error catalogues; the artifacts were corrected and reanalysis reported no remaining findings. No application tests were executed during these design steps.

**Human Contribution/Review**: I chose cancellation for PENDING and CONFIRMED orders with optional reason, deferred receipt confirmation, chose distinct-row counts and three-row previews, required synchronized concurrency tests and specified repeat-cancellation and pagination/error fixes before implementation.

**Evidence**: “Specify customer order management”, thread 01a1e99c-807d-7b43-8bb1-a11fa48aa554; specs/008-customer-order-management/{spec.md,plan.md,tasks.md,contracts/api.md,contracts/internal-services.md}.

### Record 2: Customer Order Management — Implementation and Validation
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 17 November 2026, 21:10–22:14; 18 November, 09:38–09:48 (UTC+7).

**Purpose**: To execute the approved 49-task backend plan.

**Original prompt excerpts**: “\$speckit-implement”; “continue the current work”.

**AI Output Summary**: Implemented private order lists, historical detail and cancellation, including repeated 204 responses. Codex marked 49/49 tasks complete and reported 87 feature tests passed. Its validation record distinguishes the 486-test unit run, correction of three stale permission assertions, the passing 18-test affected rerun and 447 passing integration reports; these are historical runs rather than a new aggregate.

**Human Contribution/Review**: I initiated implementation after the design corrections and resumed the interrupted work. My recorded contribution was requirements and workflow direction. Generated application/test code and test execution are attributed to Codex.

**Evidence**: Same order-management chat; specs/008-customer-order-management/implementation-validation.md and tasks.md.

### Record 3: Checkout — Specification, Idempotency Design and Analysis Remediation
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 18 November 2026, 10:19–11:01 (UTC+7).

**Purpose**: To define selected-item checkout, historical order creation and safe successful-request replay.

**Original prompt excerpts**: “Specify Checkout for the existing Backend-SWE single-vendor application.”; “Q1: A, Q2: A, Q3: A”; “Accept and resolve both findings (C1 and I1) before proceeding with implementation.”

**AI Output Summary**: Generated specification, planning/design artifacts and 60 tasks. Analysis found incorrect address-test placement and a fence-first algorithm that could reject a completed replay. Revised the design to look up committed receipts before fencing, recheck after acquiring the fence and recheck before returning an in-progress conflict. Reanalysis reported no remaining findings; this was design evidence, not runtime verification.

**Human Contribution/Review**: I approved lifetime successful-receipt retention, case-sensitive ASCII keys, immutable receipts with HTTP 201 on first success and replay, and normally discovered concurrency tests. I explicitly required the test relocation without lost assertions and receipt-first concurrency fixes.

**Evidence**: Order-management chat; specs/009-customer-checkout/{spec.md,plan.md,tasks.md,contracts/internal-services.md}.

### Record 4: Checkout — Implementation and Full Verification
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 18 November 2026, 11:02–12:06 and 14:46–15:16 (UTC+7).

**Purpose**: To implement the approved atomic checkout and idempotency contract.

**Original prompt excerpts**: “\$speckit-implement”; “continue the current work”.

**AI Output Summary**: Implemented authenticated selected-only/partial checkout, current-price calculation, historical address/item snapshots, atomic cart consumption/order/receipt persistence and permanent immutable replay. Completed 60/60 tasks. The recorded unrestricted Maven verification passed 534 unit and 529 integration tests, 1,063 total, including 41 concurrency cases, with zero failures/errors/skips.

**Human Contribution/Review**: I approved the earlier scope and contracts, invoked implementation and requested continuation after interruption. Codex generated code/tests and ran Maven. This backend/database evidence does not establish frontend end-to-end acceptance or production deployment.

**Evidence**: Order-management chat; specs/009-customer-checkout/implementation-validation.md, final gate T058–T060; session log demo/target/checkout-full-verify.log.

### Record 5: Inventory — Specification, Scope Corrections, Plan and Tasks
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 19 November 2026, 22:16–23:54 (UTC+7).

**Purpose**: To define Inventory foundations and integrate stock availability/reservations with Cart, Checkout and Order lifecycle.

**Original prompt excerpts**: “Specify Inventory Management and its integration with checkout and order lifecycle for the existing Backend-SWE single-vendor application.”; “no, just do the specify skill, i will implement the inventory feature and integrate with cart, checkout, order in the following spec kit steps”; “Resolve finding C1 (CRITICAL) in \`specs/010-inventory-management\` before implementation.”

**AI Output Summary**: Produced 24 functional requirements, 10 success criteria, design contracts and 72 tasks. Repository review found no existing Inventory foundation/payment flow to reuse. After scope correction, Codex removed prematurely created implementation artifacts and returned to specify-only, then followed the requested plan/tasks/analyze sequence. Corrected planned catalog test packages and reassessed the Constitution gate before implementation.

**Human Contribution/Review**: I clarified that the missing Inventory foundation should be built, deferred admin stock management and public receipt confirmation, allowed FAILED vocabulary while deferring its transition/processing, and insisted on separate Spec Kit stages. I required corrected test paths while preserving assertions and discovery.

**Evidence**: Order-management chat; specs/010-inventory-management/{spec.md,plan.md,tasks.md,quickstart.md} and integration-review.md.

### Record 6: Inventory — Implementation and Cross-Domain Verification
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 20 November 2026, 00:00–00:32; resumed at 09:18, 11:23 and 14:36, with final response at 14:37 (UTC+7).

**Purpose**: To implement stock/reserved invariants, order-owned reservations and their connected Cart/Checkout/Order behavior.

**Original prompt excerpts**: “\$speckit-implement”; “continue the current work”; “continue the verification and final review”; “continue the current work that have been stopped because of reaching usage limit”.

**AI Output Summary**: Implemented availability checks, reservation on checkout, release once on cancellation, internal completion consumption and compatible historical/replay behavior. Codex completed 72/72 tasks. An initial full run exposed four stale catalog contract assertions; targeted correction passed 9 checks. A subsequent unrestricted full run passed 572 unit and 585 integration tests with no failures/errors/skips and successful packaging.

**Human Contribution/Review**: I directed continuation and final review and had defined the lifecycle/scope boundaries. Codex performed implementation and automated checks. Admin supply, public confirmation, FAILED/refusal processing, expiry and payment workflows remained deferred.

**Evidence**: Order-management chat; specs/010-inventory-management/implementation-validation.md, final completion; session log demo/target/inventory-full-verified.log. Resumption timestamps are chat events, not proof of continuous active use between them.

### Record 7: Voucher — Specification, Planning, Tasks and Temporal-Validation Fix
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 20 November 2026, 14:41–15:39 (UTC+7).

**Purpose**: To define owned voucher entitlements, Cart price previews, atomic Checkout redemption and historical discounts.

**Original prompt excerpts**: “Specify Voucher Support with Cart Price Preview and Order-Level Discounts for the existing Backend-SWE single-vendor application.”; “Acquire the required Voucher locks first, then sample the authoritative event and validate eligibility. Reuse that event for order, redemption and receipt timestamps. Add a synchronized expiry-during-lock-wait regression.”

**AI Output Summary**: Generated specification, plan, data model, API/internal contracts and 61 tasks. Revised initial code-based proposals to wallet-only owned entitlements, automatic invalid-selection cleanup, invalid-voucher checkout rejection and consumption of only the chosen grant. Analysis found a pre-lock timestamp flaw; revised lock-then-clock eligibility and synchronized expiration tests, with clean reanalysis.

**Human Contribution/Review**: I supplied the custom selection/checkout policy, approved calculation rules and deferred cancellation quota policy. I explicitly requested post-lock authoritative time and timestamp reuse, rather than accepting the first temporal design.

**Evidence**: Order-management chat; specs/011-voucher-support/{spec.md,plan.md,tasks.md,contracts/internal-services.md}; custom-policy prompt attachment in the source chat.

### Record 8: Verification Policy — Constitution Amendment and Voucher Synchronization
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 20 November 2026, 15:43–15:55 (UTC+7).

**Purpose**: To reduce repeated expensive verification while retaining required security and integrity checks.

**Original prompt excerpts**: “Update the Constitution to establish a project-wide \*\*Risk-Based Verification and Regression Testing Policy\*\*.”; “Resolve the CRITICAL Constitution alignment finding C1 for Voucher Support.”

**AI Output Summary**: Used speckit-constitution to amend the Constitution to v1.2.0 while preserving its 17 principles. Added targeted checks after changes, cross-domain checkpoints, one unrestricted full verification near completion, conditional reruns and truthful execution-status records. Analysis detected that Voucher artifacts had not inherited the amendment; synchronized only plan.md, tasks.md and quickstart.md, retaining all 61 task IDs and T058. Final analysis reported no remaining findings. No application tests ran for these document-only edits.

**Human Contribution/Review**: I identified excessive checking cost, specified the exact policy and its constraints, and required synchronization before implementation without weakening mandatory risk-specific tests or claiming unexecuted tests passed.

**Evidence**: Order-management chat; .specify/memory/constitution.md and specs/011-voucher-support/{plan.md,tasks.md,quickstart.md}.

### Record 9: Voucher — Implementation, Full Run and Subsequent Focused Fixes
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 20 November 2026, 15:56–16:40 and 19:53–20:50 (UTC+7).

**Purpose**: To implement wallet selection, discount preview, quota-safe redemption and immutable discounted history.

**Original prompt excerpts**: “\$speckit-implement”; “continue the current work that have been stopped because of reaching usage limit”.

**AI Output Summary**: Implemented all 61 tasks. Codex reported an unrestricted full snapshot with 1,281 passing tests. Subsequent compatible-JSON/body handling and lock/integrity fixes were verified by 33 unit/MVC and 174 connected integration checks; the current application was repackaged. The earlier full run is attributed to its earlier source snapshot and is not relabeled a full run of the later fixes.

**Human Contribution/Review**: I initiated the approved plan and resumed work after a usage-limit interruption. My policy decisions concerned owned grants, selection cleanup, calculation and deferred cancellation rules; generated code and executed checks were Codex work. Admin provisioning and cancellation-quota policy remained deferred.

**Evidence**: Order-management chat; specs/011-voucher-support/implementation-validation.md and tasks.md, including post-full command register and closing criterion/task register.

### Record 10: Product Reviews — Specification, Planning, Tasks and Approval Corrections
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 20 November 2026, 22:00–22:29; 21 November, 08:07–08:38 (UTC+7).

**Purpose**: To define purchase-eligible reviews, ratings, optional images, public reads and editing.

**Original prompt excerpts**: “Specify Product Reviews and Ratings with Optional Images for Backend-SWE.”; “Q1: Exclude from this release.”; “Q2: allow all with maximum 2000 length comment”; “C1: all proposals are approved”; “I1:Align selectors with the actual planned test classes.”

**AI Output Summary**: Created specification, checklist, plan, research, data model, API contract and 59 tasks. Analysis found incomplete proposal approval, mismatched test selectors, checkpoint ordering and duplicated acceptance coverage. Updated approvals including MANAGE\_ORDER, corrected selectors, put the flow test before checkpoint B and separated invalid-rating from optional-content scenarios. Final design analysis reported no actionable findings.

**Human Contribution/Review**: I excluded review deletion, allowed optional content with a 2,000-character comment maximum, approved anonymous reads only for published products and retained inactive authors as Former customer. I approved remaining proposals and explicitly directed all four analysis corrections.

**Evidence**: “Specify product reviews and ratings”, thread 01a1f979-222b-7542-a84a-23dae4976f7b; specs/012-product-reviews/{spec.md,plan.md,tasks.md,contracts/product-reviews.md}.

### Record 11: Product Reviews — Implementation and Migration-Test Compatibility
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 21 November 2026, 08:38–09:51 (UTC+7).

**Purpose**: To implement the approved review feature and execute its generated verification plan.

**Original prompt excerpts**: “/speckit-implement”; “just complete the source test and let maven run the test and after completing testing phase, you check it.”

**AI Output Summary**: Implemented review creation, ratings, optional images, public reading/statistics and edits; completed 59 tasks. The unrestricted run passed 690 unit/MVC tests but ran 699 integration tests with 10 migration-fixture failures. Codex corrected outdated migration assumptions and passed all 19 affected rerun checks. The original full command remains FAILED for its pre-fix test snapshot; no second successful unrestricted run is claimed.

**Human Contribution/Review**: I initiated implementation, set the requested Maven-monitoring approach and had defined/approved the feature contracts. AI generated application/test code, diagnosed fixture failures and ran the checks. The interactive developer-environment smoke script was not executed; automatic flow coverage is documented separately.

**Evidence**: Product-reviews chat; specs/012-product-reviews/verification.md, Final outcome, and verification-summary.json.

### Record 12: Product Reviews Follow-up — CI Checkout Regression Diagnosis
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 21 November 2026, 10:16–10:18 (UTC+7).

**Purpose**: To investigate the failed CI run after review implementation.

**Original prompt excerpts**: “không merge”; “\# Commit 7012337”; “test failed, kiểm tra”.

**AI Output Summary**: Codex inspected the CI failure: 690 unit tests passed, while 699 integration tests included one CheckoutServiceIT failure. Diagnosed a cumulative trigger-statistics assumption (612 observed versus 410 expected), changed the assertion to before/after deltas and reran the full affected class: 38 tests passed. This targeted rerun does not establish a later successful full CI run.

**Human Contribution/Review**: I identified the failed commit, requested investigation and explicitly prohibited merging during diagnosis. Codex made the test correction and executed the targeted verification.

**Evidence**: Product-reviews chat; CI run https\://github.com/Adiff-git/Backend-SWE/actions/runs/44858588990; subsequent fix commit 071eb52 recorded in that chat.

### Record 13: Connected API Documentation — Generated Contract Updates
Performed by: Trịnh Văn Thành | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

**Access log**: 20 November 2026, 21:33–21:47; 21 November, 14:06–14:16 (UTC+7).

**Purpose**: To align API documentation with implemented commerce/review features and the later merged source.

**Original prompt excerpts**: “read the current souce code and update openapi documentation”; “cập nhật openapi doc, tôi đã tự hoàn thành solve conflict và merge rồi”.

**AI Output Summary**: Updated docs/openapi.json and docs/README.md from source. The first documentation validation reported 54 operations and 91 schemas; the later merged-source update reported 61 operations and 100 schemas, including four review and three recommendation APIs, with zero document-validation errors. These are contract checks, not runtime API or frontend acceptance tests; the latter readback also reflected teammates’ merged recommendation code.

**Human Contribution/Review**: I requested both source-based documentation updates and stated that I had personally resolved conflicts and completed the merge before the second update. AI generated/validated the documentation; the history does not attribute merged recommendation implementation to me.

**Evidence**: Both source chats; docs/openapi.json and docs/README.md. Standalone Git push/packaging requests are outside this focused Spec Kit usage log.

# PA4 AI Usage Notes — Le Duc Thinh
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền


## 1\. AI Usage Declaration
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Member: Lê Đức Thịnh  
Did this member use AI tools during the PA4 work period? Yes.  
Scope: Sprint 4 AI work allocation, AI-SWE implementation planning, debugging support, frontend chatbox integration planning, and PA4 documentation preparation.  
Tool/model/platform: OpenAI ChatGPT, web interface. Exact model/version for the historical sessions is not verified. Coding-agent execution details and model information should be added from the original agent sessions if applicable.

## 2\. Detailed AI Usage Logs
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

### Record 1: Sprint 4 Planning and AI Task Allocation
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 21 November 2026 (UTC+7).  
Purpose: To organize remaining AI work and divide responsibilities between the two AI team members.  
Original prompt excerpt: “Hiện tôi là team lead AI nên giờ tôi cần viết task và chia ra cho tôi và Gia là 2 thành viên.”  
AI Output Summary: Suggested a task breakdown based on the existing Jira issues and project context. The proposed allocation covered Agent–Backend integration, Chat API implementation, and real-product scenario validation (SWE-165/166/167), and Recommendation System integration and testing (SWE-162/163/164). It also clarified the distinction between AI service implementation and frontend chatbox integration.  
Human Contribution/Review: I specified the team roles, requested the task allocation in Google Docs before changing Jira, and asked for shorter task descriptions. I pointed out that Gia had already implemented the recommendation baseline and should not review his own work.  
Evidence: ChatGPT conversation “Chia task Sprint 4”; PA4 overview and AI Team task allocation in the team document.

### Record 2: AI-SWE Repository Review and Implementation Planning
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24–25 November 2026 (UTC+7).  
Purpose: To identify remaining AI tasks, prioritize implementation, and prepare focused prompts for a coding agent.  
Original prompt excerpt: “Bạn có thể giúp tôi check code trên github của repo SWE-AI, rồi sau đó giúp tôi tạo prompt để có thể làm các task được ko. Cố gắng chia nhỏ prompt để làm.”  
AI Output Summary: Proposed a sequence of small implementation tasks for the Chat API, Backend integration, and validation against real product scenarios. The guidance discussed when Spec Kit was appropriate and separated AI implementation from frontend integration. Prompts included verification steps rather than treating generated code as automatically complete.  
Human Contribution/Review: I identified the relevant repositories and Jira scope, requested AI tasks as the first priority, and directed the work to be split into manageable steps. I considered whether Spec Kit was needed for the remaining work.  
Evidence: ChatGPT conversation “Kiểm tra task Jira”; AI-SWE repository (https\://github.com/Adiff-git/AI-SWE); Jira SWE-165, SWE-166 and SWE-167. These references identify the work scope, not proof of completed implementation.

### Record 3: Implementation Follow-up and Debugging
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24–27 November 2026 (UTC+7; related follow-up conversation).  
Purpose: To decide how to handle an issue encountered while following the implementation prompt sequence.  
Original prompt excerpt: “Tôi bị như thế này sau prompt 2 có nên nói agent sửa lỗi luôn ko, hay tiếp tục với prompt 3”.  
AI Output Summary: The interaction was used to assess whether the encountered issue should be resolved before continuing dependent implementation tasks. The original screenshot and coding-agent output are the appropriate evidence for the specific error and any subsequent fix.  
Human Contribution/Review: I supplied a screenshot of the encountered issue and asked how to proceed. Successful fixes and test results are not asserted in this record without the original execution evidence.  
Evidence: ChatGPT conversation “Kiểm tra task Jira”, follow-up screenshot after Prompt 2\.

### Record 4: Frontend Chatbox Integration and Branch Preparation
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 27 November 2026 (UTC+7).  
Purpose: To prepare the latest frontend code before integrating the chatbox with the AI-related API.  
Original prompt excerpt: “Hiện tại bên repo Frontend thì đang chưa có code mới nhất trên main mà ở trên nhánh khác, giúp tôi lệnh check code fetch code các nhánh khác về và check. Sau đó mới làm prompt 8 và 9”.  
AI Output Summary: Provided Git workflow guidance for inspecting remote branches before continuing integration. The proposed approach was to account for newer feature-branch changes rather than assume main contained all current frontend code.  
Human Contribution/Review: I identified that the latest frontend implementation was not on main and required the branch inspection step before the remaining integration prompts. I retained responsibility for executing the Git commands, resolving conflicts if needed, and verifying the integrated frontend.  
Evidence: ChatGPT conversation “Kiểm tra task Jira”; Frontend-SWE repository (https\://github.com/Adiff-git/Frontend-SWE). Branch integration and runtime results remain subject to verification.

### Record 5: PA4 Documentation and Submission Evidence Review
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 27 November 2026 (UTC+7).  
Purpose: To review the PA4 documentation assignments, identify missing evidence, and prepare my personal AI usage declaration.  
Original prompt excerpts: “Tôi cần bạn giúp tôi check công việc viết doc cho PA4”; “Ok phần AI Usage report này thì bây giờ làm đi, viết phần của tôi trước”.  
AI Output Summary: Reviewed the PA4 Google Docs sections, identified incomplete or unverified deliverables, proposed a prioritized checklist, and drafted this personal usage report from available conversation history. It also suggested Git log export commands and submission checks.  
Human Contribution/Review: I raised the missing Git log issue from PA3, selected the order of work, and requested that Git logs be exported near the submission deadline. I am responsible for confirming this declaration and checking the final evidence.  
Evidence: ChatGPT PA4 documentation review and AI usage report conversation; PA4 tabs in the team document.

## 3\. Evidence and Review Notes
Performed by: Lê Đức Thịnh | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

The records summarize AI assistance actually evidenced in the available project conversations. They do not establish that all proposed code changes were implemented, merged, or tested. Exact historical model versions, complete agent prompts/outputs, commit references, and execution results should be supplemented from original sessions where available. Final member confirmation and independent team review are pending.

# PA4 AI Usage Notes — Nguyen Hoang Gia
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền


## 1\. AI Usage Declaration
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Member: Nguyễn Hoàng Gia  
Did this member use AI tools during the PA4 work period? Yes.  
Scope: Backend-SWE Feature 2 (UC-037 — Admin Inventory Management): Spec Kit clarification, owner decisions, planning, task generation, analysis remediation, Docker/Testcontainers diagnosis, implementation follow-up, release-gate interpretation and Git workflow guidance; preliminary Feature 3 (UC-044) audit planning; and this PA4 reporting request. The evidence in this conversation principally covers 24–27 November 2026\. This is Gia's personal log, not a declaration for other members.  
Tool/model/platform: OpenAI ChatGPT (this conversation) for requirements reasoning, Codex prompts, review guidance and report drafting; OpenAI Codex for repository-oriented Spec Kit work, code generation and tests as described in the execution reports Gia supplied. Exact historical Codex model/version and session settings were not independently verified.  
Access-time convention: Dates below use Vietnam time (UTC+7) based on this conversation's recorded chronology. Exact per-session start/end times are not asserted. Prompt excerpts are taken from this conversation; long agent prompts and results are summarized, not presented as complete transcripts.

## 2\. Detailed AI Usage Logs
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

### Record 1: Admin Inventory — Scope Definition and Clarification
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24 November 2026 (UTC+7).  
Purpose: To define the Admin Inventory feature around UC-037 without rebuilding V25 Inventory or changing Checkout and Order accounting.  
Original prompt excerpts: “Bây giờ hãy tiếp tục với feature 2”; “Completed \`\$speckit-clarify\` for \*\*Feature 2 — Admin Inventory Management, UC-037\*\*.”  
AI Output Summary: Guided Codebase Audit and Spec Kit Specify/Clarify, identified existing on-hand/reserved/available accounting and 13 proposed business rules. Highlighted that checkout reserves stock, cancellation releases reservations, and completion consumes both counters. Clarification expanded acceptance scenarios and left policy choices explicitly awaiting owner approval rather than treating them as code-backed facts.  
Human Contribution/Review: I supplied the project scope and agent outputs, evaluated the proposed rules, and required the distinction between physical stock and sale eligibility. The AI supplied technical analysis and prompts; source changes were not claimed at this stage.  
Evidence: This conversation; specs/014-admin-inventory-management/{spec.md,decisions.md,repository-context.md,checklists/requirements.md}.

### Record 2: Business-Rule Approval and Technical Planning
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24 November 2026 (UTC+7).  
Purpose: To approve UC-037 policies and turn them into a concrete implementation design.  
Original prompt excerpts: “tôi phê duyệt 13 BR trên”; “Recorded explicit owner approval for \*\*BR-I01–BR-I13\*\* and completed \$speckit-plan for \*\*UC-037 — Manage Product Stock\*\*.”  
AI Output Summary: Prepared the approval-to-Plan workflow and technical design guidance for five Admin endpoints, a durable journal, actor-scoped operation UUID replay, transaction ordering, security and read-query budgets. The finalized specification was reported as 13 FRs, 4 NFRs, 26 acceptance scenarios and 13 approved BRs, with no open owner-approval markers.  
Human Contribution/Review: I explicitly approved BR-I01–BR-I13, including allowing stock adjustments for Disabled variants of non-Archived Products, requiring signed deltas and durable idempotency, and deferring numeric low-stock thresholds. Codex was responsible for applying the approved decisions to artifacts.  
Evidence: This conversation; specs/014-admin-inventory-management/{spec.md,decisions.md,plan.md,data-model.md,contracts/admin-api.md,contracts/transactions.md}.

### Record 3: Task Generation, Analyze Findings and Backlog Remediation
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24 November 2026 (UTC+7).  
Purpose: To construct a verifiable task sequence and find design/acceptance gaps before implementation.  
Original prompt excerpts: “Completed \$speckit-tasks for \*\*UC-037 — Admin Inventory Management\*\*”; “Đã sửa cả 9 phát hiện trong tài liệu và chạy lại \$speckit-analyze ở chế độ chỉ đọc.”  
AI Output Summary: Produced and reviewed a 31-task backlog for T001–T031. The first Analyze identified nine material findings (G01, M01, I01, D01, A01, C02, R01, S01 and V01) on read acceptance, migration fixtures, replay, journal immutability, numeric contracts, committed concurrency, pagination, security and verification. Codex later reported all nine resolved in design/backlog artifacts, with 63 validated dependency edges. Runtime proof was still outstanding at that point.  
Human Contribution/Review: I requested detailed review and correction before implementation, retained the approved business rules, and separated verified development closeout (T030) from external rollout preflight (T031). AI-generated findings were not treated as evidence that tests had already passed.  
Evidence: This conversation; specs/014-admin-inventory-management/{tasks.md,tasks-traceability.md,tasks-validation.md,quickstart.md}.

### Record 4: Docker Permissions and PostgreSQL Testcontainers Verification
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24 November 2026 (UTC+7).  
Purpose: To resolve a Codex execution-environment blocker before running database integration tests.  
Original prompt excerpts: “trước khi implement hãy cùng tôi kiểm tra docker”; “tôi tưởng codex hoạt động docker binh thường rồi mà”; “bạn hãy kiểm tra lại, hoạt động được”.  
AI Output Summary: Compared host Docker evidence (Engine 29.6.0, active daemon, user in docker group) with sandbox socket permission denial. Guided an approved read-only check outside the sandbox; Codex then reported Docker connectivity restored for approved execution. A disposable PostgreSQL Testcontainers run using \`UV\_NO\_SYNC=true bash ./mvnw \-Dit.test=InventoryMigrationIT test-compile failsafe:integration-test failsafe:verify\` passed 7/7 tests against PostgreSQL 17.11. These tests covered existing migration scenarios through V27, not V29.  
Human Contribution/Review: I ran and supplied host terminal diagnostics, challenged the blanket assumption that Docker was unavailable, and directed rechecking before implementation. The approved Codex execution and Failsafe results are attributed to the agent's reported run.  
Evidence: This conversation; Codex Docker/Testcontainers output; existing InventoryMigrationIT Failsafe evidence.

### Record 5: Admin Inventory Implementation and Full Verification
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24 November 2026 (UTC+7).  
Purpose: To execute and verify the approved Admin Inventory backend plan.  
Original prompt excerpt: “Feature 2 — Admin Inventory Management is implemented and verified. T001–T030 are VERIFIED DEVELOPMENT COMPLETE.”  
AI Output Summary: The Codex report stated that V29\_\_admin\_inventory\_journal.sql, five Admin Inventory APIs, atomic stock changes, durable journal/replay, JWT authorization, lifecycle checks and integration tests were implemented. It reported an unrestricted \`UV\_NO\_SYNC=true bash ./mvnw clean verify\` with 969 Surefire and 891 Failsafe tests passed (1,860 total; no failures/errors/skips), including committed transaction/concurrency and migration tests. A stale latest-migration assertion in VoucherMigrationIT was updated to V29 and rerun successfully.  
Human Contribution/Review: I supplied the agent completion report and sought assessment of readiness. Code editing and automated test execution were performed by Codex as reported; I did not claim to have personally rerun the full suite. The reported result establishes development verification, not a deployed release.  
Evidence: This conversation; specs/014-admin-inventory-management/{tasks.md,tasks-traceability.md,quickstart.md}; demo/target/uc037-evidence/full-clean-verify.log (agent-reported path).

### Record 6: T031 Release Gate and Git Integration Decisions
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 24–25 November 2026 (UTC+7).  
Purpose: To distinguish completed backend development from target-database rollout, and decide how to integrate the feature branches.  
Original prompt excerpts: “task số 31 là làm gì”; “T031 có thể hòan thành bằng cách tạo demo data và test không hay là nó phải làm với data thật”; “khi nào mới đc push hay merge”; “tôi merge vào feature 1 nhé”.  
AI Output Summary: Explained T031 as target identification, authorization, Flyway/data preflight, database-role review, backup/restore evidence and rollout planning, separate from T001–T030. Distinguished synthetic migration tests from preflight on the actual target, and explained commit, push, stacked PR and merge dependencies between Features 1 and 2\.  
Human Contribution/Review: I asked for the precise rollout boundary and whether sample data would suffice, then considered merging Feature 2 into Feature 1\. The conversation does not prove that a commit, push, PR, merge or demo deployment actually occurred.  
Evidence: This conversation; specs/014-admin-inventory-management/tasks.md (T030–T031); Feature 1/2 branch discussions.

### Record 7: Next Functional Group — Admin Order Management Audit Planning
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 25 November 2026 (UTC+7).  
Purpose: To select a plausible next backend use case without duplicating existing Order, Checkout or Inventory behavior.  
Original prompt excerpt: “Bây giờ hãy tiếp tục với task tiếp theo”.  
AI Output Summary: Consulted the group's use-case model and proposed UC-044 — Process Customer Orders (Administrator, Core) as a candidate Feature 3\. Drafted a read-only Codex audit prompt covering existing order state transitions, customer cancellation, reservation consumption, payments, authorization and branch dependencies. No Feature 3 implementation or completed audit was evidenced in this conversation.  
Human Contribution/Review: I requested the next task and retained the decision to validate the actual codebase and scope before creating a new Spec Kit feature.  
Evidence: This conversation; PA3 Use-Case Model in the shared team Google Doc; candidate Feature 3 audit prompt.

### Record 8: PA4 AI Usage Report Preparation
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Access log: 27 November 2026 (UTC+7).  
Purpose: To document my own PA4 AI assistance in the format already used by Thành and Thịnh.  
Original prompt excerpt: “bạn hãy vào tab AI usage report PA4 để ghi phần của Gia dựa trên chat này. Hãy dựa vào cách ghi của Thịnh và Thành để làm”.  
AI Output Summary: Read the existing PA4 reporting structure and prepared this member-specific declaration and evidence log from the conversation. The entry identifies agent-reported execution separately from owner decisions and does not infer usage or results for other members.  
Human Contribution/Review: I selected the reporting source and style. I remain responsible for checking factual accuracy, any missing prompt links and final sign-off before submission.  
Evidence: This conversation; shared Google Doc, PA4 → AI Usage Report PA4.

## 3\. Evidence and Review Notes
Performed by: Nguyễn Hoàng Gia | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

The records above describe AI assistance evidenced in this conversation and technical outcomes reported back from Codex; they are not independent inspection of every repository change. Agent-reported full-test counts refer to one reported unrestricted run and are not summed with earlier focused tests. T031 remained pending; no confirmed demo/production rollout is recorded. Git commit, push, PR approval and merge status should be verified from actual Git history before submission.  
Before submission: Gia should review the personal declaration, attach original Codex prompt/output or repository evidence as required by the course, check any exact session timestamps or model/version metadata, and obtain independent reviewer confirmation. This entry does not substitute for frontend end-to-end evidence or other members' AI logs.

# PA4 AI Usage Notes — Nguyen Cong Kien
Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

## 1\. AI Usage Declaration
Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

* **Did this member use AI tools during the PA4 work period?** Yes.  
* **Tool/platform** — Claude; OpenCode; Builder.io  
* **Scope** — AI assisted with frontend UI implementation and  API integration.  
* **Access log** — The records below are based on the PA4 Claude, OpenCode and Builder.io conversation. Exact session times were unavailable. The prompts are paraphrased in English.

## 2\. Detailed AI Usage Logs
Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

### Record 1: Mock Mode for the Cart API 
Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: Work around the empty user database by letting the cart run on mock data without a logged-in customer.   
Prompt: “Could you create a new mock mode that takes value from mock instead? Maybe use VITE\_USE\_MOCKS=true in the .env file.” (with cartApi.js, useCart.js and the existing /src/mocks/cart.js attached)   
AI Output Summary: Proposed a VITE\_USE\_MOCKS flag with .env and .env.example entries. Split the API into cartApi.real.js, a switching cartApi.js, and a new cartApi.mock.js that mimics the CartResponse shape from openapi.json. The mock enforces stock limits, same-variant merge, selection rules, voucher applicability and reasons, and persists state to localStorage, with a window.resetMockCart() helper. Also gave a login bypass for useCart.js and listed assumptions to verify: the route guard, the error shape expected by mapApiError, the variant-switcher data shape, and bundle size.   
Human Contribution/Review: I identified the blocker (no users in the database), chose the VITE\_USE\_MOCKS approach, provided the existing code and mock file, and decide whether and how to apply the change in the codebase.

### Record 2: ProtectedRoute Mock Bypass 
Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: Make the route guard skip authentication when mock mode is on.   
Prompt: Pasted ProtectedRoute.jsx (which already declared USE\_MOCKS but did not use it).   
AI Output Summary:  Gave a fix: an early return of \<Outlet /\> when USE\_MOCKS is true, placed after the hooks to respect the rules of hooks. Suggested a grep for other login checks (such as the add-to-cart button), confirming the useCart.js bypass, a shared USE\_MOCKS constant in src/config.js, and restarting the Vite dev server after editing .env.   
Human Contribution/Review: I provided the actual file so the answer matched my code, and I apply and test the change. 

### Record 3: Builder.io Component Generation from Figma 
Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: Turn a Figma design into a React component without hand-coding the layout and styling. Prompt: Gave Builder.io the link to the Figma frame (Chạm Tech design, node 299-1383) with these instructions: "Add a NEW screen from this Figma frame." Do not modify, rename or delete any existing files, and do not change the home screen; only add new files. Add a new route at /cart (a new route file, registered in routes.ts next to the existing home route). Put the components in a new folder, components/category/, with one component per file, its own CSS file and specific class names like category-page\_\_title. Stack: React, plain JavaScript (.jsx only, no TypeScript), no new dependencies, no loaders, actions or database; responsive, desktop-first. Do not build a header or footer, since the app provides them elsewhere, and do not add navigation links between screens. Reuse existing components if the design matches them (for example ProductCard in components/storefront/): import them, don't duplicate them. Data: mock data in a separate file (mocks/category.js), prices as numbers (VND), no fetch calls. Colors and fonts come from the existing CSS variables, with no hardcoded values.   
AI Output Summary: Builder.io generated the /category screen from the Figma frame as new files only: a route registered next to the home route, components in components/category/ with their own CSS files, and mock data in mocks/category.js. It followed the constraints in the prompt (JSX only, no new dependencies, no header or footer, existing CSS variables, reuse of existing components where they matched).   
Human Contribution/Review: I chose the Figma frame and wrote the constraints so the output would not touch existing files or the home screen. After generation I adjusted the wiring (props, data and connections to the rest of the app) so it fits our project.

### Record 4: GitHub Spec Kit with opencode
Performed by: Nguyễn Công Kiên | Reviewed by: Nguyễn Hoàng Gia | Edited by: Phan Thị Thanh Huyền

Purpose: Use the Spec Kit workflow (specify, plan, implement) driven through opencode to build a frontend feature from written requirements.   
Prompt: Ran the /speckit.\* prompts, including the product detail plan prompt and the cart specify prompt, with the project conventions and API spec as inputs.   
AI Output Summary: Spec Kit with opencode produced the feature specification, implementation plan and code from my prompts, following the conventions and API contract I provided.   
Human Contribution/Review: I wrote the prompts and supplied the conventions, API spec and Figma-based UI. At the end I ran the app and tested the feature, and found no problems.
