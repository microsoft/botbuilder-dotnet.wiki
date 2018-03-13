This page provides a roadmap for the v4 SDK. Bot Builder v4 SDK builds on the feedback and learnings from the prior Bot Builder SDKs. It introduces the right levels of abstraction while enabling rich componentization of the bot building blocks. You can start with a simple bot and grow your bot in sophistication using a modular and extensible framework.

Legend of annotations: 

| Mark | Description |
| --------- | ------- |
| bullet | backlog |
| check mark | completed |
| :runner: | work in progress |
| :muscle: | stretch goal |
| :triangular_flag_on_post: | postponed |

## May 2018 (MQ: Milestone quality, broad public preview)
- Unit test framework, tests for core functionality
- Refine & stabilize based on feedback
- Final docs & UA content
- Integration tests

## April 2018 (M3: v3 to v4 migration, new functionality and API freeze)
- TIMEX (Python SDK)
- LUIS, QnA client (Python)
- Finalize intent & entity recognizers
- V3 -> V4 migration helpers
- V4 conceptual SDK docs
- Final APIs

## March 2018 (M2: Securing the architecture)
- :runner: Factored code to match desired architecture
- :runner: Finalize context
- :runner: Python SDK (Feature parity with 2/9 C# and Node feature set)
- :muscle: Java SDK (Feature parity with 2/9 C# and Node feature set)
- :runner: Finalize specs for Intent & Entity format, (:triangular_flag_on_post:) Analytics 
- :runner: Support for Invoke activity
- :runner: Finalize state
- Async-await for Python SDK
- :runner: TIMEX (C# and JS SDK)

## February 2018 (M1: Public GitHub repos)
- [x] Connector + adapter
- [x] Initial Samples
- [x] Initial Docs (Wiki)