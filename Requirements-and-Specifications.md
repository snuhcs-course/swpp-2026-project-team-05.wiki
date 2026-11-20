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
| 0.6 | November 20, 2026 | Updated the document for the Iteration 4 application: reading without an account and offline Saved reading on Android; opening compared coverage in the Reader; article-link analysis; the Economy section and economic lens; the event issue view on the Web; and the Android Home lead cover, reading-guide rail, paired-expression card, and comparison points above the Reader title. |

# 2. Project Abstract

FrameLESS is an Android and Web application for readers who want to inspect how multiple Korean news articles describe the same event. A reader browses a feed of stored politics, society, and economy articles, reads one in full, and inspects analysis that was prepared before reading. No account is needed to read; an account keeps saved articles and followed publishers.

Rather than deciding which article is true, false, or politically neutral, FrameLESS displays only comparison results with traceable evidence. The Reader highlights A–G expression differences between matched passages, and each mark opens the passage from another article, its explanation, and that article. On the Web, an event analysed across about ten outlets also shows where each outlet stands on the event's issues, naming the speaker when a position comes from words the outlet quotes. Economy articles show an economic lens. On Android, a reader can submit an article link to have it analysed.

# 3. Customer

The general target audience is Korean online-news readers who want more context than a single article can provide. Our primary users are university students and other readers in their 20s and 30s who regularly encounter political, social, or economic news online and want a practical way to inspect how the same event is described elsewhere.

A typical user has read an article about a contested statement, public decision, or social or economic event and wonders whether another outlet used different wording, emphasized a different detail, or took a different position on the same issue. Searching for related articles manually and comparing long passages is time-consuming. FrameLESS marks expressions in a stored article, connects them to source-linked evidence from related coverage, and lists where the outlets covering the event stand on its issues.

A first-time reader can read without registering. Returning users can sign in to reopen saved articles, follow the publishers they read often, and, on Android, keep reading saved articles offline.

# 4. Competitive Landscape

**NAVER News** helps readers discover articles from many publishers and provides related-news results and original article links. However, readers must manually determine which passages correspond and how the wording differs.

**Ground News** groups coverage of a story and provides outlet-level context, including political-bias labels and summaries. FrameLESS does not assign a political label to an outlet. Instead, it begins with a reader-selected article and focuses on source-linked comparison of specific passages and of the positions each article takes or quotes.

| Capability | NAVER News | Ground News | FrameLESS |
| --- | :---: | :---: | :---: |
| Find coverage from multiple publishers | O | O | O |
| Show related coverage for an event | O | O | O |
| Show outlet-level political-bias labels | X | O | X |
| Connect a displayed difference to matched original passages | X | X | O |
| Explain a sentence-level expression difference | X | X | O |
| Withhold a mark when comparison evidence is insufficient | X | X | O |
| List article-level positions on an event's issues, naming the speaker of a quoted position | X | X | O |

FrameLESS does not claim that every event has clearly different coverage. It displays a difference only when the required evidence is available and otherwise makes the limitation visible to the user.

# 5. Functional Requirements

## Current Scope — Iteration 4

FrameLESS is a read-focused application on Android and Web. In the current scope, any reader browses or searches stored Politics, Society, and Economy articles and inspects source-linked Reader results without an account. Signing in adds saved articles and followed publishers, and Android keeps locally complete Saved articles readable offline. On Android, a reader can also submit an article link; it is analysed on request and opens in the Reader without joining the feed.

The core experience is the Reader: A–G marks indicate supported expression differences between matched passages, and a compared article opens in the same Reader. On the Web, an event analysed across about ten outlets adds a frame box and an issue view, and economy articles add an economic lens. Topic recommendation, outlet political-label visualization, automatic article collection, and analysis during a read request are outside the current scope.

**Iteration 4 Android UI addition.** In the normal online, non-search feed with at least one article, the first existing article is presented once as an editorial lead. The Home screen exposes Politics, Society, and Economy category tabs and a compact reading-guide rail that opens the existing tutorial. In the Reader comparison sheet, when both stored expression sides are available, a paired-expression card presents the current article's expression and one compared report's expression together with publisher names and short stored context. Above the article title, the Reader shows up to two comparison points that open the existing comparison sheet. This UI does not create a comparison, rank an outlet, or make a truth or political-bias judgment.

## User Stories and Acceptance Criteria

The stories chosen for the user acceptance test are frozen in `specs/testing/acceptance-v1.spec.md`: UAT-01 covers FR-01, UAT-02 covers FR-08, UAT-03 covers FR-09, UAT-04 covers FR-03, UAT-05 covers FR-05, and UAT-06 covers FR-10. The Iteration 4 cases UAT-07 to UAT-11 in `specs/testing/acceptance-v2.spec.md` cover FR-16 and FR-17.

### FR-01. Create an account and sign in

**User story.** As a news reader, I want to create an account and stay signed in, so that my saved articles and followed publishers are available when I return.

**Acceptance criteria.**

- **AC-01.** Given that I enter valid account credentials, when I select **Log in**, then the app returns to the screen I came from, or opens the news feed.
- **AC-02.** Given that my credentials are invalid, when I select **Log in**, then the app remains on the login screen and shows a concise error message without exposing internal server details.
- **AC-03.** Given a signed-out clean install or browser session, when I create a valid ordinary account and reopen the client, then I am signed in again. After I log out, my saved and followed state is no longer shown, and public articles stay readable.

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
- **AC-03.** Given that I select the related article, when the action is completed, then the article opens in the Reader with the compared passage marked. Back returns to the source article at its previous scroll position, and the original link of the related article remains available.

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

**User story.** As a news reader, I want to browse politics, society, and economy articles from all publishers, or only from those I follow when signed in, so that I can choose what to read.

**Acceptance criteria.**

- **AC-01.** Given any reader, when I change between Politics, Society, and Economy, then every visible row satisfies the selected category, and opening a row shows that exact article. Given that I am signed in, the same holds when I change between Latest and Following.
- **AC-02.** Given that the selected category has no article from my followed publishers, when I open Following, then the app shows a distinct empty state with an action that returns to Latest.

### FR-09. Search the articles in the feed

**User story.** As a news reader, I want to search all feed articles, so that I can find coverage of a specific topic or publisher.

**Acceptance criteria.**

- **AC-01.** Given any reader, when I search a title term, a publisher, or a body-only term, then matching feed-visible rows appear in deterministic pages under the default All filter, and an article available only as comparison evidence or from a link analysis does not appear.
- **AC-02.** Given search results, when I select Politics, Society, or Economy, then the results narrow to that category. When I clear or close search, the ordinary feed returns with my previous category and scope.

### FR-10. Keep saved articles synchronized per account

**User story.** As a returning reader, I want saved articles to follow my account across devices, so that I can reopen them later.

**Acceptance criteria.**

- **AC-01.** Given the same signed-in account on Android and Web, when I save an article on Android and later remove it on Web, then each client shows the same server-owned state after refresh.
- **AC-02.** Given a second account, when it signs in on either client, then no saved row or saved indicator from the first account appears.

### FR-11. Browse a clear first article

**User story.** As a news reader, I want the first available article in the normal feed to appear as an editorial lead, so that I can decide what to read without scanning a visually uniform list.

**Acceptance criteria.**

- **AC-11.1.** Given an online, non-search feed with at least one article, when the Feed opens, then its first existing article appears once as the lead cover with its stored category, title, publisher, and time, and selecting it opens that exact article.
- **AC-11.2.** Given an active category, when I switch among Politics, Society, and Economy, then the visible lead and rows are from the selected category and the selected tab is distinguishable.
- **AC-11.3.** Given that the feed is loading, offline, empty, or displaying search results, when the Feed renders, then it does not invent a lead cover or duplicate an article; the existing state remains responsible for its message.

### FR-12. Explain the comparison path from Home

**User story.** As a returning reader, I want a short explanation of how expression comparison works, so that I can discover the interaction before opening an article.

**Acceptance criteria.**

- **AC-12.1.** Given an online normal feed with at least one article and no active search query, when the Feed renders, then a reading-guide rail appears below the category tabs and above the lead cover with the comparison guidance copy.
- **AC-12.2.** Given that I activate the reading-guide rail, when the action completes, then the existing tutorial opens exactly once; no new route, API request, or article selection is created.
- **AC-12.3.** Given an offline, empty, searching, or search-result feed, when the Feed renders, then the reading-guide rail is absent rather than describing a path that cannot be entered.

### FR-13. Compare two stored expressions together

**User story.** As a reader inspecting a highlighted expression, I want the current and compared report expressions shown together, so that I can understand the wording difference without alternating between article pages.

**Acceptance criteria.**

- **AC-13.1.** Given a selected expression with stored current-side and comparison-side evidence, when I open the comparison sheet, then a paired-expression card shows the `현재 기사` role, current publisher, quoted current expression, short current context, a visible connector, the `다른 보도` role, compared publisher, quoted compared expression, and short compared context.
- **AC-13.2.** Given more than one comparison page, when I page to another comparison article, then the current article expression stays fixed and only the compared side changes to that page's stored evidence.
- **AC-13.3.** Given a long expression or context, when the card renders, then each quoted expression is limited to two visual lines with ellipsis and each context is limited to one line, without changing the stored characters before truncation.

### FR-14. Withhold incomplete paired evidence

**User story.** As a reader, I want an incomplete comparison to be withheld, so that a visually complete card does not make me mistake missing evidence for a conclusion.

**Acceptance criteria.**

- **AC-14.1.** Given that either the current-side or comparison-side stored expression is missing, when the comparison sheet opens, then the paired-expression card is absent and the sheet does not fabricate a phrase, summary, or publisher.
- **AC-14.2.** Given that a stored publisher name is blank, when the comparison card renders, then the role remains visible and no placeholder outlet name is invented.
- **AC-14.3.** Given that the paired card is withheld, when the reader uses the existing comparison-page actions, then the related article title, original-link action, highlighted passage, close behavior, and pager behavior remain available.

### FR-15. Preserve existing Reader actions

**User story.** As a reader, I want the refreshed comparison surface to preserve the actions I already use, so that visual changes do not break my reading flow.

**Acceptance criteria.**

- **AC-15.1.** Given the comparison sheet is open, when I choose `이 기사 읽기`, then the sheet closes and the Reader opens the selected comparison article.
- **AC-15.2.** Given the comparison sheet is open, when I choose `원문 보기`, then the app uses the selected article's existing original-URL action.
- **AC-15.3.** Given the comparison sheet is open, when I tap its close action or drag it down, then it dismisses and returns to the same Reader state without altering stored article text or expression-marker state.

### FR-16. Read without an account

**User story.** As a news reader, I want to browse, search, and read analysed articles without registering, so that I can try FrameLESS before deciding to create an account.

**Acceptance criteria.**

- **AC-16.1.** Given a clean Android install or Web browser with no session, when I open the app, search, open an article, and select an analysed expression, then Latest, search, the complete stored article, and its analysis work without an account or a guest identity being created.
- **AC-16.2.** Given that I am not signed in, when I select Saved, Following, publisher management, or the Reader save control, then the app explains that sign-in is required and keeps the current screen.
- **AC-16.3.** Given that I sign in from that explanation, when sign-in completes, then I return to the same article or feed, and the article is not saved until I choose to save it.

### FR-17. Reopen Saved articles offline on Android

**User story.** As a signed-in Android reader, I want my Saved articles to open without a network connection, so that I can keep reading when the connection drops.

**Acceptance criteria.**

- **AC-17.1.** Given Saved articles whose body and analysis are complete on the device, when I go offline and restart the app, then only those articles appear with a notice that the offline Saved view is shown, and each opens with its analysis.
- **AC-17.2.** Given an article I only viewed, or a bookmark known only from another device, when I am offline, then it does not appear as a row that cannot open.
- **AC-17.3.** Given that I am offline, when I try to save, remove, or search, then the app explains that a connection is needed and does not change the Saved state or show empty results as if the server had answered.

### FR-18. Analyse an article link on Android

**User story.** As a reader holding an article link, I want to see how other outlets worded the same event, so that I do not have to wait for the event to appear in the feed.

**Acceptance criteria.**

- **AC-18.1.** Given any reader, when I tap `+` next to search and submit a valid `http` or `https` article link, then the sheet shows that other outlets' articles are being found and compared, which takes about one to two minutes, and on success the analysed article opens in the Reader.
- **AC-18.2.** Given that the field is empty or the value is not an absolute `http(s)` URL, when I select `분석하기`, then the sheet shows an inline error and sends no request.
- **AC-18.3.** Given a link that is already stored, when I submit it, then the stored article opens at once without a new analysis.
- **AC-18.4.** Given that the analysis fails, finds no same-event article, or the daily limit is reached, when the request ends, then the sheet keeps the link and shows the reason, so that I can retry.
- **AC-18.5.** Given an analysed link, when I browse the feed or search, then neither the analysed article nor its comparison articles appear there.

### FR-19. Inspect the economic lens of an economy article

**User story.** As a reader of an economy article, I want to see the event and how this article and other outlets view it, so that I can notice what each article puts in front of the same facts.

**Acceptance criteria.**

- **AC-19.1.** Given an economy article with a reviewed lens, when the Reader opens, then a box under the publisher line shows the event and this article's view in its own words: one phrase, and a second only when it adds another evaluation, each with a label (concern, optimism, limited effect, rise, fall, swing, or neutral). The view sentence is underlined in the article.
- **AC-19.2.** Given that article, when I look below its analysis, then the other outlets on the same event are listed with their views, each linked to its article.
- **AC-19.3.** Given an economy article without a reviewed lens, when the Reader opens, then no lens box or lens list is shown.

### FR-20. See where outlets stand on an event's issues (Web)

**User story.** As a reader of an event covered by many outlets, I want to see the event's issues and where each outlet stands on them, so that I can find coverage that sees the event differently.

**Acceptance criteria.**

- **AC-20.1.** Given an article of an event with a reviewed issue table, when the Reader opens on the Web, then a Frame box under the publisher line shows the event in one line and, as *This article*, what the article puts in front in its headline and lead: its own position, the speaker and words it foregrounds (at most two), or the fact its headline adds in its own words. The article's frame is shown next to it.
- **AC-20.2.** Given that article, when I read the analysis, then "How other outlets see this event" lists the issues on which some outlet takes a position. Each position lists the outlets taking it, linked to their articles; an outlet whose position comes from words it quotes shows the speaker in parentheses; this article's position is tagged *This article*; outlets that report the issue only as fact are listed separately.
- **AC-20.3.** Given that I open another outlet from the issue view, when its Reader opens, then it shows its own Frame box, its own A–G marks, and the same issues from its side.
- **AC-20.4.** Given an economy article with both an economic lens and an issue table, when the Reader opens, then the economic lens stays on top and the issue view is titled "Issue by issue across outlets".
- **AC-20.5.** Given an article without a reviewed frame or whose event has no issue table, when the Reader opens, then neither the Frame box nor the issue view is shown.

### FR-21. Reach a comparison from the top of the Reader (Android)

**User story.** As a reader opening an analysed article, I want to see a few comparisons before I find a highlighted sentence, so that I can go straight to how another outlet worded the same content.

**Acceptance criteria.**

- **AC-21.1.** Given an article with at least one finding whose own expression and a compared article's expression are both stored, when the Reader opens on Android, then a `비교 포인트` section between the publisher line and the title shows at most two points in reading order. Each point shows the current publisher with its exact stored expression, the first compared publisher with its exact stored expression, and the action `표현 비교 보기`.
- **AC-21.2.** Given that I tap a point, when the action completes, then the existing comparison sheet opens for that exact finding, in the same state as selecting its highlight and choosing to compare.
- **AC-21.3.** Given that no finding qualifies, when the Reader opens, then the section is absent rather than empty. Turning `표현 분석` off and on does not add or remove it, and a point that would repeat the same lines appears once.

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
| NFR-09 | The production API shall use HTTPS. External news-retrieval and LLM credentials shall not be in the Android or Web client. Saved-article, Following, and publisher-management endpoints shall be accessible only after account authentication; feed, search, article, and analysis reads are public and return no personal state without a session. | Review deployed API URL and Android repository; backend tests of public and authenticated endpoints. |
| NFR-10 | The MVP shall run on the development Android emulator and the team’s Galaxy S22 test device. | Execute the end-to-end flow on both environments. |
| NFR-11 | No read request shall start a model call. An article shall stay readable when its analysis is unavailable. | Code review and backend tests of the read endpoints; Reader state tests. |
| NFR-12 | **100%** of paired-card text shall come from stored current/comparison evidence and stored publisher metadata; the card shall render **0** generated or reconstructed phrase strings. | Unit tests for pairing/trimming and code review of `ExpressionPair.kt`. |
| NFR-13 | **100%** of paired cards with a missing current or compared phrase shall be withheld; the withheld state shall show **0** substitute phrases or generic reporter-expression labels. | Unit tests with missing-side fixtures and instrumentation visual assertion. |
| NFR-14 | **100%** of Home/category artwork and paired-card divider motifs shall be excluded from screen-reader semantics; each paired-card side shall expose one coherent semantic unit. | Android instrumentation accessibility-semantics test. |
| NFR-15 | The reading-guide rail shall invoke the existing tutorial callback **exactly once** per activation and create **0** new network requests or navigation destinations. | Instrumentation callback counter and code review. |
| NFR-16 | For an expression exceeding the card width, its rendered phrase shall use at most **2 visual lines** and its context at most **1 visual line**; neither shall overlap the card border, connector, or article action area. | Instrumentation line-count test and manual 360 dp review. |
| NFR-17 | Offline on Android, **100%** of displayed Saved rows shall open into the stored article and its analysis; **0** displayed rows shall be summary-only. | UAT-09 and UAT-10; Android repository and instrumentation tests. |
| NFR-18 | A link-analysis caller that is not a developer account shall be limited to **3** new analyses per client address per day, and all such callers to **30** per day; usage records shall store **0** raw client addresses. | Backend tests of the daily limits and code review of the usage record. |
| NFR-19 | **0** articles stored by a link analysis shall appear in the feed or feed search. | Backend tests of feed and search after a link import. |
| NFR-20 | **100%** of economic-lens phrases, Frame box quotes and fact phrases, and issue-view wording shall be words of the stored article they belong to, and every outlet in an issue table shall be an article of the same event; a mismatch shall be rejected at import or left out at read time. | Import validation tests and per-article projection tests. |
| NFR-21 | The `비교 포인트` section shall show at most **2** points, and **100%** of its text shall be stored publisher names and stored expressions; it shall render **0** overview, explanation, A–G code or label, count, or judgment strings. | Unit tests of point selection and strings (`ReaderComparisonSummaryTest`) and Android instrumentation tests. |

# 7. User Interface Requirements

## UI Scope and Principles

The current interface supports a reading journey. Readers browse or search stored articles without an account, inspect source-linked evidence in the Reader, and sign in for saved articles and followed publishers. Detailed wireframes and states are in `specs/ui/news-app-v1-ui.md`.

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
- **Economic lens:** the event and an economy article's view of it in its own words. The label describes the wording (concern, optimism, limited effect, rise, fall, swing, or neutral), not whether the article is right.
- **Frame box — This article:** what the article puts in front in its headline and lead. It is the outlet's own position only for editorials and the reporter's own evaluation; otherwise it is the speaker and words the article foregrounds, or the fact its headline adds.
- **Issue view:** the positions taken on each issue of an event and the outlets taking them. A name in parentheses after an outlet is the speaker whose words the outlet quotes, not the outlet's own position.

## Iteration 4 Android UI update

The Android Home screen keeps the feed article-first while making the comparison path easier to discover. In the normal online, non-search feed with at least one article, it shows a compact reading-guide rail below the category tabs and the first existing article as a lead cover. The rail explains that selecting a purple expression in an article can show wording from another report; activating the rail opens the existing tutorial.

The Reader comparison sheet keeps its stored overview, highlighted source passage, pager, article action, original-link action, and dismissal behavior. When both stored expression sides exist, it additionally shows a compact paired-expression card: `현재 기사` and `다른 보도`, each with the relevant publisher, quoted stored phrase, and short source context. The current side remains fixed while paging changes only the compared side. If either stored phrase is unavailable, the card is omitted rather than completed with invented text.

Between the publisher line and the title, the Reader shows a `비교 포인트` section with up to two points: the current publisher and its stored expression, then a compared publisher and its stored expression. Tapping a point opens the existing comparison sheet for that finding. The section is absent when no comparison qualifies.

Category artwork is decorative. It is a topic cue, not a chart, metric, outlet ranking, political-bias label, or factual verdict.

## Iteration 4 Web update

For an event analysed across about ten outlets, the Web Reader shows a Frame box under the publisher line: the event in one line, what this article puts in front about it, and its frame. Economy articles with a lens show the Economic lens box in that place instead. The analysis rail keeps the A–G findings and, below them, lists the event's issues: each position with the outlets taking it, the speaker in parentheses for a quoted position, this article's position tagged *This article*, and the outlets reporting the issue only as fact. Every outlet name opens that outlet's article in the same Reader, where the same issues appear from its side.

## Core User Flow

```mermaid
flowchart TD
    A["Open FrameLESS"] --> E["Feed: Politics, Society, Economy"]
    E --> F["Search"]
    F --> G{"Results?"}
    G -- "Yes" --> H["Reader: full stored article"]
    G -- "No" --> I["Empty state with article-link preview"]
    I --> F
    E --> H
    E --> L["+ Article link (Android)"]
    L -- "Analysed or already stored" --> H
    E --> S["Saved, Following, publisher settings"]
    S --> T{"Signed in?"}
    T -- "No" --> C["Sign-in explanation, then log in or register"]
    C -- "Success" --> S
    T -- "Yes" --> U["Saved list or Following feed"]
    U --> H

    H --> K{"Analysis available?"}
    K -- "Yes" --> M["A–G highlights; Frame box or Economic lens; issue view (Web)"]
    K -- "No" --> N["Article stays readable, with a message"]
    M --> P["Finding explanation"]
    P --> Q{"Comparison exists?"}
    Q -- "Yes" --> R["Publisher pages with exact passages and original link"]
    Q -- "No" --> H
    R -- "Open compared article" --> H
    M -- "Outlet in issue view" --> H
```

### Iteration 4 Android reading path

```mermaid
flowchart TD
    A["Normal feed: category tabs, guide rail, lead cover, rows"] -->|"tap lead or row"| B["Reader: stored article"]
    A -->|"tap guide rail"| C["Existing tutorial"]
    B -->|"select highlighted expression"| D["Existing finding preview"]
    B -->|"tap a comparison point"| E
    D -->|"compare other reports"| E["Comparison sheet"]
    E -->|"both stored phrases exist"| F["Paired-expression card"]
    E -->|"phrase missing"| G["No card; retain overview, pager, article actions"]
    F -->|"page"| H["Only compared side changes"]
    E -->|"read article / close"| B
    A -->|"search, offline, or empty"| I["No guide rail or lead cover; existing state message"]
```

## Screens and Interactions

| Screen | Main elements and user actions | Resulting transition or error handling |
| --- | --- | --- |
| **1. Login and Registration** | Login takes an email or username and a password. Registration takes an email, username, password, and password confirmation. Reached from the account action or from a sign-in explanation. | Valid credentials return to the screen the reader came from. Invalid credentials show a concise inline message and remain on Login. |
| **2. Feed** | Politics, Society, and Economy tabs; Latest and Following scopes; on Android, the normal-feed reading-guide rail, one lead cover for the first existing article, text-led latest-article rows, the `+` link action, and the existing search and saved affordances. | Selecting the guide opens the existing tutorial. Selecting the lead or a row opens that exact stored article. Following without a session opens the sign-in explanation. Search, loading, offline, and empty states keep their existing messages and do not render a synthetic lead cover or guide rail. |
| **3. Search** | Query field, All, Politics, Society, and Economy filters, and article rows. | Clearing search restores the previous feed. A search with no result offers the article-link preview, which sends no request. |
| **4. Reader** | Exact stored title and body, publisher, time, category, original link, A–G highlights, and save action. Android has a marker toggle and up to two `비교 포인트` above the title. Web has an always-visible analysis rail. When available: the Frame box (Web) or Economic lens box under the publisher line, and the issue view (Web) or the other outlets' lens views. | Selecting a highlighted A–G passage or a comparison point opens source-linked evidence. Selecting an outlet in the issue view or lens list opens that article in the Reader. An absent mark is explained rather than interpreted as “no difference.” |
| **5. Source-Linked Comparison Sheet** | One stored overview, a paired-expression card when both stored sides exist (Android), publisher page, pager, related article action, original link, and highlighted source passage. Each card side contains role, publisher, quoted phrase, and short context. | Paging changes the compared page only; `이 기사 읽기` opens the selected related article in the Reader with the compared passage marked, and `원문 보기` uses its existing URL action. Dismissing returns to Reader. If either phrase is missing, only the paired card is omitted; the rest of the sheet remains usable. |
| **6. Analysis States** | A concise explanation when no expression is displayable, analysis is partial or unavailable, or a request failed. | The article stays readable, and the user can return to the Feed. The app never treats unavailable evidence as proof that no difference exists. |
| **7. Saved Articles and Account Menu** | Saved articles in recent-save order, and account actions including login or logout. On Android offline, only locally complete Saved articles, with an offline notice. | Saved state follows the account across clients. Without a session, Saved opens the sign-in explanation. Logging out keeps public reading available. |
| **8. Link Analysis Sheet (Android)** | Link field, `분석하기`, a progress state while other outlets' articles are found and compared, and the server's message on failure. | Success opens the analysed article in the Reader. Invalid input stays in the sheet with an inline error and sends no request. A stored link opens at once. Closing the sheet stops waiting on the device. |

## Current Iteration 4 Screens

<img width="300" alt="Iteration 4 Politics Home" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-4/01-home-politics.png" />

**Figure 4.1. Politics Home.**  
The reading-guide rail appears below the category tabs and above the lead cover. The lead uses the first stored article and opens that same Reader item.

<img width="300" alt="Iteration 4 Economy Home" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-4/02-home-economy.png" />

**Figure 4.2. Economy Home.**  
The Home interaction hierarchy remains the same while the decorative cover changes by category. Economy artwork is a topic cue, not a data chart.

<img width="300" alt="Iteration 4 Reader paired-expression comparison" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-4/03-reader-paired-comparison.png" />

**Figure 4.3. Reader comparison sheet with paired-expression card.**  
The sheet retains its overview and article-level actions. The card shows two stored expressions, publishers, and short context together; paging changes the compared side while the current expression stays fixed.

## Iteration 3 Screens (History)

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

<img width="383" height="593" alt="스크린샷 2026-10-21 오후 4 11 21" src="https://github.com/user-attachments/assets/0c92b801-4690-4e2e-a233-5c2eaa43622f" />

**Figure 9. Login.**  
A registered user signs in before accessing article comparison and their recent analysis history.

<img width="365" height="599" alt="스크린샷 2026-10-21 오후 4 11 29" src="https://github.com/user-attachments/assets/8da37409-dcd5-48cb-b9f6-57aa13273192" />


**Figure 10. Home and Recent Analyses.**  
The user can paste a public Korean news article URL to begin comparison or reopen a previous result from the recent-analysis list.


<img width="377" height="593" alt="스크린샷 2026-10-21 오후 4 11 39" src="https://github.com/user-attachments/assets/3e9d90b1-608d-45d7-9dcc-b45440d41858" />


**Figure 11. Reader — Withheld I1 Mark.**  
When the required evidence is insufficient, FrameLESS withholds the I1 star and explicitly explains that an absent mark does not mean that no difference exists.


<img width="385" height="595" alt="스크린샷 2026-10-21 오후 4 11 47" src="https://github.com/user-attachments/assets/ecc2473b-ec17-45ce-a934-f6fec140b0c0" />


**Figure 12. Reader — A–G Expression Difference.**  
A source passage with a supported expression difference is highlighted and labeled with its A–G mark. The reader can select the mark to inspect the related article.


<img width="389" height="596" alt="스크린샷 2026-10-21 오후 4 11 56" src="https://github.com/user-attachments/assets/5b862b4b-d690-4bf6-aca6-698dee2090c6" />


**Figure 13. Source-Linked Comparison Sheet.**  
After selecting an A–G mark, the reader can inspect the related article title, explanation category, highlighted passage, and link to the article page used for the comparison.
