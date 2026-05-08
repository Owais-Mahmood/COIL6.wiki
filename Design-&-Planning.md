# Initial Design

At the start of the project, we began by developing a series of initial UI concepts and web frames to establish the intended visual identity and functional structure of the dashboard.

We came up with a concept for the login page and the general set up of the dashboard as seen below. Our early design process focused on creating an intuitive and visually engaging login interface alongside a coherent dashboard layout. One of the proposed concepts incorporated a South African landscape background to reinforce the geographical relevance of the project and create a stronger visual connection with the environmental context of the data being presented. We also ensured the inclusion of a “Continue as Guest” option, as accessibility and inclusivity were key project objectives. This approach allowed users without email accounts or login credentials to still access the core functionality of the platform

<img width="583" height="302" alt="Screenshot 2026-05-07 at 18 55 28" src="https://github.com/user-attachments/assets/6c04dd36-376d-4511-bc65-736cfb1f9736" /> <img width="560" height="341" alt="Screenshot 2026-05-07 at 18 56 04" src="https://github.com/user-attachments/assets/6829a6c7-243d-42a3-a2aa-e4619d7f1f4e" />
Authentication and User Access Decisions

As the project evolved and our requirements became more clearly defined, we concluded that authentication functionality would only be necessary for government stakeholders and administrative users. Consequently, all general users would access a standardised public-facing dashboard containing the primary monitoring information.

# Initial Dashboard Structure and Layout

For the dashboard structure itself, our initial concept focused on a sidebar navigation system that would allow users to move easily between the main dashboard, alerts page, information page, and trends section. During the prototyping stage, we experimented with a modular UI layout made up of different geometric containers used to display separate pieces of data. We believed that organising the information into clear visual sections would improve readability, highlight important metrics, and create a more engaging user experience.

We also spent considerable time refining the visual styling and colour palette of the application. After evaluating several alternatives, we selected a dark blue theme complemented by brighter accent colours in order to create contrast and ensure key features stood out prominently. This design direction was heavily inspired by some modern-day dashboards we researched such as this one below:

<img width="589" height="340" alt="Screenshot 2026-05-07 at 18 56 15" src="https://github.com/user-attachments/assets/93b1dd65-43c1-4fca-bcc5-7383ebee9130" />

# Branding and Logo Design

Following this, we proceeded to design the “Stroomloop” branding and logo, intentionally choosing a lighter colour palette so that the branding would remain highly visible against the darker dashboard background.

<img width="398" height="167" alt="Screenshot 2026-05-07 at 18 56 21" src="https://github.com/user-attachments/assets/ed480e5e-4edf-4728-a1f7-a492ef6441cc" />

# Usability Issues and Design Revisions

However, once implementation of the dashboard interface began, several usability concerns became apparent. The darker colour scheme, while visually appealing during the conceptual phase, proved difficult to optimise in practice. Rather than improving readability, the heavy contrast and dense visual elements made prolonged interaction more visually fatiguing for users. In addition, the sidebar navigation significantly reduced the available horizontal screen space, forcing excessive scrolling across multiple pages, which negatively impacted the user experience.

As a result, we revisited the design process and re-evaluated the layout of each individual page in greater detail.

# Revised Dashboard Flow and Navigation

One of the first major adjustments involved changing the application entry point. Instead of presenting users with the login page immediately, we redesigned the flow so that users would first arrive at the main dashboard, with login functionality accessible only when required. Given that the majority of users would not require authenticated access, this approach provided faster and more direct access to relevant information.

<img width="589" height="367" alt="Screenshot 2026-05-07 at 18 56 28" src="https://github.com/user-attachments/assets/cfa3bd96-6ae0-44be-a3dd-a2c7c514a3e2" />

We also chose to keep the navigation bar concept while relocating it from a vertical sidebar to a horizontal navigation bar positioned at the top of the interface. This preserved ease of navigation while significantly increasing the usable screen space for data visualisation.

The updated dashboard design continued to utilise modular data containers and visual segmentation, but in a cleaner and more structured manner. Various graphical elements, including charts and infographic-style data displays, were incorporated to improve both readability and user interaction. In particular, we wanted to include a large-scale visual representation of South Africa on the main page to help users better contextualise the different monitoring sites associated with the collected data.

Another major design improvement was the introduction of a toggle-based filtering system. This allowed users to switch dynamically between different monitoring locations without overwhelming the interface with excessive information simultaneously. As illustrated in the revised UI sketches, the toggle component enables the displayed metrics, charts, and data summaries to update interactively depending on the selected site.

# Alerts Page Design

For the alerts page, we used a layout similar to the main dashboard while placing a stronger focus on urgency and visibility. The page includes multiple information panels displaying current environmental conditions, alongside a dedicated “Recent Alerts” section that automatically highlights newly generated alerts as soon as updated readings are received. This ensures that users are always viewing the most current and relevant information available. We also implemented a colour-coded warning system using green, amber/orange, and red indicators to provide immediate visual feedback regarding environmental risk levels and potential issues.

<img width="581" height="362" alt="Screenshot 2026-05-07 at 18 56 43" src="https://github.com/user-attachments/assets/1e8e590e-71d8-4ca6-ad46-4e9e3b1a547d" />

# Trends Page Design

The trends page follows a similar interactive structure by utilising toggle-based filtering to minimise information overload. Data trends are displayed using interactive graphs that dynamically update depending on the selected category or location. Additionally, supplementary bar charts are used to visualise hourly data patterns, allowing users to quickly identify fluctuations and behavioural trends within the dataset. Supporting information panels positioned alongside the graphs provide statistical summaries including minimum, maximum, average, and latest recorded values, enabling users to interpret the data more efficiently.

<img width="584" height="363" alt="Screenshot 2026-05-07 at 18 56 55" src="https://github.com/user-attachments/assets/746709b6-ef56-4046-bc56-7a97b66d06db" />

# Information Page Design

The information page adopts a slightly different structure with a stronger educational focus. Our intention was to ensure that users fully understood the significance of each environmental measurement category. Each parameter therefore includes its own dedicated information section containing explanatory text, contextual descriptions, and clearly defined threshold ranges categorised as “Healthy”, “Warning”, or “Critical”. A dynamic indicator highlights the latest reading for the currently selected location, accompanied by a status label explaining the condition represented by that reading.

# Monitoring Site Information

Finally, we included dedicated sections for each monitoring site containing more detailed location-specific information and concise summaries of key environmental or geographical characteristics associated with each site. This additional contextual information was intended to help users better understand the significance of the collected readings and how they relate to the surrounding environment.

<img width="577" height="360" alt="Screenshot 2026-05-07 at 18 57 07" src="https://github.com/user-attachments/assets/88bddec6-3d52-48a1-a7ad-c77319d5033e" />


# Canva Mock Ups
We then took our designs to canva, where we used the features provided to create more detailed versions of our designs in order to more accurately see how they would appear on screen.


<img width="577" height="360" alt="Screenshot 2026-05-08 at 14 12 51" src="https://github.com/user-attachments/assets/8af591cc-d1e4-4e89-9e41-7620927b4c56" />

<img width="577" height="360" alt="Screenshot 2026-05-08 at 14 13 06" src="https://github.com/user-attachments/assets/4371a99d-a9d4-4a26-9e01-9b8ba481fc72" />

<img width="577" height="360" alt="Screenshot 2026-05-08 at 14 13 20" src="https://github.com/user-attachments/assets/8c8bb773-dbce-4b93-8038-9c0439d99ecd" />

<img width="577" height="360" alt="Screenshot 2026-05-08 at 14 13 20" src="https://github.com/user-attachments/assets/2cefbee9-0c31-418b-85a6-57029139c8d1" />

<img width="577" height="450" alt="Screenshot 2026-05-08 at 14 13 44" src="https://github.com/user-attachments/assets/7bdee012-6a65-4dee-b6b6-3e00a9b0ac0d" />






