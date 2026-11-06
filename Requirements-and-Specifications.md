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
| 0.5 | November 6, 2026 | Updated the document for the Iteration 3 application: Web client, news feed, search, saved articles, and account registration. |

# 2. Project Abstract

FrameLESS is an Android and Web application for readers who want to inspect how multiple Korean news articles describe the same event. After signing in, a user browses a feed of stored articles, reads one in full, and inspects analysis that was prepared before reading.

Rather than deciding which article is true, false, or politically neutral, FrameLESS displays only comparison results with traceable evidence. The Reader can highlight A–G expression differences between matched passages. Each displayed mark can be opened to inspect the relevant passage from another article, its explanation, and a link to the article page used as evidence.

# 3. Customer

The general target audience is Korean online-news readers who want more context than a single article can provide. Our primary users are university students and other readers in their 20s and 30s who regularly encounter political or social news online and want a practical way to inspect how the same event is described elsewhere.

A typical user has read an article about a contested statement, public decision, or social event and wonders whether another outlet used different wording, emphasized a different detail, or discussed the same content differently. Searching for related articles manually and comparing long passages is time-consuming. FrameLESS marks expressions in a stored article and connects them to source-linked evidence from related coverage.

Returning users can also reopen saved articles and follow the publishers they read often.

# 4. Competitive Landscape

**NAVER News** helps readers discover articles from many publishers and provides related-news results and original article links. However, readers must manually determine which passages correspond and how the wording differs.

**Ground News** groups coverage of a story and provides outlet-level context, including political-bias labels and summaries. FrameLESS does not assign a political label to an outlet. Instead, it begins with a reader-selected article and focuses on sentence-level, source-linked comparison of specific passages.

| Capability | NAVER News | Ground News | FrameLESS |
| --- | :---: | :---: | :---: |
| Find coverage from multiple publishers | O | O | O |
| Show related coverage for an event | O | O | O |
| Show outlet-level political-bias labels | X | O | X |
| Connect a displayed difference to matched original passages | X | X | O |
| Explain a sentence-level expression difference | X | X | O |
| Withhold a mark when comparison evidence is insufficient | X | X | O |

FrameLESS does not claim that every event has clearly different coverage. It displays a difference only when the required evidence is available and otherwise makes the limitation visible to the user.

# 5. Functional Requirements

## Current Scope — Iteration 3

FrameLESS is a read-focused application on Android and Web. In the current scope, a user registers or signs in, browses or searches stored articles, and inspects source-linked Reader results.

The core experience is the Reader: A–G marks indicate supported expression differences between matched passages. Topic recommendation, outlet political-label visualization, automatic article collection, and analysis during a read request are outside the current scope.

## User Stories and Acceptance Criteria

The stories chosen for the user acceptance test are frozen in `specs/testing/acceptance-v1.spec.md`: UAT-01 covers FR-01, UAT-02 covers FR-08, UAT-03 covers FR-09, UAT-04 covers FR-03, UAT-05 covers FR-05, and UAT-06 covers FR-10.

### FR-01. Create an account and sign in

**User story.** As a news reader, I want to create an account and stay signed in, so that my saved articles and followed publishers are available when I return.

**Acceptance criteria.**

- **AC-01.** Given that I enter valid account credentials, when I select **Log in**, then the app opens the news feed.
- **AC-02.** Given that my credentials are invalid, when I select **Log in**, then the app remains on the login screen and shows a concise error message without exposing internal server details.
- **AC-03.** Given a signed-out clean install or browser session, when I create a valid ordinary account and reopen the client, then I am signed in again. After I log out, protected news content is no longer available.

### FR-02. Preview the article-link entry point

**User story.** As a reader whose search found nothing, I want to enter a public article URL and see that this analysis is being prepared, so that I know the next step without being misled.

**Acceptance criteria.**

- **AC-01.** Given that a search returned no article under the All filter and I enter a valid public `http` or `https` URL, when I continue, then the app says that the feature is being prepared and that the URL was not uploaded or saved. It sends no request.
- **AC-02.** Given that the URL field is empty or invalid, when I continue, then the app shows inline validation feedback and sends no request.

### FR-03. Read an evidence-oriented comparison result

**User story.** As a news reader, I want to read the stored article with visible comparison marks, so that I can identify which parts have source-linked comparison evidence.

**Acceptance criteria.**

- **AC-01.** Given that the analysis returns a supported A–G expression difference, when the Reader opens, then the relevant source passage is highlighted. Selecting it shows a natural-language label for its A–G category.
- **AC-02.** Given that no supported A–G difference is available for an article, when the Reader opens, then the app clearly states that no A–G difference is displayed for that analysis.
- **AC-03.** Given that the user is reading a result, when they select **Open original article**, then the app opens the article’s original URL.
- **AC-04.** Given an article whose analysis is ready, when I scroll it and turn markers off and on in Android or select a marker in Web, then the complete stored article stays readable, and the analysis presentation does not replace or corrupt its text.

### FR-04. Handle I1 evidence and withheld marks carefully

**User story.** As a news reader, I want FrameLESS to make its evidence limits visible, so that I do not mistake an unverified absence for a conclusion.

**Acceptance criteria.**

- **AC-01.** Given that the system has a verified I1 item, a valid source span, and at least two independent comparison articles that have been fully reviewed, when the separate absence review is complete, then the app displays a selectable star next to the relevant source passage.
- **AC-02.** Given that the evidence required for an I1 mark is incomplete, when the Reader opens, then the app withholds the star and explains that an absent mark does not mean that no difference exists.

**Comparison-set rule.** For I1, an independent comparison article is a separately fetched and fully reviewed report text after the input article and near-duplicate copies have been removed from the comparison set. Candidate selection prefers verified reports from other publishers when available. If discovery verifies no external publisher, same-publisher reports may remain as a fallback; therefore, “independent” does not guarantee editorial independence in every result. The I1 statement is limited to the distinct, reviewed texts shown for that analysis, not all coverage of the event.

### FR-05. Inspect source-linked comparison evidence

**User story.** As a news reader, I want to open the source passages behind an A–G mark, so that I can assess the comparison in its original reporting context.

**Acceptance criteria.**

- **AC-01.** Given that I select an A–G mark, when the comparison sheet opens, then I can see the related article title, expression-difference category, relevant highlighted passage, and a link to the article page used for the comparison.
- **AC-02.** *Deferred with FR-04.*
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
- **AC-02.** Given that the article or its analysis cannot be loaded, when the request ends, then the loading state stops, and the article stays readable if its text loaded.

### FR-08. Browse the news feed

**User story.** As a news reader, I want to browse politics and society articles from all publishers or only those I follow, so that I can choose what to read.

**Acceptance criteria.**

- **AC-01.** Given that I am signed in, when I change between Politics and Society and between Latest and Following, then every visible row satisfies the selected category and scope, and opening a row shows that exact article.
- **AC-02.** Given that the selected category has no article from my followed publishers, when I open Following, then the app shows a distinct empty state with an action that returns to Latest.

### FR-09. Search the articles in the feed

**User story.** As a news reader, I want to search all feed articles, so that I can find coverage of a specific topic or publisher.

**Acceptance criteria.**

- **AC-01.** Given that I am signed in, when I search a title term, a publisher, or a body-only term, then matching feed-visible rows appear in deterministic pages under the default All filter, and an article available only as comparison evidence does not appear.
- **AC-02.** Given search results, when I select Politics or Society, then the results narrow to that category. When I clear or close search, the ordinary feed returns with my previous category and scope.

### FR-10. Keep saved articles synchronized per account

**User story.** As a returning reader, I want saved articles to follow my account across devices, so that I can reopen them later.

**Acceptance criteria.**

- **AC-01.** Given the same signed-in account on Android and Web, when I save an article on Android and later remove it on Web, then each client shows the same server-owned state after refresh.
- **AC-02.** Given a second account, when it signs in on either client, then no saved row or saved indicator from the first account appears.

# 6. Non-Functional Requirements

## Quality Attributes and Measurable Targets

The targets below are requirements, not claims that they have all been met. Recorded outcomes and unverified items are listed in the separate Testing Documentation.

| ID | Requirement | Verification Method |
| --- | --- | --- |
| NFR-01 | The app shall display content or a loading state within **1 second** after a user opens an article or changes the feed category. | Manual timing on the emulator and Galaxy S22. |
| NFR-02 | *Retired in version 0.5. It covered URL-analysis time, which is no longer in the app's main flow. See NFR-11.* | — |
| NFR-03 | During **10 consecutive test runs**, the Android app shall complete without a crash. | Run prepared test cases on the emulator and Galaxy S22. |
| NFR-04 | In a manually reviewed set of **five events** (21–25 comparison articles), at least **80%** of comparison articles shall be judged to cover the same event as the source article. | Two reviewers independently label every comparison article; report the fraction both reviewers accept as same-event and record disagreements. |
| NFR-05 | **100%** of displayed A–G marks shall link to a valid source passage and a related comparison passage. | Inspect every displayed A–G mark in the five-event test set. |
| NFR-06 | *Retired in version 0.5. It covered I1 stars, which are deferred with FR-04.* | — |
| NFR-07 | **100%** of displayed comparison items shall provide an article title and a link to the article page used for the comparison. | Inspect every displayed comparison item in the five-event test set. |
| NFR-08 | The interface shall not label an outlet or claim as “correct,” “incorrect,” “true,” “false,” or politically biased. It shall present source-linked evidence and uncertainty states instead. | UI copy review before each release. |
| NFR-09 | The production API shall use HTTPS. External news-retrieval and LLM credentials shall not be in the Android or Web client. Feed, article, analysis, and saved-article endpoints shall be accessible only after account authentication. | Review deployed API URL, Android repository, and authenticated-session behavior. |
| NFR-10 | The MVP shall run on the development Android emulator and the team’s Galaxy S22 test device. | Execute the end-to-end flow on both environments. |
| NFR-11 | No read request shall start a model call. An article shall stay readable when its analysis is unavailable. | Code review and backend tests of the read endpoints; Reader state tests. |

# 7. User Interface Requirements

## UI Scope and Principles

The current interface supports a reading journey. Users sign in, browse or search stored articles, and inspect source-linked evidence in the Reader. Detailed wireframes and states are in `specs/ui/news-app-v1-ui.md`.

The interface uses evidence-oriented language.

- **A–G expression difference:** a supported difference in wording between matched passages. It is not a political-bias score or a statement that one article is correct.

  | Code | Meaning | Android label |
  | --- | --- | --- |
  | A | A reporting verb that takes the same quotation with a different attitude (말했다 / 일축했다) | 보도 태도가 드러나는 표현 |
  | B | A different noun for the same statement or issue (발언 / 망언) | 발언을 규정하는 표현 |
  | C | A predicate that gives the same action different force or legitimacy (요청 / 촉구) | 행위를 규정하는 표현 |
  | D | A degree word on the same figure or fact (늘었다 / 급증했다) | 정도를 강조하는 표현 |
  | E | The reporter's evaluative word for the same object (하필, 졸속) | 평가·감정이 담긴 표현 |
  | F | A name carrying a judgment for the same referent (피의자 / 범인) | 한쪽의 명명이 반영된 표현 |
  | G | A different certainty stage in the reporter's predicate: assertion, inference, or hearsay (했다 / 전망이다 / 알려졌다) | 확신·범주화가 드러나는 표현 |

- **I1 star:** deferred. It is not displayed in the current product.
- **Withheld candidate:** a candidate that is not the reporter's wording, does not state the same content as the other passage, differs only in numbers, dates, or the amount of information, or shows no real difference in attitude. It is not shown to users and does not mean that no reporting difference exists.
- **Partial result:** the system presents only the verified portion of the available result and makes the limitation visible.

## Core User Flow

```mermaid
flowchart TD
    A["Open FrameLESS"] --> B{"Signed in?"}
    B -- "No" --> C["Log in or register"]
    C -- "Invalid input" --> D["Inline message"]
    D --> C
    C -- "Success" --> E["Feed: Politics or Society, Latest or Following"]
    B -- "Yes" --> E

    E --> F["Search"]
    F --> G{"Results?"}
    G -- "Yes" --> H["Reader: full stored article"]
    G -- "No" --> I["Empty state with article-link preview"]
    I --> F
    E --> H
    E --> S["Saved articles"]
    S --> H

    H --> K{"Analysis available?"}
    K -- "Yes" --> L["Highlighted expressions"]
    K -- "No" --> M["Article stays readable, with a message"]
    L --> P["Finding explanation"]
    P --> Q{"Comparison exists?"}
    Q -- "Yes" --> R["Publisher pages with exact passages and original link"]
    Q -- "No" --> H
    R --> H
    H --> E
```

## Screens and Interactions

| Screen | Main elements and user actions | Resulting transition or error handling |
| --- | --- | --- |
| **1. Login and Registration** | Login takes an email or username and a password. Registration takes an email, username, password, and password confirmation. | Valid credentials open the Feed. Invalid credentials show a concise inline message and remain on Login. |
| **2. Feed** | Politics and Society tabs, Latest and Following scopes, followed-publisher settings, article rows with publisher, time, and headline, and pagination. | Selecting a row opens the Reader. Empty, loading, and error states have their own messages. |
| **3. Search** | Query field, All, Politics, and Society filters, and article rows. | Clearing search restores the previous feed. A search with no result offers the article-link preview, which sends no request. |
| **4. Reader** | Exact stored title and body, publisher, time, category, original link, A–G highlights, and save action. Android has a marker toggle. Web has an always-visible analysis rail. | Selecting a highlighted A–G passage opens source-linked evidence. An absent mark is explained rather than interpreted as “no difference.” |
| **5. Source-Linked Comparison Sheet** | Natural-language label, one overview, and up to three publisher pages with the related article title, article-page link, and highlighted passage. | Opening the link launches the page used for that comparison. Dismissing the sheet returns to Reader. |
| **6. Analysis States** | A concise explanation when no expression is displayable, analysis is partial or unavailable, or a request failed. | The article stays readable, and the user can return to the Feed. The app never treats unavailable evidence as proof that no difference exists. |
| **7. Saved Articles and Account Menu** | Saved articles in recent-save order, and account actions including logout. | Saved state follows the account across clients. Logging out returns to Login. |

## Current Iteration 3 Screens

<img width="300" height="650" alt="Login" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/01-login.jpg" />

**Figure 1. Login.**  
A user signs in with an email or username and a password, or opens registration.

<img width="300" height="650" alt="News Feed" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/02-feed.jpg" />

**Figure 2. News Feed.**  
The default screen lists articles by category, with the publisher, time, and headline of each article.

<img width="300" height="650" alt="Feed Scope" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/03-feed-scope.jpg" />

**Figure 3. Feed Scope.**  
The reader chooses between articles from all publishers and articles from followed publishers.

<img width="300" height="650" alt="Manage Followed Publishers" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/04-manage-publishers.jpg" />

**Figure 4. Manage Followed Publishers.**  
The reader selects which publishers to follow. The selection changes the Following feed and does not change article analysis.

<img width="300" height="650" alt="Reader with Expression Analysis" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/05-reader.jpg" />

**Figure 5. Reader with Expression Analysis.**  
A stored article with an analyzed expression highlighted and underlined. A toggle turns expression analysis on and off.

<img width="300" height="650" alt="Expression Preview" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/06-finding-preview.jpg" />

**Figure 6. Expression Preview.**  
Selecting a highlighted expression opens a preview with its label and explanation, and an action to compare other articles.

<img width="300" height="650" alt="Comparison with Other Articles" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/07-comparison-sheet.jpg" />

**Figure 7. Comparison with Other Articles.**  
The sheet shows an overview and the corresponding passage highlighted in another article. The reader can move between articles and open the original.

<img width="300" height="650" alt="Saved Articles" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-3/08-saved-articles.jpg" />

**Figure 8. Saved Articles.**  
Articles the reader saved are listed in recent-save order.

## Iteration 2 Screens (History)

<img width="383" height="593" alt="스크린샷 2026-10-21 오후 4 11 21" src="https://github.com/user-attachments/assets/0c92b801-4690-4e2e-a233-5c2eaa43622f" />

**Figure 9. Login.**  
A registered user signs in before accessing article comparison and their recent analysis history.

<img width="365" height="599" alt="스크린샷 2026-10-21 오후 4 11 29" src="https://github.com/user-attachments/assets/8da37409-dcd5-48cb-b9f6-57aa13273192" />


**Figure 10. Home and Recent Analyses.**  
The user can paste a public Korean news article URL to begin comparison or reopen a previous result from the recent-analysis list.


<img width="377" height="593" alt="스크린샷 2026-10-21 오후 4 11 39" src="https://github.com/user-attachments/assets/3e9d90b1-608d-45d7-9dcc-b45440d41858" />


**Figure 11. Reader — Withheld I1 Mark.**  
When the required evidence is insufficient, FrameLESS withholds the I1 star and explicitly explains that an absent mark does not mean that no difference exists.


<img width="385" height="595" alt="스크린샷 2026-10-21 오후 4 11 47" src="https://github.com/user-attachments/assets/ecc2473b-ec17-45ce-a934-f6fec140b0c0" />


**Figure 12. Reader — A–G Expression Difference.**  
A source passage with a supported expression difference is highlighted and labeled with its A–G mark. The reader can select the mark to inspect the related article.

<img width="389" height="596" alt="스크린샷 2026-10-21 오후 4 11 56" src="https://github.com/user-attachments/assets/5b862b4b-d690-4bf6-aca6-698dee2090c6" />


**Figure 13. Source-Linked Comparison Sheet.**  
After selecting an A–G mark, the reader can inspect the related article title, explanation category, highlighted passage, and link to the article page used for the comparison.
