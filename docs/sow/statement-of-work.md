# Statement of Work

**ODAK — Observe, Detect, Analyze, Know**  
**Project team** · Batıkan Akdeniz, Yasir Özer, Başar Özkaşlı, Zeynep Yıldız  
**Advisor** · Prof. Dr. Mehmet Süleyman Ünlütürk

# Introduction

Online stores collect data on customer behavior by design: every product view, search and abandoned basket is logged. Physical stores, in contrast, mainly rely on their point-of-sale (POS) systems, which record only completed purchases. A physical store therefore cannot see which aisles attract attention without turning into sales, at which hours it is crowded, or how many customers leave without being helped by staff. This blind spot matters because physical stores still carry most of the trade in Türkiye: in 2025, e-commerce accounted for only about 19.5% of total trade \[1\]. Without in-store behavior data, decisions such as aisle and product placement and shift staffing rely on sales figures and managers' experience. Staffing in particular has a measurable cost: a study of 41 stores of a large retail chain found that all of them were systematically understaffed during peak hours, and estimated that eliminating this understaffing would significantly increase sales and profitability \[2\]. Most chain stores already operate security cameras, but these cameras are used only for recording and later review; the information they could provide about customer behavior remains unused.

ODAK is designed for retail chains in Türkiye that operate many physical stores, such as home-electronics chains with stores in shopping malls. It has two main users. Regional or headquarters operations managers compare branches and decide aisle layouts together with category managers; they use ODAK to compare the same aisle across stores and to find aisles that attract interest. Store managers plan the weekly shifts and decide where displays are placed; they use ODAK to see busy hours and the share of unserved customers per shift and to support their staffing requests with data. Both users work in a desktop web browser and see only the stores linked to their account. In addition, an installer sets up each store once with the setup tool; the installer is not a user persona of the product (see Store Setup Flow).

ODAK turns the security cameras that a store already owns into anonymous store analytics. It consists of four parts. First, an in-store edge analysis module runs on at least one laptop-class computer per store: it reads the camera streams on the store network and processes the video in memory, detects and tracks people, maps their positions onto the store floor plan, separates staff from customers by uniform color, and measures visitors, busy hours, aisle dwell time, stop rate, reach-to-product gestures and, where enabled, whether customers are served. It then aggregates these measurements per store, per aisle and per shift. Second, a setup tool lets an installer map each camera onto the floor plan, draw and name the aisles, record the staff uniform color and enable the serving metric for the store. Third, a central server receives only the aggregated numbers, manages user accounts and links each account to its stores. Fourth, a web dashboard shows store overviews, floor-plan heatmaps of aisle interest, branch comparison and per-shift reports, and exports them as PDF.

Fig. 1. System architecture of ODAK: video is processed only inside the store; only aggregated numbers leave it.

ODAK's scope is limited by privacy by design and by the MVP. ODAK does not recognize faces or identify people: staff are recognized only as a role by their uniform color, and track numbers are temporary and stay within each camera. No video or image of a person is stored or sent; the live preview in the setup tool is not recorded, and only aggregated numbers leave the store. ODAK does not measure individual employees: serving is reported only as a per-shift aggregate, shift reports with fewer than three staff members are hidden, and the serving metric can be disabled per store. ODAK does not read sales (POS) data; managers compare its aisle interest with their own sales reports. The running system uses no third-party APIs or cloud services. Live alerts to staff are not part of the MVP, and the dashboard targets desktop browsers, with a mobile view as an extra feature.

The major risks we foresee and how we plan to deal with them are listed in Table 1.

**Table 1.** Major risks and mitigation

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Reach-to-product gestures are hard to detect from high ceiling cameras (shelves hide hands, top-down view) | Aisle interest is less precise | Test on overhead datasets; at installation, check which metrics each camera can measure reliably and disable the others; fall back to dwell-based interest |
| People's tracks break into pieces after occlusions | Visitor counts and dwell times are distorted | Tracker tuned for occlusion; metrics that tolerate broken tracks; join track pieces by position and time only, without appearance features |
| Staff and customers are confused (lighting, customers wearing similar colors) | Wrong serving and visitor figures | Per-store uniform color calibration; people whose role is uncertain are left out of the metrics; accuracy is measured and reported |
| No open dataset contains staff–customer interactions, and labeling takes time | Serving detection cannot be trained or evaluated | Record a mock store at school with the team's written consent; label with a free annotation tool that interpolates between frames (CVAT); also test on real-store footage from RetailAction \[3\] |
| A laptop cannot process the video in real time | Live demo and multi-camera use are limited | Lower-resolution camera stream, frame skipping and small models; if still too slow, evaluate on recorded video and report the measured speed |
| Video, face crops or identities leave the store by mistake | The privacy promise and KVKK compliance break | No face recognition or identity by design; only aggregates leave the edge computer; automated tests check that no video or face crop is stored or sent and that small shifts are hidden |
| The analysis pipeline, server and dashboard do not fit together | The end-to-end flow fails late in the project | Fix the aggregate data format early and build the full flow for one store first |
| In a real store, wrong numbers cannot be checked against stored video | Errors are hard to find after installation | Numeric event logs (time, zone, duration, confidence) instead of video; live preview without recording at installation; diverse test videos before deployment |
| A camera is moved after installation | Heatmaps and distances become wrong without notice | Periodic check against fixed reference points in the scene; location-based metrics of that camera are marked invalid until it is recalibrated |

## Literature Review

### Introduction

ODAK needs to answer two questions from a store’s existing cameras. Which aisles attract attention, and what share of customers in a shift receive no observed assistance? The following evidence covers tracking and pose, shelf behavior, staff–customer interaction and privacy. It also distinguishes results measured on research datasets from capabilities described by vendors and inventors.

### Thematic review

**People, pose and camera angle.** YOLO-Pose detects a person and their keypoints in one pass. ByteTrack associates detections across frames using box overlap, including low-confidence detections that can recover a partially obscured person \[4\], \[5\]. This supports temporary tracks within each camera. The camera angle matters. RAPiD accounts for rotated bodies in overhead fisheye images, while WEPDTOF reports particular difficulty near image boundaries \[6\], \[7\]. Yu et al. found that a top-view pose estimator lost about 15 AP when fed detected boxes in place of ground-truth boxes \[8\]. Yang et al. measured greater floor-position error near the edge than at the center of a fisheye view \[9\]. For ODAK, one successful entrance count therefore says little about wrist visibility at the shelf or position accuracy across the aisle.

**From traffic to aisle interest.** An image-space heatmap shows where boxes accumulate, but cannot by itself assign a visitor to a floor-plan aisle or tell whether the visitor reached for a product \[10\]. RetailAction and MERL Shopping supply labeled examples of shelf interaction from overhead views \[3\], \[11\]. Paolanti et al. separate browsing from restocking, while Schrijvers et al. demonstrate embedded detection and tracking with an existing camera \[12\], \[13\]. ODAK combines stops, reaches per aisle visit and dwell time. FR-39 specifies the two-input fallback when reaches are not measured. Neither score establishes purchase intent.

**Observed service.** Mani et al. link peak understaffing to store performance using traffic, sales and labour data. They lacked observations of service or abandonment \[2\]. Hui et al. used shopper-worn cameras and manual coding. Staff interaction during product consideration was associated with purchase, with no causal conclusion about staffing \[14\]. F-formation research uses position and orientation to identify a conversational group \[15\], \[16\], \[17\]. Distance conventions depend on context \[18\]. The Verint patent already describes detecting proximity over time and optionally checking facing direction, then attributing results to employees \[19\]. ODAK uses these cues to estimate a shift-level share. Its evaluation includes customers who pass close to staff without receiving help (NFR-12).

**Privacy and processing location.** Wang et al. process video near the camera and retain encrypted originals. Ananthanarayanan et al. describe the trade-off between processing cost, frame rate and latency \[20\], \[21\]. ODAK processes live frames in store memory and sends aggregate values to the server. Sweeney’s work on record linkage also explains why several releases can reveal more than one release \[22\]. FR-18 and NFR-15 therefore cover the complete shift report and overlapping outputs. A manager who already knows the shift roster can still associate a visible shift average with that group.

**Existing products and patents.** The following comparison records capabilities from vendor documentation and patent descriptions. Documentation of a design does not establish its accuracy on ODAK’s footage.

**V-Count and Xovis.** V-Count describes ceiling sensors and infrared shoulder tags that exclude employees from visitor counts \[23\]. Xovis likewise uses compatible sensors but recognizes a common visual tag on the sensor itself. The shared pattern does not identify a particular employee \[24\]. ODAK uses a store-calibrated uniform color and tests classification accuracy under normal lighting (NFR-11).

**FootfallCam and RetailNext.** FootfallCam describes tag-free staff exclusion on existing cameras using movement and dwell patterns. Its FAQ describes post-processing, on-premises hosting as an option, and classification without face recognition \[25\], \[26\]. RetailNext’s Aurora uses a dedicated ceiling-mounted sensor for traffic, dwell, shopper paths and staff exclusion. The vendor describes onboard behavioral analytics, configurable privacy controls and a high-resolution video capability \[27\]. These products show that neither camera reuse nor on-device counting alone distinguishes ODAK.

**Udentify and related designs.** REM Vision Lab reports acquiring the rights to Udentify. Its current eyeQ Nova platform advertises people counting and age and gender estimation \[28\], \[29\]. These documents do not establish how the historical Udentify deployment retained footage. The Walgreen patent describes aisle assistance alerts and optional facial cues. The Tempo patent describes counter waiting time using appearance to recognize returning customers \[30\], \[31\]. ODAK excludes demographics, repeat-visitor recognition and individual assistance alerts.

**Engineering approach.** The Scrum Guide uses an inspectable increment to inform the next sprint \[32\]. ODAK applies this in S4–S6 by checking camera feasibility, exercising the aggregate data path, and comparing entry and dwell results against labels. The RTSP specifications inform local camera input, and TLS informs the protected transfer of aggregates \[33\], \[34\], \[35\]. These protocol choices do not establish that the complete product meets its privacy criteria. Those have separate tests under NFR-14–NFR-18.

### Critical analysis

The comparison narrows the proposal’s four gaps. First, existing-camera analytics and tag-free staff exclusion are already available \[25\], \[26\]. Second, assistance and queue time have substantial prior art \[19\], \[31\], but the reviewed designs measure different outcomes from the share of customers left unserved during a reported shift. Third, ODAK’s privacy contribution is a testable combination of local processing, aggregate-only transfer and suppression across screens, PDFs and API responses. Fourth, shelf-interaction datasets help evaluate reach detection \[3\], \[11\], but they do not validate a managerial aisle-interest score on an angled store camera. These are scoped differences within the sources reviewed.

Two claims require project evidence. Published detector or tracker speeds do not establish end-to-end performance for decoding, pose, tracking and aggregation on the reference laptop \[4\], \[5\], \[13\]. Similarly, proximity and facing direction can occur when people pass one another. S4 measures speed and checks the view. The team then tunes interaction thresholds on separate recordings and evaluates the frozen rule on labeled served and unserved customer visits.

### Conclusion

Prior work supports testing temporary position-based tracks, shelf gestures and interaction cues. The planned evaluation connects each choice to a decision: entrance and aisle accuracy for O1, reach and serving accuracy for O2–O3, disclosure tests for O4, sustained processing speed for O5 and completion of both managers’ reporting tasks for O6. The results will determine which metrics the demonstrated camera view can support.

# Purpose of the Project (Aim of the Product)

## Aim

To give physical retail chains in Türkiye the kind of customer insight that online stores already have (which aisles attract interest, when stores are busy and how many customers are left unserved) by turning their existing security cameras into anonymous, aggregated reports that support placement, branch and staffing decisions, without identifying customers or monitoring individual employees.

## Objectives

Each objective is achieved when it meets a minimum threshold; a higher target level shows full success. These are evaluation targets. The Acceptance Criteria section defines the measurements for all six objectives, including busy hours and stop rate, and identifies the thresholds still awaiting a team decision.

- **O1.** Count visitors and measure busy hours, aisle dwell time and stop rate without identifying anyone (e.g. visitor count error ≤ 15% minimum, ≤ 10% target; dwell time error ≤ 25% / ≤ 15%).
- **O2.** Detect reach-to-product gestures from body keypoints (e.g. F1 score ≥ 0.50 / ≥ 0.70).
- **O3.** Separate staff from customers by uniform color and detect whether customers are served, as an optional per-store metric (e.g. role accuracy ≥ 85% / ≥ 90% under normal store lighting; serving F1 score ≥ 0.60 / ≥ 0.75).
- **O4.** Ensure privacy by design: automated tests show that no video or face crop is stored or sent and that shift reports with fewer than three staff members are hidden (all tests must pass).
- **O5.** Run the analysis on an edge computer: at least one camera stream at ≥ 5 / ≥ 10 frames per second on a team laptop.
- **O6.** Provide a web dashboard for desktop browsers (a mobile view is an extra feature) with floor-plan heatmaps and per-shift reports, on which both personas complete their happy paths without errors, including branch comparison with a second, simulated store (minimum); the second store is fed by the real analysis pipeline from a rearranged mock store (target).

### Consistency with the Project Proposal

The aim and objectives are the same as in the revised Project Proposal; the objectives are only numbered O1–O6 so that later requirements can refer to them. The Introduction keeps the problem statement and the risk table of the Proposal; the review of research and existing products is left to the Literature Review, and the target users, the product parts, the scope limits and the architecture (Fig. 1) are described in more detail.

## Alignment with the UN Sustainable Development Goals

ODAK contributes mainly to SDG 8, Decent Work and Economic Growth \[36\], which the team chose as the project's main goal in the Sprint 1 Technical Meeting. It also makes a smaller contribution to SDG 9, Industry, Innovation and Infrastructure \[37\]. Table 2 summarizes the targets, ODAK's contribution and the related objectives (O1–O6, see Objectives).

**Table 2.** SDG targets addressed by ODAK

| Goal | Target | ODAK function | Objectives |
| --- | --- | --- | --- |
| SDG 8 (main) | 8.2 – Higher productivity through technological upgrading and innovation | Visitor, busy-hour, dwell, stop-rate, reach and unserved-customer reports from existing cameras, used for placement and staffing decisions | O1, O2, O3, O6 |
| SDG 8 (main) | 8.8 – Protect labour rights and promote safe and secure working environments | Operations are measured without monitoring individual employees: no faces or identities, per-shift aggregates only, shifts with fewer than three staff hidden | O3, O4 |
| SDG 9 (secondary) | 9.4 – Upgrade infrastructure with increased resource-use efficiency | Existing security cameras and a laptop-class edge computer are reused; no new sensors or staff tags; only aggregated numbers leave the store | O5 |

### SDG 8 – Decent Work and Economic Growth

**Target 8.2:** “Achieve higher levels of economic productivity through diversification, technological upgrading and innovation” \[36\].  
ODAK upgrades the security cameras a store already owns into a measurement tool: it reports visitors, busy hours, aisle dwell time, stop rate and reach-to-product gestures per aisle (O1, O2), and the share of unserved customers per shift (O3). Store and regional managers use these reports on the dashboard (O6) to place products and staff shifts based on data rather than on sales figures alone; understaffing at peak hours has been shown to reduce retail sales and profitability \[2\].

**Target 8.8:** “Protect labour rights and promote safe and secure working environments for all workers” \[36\].  
ODAK measures store operations, not employees. Staff are recognized only as a role by uniform color, there is no face recognition, track numbers are temporary and stay within each camera, serving is reported only as a per-shift aggregate, and shift reports with fewer than three staff members are hidden, so no report can be traced back to an individual employee (O3, O4); the serving metric can also be disabled per store. This follows the KVKK guidance that workplace cameras should not be used to monitor employees' performance or productivity \[38\], and shows that in-store analytics does not need to turn into employee surveillance.

### SDG 9 – Industry, Innovation and Infrastructure

**Target 9.4:** “By 2030, upgrade infrastructure and retrofit industries to make them sustainable, with increased resource-use efficiency” \[37\].  
ODAK retrofits existing retail infrastructure instead of adding new hardware: it runs on the store's installed cameras and at least one laptop-class edge computer (O5), needs no extra sensors or staff tags, and sends only aggregated numbers instead of streaming or storing video. Because Target 9.4 focuses on industry and infrastructure at large, this contribution is limited and SDG 9 is treated as a secondary goal.

### Consistency with the Project Proposal

The goals and targets are the same as in the revised Project Proposal (SDG 8 with Targets 8.2 and 8.8, SDG 9 with Target 9.4). The Statement of Work adds two clarifications: SDG 8 is marked as the main goal, following the Sprint 1 Technical Meeting, and each target is linked to the project objectives.

# User Personas of the Product

The personas are carried over unchanged from the revised Project Proposal. They were checked against the Sprint 1 Technical Meeting decisions (17.10.2026: no face recognition, no individual staff tracking, anonymous and aggregated per-shift reports) and are consistent with them.

## Persona 1 — Selin Kaya, Regional Operations Manager (primary persona)

- **Occupation:** Regional operations manager of a home-electronics chain with 18 stores in the Aegean region.
- **Demographics:** 52, female, based in İzmir; uses a laptop at the office and during store visits.
- **Background:** Has worked in retail for 25 years and was a store manager before. She visits each store once a month and decides aisle layouts together with the category managers.
- **Challenges:** She sees only sales (POS) figures and cannot explain why one branch sells better than another; a store visit shows a single day. The company's legal department rejected camera solutions that recognize faces because of KVKK.
- **Needs:** Compare branches with the same metrics, find aisles that attract interest but do not sell, and spot shifts with many unserved customers, all without legal risk.

*Note:* ODAK does not read sales data. Selin finds aisles that attract interest but do not sell by comparing ODAK's aisle interest (stop rate, reaches, dwell time) with the chain's own POS reports.

## Persona 2 — Murat Demir, Store Manager

- **Occupation:** Manager of one of the chain's stores in an İzmir shopping mall.
- **Demographics:** 33, male; manages 9 staff members in two shifts; works on the desktop computer in the store's back office.
- **Background:** He prepares the weekly shift plan and decides where campaign displays are placed.
- **Challenges:** On weekends the store is crowded and some customers leave without help; he cannot show the region that extra staff are needed at peak hours, and he has little time for analysis.
- **Needs:** See busy hours and the share of unserved customers per shift on the back-office computer, see which displays attract attention, and use this data to justify extra staff.

*Note:* With 9 staff in two shifts, Murat's shifts normally have at least three staff members, so his shift reports are shown. A shift with fewer than three staff members is hidden (see HP2.3).

# Happy Paths of the User Personas

The happy paths cover the MVP functions. Each step is numbered so that functional requirements can refer to it (e.g. "derived from HP1.2"). For each step, the tables state what the user does and what the system shows; the last column links the step to the high-level functional requirements (FR1–FR6) of the Project Proposal. Steps that happen outside the system are listed as outcomes. Fig. 2 and Fig. 3 show the screens of the two happy paths, labeled with the step numbers.

**Preconditions (both happy paths)**

1. The user works in a desktop web browser and is signed in; the account sees only the stores linked to it.
2. Each store has been set up with the store setup flow (SF1): cameras are mapped onto the floor plan, and aisles are drawn and named from a chain-wide list (e.g. "TV & Audio"), so the same aisle can be compared across stores.
3. Each store has sent at least one week of aggregated data.

**Privacy.** No step shows a person, a face, a track or an individual staff member. All values are aggregated per store, per aisle or per shift, in line with the Sprint 1 Technical Meeting decisions (17.10.2026). Values that relate to staff (the share of unserved customers) are shown only per shift and only for shifts with at least three staff members; values shown per hour or per aisle relate only to customers.

## HP1 — Selin rolls out the best-performing aisle layout (Fig. 2)

**Table 3.** Regional operations manager happy path (HP1)

| Step | User action | System response | FR |
| --- | --- | --- | --- |
| HP1.1 | Selin opens *Branch comparison* from the main menu. | Shows her linked stores, an aisle selector and a date-range selector. | FR4, FR5 |
| HP1.2 | She selects the TV & Audio aisle and the last four weeks. | Shows the stop rate, reaches per aisle visit and average dwell time of this aisle in each store side by side, sortable by each metric. | FR2, FR5 |
| HP1.3 | She sorts by stop rate and selects the best-performing store. | Highlights the store and offers to open its floor-plan heatmap. | FR5 |
| HP1.4 | She opens the store's floor-plan heatmap. | Shows the floor plan with the interest of every aisle for the same period, with the TV & Audio aisle marked, and lists the aisles with the highest average dwell time. | FR1, FR2, FR5 |
| HP1.5 | She downloads the comparison as a PDF. | Generates a PDF with the comparison table, the heatmap and the aisle list. | FR5 |

*Outcome (outside the system):* Together with the category managers, Selin decides to apply this layout in the other stores and reviews the product range of the aisles with the highest average dwell time.

Fig. 2. Happy path of Selin (regional operations manager).

## HP2 — Murat justifies extra weekend staff (Fig. 3)

*Additional preconditions:* The serving metric is enabled for Murat’s store, and the start and end times and the number of staff of each shift are entered by the store manager each week, before the shifts start (FR-38, FR-16).

**Table 4.** Store manager happy path (HP2)

| Step | User action | System response | FR |
| --- | --- | --- | --- |
| HP2.1 | Murat opens the overview of his store. | Shows today's visitor count, busy hours and links to the reports. | FR2, FR4, FR5 |
| HP2.2 | He opens *Shift reports*. | Shows a date-range selector and the shifts of the selected period. | FR5 |
| HP2.3 | He selects last weekend. | Shows each shift with its visitor count, its share of unserved customers and the number of eligible customer visits the share is based on. Shifts with fewer than three staff members, or without an entered staff count, are shown as "Hidden for privacy". | FR2, FR3, FR4, FR5 |
| HP2.4 | He opens the shift with the highest share of unserved customers. | Shows the shift's share of unserved customers with the number of eligible customer visits it is based on, its hourly visitor count and the aisles with the highest average dwell time during the shift. | FR2, FR3, FR5 |
| HP2.5 | He downloads the shift report as a PDF. | Generates a PDF with the shift summary, the hourly visitor count and the aisle list. | FR5 |

*Outcome (outside the system):* Murat attaches the PDF to his request to the region for an extra staff member at the busiest hours and aisles of the weekend (e.g. Saturday 13:00–16:00 in the TV & Audio aisle).

Fig. 3. Happy path of Murat (store manager).

## Store Setup Flow (supporting flow)

*Decision:* The installer is not a user persona of the product, so the store setup is described as a supporting flow, not as a third happy path. Its steps are numbered in the same way so that the requirements of the setup tool (FR6) can be traced to them.

*Precondition:* The edge computer is connected to the store network and can read the camera streams.

**Table 5.** Store setup flow (SF1)

| Step | Installer action | System response | FR |
| --- | --- | --- | --- |
| SF1.1 | Opens the setup tool on the edge computer and selects the store. | Lists the store's cameras with a live preview that is not recorded. | FR6 |
| SF1.2 | For each camera, marks at least four matching reference points on the camera image and on the floor plan, and disables the metrics that the camera cannot measure reliably (FR-40). | Computes the camera's mapping, shows its coverage on the floor plan and saves the per-camera metric selection. | FR1, FR6 |
| SF1.3 | Draws the aisles on the floor plan, names each one from the chain-wide list and selects the one camera that measures it. | Saves the aisles and shows them on the floor plan. | FR2, FR6 |
| SF1.4 | Selects a staff member's uniform in the live preview. | Stores the uniform color as color values only (no image) and shows staff and customers in different colors in the live preview, so the installer can check the result. | FR3, FR6 |
| SF1.5 | Enables or disables the serving metric for the store. | Saves the setting; when the metric is enabled, it shows that the store manager enters the shift times and the number of staff per shift each week (FR-38). | FR3, FR6 |
| SF1.6 | Saves the setup and starts the analysis. | Starts the analysis and shows that aggregated data is being sent to the central server. | FR4, FR6 |
| SF1.7 | For each store entrance, selects one camera that sees the entrance and draws a counting line with its inward direction. | Saves the counting lines; only these lines are used to count visitors. | FR1, FR2, FR6 |

*Note:* SF1.7 is performed before SF1.6; it is numbered SF1.7 so that the existing step IDs stay stable.

## Differences from the Project Proposal

The personas and the two happy paths are the same as in the revised Project Proposal. The Statement of Work details them as follows:

1. **Date-range selection** is added to both happy paths (HP1.1–HP1.2, HP2.2–HP2.3), because branch comparison and shift reports need a period.
2. **Steps outside the system** (the layout decision and the staff request) are listed as outcomes, because no functional requirement can be derived from them.
3. **Shared aisle names** are added as a precondition, because comparing the same aisle across stores requires the aisles to be named from a chain-wide list during setup (SF1.3).
4. **Aisles with the highest average dwell time** are added to HP1.4 and HP2.4, so that managers can review the product range of these aisles and see where extra staff are needed.
5. **Hidden shifts** (fewer than three staff members) are shown explicitly in HP2.3, as required by Objective 4. The number of staff per shift is entered each week by the store manager from the shift plan (FR-38), because the system does not re-identify people and cannot reliably count individual staff members.
6. **The hourly breakdown** in HP2.4 shows customer data only (visitor count); the share of unserved customers stays at shift level, so that it cannot point to a single staff member working alone during one hour.
7. **The store setup flow** (SF1) is added as a supporting flow for the setup tool, which the Proposal lists as a deliverable but does not describe step by step.
8. **Fig. 2 and Fig. 3** are redrawn because the numbered steps add a date-range selector, hidden shifts, the hourly visitor count and the aisle lists to the screens.

# Scope of Work (Deliverables)

The scope of work consists of the high-level functionalities required to achieve the happy paths of the user personas (HP1, HP2) and the store setup flow (SF1). Functionalities F1–F6 correspond to the high-level functional requirements FR1–FR6 of the revised Project Proposal and are delivered by the four product parts listed in the Introduction. Detailed functional requirements are grouped under these functionalities in the Functional Requirements section.

**Table 6.** High-level functionalities of ODAK

| ID | High-level functionality | Product part | Happy path steps |
| --- | --- | --- | --- |
| F1 | People detection, tracking and floor-plan mapping | In-store edge analysis module | HP1.4, SF1.2, SF1.7 |
| F2 | Visitor and aisle metrics | In-store edge analysis module | HP1.2, HP1.4, HP2.1, HP2.3, HP2.4, SF1.3, SF1.7 |
| F3 | Staff–customer separation and serving | In-store edge analysis module | HP2.3, HP2.4, SF1.4, SF1.5 |
| F4 | Privacy-preserving aggregation, central server and accounts | In-store edge analysis module, central server | HP1.1, HP2.1, HP2.3, SF1.6 |
| F5 | Reporting dashboard and PDF export | Web dashboard | HP1.1–HP1.5, HP2.1–HP2.5 |
| F6 | Store setup | Setup tool | SF1.1–SF1.7 |
| Extra | Mobile view of the dashboard | Web dashboard | Not part of the MVP happy paths |

**Privacy constraints.** The following constraints follow the Sprint 1 Technical Meeting decisions (17.10.2026) and apply to every functionality and every functional requirement:

- **PC-1:** No face recognition, re-identification or identity; track numbers are temporary and stay within each camera.
- **PC-2:** No video or image of a person is stored or leaves the edge computer; only aggregated numbers are sent.
- **PC-3:** No value is reported per person or per employee; staff-related values are shown per shift only, and where the serving metric is enabled the whole report of a shift with fewer than three staff members, or without an entered staff count, is hidden.
- **PC-4:** Customer-related values are aggregated per store, aisle, hour or shift.

## Functional Requirements

This section defines the functional requirements for the MVP happy paths (HP1, HP2) and the store setup flow (SF1). The requirements are grouped under the high-level functionalities F1–F6 (see Scope of Work). Each requirement has a unique and stable ID, so that later requirements, use cases and acceptance criteria can refer to it, and a source step from the happy paths. Every requirement must also satisfy the privacy constraints PC-1–PC-4.

### F1 — People detection, tracking and floor-plan mapping

**Table 7.** Functional requirements for F1 — People detection, tracking and floor-plan mapping

| ID | Requirement | Source |
| --- | --- | --- |
| FR-01 | The system shall read the stream of each configured camera on the store network and process the frames in memory only. | SF1.1, HP1.4 |
| FR-02 | The system shall detect people and estimate their body keypoints in each processed frame. | HP1.2, HP2.1 |
| FR-03 | The system shall track detected people within each camera using temporary track numbers, without face or appearance features. | HP1.2, HP2.1 |
| FR-04 | The system shall map each tracked person’s foot point onto the store floor plan using the camera’s saved mapping. | HP1.4, SF1.2 |
| FR-41 | The system shall periodically compare each camera’s view with its fixed reference points and, when they no longer match, mark the camera’s location-based metrics invalid until the camera is recalibrated. | SF1.2 |

### F2 — Visitor and aisle metrics

**Table 8.** Functional requirements for F2 — Visitor and aisle metrics

| ID | Requirement | Source |
| --- | --- | --- |
| FR-05 | The system shall count visitors as inward crossings of the counting lines by customers, per store and per hour. Each entrance is counted on exactly one line, other cameras do not count visitors, and re-entries are counted again, because people are not re-identified (PC-1). | HP2.1, HP2.4, SF1.7 |
| FR-06 | The system shall determine the busy hours of each store from its hourly visitor counts. | HP2.1 |
| FR-07 | The system shall measure the average customer dwell time per aisle. | HP1.2, HP1.4, HP2.4 |
| FR-08 | The system shall measure the stop rate per aisle. | HP1.2 |
| FR-09 | The system shall detect reach-to-product gestures from body keypoints and count them per aisle. | HP1.2 |
| FR-10 | The system shall compute the interest of each aisle as the mean of three scores (stop rate, reaches per aisle visit and average dwell time), each scaled to 0–100 with the reference ranges of the versioned metric definition “Aisle Interest v1” (see Aisle Interest v1 below the F2 table). | HP1.4 |
| FR-39 | When reach detection is disabled for the camera that measures an aisle (FR-40), the system shall show the aisle’s reach value as “not measured”, compute its interest as the mean of the two remaining scores (stop rate and dwell time) and label it “dwell-based” on the heatmap and in the PDF. Dwell-based values shall not be sorted or ranked together with three-input values. When reach detection is enabled and no reach is detected, the reach value is 0 and the three-input interest is used. | HP1.2, HP1.4 |

**Aisle Interest v1 (metric definition).** Aisle interest is computed per aisle for the selected period. Each input is scaled to a score from 0 to 100 with a min–max rule and chain-wide reference ranges, so that the same aisle can be compared across stores:

*score = 100 × (x − L) / (U − L)*, limited to 0–100, where L and U are the lower and upper reference values of the input.

**Table 9.** Inputs and reference ranges for Aisle Interest v1

| Input | Definition | Reference range (L–U) |
| --- | --- | --- |
| Stop rate | Share of aisle visits with at least one stop (FR-08) | TBD, shared across stores |
| Reaches per aisle visit | Number of reach-to-product gestures divided by the number of aisle visits (FR-09) | TBD, shared across stores |
| Average dwell time | Mean duration of the aisle visits, in seconds (FR-07) | TBD, shared across stores |

- **Interest value:** the mean of the three scores (FR-10).
- **Fallback:** when reach detection is disabled for the aisle’s camera (FR-40), interest is the mean of the two remaining scores and is labeled “dwell-based” (FR-39). A dwell-based value is not directly comparable with a three-input value and is not ranked together with it. A measured reach value of 0 is not a fallback case.
- **Reference ranges:** set once for all stores from the tuning set and frozen for version v1 before the held-out test set is evaluated (see Test conditions). Any later change creates a new version (v2).

### F3 — Staff–customer separation and serving

**Table 10.** Functional requirements for F3 — Staff–customer separation and serving

| ID | Requirement | Source |
| --- | --- | --- |
| FR-11 | The system shall classify each tracked person as staff or customer by comparing clothing color with the store’s saved uniform color values, and shall leave people whose role is uncertain out of the metrics. | SF1.4, HP2.3 |
| FR-12 | The system shall exclude staff from visitor counts and aisle metrics. | HP1.2, HP2.1 |
| FR-13 | Where the serving metric is enabled, the system shall detect a qualifying staff–customer interaction from the distance, duration and facing direction between a customer and a staff member, and shall count a customer visit as served once if at least one qualifying interaction is detected during that visit; additional interactions do not change its status. | HP2.3 |
| FR-14 | The system shall compute the share of unserved customers per shift only, as the number of eligible customer visits with no qualifying interaction divided by the number of eligible customer visits that start in that shift. When this count is zero, apply the zero-visit rule in the metric definitions. FR-15 and FR-18 govern disabled serving and hidden shifts. | HP2.3, HP2.4 |
| FR-15 | The system shall not compute or show serving values for a store where the serving metric is disabled. | SF1.5 |

### F4 — Privacy-preserving aggregation, central server and accounts

**Table 11.** Functional requirements for F4 — Aggregation, central server and accounts

| ID | Requirement | Source |
| --- | --- | --- |
| FR-16 | The system shall aggregate the measurements on the edge computer per store, aisle, hour and shift. The edge computer reads the shift times from the central server (FR-38) and computes serving values only for shifts whose times were entered before the shift started. | SF1.6 |
| FR-17 | The system shall send only aggregated numbers from the edge computer to the central server. | SF1.6 |
| FR-18 | Where the serving metric is enabled, the system shall hide the whole report of every shift with fewer than three staff members, or without an entered staff count, on the dashboard, in the server interface and in PDF exports; only the shift’s date, start and end time and the label “Hidden for privacy” remain visible. Store-level visitor counts and busy hours (FR-05, FR-06, FR-26) are customer values and are not hidden. For a store where the serving metric is disabled, no shift is hidden and its shift reports show customer values only. | HP2.3 |
| FR-19 | The system shall store the number of staff per shift as entered from the shift plan. | SF1.5 |
| FR-20 | The system shall require users to sign in before any data is shown. | HP preconditions (1) |
| FR-21 | The system shall show each account only the stores linked to it. | HP1.1, HP2.1 |
| FR-38 | The system shall let the store manager enter, for each week, the start and end times of the shifts and the number of staff in each shift. The edge computer reads the shift times from the central server; the number of staff stays on the server. | HP2 preconditions |
| FR-42 | The system shall keep numeric event logs (time, zone, duration, confidence) on the edge computer instead of video; a zone is an aisle or a store entrance. | SF1.6 |
| FR-43 | When the connection to the central server fails, the system shall keep the aggregates on the edge computer and send them when the connection returns. | SF1.6 |
| FR-44 | The system shall let an administrator create user accounts and link each account to its stores; in the MVP the team acts as administrator, and a user-management screen is out of scope. | HP preconditions (1) |

### F5 — Reporting dashboard and PDF export

**Table 12.** Functional requirements for F5 — Reporting dashboard and PDF export

| ID | Requirement | Source |
| --- | --- | --- |
| FR-22 | The system shall provide a Branch comparison screen with the user’s linked stores, an aisle selector based on the chain-wide aisle list and a date-range selector. | HP1.1 |
| FR-23 | The system shall show the stop rate, reaches per aisle visit and average dwell time of the selected aisle for each store side by side, sortable by each metric. Aisles whose reach value is “not measured” are listed last when sorting by reaches. | HP1.2, HP1.3 |
| FR-24 | The system shall highlight a selected store and offer to open its floor-plan heatmap. | HP1.3 |
| FR-25 | The system shall show a store’s floor-plan heatmap of aisle interest for the selected period, mark the selected aisle and list the aisles with the highest average dwell time. | HP1.4 |
| FR-26 | The system shall show a store overview with today’s visitor count, the busy hours and links to the reports. | HP2.1 |
| FR-27 | The system shall provide a Shift reports screen with a date-range selector that lists each shift with its visitor count, its share of unserved customers and the number of eligible customer visits the share is based on, and shows hidden shifts as “Hidden for privacy” (FR-18). | HP2.2, HP2.3 |
| FR-28 | For a shift that is not hidden, the system shall show its share of unserved customers with the number of eligible customer visits it is based on, its hourly visitor count and the aisles with the highest average dwell time during the shift. | HP2.4 |
| FR-29 | The system shall export the branch comparison, with the comparison table, the heatmap and the aisle list, as a PDF. | HP1.5 |
| FR-30 | The system shall export the report of a shift that is not hidden, with the shift summary, the hourly visitor count and the aisle list, as a PDF. | HP2.5 |

### F6 — Store setup

**Table 13.** Functional requirements for F6 — Store setup

| ID | Requirement | Source |
| --- | --- | --- |
| FR-31 | The setup tool shall list the selected store’s cameras with a live preview that is not recorded. | SF1.1 |
| FR-32 | The setup tool shall compute a camera’s floor-plan mapping from at least four matching reference points and show its coverage on the floor plan. | SF1.2 |
| FR-33 | The setup tool shall let the installer draw aisles on the floor plan, name each one from the chain-wide aisle list and select the one camera that measures it. | SF1.3 |
| FR-34 | The setup tool shall store the selected uniform as color values only and show staff and customers in different colors in the live preview. | SF1.4 |
| FR-35 | The setup tool shall let the installer enable or disable the serving metric for the store. | SF1.5 |
| FR-36 | The setup tool shall save the setup, start the analysis and show that aggregated data is being sent to the central server. | SF1.6 |
| FR-37 | The setup tool shall let the installer select, for each store entrance, exactly one camera and draw a counting line with an inward direction on it. | SF1.7 |
| FR-40 | The setup tool shall let the installer disable, per camera, the metrics that the camera cannot measure reliably. | SF1.2 |

# Schedule of Deliverables

S1–S3 cover project preparation. The team plans a working demonstration at the end of SE 4910 (S6) and final handover at the end of SE 4920 (S13). The S6 demo expectation and the seven-sprint SE 4920 schedule are planning assumptions pending documented advisor confirmation.

## Deliverables by sprint

**Table 14.** Deliverables by sprint

| Deliverable | S4 | S5 | S6 | S7 | S8 | S9 | S10 | S11 | S12 | S13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F1 · People detection, tracking and floor-plan mapping | D | D | I | D | D | I | I | V | V | R |
| F2 · Visitor and aisle metrics | D | D | I | D | D | D | I | V | V | R |
| F3 · Staff–customer separation and serving |  |  |  | D | D | D | I | V | V | R |
| F4 · Privacy-preserving aggregation, central server and accounts |  | D | I | D | D | I | V | V | V | R |
| F5 · Reporting dashboard and PDF export |  | D | I | D | D | I | I | V | V | R |
| F6 · Store setup | D | D | I | D | D | I | I | V | V | R |
| Test data and evaluation | D | D | V | D | D | I | V | V | V | R |
| Documentation and handover | D | D | I | D | D | D | D | V | V | R |
| Milestone |  |  | ◆ |  |  | ◆ |  | ◆ | ◆ | ◆ |

D = Develop / prepare. I = Integrate / demonstrate. V = Validate / fix / retest. R = Release / handover. ◆ marks a milestone at sprint close. Blank cells indicate no scheduled work.

## Sprint goals and deliverable increments

**Table 15.** Sprint goals and exit increments

| Sprint | Goal | Exit increment |
| --- | --- | --- |
| S4 | One-camera feasibility | Prepare written consent forms for project recording and evaluation. Obtain each participant’s signature before filming. Run the tracker on the reference laptop with a consented clip or rendered video of a single camera view. Record the input type, resolution and frame rate. Check that the entrance line, dwell aisle and a sample shelf reach are visible from the proposed angle. Record processing speed. |
| S5 | First end-to-end run | Complete the first mock-store recording session by S5 using the signed forms. If S4 used rendered footage, repeat the one-camera check on the recorded clip. Send aggregate entry counts and aisle dwell time from the edge to a basic dashboard. Use a single configured store with restricted access. |
| S6 | Working demonstration | Reserve the sprint for fixes, rehearsal and repeat runs. Use one live, recorded or simulated camera view. Show each inward crossing as one entry, including re-entry after an exit. Show dwell time for one visit with visible aisle entry and exit. Compare dashboard values with manual annotations or simulator ground truth. |
| S7 | Close demo gaps and prepare data | Carry unresolved demo defects into S7. Run the main mock-store recording session after verifying written consent for all participants. Label the clips, including shelf reaches and served and unserved customer visits, among them customers who pass close to staff without an interaction. Before any tuning, split the recordings into a tuning set and a held-out test set. Use only the tuning set to calibrate the uniform-color tolerance, select the serving distance, duration and facing-direction thresholds and set the Aisle Interest v1 reference ranges. |
| S8 | Extend reports and analysis | Count one qualifying interaction when the same staff–customer pair meets the selected distance and facing-direction thresholds for at least the selected duration. Count each continuous encounter once. A customer visit with at least one qualifying interaction is served (FR-13). Develop the remaining metric baselines and PDF export. Check store-scoped access and aggregate delivery for the configured store. |
| S9 | Integration checkpoint | Exercise the available setup and reporting flows together. Add a simulated second store to the dashboard comparison. Verify that a regional manager with access to both stores can compare them and that a manager assigned only to the first store can access only its data. Record unfinished steps and failing tests across F1–F6 for S10. |
| S10 | Integration buffer and evaluation readiness | Reserve S10 for unfinished mandatory flows, integration fixes and browser/setup checks. Exercise HP1, HP2 and SF1 and freeze parameters before held-out evaluation. By the end of S10, finish labeling evaluation clips and schedule usability sessions with participants from outside the team. |
| S11 | Formal acceptance evaluation | Evaluate the agreed NFRs, including accuracy, performance, usability, privacy and reliability; record minimum/target results and assign failures. |
| S12 | Acceptance closure and release candidate | Correct failures and rerun affected tests and regression; complete installation/user guides and the final report; rehearse deployment and demonstration. |
| S13 | Completed product and handover | Deliver the accepted release, final demonstration, source/configuration, permitted model artifacts, documentation, evaluation results and report. Required acceptance failures must be resolved, not silently waived. |

### Milestones

**Table 16.** Milestones and evidence

| Sprint | Milestone | Evidence at sprint close |
| --- | --- | --- |
| S6 | Working demo | Repeatable demo run, initial results and known limitations. |
| S9 | Integration checkpoint | Run log, remaining integration steps, owners and planned retests for S10. |
| S11 | Acceptance evaluation | Results for every agreed NFR and a tracked record of failures. |
| S12 | Release candidate | Evidence of required fixes and regression tests, plus reviewed guides. |
| S13 | Completed product | Agreed minimum acceptance criteria met and handover artifacts delivered. |

### Demo boundary and final acceptance

The S6 demo uses one camera view, one entrance and one aisle. Show entry count and dwell time on the dashboard using aggregate-only transfer and store-scoped access. Record the input source and which stages ran. Injected tracks bypass image detection, and injected aggregates exercise downstream reporting only.

Final acceptance covers F1–F6, HP1, HP2 and SF1, including comparison with a simulated second store. A second live pipeline and mobile dashboard views are stretch work, scheduled only if required flows pass and evaluation capacity permits. Privacy and authorization tests begin with the first relevant implementation and continue through release. Evaluate the agreed NFRs in S11 using the ODK-27 methods, report simulated runs separately, and reserve S12 for fixes and regression before S13 handover.

# Low Level Functionalities

The low-level functionalities are the use cases that enable the high-level functionalities F1–F6 (see Scope of Work) to work. Each high-level functionality is shown in a UML use case diagram; F4 is shown in two diagrams because it runs partly on the edge computer and partly on the central server. The system boundary of each diagram is the product part that delivers the functionality, so another part of ODAK (for example the central server) appears as an external actor. Customers and staff are not actors: they do not use ODAK and are only observed anonymously by the cameras. Each use case is traced to its functional requirements (FR-xx) and to the happy path or setup flow steps (HPx.y, SF1.y) in Table 17 at the end of this section.

## F1 — People detection, tracking and floor-plan mapping

Fig. 4. Use case diagram of F1 – People detection, tracking and floor-plan mapping.

## F2 — Visitor and aisle metrics

Fig. 5. Use case diagram of F2 – Visitor and aisle metrics.

## F3 — Staff–customer separation and serving

Fig. 6. Use case diagram of F3 – Staff–customer separation and serving.

## F4 — Privacy-preserving aggregation, central server and accounts

Fig. 7. Use case diagram of F4 on the edge computer – Aggregation and transfer. 

Fig. 8. Use case diagram of F4 on the central server – Server and accounts.

## F5 — Reporting dashboard and PDF export

Fig. 9. Use case diagram of F5 – Reporting dashboard and PDF export.

## F6 — Store setup

Fig. 10. Use case diagram of F6 – Store setup.

**Table 17.** Use cases of the low-level functionalities. A dash (–) in the Actor column means that the use case has no direct actor and is reached through the use case that includes it or that it extends. A use case that appears in two diagrams (UC-25) is listed once.

| ID | Use case | Actor | FR | Steps | Relation |
| --- | --- | --- | --- | --- | --- |
| **F1 — People detection, tracking and floor-plan mapping (Fig. 4)** |  |  |  |  |  |
| UC-01 | Process Camera Stream | Store Camera | FR-01 | SF1.1, HP1.4 | «include» UC-02, UC-03, UC-04 |
| UC-02 | Detect People and Body Keypoints | – | FR-02 | HP1.2, HP2.1 | Included by UC-01 |
| UC-03 | Track People Within a Camera | – | FR-03 | HP1.2, HP2.1 | Included by UC-01 |
| UC-04 | Map Position onto Floor Plan | – | FR-04 | HP1.4, SF1.2 | Included by UC-01 |
| UC-05 | Check Camera Calibration | Store Camera | FR-41 | SF1.2 | – |
| UC-06 | Invalidate Camera Location Metrics | – | FR-41 | SF1.2 | «extend» UC-05 \[reference points no longer match\] |
| **F2 — Visitor and aisle metrics (Fig. 5)** |  |  |  |  |  |
| UC-07 | Count Visitors at Counting Lines | – | FR-05 | HP2.1, HP2.4, SF1.7 | Included by UC-08 |
| UC-08 | Determine Busy Hours | Store Camera | FR-06 | HP2.1 | «include» UC-07 |
| UC-09 | Measure Aisle Dwell Time | – | FR-07 | HP1.2, HP1.4, HP2.4 | Included by UC-12 |
| UC-10 | Measure Aisle Stop Rate | – | FR-08 | HP1.2 | Included by UC-12 |
| UC-11 | Detect Reach-to-Product Gestures | Store Camera | FR-09, FR-10 | HP1.2, HP1.4 | «extend» UC-12 \[reach available: reach detection enabled for the aisle’s camera\] |
| UC-12 | Compute Aisle Interest | Store Camera | FR-10 | HP1.4 | «include» UC-09, UC-10; extended by UC-11 \[reach available\] or UC-13 \[reach unavailable\] |
| UC-13 | Compute Dwell-Based Interest | – | FR-39 | HP1.2, HP1.4 | «extend» UC-12 \[reach unavailable: reach detection disabled for the aisle’s camera\] |
| **F3 — Staff–customer separation and serving (Fig. 6)** |  |  |  |  |  |
| UC-14 | Classify Staff and Customers | – | FR-11 | SF1.4, HP2.3 | Included by UC-15, UC-16 |
| UC-15 | Exclude Staff from Customer Metrics | Store Camera | FR-12 | HP1.2, HP2.1 | «include» UC-14 |
| UC-16 | Detect Serving | – | FR-13, FR-15 | HP2.3 | «include» UC-14; precondition: serving metric enabled |
| UC-17 | Compute Unserved Share per Shift | Store Camera | FR-14, FR-15 | HP2.3, HP2.4 | «include» UC-16; precondition: serving metric enabled |
| **F4 — Privacy-preserving aggregation, central server and accounts (Fig. 7, Fig. 8)** |  |  |  |  |  |
| UC-18 | Aggregate Measurements | Store Camera | FR-16 | SF1.6 | Included by UC-19 |
| UC-19 | Send Aggregates to Central Server | Central Server | FR-17 | SF1.6 | «include» UC-18 |
| UC-20 | Buffer Aggregates While Offline | – | FR-43 | SF1.6 | «extend» UC-19 \[connection fails\] |
| UC-21 | Keep Numeric Event Log | Store Camera | FR-42 | SF1.6 | – |
| UC-22 | Receive Aggregates | Edge Analysis Module | FR-17 | SF1.6 | – |
| UC-23 | Sign In | Manager | FR-20 | HP precondition (1); enables HP1.1 and HP2.1 | – |
| UC-24 | Access Linked Store Data | Manager | FR-21 | HP1.1, HP2.1 | «include» UC-25 |
| UC-25 | Hide Small-Shift Reports | – | FR-18 | HP2.3 | Included by UC-24, UC-32 |
| UC-26 | Enter Weekly Shift Plan | Store Manager | FR-38, FR-19 | SF1.5, HP2.3 | – |
| UC-27 | Manage Accounts and Store Links | Administrator | FR-44 | HP precondition (1); enables HP1.1 and HP2.1 | – |
| **F5 — Reporting dashboard and PDF export (Fig. 9)** |  |  |  |  |  |
| UC-28 | View Branch Comparison | Regional Operations Manager | FR-22, FR-23 | HP1.1, HP1.2, HP1.3 | – |
| UC-29 | Open Store Heatmap | – | FR-24, FR-25 | HP1.3, HP1.4 | «extend» UC-28 |
| UC-30 | Export Comparison as PDF | – | FR-29 | HP1.5 | «extend» UC-28 |
| UC-31 | View Store Overview | Store Manager | FR-26 | HP2.1 | – |
| UC-32 | View Shift Reports | Store Manager | FR-27 | HP2.2, HP2.3 | «include» UC-25 |
| UC-33 | View Shift Details | – | FR-28 | HP2.4 | «extend» UC-32 \[shift not hidden\] |
| UC-34 | Export Shift Report as PDF | – | FR-30 | HP2.5 | «extend» UC-33 |
| **F6 — Store setup (Fig. 10)** |  |  |  |  |  |
| UC-35 | Open Store Setup | Installer | FR-31 | SF1.1 | – |
| UC-36 | View Live Camera Preview | Store Camera | FR-31 | SF1.1, SF1.4 | Included by UC-37, UC-41 |
| UC-37 | Calibrate Camera to Floor Plan | Installer | FR-32 | SF1.2 | «include» UC-36 |
| UC-38 | Disable Unreliable Camera Metrics | – | FR-40 | SF1.2 | «extend» UC-37 |
| UC-39 | Define Aisles | Installer | FR-33 | SF1.3 | – |
| UC-40 | Draw Entrance Counting Lines | Installer | FR-37 | SF1.7 | – |
| UC-41 | Calibrate Uniform Color | Installer | FR-34 | SF1.4 | «include» UC-36 |
| UC-42 | Configure Serving Metric | Installer | FR-35, FR-15 | SF1.5 | – |
| UC-43 | Save Setup and Start Analysis | Installer, Central Server | FR-36 | SF1.6 | – |

*Note:* The mobile view of the dashboard is an extra feature outside the MVP happy paths, so no use cases are defined for it.

# Use-case Point Complexity

Table 18 lists the technical complexity factors of the Statement of Work template, the ones we consider important for ODAK, and the parts of this document that realize each of them. According to the template, the reviewers decide whether the project has these factors.

**Table 18.** Use-case point complexity factors

| Factor | Description | Considered | Justification | Realized by |
| --- | --- | --- | --- | --- |
| T1 | Distributed system (Advanced architectural decisions) | Yes | An edge module in every store and a central server; only aggregated data flows between them | F4, FR-16, FR-17, NFR-16, NFR-19 |
| T2 | Response time/performance objectives | Yes | Video must be processed in real time on laptop-class hardware (Objective 5) | O5, NFR-01, NFR-02, NFR-03 |
| T3 | End-user efficiency | Yes | Managers reach a placement or staffing decision in a few steps (happy paths, PDF export) | HP1, HP2, FR-22–FR-30, NFR-20 |
| T4 | Internal processing complexity | Yes | Detection, pose estimation, tracking, floor-plan mapping, role separation, event detection and privacy filtering | F1–F3, FR-02–FR-14, FR-18 |
| T5 | Code reusability | Yes | Modular, configuration-driven components run for every camera and store and can be reused in other camera analytics | SF1, FR-31–FR-36 |
| T6 | Easy to install | Yes | No new cameras or cabling; the dashboard opens in a browser; the edge computer is configured once with the setup tool | F6, SF1, NFR-21, NFR-22 |
| T7 | Easy to use | Yes | The dashboard is designed for non-technical managers | O6, NFR-20 |
| T8 | Portability to other platforms | Yes | The dashboard runs in common desktop browsers on any operating system, with a mobile view as an extra; the edge module runs on ordinary laptops | NFR-22, NFR-23 |
| T9 | System maintenance (Deployment) | Yes | Edge modules are deployed to many stores; calibration checks and model updates are needed | Table 1 (camera moved), NFR-21, Technology Stack \> Maintenance of the edge computer |
| T10 | Concurrent/parallel processing | Yes | Several camera streams are processed in parallel; stores send aggregates to the server asynchronously | FR-01, FR-17, NFR-01, NFR-19 |
| T11 | Security features | Yes | Privacy by design, aggregate-only interface, account–store access control, small-group hiding and automated privacy tests | PC-1–PC-4, FR-18, FR-20, FR-21, NFR-14–NFR-18, NFR-24 |
| T12 | Access for third parties | No | The running system uses no third-party APIs | Introduction (scope limits) |
| T13 | End-user training | No | The dashboard needs no special user training | NFR-20 |

### Consistency with the Project Proposal

The factors, the Yes/No values and the justifications are the same as in Table II of the revised Project Proposal; eleven factors are considered, so the minimum of two factors is met. The Statement of Work adds only the last column, which links each factor to the functionalities, requirements and acceptance criteria defined in this document.

# Applicable standards

ODAK processes camera images of customers and staff, so its main constraints come from the Turkish personal data protection legislation. In addition, the system uses two technical protocol standards. Table 19 lists the regulations and standards that ODAK follows, the body that issued each of them and the part of ODAK it applies to.

**Table 19.** Applicable regulations and standards

| Regulation or standard | Issuing body | Applies to in ODAK | Source |
| --- | --- | --- | --- |
| Law No. 6698 on the Protection of Personal Data (KVKK), Official Gazette 07.04.2016, No. 29677 | Grand National Assembly of Türkiye; supervised by the Personal Data Protection Authority (KVKK) | Camera images of customers and staff are personal data. ODAK processes them only in memory on the edge computer and sends only aggregated numbers, in line with the principles of Article 4 (limited and proportionate processing) and the data-security obligations of Article 12. The aggregates are designed so that they cannot be linked to an identified or identifiable person, the definition of anonymization in Article 3. Realized by PC-1–PC-4, FR-01, FR-17, NFR-14, NFR-16. | \[39\] |
| Public announcement on the use of security cameras in workplaces, 08.06.2026 | Personal Data Protection Authority (KVKK) | Workplace cameras must not be used to monitor employees' performance or productivity. ODAK reports serving only per shift, hides shifts with fewer than three staff members and lets the serving metric be disabled per store. Realized by FR-14, FR-15, FR-18, NFR-15. | \[38\] |
| Communiqué on the Procedures and Principles for Fulfilling the Obligation to Inform, Official Gazette 10.03.2018, No. 30356 | Personal Data Protection Authority (KVKK) | Implements Article 10 of Law No. 6698: people whose data is processed must be informed. The retail chain, as the operator of the cameras, informs customers and staff that the camera images are analyzed for anonymous statistics; this is outside the software. In the project, the people recorded in the mock store are informed and give written consent. | \[40\] |
| Regulation on the Deletion, Destruction or Anonymization of Personal Data, Official Gazette 28.10.2017, No. 30224 | Personal Data Protection Authority (KVKK) | No video or image is stored (NFR-14). The event logs on the edge computer are deleted automatically after 7 days (NFR-24), well within the maximum periodic destruction interval of six months in Article 11. | \[41\] |
| Real Time Streaming Protocol (RTSP), RFC 2326; version 2.0 in RFC 7826 | Internet Engineering Task Force (IETF) | The edge module reads the streams of the store's existing security cameras on the store network, for example over RTSP. Realized by FR-01; Technology Stack \> Special Requirements (Cameras). | \[33\], \[34\] |
| Transport Layer Security (TLS) 1.3, RFC 8446, and HTTP Semantics, RFC 9110 (HTTPS) | Internet Engineering Task Force (IETF) | The edge computer sends aggregated numbers to the central server only over an encrypted HTTPS connection, and an unencrypted connection is refused. Realized by NFR-18; Technology Stack \> Edge to server. | \[35\], \[42\] |

This section is the team's reading of the legislation and not legal advice.

# Acceptance Criteria

This section defines the non-functional (quality) requirements that the high-level functionalities F1–F6 must satisfy for the happy paths (HP1, HP2) and the store setup flow (SF1), and states how each of them is measured. Every requirement has a unique and stable ID, a source in the happy paths, a minimum threshold and a target threshold. The minimum shows that the requirement is met and the target shows full success. Every requirement must also satisfy the privacy constraints PC-1–PC-4. None of the thresholds has been measured yet: they are the targets that the implementation will be tested against, and the results will be reported in the Post-Implementation Report of SE 4920.

**Approval status.** Thresholds without † come from Objectives O1–O6 of the accepted Project Proposal. Thresholds and definitions marked † are project targets proposed by the team; they do not come from a published standard and are not final until the team approves them. The following items are proposed for approval in the Sprint 3 Technical Meeting:

- all thresholds marked †, including the initial values of the stop definition (0.4 m radius for at least 2 s), the busy-hour definition, the aisle-visit definition and the serving definitions (customer visit, eligible customer visit, qualifying interaction, served and unserved);
- the event-log fields, their purpose and the seven-day retention of NFR-24;
- the usability test with at least five non-technical participants from outside the team (NFR-20);
- the target camera view of the test recordings, which also fixes the test conditions of NFR-10.

## Metric definitions

- **Visitor (entry):** one entry of a customer into the store, counted when a customer's track crosses the entrance counting line of a designated entrance camera in the inward direction. The metric counts entries, not unique people: a customer who leaves and comes back is counted twice, because the system does not re-identify anyone (PC-1). Each store entrance has exactly one counting line on one designated camera, so an entrance seen by several cameras is counted only once; the other cameras do not count visitors. The labeled ground truth is the number of inward crossings of the entrance by customers. The installer selects the entrance camera and draws the counting line with its inward direction in setup step SF1.7 (FR-37), and FR-05 counts the inward crossings.
- **Busy hours:** the three opening hours of a day with the highest customer visitor count; ties go to the earlier hour.†
- **Aisle visit:** one stay of a customer in an aisle area. It starts when the customer's floor position enters the area and ends when it leaves; a return to the same aisle starts a new aisle visit. A track loss or an exit shorter than the visit-gap tolerance, a tuned constant, does not end the visit. Each aisle is measured by the one camera selected for it in setup step SF1.3 (FR-33). Stop rate, reaches per aisle visit and average dwell time all use the aisle visit as their unit, so no customer has to be recognized again (PC-1).†
- **Aisle dwell time:** the time a customer's floor position stays inside an aisle area during one aisle visit.
- **Stop:** a customer stays within a circle of 0.4 m radius on the floor plan for at least 2 s while inside an aisle area.† These are initial values: the radius and duration are tuned on the tuning set and frozen before the test set is evaluated (see Test conditions), and labeled stops follow the annotation guide.
- **Stop rate:** aisle visits with at least one stop, divided by all aisle visits to that aisle.
- **Customer visit:** one continuous customer track on one camera, with track pieces joined by position and time only. Customer visits are not linked across cameras or to an entry, so the serving metric counts visits, not unique customers (PC-1); a customer who moves between cameras produces one visit per camera.†
- **Eligible customer visit:** a customer visit with a decided customer role (FR-11) that is observed for at least the minimum observation time, a tuned constant (see Test conditions). Other visits are left out of the serving metric.†
- **Qualifying interaction:** the same staff–customer pair stays within the serving distance and facing-direction thresholds for at least the minimum duration; each continuous encounter counts once.†
- **Served and unserved:** an eligible customer visit is served once if at least one qualifying interaction is detected during it; further interactions or further staff members do not change its status. Otherwise it is unserved.†
- **Share of unserved customers:** the unserved eligible customer visits divided by all eligible customer visits that start in the shift.† For a visible shift with serving enabled and a valid shift plan, zero eligible visits gives an undefined share. The dashboard and PDF display “No eligible visits (n=0)”. The API returns a null share and an eligible visit count of 0. Hidden shifts follow FR-18.
- **Relative error:** the sum of the absolute differences between measured and labeled values over all test items, divided by the sum of the labeled values. Summing first keeps short recordings with few people from dominating the result.

## Test conditions

Accuracy requirements are measured on labeled mock-store recordings, which are recorded with written consent and labeled in CVAT following the annotation guide. Before any tuning, the recordings are split into a tuning set and a held-out test set. All constants of the system, such as the stop radius and duration, the serving distance, duration and facing thresholds, the minimum observation time, the visit-gap tolerance, the uniform-color tolerance, the reach-detection thresholds and the reference ranges of Aisle Interest v1, are tuned on the tuning set only. They are then frozen and recorded with a version number before the test set is evaluated. If a constant is changed after the test set has been used, the change and the new result are reported as such. Recordings are evaluated at the frame rate reached in NFR-01, not at their full recording frame rate, so that the result represents the real operating condition. Dashboard requirements are measured on simulated aggregates for 18 stores and four weeks, matching Persona 1, over the local network. The target camera view of the test recordings is to be fixed by a team decision. The datasets and their terms of use are listed on the [Datasets](https://hasat.atlassian.net/wiki/spaces/O/pages/22806532/Datasets) page (ODK-16). The thresholds apply only to the held-out mock-store test set; results on public datasets, such as RetailAction for NFR-10, are reported for information only.

## Proposed thresholds of the objectives for approval

**Table 20.** Thresholds of Objectives O1–O6 proposed for approval (thresholds marked † await team approval)

| Objective | Metric | Minimum | Target | Requirement |
| --- | --- | --- | --- | --- |
| O1 | Visitor count error | ≤ 15% | ≤ 10% | NFR-06 |
| O1 | Busy-hour overlap with the labeled three hours | ≥ 2 of 3† | 3 of 3† | NFR-07 |
| O1 | Aisle dwell time error | ≤ 25% | ≤ 15% | NFR-08 |
| O1 | Stop rate absolute error | ≤ 15 percentage points† | ≤ 10 percentage points† | NFR-09 |
| O2 | Reach-to-product F1 score | ≥ 0.50 | ≥ 0.70 | NFR-10 |
| O3 | Staff–customer role accuracy under normal store lighting | ≥ 85% | ≥ 90% | NFR-11 |
| O3 | Serving F1 score | ≥ 0.60 | ≥ 0.75 | NFR-12 |
| O4 | Automated privacy tests passed | 100% | 100% | NFR-14, NFR-15, NFR-16, NFR-17 |
| O5 | Frames per second for one camera stream on a team laptop | ≥ 5 | ≥ 10 | NFR-01 |
| O6 | Happy paths completed without errors, with branch comparison | Simulated second store | Second store fed by the real pipeline | NFR-20 |

## Non-functional requirements

Fig. 11 shows which product part satisfies the requirements of each high-level functionality and which kind of test verifies them.

Fig. 11. Requirement diagram showing the product parts and verification methods. [Open the source diagram and criteria.](https://hasat.atlassian.net/wiki/spaces/O/pages/21495810/Acceptance+Criteria)

### F1 — People detection, tracking and floor-plan mapping

**Table 21.** Non-functional requirements for F1 — People detection, tracking and floor-plan mapping

| ID | Requirement | Category | Source | Metric | Minimum | Target | Measurement method and test data |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-01 | The system shall process one camera stream end to end, from video decoding to aggregation, on a team laptop in real time. | Performance | O5, FR-01–FR-04, SF1.6 | Median frames per second over a run of at least 10 minutes, at both crowd levels | ≥ 5 FPS | ≥ 10 FPS | Recorded mock-store video is served as a camera stream to the reference machine of the Technology Stack page (Intel Core i7-11800H, RTX 3050 Laptop GPU, 16 GB RAM), with 1–3 people and with at least 8 people in view. The first 30 frames are discarded. The maximum number of cameras per laptop is also measured and reported, without a threshold. |
| NFR-13 | The system shall map a person's foot point onto the floor plan with a location error small enough to place the person in the correct aisle and to apply the serving distance rule. | Accuracy | FR-04, SF1.2, HP1.4 | End-to-end floor-position error: mean distance between a person's estimated foot point and the marked floor position where the person stands. The calibration error at surveyed points is reported separately. | ≤ 0.75 m† | ≤ 0.5 m† | End-to-end, where the threshold applies: a person stands for at least 3 s on each of at least ten marked floor positions per camera,† spread over the camera's coverage including its edges, and the median foot point estimated by the system over that time is compared with the mark. Calibration, reported without a threshold: at least five surveyed reference points per camera that were not used to compute the mapping are projected with the camera's mapping and compared with their taped positions on the mock-store floor. Reporting both shows whether an error comes from the mapping or from the foot-point estimate. |
| NFR-17 | The system shall run without any face recognition, re-identification or appearance model, and shall not output track numbers. | Privacy | O4, FR-03, PC-1, HP1.2, HP2.1 | Automated tests passed | 100% | 100% | Automated tests inspect the selected tracker configuration, confirm that re-identification is off and that no appearance or face model is loaded during a run, and check that no output or aggregate contains a track number. The test applies to whichever tracker is finally selected. |
| NFR-23 | The system shall run the edge analysis module on ordinary laptops. | Portability | O5, Proposal Portability, SF1.6 | Laptops completing a 10-minute NFR-01 run without a crash | Reference machine | Reference machine and one CPU-only team laptop | The NFR-01 run is repeated on each laptop, and its hardware and operating system are recorded. |

### F2 — Visitor and aisle metrics

**Table 22.** Non-functional requirements for F2 — Visitor and aisle metrics

| ID | Requirement | Category | Source | Metric | Minimum | Target | Measurement method and test data |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-06 | The system shall count customer entries per store and hour with a limited error. | Accuracy | O1, FR-05, FR-37, HP2.1, HP2.4, SF1.7 | Relative error of hourly entry counts, summed over the designated entrance cameras of the store | ≤ 15% | ≤ 10% | Compared with labeled inward crossings of the entrance by customers, on recordings from the designated entrance camera containing at least 50 labeled entries.† The recordings include customers who leave and enter again, each re-entry being labeled as a new entry, and people who pass the entrance without entering. At least one recording shows the same entrance from two cameras, to check that it is counted only once. |
| NFR-07 | The system shall identify the busy hours of a store from its hourly visitor counts. | Accuracy | O1, FR-06, HP2.1 | Hours shared by the measured and the labeled three busy hours | ≥ 2 of 3† | 3 of 3† | Three simulated days, each built from one test recording per opening hour (at least eight hours) with a known number of visitors; the threshold applies to every day. |
| NFR-08 | The system shall measure the average customer dwell time per aisle with a limited error. | Accuracy | O1, FR-07, HP1.2, HP2.4 | Relative error of average dwell time per aisle and recording | ≤ 25% | ≤ 15% | Compared with labeled aisle entry and exit times on the same test recordings as NFR-06. |
| NFR-09 | The system shall measure the stop rate per aisle with a limited error. | Accuracy | O1, FR-08, HP1.2 | Mean absolute difference from the labeled stop rate, per aisle and recording | ≤ 15 percentage points† | ≤ 10 percentage points† | Aisle and recording pairs with at least 10 aisle visits.† Percentage points are used because a relative error is unstable for small rates. |
| NFR-10 | The system shall detect reach-to-product gestures from body keypoints with a useful accuracy. | Accuracy | O2, FR-09, HP1.2 | F1 score of reach events, with one-to-one matching: a detection matches a label in the same aisle if their times differ by at most 1 s† | ≥ 0.50 | ≥ 0.70 | Each label is matched to at most one detection and each detection to at most one label; pairs with the smallest time difference are matched first. Matched pairs are true positives. Unmatched detections, including a second detection of a reach that is already matched, are false positives, and unmatched labels are false negatives. Precision, recall and F1 are reported. The reference time of a reach is defined in the annotation guide. Test recordings from the target camera view contain at least 50 labeled reach events;† the test conditions are fixed only after the team decides the target camera view. Results on RetailAction are reported for information only, because it is a top-view dataset. |

### F3 — Staff–customer separation and serving

**Table 23.** Non-functional requirements for F3 — Staff–customer separation and serving

| ID | Requirement | Category | Source | Metric | Minimum | Target | Measurement method and test data |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-11 | The system shall separate staff from customers by uniform color and leave only a limited share of people with an uncertain role. | Accuracy | O3, FR-11, SF1.4, HP2.3, HP2.4 | Role accuracy of people with a decided role under normal store lighting; share of people left uncertain | ≥ 85%; ≤ 10% uncertain† | ≥ 90%; ≤ 5% uncertain† | Labeled roles on test recordings with at least 50 people, including both roles.† Reporting the uncertain share prevents accuracy from being raised by leaving people out. The uncertain share is kept below the entry-count error allowed by NFR-06, because people with an uncertain role are left out of the visitor count (FR-11). |
| NFR-12 | Where the serving metric is enabled, the system shall decide whether a customer was served with a useful accuracy. | Accuracy | O3, FR-13, FR-14, HP2.3, HP2.4 | F1 score of the served class per labeled customer visit, with precision and recall reported | ≥ 0.60 | ≥ 0.75 | The unit of observation is one labeled customer visit in a test recording. The ground truth is "served" if the labelers marked an interaction between that customer and a staff member, following the definition in the annotation guide; it does not use the system's distance rule. The prediction is "served" if the system marks any track matched to that customer as served; tracks are matched to labeled customers by box overlap during evaluation only. The test recordings contain at least 30 served and at least 30 unserved customer visits,† and the unserved ones include customers who pass close to staff without an interaction, so that false positives are measured. Visits that the system leaves out as not eligible are excluded from the F1 score and their share is reported, so that accuracy cannot be raised by leaving visits out. The share of unserved customers computed by the system for each test recording is also reported next to the labeled share, without a threshold. A visible shift with serving enabled, a valid shift plan and zero eligible visits is checked on the dashboard, in the PDF and in the API against the zero-visit rule in Metric definitions. |

### F4 — Privacy-preserving aggregation, central server and accounts

**Table 24.** Non-functional requirements for F4 — Aggregation, central server and accounts

| ID | Requirement | Category | Source | Metric | Minimum | Target | Measurement method and test data |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-04 | The system shall respond to a sign-in request quickly. | Performance | FR-20, HP preconditions | 95th percentile of the response time | ≤ 2 s† | ≤ 1 s† | 30 automated sign-in requests over the local network. |
| NFR-05 | The system shall show new aggregated data on the dashboard soon after it is measured. | Performance | FR-16, FR-17, FR-26, HP2.1 | Time from a measured entry to its appearance in today's visitor count | ≤ 60 min† | ≤ 15 min† | Timestamped test entries are followed from the edge module to the store overview. The edge module sends the running aggregates of the current hour at an interval shorter than the tested threshold, instead of waiting for the hour to end.† |
| NFR-14 | The system shall not store any video, image or face crop of a person. | Privacy | O4, FR-01, FR-31, FR-34, PC-2, SF1.1, SF1.4 | Automated tests passed | 100% | 100% | An automated test runs a 10-minute analysis and a full setup run. During the run, an operating-system file-activity monitor (for example Process Monitor on Windows or inotify on Linux) records every file that the edge module and the setup tool, including their child processes, create or write, in any folder, including temporary and cache folders. Every such file is checked for image or video content, by its content as well as its extension, even if it is deleted before the run ends. A comparison of the file system before and after the run is kept as a second check. The test confirms that the live preview is not saved and that the uniform is stored as color values only. |
| NFR-15 | The system shall show staff-related values only per shift, hide the whole report of every shift with fewer than three staff members or without an entered staff count (FR-18), and show no serving values for a store where the serving metric is disabled, on every route by which these values can be reached. | Privacy | O4, FR-14, FR-15, FR-18, FR-27, FR-28, FR-30, FR-38, PC-3, HP2.3, HP2.4, HP2.5, SF1.5 | Automated tests passed | 100% | 100% | The hiding scope follows FR-18: for a hidden shift, only its date, its start and end time and the label “Hidden for privacy” remain visible. All checks below are made on the screen, in the PDF and in the API response. Test shifts with 2 and 3 staff members check the minimum group-size rule, and a test shift without an entered staff count checks that it is hidden by default. For every hidden shift, the screen and the API response are checked to contain no other value of the shift, and no PDF of the shift report can be exported (FR-27, FR-30). Overlapping reports are also checked, so that the served or unserved customer counts and shares of a hidden shift cannot be derived from another report, from an hourly breakdown or from the difference between two date ranges. Store-level visitor counts and busy hours are customer values (PC-4); they stay visible and are outside this check. Hourly and per-aisle views, including the hourly breakdown of a shift, are checked to contain no staff-related value, such as a share of unserved customers per hour or per aisle (FR-14, PC-3). A test store with the serving metric disabled is checked to show no serving value at all, and its aggregates are checked to contain no serving fields (FR-15); its shift reports are not hidden and show customer values only (FR-18). |
| NFR-16 | The system shall send only aggregated numbers from the edge computer to the central server. | Privacy | O4, FR-17, PC-2, SF1.6 | Automated tests passed | 100% | 100% | Every outgoing request in a test run is captured and validated against the aggregate data format, which allows only store, aisle, hour and shift keys with numeric values. The only other outgoing request reads the shift times from the central server (FR-16) and carries no measurement data. |
| NFR-18 | The system shall show data only to signed-in users, only for the stores linked to their account, and shall encrypt the connection between the edge computer and the server. | Security | FR-20, FR-21, FR-44, Proposal Security, HP1.1, HP2.1, SF1.6 | Automated tests passed | 100% | 100% | Automated tests call every protected endpoint without a session and expect 401. The only public endpoints are sign-in and the static files of the sign-in page; they are listed in the API documentation and excluded from this check.† For a store that is not linked to the account, every endpoint returns 403 with no store data in the response body, and a store ID that does not exist also returns 403, so that the response does not reveal whether a store exists.† The tests also confirm that an unencrypted connection from the edge computer is refused. |
| NFR-19 | The system shall keep aggregates on the edge computer during a connection failure and send them when the connection returns. | Reliability | FR-43, Proposal Reliability, SF1.6, HP2.1 | Lost and duplicated aggregates after the connection returns, for a given outage length | 0 for a 1-hour outage† | 0 for a 24-hour outage† | The network is cut during a test run, and the aggregates on the server are compared with those of the same run without an outage. |
| NFR-24 | The system shall keep event logs only on the edge computer, limited to customer events with the allowed fields, and shall delete them automatically after 7 days.† | Privacy | FR-42, Risk table, PC-2, PC-3, SF1.6 | Automated tests passed | 100% | 100% | Purpose: the logs let an installer find the cause of wrong numbers after installation, because no video is kept (risk table). They are event-level, one line per customer event (entry, aisle entry and exit, stop, reach), with only the fields of FR-42: time to the second, zone (aisle or entrance), duration and detection confidence.† They contain no track numbers, no floor coordinates finer than the zone, no images and no staff or serving events, so no line describes what a staff member did (PC-3). They are not shown on the dashboard and never leave the edge computer (PC-2). Automated tests validate every log line against this field list, confirm that no log entry appears in outgoing requests, and shift the clock to confirm deletion after 7 days. A log line can still be linked to a customer by someone who watched the store at that time; this residual risk is accepted because the logs stay local, are short-lived and contain no images. |

### F5 — Reporting dashboard and PDF export

**Table 25.** Non-functional requirements for F5 — Reporting dashboard and PDF export

| ID | Requirement | Category | Source | Metric | Minimum | Target | Measurement method and test data |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-02 | The system shall show the comparison, heatmap, overview and shift screens quickly for a four-week period. | Performance | FR-22–FR-28, HP1.1–HP1.4, HP2.1–HP2.4 | 95th percentile of the time until the screen is complete | ≤ 3 s† | ≤ 1 s† | 30 automated browser loads per screen on the simulated data. |
| NFR-03 | The system shall generate a PDF report quickly. | Performance | FR-29, FR-30, HP1.5, HP2.5 | 95th percentile of the generation time | ≤ 10 s† | ≤ 5 s† | 30 automated exports per report type on the simulated data. |
| NFR-20 | The system shall let non-technical users complete the happy paths without special training. | Usability | O6, HP1.1–HP1.5, HP2.1–HP2.5 | Participants completing both happy paths without help or errors | All participants, with a simulated second store | All participants, with a second store fed by the real pipeline | At least five non-technical participants from outside the team,† given only a written task card and observed against the numbered steps. |
| NFR-22 | The system shall work in common desktop browsers. | Portability | O6, Proposal Portability, HP1.1–HP1.5, HP2.1–HP2.5 | Happy-path screens displayed and usable | 100% | 100% | Automated browser tests in the current versions of Chrome, Edge and Firefox, at 1366×768 and 1920×1080.† |

### F6 — Store setup

**Table 26.** Non-functional requirements for F6 — Store setup

| ID | Requirement | Category | Source | Metric | Minimum | Target | Measurement method and test data |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-21 | The setup tool shall let an installer set up a camera in a limited time. | Usability | FR-31–FR-37, FR-40, SF1.1–SF1.7 | Median time to complete SF1.1–SF1.7 for one camera that also sees a store entrance | ≤ 30 min† | ≤ 15 min† | Three timed setups in the mock store by a person following the installation guide, each including the counting line of one entrance (SF1.7) and the per-camera metric selection (FR-40). |

## Coverage of the happy paths

**Table 27.** Non-functional requirements per step

| Step | Requirements |
| --- | --- |
| HP preconditions | NFR-04, NFR-15, NFR-18 |
| HP1.1 | NFR-02, NFR-18, NFR-20, NFR-22 |
| HP1.2 | NFR-02, NFR-08, NFR-09, NFR-10, NFR-17, NFR-20, NFR-22 |
| HP1.3 | NFR-02, NFR-20, NFR-22 |
| HP1.4 | NFR-02, NFR-13, NFR-20, NFR-22 |
| HP1.5 | NFR-03, NFR-20, NFR-22 |
| HP2.1 | NFR-02, NFR-05, NFR-06, NFR-07, NFR-17, NFR-18, NFR-19, NFR-20, NFR-22 |
| HP2.2 | NFR-02, NFR-20, NFR-22 |
| HP2.3 | NFR-02, NFR-11, NFR-12, NFR-15, NFR-20, NFR-22 |
| HP2.4 | NFR-02, NFR-06, NFR-08, NFR-11, NFR-12, NFR-15, NFR-20, NFR-22 |
| HP2.5 | NFR-03, NFR-15, NFR-20, NFR-22 |
| SF1.1 | NFR-14, NFR-21 |
| SF1.2 | NFR-13, NFR-21 |
| SF1.3 | NFR-21 |
| SF1.4 | NFR-11, NFR-14, NFR-21 |
| SF1.5 | NFR-15, NFR-21 |
| SF1.6 | NFR-01, NFR-16, NFR-18, NFR-19, NFR-21, NFR-23, NFR-24 |
| SF1.7 | NFR-06, NFR-21 |

*Note.* SF1.7 is performed before SF1.6; it keeps its number so that the existing step IDs stay stable (Statement of Work \> Store Setup Flow). The HP preconditions include the weekly entry of shift times and staff counts (FR-38), which NFR-15 tests.

# Special Requirements

The minimum edge configuration depends on the Sprint 4 benchmark. The reference machine below is the basis for NFR-01 and NFR-23. Its performance on the complete pipeline has yet to be measured. The proposed software and hardware choices are documented in the [Technology Stack](https://hasat.atlassian.net/wiki/spaces/O/pages/21528577/Technology+Stack).

**Table 28.** Provisional operating and development requirements

| Item | Requirement | Based on |
| --- | --- | --- |
| Edge computer | At least one laptop-class computer per store. The number of cameras one computer can process is measured in NFR-01; a store with more cameras needs another computer. Reference machine: Intel Core i7-11800H (8 cores), NVIDIA RTX 3050 Laptop GPU with 4 GB of memory, 16 GB of RAM. It is a reference and not a verified minimum | O5, NFR-01, NFR-23; Sprint 4 measurement |
| GPU | Required only if a CPU-only laptop cannot meet the minimum of O5 after technical optimization | Template rule on Acceptance Criteria; NFR-23 |
| Cameras | Existing security cameras whose video stream can be read on the store network, for example over RTSP, with a lower-resolution stream preferred. The models take 640×640 input | OpenCV, RTMO, YOLO26-pose |
| Operating system and runtime | Windows on the reference machine, other systems to be confirmed; Python, OpenCV and ONNX Runtime | Edge module |
| Network | Local network access to the cameras; outbound HTTPS only, to send aggregated numbers and to read the shift times (FR-16); aggregates are kept on the edge computer when the connection fails | FR-17, FR-43, NFR-16, NFR-18, NFR-19 |
| Central server | A self-hosted machine with PostgreSQL; no cloud service is used | Recommended server configuration (Technology Stack) |
| End users | A current version of Chrome, Edge or Firefox on a desktop screen of at least 1366×768, with nothing else installed on their computers | NFR-22 |
| IDE | No specific IDE is required | Development environment |

# Economic effects

**Doing things faster, with fewer resources or more efficiently.** ODAK turns security cameras that stores already own into a measurement tool, so a chain gets in-store behavior data without new cameras, sensors or staff tags, and without manual store visits or manual counting. Decisions on aisle and product placement and on shift staffing can be based on measured visitors, busy hours, aisle interest and the share of unserved customers instead of on sales figures and experience alone. Staffing matters economically: a study of 41 stores of a retail chain estimated that removing understaffing at peak hours would significantly increase sales and profitability \[2\]. ODAK reports in which stores and shifts customers were left unserved, together with the busy hours and aisles of those shifts, which is the information such staffing decisions need.

**Additional revenue streams.** For a retail chain, better placement and staffing may increase sales, for example when an aisle layout that attracts more interest in one store is applied in the others (HP1). ODAK does not measure sales, and this effect has not been tested in the project. How ODAK itself would be sold (its business model) is outside the scope of the course project and has not been decided.

**Employment opportunities and job displacement.** ODAK does not replace store staff: it measures store operations and does not perform any task that staff do. By showing busy hours and shifts with many unserved customers, it helps store managers justify extra staff at peak hours (HP2). It also creates installation work: each store needs an installer who sets up the cameras, the floor plan, the aisles and the uniform color with the setup tool (SF1).

**Economic sustainability.** The running system uses only open-source software under permissive licences and no paid cloud service or third-party API, so there are no recurring software or service fees (Technology Stack \> Table 19). Per store, the hardware cost is at least one laptop-class edge computer, because the existing cameras and network are reused; how many camera streams one computer can process is measured in Sprint 4 (NFR-01). The recurring costs are maintenance work: software and model updates, and setting up a camera again when it is moved or a uniform changes (Technology Stack \> Maintenance of the edge computer). A sold product could add a model licence cost: models trained with the Ultralytics framework fall under AGPL-3.0 unless an Enterprise licence is bought, which is why the Technology Stack recommends Apache-2.0 models (Technology Stack \> Section 7.4).

**Energy consumption and environmental impact.** ODAK is designed to use little energy: video is processed on at least one laptop-class computer per store instead of being streamed to a data center, no video is stored (NFR-14), and only small batches of aggregated numbers are sent to the central server (NFR-16). No measurement has been made yet. The power draw of the edge computer will be recorded during the end-to-end speed runs of NFR-01 in Sprint 4 and reported together with the speed results.

# Manufacturability, Productivity and Sustainability

**Installation.** Each store reuses readable camera streams and an off-the-shelf edge computer. The installation work is mapping each camera to the floor plan, defining aisles, calibrating uniform color and assigning one counting line per entrance (SF1.1–SF1.7). NFR-21 measures setup time per camera. A change in camera position invalidates location-based metrics until recalibration (FR-41).

**Capacity.** Each edge computer must sustain the full pipeline at the minimum frame rate under both crowd conditions in NFR-01. The number of cameras one computer can serve remains to be measured. Occlusion and lower sampling rates can fragment tracks \[43\]. On the server side, NFR-02 evaluates the dashboard on simulated aggregates for 18 stores and four weeks. Larger workloads require separate evidence.

**Maintenance and deployment.** The store needs a local camera network and a route for sending aggregates to the self-hosted server. Versioned software and models allow the team to repeat accuracy and privacy checks after an update. Uniform changes require recalibration. If the store loses connectivity, pending aggregates stay on the edge for retry (FR-43, NFR-19). The handling of research recordings and pretrained weights is described in the [Datasets](https://hasat.atlassian.net/wiki/spaces/O/pages/22806532/Datasets) and [Technology Stack](https://hasat.atlassian.net/wiki/spaces/O/pages/21528577/Technology+Stack) reports. Before commercial deployment the team must check the selected model, weights, training data and consent terms together. The code licence alone does not settle all four \[44\], \[45\], \[46\]. Energy measurement is covered under Economic Effects.

# Ethical, Health and Safety Issues

**Consent and use of personal information.** ODAK processes camera images of people in two settings. In the project, the team records a mock store at school; the team members who appear in these recordings are informed about the purpose and give written consent before recording (Table 1). The recordings are labeled with a self-hosted annotation tool, so they stay on the team's computers (Technology Stack \> Table 4). Public datasets are used only within their licence and usage terms, which are recorded on the [Datasets page](https://hasat.atlassian.net/wiki/spaces/O/pages/22806532/Datasets) (ODK-16). In a real store, the retail chain operates the cameras and is responsible for informing customers and staff that the camera images are analyzed for anonymous statistics (see Applicable standards). ODAK supports this by design: no face recognition or identity (PC-1), no stored or transmitted video or image of a person (PC-2), and only aggregated numbers (PC-3, PC-4).

**Use of AI-generated results.** ODAK's figures are estimates produced by machine-learning models and rules, not exact counts. Their accuracy is measured on labeled test recordings against the thresholds of the Acceptance Criteria (NFR-06 to NFR-13), and the results will be reported. Decisions are made by managers, who use the reports together with their own sales data and experience; ODAK makes no automatic decision about staff or customers.

**Two privacy limits stated openly.**

1. *Group attribution.* Hiding shifts with fewer than three staff members prevents a value from describing a single employee, but it does not prevent a per-shift value from being attributed to the group that worked that shift. The store manager writes the shift plan and knows who worked each shift. ODAK limits this by reporting staff-related values only per shift (FR-14), by testing that the serving values of a hidden shift cannot be derived from overlapping reports (NFR-15) and by letting a store disable the serving metric (FR-15).
2. *Purpose limitation.* ODAK uses security cameras for an additional purpose, store analytics. The KVKK guidance requires a specific purpose for workplace cameras and states that monitoring employees' performance or productivity is not a legitimate purpose \[38\]. ODAK's design keeps the purpose at store level (placement and staffing per shift), but naming the legal basis for this purpose and informing people is the responsibility of the retail chain as the operator of the cameras.

**Health issues.** ODAK has no screen, light, sound or other output in the store and does not interact with customers or staff, so it has no physiological effect on them. A possible psychological effect is that staff feel watched. This is the reason for the privacy design: no individual performance values, per-shift values only, hidden small shifts and an optional serving metric (PC-3, FR-14, FR-15, FR-18).

**Safety issues.** ODAK is not a security or safety system and does not replace the store's security recording: it only reads the camera streams on the store network and does not change how the cameras record. It does not detect theft, accidents or emergencies, and no safety decision depends on it.

# Social, Legal and Political Effects

**Social effects.** For customers, ODAK can lead to better-staffed peak hours and aisle layouts that match their interest, without identifying them or storing their images. For staff, workplace camera analytics can raise concerns about surveillance. ODAK addresses this by measuring store operations instead of employees, as described in the Ethical issues above, and supports SDG Target 8.8 on labour rights in this way (see Alignment with the UN Sustainable Development Goals).

**Legal effects.** The main legal framework is the Turkish personal data protection legislation listed under Applicable standards: Law No. 6698 \[39\], the KVKK guidance on workplace cameras \[38\], the obligation to inform \[40\] and the rules on deletion and anonymization \[41\]. ODAK is designed to stay within these rules, but the retail chain remains the data controller and must meet its own obligations, such as informing people and defining the purpose. Software and data licences also have legal effects. The open-source software of the running system is under permissive licences. Some datasets used during the course do not allow commercial use without further permission: MERL Shopping may be used only for research and education, and RetailAction needs a licence from Standard once revenue exceeds USD 10,000; before any sale, they must be replaced or licensed ([Datasets page](https://hasat.atlassian.net/wiki/spaces/O/pages/22806532/Datasets)). Models trained with the Ultralytics framework fall under AGPL-3.0, which allows commercial use but requires the source code of the whole product to be released under the same licence unless an Enterprise licence is bought (Technology Stack \> Section 7.4). No model that allows only non-commercial use is selected (Technology Stack \> Table 7). This section is the team's reading of the legislation and not legal advice.

**Political effects.** No political effect has been identified. ODAK targets retail chains in Türkiye only, does not process data about political opinions or any other special category of personal data, and does not depend on any government system.

# References

\[1\] Ministry of Trade of the Republic of Türkiye, “Türkiye'de e-ticaret hacmi 2025'te 4,6 trilyon liraya ulaştı,” May 12, 2026. \[Online\]. Available: <https://ticaret.gov.tr/haberler/turkiyede-e-ticaret-hacmi-2025te-4-6-trilyon-liraya-ulasti> (accessed Oct. 18, 2026).

\[2\] V. Mani, S. Kesavan, and J. M. Swaminathan, “Estimating the impact of understaffing on sales and profitability in retail stores,” *Prod. Oper. Manag.*, vol. 24, no. 2, pp. 201–218, 2015, doi: 10.1111/poms.12237.

\[3\] D. Mazzini, A. Raimondi, B. Abbate, D. Fischetti, and D. Woollard, “RetailAction: Dataset for multi-view spatio-temporal localization of human-object interactions in retail,” in *Proc. IEEE/CVF Int. Conf. Comput. Vis. Workshops (ICCVW)*, 2025, pp. 2400–2408.

\[4\] D. Maji, S. Nagori, M. Mathew, and D. Poddar, “YOLO-Pose: Enhancing YOLO for multi person pose estimation using object keypoint similarity loss,” in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW)*, New Orleans, LA, USA, Jun. 2022, pp. 2636–2645, doi: 10.1109/CVPRW56347.2022.00297.

\[5\] Y. Zhang *et al.*, “ByteTrack: Multi-object tracking by associating every detection box,” in *Computer Vision – ECCV 2022* (Lecture Notes in Computer Science, vol. 13682), Tel Aviv, Israel, Oct. 2022, pp. 1–21, doi: 10.1007/978-3-031-20047-2\_1.

\[6\] Z. Duan, M. O. Tezcan, H. Nakamura, P. Ishwar, and J. Konrad, “RAPiD: Rotation-aware people detection in overhead fisheye images,” in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW)*, Seattle, WA, USA (virtual), Jun. 2020, pp. 2700–2709, doi: 10.1109/CVPRW50498.2020.00326.

\[7\] M. O. Tezcan, Z. Duan, M. Cokbas, P. Ishwar, and J. Konrad, “WEPDTOF: A dataset and benchmark algorithms for in-the-wild people detection and tracking from overhead fisheye cameras,” in *Proc. IEEE/CVF Winter Conf. Appl. Comput. Vis. (WACV)*, Waikoloa, HI, USA, Jan. 2022, pp. 1381–1390, doi: 10.1109/WACV51458.2022.00145.

\[8\] J. Yu, T. Scheck, R. Seidel, Y. Adya, D. Nandi, and G. Hirtz, “Human pose estimation in monocular omnidirectional top-view images,” in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW)*, Vancouver, BC, Canada, Jun. 2023, pp. 6411–6420, doi: 10.1109/CVPRW59228.2023.00682.

\[9\] L. Yang, L. Li, X. Xin, Y. Sun, Q. Song, and W. Wang, “Large-scale person detection and localization using overhead fisheye cameras,” in *Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV)*, Paris, France, Oct. 2023, pp. 19904–19914, doi: 10.1109/ICCV51070.2023.01827.

\[10\] M. Shili, S. Jayasingh, and S. Hammedi, “Advanced customer behavior tracking and heatmap analysis with YOLOv5 and DeepSORT in retail environment,” *Electronics*, vol. 13, no. 23, Art. no. 4730, Nov. 2024, doi: 10.3390/electronics13234730.

\[11\] B. Singh, T. K. Marks, M. Jones, O. Tuzel, and M. Shao, “A multi-stream bi-directional recurrent neural network for fine-grained action detection,” in *Proc. IEEE Conf. Comput. Vis. Pattern Recognit. (CVPR)*, Las Vegas, NV, USA, Jun. 2016, pp. 1961–1970, doi: 10.1109/CVPR.2016.216.

\[12\] M. Paolanti, R. Pietrini, A. Mancini, E. Frontoni, and P. Zingaretti, “Deep understanding of shopper behaviours and interactions using RGB-D vision,” *Mach. Vis. Appl.*, vol. 31, no. 7–8, Art. no. 66, Sep. 2020, doi: 10.1007/s00138-020-01118-w.

\[13\] R. Schrijvers, S. Puttemans, T. Callemein, and T. Goedemé, “Real-time embedded person detection and tracking for shopping behaviour analysis,” in *Proc. 20th Int. Conf. Advanced Concepts for Intelligent Vision Systems (ACIVS)*, Auckland, New Zealand, Feb. 2020, (Lecture Notes in Computer Science, vol. 12002). Cham, Switzerland: Springer, 2020, pp. 541–553, doi: 10.1007/978-3-030-40605-9\_46.

\[14\] S. K. Hui, Y. Huang, J. Suher, and J. J. Inman, “Deconstructing the 'first moment of truth': Understanding unplanned consideration and purchase conversion using in-store video tracking,” *J. Mark. Res.*, vol. 50, no. 4, pp. 445–462, Aug. 2013, doi: 10.1509/jmr.12.0065.

\[15\] M. Cristani *et al.*, “Social interaction discovery by statistical analysis of F-formations,” in *Proc. British Mach. Vis. Conf. (BMVC)*, Dundee, U.K., Aug.–Sep. 2011, pp. 23.1–23.12, doi: 10.5244/C.25.23.

\[16\] F. Setti, C. Russell, C. Bassetti, and M. Cristani, “F-formation detection: Individuating free-standing conversational groups in images,” *PLoS ONE*, vol. 10, no. 5, Art. no. e0123783, May 2015, doi: 10.1371/journal.pone.0123783.

\[17\] E. Ricci, J. Varadarajan, R. Subramanian, S. Rota Bulò, N. Ahuja, and O. Lanz, “Uncovering interactions and interactors: Joint estimation of head, body orientation and F-formations from surveillance videos,” in *Proc. IEEE Int. Conf. Comput. Vis. (ICCV)*, Santiago, Chile, Dec. 2015, pp. 4660–4668, doi: 10.1109/ICCV.2015.529.

\[18\] E. T. Hall, *The Hidden Dimension*. Garden City, NY, USA: Anchor Books, 1969, ch. 10, pp. 113–129. (Originally published by Doubleday, 1966.)

\[19\] K. Heier, “System and method of customer interaction monitoring,” U.S. Patent 10 438 157 B2, Oct. 8, 2019. \[Online\]. Available: <https://patents.google.com/patent/US10438157B2/en> (accessed Oct. 27, 2026).

\[20\] J. Wang, B. Amos, A. Das, P. Pillai, N. Sadeh, and M. Satyanarayanan, “Enabling live video analytics with a scalable and privacy-aware framework,” *ACM Trans. Multimedia Comput. Commun. Appl.*, vol. 14, no. 3s, pp. 1–24, Jun. 2018, doi: 10.1145/3209659. (Extended version of *Proc. ACM MMSys*, 2017, pp. 38–49, doi: 10.1145/3083187.3083192.)

\[21\] G. Ananthanarayanan *et al.*, “Real-time video analytics: The killer app for edge computing,” *Computer*, vol. 50, no. 10, pp. 58–67, Oct. 2017. \[Online\]. Available: <https://ieeexplore.ieee.org/document/8057318> (accessed Oct. 27, 2026).

\[22\] L. Sweeney, “k-anonymity: A model for protecting privacy,” *Int. J. Uncertain. Fuzziness Knowl.-Based Syst.*, vol. 10, no. 5, pp. 557–570, 2002, doi: 10.1142/S0218488502001648.

\[23\] V-Count, “What is staff exclusion in people counting and how it works.” \[Online\]. Available: <https://v-count.com/what-is-staff-exclusion-in-people-counting-and-how-it-works> (accessed Oct. 27, 2026).

\[24\] Xovis, “Staff exclusion.” \[Online\]. Available: <https://www.xovis.com/technology/sensor/ai-extensions/staff-exclusion> (accessed Nov. 15, 2026).

\[25\] FootfallCam, “Staff exclusion.” \[Online\]. Available: <https://www.footfallcam.com/Resources/Technologies/StaffExclusion> (accessed Nov. 15, 2026).

\[26\] FootfallCam, “Frequently asked questions.” \[Online\]. Available: <https://www.footfallcam.com/Home/FAQ> (accessed Nov. 15, 2026).

\[27\] RetailNext, “Aurora sensor.” \[Online\]. Available: <https://retailnext.net/platform/aurora-sensor> (accessed Nov. 15, 2026).

\[28\] REM Vision Lab, “About.” \[Online\]. Available: <https://remvisionlab.com/about/> (accessed Nov. 15, 2026).

\[29\] REM Vision Lab, “eyeQ Nova.” \[Online\]. Available: <https://remvisionlab.com/portfolio-item/eyeq-nova/> (accessed Nov. 15, 2026).

\[30\] O. Derza, “Automatic initialization of customer assistance based on computer vision analysis,” U.S. Patent 11 763 366 B1, Sep. 19, 2023. \[Online\]. Available: <https://patents.google.com/patent/US11763366B1/en> (accessed Oct. 27, 2026).

\[31\] R. Johnsen and R. Laganière, “System and method for assessing customer service times,” U.S. Patent 12 051 076 B2, Jul. 30, 2024. \[Online\]. Available: <https://patents.google.com/patent/US12051076B2/en> (accessed Oct. 27, 2026).

\[32\] K. Schwaber and J. Sutherland, “The Scrum Guide, November 2020.” \[Online\]. Available: <https://scrumguides.org/scrum-guide.html> (accessed Nov. 15, 2026).

\[33\] H. Schulzrinne, A. Rao, and R. Lanphier, “Real Time Streaming Protocol (RTSP),” IETF, RFC 2326, Apr. 1998. \[Online\]. Available: <https://www.rfc-editor.org/rfc/rfc2326> (accessed Nov. 13, 2026).

\[34\] H. Schulzrinne, A. Rao, R. Lanphier, M. Westerlund, and M. Stiemerling, Ed., “Real-Time Streaming Protocol Version 2.0,” IETF, RFC 7826, Dec. 2016. \[Online\]. Available: <https://www.rfc-editor.org/rfc/rfc7826> (accessed Nov. 13, 2026).

\[35\] E. Rescorla, “The Transport Layer Security (TLS) Protocol Version 1.3,” IETF, RFC 8446, Aug. 2018. \[Online\]. Available: <https://www.rfc-editor.org/rfc/rfc8446> (accessed Nov. 13, 2026).

\[36\] United Nations, Department of Economic and Social Affairs, “Goal 8: Promote sustained, inclusive and sustainable economic growth, full and productive employment and decent work for all.” \[Online\]. Available: <https://sdgs.un.org/goals/goal8> (accessed Oct. 27, 2026).

\[37\] United Nations, Department of Economic and Social Affairs, “Goal 9: Build resilient infrastructure, promote inclusive and sustainable industrialization and foster innovation.” \[Online\]. Available: <https://sdgs.un.org/goals/goal9> (accessed Oct. 27, 2026).

\[38\] Kişisel Verileri Koruma Kurumu, “İş yerlerinde güvenlik kamerası sistemi kullanımında dikkat edilecek hususlara dair kamuoyu duyurusu,” Jun. 8, 2026. \[Online\]. Available: <https://www.kvkk.gov.tr/Icerik/8770/is-yerlerinde-guvenlik-kamerasi-sistemi-kullaniminda-dikkat-edilecek-hususlara-dair-kamuoyu-duyurusu> (accessed Oct. 18, 2026).

\[39\] Grand National Assembly of Türkiye, “Kişisel Verilerin Korunması Kanunu,” Law No. 6698, *Resmî Gazete*, no. 29677, Apr. 7, 2016. \[Online\]. Available: <https://www.mevzuat.gov.tr/mevzuatmetin/1.5.6698.pdf> (accessed Nov. 13, 2026).

\[40\] Kişisel Verileri Koruma Kurumu, “Aydınlatma Yükümlülüğünün Yerine Getirilmesinde Uyulacak Usul ve Esaslar Hakkında Tebliğ,” *Resmî Gazete*, no. 30356, Mar. 10, 2018. \[Online\]. Available: <https://www.resmigazete.gov.tr/eskiler/2018/03/20180310-5.htm> (accessed Nov. 13, 2026).

\[41\] Kişisel Verileri Koruma Kurumu, “Kişisel Verilerin Silinmesi, Yok Edilmesi veya Anonim Hale Getirilmesi Hakkında Yönetmelik,” *Resmî Gazete*, no. 30224, Oct. 28, 2017. \[Online\]. Available: <https://www.resmigazete.gov.tr/eskiler/2017/10/20171028-10.htm> (accessed Nov. 13, 2026).

\[42\] R. Fielding, M. Nottingham, and J. Reschke, Eds., “HTTP Semantics,” IETF, RFC 9110, Jun. 2022. \[Online\]. Available: <https://www.rfc-editor.org/rfc/rfc9110> (accessed Nov. 13, 2026).

\[43\] J. Cao, J. Pang, X. Weng, R. Khirodkar, and K. Kitani, “Observation-centric SORT: Rethinking SORT for robust multi-object tracking,” in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR)*, Vancouver, BC, Canada, Jun. 2023, pp. 9686–9696, doi: 10.1109/CVPR52729.2023.00934.

\[44\] Ultralytics, “Licensing.” \[Online\]. Available: <https://www.ultralytics.com/license> (accessed Nov. 10, 2026).

\[45\] T. Jiang, “rtmlib.” \[Online\]. Available: <https://github.com/Tau-J/rtmlib> (accessed Nov. 10, 2026).

\[46\] OpenMMLab, “MMPose LICENSE.” \[Online\]. Available: <https://github.com/open-mmlab/mmpose/blob/main/LICENSE> (accessed Nov. 10, 2026).
