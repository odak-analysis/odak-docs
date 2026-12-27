# Speaker notes

Speaker notes of the SE 4910 end-of-semester demonstration (ODK-75). The slides are in `odak-demo-slides.pdf`.

The mock-store recording on slide 11 is not included in this repository (Written Consent Form, sections 4 and 5).

## 1. Opening

[about 25 s]

While the dots move: Hello, we are the ODAK team. This is how our system sees the people walking in a store: as nameless dots. (Click, wait 7 seconds.) ODAK turns these dots into meaning. Today we will show what our project is, where we are and what we will do next.

## 2. The problem we solve

[about 35 s]

Problem: An online store knows what a customer looks at. A physical store sees only the sales; it does not know how many people came in, or how long they stayed at which aisle. Solution: We turn the cameras that the store already owns into anonymous numbers. Why: In Türkiye, about eighty percent of trade is still not online. Some products on the market estimate age and gender from faces, and some need extra sensors. We use neither.

## 3. What is ODAK?

[about 25 s]

ODAK: Observe, Detect, Analyze, Know. We turn the security cameras that a store already has into anonymous numbers. Our users are the regional manager and the store manager. There is no face recognition and no video recording; only numbers leave the store.

## 4. Sustainable Development Goals

[about 25 s]

Our main goal is SDG 8. Target 8.2: the store makes more productive decisions with the cameras it has. Target 8.8: employees are not monitored one by one; there are only total numbers per shift. Our secondary goal is SDG 9, target 9.4: we use the existing cameras instead of buying new hardware.

## 5. Team

[about 15 s]

We are a team of four. The team leader changes every sprint. Our advisor is Prof. Dr. Mehmet Süleyman Ünlütürk.

## 6. Project map

[about 30 s]

Our GitHub organization has five repositories. Three of them are the product itself: edge turns video into numbers, server stores the numbers, and dashboard shows them. odak-docs keeps the proposal and the SoW, and .github keeps the team rules and the PR template. With separate repositories, everyone can work on their own part with branches and pull requests. A shared data format connects edge and server.

## 7. Tech stack

[about 25 s]

Edge is the computer in the store: Python, OpenCV and ONNX Runtime. It finds people with the RTMO model and tracks them with OC-SORT. The server uses Django and PostgreSQL. The dashboard uses React and ECharts. Video does not leave the store; only numbers are sent. Everything is open source, with no paid services.

## 8. Where we are

[about 30 s]

Sprint 1: the proposal. Sprint 2: the topic changed to ODAK, and we submitted the revised proposal. Sprint 3: the SoW. Sprint 4: feasibility with one camera; tracking and speed measurement. Sprint 5: the first end-to-end run; the numbers reached the dashboard from the edge. Now, in Sprint 6, we are fixing defects and preparing a repeatable demo.

## 9. Features

[about 35 s]

The SoW has six main features. The first version of the five in solid color works: we detect and track people, we count entries and aisle dwell time, only numbers go to the server, the dashboard shows them, and the line and the aisles are drawn with the setup tool. None of these is completely finished; parts such as peak hours, branch comparison and shift reports come in the next sprints. Separating staff from customers starts in Sprint 7.

## 10. What is next

[about 25 s]

Next semester has seven sprints. S7: the main recording and labeling. S8: reports and serving measurement. S9: integration and a second simulated store. S10: buffer. S11: the formal measurement of all acceptance criteria. S12: the release candidate. S13: handover.

## 11. Tracking in action

[about 40 s]

This is our mock-store recording, at about two and a half times the speed. The pink line is the entrance, the purple area is the aisle, the pink dot is the foot point, and the white trail is the path walked. The number below the person is the time spent in the aisle. In these 50 seconds the system found 3 entries and 2 aisle visits, the same as the manual count. We have written consent from everyone in the recording; only the team and the advisor may see the footage. In real use, video is never recorded.

## 12. Dashboard

[about 25 s]

On the left is the real result of our own recording: 26 entries, 19 aisle visits, 7.1 seconds on average. The recording is short, so only one hour has data. On the right is sample data with made-up numbers; it shows how the screen would look for a busy electronics store. A manager sees only their own store.

## 13. Targets and first results

[about 40 s]

These are the first measurements of our acceptance criteria. Speed: the target is 10; we get 27.5 FPS on a laptop with a GPU, but only about 2 on a laptop without one, so for now a GPU is needed. Entries: 27 by hand, 26 by the system. Aisle dwell time: 15 seconds by hand, 7.1 seconds by the system. This does not match yet; the likely reason is that a visit is split when tracking is lost, and we are working on it. These are initial results: a single recording, and the speed covers only the part up to tracking. The formal measurement is in Sprint 11.

## 14. Impact

[about 35 s]

Economic: no new cameras or sensors and no paid services; one laptop per store. It does not take anyone's job; it helps justify extra staff in busy hours. Sustainable: existing cameras are reused, and setup is done once; if a camera moves, the setup is renewed. Ethical: no faces and no identities, and employees are not measured one by one. Legal: designed for KVKK; informing the customers is the store's responsibility. In the mock store, we have written consent from everyone.

## 15. Thank you

[about 10 s]

Thank you for listening. We are happy to take your questions.
