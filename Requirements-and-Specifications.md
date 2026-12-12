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
| 0.7 | December 4, 2026 | Updated the document for the Iteration 5 application: the Android Home portal (실시간 트렌드, 이슈·속보, weather and market cards, 주요 뉴스) and topic-level News tabs; article images with summary and caption formatting; article reactions; publisher subscription management; problem report; the `이 기사의 시각` view card for politics, society, and economy; direct marker/dock entry to the comparison detail in place of the top comparison points; an eligible-outlet overview and per-pair category and reason in the comparison detail; the current outlet in Reader perspective cards; telemetry privacy, sign-in rate limits, and comparison-data repair rules. Retired the article-link preview, previous-analysis list, Android lead cover and reading-guide rail, and Android link analysis. |
| 0.8 | December 13, 2026 | Final release version, after the beta period. The comparison sheet (`다른 보도와 비교`) now starts from the current article and groups the other outlets by how their wording presents the same fact; selecting an outlet shows its passage with the neighbouring sentences in place of the paired-expression card. The `이 기사의 시각` card groups outlets as `이 기사와 같은 쪽`, `중립·사실 전달`, and `이 기사와 다른 쪽` with packed publisher logos. Added Google sign-in on Android and Web, account deletion with a privacy notice in MY, a shorter animated onboarding, and the MY switches `기본 분석 표시` and `하이라이트 진동`. Applied the alpha, beta, and design-review feedback: Home header without a duplicate MY button, a weather detail dialog, briefing cards aligned to the page margin, a sign-in-first subscription invitation for guests, scroll-to-top on re-selecting a tab, and edge-swipe back on every screen with a back arrow. Brought the Web client to the Android design (news feed with briefing rail, Reader, MY, dark mode, onboarding, reactions, and Saved). Retired article-link analysis on the deployed servers and the event issue view below the Web Reader. Replaced the Iteration 5 screenshots with final-build screenshots. |

# 2. Project Abstract

FrameLESS is an Android and Web application for readers who want to inspect how multiple Korean news articles describe the same event. A reader browses stored politics, society, and economy articles, reads one in full, and inspects analysis that was prepared before reading. On Android, a Home portal shows search, trending topics, issue and breaking headlines, Seoul weather with a detail view, market indices, and major news, and the News tab lists one entry per topic with its photo. The Web client follows the same design, with the news feed beside a briefing rail.

Rather than deciding which article is true, false, or politically neutral, FrameLESS displays comparison results with traceable stored evidence. The Reader highlights reviewed A–G expression differences between matched passages, and a fixed analysis dock follows the expression the reader is currently reading. A deliberate tap on a highlighted expression with comparison evidence, or the dock's `다른 보도 N곳` action, opens `다른 보도와 비교`. That sheet first shows the current article's expression and then the other outlets, grouped by how their wording presents the same fact; selecting an outlet shows its own passage with the neighbouring sentences and lets the reader open that article. Source-only evidence stays in the Reader's explanation rather than opening an empty surface.

When an article has a reviewed view card, FrameLESS presents `이 기사의 시각`: one sentence on what the current article puts in front, and the other outlets grouped as this article's side, neutral or fact reporting, and the other side, each with publisher logos that open those articles. Politics, society, and economy articles with reviewed view-card data use this shared presentation. An economy article without a view card may instead show its reviewed economic lens. On the Web, an article with neither may show a Frame box with what its headline and lead put in front.

No account is needed to read. An account, created with email or Google, keeps saved articles, subscribed publishers, and reactions across Android and Web, and can be deleted from MY.

# 3. Customer

The general target audience is Korean online-news readers who want more context than a single article can provide. Our primary users are university students and other readers in their 20s and 30s who regularly encounter political, social, or economic news online and want a practical way to inspect how the same event is described elsewhere.

A typical user has read an article about a contested statement, public decision, or social or economic event and wonders whether another outlet used different wording, emphasized a different detail, or took a different position on the same issue. Searching for related articles manually and comparing long passages is time-consuming. FrameLESS marks expressions in a stored article, connects them to source-linked evidence from related coverage, and shows which outlets put the same thing in front, report it as fact, or lean the other way.

A first-time reader can browse, search, and read with analysis without registering. Returning users can sign in with email or Google to reopen saved articles, subscribe to the publishers they read often, leave reactions, and, on Android, keep reading saved articles offline. Users who stop using the service can delete their account and its personal records from MY.

During the alpha and beta periods, testers from other course teams used the final builds on their own phones. Their feedback on readability, navigation, and the comparison flow is reflected in version 0.8; the measured results are reported in the Release Readiness Report and the Testing Documentation.

# 4. Competitive Landscape

**NAVER News** helps readers discover articles from many publishers and provides related-news results and original article links. However, readers must manually determine which passages correspond and how the wording differs.

**Ground News** groups coverage of a story and provides outlet-level context, including political-bias labels and summaries. FrameLESS does not assign a political label to an outlet. Instead, it begins with a reader-selected article and focuses on source-linked comparison of specific passages and of what each article puts in front.

**OXOpolitics** (service ended) presented curated political issues and community votes on them. FrameLESS does not ask readers to vote or present a majority opinion; it shows only the wording and source passages of the articles themselves.

| Capability | NAVER News | Ground News | OXOpolitics (ended) | FrameLESS |
| --- | :---: | :---: | :---: | :---: |
| Find coverage from multiple publishers | O | O | X | O |
| Show related coverage for an event | O | O | O | O |
| Show outlet-level political-bias labels or votes | X | O | O | X |
| Connect a displayed difference to matched original passages | X | X | X | O |
| Explain a sentence-level expression difference | X | X | X | O |
| Withhold a mark when comparison evidence is insufficient | X | X | X | O |
| Group other outlets by what each article puts in front, from the article being read | X | X | X | O |

FrameLESS does not claim that every event has clearly different coverage. It displays a difference only when the required evidence is available and otherwise makes the limitation visible to the user.

# 5. Functional Requirements

## Current Scope — Final Release (version 0.8)

FrameLESS is a read-focused Android and Web application. Any reader can browse, search, and read stored Politics, Society, and Economy articles and inspect reviewed Reader results without an account. Signing in with email or Google adds saved articles and followed publishers, Android keeps locally complete Saved articles readable offline, and a signed-in reader can delete the account from MY. Android opens on a Home portal with search, `실시간 트렌드`, `이슈` and `속보` headlines, Seoul weather and market cards, and `주요 뉴스`. Articles show their own registered images and formatted summary and caption lines. Signed-in readers can leave one reaction per article and manage subscribed publishers, and any reader can send a problem report from MY. Android News presents topic-level discovery for `전체 뉴스`, `정치`, `사회`, and `경제`; publisher pages, Search, Saved, and the Reader remain article-level surfaces.

The core experience is the Reader. Reviewed A–G highlights identify source-linked expression differences without declaring an outlet correct, incorrect, true, false, or politically biased. On Android, the fixed analysis dock follows the active reading position; a deliberate tap on a comparison-backed highlight, or the dock's comparison action, opens the comparison detail directly. The sheet, `다른 보도와 비교`, first shows the current article's expression and then every eligible compared outlet, grouped by how its wording presents the same content; selecting an outlet expands its passage with the neighbouring sentences in place. When a selected comparison carries a valid stored category-and-reason value, that value is shown for that selected pair; blank or malformed values are withheld rather than inferred.

`이 기사의 시각` is the shared view-card presentation for articles that have reviewed view-card data. It groups related coverage without assigning political-bias labels. The card identifies the currently read article's publisher as `현재 읽는 기사 · <publisher>` when the stored name is nonblank. An economy article with a view card uses the same presentation as politics and society; an economy article without one retains the reviewed economic lens. Scheduled collection, automatic analysis during reading, outlet political-label visualization, recommendations, and truth judgments are outside the current scope.

## User Stories and Acceptance Criteria

The released user-acceptance cases remain frozen in `specs/testing/acceptance-v1.spec.md` and `specs/testing/acceptance-v2.spec.md`: UAT-01 covers FR-01, UAT-02 covers FR-08, UAT-03 covers FR-09, UAT-04 covers FR-03, UAT-05 covers FR-05, UAT-06 covers FR-10, and UAT-07 to UAT-11 cover FR-16 and FR-17.

### FR-01. Create, verify, and sign in to an account

**User story.** As a news reader, I want to create or recover an account through a verified sign-in method, so that my saved articles and followed publishers remain available without silently merging identities.

**Acceptance criteria.**

- **AC-01.** Given that I complete valid email registration fields and the required one-time email verification code, when I complete registration, then the app creates the account and returns me to the screen I came from, or opens the news feed.
- **AC-02.** Given that credentials, verification code, or provider verification fail, when the request ends, then the app remains in the originating flow and shows a concise error message without exposing internal server details.
- **AC-03.** Given Google sign-in on Android or Web (`Google로 계속하기`), when I complete its verified sign-in flow, then the app creates or restores the corresponding FrameLESS session. Disabled or unconfigured providers are not presented as available.
- **AC-04.** Given a signed-out clean install or browser session, when I reopen after successful sign-in, then the existing session is restored. After I log out, my saved and followed state is no longer shown, and public articles stay readable.

### FR-02. Preview the article-link entry point

*Retired in version 0.7. The empty-search article-link preview is no longer in the app.*

### FR-03. Read an evidence-oriented comparison result

**User story.** As a news reader, I want to read the stored article with visible comparison marks, so that I can identify which parts have source-linked comparison evidence.

**Acceptance criteria.**

- **AC-01.** Given that the analysis returns a supported A–G expression difference, when the Reader opens, then the relevant source passage is highlighted and its natural-language category is available. On Android, when that highlighted expression has displayable comparison evidence and I deliberately tap it, then the existing comparison detail opens for that exact finding; when it is source-only, the Reader keeps its explanation in the fixed analysis dock and opens no empty comparison surface.
- **AC-02.** Given that no supported A–G difference is available for an article, when the Reader opens, then the app clearly states that no A–G difference is displayed for that analysis.
- **AC-03.** Given that the user is reading a result, when they select **Open original article**, then the app opens the article’s original URL.
- **AC-04.** Given an article whose analysis is ready, when I scroll it and turn markers off and on in Android or select a marker in Web, then the complete stored article stays readable, and the analysis presentation does not replace or corrupt its text.

### FR-04. Handle I1 evidence and withheld marks carefully

*Deferred since version 0.5, with NFR-06. I1 stars are not displayed in the current product; the criteria below apply when I1 is enabled.*

**User story.** As a news reader, I want FrameLESS to make its evidence limits visible, so that I do not mistake an unverified absence for a conclusion.

**Acceptance criteria.**

- **AC-01.** Given that the system has a verified I1 item, a valid source span, and at least two independent comparison articles that have been fully reviewed, when the separate absence review is complete, then the app displays a selectable star next to the relevant source passage.
- **AC-02.** Given that the evidence required for an I1 mark is incomplete, when the Reader opens, then the app withholds the star and explains that an absent mark does not mean that no difference exists.

**Comparison-set rule.** For I1, an independent comparison article is a separately fetched and fully reviewed report text after the input article and near-duplicate copies have been removed from the comparison set. Candidate selection prefers verified reports from other publishers when available. If discovery verifies no external publisher, same-publisher reports may remain as a fallback; therefore, “independent” does not guarantee editorial independence in every result. The I1 statement is limited to the distinct, reviewed texts shown for that analysis, not all coverage of the event.

### FR-05. Inspect source-linked comparison evidence across eligible outlets

**User story.** As a reader, I want to first see which eligible reports express the same content and then inspect one report's exact evidence, so that I can compare coverage without reading every article in sequence.

**Acceptance criteria.**

- **AC-01.** Given that I open a comparison-backed finding, when `다른 보도와 비교` opens, then it shows the current article (`<publisher> · 현재 기사`) with its expression first, then every eligible distinct compared publisher returned for that finding, grouped under headings such as `다른 표현`, `비판·우려`, `옹호·기대`, and `중립` with the number of outlets. The client does not impose a three-publisher display limit.
- **AC-02.** Given that I select an outlet row, when its detail expands in place, then I can see its passage with the neighbouring sentences and the compared expression highlighted, the related article title, and `이 기사 읽기`. Selecting the row again collapses it, and a horizontal swipe moves the selection to the next or previous outlet.
- **AC-03.** Given that the selected comparison has a valid stored category-and-reason value, when its detail renders, then it shows that selected pair's natural-language category and reason. Given a blank, malformed, or unsupported value, then it shows no substitute category or generated reason.
- **AC-04.** Given that I select the related article, when the action is completed, then the article opens in the Reader with the compared passage marked. Back returns to the source article at its previous scroll position, and the original link of the related article remains available.

### FR-06. Reopen a previous analysis

*Retired in version 0.7. Home has no recent-analysis list; readers reopen articles from Saved, Search, or the News tabs.*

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

*Retired on Android in version 0.7. The Android News tabs use the topic grid of FR-24 and show no lead cover.*

**User story.** As a news reader, I want the first available article in the normal feed to appear as an editorial lead, so that I can decide what to read without scanning a visually uniform list.

**Acceptance criteria.**

- **AC-11.1.** Given an online, non-search feed with at least one article, when the Feed opens, then its first existing article appears once as the lead cover with its stored category, title, publisher, and time, and selecting it opens that exact article.
- **AC-11.2.** Given an active category, when I switch among Politics, Society, and Economy, then the visible lead and rows are from the selected category and the selected tab is distinguishable.
- **AC-11.3.** Given that the feed is loading, offline, empty, or displaying search results, when the Feed renders, then it does not invent a lead cover or duplicate an article; the existing state remains responsible for its message.

### FR-12. Explain the comparison path from Home

*Retired on Android in version 0.7. The tutorial is opened from MY > `튜토리얼 다시 보기`.*

**User story.** As a returning reader, I want a short explanation of how expression comparison works, so that I can discover the interaction before opening an article.

**Acceptance criteria.**

- **AC-12.1.** Given an online normal feed with at least one article and no active search query, when the Feed renders, then a reading-guide rail appears below the category tabs and above the lead cover with the comparison guidance copy.
- **AC-12.2.** Given that I activate the reading-guide rail, when the action completes, then the existing tutorial opens exactly once; no new route, API request, or article selection is created.
- **AC-12.3.** Given an offline, empty, searching, or search-result feed, when the Feed renders, then the reading-guide rail is absent rather than describing a path that cannot be entered.

### FR-13. Compare two stored expressions together

*Retired in version 0.8. The paired-expression card and its pager were replaced by the selected outlet's passage with the neighbouring sentences in `다른 보도와 비교` (FR-05).*

**User story.** As a reader inspecting a highlighted expression, I want the current and compared report expressions shown together, so that I can understand the wording difference without alternating between article pages.

**Acceptance criteria.**

- **AC-13.1.** Given a selected expression with stored current-side and comparison-side evidence, when I open the comparison sheet, then a paired-expression card shows the `현재 기사` role, current publisher, quoted current expression, short current context, a visible connector, the `다른 보도` role, compared publisher, quoted compared expression, and short compared context.
- **AC-13.2.** Given more than one comparison page, when I page to another comparison article, then the current article expression stays fixed and only the compared side changes to that page's stored evidence.
- **AC-13.3.** Given a long expression or context, when the card renders, then each quoted expression is limited to two visual lines with ellipsis and each context is limited to one line, without changing the stored characters before truncation.
- **AC-13.4.** Given a selected comparison page whose stored summary has the exact reviewed form `natural-language category: non-empty reason`, when the paired-expression card renders, then that page's category and reason appear below the pair. Paging changes them with the selected compared page; a missing or invalid stored summary adds no generated explanation.

### FR-14. Withhold incomplete paired evidence

*Retired in version 0.8, with FR-13. An outlet row whose stored expression is missing shows its article title instead, and no phrase, reason, or publisher is invented (FR-05, NFR-22).*

**User story.** As a reader, I want an incomplete comparison to be withheld, so that a visually complete card does not make me mistake missing evidence for a conclusion.

**Acceptance criteria.**

- **AC-14.1.** Given that either the current-side or comparison-side stored expression is missing, when the comparison sheet opens, then the paired-expression card is absent and the sheet does not fabricate a phrase, summary, or publisher.
- **AC-14.2.** Given that a stored publisher name is blank, when the comparison card renders, then the role remains visible and no placeholder outlet name is invented.
- **AC-14.3.** Given that the paired card is withheld, when the reader uses the existing comparison-page actions, then the related article title, original-link action, highlighted passage, close behavior, and pager behavior remain available.

### FR-15. Preserve existing Reader actions

**User story.** As a reader, I want the refreshed comparison surface to preserve the actions I already use, so that visual changes do not break my reading flow.

**Acceptance criteria.**

- **AC-15.1.** Given the comparison sheet is open, when I choose `이 기사 읽기`, then the sheet closes and the Reader opens the selected comparison article.
- **AC-15.2.** Given that I opened a compared article with `이 기사 읽기`, when I choose `원 기사 바로가기` in its Reader, then the app uses that article's existing original-URL action.
- **AC-15.3.** Given the comparison sheet is open, when I tap its close action or pull it down, then it dismisses and returns to the same Reader state without altering stored article text or expression-marker state.

### FR-16. Read without an account

**User story.** As a news reader, I want to browse, search, and read analysed articles without registering, so that I can try FrameLESS before deciding to create an account.

**Acceptance criteria.**

- **AC-16.1.** Given a clean Android install or Web browser with no session, when I open the app, search, open an article, and select an analysed expression, then Latest, search, the complete stored article, and its analysis work without an account or a guest identity being created.
- **AC-16.2.** Given that I am not signed in, when I select Saved, Following, the `로그인하고 구독하기` invitation, or the Reader save control, then the app explains that sign-in is required and keeps the current screen.
- **AC-16.3.** Given that I sign in from that explanation, when sign-in completes, then I return to the same article or feed, and the article is not saved until I choose to save it.

### FR-17. Reopen Saved articles offline on Android

**User story.** As a signed-in Android reader, I want my Saved articles to open without a network connection, so that I can keep reading when the connection drops.

**Acceptance criteria.**

- **AC-17.1.** Given Saved articles whose body and analysis are complete on the device, when I go offline and restart the app, then only those articles appear with a notice that the offline Saved view is shown, and each opens with its analysis.
- **AC-17.2.** Given an article I only viewed, or a bookmark known only from another device, when I am offline, then it does not appear as a row that cannot open.
- **AC-17.3.** Given that I am offline, when I try to save, remove, or search, then the app explains that a connection is needed and does not change the Saved state or show empty results as if the server had answered.

### FR-18. Analyse an article link on Android

*Retired in version 0.7. The Android portal has no `+` link entry. Articles already stored by link analysis stay readable, and NFR-18 and NFR-19 still apply to the server.*

**User story.** As a reader holding an article link, I want to see how other outlets worded the same event, so that I do not have to wait for the event to appear in the feed.

**Acceptance criteria.**

- **AC-18.1.** Given any reader, when I tap `+` next to search and submit a valid `http` or `https` article link, then the sheet shows that other outlets' articles are being found and compared, which takes about one to two minutes, and on success the analysed article opens in the Reader.
- **AC-18.2.** Given that the field is empty or the value is not an absolute `http(s)` URL, when I select `분석하기`, then the sheet shows an inline error and sends no request.
- **AC-18.3.** Given a link that is already stored, when I submit it, then the stored article opens at once without a new analysis.
- **AC-18.4.** Given that the analysis fails, finds no same-event article, or the daily limit is reached, when the request ends, then the sheet keeps the link and shows the reason, so that I can retry.
- **AC-18.5.** Given an analysed link, when I browse the feed or search, then neither the analysed article nor its comparison articles appear there.

### FR-19. Inspect the reviewed perspective of an economy article

**User story.** As a reader of an economy article, I want to see what the current report foregrounds and how related coverage is grouped, so that I can notice differing emphasis without treating it as a correctness or political-bias judgment.

**Acceptance criteria.**

- **AC-19.1.** Given an economy article with reviewed view-card data, when the Reader opens, then it shows the shared `이 기사의 시각` card used for politics and society, including the current article's perspective, `현재 읽는 기사 · <publisher>` when its stored publisher name is nonblank, and grouped related-outlet links. It shows no separate below-body other-outlets table.
- **AC-19.2.** Given an economy article without view-card data but with a reviewed economic lens, when the Reader opens, then it shows the economic lens with the event, this article's reviewed stance on it, and a one-line summary of that view. Where the lens supplies eligible phrase ranges, existing lens styling may mark those stored ranges.
- **AC-19.3.** Given an economy article with neither reviewed view-card data nor a reviewed economic lens, when the Reader opens, then it shows neither presentation and remains fully readable.
### FR-20. See where outlets stand on an event's issues (Web)

*Partly retired in version 0.8. The issue view below the Web Reader (AC-20.2 and AC-20.3) was removed; the Frame box (AC-20.1, AC-20.4, and AC-20.5) remains.*

**User story.** As a reader of an event covered by many outlets, I want to see the event's issues and where each outlet stands on them, so that I can find coverage that sees the event differently.

**Acceptance criteria.**

- **AC-20.1.** Given an article of an event with a reviewed issue table, when the Reader opens on the Web, then a Frame box under the publisher line shows the event in one line and, as *This article*, what the article puts in front in its headline and lead: its own position, the speaker and words it foregrounds (at most two), or the fact its headline adds in its own words. The article's frame is shown next to it.
- **AC-20.2.** Given that article, when I read the analysis, then "How other outlets see this event" lists the issues on which some outlet takes a position. Each position lists the outlets taking it, linked to their articles; an outlet whose position comes from words it quotes shows the speaker in parentheses; this article's position is tagged *This article*; outlets that report the issue only as fact are listed separately.
- **AC-20.3.** Given that I open another outlet from the issue view, when its Reader opens, then it shows its own Frame box, its own A–G marks, and the same issues from its side.
- **AC-20.4.** Given an economy article with reviewed view-card data and an issue table, when the Web Reader opens, then the shared `이 기사의 시각` card takes the article-perspective position and no separate other-outlets table is shown. Given no view-card data but a reviewed economic lens, the lens remains the fallback at that position.
- **AC-20.5.** Given an article without a reviewed frame, when the Reader opens, then no Frame box is shown.

### FR-21. Enter a comparison from a marked expression (Android)

**User story.** As a reader, I want a highlighted expression to take me directly to its comparison when evidence exists, so that I do not have to scan a separate preview above the article title.

**Acceptance criteria.**

- **AC-21.1.** Given an Android Reader with at least one displayable finding, when I scroll the article, then one fixed analysis dock identifies the active finding with its natural-language category, stored expression, and short stored explanation. The Reader renders no top `비교 포인트` section above the article title.
- **AC-21.2.** Given that I deliberately tap a highlighted title or body expression with displayable comparison evidence, when the tap completes, then the comparison detail opens for that exact finding without a second tap. The dock's comparison action opens the same detail for its active finding.
- **AC-21.3.** Given that a finding has no displayable comparison evidence, when I tap its highlight, then the dock selects or keeps its explanation and the app does not open an empty comparison surface.
- **AC-21.4.** Given that I close the comparison detail, when I return to the Reader, then the same article position and active dock finding remain available. A later ordinary scroll may select a different finding.
- **AC-21.5.** Given that MY > 뉴스 설정 > `하이라이트 진동` is on (the default), when a direct finger drag changes the active finding, then the phone gives one short tick, subject to the device haptic setting. Fling inertia, restored or programmatic movement, and marker taps give none. When the switch is off, no tick is given; the setting is kept on the device for guests and signed-in readers.

### FR-22. Identify the current outlet inside a Reader perspective card

**User story.** As a reader using an `이 기사의 시각` or economic-perspective card after the article header has scrolled away, I want the card to identify the outlet I am currently reading, so that I can interpret the perspective in context.

**Acceptance criteria.**

- **AC-22.1.** Given a Reader perspective card whose stored article has a nonblank publisher name, when the card renders, then a secondary line immediately below its heading reads `현재 읽는 기사 · <publisher>`.
- **AC-22.2.** Given that the stored publisher name is blank, when the card renders, then the card shows no invented, generic, or placeholder outlet name.
- **AC-22.3.** Given that the card is visible after the article metadata has scrolled off screen, when I inspect it in politics, society, or economy, then the current publisher remains identifiable without returning to the article header.

### FR-23. See how other outlets frame the same event (`이 기사의 시각`)

**User story.** As a reader of a politics or society article, I want to see in one place what this article puts in front and which outlets lean the same way, report it as fact, or lean the other way, so that I can open a differently framed article without searching.

**Acceptance criteria.**

- **AC-23.1.** Given an article with a reviewed view card, when the Reader opens, then `이 기사의 시각` shows one sentence on how this article covers the event and three groups of the other outlets: `이 기사와 같은 쪽`, `중립·사실 전달`, and `이 기사와 다른 쪽`.
- **AC-23.2.** Given a group, when it renders, then each line gives what those outlets put in front and their publisher logos; a group with no outlet shows `없음`.
- **AC-23.3.** Given that I select a publisher logo, when the action completes, then that outlet's article opens in the Reader.
- **AC-23.4.** Given an article that is not visible in the feed or an article without a reviewed view card, when the Reader opens, then that article is not linked from any card and its own Reader shows no card.

### FR-24. Browse from the Home portal and topic-level News (Android)

**User story.** As a news reader, I want a Home screen that shows what is being read and what is happening now, and News tabs that show each topic once, so that I can pick a story without scrolling through duplicates.

**Acceptance criteria.**

- **AC-24.1.** Given that I open the app, when Home renders, then it shows the search field, `실시간 트렌드`, `이슈` and `속보` headlines, the Seoul weather card, the market card (KOSPI, USD/KRW, NASDAQ, S&P 500), and `주요 뉴스`; the bottom navigation has `홈`, `뉴스`, `저장`, and `MY`.
- **AC-24.2.** Given `실시간 트렌드`, when it renders, then it lists five distinct topics numbered 1–5, ordered by the number of distinct readers over the last 3 hours and filled with the latest topics when fewer qualify. A read counts only when the article body has been shown in the foreground for 3 uninterrupted seconds.
- **AC-24.3.** Given `이슈`, when it renders, then it rotates the three topics with the most reactions over the last 24 hours; `속보` shows recent articles whose titles match breaking-news keywords. Selecting a headline opens its article.
- **AC-24.4.** Given the News tab, when I choose `전체 뉴스`, `정치`, `사회`, or `경제`, then each topic appears once with its photo, headline, and publisher; `언론사` lists publishers and then their articles. Selecting an entry opens that article in the Reader.
- **AC-24.5.** Given that weather or a market quote cannot be loaded, when Home renders, then the unavailable card or instrument is left out and the rest of Home stays usable.
- **AC-24.6.** Given the weather card, when I select it, then `날씨 정보` shows the current temperature and condition, `오늘 최고` and `오늘 최저`, the observation time, and the provider and license attribution links.
- **AC-24.7.** Given that I am on a tab, when I select the same tab again in the bottom navigation, then its list scrolls back to the top. Given a screen with a back arrow, when I swipe in from the screen edge, then the app goes back as the arrow does.

### FR-25. React to an article

**User story.** As a signed-in reader, I want to leave a quick reaction to an article and see how others reacted, so that I can express my response without writing a comment.

**Acceptance criteria.**

- **AC-25.1.** Given the end of an article, when the Reader renders, then `이 기사를 어떻게 보셨나요?` shows five reactions — `추천해요`, `좋아요`, `감동이에요`, `화나요`, `슬퍼요` — each with its current count.
- **AC-25.2.** Given that I am signed in, when I select a reaction, then it becomes my only reaction to that article; selecting another type replaces it, and selecting the same type removes it. Counts reflect the current reactions.
- **AC-25.3.** Given that I am not signed in, when I select a reaction, then no count changes.

### FR-26. Read articles with their own images and formatted summaries

**User story.** As a reader, I want to see an article's photos and its summary and caption lines as the outlet laid them out, so that the article reads like the original without losing the analysis.

**Acceptance criteria.**

- **AC-26.1.** Given an article with registered images, when the Android Reader opens, then its images appear in body order, and its first image is the thumbnail in Home and News. An article without images shows none; no image is borrowed from another article.
- **AC-26.2.** Given an article with stored summary or caption ranges, when the Reader renders, then summary lines appear before the body in semibold text and captions in muted smaller text.
- **AC-26.3.** Given formatting ranges that do not match the stored article text, when the Reader renders, then the article is shown as plain text, and the A–G highlights stay on their stored passages.

### FR-27. Manage subscribed publishers

**User story.** As a signed-in reader, I want to find publishers quickly and subscribe to the ones I read, so that my 구독 view shows the outlets I chose.

**Acceptance criteria.**

- **AC-27.1.** Given MY > `구독한 언론사 관리` or Home > `구독 관리`, when `구독 관리` opens, then it shows `전체` and `구독` filters, a sort control (`가나다순` or subscription order), a publisher search field, and a list of publishers with their logos and a `+ 구독` action.
- **AC-27.2.** Given a search term, when I type it, then the list narrows to matching publishers on the device.
- **AC-27.3.** Given that I am signed in, when I select `+ 구독` or remove a subscription, then the list and the 구독 view change accordingly; in subscription order, publishers appear in the order I subscribed.
- **AC-27.4.** Given that I am not signed in, when I open the screen, then it says `로그인하면 구독 설정을 저장할 수 있어요.` When I select `+ 구독`, then the app asks me to sign in first (`관심 언론사를 구독할까요?`); if I sign in, that publisher is subscribed, and if I dismiss the request, nothing changes.
- **AC-27.5.** Given that I am not signed in and have no subscribed publisher, when Home shows `구독한 언론사`, then it shows `로그인하고 구독하기`, which asks me to sign in first; signed in, the same place shows `언론사 선택하기`, which opens `구독 관리`.

### FR-28. Report a problem from MY

**User story.** As a reader who met a problem, I want to report it with the app details already filled in, so that the team can reproduce it.

**Acceptance criteria.**

- **AC-28.1.** Given MY > `문제 신고`, when I select it, then the mail app opens with the subject `[FrameLESS 문제 신고] <version name> (<version code>)` and a body with three questions and the app version, device model, and Android release and API level.
- **AC-28.2.** Given the opened mail, when I do not send it, then nothing is sent; no account, article, or usage data is added.
- **AC-28.3.** Given a phone with no mail app, when I select `문제 신고`, then the report text is copied to the clipboard.

### FR-29. Read the privacy notice and delete my account

**User story.** As a reader who no longer uses FrameLESS, I want to see how my data is handled and delete my account with its records, so that my personal data does not stay in the service.

**Acceptance criteria.**

- **AC-29.1.** Given MY > `계정` > `개인정보 처리 안내` on Android or Web, when it opens, then it shows how account and usage records, service diagnostics, retention and deletion, and inquiries are handled.
- **AC-29.2.** Given that I am signed in, when I open MY > `로그인 방법` > `회원 탈퇴`, then the screen states that the account and its saved articles, subscriptions, and reactions are deleted and cannot be restored, and deletion is possible only after I check the confirmation box and verify myself with my current password or a linked sign-in method.
- **AC-29.3.** Given that deletion completes, when the app returns to MY, then I am signed out, my personal records are no longer shown on either client, and public articles stay readable.
- **AC-29.4.** Given that the account has no usable sign-in method, when I open `회원 탈퇴`, then the screen shows the team contact address instead of a delete action.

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
| NFR-12 | *Retired in version 0.8. It covered the paired-expression card, retired with FR-13. The text in `다른 보도와 비교` is covered by NFR-22 and NFR-31.* | — |
| NFR-13 | *Retired in version 0.8, with FR-14.* | — |
| NFR-14 | **100%** of decorative Home/category artwork shall be excluded from screen-reader semantics; each outlet row in `다른 보도와 비교` shall expose one coherent semantic unit named by its publisher, with its selected state. | Android instrumentation accessibility-semantics test. |
| NFR-15 | *Retired in version 0.7. It measured the Android reading-guide rail, retired with FR-12.* | — |
| NFR-16 | *Retired in version 0.8. It measured line limits of the paired-expression card, retired with FR-13.* | — |
| NFR-17 | Offline on Android, **100%** of displayed Saved rows shall open into the stored article and its analysis; **0** displayed rows shall be summary-only. | UAT-09 and UAT-10; Android repository and instrumentation tests. |
| NFR-18 | A link-analysis caller that is not a developer account shall be limited to **3** new analyses per client address per day, and all such callers to **30** per day; usage records shall store **0** raw client addresses. | Backend tests of the daily limits and code review of the usage record. |
| NFR-19 | **0** articles stored by a link analysis shall appear in the feed or feed search. | Backend tests of feed and search after a link import. |
| NFR-20 | **100%** of economic-lens phrases, Frame box quotes and fact phrases, and issue-view wording shall be words of the stored article they belong to, and every outlet in an issue table shall be an article of the same event; a mismatch shall be rejected at import or left out at read time. | Import validation tests and per-article projection tests. |
| NFR-21 | *Retired in version 0.7. It measured the removed Android Reader top `비교 포인트` section. See FR-21 for the current direct marker/dock entry behaviour.* | — |
| NFR-22 | **100%** of displayed per-pair category-and-reason blocks shall come from the selected page's valid stored summary. A blank, malformed, or unsupported summary shall render **0** substitute category or generated reason strings. | Unit tests for summary parsing and Android/Web comparison-detail tests. |
| NFR-23 | The comparison detail shall expose one selectable row for every eligible distinct publisher returned by the analysis and shall apply **0** client-side three-publisher caps. | API projection tests and Android/Web comparison-detail tests with more than three eligible publishers. |
| NFR-24 | Given an economy article with reviewed view-card data, the Reader shall render the shared `이 기사의 시각` presentation and **0** separate below-body other-outlets tables. Given no view-card data and a reviewed economic lens, the lens remains available. | Android/Web Reader tests for view-card and lens fallback states. |
| NFR-25 | **100%** of nonblank stored publisher names supplied to Reader perspective cards shall render as the current-article line; a blank stored publisher name shall produce **0** placeholder outlet names. | Compose/UI tests for political, society, and economy card variants, including blank-name fixtures. |
| NFR-26 | Android telemetry shall record **0** account ids, user names, e-mail addresses, search texts, pasted links, article ids, titles, or bodies, and shall set no user id. Crash reports shall carry only the stack trace, device model, app version, and the screen and location keys. Telemetry shall run only in builds configured with the Firebase project file. | Code review of every analytics and crash-reporting call; unit tests of the event parameters. |
| NFR-27 | The server shall accept at most **100** login attempts per client address and **10** per account or identifier in any 10 minutes, and at most **30** registrations per client address per hour; requests over a limit shall be refused. | Backend tests of each limit. |
| NFR-28 | A comparison-data repair shall only add data: **0** existing findings or comparisons removed or changed. A new finding shall be added only when a pair-specific A–G explanation already exists and both phrases match the stored article texts exactly; the repair shall make **0** model calls. | Repair tests and a dry-run report before each shared-database write. |
| NFR-29 | Weather and market cards shall request **0** location permissions and send **0** account data to the upstream providers. A market instrument that fails shall be left out (the endpoint returns an error only when all fail), a closed market shall keep its last quote, and the `실시간 트렌드` list shall be at most **15 minutes** old when shown. | Backend tests of the weather, markets, and trends endpoints; Android permission review. |
| NFR-30 | **100%** of displayed article images shall be images registered for that article; **0** images shall be generated or taken from another article. A formatting range that does not match the stored text shall fall back to plain text in **100%** of cases without blocking reading. | Import validation tests and Reader formatting tests. |
| NFR-31 | **100%** of passage text shown for a selected outlet in `다른 보도와 비교` shall be characters of that compared article's stored body or title, and its highlight shall cover exactly the stored expression range; **0** generated or reconstructed phrases shall be shown. | Unit tests of the passage excerpt (`ExpressionPairTest.kt`) and code review of the Web comparison panel. |
| NFR-32 | Account deletion shall require the confirmation check and a current password or linked sign-in; after deletion, **0** saved articles, subscriptions, reactions, or recent-read records of that account shall remain readable, and public articles and analysis shall remain. | Backend tests of account deletion (`tests/test_account_deletion.py`). |

# 7. User Interface Requirements

## UI Scope and Principles

The current interface supports a reading journey. Readers start from the Home portal or the News tabs, read a stored article with its images, inspect source-linked evidence from the Reader's analysis dock and highlights, and sign in for saved articles, reactions, and subscribed publishers. Detailed wireframes and states are in `specs/ui/news-app-v1-ui.md`.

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

- **Withheld candidate:** a candidate that is not the reporter's wording, does not state the same content as the other passage, differs only in numbers, dates, or the amount of information, or shows no real difference in attitude. It is not shown to users and does not mean that no reporting difference exists.
- **Partial result:** the system presents only the verified portion of the available result and makes the limitation visible.
- **View card (`이 기사의 시각`):** one sentence on how the current article covers its event, and the other outlets grouped as this article's side, neutral or fact reporting, and the other side. The groups describe what each article puts in front, not whether it is right or which political side the outlet belongs to.
- **Economic lens:** the event and an economy article's view of it in its own words. The label describes the wording (concern, optimism, limited effect, rise, fall, swing, or neutral), not whether the article is right.
- **Frame box — This article (Web):** what the article puts in front in its headline and lead. It is the outlet's own position only for editorials and the reporter's own evaluation; otherwise it is the speaker and words the article foregrounds, or the fact its headline adds.
- **Reactions:** readers' own responses to an article. They are counts of reader choices, not a rating of the article by FrameLESS.

## Final Android UI (version 0.8)

Android opens on a Home portal: a search field, `실시간 트렌드` (five topics, expandable), `이슈` and `속보` headlines, the Seoul weather card (selecting it opens `날씨 정보`) and a market card, `주요 뉴스` with photos, and `구독한 언론사`. The header has no separate MY button. The bottom navigation has `홈`, `뉴스`, `저장`, and `MY`; selecting the current tab again scrolls it to the top, and every screen with a back arrow also goes back with an edge swipe. The News tab has `전체 뉴스`, `언론사`, `정치`, `사회`, and `경제`; topic tabs show each topic once as a photo card with its headline and publisher.

The Reader header has the save action and the `표현 분석` toggle. Below the publisher line, the article title, and `원 기사 바로가기`, the Reader shows `이 기사의 시각` when the article has a reviewed view card; economy articles without one show the economic lens. The article body shows its own images, summary lines, captions, and A–G highlights. A fixed analysis dock at the bottom names the active finding's category, its expression, and a short reason, with `다른 보도 N곳 ›` when comparisons exist. Tapping a highlight or the dock opens the comparison sheet directly; the Reader has no `비교 포인트` section above the title. The article ends with the five reactions.

The comparison sheet, `다른 보도와 비교`, begins with the current article (`<publisher> · 현재 기사`), its expression, and its reason. The other outlets follow, grouped by how their wording presents the same content (`다른 표현`, `비판·우려`, `옹호·기대`, `중립`), each heading with its number of outlets and each row with the publisher logo, name, and expression. Selecting a row expands, in place, its passage with the neighbouring sentences and the expression highlighted, the pair's reason, the article title, and `이 기사 읽기`; a horizontal swipe moves to the next or previous outlet.

MY has `계정` (`개인정보 처리 안내`, and `로그인 또는 회원가입` or, signed in, `로그인 방법` with `회원 탈퇴`), `뉴스 설정` (`구독한 언론사 관리`, `기본 분석 표시`, `하이라이트 진동`), and `앱` (`화면 설정`, `튜토리얼 다시 보기`, `문제 신고`), with `로그아웃` when signed in.

## Web Reader

For an event analysed across about ten outlets, the Web Reader shows a Frame box under the publisher line: the event in one line, what this article puts in front about it, and its frame. Articles with a reviewed view card show `이 기사의 시각` in that place, and economy articles without one show the Economic lens box. The analysis rail keeps the A–G findings and opens `다른 보도와 비교` for a selected finding. Since version 0.8 the Web follows the Android design: the news feed sits beside a briefing rail, and on phone-width screens the Reader, feed, MY, and Saved use the app's type sizes and spacing. The event issue view below the Reader was removed in version 0.8.

## Core User Flow

```mermaid
flowchart TD
    A["Open FrameLESS"] --> B["Home: search, 실시간 트렌드, 이슈·속보, weather and markets, 주요 뉴스"]
    B --> N["News: 전체 뉴스, 언론사, 정치, 사회, 경제"]
    B --> F["Search"]
    N --> F
    F --> H["Reader: stored article, images, highlights, analysis dock"]
    B --> H
    N --> H
    B --> S["저장, MY: 구독 관리, settings, 문제 신고"]
    S --> T{"Signed in?"}
    T -- "No" --> C["Sign-in explanation, then log in or register"]
    C -- "Success" --> S
    T -- "Yes" --> U["Saved list or subscribed publishers"]
    U --> H

    H --> V["이 기사의 시각 or economic lens"]
    V -- "Publisher logo" --> H
    H --> K{"Analysis available?"}
    K -- "Yes" --> M["A–G highlights and analysis dock"]
    K -- "No" --> X["Article stays readable, with a message"]
    M -- "Tap highlight or dock" --> Q{"Comparison exists?"}
    Q -- "Yes" --> R["다른 보도와 비교: current article first, grouped outlets, selected passage with neighbouring sentences"]
    Q -- "No" --> M
    R -- "이 기사 읽기" --> H
    H --> W["Reactions at the end of the article"]
```

### Android reading path

```mermaid
flowchart TD
    A["Reader opens at the top"] --> B["Dock shows the first finding"]
    B -->|"scroll"| C["Dock follows the active finding (tick if 하이라이트 진동 is on)"]
    C -->|"tap highlight or dock with comparisons"| D["다른 보도와 비교 for that finding"]
    C -->|"tap highlight without comparisons"| E["Dock keeps its explanation; no sheet"]
    D -->|"select an outlet row"| F["Its passage with neighbouring sentences, reason, and title, in place"]
    F -->|"swipe sideways"| G["Next or previous outlet expands"]
    D -->|"이 기사 읽기"| H["Compared article in the Reader, passage marked"]
    D -->|"close or pull down"| C
```

## Screens and Interactions

| Screen | Main elements and user actions | Resulting transition or error handling |
| --- | --- | --- |
| **1. Login and Registration** | `Google로 계속하기`, email registration with a one-time verification code, login with an email or username and password, `비밀번호를 잊었나요?`, `회원가입`, and `로그인 없이 둘러보기`. Reached from MY or from a sign-in explanation. | Success returns to the screen the reader came from. Failed credentials, codes, or provider checks show a concise inline message and stay in the flow; too many attempts are refused. |
| **2. Home (Android)** | Search field, `실시간 트렌드` (expand to see all five), `이슈` and `속보` headlines, weather card, market card, `주요 뉴스` photo cards, `구독한 언론사` with `구독 관리`, bottom navigation. | Selecting a trend, headline, or news card opens its article; selecting the weather card opens `날씨 정보`. Without subscriptions, `로그인하고 구독하기` (signed out) asks for sign-in and `언론사 선택하기` (signed in) opens `구독 관리`. A weather card or market instrument that cannot load is left out; the rest of Home stays usable. |
| **3. News (Android)** | `전체 뉴스`, `언론사`, `정치`, `사회`, `경제` tabs; topic photo cards with headline and publisher; publisher list then articles under `언론사`; search action. | Selecting a card opens that article. Loading, offline, and empty states show their own message and no invented card. |
| **4. Search** | Query field, All, Politics, Society, and Economy filters, and article rows. | Clearing or closing search restores the previous screen and tab. No result shows an empty-state message. |
| **5. Reader** | Save action, `표현 분석` toggle, publisher, time, category, title, `원 기사 바로가기`, `이 기사의 시각` or economic lens, article images, summary and caption lines, A–G highlights, fixed analysis dock, reactions. Web has an always-visible analysis rail and, for an article with neither card, the Frame box. | Tapping a highlight or the dock with comparisons opens the comparison sheet; without comparisons the dock keeps its explanation. A publisher logo in `이 기사의 시각` opens that article. Unavailable analysis leaves the article readable with a message. |
| **6. Comparison Sheet** | `다른 보도와 비교` header and close action; the current article (`<publisher> · 현재 기사`) with its expression and reason; the other outlets grouped under `다른 표현`, `비판·우려`, `옹호·기대`, or `중립` with counts, each row with logo, publisher, and expression; for the selected row, its passage with the neighbouring sentences, the pair's reason, the article title, and `이 기사 읽기`. | Selecting a row expands it in place and selecting it again collapses it; a sideways swipe moves to the next or previous outlet. `이 기사 읽기` opens the compared article in the Reader with the passage marked; Back returns to the source article. A row without a stored expression shows the article title; a missing reason shows none. Closing or pulling down returns to the same Reader state. |
| **7. Reactions** | `이 기사를 어떻게 보셨나요?` with `추천해요`, `좋아요`, `감동이에요`, `화나요`, `슬퍼요` and their counts. | A signed-in reader's choice replaces their previous one, and choosing it again removes it. Without a session no count changes. |
| **8. Saved** | Saved articles in recent-save order. On Android offline, only locally complete Saved articles, with an offline notice. | Saved state follows the account across clients. Without a session, Saved opens the sign-in explanation. |
| **9. MY (Android)** | `계정`: `개인정보 처리 안내`, and `로그인 또는 회원가입` or, signed in, `로그인 방법` (with `회원 탈퇴`). `뉴스 설정`: `구독한 언론사 관리`, `기본 분석 표시`, `하이라이트 진동`. `앱`: `화면 설정`, `튜토리얼 다시 보기`, `문제 신고`. `로그아웃` when signed in. | `튜토리얼 다시 보기` opens the tutorial. `회원 탈퇴` deletes the account after the confirmation check and a password or linked sign-in. `문제 신고` opens the mail app with the report filled in, or copies it when no mail app exists. Logging out keeps public reading available. |
| **10. Subscription Management (Android)** | `구독 관리` title, `전체` and `구독` filters, `가나다순` or subscription order, publisher search, publisher list with logos and `+ 구독`. | Signed in, subscribing or removing updates the list and the 구독 view. Without a session, the screen says that sign-in is needed to save subscriptions, and `+ 구독` asks for sign-in first and subscribes after it. |

## Final Screens (version 0.8)

All screenshots were taken on December 12, 2026 on a Galaxy phone running the final build installed from ONE Store (main `ae2f46a`).

<img width="300" alt="Final Home portal" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/01-home.jpg" />

**Figure F.1. Home portal.**  
Search, `실시간 트렌드`, the Seoul weather card and the KOSPI market card aligned to the page margin, the `이슈` headline, and `주요 뉴스` photo cards. The header has no separate MY button; MY is in the bottom navigation.

<img width="300" alt="Final weather detail" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/02-weather-detail.jpg" />

**Figure F.2. Weather detail.**  
Tapping the weather card opens `날씨 정보`: the current temperature and condition, `오늘 최고` and `오늘 최저`, the observation time, and the Open-Meteo and CC BY 4.0 attribution links.

<img width="300" alt="Final News topics" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/03-news-topics.jpg" />

**Figure F.3. News — `전체 뉴스`.**  
Each topic appears once as a photo card with its headline and publisher. `언론사`, `정치`, `사회`, and `경제` are the other tabs.

<img width="300" alt="Final search results" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/04-search.jpg" />

**Figure F.4. Search.**  
Results for `대법원` under `전체`, with `정치`, `사회`, and `경제` filters. Each row shows the title, publisher, category, and a matching excerpt.

<img width="300" alt="Final Reader with view card" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/05-reader-view-card.jpg" />

**Figure F.5. Reader with `이 기사의 시각`.**  
The header has the save action and the `표현 분석` toggle. Below the title and `원 기사 바로가기`, the card states what this article puts in front, with the related outlets' logos and `다른 보도 5곳`. The analysis dock at the bottom shows the active expression «12·3 비상계엄 사태», its category `한쪽의 명명이 반영된 표현`, its reason, and `다른 보도 3곳 ›`.

<img width="300" alt="Final view card groups" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/06-view-card-groups.jpg" />

**Figure F.6. `이 기사의 시각` expanded.**  
The other outlets are grouped as `이 기사와 같은 쪽`, `중립·사실 전달`, and `이 기사와 다른 쪽`, each line with what those outlets put in front and their publisher logos. A logo opens that outlet's article in the Reader.

<img width="300" alt="Final comparison sheet" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/07-comparison-sheet.jpg" />

**Figure F.7. Comparison sheet — `다른 보도와 비교`.**  
The current article (매일경제 · 현재 기사) and its expression «12·3 비상계엄 사태» come first, with the reason. The other outlets follow, grouped by how their wording presents the same fact: `다른 표현` (세계일보) and `중립` (국민일보, 뉴시스, «내란 사태»).

<img width="300" alt="Final comparison passage" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/08-comparison-passage.jpg" />

**Figure F.8. Selected outlet in the comparison sheet.**  
Selecting 국민일보 expands its passage with the neighbouring sentences and the compared expression highlighted, the reason, the article's title, and `이 기사 읽기`.

<img width="300" alt="Final reactions" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/09-reactions.jpg" />

**Figure F.9. End of the article and reactions.**  
`이 기사를 어떻게 보셨나요?` with `추천해요`, `좋아요`, `감동이에요`, `화나요`, and `슬퍼요` and their counts. The analysis dock stays at the bottom.

<img width="300" alt="Final login" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/10-login.jpg" />

**Figure F.10. Login.**  
`Google로 계속하기`, email or username login, `비밀번호를 잊었나요?`, `회원가입`, and `로그인 없이 둘러보기`.

<img width="300" alt="Final MY" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/11-my.jpg" />

**Figure F.11. MY (signed out).**  
`계정` (`개인정보 처리 안내`, `로그인 또는 회원가입`), `뉴스 설정` (`구독한 언론사 관리`, the `기본 분석 표시` and `하이라이트 진동` switches), and `앱` (`화면 설정`, `튜토리얼 다시 보기`, `문제 신고`).

<img width="300" alt="Final subscription management" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/final/12-subscription.jpg" />

**Figure F.12. Subscription management (signed out).**  
`구독 관리` with `전체` and `구독` filters, `가나다순`, publisher search, and the publisher list with `+ 구독`. Signed out, the screen notes that sign-in is needed to save subscriptions.

## Iteration 5 Screens (History)

<img width="300" alt="Iteration 5 Home portal" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-5/01-home-portal.jpg" />

**Figure 5.1. Home portal.**  
Search, `실시간 트렌드`, the Seoul weather card, the KOSPI market card, and `주요 뉴스` photo cards. The bottom navigation leads to News, Saved, and MY.

<img width="300" alt="Iteration 5 News topics" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-5/02-news-topics.jpg" />

**Figure 5.2. News — `전체 뉴스`.**  
Each topic appears once as a photo card with its headline and publisher. `언론사`, `정치`, `사회`, and `경제` are the other tabs.

<img width="300" alt="Iteration 5 Reader with view card" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-5/03-reader-view-card.jpg" />

**Figure 5.3. Reader with `이 기사의 시각`.**  
The card states how this article covers the event and groups the other outlets into `기대를 앞세운 기사`, `중립·사실 전달`, and `우려를 앞세운 기사`, each with what they put in front and their publisher logos. The title expression «건설 재촉» is highlighted, and the analysis dock at the bottom shows its category, `다른 보도 2곳 ›`, and its reason.

<img width="300" alt="Iteration 5 comparison sheet" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-5/04-comparison-sheet.jpg" />

**Figure 5.4. Comparison sheet.**  
The glance list shows the current article (동아일보 «건설 재촉») and each compared outlet with its phrase and category. For the selected outlet, the `표현 비교` card puts the two expressions side by side, followed by that pair's category and reason, the compared article, and the pager.

<img width="300" alt="Iteration 5 Reader highlights and reactions" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-5/05-reader-reactions.jpg" />

**Figure 5.5. Body highlights and reactions.**  
Highlighted body expressions and the five reactions at the end of the article. The dock follows the active finding as the reader scrolls.

<img width="300" alt="Iteration 5 MY" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-5/06-my.jpg" />

**Figure 5.6. MY (signed out).**  
Sign-in entry, news settings (`구독한 언론사 관리`, `기본 분석 표시`), and app settings (`화면 설정`, `튜토리얼 다시 보기`, `문제 신고`).

<img width="300" alt="Iteration 5 subscription management" src="https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/images/iteration-5/07-subscription-management.jpg" />

**Figure 5.7. Subscription management (signed out).**  
`전체` and `구독` filters, `가나다순` order, publisher search, and the publisher list with `+ 구독`. Signed out, the screen notes that sign-in is needed to save subscriptions.

## Iteration 4 Screens (History)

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
