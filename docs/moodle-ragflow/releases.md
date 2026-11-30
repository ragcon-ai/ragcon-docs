# Releases

Public releases of the Moodle RAGflow Suite, newest first. Each entry is the release changelog for that
version. The plugins are versioned independently; at the initial launch all five ship together as **0.7.0**,
and later they evolve on their own SemVer lines.

Each plugin's full history also lives in its own repository (the `## Changelog` section of its README) and
on the [Moodle plugins directory](https://moodle.org/plugins) once published.

## 0.7.3

Released on 30 November 2026.

Maintenance release of the **AI provider**, **Tutor block**, **Search block** and **Usage dashboard**: Moodle
coding style, no functional or API change. The Helpdesk placement stays at 0.7.2.

## 0.7.2

Released on 30 November 2026. Update all installed plugins of the suite together.

- **AI provider (RAGflow)** `0.7.2`
    - **Security:** stricter access checks for chat answers, document links and saved content. We recommend
      updating all plugins of the suite.
    - **Fix:** assistants created from Moodle are complete on RAGflow 0.27, text actions follow a changed
      assistant model, and a missing model is reported clearly.
    - **Fix:** citation markers written with a space are recognised.
    - **Privacy:** the privacy information names the optional dashboard and Moodle log entries.
- **Tutor block** `0.7.2`
    - **Security and stability of uploads:** files are streamed to RAGflow, one upload runs at a time across
      the site, and the "unlimited" size option is replaced by 500 MB.
    - **Privacy:** new knowledge bases no longer contain names of people, courses or the site in their marker
      file; the privacy information is extended.
    - **Requires** version 0.7.2 of the AI provider.
- **Search block** and **Helpdesk placement** `0.7.2` — the privacy section names the optional dashboard and
  Moodle log entries; update together with the AI provider, which contains security improvements for them.
- **Usage dashboard** `0.7.2` — the data source subplugins declare that they store no personal data.

## 0.7.1

Released on 11 September 2026.

- **AI provider (RAGflow)** `0.7.1` — fix: facts remembered about a user are recalled in later conversations;
  labels for the caches on the admin caching page.
- **Tutor block** `0.7.1` — German translation completed.
- **Search block**, **Helpdesk placement** and **Usage dashboard** `0.7.1` — maintenance, no functional change.

## 0.7.0 — Initial public release

The first public release of the suite: the **RAGflow AI provider** plus the **Tutor block**, **Search
block**, **Helpdesk placement** and the optional **Usage dashboard**. See the [plugin pages](index.md#whats-in-the-suite) for
its features and settings.

- **AI provider (RAGflow)** `0.7.0` — initial public release: the shared backend (chat, search, sources,
  optional conversation + long-term memory) configured as a Moodle AI-provider instance.
- **Tutor block** `0.7.0` — initial public release: a per-course tutor chat with its own knowledge base.
- **Search block** `0.7.0` — initial public release: a knowledge-base search box returning ranked sources.
- **Helpdesk placement** `0.7.0` — initial public release: a site-wide help chat from the user menu.
- **Usage dashboard** `0.7.0` — initial release: admin usage/health KPIs, charts and logs.
