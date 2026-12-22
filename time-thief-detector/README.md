# TIME THIEF DETECTOR

An iPad-first, local-first time-awareness app. The goal is not to maximize productivity; it is to help people notice where their time goes and choose what matters.

## Differentiation

Unlike conventional time trackers that emphasize billable hours, activity totals, or blocking distractions, this app separates:
- **Intentional time** — hobbies, games, social time, family time, and leisure the user deliberately chooses.
- **Necessary time** — tasks and obligations.
- **Recovery time** — rest and recovery.
- **Unplanned time** — time the user reports as having drifted away from their intention.

The product never assumes entertainment is waste. It surfaces patterns as hypotheses, shows the underlying records, and proposes small reversible experiments rather than shame or punitive streaks.

## Implemented

- iPad-friendly responsive dashboard and navigation.
- Timestamp-based activity timer (elapsed time remains accurate after backgrounding).
- Manual activity entries and quick time-loss capture.
- Trigger tagging (boredom, fatigue, notifications, autoplay, unclear next action, procrastination, interruptions, habitual opening).
- Daily timeline, category summaries, seven-day analysis, and pattern rules.
- Daily reflection and small improvement experiment prompt.
- Editable detection thresholds.
- Manual Screen Time entry.
- Local browser storage, JSON backup/restore, CSV export, and full reset.
- Japanese UI.

## Honest platform limitations

This is a browser app. It cannot silently inspect other iPad apps or read Screen Time reports. Screen Time figures are entered manually. A native iPad app could investigate Apple's Screen Time frameworks and entitlements, but that is a separate native development track and has platform/privacy requirements.

## Run on iPad

Open `index.html` in a browser-capable static host. To deploy with GitHub Pages, set the repository's Pages build/deployment source to **GitHub Actions** in Settings → Pages. The workflow in `.github/workflows/time-thief-pages.yml` then deploys this folder when changes are pushed to `main`.

## Data and privacy

Records are stored in the browser's local storage on the device. Clearing Safari website data can erase them. Export JSON backups regularly. No account, analytics, external API, or server database is used.

## Current quality status

This is an initial functional release, not a verified 100-point production product. Test timer lifecycle, Safari storage behavior, import/export, date boundaries, and accessibility on the target iPad before relying on it for long-term records.
