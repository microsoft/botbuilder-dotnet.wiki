This page provides a roadmap for the v4 SDK. Bot Builder v4 SDK builds on the feedback and learnings from the prior Bot Builder SDKs. It introduces the right levels of abstraction while enabling rich componentization of the bot building blocks. You can start with a simple bot and grow your bot in sophistication using a modular and extensible framework.

Legend of annotations: 

| Mark | Description |
| --------- | ------- |
| bullet | backlog |
| check mark | completed |
| :runner: | work in progress |
| :muscle: | stretch goal |
| :triangular_flag_on_post: | postponed |

## February 2019 (4.3.x)
- :runner: Migration from V3 to V4 (documentation and samples)
- :runner: Improve dialog abstractions
- :runner: Improve CLI path for provisioning and deployment 
- :runner: Add MVC support 
- :runner: Dev Ops and Telemetry dashboards (with Application Insights)
- :runner: continue improve docs, samples and UA content


## December 2018 (4.2.x) 
- :runner: Migration from V3 to V4 (documentation and samples)
- :runner: Improve dialog abstractions
- :runner: Docs, samples and UA content
- [x] Integrated App Insights support 
- :muscle: Improve middleware configuration and performance

## November 2018 (4.1.x) 
- :runner: Migration from V3 to V4 (Preview)
- :runner: Integrated App Insights support
- :runner: Docs, samples and UA content

## September 2018 (Stable release) 
- :runner: Final docs, samples and UA content
- :runner: Stabilization, bug fixes
- :runner: Dialog and state improvments

## August 2018
- :triangular_flag_on_post: Regression tests across Java/ Python
- :triangular_flag_on_post: Date time lib for Python/ Java
- :triangular_flag_on_post: 'core' samples available for Python/ Java
- [x] Stabilization, bug fixes

## July 2018
- :triangular_flag_on_post: Lift and shift of v3 to v4 (JS)
- [x] close gaps between C#, JS, :triangular_flag_on_post: Python, :triangular_flag_on_post: Java
- [x] Proactive messaging cleanup
- :triangular_flag_on_post: State management in Python/ Java
- :triangular_flag_on_post: LUIS and QnA recognizer for Python
- [x] Prompts and dialog cleanup, DCRs
- :triangular_flag_on_post: Prompts and dialog stack in Python/ Java

## June 2018 
- [x] State management revamp
- [x] Code cleanup
- [x] OAuth for Java
- [x] Perf improvements
- :triangular_flag_on_post: Middleware infrastructure for Java

## May 2018 (M5: broad public preview)
- [x] Unit test framework, tests for core functionality
- [x] Initial docs & UA content
- [x] Integration tests
- [x] V4 conceptual SDK docs
- :triangular_flag_on_post: Improved state management and potential DCR for state management 
- [x] Add OAthu support for V4
- [x] Align connectors across languages
- [x] Lift and shift of v3 to v4 (C#)
- :triangular_flag_on_post: Lift and shift of v3 to v4 (JS)
- :muscle: Python and Java language parity for Middleware, Prompts, Dialogs, Storage, and State Management.

## April 2018 (M3: v3 to v4 migration, new functionality and API freeze)
- [x] V3 -> V4 migration helpers for C#
- [x] V3 -> v4 migration docs for C#
- [x] V4 samples (partial)
- [x] Finalize intent & entity recognizers
- [x] Final APIs, bug fixes and polish (preview release quality)
- [x] Dialogs in C#
- :triangular_flag_on_post: LUIS, QnA client (Python)

## March 2018 (M2: Securing the architecture)
- [x] Publish Java packages
- [x] Finalize specs for Intent & Entity format, (:triangular_flag_on_post:) Analytics 
- [x] Support for Invoke activity - C#
- [x] Datetime, choice prompts in C#
- [x] Finalize state
- [x] Support for Invoke activity - JS
- [x] Java SDK (Feature parity with 2/9 C# and Node feature set)
- [x] Factored code to match desired architecture
- [x] Finalize context
- [x] Python SDK (Feature parity with 2/9 C# and Node feature set)
- [x] Async-await for Python SDK
- [x] TIMEX (C# and JS SDK)

## February 2018 (M1: Public GitHub repos)
- [x] Connector + adapter
- [x] Initial Samples
- [x] Initial Docs (Wiki)