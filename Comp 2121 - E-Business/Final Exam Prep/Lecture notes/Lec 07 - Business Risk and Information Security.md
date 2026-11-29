# Lec 07 - Business Risk and Information Security

Source: Lec 7 slides (68 slides), the Lec 7 tutorial "Risk Assessment for e-Business" form, the 2025-26 paper Q23, and the Lec 12 review session. A star ★ marks what the lecturer pointed at in the review. "(slide n)" tells you where to look in the PDF.

## Exam relevance

| | |
|---|---|
| **Long question (20 marks)** | Very likely. In 2025-26, Q23 gave three B2C activities (payment processing, data privacy and cybersecurity, technical infrastructure) and a 3x3 risk matrix. You had to fill in risk description, likelihood, consequences and risk level, state your assumptions (10 marks), then propose mitigation measures (10 marks). In the review the lecturer said: you fill in the activity and hazard, estimate the likelihood, find the consequence, select the risk level, write the existing control measures, and decide "do you accept this risk or not". |
| **MC (a few of the 20)** | ★ types of e-business risk, ★ the risk management process and its order, ★ likelihood x consequence = level of risk, ★ ISO 27001 control numbers (14 domains merged into 4), ★ RPN = S x O x D with 1000 and 100, ★ SECURE, ★ the three conditions of "personal data" in the PDPO. FMEA: "maybe some multiple choice". |
| **Not examined** | The history of risk management (slides 4-6). The lecturer: "history is the past, you just have the idea". |
| **Low priority** | The many standards' diagrams (ISO 14971, ICH Q9), the scholars, the BS 31100 tool list. Know what each is in one line. |

## The big picture

Running a business online exposes it to things that can go wrong: hackers, leaks of customer data, a crashed website, fines, bad publicity. **Risk management** is the routine for dealing with that. You say what you are protecting, list what could go wrong, judge how likely and how bad each one is, decide which ones are unacceptable, and do something about those. Every standard in this lecture (AS/NZS 4360, ISO 27005, ISO 31000 and so on) is the same routine with different labels. **Information security** applies the routine to information. ISO 27001 is its management standard and FMEA with the RPN number is one way to score the risks. The **PDPO** is the Hong Kong law that says how personal data must be handled.

---

## 1. What are e-business risks? ★ (slide 3)

**Plain meaning.** Anything uncertain that can hurt a business because it operates online.

**Slide definition.** E-business risk refers to the potential threats, vulnerabilities and uncertainties that organizations face when conducting business activities electronically, especially over the internet. These risks can impact the **confidentiality, integrity, availability** and overall success of online business operations.

**The seven types** (memorise the names and one example each):

| Type | What it is (slide wording) | Quick example |
|---|---|---|
| **Security** | Hacking, data breaches, malware, unauthorized access to sensitive information | An attacker breaks into the customer database |
| **Privacy** | Exposure or misuse of customers' personal and financial data | Addresses and card details leaked or sold |
| **Operational** | System failures, website downtime, disruptions in online services that affect business continuity | The site crashes on a big sale day |
| **Legal and regulatory** | Non-compliance with laws and regulations (GDPR, copyright, consumer protection) leading to fines and legal action | Breaking a privacy law |
| **Reputational** | Negative publicity from security breaches, poor customer service or unethical practices | A breach is reported in the news and customers leave |
| **Financial** | Losses due to fraud, payment processing errors or failed transactions | Fraudulent orders and chargebacks |
| **Strategic** | Poor e-business strategies, such as investing in the wrong technology or failing to adapt to market changes | Betting on a platform nobody adopts |

**Why it matters (slide 3).** Online operations are exposed to a wide range of threats that can quickly escalate and cause significant harm to finances, reputation and customer trust.

> **Exam trap.** Security is about someone breaking in. Privacy is about what happens to personal data. One incident can be both: a hack (security) that leaks customer records (privacy), brings a fine (legal) and bad press (reputational). In a long answer, naming several types for one hazard shows understanding.

## 2. History (slides 4-6) - not examined

Risk management is recognised as an integral part of good management practice. The earliest national standard is **AS/NZS 4360:1995** (Australia / New Zealand). That is all you need.

## 3. The standards and scholars reviewed (slide 7)

Standards: AS/NZS 4360:1999; AIRMIC, ALARM, IRM: 2002; ISO 27005:2008; BS 31100:2008; ISO 31000:2009. Scholars: Humphreys (2008), Misra et al. (2007), Tsohou et al. (2006), Baskerville (1991). The lecture's point is that they all share the same skeleton.

## 4. AS/NZS 4360 - the foundation process ★ (slides 8-9)

**Plain meaning.** This is the master recipe. The lecturer called it "the most foundational one".

**Objective (slide 8).** To provide a generic framework for establishing the context, identification, analysis, evaluation, treatment, monitoring and communication of risk.

**The process (slide 9).** Five steps down the middle, with two activities that run alongside all of them:

```
                 +---------------------------+
                 | 1. Establish the context  |
 Communicate     +---------------------------+     Monitor
 and consult <-->| 2. Identify risks         |<--> and review
 (alongside      +---------------------------+     (alongside
  every step)    | 3. Analyse risks          |  \   every step)
                 +---------------------------+   > "Assess risks"
                 | 4. Evaluate risks         |  /
                 +---------------------------+
                 | 5. Treat risks            |
                 +---------------------------+
```

| Step | What you do | In an e-business |
|---|---|---|
| Establish the context | Say what is being assessed and what matters | "Our B2C shop: website, payment, customer data" |
| Identify risks | List what could go wrong | Card fraud, data breach, server outage |
| Analyse risks | Estimate likelihood and consequence | "Likely" and "Harmful" |
| Evaluate risks | Compare with what is acceptable and rank | "Moderate: needs monitoring" |
| Treat risks | Choose and apply measures | Add two-factor authentication |
| Communicate and consult | Keep stakeholders informed, all the way through | Report to management and staff |
| Monitor and review | Check that it still works, all the way through | Review incidents every quarter |

> **Exam trap.** "Assess risks" is not a sixth step. It is the name for **analyse + evaluate** together (the grey box on the slide). In the other standards "risk assessment" also includes identification.

## 5. Appendix E - turning words into a risk level ★ (slides 10-11)

**Plain meaning.** You do not need numbers. You pick a word for how bad (consequence) and a word for how often (likelihood), then read the risk level from a table. The lecturer: "you can identify your level of risk based on consequences and likelihood".

**Table E1 - Qualitative measures of consequence or impact**

| Level | Descriptor | Example detail description |
|---|---|---|
| 1 | Insignificant | No injuries, low financial loss |
| 2 | Minor | First aid treatment, on-site release immediately contained, medium financial loss |
| 3 | Moderate | Medical treatment required, on-site release contained with outside assistance, high financial loss |
| 4 | Major | Extensive injuries, loss of production capability, off-site release with no detrimental effects, major financial loss |
| 5 | Catastrophic | Death, toxic release off-site with detrimental effect, huge financial loss |

**Table E2 - Qualitative measures of likelihood**

| Level | Descriptor | Description |
|---|---|---|
| A | Almost certain | Is expected to occur in most circumstances |
| B | Likely | Will probably occur in most circumstances |
| C | Possible | Might occur at some time |
| D | Unlikely | Could occur at some time |
| E | Rare | May occur only in exceptional circumstances |

(The matrix on slide 11 labels row C "moderate". It is the same level.)

**Table E3 - Qualitative risk analysis matrix: level of risk**

| Likelihood | 1 Insignificant | 2 Minor | 3 Moderate | 4 Major | 5 Catastrophic |
|---|:-:|:-:|:-:|:-:|:-:|
| **A** (almost certain) | H | H | E | E | E |
| **B** (likely) | M | H | H | E | E |
| **C** (moderate) | L | M | H | E | E |
| **D** (unlikely) | L | L | M | H | E |
| **E** (rare) | L | L | M | H | H |

**Legend.** **E**: extreme risk; immediate action required. **H**: high risk; senior management attention needed. **M**: moderate risk; management responsibility must be specified. **L**: low risk; manage by routine procedures.

The slide notes say the tables should be tailored to the organization. That is why the tutorial and the exam use a smaller 3x3 version (section 20).

> **Exam trap.** The words differ between tables. Appendix E uses Insignificant to Catastrophic and Almost certain to Rare. The tutorial and the 2025-26 paper use Slightly harmful / Harmful / Extremely harmful and Unlikely / Likely / Frequent. Always use the words of the table printed in the question.

## 6. AIRMIC, ALARM, IRM: 2002 (slides 12-14)

In 2002 three UK bodies (the Institute of Risk Management, the Association of Insurance and Risk Managers, and ALARM, the National Forum for Risk Management in the Public Sector) wrote a risk management standard together. It **enriched the AS/NZS 4360 framework**.

**Its process (slide 13):** the organisation's strategic objectives -> risk assessment (risk analysis = risk identification, risk description, risk estimation; then risk evaluation) -> risk reporting (threats and opportunities) -> decision -> risk treatment -> residual risk reporting -> monitoring. "Modification" loops back on one side and "formal audit" checks on the other.

**Risk description table (slide 14)** - nine things to write down about each risk:

| # | Item | Content |
|---|---|---|
| 1 | Name of risk | |
| 2 | Scope of risk | Qualitative description of the events, their size, type, number and dependencies |
| 3 | Nature of risk | E.g. strategic, operational, financial, knowledge or compliance |
| 4 | Stakeholders | Stakeholders and their expectations |
| 5 | Quantification of risk | Significance and probability |
| 6 | Risk tolerance / appetite | Loss potential and financial impact; value at risk; probability and size of potential losses/gains; objective(s) for control of the risk and desired level of performance |
| 7 | Risk treatment and control mechanisms | Primary means by which the risk is currently managed; levels of confidence in existing control; protocols for monitoring and review |
| 8 | Potential action for improvement | Recommendations to reduce risk |
| 9 | Strategy and policy developments | The function responsible for developing strategy and policy |

Notice how close this is to the columns of the tutorial form: hazard, existing control, rating, recommended action, action by.

## 7. Industry-specific standards (slides 15-22)

| Industry | Risk standard | Required by |
|---|---|---|
| Information security | **ISO 27005:2008** - information security risk management | **ISO 27001** requires risk assessment |
| Medical devices | **ISO 14971:2007** - application of risk management to medical devices | ISO 13485 requires risk assessment |
| Pharmaceutical | **ICH Q9** - quality risk management | European Medicines Agency inspections (EMEA) require risk management |

**What they share (slide 22):** the basic framework of the risk management process, plus industry-specific requirements.

**ISO 27005 process (slide 16).** Context establishment -> risk assessment (risk analysis = risk identification + risk estimation; then risk evaluation) -> decision point 1: is the assessment satisfactory? -> risk treatment -> decision point 2: is the treatment satisfactory? -> risk acceptance. Risk communication and risk monitoring and review run alongside.

**ISO 27005 mapped to Plan-Do-Check-Act (slide 17).** PDCA and the ISMS standard ISO/IEC 27001:2005 are the fundamentals.

| Phase | Contains |
|---|---|
| **Plan** | Establishing the context, risk assessment, developing the risk treatment plan, risk acceptance |
| **Do** | Implementation of the risk treatment plan |
| **Check** | Continual monitoring and reviewing of risk |
| **Act** | Maintain and improve the information security risk management process |

**ISO 27005 qualitative matrices (slide 18), in words.** Two example tables give a risk score from 0 to 8.
- Table 1: rows are **asset value** (0 to 4). Columns are **likelihood of occurrence of the threat** (low, medium, high), each split by **ease of exploitation** (low, medium, high). A more valuable asset, a more likely threat and an easier exploit all push the score up.
- Table 2: rows are **business impact** (very low to very high). Columns are **likelihood of the incident scenario** (very low/very unlikely, low/unlikely, medium/possible, high/likely, very high/frequent). The score is again 0 to 8, lowest at very low/very low and highest at very high/very high.

**ISO 14971 (slide 20).** Risk analysis (intended use, hazards, estimation of risk) -> risk evaluation -> risk control -> evaluation of overall residual risk acceptability -> risk management report -> production and post-production information.

**ICH Q9 (slide 21).** Initiate -> risk assessment (identification, analysis, evaluation) -> risk control (risk reduction, risk acceptance) -> output -> risk review, with risk communication alongside.

You only need to recognise which industry each belongs to.

## 8. The four risk treatment options ★ (slide 19, ISO 27005)

**Plain meaning.** Once a risk is rated, there are only four things you can do with it. Use these words when you write "mitigation measures".

| Option | Slide definition | E-business example (own) |
|---|---|---|
| **Risk reduction** | The level of risk should be reduced through the selection of controls so that the residual risk can be re-assessed as being acceptable | Add two-factor login, encryption, fraud screening |
| **Risk retention** | The decision on retaining the risk without further action should be taken depending on risk evaluation | Accept rare, minor delivery delays and simply monitor |
| **Risk avoidance** | The activity or condition that gives rise to the particular risk should be avoided | Do not store card numbers at all; stop selling a risky product |
| **Risk transfer** | The risk should be transferred to another party that can most effectively manage the particular risk | Use a certified payment gateway; buy cyber insurance; outsource hosting to a cloud provider with a service agreement |

> **Exam trap.** Retention is a decision, not neglect. You keep the risk on purpose because it is low. Residual risk is what is left after reduction.

## 9. Approaches from scholars (slides 23-27)

| Scholar | Model |
|---|---|
| **Misra et al. (2007)** - four stages | (1) Identification of context: the target system is described and assets identified. (2) Identification of risks: threats, vulnerabilities and possible unwanted incidents (attacks). (3) Analysis and evaluation of risks: frequency of attacks and risk values, risks prioritised. (4) Identification and documentation of risk treatment: mitigation measures identified and documented. |
| **Tsohou et al. (2006)** - three stages | Initiation -> risk analysis (risk identification, risk estimation, risk evaluation) -> risk mitigation. Risk mitigation has three tasks: **Design** (security objectives, policies and processes), **Implement** (apply the selected controls), **Monitor** (ensure controls operate effectively and as intended). |
| **Humphreys (2008)** | An effective risk management system is an essential process in ISO/IEC 27001. Assessing risks means identifying the assets, the threats and the vulnerabilities, and calculating the level of risk. Process: assess the risks -> treat the risks -> select and implement controls -> monitor, re-assess and review risks. |

**Humphreys' formulas (slide 26):**

- **Risk of exposure (RE)** = likelihood of an insider threat exploiting the vulnerability / vulnerabilities of one or more of the organization's assets.
- **Level of risk (LR)** = RE x the consequences of this risk taking effect (the impact on the organization).

This is the same idea as the matrix: level of risk = likelihood x consequence.

## 10. ISO 31000:2009 (slides 28-29)

- An international standard for risk management, giving **principles and generic guidelines**.
- Usable by any public, private or community enterprise, association, group or individual.
- **Definition of risk: "effect of uncertainty on objectives".** Learn this phrase.

Three parts:

| Part | Content |
|---|---|
| **Principles** (clause 3) | Creates value; integral part of organizational processes; part of decision making; explicitly addresses uncertainty; systematic, structured and timely; based on the best available information; tailored; takes human and cultural factors into account; transparent and inclusive; dynamic, iterative and responsive to change; facilitates continual improvement |
| **Framework** (clause 4) | Mandate and commitment -> design of framework for managing risk -> implementing risk management -> monitoring and review of the framework -> continual improvement of the framework |
| **Process** (clause 5) | Establishing the context -> risk assessment (risk identification, risk analysis, risk evaluation) -> risk treatment, with communication and consultation and monitoring and review alongside |

> **Exam trap.** In ISO 31000, risk assessment = identification + analysis + evaluation (three things). The process is the same five boxes as AS/NZS 4360.

## 11. Risk management tools - BS 31100:2008 (slides 30-34)

BS 31100:2008 is "Risk Management - Code of Practice". Tools capture information in a consistent way, engage stakeholders and give more thorough and reliable analysis.

**Which tool helps with which stage (slides 31-32):**

| Used for | Tools |
|---|---|
| **Identification only** | Risk questionnaires; risk checklists / prompt lists; risk indicators; brainstorming ("thought shower") events; interviews and focus groups; "What if?" workshops; project profile model (PPM); risk taxonomy |
| **Identification + assessment** | Risk management workshop; nominal group technique; risk breakdown structure; Delphi technique; process mapping; cause-and-effect diagrams; risk mapping / risk profiling; scenario analysis / scenario planning / horizon scanning; **FMEA**; **PESTLE**; **SWOT**; risk register / database; gap analysis (Pareto analysis); stress testing |
| **Assessment only** | Probability trees; expected value method; flow charts, process maps and documentation; fault and event tree modelling; critical path analysis (CPA/CPM); portfolio analysis |
| **Identification + response** | Stakeholder engagement / matrices |
| **All three** | Hazard and operability study (HAZOPs) |

**The 13 selection criteria, in brief (slides 33-34).** Choose a tool by: the intended user or function and the desired output; the purpose of the activity; the stage of the activity; the user's competence and experience with the tool; the time available; the level of detail the sponsor requires; the use the outputs will be put to; the participants' familiarity with the tools; how far risk management is embedded in the organization; the participants' willingness to use the tools; the availability of information or data; the user's ability to understand the benefits; and the ease of use, suitability, cost and applicability of the tools.

**Two worked applications on the slides.** Slide 35: an OHSAS 18001 (safety) risk assessment in a laboratory, using AS/NZS 4360:1999 and Appendix E. Slide 36: an ISO 27001 risk assessment using an FMEA form (section 16).

## 12. Conclusion of the risk part (slide 37)

Two key elements are common to the different risk management models:

1. the **PDCA framework**; and
2. the **four key stages** (Misra et al., 2007): identification of context; identification of risks; analysis and evaluation of risks; identification and documentation of risk treatment.

ISO 31000 includes both. Selecting appropriate tools matters. Slide 38 adds a quality thought: quality comes from sufficient risk management (Deming, *Out of the Crisis*).

## 13. Hacker attack cases (slides 39-41) - context only

- **Hong Kong College of Technology.** A ransomware attack in late February (reported May 2024): internal documents stolen and encrypted, personal details of more than 8,000 students reportedly posted on the dark web. The college teaches a government-subsidized Higher Diploma in Cybersecurity.
- **DeepSeek.** After launch the attacks escalated over three phases shown left to right on the slide: suspected HTTP proxy attacks; then SSDP and NTP reflection amplification with a few HTTP proxy attacks; then a sharp rise in application-layer attacks that simulate normal user behaviour. Brute-force password attacks and two Mirai-variant botnets (HailBot and RapperBot) joined in. The slide calls the response the "83-hour defense battle". The attack ended on 1 February 2025 with 97.2% of malicious traffic blocked. The defence was shared: AI-forged "bait servers" drew off about 40% of the attack traffic and a cloud anti-attack system cleaned traffic.

Use these as examples of security, privacy, operational and reputational risk.

## 14. Information security and the ISMS ★ (slide 42)

**Plain meaning.** Information is a business asset like money or equipment, so it needs protecting.

**Definitions to memorise:**

- **Information security** means preservation of **confidentiality, integrity and availability** of information. In addition, other properties such as **authenticity, accountability, non-repudiation and reliability** can also be involved.
- **Information Security Management System (ISMS)** is a part of the overall management system, based on a **business risk approach**, to establish, implement, operate, monitor, review, maintain and improve information security.

| Property | Plain meaning (own explanation) |
|---|---|
| Confidentiality | Only authorised people can see it |
| Integrity | It is accurate and has not been altered |
| Availability | It is there when needed |
| Authenticity | It really comes from who it claims to |
| Accountability | Actions can be traced to a person |
| Non-repudiation | A person cannot deny what they did |
| Reliability | It behaves consistently as intended |

## 15. ISO 27001 ★ (slides 43-48)

**What it is.** The standard for an ISMS. It protects confidentiality, integrity and availability, and compliance can reduce security threats from a wide range of sources.

**Family history (slide 44).** Code of practice: BS 7799-1:1995 -> ISO 17799:2000 -> ISO 17799:2005. ISMS specification: BS 7799-2:2002 -> **ISO 27001:2005** -> **ISO 27001:2013** -> **ISO 27001:2022**. Annex A of ISO 27001 holds the controls.

**The numbers (slide 45) - a classic MC:**

| Version | Sections (domains) in Annex A | Controls in Annex A |
|---|:-:|:-:|
| 2005 | 11 | 133 |
| 2013 | 14 | 114 |
| **2022** | **4** | **93** |

**The four 2022 themes (slide 47).** The lecturer: the 14 domains were "consolidated" into four.

| Clause | Theme | Controls |
|---|---|:-:|
| A.5 | **Organizational** controls | 37 |
| A.6 | **People** controls | 8 |
| A.7 | **Physical** controls | 14 |
| A.8 | **Technological** controls | 34 |
| | Total | **93** |

**The 14 domains of 2013 (slides 46-47), for recognition:** A.5 information security policies; A.6 organization of information security; A.7 human resource security; A.8 asset management; A.9 access control; A.10 cryptography; A.11 physical and environmental security; A.12 operations security; A.13 communications security; A.14 system acquisition, development and maintenance; A.15 supplier relationships; A.16 information security incident management; A.17 information security aspects of business continuity management; A.18 compliance.

**ISMS model (slide 48) = PDCA.** Plan: establish the ISMS. Do: implement and operate the ISMS. Check: monitor and review the ISMS. Act: maintain and improve the ISMS. Input: interested parties' information security requirements and expectations. Output: managed information security.

> **Exam trap.** Fewer controls does not mean weaker. The controls were merged and reorganised. Also watch the direction: 133 -> 114 -> 93 controls, but 11 -> 14 -> 4 sections.

## 16. FMEA-based information security risk assessment ★ (slides 50-56)

**Plain meaning.** FMEA = Failure Mode and Effects Analysis. For each way something can fail you score how bad, how often and how hard to notice, multiply the three, and fix the biggest numbers first.

**The InfoSec FMEA Circle (slide 50)** combines three things: **PDCA** (ISO 9001:2008, ISO 27001:2005) + the **risk management process** (AS/NZS 4360:1999, ISO 27005:2008, ISO 31000:2009) + **FMEA** (IEC 60812).

**The circle's four steps (slides 51, 52, 55):**

| PDCA step | Risk step | What you do |
|---|---|---|
| **Plan** | Establish the context | Select the information security component to analyse; select the control point in the information flow process; select the potential failure mode |
| **Do** | Identify and analyse risks | Identify the effect of the failure mode; determine the **severity** of the effect; identify the potential causes; estimate the frequency or probability of **occurrence**; evaluate the ability to **detect** the failure mode; calculate the **RPN** |
| **Check** | Evaluate risks | Does the RPN warrant action (is the risk acceptable)? If not, propose mitigation, corrective actions or compensating provisions and name the responsible personnel |
| **Act** | Treat and review risks | Document notes, recommendations and actions; make improvements; run the circle again until the risk is acceptable |

**Columns of the InfoSec FMEA form (slide 36):** A clause no.; B process function / requirement; C potential failure mode; D potential effect of failure; **E severity of the effect**; F class and asset; G potential cause / mechanism of failure; **H probability of occurrence**; I current process control (prevention); J current process control (detection); **K detectability of potential failure mode**; **L risk priority number (RPN)**; M recommended action; N responsibility and target date; O action result. So L = E x H x K.

### Risk Priority Number ★ (slides 54-55)

**RPN = Severity (S) x Occurrence (O) x Detectability (D)**

- Each factor is ranked from 1 to 10, so the **highest RPN is 1000** (10 x 10 x 10).
- The **acceptable level is set to 100**, which is 10% of the maximum.
- RPN is calculated for each potential failure mode. The failure mode with the highest RPN is the most important.

**Decisions:**

| Situation | What to do |
|---|---|
| RPN > acceptable level | Perform recommended actions for control |
| RPN < acceptable level | Management acknowledges the risk and accepts it |
| RPN > acceptable level but the cost to avoid it is too high | Some structural change may be required to mitigate while keeping the cost acceptable |
| After rating (Act step) | Every item over 100 goes into a **Risk Treatment Plan (RTP)** for follow-up. The acceptable level itself is part of continual improvement. |

**The lecturer's explanation of detectability.** Ordinary risk assessment uses only two factors, severity and occurrence, which are the same as consequence and probability. FMEA adds the third. If the system **automatically detects** or tracks an intruder's behaviour, the detectability risk is **low**. If detection depends on a **manual human check**, the detectability risk is **high**.

**Mini example (own illustration).** Failure mode: customer passwords stolen from the database. S = 8, O = 5, D = 4 (some automatic monitoring). RPN = 8 x 5 x 4 = **160**. That is over 100, so it needs a treatment plan. After adding password hashing and intrusion alerts: S = 8, O = 3, D = 2, RPN = **48**, now acceptable.

> **Exam trap.** A high D number means **hard** to detect, which is worse. People often read it backwards. Also remember that FMEA has three factors while the risk matrix has two.

**Implementation (slide 56).** The circle is run again and again across each operational information flow, on top of the ISO 27001 controls, so the information security level keeps rising.

## 17. SECURE ★ (slide 57)

"SECURE" is the key to implementing an ISMS.

| Letter | Stands for | By / meaning |
|---|---|---|
| **S** | **Standardization** | IT security policy, organization structure, manual and SOA |
| **E** | **Effectiveness** | Process and procedure |
| **C** | **Clearance** | Clean database / user account records; review regularly and systematically |
| **U** | **Unique identification** | Unique identity of each authorised user, for traceability |
| **R** | **Recovery** | Disaster recovery site and business continuity plan |
| **E** | **Efficiency** | Sustainable discipline, continuous improvement |

> **Exam trap.** The first E is Effectiveness and the last E is Efficiency. C is Clearance, not confidentiality.

## 18. The Personal Data (Privacy) Ordinance - PDPO ★ (slides 58-67)

**Plain meaning.** Hong Kong's privacy law. The lecturer said PDPO points may appear in MC.

**Key facts (slides 58-59):**

- Personal Data (Privacy) Ordinance, **Cap 486**.
- **Passed in 1995**; took effect from **December 1996** (except certain provisions). One of Asia's longest-standing comprehensive data protection laws.
- Origin: the August 1994 Law Reform Commission report, which recommended a law based on the **OECD Privacy Guidelines 1980**, to keep Hong Kong's status as an international trading centre and meet human rights treaty obligations.
- **2012** major amendments: **direct marketing** provisions and other additional protection.
- **2021** major amendments: to combat **doxxing**. Doxxing acts are criminalised. The Privacy Commissioner can issue cessation notices, conduct criminal investigations and institute prosecution.
- It established an independent authority, the **Privacy Commissioner for Personal Data**.
- It covers **both the public (government) and private sectors**.
- The **Data Protection Principles (DPPs)** outline how data users should collect, handle and use personal data.

### What is "personal data"? ★ (slides 60-61)

Personal data must satisfy **three conditions**:

1. It relates **directly or indirectly to a living individual**;
2. From it, it is **practicable for the identity of the individual to be directly or indirectly ascertained**; and
3. It is in a **form in which "access to" or "processing of" the data is practicable**.

The lecturer's point: the word **living** matters. If the person has passed away, the Ordinance cannot protect them. His example was online videos using famous people who have died.

> **Exam trap.** All three conditions must hold. An MC option that leaves out "living", or says the data must identify the person "directly" only, is wrong. "Directly **or indirectly**" appears in conditions 1 and 2.

### Direct marketing (slides 62-63)

- **Definition:** sending promotional information of goods or services, addressed to **specific persons by name**, by mail, fax, email or phone.
- A data user must **notify** the data subject of the **opt-out right** when first using their personal data in direct marketing. On receiving an opt-out request, the data user must **cease** using the data.
- **Regime after 2012 (slide 63).** A data user who intends to use personal data, or provide it to another person, for direct marketing must give **notification**: "prescribed information" plus a response channel through which the data subject may consent, in a form that is easily understandable. The data subject's **consent** should be given explicitly and voluntarily. "Consent" includes an indication of "no objection".

### Penalties (slides 64-65)

Slide 64, "Higher penalties for non-compliance", sits in the direct marketing part of the lecture:

| Offence | Maximum fine | Maximum imprisonment |
|---|---|---|
| Non-compliance | HK$500,000 | 3 years |
| Non-compliance where the personal data is provided to a third party for its use in direct marketing **in exchange for gain** | HK$1,000,000 | 5 years |

| Situation (slide 65) | Result |
|---|---|
| Contravention of a DPP | **Not an offence.** The Commissioner issues an enforcement notice directing the data user to remedy it |
| Non-compliance with an enforcement notice | An offence: fine of $50,000 and imprisonment for 2 years |
| Repeated non-compliance with an enforcement notice | Fine of $100,000 and imprisonment for 2 years; for a continuing offence, a daily fine of $2,000 |
| Same infringement a second time | Fine of $50,000 and imprisonment for 2 years |

> **Exam trap.** Breaking a Data Protection Principle is not itself a crime. Ignoring the enforcement notice is.

### Privacy management and common pitfalls (slides 66-67)

- Privacy is a collaborative effort of IT, the compliance team and others. It should be an integral part of the organization's overall management strategy.
- **Common pitfalls.** Many people regard personal data privacy as data security only: stored securely, not accessible by unauthorised persons, not transferred to third parties. They treat personal data as just another asset in information security management. The slide's message: **privacy needs to be managed systematically.**

## 19. Supplementary file in the folder

`Lec 7 - Risk Assesment_Questionnaire_Feb24.pdf` is an INTERPOL / UNICRI "Risk Assessment Questionnaire" for responsible AI innovation in law enforcement (revised February 2024). The lecturer did not mention it in the review. Treat it as background reading on how a questionnaire can be used to assess likelihood and impact.

---

## 20. The tutorial risk-assessment form ★★

This is what the long question is built from. The lecturer: "everybody done the exercise during the tutorial, I think you are OK".

**Header.** "Risk Assessment for e-Business". The posted example is filled in with **Name: Carousell Hong Kong (C2C)**, **Activity / Operation: marketplace for buying and selling second-hand goods**, **Work location: Online**, plus assessment date, assessor and emergency contact person.

**Columns:**

| Column | What to write |
|---|---|
| Item | 1, 2, 3 ... (the form has five rows) |
| Activity / Location | The business activity being assessed |
| Hazard | What could go wrong (the risk description) |
| Existing control measures | What is already in place |
| Likelihood (1) | Frequent / Likely / Unlikely |
| Consequences (2) | Extremely harmful / Harmful / Slightly harmful |
| Risk level (3) | E / H / M / L, read from the matrix |
| Acceptability (4) and recommended action(s) | Acc / Mon / Not Acc, plus actions such as suspend work, enhance or keep existing control measures |
| Action by | Responsible staff and time frame |

At the bottom there is a "Conclusions" line saying whether the existing control measures are considered sufficient.

**Likelihood** (rated by the probability of occurrence):

| Rating | Guideline wording |
|---|---|
| **Frequent** | Occurs repeatedly |
| **Likely** | Rather remote, though conceivable |
| **Unlikely** | So unlikely that probability is close to zero |

**Consequences** (rated by severity). The guideline was written for workplace safety, so its wording is about injuries:

| Rating | Guideline wording | For an e-business (own interpretation) |
|---|---|---|
| **Extremely harmful** | Amputations, major fractures, poisonings, multiple injuries, fatality, detrimental property damage | Large financial loss, mass data breach, legal penalty, long shutdown, lasting loss of trust |
| **Harmful** | Lacerations, burns, concussions, serious sprains, minor fractures, property damage | Noticeable loss, some customers affected, service down for hours |
| **Slightly harmful** | Superficial injuries, minor cuts, bruises, eye irritation from dust | Minor inconvenience, quick fix, little or no loss |

**The 3x3 risk matrix.** This is the same matrix as Table 23-1 in the 2025-26 paper.

| Likelihood | Extremely harmful | Harmful | Slightly harmful |
|---|:-:|:-:|:-:|
| **Frequent** | Extreme | High | Moderate |
| **Likely** | High | Moderate | Low |
| **Unlikely** | Moderate | Low | Low |

How to remember it: the top-left corner is Extreme, the bottom-right three cells are Low, and each step away from the top-left corner drops one level.

**Recommended action for each risk level:**

| Level | Action |
|---|---|
| **(E) Extreme** | Immediate action is required to eliminate or reduce risk |
| **(H) High** | Urgent action is required and the work activity should not proceed unless appropriate risk control measures are in place |
| **(M) Moderate** | Consider whether further reasonably practicable action is available to eliminate or reduce risk; management responsibility for risk control and the time frame for completion should be specified |
| **(L) Low** | No additional risk control measures are needed, but monitoring is needed to ensure that existing control measures are maintained effectively and that safe-working procedures are followed |

**Acceptable risk levels** (three levels; the wording again comes from the safety template):

| Risk level | Acceptability | Remedial action |
|---|---|---|
| Extreme and High | **Not Acceptable (N)** | Review and develop a specific Safety Management Plan, to ensure the risk is managed to below medium |
| Moderate | **Monitoring Needed (MON)** | Determine the frequency of monitoring control, to maintain safety performance where applicable |
| Low | **Acceptable (A)** | Observe from time to time |

## 21. How to answer the risk long question

**Step by step:**

1. **Read the matrix printed in the paper** and copy its exact words. Do not bring in Appendix E words.
2. **Risk description / hazard.** For each activity write one or two sentences: what could go wrong, how, and what it would damage. Name the type of risk (security, privacy, operational, legal, reputational, financial, strategic).
3. **State your assumptions.** The 2025-26 question asked for them directly ("What are your key assumptions when evaluating its likelihood and consequences in each activity?"). An assumption is the reason behind your rating: how big the company is, how many transactions, what controls already exist, how sensitive the data is. Without assumptions your rating looks like a guess.
4. **Likelihood.** Choose one word and justify it from the assumptions.
5. **Consequences.** Choose one word and justify it: money, number of customers affected, legal exposure, downtime.
6. **Risk level.** Read the cell. Check it twice against the matrix. A wrong lookup loses easy marks.
7. **Acceptability**, if asked: Extreme/High = not acceptable, Moderate = monitoring needed, Low = acceptable.
8. **Mitigation measures.** Give two to four specific measures per activity. Mix the treatment options (reduce, transfer, avoid, retain) and the four ISO 27001:2022 themes (organizational, people, physical, technological). Say what the measure does to likelihood or consequence.
9. If a row is already filled in as an example (2025-26 gave Payment processing = Likely / Harmful / Moderate), do not change it. Add the missing risk description and assumptions.

**Marks logic.** With 10 marks over three activities there are about 3 marks per row, so each row needs a description, both ratings with reasons, and the level. With 10 marks for mitigation, aim for three solid measures per activity.

### Worked example - Carousell Hong Kong (C2C) - own illustration

*This is my own illustration of the method, not a model answer from the lecturer. The ratings depend on the assumptions. Different, well-argued assumptions can earn the same marks.*

**Assumptions.** A large consumer-to-consumer marketplace with very many daily listings and chats between strangers. Users register with a phone number or email. The platform offers in-app payment that holds the money until the buyer confirms receipt. It runs on a cloud provider with backups. Personal data (names, phone numbers, addresses, chat records) is stored for all users.

| Item | Activity | Hazard (risk description) | Existing control measures | Likelihood | Consequences | Risk level | Acceptability and recommended action |
|---|---|---|---|---|---|---|---|
| 1 | Listing items and chatting between buyer and seller | Scam listings and fake buyers; phishing links in chat lead users to fake payment pages. Users lose money and trust in the platform falls (financial, security, reputational risk) | User ratings and reviews; report button; basic keyword filtering | **Frequent** - strangers trade every day and scams are attempted repeatedly | **Harmful** - individual users lose money; each case is limited in size | **High** | **Not acceptable.** Urgent action: automatic scam and link detection in chat, warning messages, seller verification, faster takedown |
| 2 | Payment processing (in-app payment) | Payment fraud with stolen cards, disputes and chargebacks, or money released before goods arrive (financial risk) | Certified third-party payment gateway; money held until the buyer confirms | **Likely** - conceivable but controlled by the gateway and the holding step | **Harmful** - loss per transaction is limited | **Moderate** | **Monitoring needed.** Keep controls; add fraud screening and transaction limits; review fraud figures monthly |
| 3 | Storing users' personal data | A breach of the user database exposes names, phone numbers and addresses. PDPO non-compliance, enforcement notice, serious reputational damage (privacy, legal, reputational risk) | Encryption, access control, staff accounts with unique IDs | **Unlikely** - strong controls already exist | **Extremely harmful** - all users affected, legal exposure | **Moderate** | **Monitoring needed.** Regular penetration tests, access review, data minimisation, incident response plan |
| 4 | Running the platform (website and app availability) | Server outage or denial-of-service attack makes the marketplace unavailable (operational risk) | Cloud hosting with backup and auto-scaling | **Unlikely** | **Harmful** - hours of lost activity, no data lost | **Low** | **Acceptable.** No additional measures; observe and keep the recovery plan tested |

**Mitigation measures written out (as the second half of the question would ask):**

| Activity | Mitigation measures |
|---|---|
| 1. Listing and chat | **Reduce:** automatic detection of scam wording and external links (technological); identity verification badges for sellers (organizational); in-app warnings and user education on common scams (people). **Avoid:** block off-platform payment links in chat. |
| 2. Payment | **Transfer:** keep card handling with a certified payment provider so card numbers are never stored. **Reduce:** fraud scoring, two-factor confirmation for large payments, holding period before release, daily reconciliation. **Retain:** accept small dispute losses within a budget. |
| 3. Personal data | **Reduce:** encryption at rest and in transit, least-privilege access with unique user IDs, logging and automatic intrusion alerts (which also lowers the detectability score in an FMEA), staff privacy training, regular audits against ISO 27001. **Avoid:** do not collect data that is not needed. **Transfer:** cyber insurance. Prepare a breach notification procedure in line with the PDPO. |
| 4. Availability | **Reduce:** redundant servers, DDoS protection, tested backups. **Recovery:** disaster recovery site and business continuity plan (the R in SECURE). **Retain:** short outages accepted and monitored. |

**Conclusion line.** "Potential hazards of the C2C marketplace have been identified. Item 1 is not acceptable and needs urgent additional control. Items 2 and 3 need monitoring. Item 4 is acceptable with existing control measures."

---

## Memory hooks

- **Seven risk types:** "**S**ome **P**eople **O**nly **L**earn **R**isk **F**rom **S**candals" = Security, Privacy, Operational, Legal and regulatory, Reputational, Financial, Strategic.
- **Process:** "**C I A E T**" = Context, Identify, Analyse, Evaluate, Treat. Two side rails: Communicate and consult; Monitor and review.
- **Treatment:** "**RRAT**" = Reduce, Retain, Avoid, Transfer.
- **ISO 27001:** controls go down **133 -> 114 -> 93**; sections go **11 -> 14 -> 4**. 2022 themes "**OPPT**" = Organizational 37, People 8, Physical 14, Technological 34.
- **RPN:** "**SOD**" = Severity x Occurrence x Detectability. 10 x 10 x 10 = 1000. Act above 100.
- **SECURE:** Standardization, Effectiveness, Clearance, Unique identification, Recovery, Efficiency.
- **Personal data:** "**L I F**" = **L**iving individual, **I**dentity ascertainable, **F**orm that allows access or processing.
- **PDPO dates:** 1995 passed, 1996 in force, 2012 direct marketing, 2021 doxxing.
- **3x3 matrix:** top-left Extreme; bottom-right three Low; Frequent row = E, H, M.

## Check yourself

1. Name the seven types of e-business risk.
2. List the five main steps of the AS/NZS 4360 process and the two activities that run alongside.
3. In Appendix E, what level is a "likely" event with a "moderate" consequence? What does that letter require?
4. What are the four risk treatment options?
5. How does ISO 31000:2009 define risk?
6. Give the number of Annex A sections and controls for ISO 27001:2005, 2013 and 2022, and name the four 2022 themes.
7. Write the RPN formula. What is the maximum, and what is the acceptable level?
8. A failure mode has S = 6, O = 4, D = 5. What is the RPN and what happens next?
9. What does each letter of SECURE stand for?
10. State the three conditions for "personal data" under the PDPO.
11. In the 3x3 matrix, what are the risk level and acceptability for (a) Likely + Extremely harmful, (b) Unlikely + Harmful, (c) Frequent + Slightly harmful?
12. Is contravening a Data Protection Principle a criminal offence?

**Answers**

1. Security, privacy, operational, legal and regulatory, reputational, financial, strategic.
2. Establish the context, identify risks, analyse risks, evaluate risks, treat risks. Alongside: communicate and consult; monitor and review. (Analyse + evaluate = assess.)
3. B x 3 = **H**, high risk: senior management attention needed.
4. Risk reduction, risk retention, risk avoidance, risk transfer.
5. "Effect of uncertainty on objectives."
6. 2005: 11 sections, 133 controls. 2013: 14 sections, 114 controls. 2022: 4 sections, 93 controls: organizational (37), people (8), physical (14), technological (34).
7. RPN = Severity x Occurrence x Detectability. Maximum 1000. Acceptable level 100 (10%).
8. 6 x 4 x 5 = 120. It is above 100, so recommended actions are needed and the item goes into the Risk Treatment Plan.
9. Standardization, Effectiveness, Clearance, Unique identification, Recovery, Efficiency.
10. Relates directly or indirectly to a living individual; the individual's identity can practicably be ascertained from it, directly or indirectly; it is in a form in which access to or processing of the data is practicable.
11. (a) High, not acceptable. (b) Low, acceptable. (c) Moderate, monitoring needed.
12. No. It leads to an enforcement notice. Failing to comply with the enforcement notice is the offence ($50,000 fine and 2 years' imprisonment).
