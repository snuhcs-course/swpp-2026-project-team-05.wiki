# Project: FrameLESS

## Table of contents

* [1. Document Revision History]()
* [2. Project Abstract]()
* [3. Customer]()
* [4. Competitive Landscape]()
* [5. Functional Requirements]()
* [6. Non-Functional Requirements]()
* [7. User Interface Requirements]()

<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>1. Document Revision History</span></h1>
Version | Date | Summary of changes
-- | -- | --
0.1 | October 6, 2026 | Added the project abstract, target customers, and competitive landscape.

<p><span>FrameLESS provides the original passages and source links behind its comparisons so readers can assess each result in context. It does not claim that every event will have articles presenting opposing views.</span></p></body></html><!--EndFragment-->
</body>
</html># 1. Document Revision History

| Version | Date | Summary of changes |
| --- | --- | --- |
| 0.1 | October 6, 2026 | Added the project abstract, target customers, and competitive landscape. |

# 2. Project Abstract

FrameLESS is an Android application that helps readers compare how different news articles report the same event. A user enters the URL of a news article, and the application finds related coverage, checks whether the articles concern the same event, and connects claims in the input article to relevant passages in other articles. It presents claims that other sources also report and passages that offer a rebuttal or a different interpretation, alongside the original wording and links to the source articles. This allows readers to inspect the evidence and context themselves. FrameLESS does not determine which article is correct or assign a political label to an outlet; its purpose is to make similarities and differences in reporting easier to examine.

# 3. Customer

The general target audience is people who read Korean online news and want to understand an event beyond a single article. Our primary customers are university students and young professionals in their 20s and 30s who follow political or social issues but have limited time to search for and compare several reports manually.

A typical user has just read an article about a contested statement, public decision, or social event. They want to know which parts other sources also report and whether another article describes the same point differently. By starting with the article URL the user already has, FrameLESS helps them compare relevant original passages and open the source articles for further context.

# 4. Competitive Landscape

**NAVER News** helps readers discover articles from many publishers and provides related-news results and links to original articles. Readers can use it to find more coverage, but they must compare the wording and claims across articles themselves. [[NAVER News search service description](https://help.naver.com/service/5603/contents/19109?lang=ko)](https://help.naver.com/service/5603/contents/19109?lang=ko), [[related-news feature](https://help.naver.com/service/5603/bookmark/19113?osType=COMMONOS)](https://help.naver.com/service/5603/bookmark/19113?osType=COMMONOS)

**Ground News** groups coverage of a story and helps readers compare sources, including their political-bias ratings and summaries of how outlets cover an issue. FrameLESS focuses on a claim in the article selected by the user and the original passages in other articles that address that claim. [[Ground News product overview](https://ground.news/about)](https://ground.news/about), [[Bias Comparison feature](https://help.ground.news/en/articles/3189505)](https://help.ground.news/en/articles/3189505)

| Capability | NAVER News | Ground News | FrameLESS |
| --- | :---: | :---: | :---: |
| Find coverage from multiple publishers | O | O | O |
| Show related coverage for an event | O | O | O |
| Present outlet-level political-bias ratings | X | O | X |
| Connect a claim in the selected article to corresponding original passages in other articles | X | X | O |
| Distinguish matching reports from rebuttals or different interpretations of a claim | X | X | O |

FrameLESS provides the original passages and source links behind its comparisons so readers can assess each result in context. It does not claim that every event will have articles presenting opposing views.

# 5. Functional Requirements

### Iteration 1 Scope

FrameLESS is an article-first Android prototype, not an administrator-curated news feed. In Iteration 1, a user submits a public Korean news article URL, the system retrieves coverage of the same event, and the user inspects source-linked comparison results. Account management, personal archives, topic recommendations, and political-leaning visualization are outside the scope of this iteration.

### User Stories and Acceptance Criteria

#### FR-01. Submit an article for comparison

**User story.** As a news reader, I want to submit a Korean news article URL, so that I can start a comparison from an article I am already reading.

**Acceptance criteria.**

- Given that I enter a valid public news article URL, when I select **Compare this article**, then the app starts one analysis request and shows the analysis-loading screen.
- Given that the URL field is empty or invalid, when I select **Compare this article**, then the app shows an inline validation message and does not start an analysis request.

#### FR-02. Retrieve same-event coverage

**User story.** As a news reader, I want FrameLESS to retrieve other articles about the same event, so that I can compare how the event is reported beyond the input article.

**Acceptance criteria.**

- Given that relevant coverage is available, when the analysis is completed, then the result screen displays the input article, the detected event, and the retrieved comparison result.
- Given that fewer than two related articles can be retrieved, when the analysis is completed, then the app shows the no-related-coverage state instead of presenting a multi-source comparison as if it were available.

#### FR-03. Show evidence-oriented comparison categories

**User story.** As a news reader, I want to distinguish reporting that appears across multiple sources from reporting that is rebutted or interpreted differently, so that I can identify where coverage aligns and where it differs.

**Acceptance criteria.**

- Given that the system finds comparable claims or sentences, when the comparison result is displayed, then it groups them into **reported by multiple sources** and **rebutted or interpreted differently**.
- Given that a comparison item is displayed, when I read its label and description, then the interface does not declare an outlet, claim, or interpretation to be “correct,” “incorrect,” or politically “neutral.”

#### FR-04. Inspect source-linked sentences

**User story.** As a news reader, I want to open the source sentences behind a comparison item, so that I can verify the comparison in the original reporting context.

**Acceptance criteria.**

- Given that I select a comparison card, when the sentence-comparison screen opens, then I can see the relevant sentence from the input article and corresponding sentence(s) from other sources.
- Given that I select **Open original article** for a displayed source, when the link is opened, then the app directs me to that source’s original article URL.

#### FR-05. Handle insufficient coverage clearly

**User story.** As a news reader, I want to know when there is not enough same-event coverage to compare, so that I do not mistake missing evidence for a conclusion about an article.

**Acceptance criteria.**

- Given that related coverage is unavailable or insufficient, when the result screen is shown, then the app explains that a multi-source comparison could not be prepared.
- Given that I am in the no-related-coverage state, when I select **New article**, then the app returns me to the article-input screen.

#### FR-06. Recover from analysis failures

**User story.** As a news reader, I want a clear recovery path when retrieval or analysis fails, so that I can try again without being left on a loading screen.

**Acceptance criteria.**

- Given that the server returns a retrieval or analysis error, when the request ends, then the loading state stops and the app shows a concise error message without exposing internal implementation details.
- Given that an analysis error is displayed, when I edit the URL or enter another article and submit it again, then I can start a new analysis request.

# 6. Non-Functional Requirements

### Quality Attributes and Measurable Targets

| ID | Requirement | Verification Method |
|---|---|---|
| NFR-01 | The app shall display input validation feedback or the loading state within **1 second** after the user submits a URL. | Manual timing on the emulator and Galaxy S23. |
| NFR-02 | For at least **80% of 10 attempts** using prepared, publicly accessible article URLs, the app shall reach a terminal state—comparison result, no-related-coverage result, or retryable error—within **120 seconds**. | Record start and terminal-state times during prototype testing. |
| NFR-03 | During **10 consecutive test runs**, the Android app shall complete without a crash. | Run the prepared test cases on the emulator and Galaxy S23. |
| NFR-04 | In a manually reviewed set of **five events**, at least **80%** of retrieved related articles shall be judged by two team members to cover the same event as the input article. | Two reviewers independently label retrieved articles as same-event or not; compare the agreement and resulting precision. |
| NFR-05 | In the same test set, at least **70%** of displayed comparison groups shall be judged by two team members to contain source sentences that genuinely address the same claim or issue. | Two reviewers inspect the displayed source sentences and record agreement. |
| NFR-06 | **100%** of displayed comparison items shall provide a source title or publisher and an original-article link. | Inspect every displayed item in the five-event test set. |
| NFR-07 | The interface shall not use a final label such as “correct,” “incorrect,” “true,” “false,” or a political-bias score for an outlet or claim. It shall present source-linked comparison evidence instead. | UI text review before each release. |
| NFR-08 | The production API shall use HTTPS, and API credentials for external news retrieval and LLM analysis shall remain on the server rather than in the Android client. Iteration 1 requires no user account or persistent personal profile. | Review deployed API URL, client repository, and server configuration. |
| NFR-09 | The MVP shall run on the Android emulator used for development and on the team’s Galaxy S23 test device. | Execute the end-to-end flow on both environments. |

# 7. User Interface Requirements

### UI Scope and Principles

The Iteration 1 interface supports one focused, article-first journey. FrameLESS does not ask users to browse an administrator-selected feed. Instead, it starts with an article the user has already chosen and makes the evidence behind the comparison visible through original source sentences and links.

The UI uses evidence-oriented language. “Reported by multiple sources” means that the system found corresponding sentences in multiple retrieved articles. “Rebutted or interpreted differently” describes a difference in reported wording or interpretation; it does not mean that FrameLESS has decided which source is correct.

### Core User Flow

```mermaid
flowchart TD
    A["Article URL input"] --> B{"Valid URL?"}
    B -- "No" --> C["Inline validation message"]
    C --> A
    B -- "Yes" --> D["Analysis loading"]
    D --> E{"Analysis outcome"}
    E -- "Comparison available" --> F["Comparison result"]
    F --> G["Sentence comparison"]
    G --> F
    E -- "Insufficient coverage" --> H["No-related-coverage state"]
    E -- "Analysis unavailable" --> I["Inline error on input screen"]
    H --> A
    I --> A
```

### Screens and Interactions

| Screen | Main elements and user actions | Resulting transition or error handling |
|---|---|---|
| **1. Article URL Input** | News article URL field and **Compare this article** button. The screen also explains that FrameLESS does not determine which outlet is right. | A valid URL starts analysis. An empty or invalid URL remains on this screen with inline feedback. |
| **2. Analysis Loading** | Clear progress message: FrameLESS is finding coverage of the same event. | The app proceeds to a comparison result, no-related-coverage state, or retryable error state. |
| **3. Comparison Result** | Input-article card, detected-event card, **reported by multiple sources** cards, and **rebutted or interpreted differently** cards. The user can select **New article** or open the input article. | Selecting a comparison card opens the sentence-comparison screen. Selecting **New article** returns to the input screen. |
| **4. Sentence Comparison** | The selected comparison item, the relevant input-article sentence, corresponding sentences from other sources, and an **Open original article** action for each source. | Opening a source launches its original URL. **Back** returns to the comparison result. |
| **5. No Related Coverage** | The input article and detected event remain visible, along with a clear explanation that enough same-event coverage was not found. | **New article** returns the user to the input screen. The app does not infer bias or correctness from unavailable coverage. |
| **6. Retryable Analysis Error** | The input screen displays a concise red inline message after an unavailable or failed analysis request. | The user may edit the URL or submit another article; the app does not remain indefinitely on the loading screen. |

### MVP Prototype Screens

<img width="368" height="804" alt="스크린샷 2026-10-06 오전 10 52 31" src="https://github.com/user-attachments/assets/8dab7138-008b-4071-b6a0-7969425e33f7" />


**Figure 1. Article URL Input.**  
The user pastes a Korean news article URL and selects **Compare this article** to start the article-first comparison flow.


<img width="369" height="803" alt="스크린샷 2026-10-06 오전 10 52 56" src="https://github.com/user-attachments/assets/b04c4445-23ef-46b6-b0f0-353653b4544f" />

**Figure 2. Analysis Loading.**  
The app informs the user that it is finding coverage of the same event and preparing comparison results.

<img width="373" height="805" alt="스크린샷 2026-10-06 오전 10 56 31" src="https://github.com/user-attachments/assets/323324ba-3263-4884-84d2-c36d5a685b09" />


**Figure 3a. Comparison Result — Overview.**  
The result shows the comparison-base article, the detected event, and the beginning of reporting that appears across multiple sources.

<img width="322" height="707" alt="스크린샷 2026-10-06 오전 10 56 46" src="https://github.com/user-attachments/assets/0666a1bc-48e4-485d-9ce5-82f881599674" />


**Figure 3b. Comparison Result — Multiple-Source Reporting.**  
The user can scroll through multiple comparison cards and select one to inspect the linked original sentences.

<img width="279" height="596" alt="스크린샷 2026-10-06 오전 11 17 50" src="https://github.com/user-attachments/assets/76fb0c5f-1651-4bb9-90fe-dd0ee90e797c" />


**Figure 4. Sentence Comparison and Source Links.**  
After selecting a comparison card, the user sees the relevant input-article sentence and matching sentences from other sources. Each source provides an action to open its original article.

<img width="375" height="805" alt="스크린샷 2026-10-06 오전 10 53 30" src="https://github.com/user-attachments/assets/3210456e-9316-4ca1-8760-fde66b4e39a9" />


**Figure 5. No Related Coverage.**  
When FrameLESS cannot retrieve enough same-event coverage, it explicitly shows the limitation and asks the user to try another article rather than presenting an unsupported comparison.
