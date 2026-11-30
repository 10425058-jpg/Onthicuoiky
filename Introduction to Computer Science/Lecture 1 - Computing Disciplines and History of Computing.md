# Lecture 1: Computing Disciplines and History of Computing

> Introduction to Computer Science · VGU · Final Exam Study Notes  
> Source: **Week01.pdf**, Pham Trung-Kien, PhD (45 slides).  
> Basic English · Concise definitions · Comparison tables · Historical milestones.

## Contents

| Section | Topic | PDF pages |
|---|---|---:|
| 1 | Course Overview | 1–6 |
| 2 | Importance of Computer Science | 8–12, 24–30 |
| 3 | Computing Disciplines | 13–23 |
| 4 | Early History of Computing | 31–33 |
| 5 | Generations of Computer Hardware | 34–37 |
| 6 | Parallel Computing and Networking | 38 |
| 7 | Generations of Computer Software | 39–45 |

---

## 1. Course Overview

### 1.1. Grading Policy (p. 2)

| Component | Weight |
|---|---:|
| Quizzes, assignments, group work and class participation | 20% |
| Final exam | 80% |
| Total | 100% |

These are the grading weights stated in the uploaded lecture.

### 1.2. Main Course Topics (p. 5)

1. Computing disciplines.
2. Computer basics, representation and processing of information.
3. Introduction to computer systems.
4. Computer networks and the Internet.
5. Introduction to algorithms and programming languages.
6. Top trends in computer science.
7. Social and ethical issues.

### 1.3. Textbooks and References (pp. 3–4)

| Type | Book |
|---|---|
| Textbook | Behrouz A. Forouzan, *Foundations of Computer Science*, 4th ed., Cengage Learning, 2018. ISBN 1473751047 |
| Textbook | Behrouz A. Forouzan, *Foundations of Computer Science – From Data Manipulation to Theory of Computation*, Thomson Brooks/Cole, 2003. ISBN 0534-37968-0 |
| Optional reference | J. Glenn Brookshear, *Computer Science: An Overview*, 7th ed., Addison-Wesley, 2000. ISBN 0-201-35747-X |
| Optional reference | H. L. Capron and J. A. Johnson, *Computers – Tools for an Information Age*, 7th ed., Prentice Hall |

---

## 2. Importance of Computer Science

### 2.1. Computing in Everyday Life (pp. 8–12)

Computing technology affects almost every field. The lecture illustrates personal computers, mobile phones, smart home devices, medicine, space technology, animation, autonomous vehicles and small electronic devices.

The lecture contrasts the first computer program (Ada Lovelace, 1843) with a computer milestone labeled 1943. This shows that the idea of programming existed before modern electronic computers.

**Historical note:** The label "First computer: 1943" on pp. 8–9 is the slide's simplified historical framing, not an uncontested date for the first computer. Different definitions of a computer lead to different milestones.

The lecture argues that students should learn three basic computing skills:

- Algorithms.
- How to create applications.
- How the Internet works.

### 2.2. Computing Jobs and Education (pp. 11, 24–26)

**STEM** stands for Science, Technology, Engineering and Mathematics.

The lecture uses US employment and education statistics to illustrate the value of computing education and a gap between computing jobs and computer science graduates.

| Historical statistic in slides | Value |
|---|---:|
| Computing share of new wages in US chart | 16.3% |
| Computing job openings in US illustration | 500,000 |
| Projected relative job growth in illustration | Twice the rate of other jobs |
| New STEM jobs in computing | 67% |
| STEM bachelor's degrees in Computer Science | 11% |

The new-wages chart on p. 11 identifies computing as the largest category in that illustration.

**Lifetime earnings (p. 24):**

| Education | Lifetime earnings, net present value |
|---|---:|
| High school graduate | $0.58 million |
| College graduate | $1.19 million |
| Computer science major | $1.67 million |

Sources named in the slides: Brookings (earnings); Bureau of Labor Statistics and National Center for Education Statistics (STEM comparison).

**Important:** These are historical figures and projections presented in the lecture, not current labor-market data or guaranteed individual earnings.

### 2.3. Common Misconceptions (pp. 27–30)

| Misconception | Lecture's main idea |
|---|---|
| Computer science is only vocational training | Computer science is foundational knowledge |
| Computer science is only about learning technology | Computer science develops logic, problem-solving and creativity |

Computer science is not limited to using existing tools. It teaches ways to understand and solve problems.

---

## 3. Computing Disciplines

### 3.1. The Problem Space of Computing (p. 13)

The comparison framework uses two dimensions to show the focus of computing disciplines.

**Horizontal axis:** Theory, principles and innovation → development → application, deployment and configuration (more theoretical → more applied).

**Vertical axis:** Five levels of computing problems.

| Level (top to bottom) | Area |
|---:|---|
| 5 | Organizational issues and information systems |
| 4 | Application technologies |
| 3 | Software methods and technologies |
| 2 | Systems infrastructure |
| 1 | Computer hardware and architecture |

The shaded areas in the diagrams on pp. 15–19 represent each discipline's relative focus, not strict boundaries or numerical percentages.

### 3.2. Evolution of Computing Disciplines (p. 14)

| Abbreviation | Full name |
|---|---|
| EE | Electrical Engineering |
| CE | Computer Engineering |
| CS | Computer Science |
| SE | Software Engineering |
| IT | Information Technology |
| IS | Information Systems |

| Period | Main organization of disciplines in the lecture diagram |
|---|---|
| Pre-1990s | EE + CE (hardware); CS (software); IS (business) |
| Post-1990s | EE and CE (hardware); CE, CS and SE (software); IT and IS (organizational needs) |

CE overlaps hardware and software. IT and IS focus more on the needs of organizations.

### 3.3. Computer Engineering (CE) (pp. 15, 22)

**Computer Engineering** focuses on designing and building computers and computer-based systems.

Main areas: digital hardware, software for digital devices, communication, hardware–software interaction, interfaces to other systems and embedded systems.

Its problem space covers theory through deployment, especially hardware and architecture, with more limited coverage of systems infrastructure and software methods.

**Example (illustrative):** Design a microcontroller-based temperature monitoring device, including its hardware and firmware.

### 3.4. Information Systems (IS) (pp. 16, 21)

**Information Systems** focuses on information and how organizations use it to reach business goals.

Main areas: business and enterprise applications; integration of information technology solutions with business processes.

IS covers organizational issues from theory through deployment, with stronger emphasis on applications and deployment.

**Example (illustrative):** Integrate a company's inventory and sales information to improve business operations.

### 3.5. Information Technology (IT) (pp. 17, 21)

**Information Technology** focuses on technology and its practical use to meet the needs of businesses, governments, healthcare organizations and schools.

Its problem space emphasizes application and deployment across systems infrastructure, software methods, application technologies and organizational issues.

**Example (illustrative):** Install and maintain a hospital's network, computers and software infrastructure.

**Key difference:** IS emphasizes information and business processes; IT emphasizes technology and its deployment.

### 3.6. Software Engineering (SE) (pp. 18, 20)

**Software Engineering** focuses on developing and maintaining software systems that:

- Work reliably and efficiently.
- Are affordable to develop and maintain.
- Meet customer requirements.

SE is especially important for large, expensive and complex systems, including safety-critical and mission-critical applications.

Its problem space ranges from theory to deployment across systems infrastructure, software methods and application technologies.

**Example (illustrative):** Develop and maintain a reliable flight management or banking application.

### 3.7. Computer Science (CS) (pp. 19, 22)

**Computer Science** covers computing theory, programming and the development of effective methods for solving computing problems.

Main areas:

- Design and implement software.
- Develop new ways of using computers, including robotics, AI, computer vision and bioinformatics.
- Improve how computers store, access, process, transmit and display data and images.

CS covers theory through applications in systems infrastructure, software methods and application technologies.

**Example (illustrative):** Develop a faster search algorithm or a new computer vision method.

### 3.8. Comparison of Computing Disciplines

| Discipline | Main focus | Orientation | Typical illustrative example |
|---|---|---|---|
| EE | Electrical and electronic hardware | Hardware | Electronic circuit |
| CE | Computer hardware and embedded software | Hardware + software | Embedded controller |
| CS | Theory, algorithms and effective computing methods | Theory + implementation | New search algorithm |
| SE | Reliable and maintainable software systems | Software development | Banking software |
| IT | Technology deployment and operation | Applied technology | Computer network |
| IS | Information and organizational goals | Business + information | Enterprise information system |

The disciplines overlap; the distinctions describe their main emphasis, not all possible activities.

### 3.9. Product Development, Deployment and User Support (p. 23)

The lecture's comparison table describes the relative orientation of five disciplines.

| Discipline | Hardware development | Embedded software | New knowledge creation | Infrastructure software development | Application software development |
|---|---|---|---|---|---|
| CE | High | High | High | No standalone software development in model | No standalone software development in model |
| CS | No hardware development in model | No hardware development in model | High | High | Low |
| SE | No hardware development in model | No hardware development in model | Low | Low | High |
| IT | No hardware/software development in model | — | — | — | — |
| IS | No hardware/software development in model | — | — | — | — |

| Discipline | Hardware infrastructure deployment | Infrastructure software deployment | Application software deployment |
|---|---|---|---|
| CE | No direct user deployment in model | — | — |
| CS | No direct user deployment in model | — | — |
| SE | Low | Low | Low |
| IT | High | High | Low |
| IS | Low | Low | High |

Infrastructure software includes operating systems, tools and platforms.

The table is the lecture's simplified orientation model (credited on p. 23 to G. A. Ramos, with dates 2014–2018). It is not a rule that professionals in these fields cannot perform other work. The computing overview descriptions on pp. 20–22 cite the CITI Winter 2005 Conference.

---

## 4. Early History of Computing (pp. 31–33)

| Person / device | Contribution |
|---|---|
| Abacus | Early device for recording and manipulating numerical values |
| Blaise Pascal | Mechanical calculating device |
| Joseph Jacquard | Jacquard's loom and punched-card control |
| Charles Babbage | Analytical Engine |
| Ada Lovelace | First programmer in the lecture's account; first computer program (1843) and the loop |
| Alan Turing | Turing Machine and artificial intelligence testing |
| Harvard Mark I, ENIAC, UNIVAC I | Early computers that supported mathematics, physics, engineering and economics |

The lecture describes Pascal's mechanical device as supporting addition, subtraction, division and multiplication. Historical clarification: the Pascaline primarily performs addition and subtraction directly; multiplication and division can be performed through repeated operations.

**Core idea:** Computing developed from manual numerical devices and mechanical machines into programmable electronic computers.

---

## 5. Generations of Computer Hardware (pp. 34–37)

The dates below follow the Week01 lecture's classification. Generation boundaries are approximate and may differ from other lecture materials.

### 5.1. First Generation (1951–1959)

| Technology | Description |
|---|---|
| Vacuum tubes | Large, unreliable and produce much heat |
| Magnetic drum | Rotating memory device with a read/write head |
| Card readers and magnetic tape drives | Sequential auxiliary storage/input technologies |

### 5.2. Second Generation (1959–1965)

| Technology | Description |
|---|---|
| Transistors | Replace vacuum tubes; faster, smaller, more durable and cheaper |
| Magnetic cores | Replace magnetic drums; information can be accessed without waiting for a drum to rotate |
| Magnetic disks | Provide direct access to data rather than sequential tape access |

### 5.3. Third Generation (1965–1971)

| Technology | Description |
|---|---|
| Integrated circuits (ICs) | Integrate circuit components on chips; smaller, cheaper, faster and more reliable |
| Transistor memory | Transistors are used to construct memory |
| Terminals | Input/output devices with a keyboard and screen |

### 5.4. Fourth Generation (1971 onward, open-ended in slide)

**Large-scale integration (LSI)** refers to advances in chip technology that allow many electronic components to be integrated.

The commercial market expands through personal computers (PCs), workstations and laptops. The lecture names Apple, Sun and Dell as examples of companies that emerged in this period.

Laptops make personal computing portable.

### 5.5. Hardware Evolution Summary

| Generation | Period (lecture) | Main technology | Memory / I/O / market development |
|---|---|---|---|
| 1 | 1951–1959 | Vacuum tubes | Magnetic drums, cards, tapes |
| 2 | 1959–1965 | Transistors | Magnetic cores, disks |
| 3 | 1965–1971 | Integrated circuits | Transistor memory, terminals |
| 4 | 1971–? | Large-scale integration | PCs, workstations, laptops |

~~~mermaid
flowchart LR
    A[Vacuum tubes] --> B[Transistors]
    B --> C[Integrated circuits]
    C --> D[Large-scale integration]
~~~

### 5.6. Sequential vs. Direct Access

| Sequential access | Direct access |
|---|---|
| Data is reached by passing through earlier positions | Data can be accessed using its location |
| Example: magnetic tape | Example: magnetic disk |

---

## 6. Parallel Computing and Networking (p. 38)

### 6.1. Parallel Computing

**Parallel computing** uses interconnected processing units and/or memory units to increase processing speed.

Illustrative example: divide a large calculation among multiple processors.

### 6.2. Networking

**Networking** connects computers so they can communicate and share resources.

| Term | Meaning in the lecture context |
|---|---|
| Ethernet | Connects computers to share resources |
| File server | Provides shared files to PCs; the lecture highlights their use in the late 1980s |
| LAN | Local Area Network |
| ARPANET | Early computer network associated with the development of the Internet |
| Internet | Global interconnected network |

The lecture summarizes the development as **ARPANET and LANs → Internet**.

---

## 7. Generations of Computer Software (pp. 39–45)

### 7.1. First Generation Software (1951–1959)

**Machine language:** Computer instructions represented using binary digits (0 and 1).

**Assembly language:** Uses symbolic instructions called mnemonics instead of writing binary instructions directly.

**Assembler:** A translator that converts assembly language into machine language.

~~~mermaid
flowchart LR
    A[Assembly language] --> B[Assembler]
    B --> C[Machine language]
~~~

The lecture distinguishes two groups of programmers:

| Systems programmers | Application programmers |
|---|---|
| Write assemblers and other translators | Use assembly language to solve problems |

### 7.2. Second Generation Software (1959–1965)

**High-level languages** use more human-readable, English-like statements, making programming easier.

Examples: Fortran, COBOL and Lisp.

Systems programmers write translators for high-level languages. Application programmers use those languages to solve problems.

The diagram on p. 41 shows high-level languages as an additional abstraction above assembly and machine language.

### 7.3. Third Generation Software (1965–1971)

**Systems software** supports computer operation and application execution.

| Component | Function |
|---|---|
| Utility programs | Support system operation and maintenance |
| Language translators | Translate programs between language representations |
| Operating system (OS) | Controls which programs run and when |

**Separation between users and hardware:** Programmers develop software that nonprogrammers can use without interacting directly with hardware or machine code.

The diagram on p. 43 shows the expanding software environment, from machine language at the center to application packages at the outside.

~~~text
Application packages
    Systems software
        High-level languages
            Assembly languages
                Machine language
~~~

This is the lecture's conceptual hierarchy, not a mandatory compilation sequence for every program.

### 7.4. Fourth Generation Software (1971–1989)

**Structured programming** organizes programs into clear, manageable structures.

Languages named in the lecture: Pascal and C++.

New application software for users:

| Application | Purpose |
|---|---|
| Spreadsheet | Organize numerical data and perform calculations |
| Word processor | Create and edit text documents |
| Database management system (DBMS) | Store, organize and manage data |

### 7.5. Fifth Generation Software (1990–present, as stated in slide)

| Development | Main idea |
|---|---|
| Microsoft Windows | The lecture highlights the historical dominance of Windows and other Microsoft applications |
| Object-oriented design | Organizes software around data objects and their relationships; Java is the lecture example |
| World Wide Web (WWW) | Enables easy global communication through the Internet |
| New users | Applications become accessible to people without specialist computer knowledge |

The term "present" follows the source's historical classification, not an independently updated periodization.

### 7.6. Software Evolution Summary

| Generation | Period (lecture) | Key development |
|---|---|---|
| 1 | 1951–1959 | Machine language, assembly, translators |
| 2 | 1959–1965 | High-level languages: Fortran, COBOL, Lisp |
| 3 | 1965–1971 | Systems software, operating systems, applications for nonprogrammers |
| 4 | 1971–1989 | Structured programming, spreadsheets, word processors, DBMS |
| 5 | 1990–present (lecture) | Windows, object-oriented design, Java, Web |

~~~mermaid
flowchart TD
    A[Machine language] --> B[Assembly language]
    B --> C[High-level languages]
    C --> D[Systems software and operating systems]
    D --> E[Structured programming and user applications]
    E --> F[Object-oriented design and the Web]
~~~

---

## Final Review

| Question | Answer |
|---|---|
| What is the main focus of CE? | Computer hardware and embedded software |
| What is the main focus of CS? | Computing theory, software and effective problem-solving methods |
| What is the main focus of SE? | Reliable, efficient, affordable software that meets customer requirements |
| How do IT and IS differ? | IT focuses on technology; IS focuses on information and business processes |
| Who designed the Analytical Engine? | Charles Babbage |
| Who is associated with the first computer program in 1843? | Ada Lovelace |
| Who is associated with the Turing Machine and AI testing? | Alan Turing |
| Which hardware replaced vacuum tubes? | Transistors |
| Which storage allows direct access instead of sequential tape access? | Magnetic disks |
| What is the main third-generation hardware technology? | Integrated circuits |
| What translates assembly into machine code? | Assembler |
| What are examples of second-generation high-level languages? | Fortran, COBOL, Lisp |
| What manages program execution? | Operating system |
| What is parallel computing? | Using multiple processing units to increase processing speed |
| What is the purpose of networking? | Communication and resource sharing |
| What is the main idea of CS education? | Logic, problem-solving and creativity |

**Exam focus:** Distinguish the computing disciplines, explain the problem-space framework, remember early computing contributions, compare hardware and software generations, and explain the roles of translators, operating systems and networks.

**Source and scope:** All substantive topics from the 45-slide Week01 PDF are covered. Blank and decorative slides and repeated comparison slides are condensed. Historical figures and generation dates are kept in their lecture context. The examples of discipline-specific tasks are added illustrations. Historical ambiguities about the first computer and Pascal's calculator are explicitly noted rather than silently corrected.
