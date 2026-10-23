# Project: FrameLESS

## Table of Contents

- [1. Document Revision History](#1-document-revision-history)
- [2. Project Abstract](#2-project-abstract)
- [3. Customer](#3-customer)
- [4. Competitive Landscape](#4-competitive-landscape)
- [5. Functional Requirements](#5-functional-requirements)
- [6. Non-Functional Requirements](#6-non-functional-requirements)
- [7. User Interface Requirements](#7-user-interface-requirements)

# 1. Document Revision History

| Version | Date | Summary of Changes |
| --- | --- | --- |
| 0.1 | October 6, 2026 | Added the initial project abstract and Iteration 1 prototype requirements. |
| 0.2 | October 21, 2026 | Updated the document for the Iteration 2 integrated application: authentication and analysis history, Reader-based A–G expression comparison, I1 evidence/withhold behavior, updated UI flow, and measurable evidence-quality requirements. |
| 0.3 | October 23, 2026 | Refined the Iteration 2 evidence conditions and specified which article page opens from a comparison result. |
| 0.4 | October 23, 2026 | Defined the comparison-set independence rule and linked measurable requirement targets to their recorded Iteration 2 evidence status. |

# 2. Project Abstract

FrameLESS is an Android application for readers who want to inspect how multiple Korean news articles describe the same event. After signing in, a user can submit a public news article URL or reopen a previous analysis from their history. The system retrieves related coverage, verifies candidate articles against the input event, and presents the result in a source-linked Reader.

Rather than deciding which article is true, false, or politically neutral, FrameLESS displays only comparison results with traceable evidence. The Reader can highlight A–G expression differences between matched passages and may display an I1 star for a specific source passage only when the required comparison evidence is available. Each displayed mark can be opened to inspect the relevant passage from another article, its explanation, and a link to the article page used as evidence. When comparison evidence is incomplete, the system withholds the corresponding mark and tells the reader that an absent mark does not mean that no difference exists.

The service is article-first rather than a curator-selected news feed. Its goal is to help users move from one article they already encountered to a transparent, evidence-oriented comparison of related reporting.

# 3. Customer

The general target audience is Korean online-news readers who want more context than a single article can provide. Our primary users are university students and other readers in their 20s and 30s who regularly encounter political or social news online and want a practical way to inspect how the same event is described elsewhere.

A typical user has read an article about a contested statement, public decision, or social event and wonders whether another outlet used different wording, emphasized a different detail, or discussed the same content differently. Searching for related articles manually and comparing long passages is time-consuming. FrameLESS starts from the article URL the user already has and connects selected passages to source-linked evidence from related coverage.

Returning users can also reopen their previous analyses from the recent-analysis list instead of repeating the same search.

# 4. Competitive Landscape

**NAVER News** helps readers discover articles from many publishers and provides related-news results and original article links. However, readers must manually determine which passages correspond and how the wording differs.

**Ground News** groups coverage of a story and provides outlet-level context, including political-bias labels and summaries. FrameLESS does not assign a political label to an outlet. Instead, it begins with a reader-selected article and focuses on sentence-level, source-linked comparison of specific passages.

| Capability | NAVER News | Ground News | FrameLESS |
| --- | :---: | :---: | :---: |
| Find coverage from multiple publishers | O | O | O |
| Show related coverage for an event | O | O | O |
| Start from a reader-provided article URL | X | X | O |
| Show outlet-level political-bias labels | X | O | X |
| Connect a displayed difference to matched original passages | X | X | O |
| Explain a sentence-level expression difference | X | X | O |
| Withhold a mark when comparison evidence is insufficient | X | X | O |

FrameLESS does not claim that every event has clearly different coverage. It displays a difference only when the required evidence is available and otherwise makes the limitation visible to the user.

# 5. Functional Requirements

## Current Scope — Iteration 2

FrameLESS remains an article-first Android application, not an administrator-curated news feed. In the current scope, a registered user signs in, starts a new analysis from a public Korean news article URL or reopens a previous analysis, and inspects source-linked Reader results.

The core experience is the Reader: A–G marks indicate supported expression differences between matched passages, while an I1 star is displayed only for a specific source passage when the required comparison evidence is available. Topic recommendation, outlet political-label visualization, and a general news feed are outside the current scope.

## User Stories and Acceptance Criteria

### FR-01. Sign in and access recent analyses

**User story.** As a user with a team-provisioned account, I want to sign in and view my recent analyses, so that I can reopen my work from another signed-in session on the same account.

**Acceptance criteria.**

- **AC-01.** Given that I enter valid account credentials, when I select **Log in**, then the app opens the home screen with the article-input field and my recent analyses.
- **AC-02.** Given that my credentials are invalid, when I select **Log in**, then the app remains on the login screen and shows a concise error message without exposing internal server details.

### FR-02. Submit a new article for comparison

**User story.** As a news reader, I want to submit a public Korean news article URL, so that I can start a comparison from an article I am already reading.

**Acceptance criteria.**

- **AC-01.** Given that I enter a valid public article URL, when I select **Compare**, then the app starts one analysis request and shows a loading state.
- **AC-02.** Given that the URL field is empty or invalid, when I select **Compare**, then the app shows inline validation feedback and does not start an analysis request.

### FR-03. Read an evidence-oriented comparison result

**User story.** As a news reader, I want to read the original input article with visible comparison marks, so that I can identify which parts have source-linked comparison evidence.

**Acceptance criteria.**

- **AC-01.** Given that the analysis returns a supported A–G expression difference, when the Reader opens, then the relevant source passage is highlighted and shows its A–G mark.
- **AC-02.** Given that no supported A–G difference is available for an article, when the Reader opens, then the app clearly states that no A–G difference is displayed for that analysis.
- **AC-03.** Given that the user is reading a result, when they select **Open original article**, then the app opens the input article’s original URL.

### FR-04. Handle I1 evidence and withheld marks carefully

**User story.** As a news reader, I want FrameLESS to make its evidence limits visible, so that I do not mistake an unverified absence for a conclusion.

**Acceptance criteria.**

- **AC-01.** Given that the system has a verified I1 item, a valid source span, and at least two independent comparison articles that have been fully reviewed, when the separate absence review is complete, then the app displays a selectable star next to the relevant source passage.
- **AC-02.** Given that the evidence required for an I1 mark is incomplete, when the Reader opens, then the app withholds the star and explains that an absent mark does not mean that no difference exists.

**Comparison-set rule.** For I1, an independent comparison article is a separately fetched and fully reviewed report text after the input article and near-duplicate copies have been removed from the comparison set. Candidate selection prefers verified reports from other publishers when available. If discovery verifies no external publisher, same-publisher reports may remain as a fallback; therefore, “independent” does not guarantee editorial independence in every result. The I1 statement is limited to the distinct, reviewed texts shown for that analysis, not all coverage of the event.

### FR-05. Inspect source-linked comparison evidence

**User story.** As a news reader, I want to open the source passages behind an A–G or I1 mark, so that I can assess the comparison in its original reporting context.

**Acceptance criteria.**

- **AC-01.** Given that I select an A–G mark, when the comparison sheet opens, then I can see the related article title, expression-difference category, relevant highlighted passage, and a link to the article page used for the comparison.
- **AC-02.** Given that I select a displayed I1 star, when its detail sheet opens, then I can see the marked source content and the number of checked comparison articles.
- **AC-03.** Given that I select the related-article link, when the action is completed, then the app opens the article page used for that comparison.

### FR-06. Reopen a previous analysis

**User story.** As a returning reader, I want to reopen a recent analysis, so that I can revisit its Reader result without entering the article URL again.

**Acceptance criteria.**

- **AC-01.** Given that I have previous analyses, when I open the home screen, then the app displays a recent-analysis list with the article title, source, time, and result status.
- **AC-02.** Given that I select a recent-analysis card, when the saved result is available, then the app opens the corresponding Reader result.

### FR-07. Recover from partial or failed analysis safely

**User story.** As a news reader, I want clear feedback when analysis is partial or unavailable, so that I can understand the limitation and start another article if necessary.

**Acceptance criteria.**

- **AC-01.** Given that an analysis produces only partial evidence, when the Reader opens, then the app labels the result as partial or withheld and does not present missing marks as a conclusion.
- **AC-02.** Given that retrieval or analysis fails, when the request ends, then the loading state stops and the app provides a concise retry path or **New article** action.

# 6. Non-Functional Requirements

## Quality Attributes and Measurable Targets

The targets below are requirements, not claims that they were all met during Iteration 2. Recorded outcomes and unverified items are listed in the separate Testing Documentation.

| ID | Requirement | Verification Method |
| --- | --- | --- |
| NFR-01 | The app shall display input-validation feedback or an analysis-loading state within **1 second** after a user submits a URL. | Manual timing on the emulator and Galaxy S23. |
| NFR-02 | For at least **80% of 10 attempts** using prepared, publicly accessible article URLs, the app shall reach a terminal state—Reader result, partial/withheld result, or retryable error—within **120 seconds**. | Record request start and terminal-state times. |
| NFR-03 | During **10 consecutive test runs**, the Android app shall complete without a crash. | Run prepared test cases on the emulator and Galaxy S23. |
| NFR-04 | In a manually reviewed set of **five events**, at least **80%** of retrieved comparison candidates shall be judged to cover the same event as the input article. | Two reviewers independently label every candidate; report the fraction both reviewers accept as same-event and record disagreements. |
| NFR-05 | **100%** of displayed A–G marks shall link to a valid source passage and a related comparison passage. | Inspect every displayed A–G mark in the five-event test set. |
| NFR-06 | **100%** of displayed I1 stars shall contain a valid marked source span, non-empty source evidence, and evidence from at least two distinct, fully reviewed comparison texts under the comparison-set rule above. | Inspect every displayed I1 item, its source span, the reviewed comparison texts, and the duplicate-group count. |
| NFR-07 | **100%** of displayed comparison items shall provide an article title and a link to the article page used for the comparison. | Inspect every displayed comparison item in the five-event test set. |
| NFR-08 | The interface shall not label an outlet or claim as “correct,” “incorrect,” “true,” “false,” or politically biased. It shall present source-linked evidence and uncertainty states instead. | UI copy review before each release. |
| NFR-09 | The production API shall use HTTPS. External news-retrieval and LLM credentials shall remain on the server rather than in the Android client. Authenticated analysis history shall be accessible only after account authentication. | Review deployed API URL, Android repository, and authenticated-session behavior. |
| NFR-10 | The MVP shall run on the development Android emulator and the team’s Galaxy S23 test device. | Execute the end-to-end flow on both environments. |

# 7. User Interface Requirements

## UI Scope and Principles

The current interface supports an article-first journey with account-based analysis history. FrameLESS does not ask users to browse an administrator-selected news feed. Instead, users sign in, enter an article URL or reopen a previous analysis, and inspect source-linked evidence in the Reader.

The interface uses evidence-oriented language.

- **A–G expression difference:** a supported difference in wording between matched passages. It is not a political-bias score or a statement that one article is correct.
- **I1 star:** a limited observation about a specific marked source passage in the checked comparison set. It is displayed only when the required evidence is available.
- **Withheld mark:** an evidence condition was not satisfied. It does not mean that no reporting difference exists.
- **Partial result:** the system presents only the verified portion of the available result and makes the limitation visible.

## Core User Flow

```mermaid
flowchart TD
    A["Open FrameLESS"] --> B{"Signed in?"}
    B -- "No" --> C["Log in"]
    C -- "Invalid credentials" --> D["Inline login message"]
    D --> C
    C -- "Success" --> E["Home: URL input and recent analyses"]
    B -- "Yes" --> E

    E --> F["Paste public article URL"]
    E --> G["Open recent analysis"]
    F --> H{"Valid URL?"}
    H -- "No" --> I["Inline URL validation"]
    I --> F
    H -- "Yes" --> J["Analysis loading"]
    J --> K{"Analysis outcome"}

    K -- "Reader or partial result" --> L["Reader"]
    K -- "Retryable error" --> M["Error and New article"]
    M --> E
    G --> L

    L --> N["Tap A–G or I1 mark"]
    N --> O["Source-linked comparison sheet"]
    O --> L
    L --> E
```

## Screens and Interactions

| Screen | Main elements and user actions | Resulting transition or error handling |
| --- | --- | --- |
| **1. Login** | User ID field, password field, and **Log in** button. | Valid credentials open Home. Invalid credentials show a concise inline message and remain on Login. |
| **2. Home and Recent Analyses** | Article URL field, **Compare** button, recent-analysis cards, and refresh action. | A valid URL starts analysis. Selecting a history card opens its saved Reader result. An invalid URL shows inline feedback. |
| **3. Analysis Loading** | A clear progress message while FrameLESS searches related coverage and prepares Reader data. | The app proceeds to a Reader result, partial/withheld result, or retryable error. |
| **4. Reader** | Input article title, original-source link, original article text, A–G highlights, optional I1 stars, and **New article** action. | Selecting a highlighted A–G passage or I1 star opens source-linked evidence. A withheld or absent mark is explained rather than interpreted as “no difference.” |
| **5. Source-Linked Comparison Sheet** | Related article title, article-page link, evidence category, explanation, and highlighted passage from the related article. | Opening the link launches the page used for that comparison. Dismissing the sheet returns to Reader. |
| **6. Partial, Withheld, or Retryable State** | A concise explanation of incomplete comparison evidence, withheld I1 marks, or request failure. | The user can return to Home or start another article. The app never treats unavailable evidence as proof that no difference exists. |

## Current Iteration 2 Screens

<img width="383" height="593" alt="스크린샷 2026-10-21 오후 4 11 21" src="https://github.com/user-attachments/assets/0c92b801-4690-4e2e-a233-5c2eaa43622f" />

**Figure 1. Login.**  
A registered user signs in before accessing article comparison and their recent analysis history.

<img width="365" height="599" alt="스크린샷 2026-10-21 오후 4 11 29" src="https://github.com/user-attachments/assets/8da37409-dcd5-48cb-b9f6-57aa13273192" />


**Figure 2. Home and Recent Analyses.**  
The user can paste a public Korean news article URL to begin comparison or reopen a previous result from the recent-analysis list.


<img width="377" height="593" alt="스크린샷 2026-10-21 오후 4 11 39" src="https://github.com/user-attachments/assets/3e9d90b1-608d-45d7-9dcc-b45440d41858" />


**Figure 3. Reader — Withheld I1 Mark.**  
When the required evidence is insufficient, FrameLESS withholds the I1 star and explicitly explains that an absent mark does not mean that no difference exists.


<img width="385" height="595" alt="스크린샷 2026-10-21 오후 4 11 47" src="https://github.com/user-attachments/assets/ecc2473b-ec17-45ce-a934-f6fec140b0c0" />


**Figure 4. Reader — A–G Expression Difference.**  
A source passage with a supported expression difference is highlighted and labeled with its A–G mark. The reader can select the mark to inspect the related article.

<img width="389" height="596" alt="스크린샷 2026-10-21 오후 4 11 56" src="https://github.com/user-attachments/assets/5b862b4b-d690-4bf6-aca6-698dee2090c6" />


**Figure 5. Source-Linked Comparison Sheet.**  
After selecting an A–G mark, the reader can inspect the related article title, explanation category, highlighted passage, and link to the article page used for the comparison.
