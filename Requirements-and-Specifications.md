<h1 data-pm-slice="1 1 []"><span>Project: FrameLESS</span></h1><h2><span>Table of Contents</span></h2><ul data-spread="false"><li><p><a href="#1-document-revision-history"><span>1. Document Revision History</span></a></p></li><li><p><a href="#2-project-abstract"><span>2. Project Abstract</span></a></p></li><li><p><a href="#3-customer"><span>3. Customer</span></a></p></li><li><p><a href="#4-competitive-landscape"><span>4. Competitive Landscape</span></a></p></li><li><p><a href="#5-functional-requirements"><span>5. Functional Requirements</span></a></p></li><li><p><a href="#6-non-functional-requirements"><span>6. Non-Functional Requirements</span></a></p></li><li><p><a href="#7-user-interface-requirements"><span>7. User Interface Requirements</span></a></p></li></ul><h1><span>1. Document Revision History</span></h1>
Version | Date | Summary of Changes
-- | -- | --
0.1 | October 6, 2026 | Added the initial project abstract and Iteration 1 prototype requirements.
0.2 | October 21, 2026 | Updated the document for the Iteration 2 integrated application: authentication and analysis history, Reader-based A–G expression comparison, I1 evidence/withhold behavior, updated UI flow, and measurable evidence-quality requirements.

<h2><span>Current Iteration 2 Screens</span></h2><p><span>&lt;!-- Drag the current login screenshot here. --&gt;</span></p><p><strong><span>Figure 1. Login.</span></strong><br><span>A registered user signs in before accessing article comparison and their recent analysis history.</span></p><p><span>&lt;!-- Drag the current Home / recent-analysis screenshot here. --&gt;</span></p><p><strong><span>Figure 2. Home and Recent Analyses.</span></strong><br><span>The user can paste a public Korean news article URL to begin comparison or reopen a previous result from the recent-analysis list.</span></p><p><span>&lt;!-- Drag the current Reader screenshot showing “별표 판정을 보류했어요” here. --&gt;</span></p><p><strong><span>Figure 3. Reader — Withheld I1 Mark.</span></strong><br><span>When the required evidence is insufficient, FrameLESS withholds the I1 star and explicitly explains that an absent mark does not mean that no difference exists.</span></p><p><span>&lt;!-- Drag the current Reader screenshot showing the purple [C] highlight here. --&gt;</span></p><p><strong><span>Figure 4. Reader — A–G Expression Difference.</span></strong><br><span>A source passage with a supported expression difference is highlighted and labeled with its A–G mark. The reader can select the mark to inspect the related article.</span></p><p><span>&lt;!-- Drag the current “다른 기사” bottom-sheet screenshot here. --&gt;</span></p><p><strong><span>Figure 5. Source-Linked Comparison Sheet.</span></strong><br><span>After selecting an A–G mark, the reader can inspect the related article title, explanation category, highlighted passage, and original-source link.</span></p>Project: FrameLESS

Table of Contents

[1. Document Revision History](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Requirements-and-Specifications/_edit#1-document-revision-history)

[2. Project Abstract](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Requirements-and-Specifications/_edit#2-project-abstract)

[3. Customer](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Requirements-and-Specifications/_edit#3-customer)

[4. Competitive Landscape](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Requirements-and-Specifications/_edit#4-competitive-landscape)

[5. Functional Requirements](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Requirements-and-Specifications/_edit#5-functional-requirements)

[6. Non-Functional Requirements](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Requirements-and-Specifications/_edit#6-non-functional-requirements)

[7. User Interface Requirements](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Requirements-and-Specifications/_edit#7-user-interface-requirements)

1. Document Revision History

Version

Date

Summary of Changes

0.1

October 6, 2026

Added the initial project abstract and Iteration 1 prototype requirements.

0.2

October 21, 2026

Updated the document for the Iteration 2 integrated application: authentication and analysis history, Reader-based A–G expression comparison, I1 evidence/withhold behavior, updated UI flow, and measurable evidence-quality requirements.

2. Project Abstract

FrameLESS is an Android application for readers who want to inspect how multiple Korean news articles describe the same event. After signing in, a user can submit a public news article URL or reopen a previous analysis from their history. The system retrieves related coverage, verifies candidate articles against the input event, and presents the result in a source-linked Reader.

Rather than deciding which article is true, false, or politically neutral, FrameLESS displays only comparison results with traceable evidence. The Reader can highlight A–G expression differences between matched passages and may display an I1 star for a specific source passage only when the required comparison evidence is available. Each displayed mark can be opened to inspect the relevant passage from another article, its explanation, and the original article link. When comparison evidence is incomplete, the system withholds the corresponding mark and tells the reader that an absent mark does not mean that no difference exists.

The service is article-first rather than a curator-selected news feed. Its goal is to help users move from one article they already encountered to a transparent, evidence-oriented comparison of related reporting.

3. Customer

The general target audience is Korean online-news readers who want more context than a single article can provide. Our primary users are university students and other readers in their 20s and 30s who regularly encounter political or social news online and want a practical way to inspect how the same event is described elsewhere.

A typical user has read an article about a contested statement, public decision, or social event and wonders whether another outlet used different wording, emphasized a different detail, or discussed the same content differently. Searching for related articles manually and comparing long passages is time-consuming. FrameLESS starts from the article URL the user already has and connects selected passages to source-linked evidence from related coverage.

Returning users can also reopen their previous analyses from the recent-analysis list instead of repeating the same search.

4. Competitive Landscape

NAVER News helps readers discover articles from many publishers and provides related-news results and original article links. However, readers must manually determine which passages correspond and how the wording differs.

Ground News groups coverage of a story and provides outlet-level context, including political-bias labels and summaries. FrameLESS does not assign a political label to an outlet. Instead, it begins with a reader-selected article and focuses on sentence-level, source-linked comparison of specific passages.

Capability

NAVER News

Ground News

FrameLESS

Find coverage from multiple publishers

O

O

O

Show related coverage for an event

O

O

O

Start from a reader-provided article URL

X

X

O

Show outlet-level political-bias labels

X

O

X

Connect a displayed difference to matched original passages

X

X

O

Explain a sentence-level expression difference

X

X

O

Withhold a mark when comparison evidence is insufficient

X

X

O

FrameLESS does not claim that every event has clearly different coverage. It displays a difference only when the required evidence is available and otherwise makes the limitation visible to the user.

5. Functional Requirements

Current Scope — Iteration 2

FrameLESS remains an article-first Android application, not an administrator-curated news feed. In the current scope, a registered user signs in, starts a new analysis from a public Korean news article URL or reopens a previous analysis, and inspects source-linked Reader results.

The core experience is the Reader: A–G marks indicate supported expression differences between matched passages, while an I1 star is displayed only for a specific source passage when the required comparison evidence is available. Topic recommendation, outlet political-label visualization, and a general news feed are outside the current scope.

User Stories and Acceptance Criteria

FR-01. Sign in and access recent analyses

User story. As a registered user, I want to sign in and view my recent analyses, so that I can continue reading from previous work on any session.

Acceptance criteria.

AC-01. Given that I enter valid account credentials, when I select Log in, then the app opens the home screen with the article-input field and my recent analyses.

AC-02. Given that my credentials are invalid, when I select Log in, then the app remains on the login screen and shows a concise error message without exposing internal server details.

FR-02. Submit a new article for comparison

User story. As a news reader, I want to submit a public Korean news article URL, so that I can start a comparison from an article I am already reading.

Acceptance criteria.

AC-01. Given that I enter a valid public article URL, when I select Compare, then the app starts one analysis request and shows a loading state.

AC-02. Given that the URL field is empty or invalid, when I select Compare, then the app shows inline validation feedback and does not start an analysis request.

FR-03. Read an evidence-oriented comparison result

User story. As a news reader, I want to read the original input article with visible comparison marks, so that I can identify which parts have source-linked comparison evidence.

Acceptance criteria.

AC-01. Given that the analysis returns a supported A–G expression difference, when the Reader opens, then the relevant source passage is highlighted and shows its A–G mark.

AC-02. Given that no supported A–G difference is available for an article, when the Reader opens, then the app clearly states that no A–G difference is displayed for that analysis.

AC-03. Given that the user is reading a result, when they select Open original article, then the app opens the input article’s original URL.

FR-04. Handle I1 evidence and withheld marks carefully

User story. As a news reader, I want FrameLESS to make its evidence limits visible, so that I do not mistake an unverified absence for a conclusion.

Acceptance criteria.

AC-01. Given that the system has a verified I1 item, a valid source span, and one or more checked comparison articles, when the Reader opens, then the app displays a selectable star next to the relevant source passage.

AC-02. Given that the evidence required for an I1 mark is incomplete, when the Reader opens, then the app withholds the star and explains that an absent mark does not mean that no difference exists.

FR-05. Inspect source-linked comparison evidence

User story. As a news reader, I want to open the source passages behind an A–G or I1 mark, so that I can assess the comparison in its original reporting context.

Acceptance criteria.

AC-01. Given that I select an A–G mark, when the comparison sheet opens, then I can see the related article title, expression-difference category, relevant highlighted passage, and original article link.

AC-02. Given that I select a displayed I1 star, when its detail sheet opens, then I can see the marked source content and the number of checked comparison articles.

AC-03. Given that I select a source link, when the action is completed, then the app opens the corresponding original article URL.

FR-06. Reopen a previous analysis

User story. As a returning reader, I want to reopen a recent analysis, so that I can revisit its Reader result without entering the article URL again.

Acceptance criteria.

AC-01. Given that I have previous analyses, when I open the home screen, then the app displays a recent-analysis list with the article title, source, time, and result status.

AC-02. Given that I select a recent-analysis card, when the saved result is available, then the app opens the corresponding Reader result.

FR-07. Recover from partial or failed analysis safely

User story. As a news reader, I want clear feedback when analysis is partial or unavailable, so that I can understand the limitation and start another article if necessary.

Acceptance criteria.

AC-01. Given that an analysis produces only partial evidence, when the Reader opens, then the app labels the result as partial or withheld and does not present missing marks as a conclusion.

AC-02. Given that retrieval or analysis fails, when the request ends, then the loading state stops and the app provides a concise retry path or New article action.

6. Non-Functional Requirements

Quality Attributes and Measurable Targets

ID

Requirement

Verification Method

NFR-01

The app shall display input-validation feedback or an analysis-loading state within 1 second after a user submits a URL.

Manual timing on the emulator and Galaxy S23.

NFR-02

For at least 80% of 10 attempts using prepared, publicly accessible article URLs, the app shall reach a terminal state—Reader result, partial/withheld result, or retryable error—within 120 seconds.

Record request start and terminal-state times.

NFR-03

During 10 consecutive test runs, the Android app shall complete without a crash.

Run prepared test cases on the emulator and Galaxy S23.

NFR-04

In a manually reviewed set of five events, at least 80% of retrieved comparison candidates shall be judged by two team members to cover the same event as the input article.

Two reviewers independently label candidate articles and record the resulting precision.

NFR-05

100% of displayed A–G marks shall link to a valid source passage and a related comparison passage.

Inspect every displayed A–G mark in the five-event test set.

NFR-06

100% of displayed I1 stars shall contain a valid marked source span, non-empty source evidence, and a checked-comparison-article count of at least one.

Inspect each displayed I1 item in the test set.

NFR-07

100% of displayed comparison items shall provide an article title and an original-article link.

Inspect every displayed comparison item in the five-event test set.

NFR-08

The interface shall not label an outlet or claim as “correct,” “incorrect,” “true,” “false,” or politically biased. It shall present source-linked evidence and uncertainty states instead.

UI copy review before each release.

NFR-09

The production API shall use HTTPS. External news-retrieval and LLM credentials shall remain on the server rather than in the Android client. Authenticated analysis history shall be accessible only after account authentication.

Review deployed API URL, Android repository, and authenticated-session behavior.

NFR-10

The MVP shall run on the development Android emulator and the team’s Galaxy S23 test device.

Execute the end-to-end flow on both environments.

7. User Interface Requirements

UI Scope and Principles

The current interface supports an article-first journey with account-based analysis history. FrameLESS does not ask users to browse an administrator-selected news feed. Instead, users sign in, enter an article URL or reopen a previous analysis, and inspect source-linked evidence in the Reader.

The interface uses evidence-oriented language.

A–G expression difference: a supported difference in wording between matched passages. It is not a political-bias score or a statement that one article is correct.

I1 star: a limited observation about a specific marked source passage in the checked comparison set. It is displayed only when the required evidence is available.

Withheld mark: an evidence condition was not satisfied. It does not mean that no reporting difference exists.

Partial result: the system presents only the verified portion of the available result and makes the limitation visible.

Core User Flow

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

Screens and Interactions

Screen

Main elements and user actions

Resulting transition or error handling

1. Login

User ID field, password field, and Log in button.

Valid credentials open Home. Invalid credentials show a concise inline message and remain on Login.

2. Home and Recent Analyses

Article URL field, Compare button, recent-analysis cards, and refresh action.

A valid URL starts analysis. Selecting a history card opens its saved Reader result. An invalid URL shows inline feedback.

3. Analysis Loading

A clear progress message while FrameLESS searches related coverage and prepares Reader data.

The app proceeds to a Reader result, partial/withheld result, or retryable error.

4. Reader

Input article title, original-source link, original article text, A–G highlights, optional I1 stars, and New article action.

Selecting a highlighted A–G passage or I1 star opens source-linked evidence. A withheld or absent mark is explained rather than interpreted as “no difference.”

5. Source-Linked Comparison Sheet

Related article title, original-source link, evidence category, explanation, and highlighted passage from the related article.

Opening the original-source link launches the article URL. Dismissing the sheet returns to Reader.

6. Partial, Withheld, or Retryable State

A concise explanation of incomplete comparison evidence, withheld I1 marks, or request failure.

The user can return to Home or start another article. The app never treats unavailable evidence as proof that no difference exists.

Current Iteration 2 Screens

<img width="383" height="593" alt="스크린샷 2026-10-21 오후 4 11 21" src="https://github.com/user-attachments/assets/502539c2-e06e-4666-a298-a08bd0576979" />


Figure 1. Login.
A registered user signs in before accessing article comparison and their recent analysis history.

<img width="365" height="599" alt="스크린샷 2026-10-21 오후 4 11 29" src="https://github.com/user-attachments/assets/0a708aaa-688a-43f2-a722-79d7b9f22efc" />


Figure 2. Home and Recent Analyses.
The user can paste a public Korean news article URL to begin comparison or reopen a previous result from the recent-analysis list.

<img width="377" height="593" alt="스크린샷 2026-10-21 오후 4 11 39" src="https://github.com/user-attachments/assets/5c578e55-5c64-4d82-961e-090d6690a329" />


Figure 3. Reader — Withheld I1 Mark.

When the required evidence is insufficient, FrameLESS withholds the I1 star and explicitly explains that an absent mark does not mean that no difference exists.

<img width="385" height="595" alt="스크린샷 2026-10-21 오후 4 11 47" src="https://github.com/user-attachments/assets/cb905d01-07f7-4ce7-b3fb-ffc5962b50dc" />


Figure 4. Reader — A–G Expression Difference.

A source passage with a supported expression difference is highlighted and labeled with its A–G mark. The reader can select the mark to inspect the related article.

<img width="389" height="596" alt="스크린샷 2026-10-21 오후 4 11 56" src="https://github.com/user-attachments/assets/5c5e18d7-a54a-421a-ae85-bb85a67ad6ae" />



Figure 5. Source-Linked Comparison Sheet.

After selecting an A–G mark, the reader can inspect the related article title, explanation category, highlighted passage, and original-source link.