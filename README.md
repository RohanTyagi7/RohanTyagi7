<h1><img src="assets/hero.webp" width="100%" alt="Rohan Tyagi, computer engineering and political science at Purdue. Photos of the Marlyn rover in a pool, robot 4828 on the field, the SafeLife sensor and a trade show floor measured by Evential."></h1>

I study computer engineering and political science at Purdue. I built a driver interface for a rover we tested in Lake James. These days I’m building Evential, where the people reading my dashboards are trade show exhibitors. I also research who can search license plate data and how anyone can check that the rules were followed.

[GitHub](https://github.com/RohanTyagi7) / [LinkedIn](https://www.linkedin.com/in/rohan-tyagi-/) / [Evential](https://evential.co/event-ncaec-2026)

[Field systems](#field-systems) / [Robotics](#robotics-and-fabrication) / [Web and community](#web-and-community) / [Data and software](#data-and-software) / [Public policy](#technology-and-public-policy) / [Entrepreneurship](#entrepreneurship-at-purdue)

## Field systems

### Evential

<a href="assets/evential.webp"><img src="assets/evential.webp" width="100%" alt="Evential analytics dashboard over a photo of the NCAEC trade show floor"></a>

*Co-founder / November 2025–present*

An exhibitor knows who stopped to talk. It’s harder to tell how many people walked past, or whether a different spot on the floor would have helped. I built Evential’s website and React analytics dashboard end to end, and worked with organizers on what their reports should measure. At the North Carolina Association of Electrical Contractors convention, we measured ten booths and two rooms. Of 134 monitored attendees, 118 reached at least one booth. [Read the pilot results](https://evential.co/event-ncaec-2026)

<p>
<a href="assets/evential-kit.webp"><img src="assets/evential-kit.webp" width="49%" alt="Evential field hardware laid out on a table at NCAEC"></a>
<a href="assets/evential-checkin.webp"><img src="assets/evential-checkin.webp" width="49%" alt="Evential check-in laptops on the NCAEC registration table"></a>
</p>

*Top: the dashboard, shown with sample data, and the NCAEC floor. Below: the field kit and the check-in table.*

<table>
<tr>
<td width="50%" valign="top">

<a href="assets/marlyn.webp"><img src="assets/marlyn.webp" width="100%" alt="The orange Marlyn rover at the surface during its pool test"></a>

### Marlyn submersible

*June 2024*

A pool test was our first chance to see what the driver could actually tell from the surface. I helped fabricate the research rover and led development of its driver interface. A Flask API on the Jetson fed sensor readings to live graphs in React. We took Marlyn from the pool to Lake James for field testing. [Explore the rover code](https://github.com/MATE-Leviathan/2024ResearchCode)

</td>
<td width="50%" valign="top">

<a href="assets/telemetry.webp"><img src="assets/telemetry.webp" width="100%" alt="FRC 4828 drive station showing connection state, autonomous selection, match time and LED controls"></a>

### FRC 4828 Drive Station

*July–September 2023*

Our drivers already had a field and a clock to watch. I built the ROS 2 pipeline that moved our robot’s telemetry into a React display so the drive team could check things like battery voltage and arm position at a glance. I wrote the pipeline and interface without generative AI. [Explore the dashboard](https://github.com/RohanTyagi7/4828-Dashboard/tree/main)

</td>
</tr>
</table>

## Robotics and fabrication

<p>
<a href="assets/automaker.webp"><img src="assets/automaker.webp" width="49%" alt="AutoMaker field editor with a five-stop autonomous route drawn on the 2024 field"></a>
<a href="assets/rescout.webp"><img src="assets/rescout.webp" width="49%" alt="REScout on two phones, showing the scoring grid and the list of scouted teams"></a>
</p>

*AutoMaker’s route editor and REScout’s scoring grid.*

- **AutoMaker** (August–September 2024). I built a React field editor for placing targets, reordering stops and mirroring an autonomous route for the other alliance color. Programmers could export a routine from the editor. [Field editor](https://github.com/RohanTyagi7/AutoMaker/blob/main/src/App.jsx)
- **REScout** (March 2023). I built our mobile scouting app for the 2023 season. Scouts could put pit notes, cycle times and match observations side by side when discussing an alliance partner. [Analytics view](https://github.com/RohanTyagi7/REScout/blob/main/src/pages/Analytics.jsx)
- **FNCUnited** (July 2023–January 2024). A small team can struggle to spare a scout for every match. I led a collaboration across 20+ North Carolina FIRST teams with a Google developer so teams could pool observations. I wrote the FastAPI backend and contributed to the shared React and TypeScript frontend. [Scouting API](https://github.com/RohanTyagi7/FNCUnited/blob/main/main.py)

<details>
<summary><b>More robotics software: REMatchify, REAttend, RedRaiders</b></summary>

<a href="assets/rematchify.webp"><img src="assets/rematchify.webp" width="60%" alt="REMatchify schedule cards showing qualifying rounds and competing teams"></a>

- **REMatchify** (August 2023). I used OCR to turn a photo of a competition schedule into a match list that highlighted our team’s rounds. [Schedule parser](https://github.com/RohanTyagi7/rematch/blob/main/src/App.jsx)
- **REAttend** (November 2023). I built a Flask check-in tool that generated QR codes and recorded attendance at our team’s workshop meetings. [Check-in routes](https://github.com/RohanTyagi7/REAttend/blob/main/main.py)
- **RedRaiders autonomous routines** (December 2023). I drafted two scoring routines and changed the sequence so the robot retracted its arm before driving. [My code change](https://github.com/sdas44/RedRaiders/commit/e8c256a73a27)

</details>

<p>
<a href="assets/robot-field.webp"><img src="assets/robot-field.webp" width="49%" alt="RoboEagles robot 4828 competing on a FIRST field"></a>
<a href="assets/robot-cad.webp"><img src="assets/robot-cad.webp" width="49%" alt="CAD rendering of the blue-bumpered 4828 competition robot"></a>
</p>

*Team 4828 on the field and in CAD.*

- **RoboEagles competition robot** (May 2022–May 2025). As captain and mechanical lead, I led design and fabrication for our 125-pound robot and helped raise sponsor and grant support. We won a district event and qualified for Worlds. [Team 4828 competition record](https://www.thebluealliance.com/team/4828)
- **Science Olympiad engineering builds** (August 2021–May 2025). My 16.17-gram bridge held more than 15 kilograms at regionals. I also competed in Scrambler and Air Trajectory, earning first-place finishes in both.
- **Boilermaker Labs additive manufacturing** (January–February 2026). I helped Purdue Polytechnic students and teams get usable parts out of hundreds of prints, changing part orientation and slicer settings, removing supports and troubleshooting printers.

### Embedded systems

<a href="assets/safelife.webp"><img src="assets/safelife.webp" width="100%" alt="Two renders of the SafeLife wall sensor, one closed and one with the cover off to show four AA batteries"></a>

*SafeLife’s wall-mounted sensor, closed and with the cover off.*

<p>
<a href="assets/soap.webp"><img src="assets/soap.webp" width="49%" alt="Rendering of the SOAP collector floating at the waterline"></a>
<a href="assets/particl.webp"><img src="assets/particl.webp" width="49%" alt="Particl tracking-tag project wordmark"></a>
</p>

*SOAP’s floating collector and Particl’s project mark.*

- **SOAP (Search of Aquatic Pollution)** (November 2023–February 2024). I led the team building a solar-powered robot to find floating trash. We paired a Raspberry Pi and Arducam with YOLOv8 detection, onboard sensors and motion control. [Sensor code](https://github.com/RohanTyagi7/SOAP/blob/main/main.py)
- **SafeLife** (September 2025–January 2026). I co-developed a nonvisual sensor that can alert staff when someone may be unresponsive in a private space. I also worked on the product site and co-filed U.S. provisional patent application 63/907,043. [Product site and CAD models](https://github.com/RohanTyagi7/safelifeusa)
- **Damien Center bathroom emergency system** (August 2025–May 2026). As Purdue EPICS design lead, I worked with the Indianapolis center and led our multidisciplinary team through design reviews. The team produced a KiCad schematic and PCB layout. My Arduino changes are in the demo branch. [My Arduino commit](https://github.com/aamodsams/EPICS-SCAN-Damien-Center/commit/dc6fa5be3b0b6268ae18235e5420c44a0bd7cc9d)
- **Particl Bluetooth tracking tags** (November 2026–present). I’m evaluating BLE hardware, network compatibility and a gateway for businesses that lend equipment. I set size, cost and battery-life targets for the tag and use them to compare design options.

## Web and community

<p>
<a href="assets/scientail-web.webp"><img src="assets/scientail-web.webp" width="49%" alt="Scientail homepage with its illustrated science activity library"></a>
<a href="assets/scientail-workshop.webp"><img src="assets/scientail-workshop.webp" width="49%" alt="Students working on a hands-on activity at Scientail’s first event"></a>
</p>

*Scientail on the web and at a workshop.*

- **Scientail website** (December 2021–February 2022). I founded Scientail so families in Cary and Morrisville could try science activities at home. I coded the site with two teammates, focusing on the blog index and article layouts in HTML, CSS and JavaScript. We used Firebase for user input. [Website source](https://github.com/RohanTyagi7/Scientail)
- **Scientail hands-on STEM programs** (November 2021–May 2025). I organized library workshops and experiments-in-a-box. We published the instructions so a kid who liked making oobleck or launching a Newton’s rocket could do it again at home. [Activity collection](https://github.com/RohanTyagi7/Scientail/tree/main/Activities)

<details>
<summary><b>More community sites: Scientail checkout, Enloe Science Olympiad, RoboEagles</b></summary>

<a href="assets/enloe.webp"><img src="assets/enloe.webp" width="60%" alt="Enloe Science Olympiad team at the 2024 University of Pennsylvania tournament"></a>

- **Scientail checkout prototype** (May 2022). I explored how families could order an activity kit, building the browser checkout, Node server and PayPal integration. [Checkout source](https://github.com/RohanTyagi7/checkout-scientail)
- **Enloe Science Olympiad website** (April 2024). I made the navigation bar stay visible on long pages, updated the background styling and cleaned up page URLs in the team’s shared codebase. [My navigation change](https://github.com/enloescioly/enloescioly/commit/89a0fa151d1b)
- **RoboEagles team website** (team tenure, May 2022–May 2025). I built and maintained the team’s web presence so prospective members, parents and sponsors could find our seasons, outreach and contact information. [Team site](https://roboeagles.org/)

</details>

<p>
<a href="assets/bakery.webp"><img src="assets/bakery.webp" width="49%" alt="Neeta’s Bakery homepage with the line Tasty. Artisan. Eggless."></a>
<a href="assets/pricey.webp"><img src="assets/pricey.webp" width="49%" alt="Pricey grocery comparison app landing screen"></a>
</p>

*Neeta’s Bakery and Pricey.*

- **Neeta’s Bakery** (December 2023). I wrote an HTML storefront for a local bakery specializing in eggless sweets and baked goods. [Visit the site](https://neetabakes.vercel.app/)
- **Pricey** (November 2022–April 2023). I built a React grocery price-comparison app and a Flask service that looked up products across retailers using Beautiful Soup and Selenium. [Price collection code](https://github.com/RohanTyagi7/prices/blob/main/webscrape.py)

<details>
<summary><b>More apps and sites: Green Light, freelance work</b></summary>

<a href="assets/green-light.webp"><img src="assets/green-light.webp" width="60%" alt="Title card from the Green Light Android app demonstration"></a>

- **Green Light** (January–April 2022). Our four-person team built and tested an Android app for learner drivers entering their practice hours. I contributed trip calculations for our Ready, Set, App! entry. [Watch our demo](https://youtu.be/PC6A35KGx3Q)
- **Freelance community websites** (December 2021–December 2023). I built pro bono HTML, CSS and JavaScript sites for local organizations. Scientail and Neeta’s Bakery are two examples of that work.

</details>

## Data and software

<p>
<a href="assets/fish.webp"><img src="assets/fish.webp" width="49%" alt="Seven small charts of fish height against length, each highlighting one species"></a>
<a href="assets/knn.webp"><img src="assets/knn.webp" width="49%" alt="Per-digit KNN accuracy under clean, poisoned and denoised training conditions"></a>
</p>

*Fish measurements by species, alongside our ECE team’s comparison of KNN accuracy by digit.*

- **Handwritten digit recognition** (December 2026). For Purdue ECE 20875, I implemented the k-nearest-neighbors evaluation and added tests with denoised training data. Looking at each digit separately let us see differences an overall accuracy score hid. [My denoising comparison](https://github.com/sdas44/20875miniproject/commit/b7b49125db08)
- **Fish species identification** (February–March 2025). I explored whether measurements could help flag mislabeled seafood. I used Python to compare length, height, weight and width across species and visualize where their measurements overlap.

<details>
<summary><b>More data and software: Census, crash data, face recognition, two Python games</b></summary>

- **U.S. Census grouping analysis** (May 2025). I removed geographic identifiers from Census tract data and trained a decision tree to predict region from demographic and economic features. I used cross-validation and feature rankings to examine what the model picked up.
- **Monroe County crash visualization** (December 2024). I wrote a pandas, NumPy and Matplotlib analysis that turned county crash records into six panels showing annual counts, collision types and injury patterns. [Open the six-panel figure](assets/crashes.webp)
- **Face detection and recognition (ENGR 133)** (November–December 2025). I prototyped a webcam intruder alert in Python. OpenCV captured enrollment footage, InsightFace generated embeddings and cosine similarity determined whether a live face matched the enrolled user.
- **DigiPoke** (September 2024). I wrote a command-line game with fight, heal and evolve actions. An evolved creature inherits from the original class and changes which moves the player can use.
- **Bohemian Schneider card game** (October 2024). I adapted a classroom template into a playable Python card game, using separate classes for the deck, cards and each player’s hand.

</details>

## Technology and public policy

- **Illinois license plate reader safeguards** (October 2026–present). I’m researching how Illinois can enforce limits on cross-state plate searches while keeping legitimate investigations practical. I’m examining what an audit can establish about who requested a search, why they ran it and who received the results. The paper was accepted for presentation at the Pi Sigma Alpha National Student Research Conference. Revisions are ongoing.
- **LOCAL AI municipal governance research** (September 2026–present). At Purdue’s Governance and Responsible AI Lab, I use official city and county records to identify who oversees technology. I document the differences among CIOs, CTOs and equivalent IT leads so the research team can compare jurisdictions consistently.

### North Carolina Governor’s Office

*COO Delivery Team / May–July 2026. These projects used confidential agency records and preliminary analyses.*

- **First-year workplan for a new state office.** I authored the FY 2026–27 workplan for the Department of Adult Correction’s newly established Office of Performance Improvement and Efficiency. Conversations with the department’s deputy secretary for improvement and efficiency and deputy chiefs in the Governor’s Office helped shape its first workforce-planning and reporting priorities.
- **Correctional officer staffing pilots.** I built statistical models to validate staffing pilots, developed facility-level business cases and briefed the Department of Adult Correction secretary and Governor’s Office staff on the findings.
- **State procurement review.** I reviewed thousands of state contracts and identified an estimated $20–30 million in potential savings for leadership to investigate.
- **Re-entry identification workflow.** I examined how correction and motor-vehicle records could be linked to help people obtain identification as they re-entered the community, then estimated the time the revised process could save.
- **State AI policy tracking.** I tracked legislation addressing harms from AI, including synthetic abuse imagery and mental-health risks, for the Governor’s Office’s internal policy work.

## Entrepreneurship at Purdue

At The Anvil, I want a founder looking for a first engineer to meet the student who would love that job. Sometimes my part is recruiting a company to campus. Other times it’s making sure a student can walk in, put their name down and pitch that night.

<a href="assets/anvil.webp"><img src="assets/anvil.webp" width="100%" alt="Posters for Pitch Night and the Startup Roundtable beside the Spring Startup Showcase event card"></a>

*Pitch Night, the January Roundtable and the spring Showcase.*

- **Purdue Startup Roundtable** (planning since September 2026). I lead company outreach for the January 2027 startup career fair, working directly with founders and investor networks toward a target of 30 employers.
- **Founder mentorship and The Boiler fellowship** (active December 2026). I mentor undergraduate and master’s student founders working on hard tech, software, data tools and AI applications. Those conversations are shaping an eight-week spring fellowship we’re planning.
- **Rho Pitch Night** (November 2026). I organized an open-draw pitch night with Rho. Students could put their names in at the door and pitch to our judges that evening. We had 68 attendees, our largest pitch night since before COVID-19. [Event page](https://www.anvilstartups.com/e/pitch-night-nov)
- **Startup Showcase and FORGE** (April and November–December 2026). I helped run the spring Showcase at Rawls Hall, which listed 20 student founders and recorded 61 attendees. In the fall I organized FORGE programming, including a founder Q&A with Adam Andres at The HIVE. [Spring Showcase](https://luma.com/nbwgrv7i) / [FORGE with Adam Andres](https://www.anvilstartups.com/e/the-forge-x-adam-andres)
