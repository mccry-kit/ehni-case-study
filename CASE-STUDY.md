# EHNI — Bringing a golf tour together

**Kit McCrystal · Product Lead**  
**Personal project · Solo product management, design and engineering**  
**Privately distributed · Target public launch 2027**

## 01 · The opportunity

Each year I join a golf tour with friends. We wanted to make the trip easier to follow and more engaging by tracking rounds, running a Ryder Cup-style competition and making the itinerary accessible to everyone throughout the trip.

The goal was a companion for the whole tour experience, from knowing where to be next to following the competition and celebrating its results.

The initial audience was our own group. Participants needed quick access to personal schedules, score entry and standings. Organisers needed a reliable way to coordinate rounds, teams, accommodation and score reviews. A wider offering for other tour groups is a possibility I am exploring.

## 02 · Discovery and prioritisation

I built an early version and shared it with two tour founders. We discussed pain points, which features would be useful and why, then agreed a first-year MVP around the essential jobs of a tour.

| User need | Product response |
| --- | --- |
| Know what happens next | A personal dashboard and itinerary |
| Take part in the competition | Round details, score entry and approval |
| Follow progress fairly | Live progress and confirmed standings |
| Coordinate the trip | Tour, team, round and accommodation management |
| Resolve outstanding tasks | Action-oriented notifications and review |

I planned delivery in phases, including user journeys, backend foundations, scoring logic, integration, authentication, manual score entry, organiser tooling, stability and private distribution. I defined expected loading, empty and error states and captured feature inputs, outputs and edge cases before integration.

A reviewed manual scorecard workflow was essential for the MVP. Automated image extraction was deliberately placed after the core experience so that the tour could run on a dependable scoring process without relying on an additional unproven integration.

## 03 · Designing the mobile experience

The design uses a golf-inspired palette of deep green, warm cream and gold. A consistent navigation shell gives participants five primary destinations: Home, Itinerary, Scores, Leaderboard and Members. Profile and notifications provide access to secondary tasks, while role-appropriate administration is available from the profile.

Home combines information about the current tour, personal logistics, the next activity, standings and actions requiring attention. The layout changes with the tour's state. Cards, status cues and focused review screens support brief interactions between rounds and more detailed review when time permits.

![Illustrations of Home, score entry and leaderboard using fictional data](assets/product-journeys.svg)

*Illustrative views based on the implemented interface. All names, dates and scores shown are fictional.*

### Journey A · Get ready for the next round

Open Home, check the current tour and the next scheduled activity, then open the itinerary for the relevant tee time and group. Accommodation and other logistics are available in the same experience.

### Journey B · Record and trust a result

Enter scores during a round or complete a scorecard afterwards. Review the submission and complete the approval process. Where a result needs clarification, the workflow surfaces it for review or correction.

### Journey C · Follow the competition

View team and individual standings. Provisional views give players a sense of the competition as it unfolds, while confirmed standings and statistics use approved results. The distinction helps maintain confidence in the eventual results.

### Journey D · Run the tour

Organisers manage the roster, teams, rooms, rounds, itinerary and outstanding score actions through a dedicated administrative experience. They can update arrangements as the trip evolves without requiring direct database access.

## 04 · Evolving a full-stack mobile product

I began by building the experience with representative data, then established clear boundaries between UI, state and data access. I replaced mock implementations with live services incrementally, giving the interface room to evolve while the backend was developed.

![Sanitised architecture showing the mobile app, service layer, backend and delivery](assets/architecture.svg)

### Technology choices

| Decision | Rationale and trade-off |
| --- | --- |
| React Native + Expo | One cross-platform mobile implementation and a managed build workflow. Native capabilities and platform-specific behaviour still require device testing. |
| TypeScript and clear contracts | Explicit data shapes support coordination between UI and backend. Contracts must evolve carefully as features move to live data. |
| Supabase + PostgreSQL | Managed authentication, relational data and storage reduce operational overhead for a solo builder. Access policies and integrity still require deliberate design and verification. |
| Incremental live integration | Prototype realistic journeys quickly, then connect feature areas progressively. This creates temporary mock/live coexistence that must be managed. |
| Confirmed and provisional standings | Make the tournament engaging during play while preserving trusted final results. The distinction adds state and testing complexity. |
| Manual-first scoring | Deliver a reliable workflow with human review. Automated extraction can be investigated after the baseline is stable. |

### Data and integration

The conceptual data model centres on tours, participants, rounds, schedules, scores and results. Persistent identity and profile information are distinct from participation and competition-specific information. This supports historical views without conflating current tour information with previous results.

Shared data drives organiser and participant views. The app uses managed authentication and role-aware access to help control who can view data and take actions. Score-related workflows distinguish draft, review and confirmed states. The same trusted results feed the leaderboard and statistics.

The architecture also includes managed file storage for shared tour assets and persisted in-app notifications. Push notifications and automated scorecard extraction remain opportunities for future development.

## 05 · Testing, release and iteration

I used an Expo-based development and release workflow, with separate staging and production contexts so features and database changes could be validated before distribution. Git branches and pull requests recorded changes across product slices. Build versioning, platform-specific fixes and crash monitoring were added during release preparation.

Testing combined:

- Automated Jest tests for deterministic calculations, ranking, state selection and selected UI/service behaviour.
- TypeScript type checking and linting.
- Manual smoke tests for onboarding, permissions, scheduling, scoring and approvals, standings and administrator flows.
- Testing by tour participants on different devices.
- Android Alpha and Apple TestFlight for private distribution.

At portfolio review, the local lint, typecheck and test command completed successfully, with 21 test suites and 78 passing tests. This measures the current automated suite. Broader backend integration, device and end-to-end coverage remain areas to strengthen.

### How the build developed

| Stage | Focus |
| --- | --- |
| Early prototype (March–April 2026) | Navigation, core screens, realistic scenarios, scoring and organiser flows |
| Integration (April–May 2026) | Authentication, shared live data, operational modules and notifications |
| Release readiness (May 2026) | Staging, build profiles, device fixes, score review and monitoring |
| Competition refinements (May 2026) | Live scoring, provisional standings, team-round views and tour statistics |

## 06 · AI-assisted product development

I owned the product decisions, design and engineering as a solo builder. I used Codex with Figma during the design process and AI-assisted coding throughout implementation. Working across discovery, design, data contracts and the application allowed me to take a feature from a user need through to a working interface and release.

My role included defining what to build, reviewing the behaviour of the generated implementation, making trade-offs and working through fixes. The codebase records successive refinements to scoring, layout, authentication and release readiness. Tests, structured documentation and feedback from participants provided ways to assess the product as it evolved.

This project strengthened my ability to use AI as a development partner while remaining accountable for the product experience and delivery.

## 07 · Real-world use and what I learned

The app was privately released for our May golf tour. We completed four rounds of golf, cancelled one round and the app handled the change. The prizegiving was run through the app. My qualitative observation was that the group seemed genuinely happy with the experience.

The cancellation reinforced the importance of designing for changes to real events. The prizegiving demonstrated the value of carrying the scoring journey all the way through to the tour outcome. Testing across devices highlighted the need to validate mobile interactions in the context of actual use.

This was a first-year personal project, designed for one specific group of friends. I intend to build on that experience and have a target public launch in 2027. A white-label approach is under consideration.

### Future opportunities

- Improve reliability and usability in varied connectivity conditions.
- Extend automated integration and end-to-end testing across critical mobile journeys.
- Explore push notifications and reviewed scorecard image capture after validating their value.
- Investigate how different tour groups configure competition formats, schedules and branding before expanding the product.

The next step is to validate which improvements matter most in a tour setting and use the findings to guide scope for a wider release.

---

**About the author** — Kit McCrystal is a Product Lead. EHNI is a personal project demonstrating end-to-end product ownership, mobile design, technical delivery and learning through real-world use.
