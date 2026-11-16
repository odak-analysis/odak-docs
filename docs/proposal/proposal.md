# Proposal

# Project Proposal

## ODAK: Observe, Detect, Analyze, Know

| Student ID | Student Name |
| --- | --- |
| 22070006053 | Batıkan Akdeniz |
| 22070006007 | Yasir Özer |
| 22070006084 | Başar Özkaşlı |
| 22070006036 | Zeynep Yıldız |

**Advisor:** Prof. Dr. Mehmet Süleyman Ünlütürk

**Type of project:** development.

**Keywords:** computer vision, retail analytics, privacy by design, edge computing, pose estimation, KVKK

## Introduction

This project lies in the field of computer-vision-based retail analytics. Online stores collect data on customer behavior by design: every product view, search and abandoned basket is logged. Physical stores, in contrast, mainly rely on their point-of-sale (POS) systems, which record only completed purchases. A physical store therefore cannot see which aisles attract attention without turning into sales, at which hours it is crowded, or how many customers leave without being helped by staff. Most chain stores already operate security cameras, but these cameras are used only for recording and later review; the information they could provide about customer behavior remains unused.

This blind spot matters because physical stores still carry most of the trade in Türkiye: in 2025, e-commerce accounted for only about 19.5% of total trade \[1\]. Without in-store behavior data, decisions such as aisle and product placement and shift staffing rely on sales figures and managers' experience. Staffing in particular has a measurable cost: a study of 41 stores of a large retail chain found that all of them were systematically understaffed during peak hours, and estimated that eliminating this understaffing would significantly increase sales and profitability \[2\].

Computer vision research has made the building blocks of in-store analytics widely available. Single-stage models such as YOLO-Pose detect people and estimate their body keypoints in one pass \[3\], and trackers such as ByteTrack keep people's tracks through short occlusions \[4\]. Recent studies combine these components to build customer heatmaps in stores \[5\], and new benchmarks recorded in shops, such as MMPTRACK for multi-camera people tracking \[6\] and RetailAction for take, put and touch actions at shelves \[7\], show that the field is active.

Commercial systems already sell people counting, dwell time and heatmaps to physical stores. Some estimate age and gender from customers' faces, as reported for the Turkish start-up Udentify \[8\]. Others avoid faces but rely on dedicated sensors: V-Count, for example, excludes staff from its visitor counts by asking employees to wear infrared shoulder tags \[9\]. Patents go further: a system assigned to Walgreen Co. detects customers who linger or pace in an aisle and alerts staff, and also describes using facial movements to recognize frustrated customers \[10\].

At the same time, regulation has tightened. In Türkiye, the Personal Data Protection Board (KVKK) stated in 2026 that processing biometric data such as face recognition for attendance tracking is, in most cases, disproportionate even with the employee's explicit consent \[11\], and that workplace cameras should not be used to monitor employees' performance or productivity, avoiding face-focused recording \[12\]. In the European Union, the AI Act prohibits AI systems that infer the emotions of people in the workplace \[13\].

Finally, detecting whether people interact is a research topic of its own: work on F-formations detects conversational groups from people's positions and head orientations \[14\], and proxemics describes the distances people keep in social encounters \[15\].

These studies and products leave four gaps. First, face-free commercial solutions depend on dedicated sensors and staff tags \[9\], which adds hardware cost, while camera-based services have been reported to estimate age and gender from faces \[8\]; anonymous analytics on the cameras a store already owns remains uncommon. Second, staff are either removed from visitor counts as noise \[9\] or receive individual alerts triggered partly by facial cues \[10\]; to our knowledge, no solution reports how many customers were left unserved, aggregated per shift and without identifying anyone. Third, after the 2026 KVKK decisions \[11\], \[12\], privacy can no longer be an add-on: the reporting itself must make per-employee performance monitoring impossible by design. Fourth, shelf interactions such as reaching for a product are studied on research benchmarks \[7\], but to our knowledge they are rarely turned into store-level aisle interest reports for managers. Marketing research supports this use: an in-store video tracking study recorded shoppers' product consideration at the shelf and found that purchase conversion is associated with behaviors such as the distance to the shelf and the number of displays viewed \[20\].

ODAK fills these gaps as follows. (1) It reuses the store's existing security cameras: an in-store edge computer analyzes the streams in memory, no video is stored or sent out, and only aggregated numbers reach a central server. (2) It measures customer service anonymously: staff are recognized by their uniform color, and a rule based on the distance, duration and facing direction between a customer and a staff member decides whether the customer was served; the exact rule will be specified in the Statement of Work, and the metric can be enabled per store. (3) Privacy is built into the reports: there is no face recognition, track numbers are temporary and stay within each camera, and shift reports are hidden when fewer than three staff members worked. (4) Reach-to-product gestures are detected from body keypoints and combined with visitor counts, dwell time and stop rate into aisle interest heatmaps on the store's floor plan. The team will design the serving rule, the reach detection, the mapping of camera views onto the floor plan, the privacy-preserving aggregation and the dashboard, and will deliver a working prototype evaluated on labeled recordings (see Expected Outcomes).

The major risks we foresee and how we plan to deal with them are listed in Table I.

**Table I.** Major risks and mitigation

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Reach-to-product gestures are hard to detect from high ceiling cameras (shelves hide hands, top-down view) | Aisle interest is less precise | Test on overhead datasets; at installation, check which metrics each camera can measure reliably and disable the others; fall back to dwell-based interest |
| People's tracks break into pieces after occlusions | Visitor counts and dwell times are distorted | Tracker tuned for occlusion; metrics that tolerate broken tracks; join track pieces by position and time only, without appearance features |
| Staff and customers are confused (lighting, customers wearing similar colors) | Wrong serving and visitor figures | Per-store uniform color calibration; people whose role is uncertain are left out of the metrics; accuracy is measured and reported |
| No open dataset contains staff–customer interactions, and labeling takes time | Serving detection cannot be trained or evaluated | Record a mock store at school with the team's written consent; label with a free annotation tool that interpolates between frames (CVAT); also test on real-store footage from RetailAction \[7\] |
| A laptop cannot process the video in real time | Live demo and multi-camera use are limited | Lower-resolution camera stream, frame skipping and small models; if still too slow, evaluate on recorded video and report the measured speed |
| Video, face crops or identities leave the store by mistake | The privacy promise and KVKK compliance break | No face recognition or identity by design; only aggregates leave the edge computer; automated tests check that no video or face crop is stored or sent and that small shifts are hidden |
| The analysis pipeline, server and dashboard do not fit together | The end-to-end flow fails late in the project | Fix the aggregate data format early and build the full flow for one store first |
| In a real store, wrong numbers cannot be checked against stored video | Errors are hard to find after installation | Numeric event logs (time, zone, duration, confidence) instead of video; live preview without recording at installation; diverse test videos before deployment |
| A camera is moved after installation | Heatmaps and distances become wrong without notice | Periodic check against fixed reference points in the scene; location-based metrics of that camera are marked invalid until it is recalibrated |

ODAK contributes to two UN Sustainable Development Goals. Under SDG 8, Decent Work and Economic Growth \[16\], it supports Target 8.2, higher productivity through technological upgrading and innovation, by turning cameras that stores already own into data for placement and staffing decisions. It also supports Target 8.8, protecting labor rights and promoting safe and secure working environments, because it measures store operations without monitoring individual employees, in line with the KVKK guidance on workplace cameras \[12\]. Under SDG 9, Industry, Innovation and Infrastructure \[17\], it supports Target 9.4, upgrading infrastructure with increased resource-use efficiency, by reusing installed cameras instead of adding new sensors.

## Aim and Objectives

**Aim:** To give physical retail chains in Türkiye the kind of customer insight that online stores already have (which aisles attract interest, when stores are busy and how many customers are left unserved) by turning their existing security cameras into anonymous, aggregated reports that support placement, branch and staffing decisions, without identifying customers or monitoring individual employees.

**Objectives.** Each objective is achieved when it meets a minimum threshold; a higher target level shows full success. The numbers below are initial examples, measured on our labeled test recordings, and may be refined during the project.

1. Count visitors and measure busy hours, aisle dwell time and stop rate without identifying anyone (e.g. visitor count error ≤ 15% minimum, ≤ 10% target; dwell time error ≤ 25% / ≤ 15%).
2. Detect reach-to-product gestures from body keypoints (e.g. F1 score ≥ 0.50 / ≥ 0.70).
3. Separate staff from customers by uniform color and detect whether customers are served, as an optional per-store metric (e.g. role accuracy ≥ 85% / ≥ 90% under normal store lighting; serving F1 score ≥ 0.60 / ≥ 0.75).
4. Ensure privacy by design: automated tests show that no video or face crop is stored or sent and that shift reports with fewer than three staff members are hidden (all tests must pass).
5. Run the analysis on an edge computer: at least one camera stream at ≥ 5 / ≥ 10 frames per second on a team laptop.
6. Provide a web dashboard for desktop browsers (a mobile view is an extra feature) with floor-plan heatmaps and per-shift reports, on which both personas complete their happy paths without errors, including branch comparison with a second, simulated store (minimum); the second store is fed by the real analysis pipeline from a rearranged mock store (target).

## User Personas of the Product

### Persona 1 — Selin Kaya, Regional Operations Manager (primary persona)

- **Occupation:** Regional operations manager of a home-electronics chain with 18 stores in the Aegean region.
- **Demographics:** 52, female, based in İzmir; uses a laptop at the office and during store visits.
- **Background:** Has worked in retail for 25 years and was a store manager before. She visits each store once a month and decides aisle layouts together with the category managers.
- **Challenges:** She sees only sales (POS) figures and cannot explain why one branch sells better than another; a store visit shows a single day. The company's legal department rejected camera solutions that recognize faces because of KVKK.
- **Needs:** Compare branches with the same metrics, find aisles that attract interest but do not sell, and spot shifts with many unserved customers, all without legal risk.

### Persona 2 — Murat Demir, Store Manager

- **Occupation:** Manager of one of the chain's stores in an İzmir shopping mall.
- **Demographics:** 33, male; manages 9 staff members in two shifts; works on the desktop computer in the store's back office.
- **Background:** He prepares the weekly shift plan and decides where campaign displays are placed.
- **Challenges:** On weekends the store is crowded and some customers leave without help; he cannot show the region that extra staff are needed at peak hours, and he has little time for analysis.
- **Needs:** See busy hours and the share of unserved customers per shift on the back-office computer, see which displays attract attention, and use this data to justify extra staff.

## Happy Paths of the User Personas

The happy paths below cover the MVP functions. Both users work in a desktop web browser and have already signed in; each account sees only the stores linked to it.

**Selin rolls out the best-performing aisle layout (Fig. 1).**

1. In *Branch comparison*, Selin selects the TV & Audio aisle and sees its stop rate, reaches and dwell time in all her stores side by side.
2. She finds the store where this aisle performs clearly best and opens its floor-plan heatmap to see where and how the aisle is placed.
3. She downloads the comparison as a PDF and, together with the category managers, decides to apply this layout in the other stores.

Fig. 1. Happy path of Selin (regional operations manager).

**Murat justifies extra weekend staff (Fig. 2).**

1. On the overview of his store, Murat opens *Shift reports*.
2. He selects last weekend and sees the visitors and the share of unserved customers per shift.
3. He opens the shift with the highest share and sees its hourly breakdown on screen; if needed, he downloads it as a PDF to support his request for extra staff.

Fig. 2. Happy path of Murat (store manager).

## Expected Outcomes/Deliverables

**Expected outcomes.** By the end of the project we expect to show that (1) the existing security cameras of a store are enough to measure visitor counts, busy hours, dwell time, stop rate, reach-to-product gestures and customer serving at the levels set in the objectives; (2) these measurements can be produced on a laptop-class edge computer without any video leaving the store; and (3) both personas can complete their happy paths, including branch comparison, using aggregated data only.

**Deliverables.**

- **Programs (prototype):**
    - in-store edge analysis module: people detection and tracking, staff/customer separation, dwell time, stop rate, reach and serving detection, and aggregation with small-group hiding;
    - setup tool: floor-plan mapping of each camera, zone drawing, uniform color sample and enabling the serving metric per store;
    - central server with an aggregate-only interface, user accounts and account–store links;
    - web dashboard: store overview, floor-plan heatmaps, branch comparison (with a simulated second store), shift reports and PDF export (a mobile view as an extra feature).
- **Models and algorithms:** the pretrained and fine-tuned detection, tracking and pose models used, and the team's own reach detection, serving rule and floor-plan mapping.
- **Functional specifications:** the Statement of Work with functional and non-functional requirements, use cases and the system architecture.
- **Test plan and results:** labeled mock-store recordings made with written consent and an annotation guide; accuracy, speed and automated privacy tests for every objective, with results against the minimum and target levels. Public datasets are referenced, not redistributed.
- **Reports:** a privacy design note based on KVKK principles, a draft information notice for stores, installation and user guides, and the Post-Implementation Report.
- **Demonstration:** a live demo with a phone acting as a ceiling camera, a recorded backup video and a poster.

## High-level Requirements

The main requirements follow from the happy paths and objectives; detailed requirements and use cases will be specified in the Statement of Work.

**Functional requirements.**

1. Detect and track people in each camera stream and map their positions onto the store floor plan.
2. Measure visitors, busy hours, aisle dwell time, stop rate and reach-to-product gestures per zone.
3. Separate staff from customers by uniform color and, where enabled, detect whether customers are served.
4. Send only aggregated numbers to a central server that shows each account only its linked stores.
5. Show store overviews, floor-plan heatmaps, branch comparison and shift reports, with PDF export.
6. Let an installer map each camera onto the floor plan, draw zones and set the uniform color.

**Non-functional requirements.**

- **Performance:** real-time analysis on a laptop-class edge computer (Objective 5).
- **Accuracy:** the metrics meet the thresholds of Objectives 1–3 on labeled recordings.
- **Privacy:** no video or face crop is stored or sent, and small shifts are hidden (Objective 4).
- **Usability:** non-technical managers complete the happy paths without special training (Objective 6).
- **Portability:** the dashboard runs in common desktop browsers and the edge module on ordinary laptops.
- **Security:** only signed-in users see data, each account sees only its linked stores, and the connection between the edge computer and the server is encrypted (HTTPS).
- **Reliability:** if the internet connection drops, the edge computer keeps the aggregates and sends them when the connection returns.

**System requirements.**

- **Store:** existing security cameras whose video stream can be read on the store network (e.g. RTSP), one laptop-class edge computer per store, and an internet connection used only to send aggregates.
- **Users:** a common desktop web browser; nothing is installed on their computers.

## Methodology

**Development methodology.** The team works in two-week Scrum sprints, with the backlog in Jira and the code on GitHub, where every issue has its own branch and is merged through a reviewed pull request. Fig. 3 shows the architecture: an edge computer in each store analyzes the camera streams in memory, and only aggregated, privacy-filtered numbers reach the central server and the dashboard. Unit, accuracy, privacy and end-to-end happy-path tests run in every sprint.

Fig. 3. System architecture of ODAK: video is processed only inside the store; only aggregated numbers leave it.

**Machine learning workflow.**

1. **Data:** public datasets (see Resource Requirements) and our own mock-store recordings, made with written consent; part of the recordings is kept aside as a test set and is not used for tuning.
2. **Annotation:** people, staff and customer roles, reach gestures and serving interactions are labeled in CVAT following a shared annotation guide.
3. **Models:** pretrained models such as YOLO-Pose \[3\] detect people and their body keypoints, and a tracker such as ByteTrack \[4\] follows them; models are fine-tuned on overhead data only where their accuracy is too low.
4. **Own logic:** each person's foot point is mapped onto the floor plan with a per-camera homography, staff are recognized by uniform color, and reach gestures and serving are detected from keypoints, floor positions and time.
5. **Evaluation:** every metric is compared with the minimum and target levels of the objectives on the held-out test recordings.
6. **Edge optimization:** resolution, frame rate and model size are reduced until the analysis meets the speed objective on a laptop (Objective 5).

## Resource Requirements

- **Hardware:** the team's laptops (edge computer), the team's phones mounted high as cameras, and a room at school for the mock store.
- **Computing:** model training and analysis run on the team's laptops; some have a dedicated GPU and some are CPU-only, and both are sufficient for the project. Free cloud notebooks are used only as a fallback if training is too slow.
- **Software:** open-source tools only (Python, OpenCV, pretrained detection, pose and tracking models, the CVAT annotation tool), plus GitHub, Jira and Confluence on free plans. The server, database and dashboard technologies will also be open-source and will be chosen in the Statement of Work.
- **Data:** MERL Shopping \[18\] (overhead shelf actions) for training and testing reach detection, RetailAction \[7\] (real-store shelf interactions) for testing it in real stores, and MOT20 \[19\] (crowded scenes) for testing tracking; all three are free for research use. Our own mock-store recordings, made with written consent, cover staff–customer separation and serving, for which no open dataset exists.
- **External APIs:** none; the running system uses no third-party APIs or cloud services.
- **Cost:** no paid hardware, services or licenses.

## Use-case Point Complexity

Table II lists the technical complexity factors of the Statement of Work template and the ones we consider important for ODAK.

**Table II.** Use-case point complexity factors

| Factor | Description | Considered | Justification |
| --- | --- | --- | --- |
| T1 | Distributed system (Advanced architectural decisions) | Yes | An edge module in every store and a central server; only aggregated data flows between them |
| T2 | Response time/performance objectives | Yes | Video must be processed in real time on laptop-class hardware (Objective 5) |
| T3 | End-user efficiency | Yes | Managers reach a placement or staffing decision in a few steps (happy paths, PDF export) |
| T4 | Internal processing complexity | Yes | Detection, pose estimation, tracking, floor-plan mapping, role separation, event detection and privacy filtering |
| T5 | Code reusability | Yes | Modular, configuration-driven components run for every camera and store and can be reused in other camera analytics |
| T6 | Easy to install | Yes | No new cameras or cabling; the dashboard opens in a browser; the edge computer is configured once with the setup tool |
| T7 | Easy to use | Yes | The dashboard is designed for non-technical managers |
| T8 | Portability to other platforms | Yes | The dashboard runs in common desktop browsers on any operating system, with a mobile view as an extra; the edge module runs on ordinary laptops |
| T9 | System maintenance (Deployment) | Yes | Edge modules are deployed to many stores; calibration checks and model updates are needed |
| T10 | Concurrent/parallel processing | Yes | Several camera streams are processed in parallel; stores send aggregates to the server asynchronously |
| T11 | Security features | Yes | Privacy by design, aggregate-only interface, account–store access control, small-group hiding and automated privacy tests |
| T12 | Access for third parties | No | The running system uses no third-party APIs |
| T13 | End-user training | No | The dashboard needs no special user training |

## References

\[1\] Ministry of Trade of the Republic of Türkiye, "Türkiye'de e-ticaret hacmi 2025'te 4,6 trilyon liraya ulaştı," May 12, 2026. \[Online\]. Available: <https://ticaret.gov.tr/haberler/turkiyede-e-ticaret-hacmi-2025te-4-6-trilyon-liraya-ulasti> (accessed Oct. 18, 2026).

\[2\] V. Mani, S. Kesavan, and J. M. Swaminathan, "Estimating the impact of understaffing on sales and profitability in retail stores," *Prod. Oper. Manag.*, vol. 24, no. 2, pp. 201–218, 2015, doi: 10.1111/poms.12237.

\[3\] D. Maji, S. Nagori, M. Mathew, and D. Poddar, "YOLO-Pose: Enhancing YOLO for multi person pose estimation using object keypoint similarity loss," in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. Workshops (CVPRW)*, 2022, pp. 2637–2646.

\[4\] Y. Zhang *et al.*, "ByteTrack: Multi-object tracking by associating every detection box," in *Proc. Eur. Conf. Comput. Vis. (ECCV)*, 2022.

\[5\] M. Shili, S. Jayasingh, and S. Hammedi, "Advanced customer behavior tracking and heatmap analysis with YOLOv5 and DeepSORT in retail environment," *Electronics*, vol. 13, no. 23, Art. no. 4730, 2024, doi: 10.3390/electronics13234730.

\[6\] X. Han *et al.*, "MMPTRACK: Large-scale densely annotated multi-camera multiple people tracking benchmark," in *Proc. IEEE/CVF Winter Conf. Appl. Comput. Vis. (WACV)*, 2023, pp. 4860–4869.

\[7\] D. Mazzini, A. Raimondi, B. Abbate, D. Fischetti, and D. Woollard, "RetailAction: Dataset for multi-view spatio-temporal localization of human-object interactions in retail," in *Proc. IEEE/CVF Int. Conf. Comput. Vis. Workshops (ICCVW)*, 2025, pp. 2400–2408.

\[8\] F. Demirel, "Yerli yapay zeka girişimi Udentify, fiziksel mağazalar için Google Analytics olmak istiyor," *Webrazzi*, Aug. 16, 2017. \[Online\]. Available: <https://webrazzi.com/2017/08/16/udentify/> (accessed Oct. 18, 2026).

\[9\] V-Count, "What is staff exclusion in people counting and how it works." \[Online\]. Available: <https://v-count.com/what-is-staff-exclusion-in-people-counting-and-how-it-works> (accessed Oct. 18, 2026).

\[10\] Walgreen Co., "Automatic initialization of customer assistance based on computer vision analysis," U.S. Patent 11 763 366 B1, Sep. 19, 2023.

\[11\] Kişisel Verileri Koruma Kurulu, "Mesai takibi amacıyla biyometrik veri işlenmesi hakkında ilke kararı," Decision no. 2026/921, Apr. 29, 2026, *Resmî Gazete*, no. 33268, Jun. 2, 2026.

\[12\] Kişisel Verileri Koruma Kurumu, "İş yerlerinde güvenlik kamerası sistemi kullanımında dikkat edilecek hususlara dair kamuoyu duyurusu," Jun. 8, 2026. \[Online\]. Available: <https://www.kvkk.gov.tr/Icerik/8770/is-yerlerinde-guvenlik-kamerasi-sistemi-kullaniminda-dikkat-edilecek-hususlara-dair-kamuoyu-duyurusu> (accessed Oct. 18, 2026).

\[13\] Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), *Off. J. Eur. Union*, L series, Jul. 12, 2024, Art. 5(1)(f).

\[14\] M. Cristani *et al.*, "Social interaction discovery by statistical analysis of F-formations," in *Proc. British Mach. Vis. Conf. (BMVC)*, 2011, pp. 23.1–23.12, doi: 10.5244/C.25.23.

\[15\] E. T. Hall, *The Hidden Dimension*. Garden City, NY, USA: Doubleday, 1966.

\[16\] United Nations, Department of Economic and Social Affairs, "Goal 8: Promote sustained, inclusive and sustainable economic growth, full and productive employment and decent work for all." \[Online\]. Available: <https://sdgs.un.org/goals/goal8> (accessed Oct. 18, 2026).

\[17\] United Nations, Department of Economic and Social Affairs, "Goal 9: Build resilient infrastructure, promote inclusive and sustainable industrialization and foster innovation." \[Online\]. Available: <https://sdgs.un.org/goals/goal9> (accessed Oct. 18, 2026).

\[18\] B. Singh, T. K. Marks, M. Jones, O. Tuzel, and M. Shao, "A multi-stream bi-directional recurrent neural network for fine-grained action detection," in *Proc. IEEE Conf. Comput. Vis. Pattern Recognit. (CVPR)*, 2016, pp. 1961–1970, doi: 10.1109/CVPR.2016.216.

\[19\] P. Dendorfer *et al.*, "MOT20: A benchmark for multi object tracking in crowded scenes," arXiv:2003.09003, 2020.

\[20\] S. K. Hui, Y. Huang, J. Suher, and J. J. Inman, "Deconstructing the 'first moment of truth': Understanding unplanned consideration and purchase conversion using in-store video tracking," *J. Mark. Res.*, vol. 50, no. 4, pp. 445–462, 2013, doi: 10.1509/jmr.12.0065.
