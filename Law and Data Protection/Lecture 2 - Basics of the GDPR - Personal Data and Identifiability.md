# Lecture 2: Basics of the GDPR — Personal Data and Identifiability

**Subject:** Law and Data Protection | **Purpose:** Final exam revision  
**Source:** VGU_Law_and_Data_Protection_2026_Chapter_02 (1).pdf, Assoc. Prof. Tran Thang Long, PhD (27 slides).  
**Legal framework:** Regulation (EU) 2016/679 (GDPR), Articles 4, 9 and 10; EDPB guidance, Article 29 Working Party opinions and ICO guidance.

## Part I — What is Personal Data?

### 1.1. Concept of personal data (Article 4(1))

**Personal data:** Any kind of information relating to an identified or identifiable natural person.

| Three components | Meaning |
|---|---|
| Any kind of information | No limit on format, content or technical form: facts, opinions, assessments, images and sound. |
| Relating to | The information is linked to a person through its content, purpose or effect. |
| Identified or identifiable natural person | A living individual who can be singled out directly or by combining information. |

**Direct and indirect identification**

- **Direct:** The person is named or immediately recognisable from the data itself. Example: a profile containing a person's full name and photograph.
- **Indirect:** The person can be identified by combining the data with other information available to the controller or another person. Example: a student ID linked to a student database.
- **Identified:** The individual's identity is already established.
- **Identifiable:** The individual can be distinguished or identified, even if their identity is not yet known.

Personal data also includes **Article 9 special categories** and **Article 10 criminal convictions and offences data**. These receive greater protection and may be processed only under more limited conditions.

### 1.2. Identifiability

**Identification:** Distinguishing a person from all other persons and recognising them as an individual.

Three factors determine identifiability:

1. **All reasonable means:** Consider all methods reasonably likely to be used to identify the person.
2. **Direct or indirect:** Identification may result from one dataset or a combination of data sources.
3. **Singling out is enough:** Data may be personal if it enables one person to be distinguished and treated differently from others.

**Examples of identifiers**

| Identifier | Examples |
|---|---|
| Online identifiers | Email addresses, screen names, IP addresses, device IDs. |
| Genetic data | Genetic information obtained from biological samples. |
| Biometric data | Fingerprints, facial recognition templates. |

The list is **illustrative, not exhaustive**. Any attribute that allows a person to be singled out may act as an identifier.

**Exam rule:** Removing names does not automatically make a dataset anonymous. Ask whether an individual can still be singled out by reasonable means.

### 1.3. Sensitive data

| Sensitive personal data | Sensitive business information |
|---|---|
| Disclosure may harm or embarrass an individual. | Disclosure may harm a company. |
| Examples: racial or ethnic origin, political opinions, religious beliefs, genetic and biometric data, health, sexual life and orientation. | Examples: trade secrets, acquisition plans, financial data, supplier and customer information. |
| Article 9 applies to its listed special categories, subject to the conditions in Section 3.1. | Trade-secret, contract and competition law may protect business information. |

**Do not confuse:** Commercial sensitivity alone does not make information an Article 9 special category. Information about customers or employees can still be personal data if it relates to identifiable individuals.

### 1.4. Data protection under the GDPR

**Data protection:** Safeguarding individuals' privacy rights concerning the processing of personal data.

The GDPR achieves this in two ways:

- **Rights:** Gives rights to individuals whose personal data is processed (**data subjects**).
- **Responsibilities:** Places duties on those processing personal data (**controllers and processors**).

### 1.5. Meaning of “relates to”

Information must relate to an identified or identifiable person to qualify as personal data.

| Three factors | Test | Example |
|---|---|---|
| Content | Is the data directly about the person or their activities? | A student's exam result. |
| Purpose | Is it used to evaluate, treat or influence the person? | Customer behaviour used to evaluate creditworthiness. |
| Result | Does processing affect the person's rights or interests? | A score affecting a person's access to a service. |

### 1.6. Forms of storing personal data

| Form | Examples |
|---|---|
| Communications and images | Written or spoken messages, photographs and videos. |
| CCTV footage and sound | Visual and audio recordings. |
| Electronic and paper records | Computer files and paper documents. |
| Human tissue samples | Genetic information recorded in cell samples, concerning inherited or acquired genetic characteristics. |

**Technology neutrality:** The medium alone does not determine whether data protection law applies. Personal data is not limited to digital records.

---

## Part II — Anonymisation, Pseudonymisation and Authentication

### 2.1. Anonymisation

**Anonymisation:** Removing or transforming identifying information so that the individual can no longer be identified by reasonable means.

**Storage limitation:** Keep personal data in an identifiable form only as long as necessary for the processing purpose. When it is no longer needed and no longer serves its original purpose, the lecture explains that a controller wishing to retain it must erase or anonymise it.

**Legal effect:** Successfully anonymised data is no longer personal data and falls outside data protection legislation.

#### A. Anonymisation of structured data

Field-by-field techniques:

- **Suppression:** Remove a value, e.g. name → empty field.
- **Masking:** Hide part of a value, e.g. email → XXXXX@gmail.com; phone → +1-401-555-XXXX.

| Field | Original | After transformation |
|---|---|---|
| Name | John Smith | (empty) |
| Postal address | Long Street | Long Street |
| Email | john.smith@gmail.com | XXXXX@gmail.com |
| Phone | +1-401-555-1212 | +1-401-555-XXXX |

**Important:** The street is retained in the lecture example. The controller must assess whether remaining information still allows identification; masking and suppression do not guarantee anonymity.

#### B. Anonymisation of free text

First **classify** identifying entities (names, dates, places), then remove, generalise or replace them.

| Technique | Example |
|---|---|
| Original | Defendant John Smith, son of Alexander, born on May 6th, 1981, in Brussels. |
| Generalisation | Defendant [NAME], son of [NAME], born on [DATE], in [LOCATION]. |
| Substitution | Defendant Carl Watson, son of Arthur, born on June 18th, 1960, in London. |

#### C. When previously anonymised data becomes personal data again

The lecture explains that if a data subject supplies additional information enabling a controller to identify them in the data, the data linked to that individual becomes personal data and the full data protection regime applies.

This may happen when a data subject wishes to exercise the rights of:

- Access.
- Rectification (correction).
- Erasure (deletion).
- Restriction of processing.
- Data portability.

The deciding factor remains whether identification is possible using reasonable means.

### 2.2. Pseudonymisation

**Pseudonymisation:** Replacing direct identifiers with a code or pseudonym while retaining a way to re-identify the person using additional information (such as a key).

- Re-identification remains possible.
- Pseudonymised and encrypted data remain personal data where re-identification is reasonably possible.
- GDPR obligations continue to apply.

| Original | Pseudonymised | Masked illustration from lecture |
|---|---|---|
| John | q0fdGL | xxxxx |
| Ashley | s8fhPd | xxxxx |
| Luke | EiuD5j | xxxxx |
| Roman | qOerd | xxxxx |
| Luke | EiuD5j | xxxxx |

The same code can link records about the same person. Masked names alone do not prove that the remaining dataset is anonymous.

**Anonymisation vs. pseudonymisation**

| Feature | Anonymisation | Pseudonymisation |
|---|---|---|
| Re-identification | Not reasonably possible | Possible using additional information |
| Personal data? | No, if genuinely anonymous | Yes |
| GDPR applies? | No, to anonymous data | Yes |

### 2.3. Authentication

**Authentication:** A procedure used to prove a person's identity and/or their authorisation to perform an action.

**Typical situations**

- **Access control:** Entering a restricted building, security area or information system.
- **Transactions:** Withdrawing money or approving a payment.

**Four authentication methods in the lecture**

| Method | Meaning | Example |
|---|---|---|
| Something you are | Biometric characteristics | Passport photo or fingerprint comparison at immigration control. |
| Something you know | Secret information | PIN or password. |
| Something you have | Possession of a token | Chip card or key to a banking safe. |
| Electronic signatures | Authenticate identity in electronic communications, sometimes combined with a PIN | Electronically signed document. |

---

## Part III — Special Categories and Limits of Scope

### 3.1. Special categories of personal data (Article 9)

| Category | Meaning |
|---|---|
| Racial or ethnic origin | Information revealing race or ethnicity. |
| Political opinions | Information revealing political views. |
| Religious or philosophical beliefs | Information revealing religious or philosophical beliefs. |
| Trade union membership | Information revealing membership of a trade union. |
| Genetic data | Information about a person's genetic characteristics. |
| Biometric data | Biometric data processed for the purpose of uniquely identifying a natural person. |
| Health data | Information concerning physical or mental health. |
| Sexual life | Information about a person's sexual life. |
| Sexual orientation | Information about a person's sexual orientation. |

**General rule:** Processing these categories is prohibited unless a specific condition under **Article 9(2)** applies.

The lecture groups these into six blocks: racial/ethnic origin; political/religious/philosophical beliefs; trade union membership; genetic/biometric data; health; sexual life/orientation. It does not enumerate the individual Article 9(2) conditions.

### 3.2. Criminal convictions and offences (Article 10)

**Criminal conviction and offence data is not an Article 9 special category.** It is governed separately by Article 10 and receives heightened protection.

Processing may only take place:

- Under the control of official authority; **or**
- When authorised by EU or Member State law that provides appropriate safeguards for data subjects' rights and freedoms.

**In practice:** A comprehensive criminal-record register must be under official authority control. A private company may not create its own unrestricted criminal-record register.

### 3.3. Outside the scope of GDPR

| Still personal data | Not personal data / outside GDPR scope |
|---|---|
| Pseudonymised data where re-identification is possible. | Genuinely and irreversibly anonymised information. |
| Encrypted data where the controller or a third party holds the key. | Information about deceased persons. |
| Data without names if an individual remains identifiable. | Information about companies or public authorities as such. |

**Decisive question:** Can anyone, using reasonably likely means, single the individual out again? The absence of a name is not sufficient.

---

## Quick Exam Review

| Question | Key answer |
|---|---|
| What is personal data? | Any information relating to an identified or identifiable natural person. |
| What are the three components? | Any information + relates to + identified or identifiable natural person. |
| What are the identification tests? | All reasonable means, direct/indirect identification, singling out. |
| What does “relates to” mean? | Content, purpose or result. |
| Can paper records contain personal data? | Yes. The GDPR is technology-neutral. |
| Does deleting names automatically anonymise data? | No. Remaining information may identify individuals. |
| Does pseudonymisation remove GDPR obligations? | No. Re-identification is still possible. |
| When can transformed data fall outside the GDPR? | When it is genuinely anonymous. |
| What are the four authentication methods in this lecture? | Something you are, know, have, and electronic signatures. |
| What does Article 9 regulate? | Special categories of personal data. Processing is generally prohibited unless an Article 9(2) condition applies. |
| What does Article 10 regulate? | Criminal convictions and offences, under official authority control or legal authorisation with safeguards. |
| Is sensitive business information automatically Article 9 data? | No. Commercial sensitivity is different from special-category personal data. |

### Key takeaways

1. The definition of personal data is deliberately broad.
2. Identifiability is a test, not a label: singling out through reasonably likely means is enough.
3. Pseudonymisation and encryption do not automatically remove GDPR obligations.
4. Only genuine anonymisation takes previously personal data outside the GDPR.
5. Article 9 special categories and Article 10 criminal conviction data have heightened protection.

*Study note: Based on the supplied lecture, with short illustrative examples and precision notes where needed. No independent legal update or expansion of the Article 9(2) exceptions is included.*
