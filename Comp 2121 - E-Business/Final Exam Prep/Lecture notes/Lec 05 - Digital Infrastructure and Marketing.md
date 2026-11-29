# Lec 05 - Digital Infrastructure and Marketing

Source: "Lec 5 - Marketing Concepts & Communications 2026" (36 slides) and the Lec 12 review recording.
★ = the lecturer named this item in the review session. Slide numbers are in brackets.

## Exam relevance

- **Multiple choice.** The lecturer drafts about 10 MC per lecture and picks a few, so expect roughly 3 of the 20 MC from here. He said the starred slides are the ones most likely to appear.
- **Long questions.** No long question is built directly on this lecture. It supports two of them:
  - Business Model Canvas: the *Channels* and *Customer Relationships* blocks. In the review he said the business model and "how to contact the channel to a customer" are "interrelated" with digital marketing.
  - Any part that asks you to set an objective: use a SMART objective.
- **Tutorial of this week** was the Value Proposition Canvas fit tables (pains vs pain relievers, gains vs gain creators, customer jobs vs products and services). That is covered in the Lec 02 notes.
- ★ items from the review: the five infrastructure components and the five layers, ISP / URL / domain name, lifetime value and ERP, elements of infrastructure, SaaS benefits and challenges, open-source advantages and disadvantages, the marketing definition, marketing in digital channels, what is new in online marketing, the four features of online marketing, the five elements of the marketing plan and the roadmap, the three operational processes, digital marketing planning (situation to control), situation analysis, SMART objectives.

## The big picture

The lecture has two halves. The first half is about the "plumbing" a digital business needs: hardware, networks, software and data, and the management decisions around them (where to host, buy or rent software, open source or commercial). The second half is about marketing: what marketing is, how online marketing differs from traditional marketing, how to measure it, and how to plan it. The planning part gives you three lists to memorise: three operational processes (acquire, convert, retain), six planning stages (situation, objectives, strategy, tactics, action, control) and five letters for a good objective (SMART).

---

## Part A - Infrastructure

### 1. E-commerce infrastructure (slides 4-5)

**Plain English.** E-commerce runs on many technologies, not only "the Internet". The Internet is just the latest step in how companies use computers.

**Slide list - key technologies** (slide 4). The Internet and the Web are central. Other key technologies:

- Cloud computing
- Desktop and mobile devices (smartphones, tablets)
- Local area networks (LANs)
- Relational and non-relational databases
- Client/server computing
- Data mining
- Fiber-optic switches

**These technologies support business applications such as:**

- Enterprise-wide information systems
- Supply chain management systems
- Manufacturing resource planning systems
- Customer relationship management systems

**To understand e-commerce you need to know about** (slide 5):

| Topic | Slide examples |
|---|---|
| Packet-switched communications | - |
| Protocols | TCP/IP |
| Client/server and cloud computing | - |
| Mobile digital platforms | - |
| Web servers | - |
| Web technologies | HTML5, CSS |
| Client-side programming tools | Flash, JavaScript |
| Server-side programming tools | Java, PHP, Ruby on Rails, ColdFusion |

**Exam trap.** Client-side tools run in the user's browser (JavaScript). Server-side tools run on the web server (Java, PHP, Ruby on Rails, ColdFusion). An MC can ask you to pick the odd one out.

### 2. What digital business infrastructure is (slide 6)

**Slide definition.** Digital business infrastructure includes hardware like servers, computers and mobile devices. It also includes the network that connects this hardware and the software that provides services. Infrastructure covers how networks, hardware and software are set up and where they are located. It also includes how data and documents are shared through applications.

**Short version to memorise:** hardware + network + software, plus how they are set up, where they sit, and how data is shared.

### 3. Key management issues (slide 7)

These are the questions a manager must answer about infrastructure.

| Main issue | Detail from the slide |
|---|---|
| Which digital access platforms should we support? | Mobile platforms such as smartphones lead in importance. Other data exchange methods between services, such as feeds and APIs, also need to be considered. |
| Setup and selection of services for a new digital service | Managers select a platform, suppliers and models for access and data storage. |
| How do we achieve quality of service? | Requirements: business fit, security, speed, availability and level of errors. |
| Where do we host applications? | Internal or external sourcing and hosting. |
| Application integration | Integrate digital business solutions with legacy systems, partner systems, and B2B exchanges and intermediaries. |
| How do we publish and manage content and data quality? | Content and data must be up to date, accurate, easy to find and easy to interpret. |
| How do we manage employee access to the Internet? | Staff can waste time using the Internet or can act illegally. |
| How do we secure data? | Content and data can be deleted in error or maliciously. |

### 4. ★ The five-level infrastructure model (slide 8)

**Plain English.** Think of a digital business as a stack. At the bottom is hardware that stores data. Above it are the network, the system software, and at the top the applications people actually use. The slide gives this stack in **two different forms**. Learn both.

**Form 1 - the numbered list, "the information system function chain":**

| No. | Component | What it is | Slide's cross-reference |
|---|---|---|---|
| 1 | Storage / physical | Memory and disk hardware components | equivalent to Level IV |
| 2 | Processing | Computation and logic provided by the processor | occurs at Levels I and II |
| 3 | Infrastructure | The human and external interfaces and also the network, called "extrastructure" | Level III (the human or external interfaces are not shown there) |
| 4 | Application / content | The data processed by the application into information | Level V |
| 5 | Intelligence | Additional computer-based logic that transforms information to knowledge | Level I |

**Form 2 - the layer diagram (Roman numerals, top to bottom):**

| Level | Layer name | Slide examples |
|---|---|---|
| I | Digital business services - applications layer | CRM, supply chain management, data mining, content management systems |
| II | Systems software layer | Web browser and server software and standards, networking software and database management systems |
| III | Transport or network layer | Physical network and transport standards (TCP/IP) |
| IV | Storage / physical layer | Permanent magnetic storage on web servers, or optical backup, or temporary storage in memory (RAM) |
| V | Content and data layer | Web content for intranet, extranet and Internet sites, customers' data, transaction data, clickstream data |

**Exam trap.** The two orderings are different. In the list, item 1 is storage. In the diagram, Level I is applications and storage is Level IV. If an MC says "Level III" it means the transport or network layer. If it says "the third component in the function chain" it means infrastructure. Read the wording.

**Quick matching practice:** CRM = Level I. Database management system = Level II. TCP/IP = Level III. RAM or disk = Level IV. Clickstream data = Level V.

### 5. How the Internet works (slide 9)

- The Internet connects millions of computers worldwide for communication.
- Data transfer happens through **requests from client computers and mobile devices to server computers**.
- Client computers connect to the Internet through local **Internet service providers (ISPs)**.
- Local ISPs link to larger ISPs, which connect to national and international infrastructure called **backbones**.
- Major backbones are managed by commercial organisations.
- Slide analogy: high-speed backbone links are like motorways. ISP-to-consumer links are like slow country roads.

### 6. ★ ISP, URL, domain names (slide 10)

The lecturer: "sometimes ask what is the ISP, URL, etcetera. This is some common name you need to understand."

| Term | Slide definition |
|---|---|
| Internet service provider (ISP) | A provider providing home or business users with a connection to access the Internet. They can also host web-based applications. |
| Uniform (universal) resource locator (URL) | A web address used to locate a web page on a web server. |
| Domain name registration | The process of reserving a unique web address that can be used to refer to the company website. |

The **domain name** is the address of the web server. It is usually the same as the company name. The **extension** shows its type.

**Generic top-level domains (gTLDs):**

| gTLD | Meaning on the slide | Slide example |
|---|---|---|
| .com | International or American company | www.amazon.com |
| .org | Not-for-profit organisations | www.greenpeace.org |
| .mobi | Sites configured for mobile phones | - |
| .net | Network provider | www.demon.net |
| .edu | Academic institution in the US | - |

**Country-code top-level domains (ccTLDs):**

| ccTLD | Meaning on the slide | Slide example |
|---|---|---|
| .co.uk | Company based in the UK | www.guardian.co.uk |
| .au, .ca, .de, .es, .fi, .fr, .it, .nl | Other countries (the slide notes the co.uk syntax is an anomaly) | - |
| .ac.uk | UK university or other higher education institution | www.cranfield.ac.uk |
| .org.uk | Not-for-profit organisation focusing on a single country | www.mencap.org.uk |

**Exam trap.** gTLD = type of organisation (.com, .org, .net, .edu, .mobi). ccTLD = country (.uk, .au, .de). `.edu` is US academic. `.ac.uk` is UK academic.

### 7. ★ Anatomy of a URL (slide 11)

**Plain English.** A URL is a standard way of addressing, like a postcode or zip code. It makes it easy to find a domain or a document on that domain.

The slide breaks down a Google Video address. Putting the listed parts together gives roughly:

`http://video.google.co.uk:80/videoplay?docid=7246927612831078230#00h02m30s`

| Part | Value in the slide example | Note from the slide |
|---|---|---|
| Protocol | http | Other protocols include https, ftp |
| Host or hostname | video.google.co.uk | - |
| Subdomain | video | - |
| Domain name | google.co.uk | - |
| Top-level domain (TLD) | uk | Also called a country-code TLD (ccTLD). For google.com the TLD would be com. |
| Second-level domain (SLD) | co.uk | - |
| Port | 80 | Default port for web servers. Not usually written when it is the default. |
| Path | /videoplay | Usually a file or location on the web server, e.g. /directory/file.html |
| URL parameter | docid, value 7246927612831078230 | A "name, value" pair. Parameters start with a question mark (?) and are separated by an ampersand (&). |
| Anchor or fragment | #00h02m30s | - |

**Exam trap.** Parameters start with `?` and are joined by `&`. The anchor or fragment starts with `#`. The hostname includes the subdomain. The domain name does not.

### 8. Application silos (slide 12)

**Plain English.** A silo is an isolated system. If marketing uses one system and finance another, and they do not talk to each other, the company has silos.

**Slide points:**

- Managing digital business applications means **delivering the right applications to all users**.
- Traditionally, businesses developed **application silos**, or isolated information systems.
- Silos can occur at **three levels**:
  1. Different technology architectures in different departments.
  2. Different applications and separate databases in each area.
  3. Different processes or activities in each functional area.
- **Causes:** decentralisation or poorly managed IT investments. Different departments choose different systems from various vendors.
- **Problems:** inefficient, and higher costs for purchasing, support and upgrades. Fragmented systems hinder decision-making and isolate departments. The problems affect both tactical and strategic business levels.

### 9. ★ Customer lifetime value and ERP (slide 13)

| Term | Slide meaning |
|---|---|
| Lifetime value | The total net benefit a customer provides over their relationship with a company. |
| Customer lifetime value (CLV) problem | Hard to calculate when data is fragmented across systems (e.g. marketing and finance). Fragmented applications make it hard to reconcile customer data. |
| Enterprise resource planning (ERP) | The integrated-system answer to silos. Slide vendors: SAP, PeopleSoft, Oracle. |

**What ERP does (slide):**

- Integrates major business functions: **production, distribution, sales, finance and HR**.
- Helps integrate business functions and supports supply chain and value chain integration.
- ERP vendors now position themselves as digital business solution providers.
- ERP focuses on **operational** integration. Other applications (business intelligence, knowledge management) support **tactical and strategic** decision-making.
- There is a debate over open-source technology versus proprietary systems.

**Exam trap.** ERP = operational integration. Business intelligence and knowledge management = tactical and strategic decisions. Do not swap them.

### 10. ★ Elements of digital business infrastructure (slide 14)

The diagram splits infrastructure into an external side and an internal side, each with its management issues.

| Side | Elements | Management issues |
|---|---|---|
| Management of external network (extranet / Internet) | Client applications; applications integration with partners and intermediaries | Service quality of client-side applications; external applications hosting?; integration with partner systems; quality of extranet / Internet connections through the ISP |
| Management of internal network (intranet) | Applications development; data management; applications server; legacy applications and data; web server; corporate database server | Platforms for applications development, content management and database management; quality of server-side applications (services, performance, availability, interface); integration of digital business and legacy systems; control applications to monitor service levels; quality of staff access to Internet and intranet services |

### 11. ★ SaaS - benefits and challenges (slide 15)

**Plain English.** Software as a Service means you rent software over the web instead of installing and running it yourself. You pay a subscription. The provider hosts it and updates it.

**Slide wording.** "Web services" or "Software as a Service (SaaS)" refers to a highly significant model for managing software and data within the digital business age. **The most obvious disadvantage is dependence on a third party to deliver services over the web.**

| Benefits of SaaS | Challenges of SaaS |
|---|---|
| Lower upfront costs | Data security and privacy concerns |
| Easy and quick deployment | Dependence on internet connectivity |
| Automatic updates and maintenance | Limited customization options |
| Scalability to meet business needs | Integration with existing systems |
| Accessible from anywhere | Potential downtime or service outages |
| Reduces need for in-house IT staff | Compliance with regulations |
| Subscription-based pricing | Vendor lock-in risk |
| Collaboration features for teams | Performance issues with large datasets |

**Lecturer's remark in the review.** With AI agents arriving, the SaaS business model "may be disrupted by AI", but you still need to know the benefits and challenges. He read the table as trade-offs: low price but data security is the challenge; easy and quick deployment but it depends on your connectivity; scalable but must integrate with existing systems; subscription pricing but vendor lock-in.

**Exam trap.** "Subscription-based pricing" is a benefit. "Vendor lock-in" is a challenge. "Scalability" is a benefit. "Limited customization" is a challenge.

### 12. ★ Open-source software - advantages and disadvantages (slide 16)

**Plain English.** Open-source software has code that anyone can read and change, and it is usually free to obtain (Linux is the slide's example). The slide gives each claim together with its counter-argument. An MC can ask for either side.

| Advantage | Counter-argument |
|---|---|
| 1. Effectively free to purchase | Cost of migration from existing systems may be high and includes costs of disruption and staff training |
| 2. Lower cost of maintenance since upgrades are free | No specific counter-argument, but see the disadvantages below |
| 3. Increased flexibility | Organizations with the resources can tailor the code. Frequent patches occur through collaborative development |

| Disadvantage | Counter-argument |
|---|---|
| 1. Has less functionality than commercial software | Simplicity leads to ease of use and fewer errors. Many functions are not used by the majority of users |
| 2. More likely to contain bugs than commercial software since not tested commercially | Evidence does not seem to suggest this is the case. The modular design needed by collaborative development lets problems be isolated and resolved |
| 3. Poor quality of support | Organizations with the resource can fix problems themselves since they have access to the code. Companies such as IBM and RedHat offer support for Linux for a fee. Finding skilled staff for emerging open-source technologies can be difficult |

**Exam trap.** "Free to purchase" does not mean free to adopt. Migration, disruption and training still cost money.

---

## Part B - Marketing

### 13. ★ What marketing is (slides 19-20)

**Slide definition (UK Chartered Institute of Marketing). Memorise it word for word:**

> Marketing is the management process responsible for **identifying, anticipating and satisfying** customer requirements **profitably**.

The definition puts the focus on the customer. The word "profitably" implies a link to other business operations.

**The same three verbs in digital channels (slide 20):**

| Verb | Question it raises online |
|---|---|
| Identifying | How can the Internet be used for marketing research to find out customers' needs and wants? |
| Anticipating | Anticipating the demand for digital services (the online revenue contribution) is key to governing the resource allocation to digital business. |
| Satisfying | How to achieve customer satisfaction through the digital channel: is the site easy to use, does it perform adequately, what is the standard of customer service, how are physical products dispatched? |

### 14. Who is online (slide 21)

- Before selling online, firms must understand the types of people online and how they behave.
- The focus is individual consumers (B2C), but many factors also apply to B2B because individuals make purchasing decisions in firms.
- The first principle of marketing and sales: **"know your customer."**
- Key questions: Who is online? Who shops online and why? What do they buy?
- Slide figures: over 3.6 billion people had Internet access in 2018. Over 5.3 billion by the end of 2023, according to the International Telecommunication Union (ITU).

### 15. ★ What is new in online marketing and advertising (slide 22)

| Area | Developments on the slide |
|---|---|
| Business | Online marketing and advertising spending keeps increasing while most traditional media was flat or declined. Mobile advertising is one of the fastest growing types and is now the platform for almost two-thirds of all digital advertising spending. Search engine marketing keeps its importance but its growth is slowing. Social and local marketing spending expand rapidly. Viewability issues and ad fraud raise concerns. Native advertising and other content marketing continue to rise. |
| Technology | Ad blocking software usage increases. Big data: online tracking produces oceans of data, challenging business analytics programs. Cloud computing makes rich marketing content and multi-channel, cross-platform marketing a reality. Programmatic advertising takes off. |
| Society | Targeted advertising based on behavioral tracking leads to growing privacy awareness and fears. |

**Term.** Programmatic advertising = an automated, technology-driven method of buying and selling display and video ads.

### 16. ★ Four features that distinguish online marketing (slide 23)

- Online and traditional marketing share the same main objective: **build customer relationships and achieve above-average returns**. Strong customer relationships help establish and strengthen the firm's brand.
- Online marketing differs because of the unique nature and capabilities of the Internet. It is:
  1. **More personalized**
  2. **More participatory**
  3. **More peer-to-peer**
  4. **More communal**
- Not all online marketing shows all four. The slide's example: untargeted online videos are similar to TV commercials.
- Effective online marketing typically incorporates all four.

**Explanation (to help you remember, not slide text).** Personalized = the message is tailored to you. Participatory = you can respond, comment and share. Peer-to-peer = customers talk to each other. Communal = it happens inside communities.

### 17. ★ Five elements of a multi-channel marketing plan and the roadmap (slides 24-25)

| Element | Roadmap description (slide 25) |
|---|---|
| Website | The central hub for a company's online presence and information. |
| Traditional online marketing | Search engine marketing, display ads, email campaigns and affiliate programs to attract customers online. |
| Social marketing | Uses social media platforms to engage with customers and promote the brand. |
| Mobile marketing | Targets users on smartphones and tablets through apps, SMS and mobile ads. |
| Offline marketing | Uses traditional channels like print, TV, radio and events to reach customers. |

**Strategic questions managers face (slide 24):** Where to focus first (website, blog, social media)? How to expand (social network presence, offline media)? Does the firm have resources for social media marketing?

**Integration challenge.** Coordinating different marketing platforms and teams into a **single, coherent branding message**. The risk is that different teams manage each platform separately, which leads to fragmented marketing efforts.

**Resource-allocation issues:**

- Each platform has different effectiveness metrics (Likes, clicks, impressions).
- Some platforms lack standardized, reliable metrics (social media).
- The value of Likes, clicks and impressions must be **linked to sales revenue**.
- Each platform has different costs for these metrics.
- Marketers must determine the worth of each metric to allocate resources effectively.

**Exam trap.** Email campaigns and search engine marketing belong to "traditional online marketing", not to "social" or "mobile". Print, TV, radio and events are "offline marketing", yet they are still one of the five elements of the plan.

### 18. Marketing metrics (slides 26-27)

Online marketing is still a small part of all marketing. People worry about how well online ads work and how to measure their costs and benefits.

**The ten metrics on slide 26:**

| Metric | Slide meaning |
|---|---|
| Impressions | The number of times an ad is shown |
| Click-through rate (CTR) | The percentage of people who see an ad and click on it |
| View-through rate (VTR) | The percentage of people who respond to an ad within 30 days |
| Hits | The number of requests a website server receives |
| Page views | The number of pages visitors look at on a website |
| Viewability rate | The percentage of ads that people actually see online |
| Unique visitors | The number of different people who visit a website |
| Loyalty | The percentage of buyers who come back in a year |
| Reach | The percentage of all possible customers who visit a website |
| Recency | The average number of days between visits to a website |

**Extra metrics in the slide 27 table:**

| Group | Metric | Meaning |
|---|---|---|
| Display / site | Stickiness (duration) | Average length of stay at a website |
| Display / site | Acquisition rate | Percentage of visitors who show interest by registering or visiting product pages |
| Display / site | Conversion rate | Percentage of visitors who become customers |
| Display / site | Browse-to-buy ratio | Ratio of items purchased to product views |
| Display / site | View-to-cart ratio | Ratio of "Add to cart" clicks to product views |
| Cart | Cart conversion rate | Ratio of actual orders to "Add to cart" clicks |
| Cart | Checkout conversion rate | Ratio of actual orders to checkouts started |
| Cart | Abandonment rate | Percentage of shoppers who begin a shopping cart purchase but leave without completing it |
| Cart | Retention rate | Percentage of existing customers who continue to buy on a regular basis (similar to loyalty) |
| Cart | Attrition rate | Percentage of customers who do not return during the next year after an initial purchase |
| Video ads | View time | How long the ad actually stays in view while it plays |
| Video ads | Completion rate | How many viewers watched the complete video |
| Video ads | Skip rate | How many viewers skipped the video |
| E-mail | Open rate | Percentage of recipients who open the e-mail and are exposed to the message |
| E-mail | Delivery rate | Percentage of recipients who received the e-mail |
| E-mail | Click-through rate (e-mail) | Percentage of recipients who clicked through to offers |
| E-mail | Bounce-back rate | Percentage of e-mails that could not be delivered |
| E-mail | Unsubscribe rate | Percentage of recipients who click unsubscribe |
| E-mail | Conversion rate (e-mail) | Percentage of recipients who actually buy |

**Exam traps.**

- CTR = clicked straight away. VTR = did not click straight away but responded or visited within 30 days.
- Hits = server requests. Page views = pages looked at. Unique visitors = different people.
- Impressions = the ad was shown (served). Viewability = the ad was actually seen.
- Retention and attrition are opposites. Delivery and bounce-back are opposites.
- Loyalty = buyers who return within a year. Recency = days between visits.

### 19. ★ The three operational processes of digital marketing (slides 28-29)

**Slide definitions. Memorise the three names in order.**

| Process | Slide definition | Activities under it (slide 29) |
|---|---|---|
| **Customer acquisition** | Attracting visitors to a website or promoting a brand by reaching customers via search engines or advertising on other sites | Search engine optimisation; pay-per-click search; partnerships / affiliates; online ads / sponsorship; email marketing; online PR; offline campaigns |
| **Customer conversion** | Engaging site visitors to achieve the outcomes the site owner seeks, such as leads, sales or browsing of other content | Proposition development; content creation; content management; merchandising; site usability and accessibility; design and development; customer service |
| **Customer retention and growth** | Encouraging repeat usage of digital channels and, for transactional sites, repeat sales | Proposition development; outbound communications; email marketing; customer management; touch strategy definition; loyalty programmes; personalisation |

**Supporting processes (slide 29):** performance improvement (management information, web analytics, customer analysis); design guidelines and operating procedures (e.g. social media marketing); technical infrastructure including service-level management.

**Management processes (slide 29):**

| Strategy and planning | Managing relationships |
|---|---|
| Creating the vision | Interfacing with senior management |
| Assessing technological innovation | Interfacing with marketing and corporate communications |
| Market analysis and competitor benchmarking | Interfacing with IT |
| Financial analysis and modelling | Staff development, education and retention |
| Defining the multichannel customer experience / managing customer information | Managing external relationships / vendor selection and management |
| Annual planning and budgeting | Managing improvement and change |
| IT project and campaign planning and management | |

**Exam trap.** SEO and pay-per-click are **acquisition** (they bring people in). Site usability and merchandising are **conversion** (they turn visitors into leads or sales). Loyalty programmes and personalisation are **retention and growth**. Email marketing appears under both acquisition and retention.

### 20. Where the digital marketing plan sits (slide 30)

The diagram shows a hierarchy:

Corporate (business) strategy → Marketing strategy → Plans for different markets or brands → Marketing communications plan → **Digital marketing plan**

The digital marketing plan is also linked sideways to the **digital business strategy** and the **IS/IT strategy**, which both come down from corporate strategy.

**Takeaway.** The digital marketing plan is not stand-alone. It follows from corporate and marketing strategy and must fit the digital business strategy and the IS/IT strategy.

### 21. ★ Digital marketing planning - six stages (slide 31)

The six initials spell SOSTAC, the common name for this planning sequence.

| Stage | Question it answers |
|---|---|
| **S**ituation | Where are we now? |
| **O**bjectives | Where do we want to be? |
| **S**trategy | How do we get there? |
| **T**actics | How exactly do we get there? |
| **A**ction | What is our plan? |
| **C**ontrol | Did we get there? |

**Exam trap.** Strategy = "how do we get there" (broad direction). Tactics = "how **exactly**" (the details). Action = the plan of who does what. Control = checking the result afterwards.

### 22. ★ Situation analysis (slide 32)

**Plain English.** Situation analysis is the "where are we now" stage. You look outside and inside the company before setting objectives.

**Inputs to the digital marketing plan in the diagram:**

| Input | What it gives the plan |
|---|---|
| Digital business strategy | Informs the online revenue contribution and the digital business objectives |
| Demand analysis | - |
| Competitor analysis | Differential advantage |
| Intermediary analysis | Channel restructuring |
| Opportunities + threats | - |
| SLEPT factors | Constraints |
| Resource analysis | Digital marketing budget, staff, channel partners |

**The digital marketing plan comprises (same slide):** situation analysis; digital marketing objectives; strategies for target markets; tactics for the marketing mix (**Product, Price, Place, Promotion**, where promotion is the communications mix); actions, control and monitoring.

### 23. Internal marketing audit (slide 33)

| Type of effectiveness | What you check |
|---|---|
| Business effectiveness | How the website helps make money and supports the company's goals. The costs of running and updating the site compared with the benefits. |
| Marketing effectiveness | Leads, sales, cost to get new customers, customer loyalty and brand engagement. Assess these for each product sold on the website and review how marketing strategies are used. |
| Internet effectiveness | Website usage data such as unique visitors and page views. Customer feedback (surveys, focus groups) on whether the site meets customer needs and offers good value. |

**Exam trap.** Unique visitors and page views = Internet effectiveness. Leads, sales and cost per new customer = marketing effectiveness. Money made versus cost of running the site = business effectiveness.

### 24. ★ SMART digital business objectives (slides 34-35)

| Letter | Meaning on the slide |
|---|---|
| **S**pecific | Clear and well-defined |
| **M**easurable | Can be tracked and measured |
| **A**chievable | Realistic and attainable |
| **R**elevant | Important to the business |
| **T**ime-bound | Has a deadline |

**Slide examples (all Hong Kong):**

| Goal | SMART objective from the slides |
|---|---|
| Increase online sales | "Grow online sales of our skincare products by 20% within 12 months through our Hong Kong e-commerce site." |
| Boost social media engagement | "Achieve a 30% increase in Instagram followers and engagement for our Hong Kong fashion brand by the end of Q4." |
| Improve website traffic | "Increase unique visitors to our Hong Kong travel blog by 15% over the next six months using targeted SEO strategies." |
| Enhance customer service response time | "Reduce average customer service response time on our Hong Kong food delivery app to under 2 hours within 3 months." |
| Expand market share | "Gain 5% more market share in the Hong Kong online electronics market by launching a new digital marketing campaign over the next year." |
| Expand customer base | Acquire 5,000 new registered users from Hong Kong for the mobile app within the next 6 months. |
| Boost digital payment adoption | Increase the proportion of transactions completed via digital wallets (AlipayHK, WeChat Pay HK, PayMe) to 60% of all online sales by March 2025. |
| Launch a new digital product | Launch a new mobile app for Hong Kong users and achieve 10,000 downloads within the first 3 months after launch. |
| Improve email conversion | Increase the email marketing campaign conversion rate to 8% among Hong Kong subscribers by the end of 2024. |

**How to test an objective in one line.** Look for a number (measurable), a deadline (time-bound) and a named product, channel or market (specific). "Increase sales" fails all three. "Grow online sales of skincare products by 20% within 12 months" passes.

**How to write one in an exam:** *verb + what + by how much + for which market or channel + by when*.

---

## Memory hooks

- **Function chain (list order):** Storage, Processing, Infrastructure, Application, Intelligence = "**S**ome **P**eople **I**nstall **A**pps **I**ntelligently".
- **Layers I to V:** Applications, Systems software, Transport, Storage, Content = "**A**ll **S**ystems **T**ravel on **S**tored **C**ontent".
- **Marketing definition:** I-A-S + P = Identify, Anticipate, Satisfy ... Profitably.
- **Four features:** three P's and a C = Personalized, Participatory, Peer-to-peer, Communal.
- **Five plan elements:** W-T-S-M-O = Website, Traditional online, Social, Mobile, Offline.
- **Three operational processes:** A-C-R = Acquire, Convert, Retain and grow. It follows a customer's life: get them, win them, keep them.
- **Planning:** SOSTAC = now, want, how, how exactly, plan, did we.
- **Objectives:** SMART.
- **Silos have three levels:** architectures, applications and databases, processes.
- **ERP integrates five functions:** production, distribution, sales, finance, HR.

## Check yourself

1. Give the five components of the "information system function chain" in list order.
2. In the layer diagram, which level is the transport or network layer, and what is the slide's example standard?
3. Which layer holds clickstream data and transaction data?
4. In the URL example, what are the subdomain, the domain name and the port?
5. Name three benefits and three challenges of SaaS. What is its "most obvious disadvantage"?
6. "Open-source software is effectively free to purchase." What is the counter-argument?
7. Write the CIM definition of marketing.
8. What four features distinguish online marketing from traditional channels?
9. Name the three operational processes of digital marketing. Under which one does search engine optimisation fall?
10. Match each question to its planning stage: "How exactly do we get there?" and "Did we get there?"

**Answers**

1. Storage/physical, processing, infrastructure, application/content, intelligence.
2. Level III. TCP/IP.
3. Level V, the content and data layer.
4. Subdomain: video. Domain name: google.co.uk. Port: 80 (the default port for web servers).
5. Benefits (any three): lower upfront costs, easy and quick deployment, automatic updates and maintenance, scalability, accessible from anywhere, less need for in-house IT staff, subscription-based pricing, collaboration features. Challenges (any three): data security and privacy, dependence on internet connectivity, limited customization, integration with existing systems, downtime or outages, regulatory compliance, vendor lock-in, performance with large datasets. Most obvious disadvantage: dependence on a third party to deliver services over the web.
6. The cost of migration from existing systems may be high and includes costs of disruption and staff training.
7. Marketing is the management process responsible for identifying, anticipating and satisfying customer requirements profitably.
8. More personalized, more participatory, more peer-to-peer, more communal.
9. Customer acquisition, customer conversion, customer retention and growth. SEO is acquisition.
10. "How exactly do we get there?" = Tactics. "Did we get there?" = Control.
