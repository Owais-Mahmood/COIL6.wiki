# Goals

* Good action tracking, with assigning and monitoring of previous actions and outcomes. Outcomes of retrospectives feed into future retrospectives. 

* Deep and insightful evaluation of technical decisions and their impact. 

* Shows awareness of how collaboration evolved over 7 weeks. 

* Critical reflection on contribution, challenges, and improvements. 

* Insightful evaluation of decisions, challenges, and development.  

* Shows critical thinking and connection to future practice. 

# Weeks

## Week 01: 

The first week focused on team formation and early-stage decision making rather than development. In our initial meeting on the 24th of February, the team introduced themselves, discussed individual strengths and agreed on the core working structure for the project. WhatsApp was selected as the primary communication platform for day-to-day messaging, with GitHub agreed upon for version control. We also committed to twice-weekly meetings: 

Mondays and 

Thursdays 

and agreed that all work would be discussed before merging into the main branch, establishing a collaborative workflow from the outset. 

  

The second meeting on the 26th of February shifted focus to the project domain. Three options were explored in detail: 

Air quality and pollution monitoring 

Storm monitoring and 

Temperature and heat monitoring 

Each was evaluated against criteria including the number of measurable variables, the clarity of severity modelling, potential for extensions and relevance to a varied audience. 

 

Air quality was noted as particularly strong due to its health impact and potential for government-facing reporting features. Storm monitoring was also well received for its range of environmental factors and transferable alert system design. No final decision was made at this stage as the team agreed to seek clarification through the upcoming COIL session before fully committing. 

 

The language debate also began this week. The team acknowledged being more confident in Python, particularly for data visualisation using libraries such as Matplotlib, and questioned whether committing to Kotlin, a less familiar language, was the right choice. Questions were prepared for the COIL session regarding whether Python could be used for the web application and whether mixing languages would be permitted. This was an important early tension, choosing familiarity over structure, and one that would carry into the following weeks before being resolved. 

 

Actions assigned before the next meeting included each member producing a personal project plan covering their proposed environmental focus, initial feature ideas and possible extensions, as well as reviewing the project brief in more detail. 

 

## Week 02: 

The week opened with a team meeting on the 02nd of March focused on planning the next phase of the project. Progress felt slower than expected as the team was still awaiting confirmation on the environmental focus before fully committing to a direction. Rather than letting this block development entirely, the meeting was used productively to clarify goals: 

Drafting user stories 

Researching data sources and 

Deciding how to structure the frontend and backend 

SQL was discussed as the likely approach for data storage given its suitability for filtering, logging alerts and maintaining historical records; a decision that would later be revisited as the architecture evolved. 

 

The language debate continued this week. The team was still drawn to Python for its familiarity and data visualisation capabilities but was increasingly leaning towards Kotlin due to the available resources and better support for structured web development. A firm decision had not yet been made, but the direction was becoming clearer. 

 

The COIL session on the 05th of March proved to be a turning point. Water quality monitoring was confirmed as the project domain, chosen for its alignment with real-world environmental challenges, the complexity of multi-parameter sensor data  (pH, turbidity, conductivity) and the opportunity to demonstrate a full-stack system spanning backend data processing, API design and dynamic frontend visualisation. 

Each team member was assigned a specific section of the COIL whiteboard: 

Lexi covered the project plan 

Yael handled user experience 

Kit focused on solution architecture and data analysis, and 

Owais was responsible for problem opportunity definition and reflections 

  

The dummy dataset was reviewed during this session to understand the structure, field types and value ranges of the simulated sensor readings the system would process. This was more valuable than expected as the analysis directly informed decisions around data modelling, alert rule design and visualisation logic, and helped establish how raw CSV data would flow through the backend into API responses and ultimately drive frontend components. 

 

Target users were also discussed and refined. The team agreed the system should focus on local South African communities whose livelihoods depend on water access, rather than a tourist-oriented use case. Accessibility considerations were raised with the session facilitator, including the potential for a voiceover feature and multi-language support; both highlighting that the system needed to serve users beyond just those comfortable with technology. 

 

The outcomes of this week fed directly into Week 03: with the domain confirmed, personas and user stories could now be drafted with a real audience in mind, and the dataset review gave the backend development a clear starting point. 

 

## Week 03: 

Week 03 marked the transition from planning into preparation for development. The meeting on the 09th of March focused on the upcoming COIL presentation and consolidating the work completed individually as homework. Presentation tasks were divided across the team: 

Owais was responsible for the data approach section, covering how the system would ingest, process and serve water quality readings 

Lexi handled the project timeline 

Yael covered user experience 

Kit focused on solution architecture and Kingsley prepared the hardware overview in collaboration with the Fort Hare students 

This division reflected an emerging pattern in how the team was naturally splitting responsibilities: frontend design gravitating towards Lexi and Yael, backend and data work towards Owais and Kit. 

 

The collaboration with the South African team was also discussed more concretely this week. Given that Fort Hare students were responsible for the physical hardware and sensor setup, the Leeds team agreed to focus on the software layer (data processing, API design and the dashboard interface) while ensuring our work would integrate cleanly with their hardware output. This was an important boundary to establish early as it shaped what our system needed to receive and how it needed to behave. 

The 12th of March meeting followed the COIL session and focused on reviewing Julian's feedback and agreeing next steps. Several accessibility and design improvements were discussed, including a colour-blind compatible colour scheme, a greyscale toggle option and keyboard navigation support. While not all of these were ultimately implemented in the final system, they shaped early design thinking: 

The blue-dominant colour scheme was chosen in part for its clarity, and 

A container-fluid layout was later adopted to improve responsiveness across different screen sizes. 

 

The team also agreed that programming needed to begin properly in the following week and that GitHub tasks and repositories should be set up to organise the work. Persona assignments were also finalised. 

  

The 16th of March meeting delivered on those commitments. The GitHub repository was properly structured: 

A project board was created 

Development tasks were added from the project plan, and 

Separate folders were created for frontend and backend development. 

The team debated whether future files should be created per person or per task, ultimately agreeing that task-based files would be cleaner as the codebase grew. Gradle was implemented into the main branch so the build configuration would be available across all branches from the start. The dataset files were added to the repository and first commits were made, officially beginning the development phase. 

 

The team also formalised their Git approach this week. Rather than using feature branches, the team agreed to work on a shared main branch with the expectation that all significant changes would be discussed before being committed, and that the project board would be used to signal what each person was actively working on to prevent conflicts. 

 

A shared code documentation file was also created in OneDrive this week to track what had been implemented and which branches contained which features. A lightweight but effective way of maintaining visibility across the team as parallel development began. 

 

## Week 04: 

Week 4 was the most productive week so far, with the team splitting into clear frontend and backend workstreams for the first time and making significant progress on both simultaneously. 

 

The 19th of March meeting established the project's identity. The name Stroomloop was agreed upon (an Afrikaans word meaning "flow of current") chosen to reflect both the water monitoring theme and the South African context of the project. A logo was planned using Canva. The login system was also designed this week with stakeholder access levels in mind, agreeing on a government-specific protected view alongside a "continue as guest" option to ensure accessibility for general users. This dual-access model would become a defining feature of the system's architecture. 

 

On the frontend, Lexi and Yael led work on the login page, branding and early dashboard templates. The Stroomloop blue was finalised as a reusable CSS variable to ensure colour consistency across all pages. A container-fluid layout was also adopted to ensure compatibility across both mobile and desktop devices (a direct response to the accessibility discussion from Week 3). Several taglines were brainstormed before the team agreed on "Know your water, protect your health." 

 

 

 

 

Wireframe diagrams were also produced to plan component placement and navigation flow before implementation began. These were shared with people outside the team for early feedback. Comments focused on whether the navigation flow was intuitive and what the alert colour coding meant to someone unfamiliar with the system. This fed into the decision to label status badges with text (Warning, Critical) as well as colour, ensuring the system communicated clearly without relying on colour alone. 

 

Four frontend page templates were created: 

trends.html, 

info.html, 

GuestDashboard.html and 

The login page: establishing the navigational scope of the system 

 

The backend data layer was led by Owais. The first major technical decision was how to structure the dataset in memory. Rather than creating separate arrays for each column, a single Kotlin data class: WaterQualityReading, was implemented where each object represents one complete row of the CSV. This approach was chosen for several reasons: 

Separate arrays would need to stay perfectly index-aligned which is error-prone and difficult to maintain 

If new sensor fields were added multiple arrays would need updating whereas a single data class requires only one change 

Object-based data handling reflects how real backend systems typically work. 

A CSV parser was implemented to read the file line by line, skip the header and convert each row into a structured object. Helper functions were added to handle missing or malformed values safely (defaulting to zero rather than crashing) which proved important given the dataset contained some invalid entries. 

  

Once the data was loading correctly, three filtering functions were implemented: 

getReadingsForSite() to filter by location, 

getAlertReadings() to return only alert-triggered rows and 

getReadingsByStatus() to filter by normal, warning or critical 

 

 

Kit focused on getting the project running correctly during this period, resolving image rendering issues on the frontend and supporting debugging across both workstreams. Case and whitespace normalisation was applied to all backend comparisons to prevent mismatches from inconsistent input formatting, and each function was tested directly in main() to confirm correct output before any API integration. 

 

The 27th of March meeting brought the team together to finalise the design direction after reviewing mock-ups. Layout, colour scheme and overall user experience were agreed upon as a group before work was divided: 

Owais took ownership of the dashboard, 

Kit took the alerts page and 

Lexi and Yael continued on the information page 

This was the clearest task allocation the team had established so far and reflected a more mature approach to parallel development. 

 

Retrospective: The team held a retrospective at the end of Week 4 to review how the first full development sprint had gone. What worked well: 

Splitting into clear frontend and backend workstreams had kept momentum high, and both sides had produced tangible outputs by the end of the week. 

What to improve: 

Some pages had been developed in parallel without cross-referencing, leading to minor inconsistencies in layout and colour that needed correcting. The team agreed to do a brief sync at the start of each session to check alignment before beginning independent work. 

 

## Week 05: 

With the project structure now confirmed and the team aligned on direction, Week 5 saw work divide clearly across the group. Lexi and Yael took ownership of the frontend, building out the HTML template structure for the trends, information, and dashboard pages. Their focus during this period was on layout consistency and branding so that establishing a shared visual language across pages so that later integration would be straightforward. Kit focused on getting the alerts page off the ground, working through the initial structure and debugging issues that emerged as the project began running in a more complete state. Having someone dedicated to testing whether the system was actually running correctly proved valuable at this stage. 

On the backend, Owais resolved a persistent Gradle configuration issue that had been blocking the Ktor server from starting cleanly, then set up the core routing layer. Initial API endpoints were registered (including /alerts and /site/site_upstream) giving the frontend team something concrete to point requests at. The decision to keep the backend entirely in Kotlin with Ktor, rather than introducing a separate framework, was reaffirmed here. The reasoning was straightforward: the team already had Kotlin experience from earlier modules, and keeping the stack uniform reduced the risk of integration friction later in the project. 

 

A key action this week was agreeing on a shared file structure for the frontend so that Lexi, Yael, and Kit could work on separate pages without creating merge conflicts. This coordination, discussed in the weekly standup, shaped how subsequent contributions were distributed. 

 

Easter Period: 

The Easter break was more active than anticipated. Early in the period, the team collectively explored using Python to generate chart visualisations as PNG images server-side, which would then be served through the Ktor backend. 

 

Yael and Lexi investigated what this would look like for the trends page, while Kit tested whether the generated images could be embedded cleanly into the existing HTML layout. The approach initially seemed promising (Python's matplotlib library offered quick results) but the team reversed the decision after identifying two blockers: 

The images were static and couldn't respond to user interaction, and 

Introducing a Python subprocess into the Ktor server added deployment complexity the team wasn't confident managing under time pressure 

The decision to abandon Python and handle data visualisation purely in JavaScript was made collaboratively and is worth noting as an example of a technical pivot driven by practical constraints rather than preference. 

 

Once that decision was made, development momentum increased across all areas. Owais extended the API significantly: adding endpoints for trends data, alert type breakdowns, dashboard summary cards, weather data integration, and a verdict strip that summarised site status at a glance. A performance fix was also applied to how readings were queried, reducing response time noticeably on larger datasets. 

Meanwhile, Lexi and Yael pushed forward on the information page and worked to make the navbar consistent across all pages; a detail that had caused visual inconsistency during earlier testing. Kit continued developing the alerts page, bringing it closer to a functional state, and supported frontend testing by checking that API responses were being handled correctly in the browser. By the end of the Easter period, the core system was functioning end-to-end for the first time. 

 

## Week 06: 

With the backend API stable and the core frontend pages taking shape, Week 6 shifted the team's focus towards differentiation and polish. A key design decision made early in the week was to split the dashboard and alerts pages into two distinct versions: 

One for general (guest) users and 

One for government users. 

Lexi and Yael led the frontend work on this separation, adapting the guest-facing pages to prioritise accessibility and clear communication, while introducing government-specific elements including an Official Access badge, a logout button, and an Exports & Insights navigation pill. The distinction mattered because the two audiences have different needs: a guest user wants to understand whether their local water supply is safe, while a government user needs to act on precise technical readings and regulatory context. 

 

Kit worked on the alerts page during this period, refining how active alerts were displayed and ensuring status badges (warning and critical) rendered correctly across different screen sizes. Debugging support remained an ongoing contribution and Kit was able to catch several issues with how API responses were being parsed in the frontend, particularly around timestamp formatting. 

 

The working system was also shown to several people outside the team during this period. Feedback highlighted that some users instinctively tried to navigate backwards using the browser back button rather than the navbar, and that the distinction between guest and government access was not immediately obvious from the login screen. In response, the team ensured the navbar was present and consistent across all pages and reviewed the login page copy to make the two access options clearer. 

  

Owais addressed a number of integration issues that had surfaced as all the pages came together. A CSS variable (--blue) was missing from the government information page's root block, causing the logout button to render in black rather than the expected brand colour (a small bug but one that had gone unnoticed until the page was viewed end-to-end). Nav links on the government information page were also pointing to guest routes rather than government ones, which was corrected. These kinds of cross-page consistency issues are easy to introduce when development is distributed across multiple people and pages are being worked on simultaneously; catching them required the whole team to actually navigate through the application as a user would. 

 

A technical decision worth recording this week was the approach taken for the "What to do" and "Who to contact" panels on the government alerts page. Rather than duplicating the guest page content, the team replaced them with a Response Protocol card (using regulatory language appropriate for a government user) and a static SANS 241:2015 Thresholds reference card. The thresholds card required no API call as it displays fixed warning and critical ranges for each water quality metric as coloured pills. Choosing a static reference over a dynamic one was deliberate: the SANS 241 standard doesn't change frequently, and a static card is faster to render and simpler to maintain. 

 

Retrospective: The second retrospective was held at the end of Week 6. The government and guest split was identified as a success! The differentiated experience clearly served both audiences better than a single shared page would have. However, the integration bugs found this week (the missing CSS variable, the incorrect nav routing) highlighted that cross-page testing was happening too late. The team agreed that going forward, all new pages should be navigated end-to-end by at least one other team member before being considered complete, rather than relying on the original developer to catch their own errors. 

 

## Week 07: 

The final week of active development was focused on testing, documentation, and ensuring the project could be demonstrated reliably. Owais wrote a suite of unit tests covering the core backend functions — safeDouble, safeInt, getReadingsForSite, getAlertReadings, getReadingsByStatus, getAlertReadingsForSite, getAlertTypeBreakdownForSite, and getLatestReadingForSite. The tests were structured using kotlin.test and a shared makeReading() helper function that allowed test data to be constructed cleanly without repetition. 

Having unit tests at this stage served two purposes: 

Verifying that the data processing logic handled edge cases correctly (null fields, whitespace in status strings, empty datasets), and 

Producing evidence of testing discipline for the project submission 

 

Lexi and Yael completed final styling passes on the guest-facing pages, ensuring the dashboard, alerts, and information pages were visually consistent. Yael also reviewed the navbar across all pages to confirm that routing was correct and that no links pointed to the wrong version of a page. A check that had caught issues in Week 6 and was worth repeating after further changes. 

 

Kit supported final testing by working through the application across different scenarios, including sites with no active alerts, sites with only warning-level readings, and the edge case of a site returning no data at all. Identifying how the frontend handled these gracefully, or didn't, allowed the team to add appropriate fallback messages before the submission deadline. 

 

Reflecting on the project as a whole, the main lesson the team took forward was that frontend-backend integration requires earlier coordination than the team initially planned for. Several bugs in Week 6 could have been caught sooner if the two sides of the system had been tested together from an earlier point. The decision to split the frontend into government and guest variants also added scope mid-project; while the result was stronger, it required rework that could have been avoided with upfront planning. For future projects, defining audience-specific requirements at the start rather than adapting a single design later would save time and reduce the risk of inconsistency. 