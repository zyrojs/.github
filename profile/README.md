<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zyrojs/.github/main/profile/zyro-dark.svg">
    <img src="https://raw.githubusercontent.com/zyrojs/.github/main/profile/zyro-light.svg" alt="zyro" height="72">
  </picture>
</p>

**zyro** is a NestJS backend core that several projects share. A project is created from a tagged release with the zyro CLI, builds its own domain on top, and keeps taking core updates. Optional features, such as calendar and booking, are plugins in their own repositories.

| Repository | What it is |
| --- | --- |
| [zyro](https://github.com/zyrojs/zyro) | The backend core: authentication, identity, workspaces and permissions, notifications, infrastructure and the plugin loader |
| [zyro-cli](https://github.com/zyrojs/zyro-cli) | Creates zyro projects and installs, updates and checks core and plugins |

## Plugins

Each plugin is its own repository, installed with `zyro plugin add github:zyrojs/zyro-plugin-<name>`. The plugin repositories are private, so the links open only for people with access.

| Plugin | What it brings | Needs |
| --- | --- | --- |
| [`access-grants`](https://github.com/zyrojs/zyro-plugin-access-grants) | share something with someone until a date, revoke it, request it, and see who looked | `approvals` |
| [`accounting`](https://github.com/zyrojs/zyro-plugin-accounting) | double-entry bookkeeping: chart of accounts, journal entries, fiscal periods |  |
| [`accounting-reports`](https://github.com/zyrojs/zyro-plugin-accounting-reports) | trial balance, general ledger, balance sheet, income statement | `accounting` |
| [`accounting-sync`](https://github.com/zyrojs/zyro-plugin-accounting-sync) | copies booked journal entries to an external accounting system | `accounting` |
| [`accounting-sync-hesabfa`](https://github.com/zyrojs/zyro-plugin-accounting-sync-hesabfa) | Hesabfa provider for accounting sync | `accounting-sync` |
| [`approvals`](https://github.com/zyrojs/zyro-plugin-approvals) | requests a reviewer decides on: applications, change requests |  |
| [`archive`](https://github.com/zyrojs/zyro-plugin-archive) | folders and versioned documents with tags, trash and full-text search |  |
| [`assistant`](https://github.com/zyrojs/zyro-plugin-assistant) | AI assistant in chat that uses the tools and knowledge features declare | `chat` |
| [`booking`](https://github.com/zyrojs/zyro-plugin-booking) | bookable resources, availability slots, bookings with optional approval | `calendar` |
| [`bookmarks`](https://github.com/zyrojs/zyro-plugin-bookmarks) | save anything for later |  |
| [`calendar`](https://github.com/zyrojs/zyro-plugin-calendar) | calendars, events, recurrence, reminders, sharing, ICS feeds |  |
| [`calls`](https://github.com/zyrojs/zyro-plugin-calls) | voice and video calls on a self-hosted LiveKit server | `chat` |
| [`chat`](https://github.com/zyrojs/zyro-plugin-chat) | direct messages, groups, workspace inboxes and channels, chats of feature records | `reactions` |
| [`cms`](https://github.com/zyrojs/zyro-plugin-cms) | pages and articles with versions, publishing, categories, tags and media |  |
| [`comments`](https://github.com/zyrojs/zyro-plugin-comments) | comments with one level of replies on anything | `reactions` |
| [`contracts`](https://github.com/zyrojs/zyro-plugin-contracts) | contract templates, ordered signers, e-signature with proof |  |
| [`correspondence`](https://github.com/zyrojs/zyro-plugin-correspondence) | office letters: numbering, approval, signing, referrals, cartable | `archive`, `workflows`, `comments`, `bookmarks`, `hrm`, `email` |
| [`domains`](https://github.com/zyrojs/zyro-plugin-domains) | custom domains, verified with a DNS TXT record |  |
| [`email`](https://github.com/zyrojs/zyro-plugin-email) | mailboxes on verified domains, provisioned on mailcow | `domains` |
| [`follows`](https://github.com/zyrojs/zyro-plugin-follows) | follow anything, with optional approval and suggestions | `safety` |
| [`forms`](https://github.com/zyrojs/zyro-plugin-forms) | multi-step Persian and English forms with validation and files |  |
| [`hrm`](https://github.com/zyrojs/zyro-plugin-hrm) | departments, positions, employees, certificates and their documents | `archive` |
| [`hrm-time`](https://github.com/zyrojs/zyro-plugin-hrm-time) | shifts, leave requests and attendance | `hrm`, `calendar`, `workflows` |
| [`invoice`](https://github.com/zyrojs/zyro-plugin-invoice) | sales and purchase invoices with VAT, booked in accounting | `accounting` |
| [`marketplace`](https://github.com/zyrojs/zyro-plugin-marketplace) | money collected for workspaces: commission, releases, monthly service invoices | `accounting`, `payment`, `wallet`, `invoice` |
| [`meetings`](https://github.com/zyrojs/zyro-plugin-meetings) | scheduled meetings in a video room, with attendance and reminders | `calls`, `chat`, `calendar` |
| [`moadian`](https://github.com/zyrojs/zyro-plugin-moadian) | reports sales invoices to the Iranian tax system (not yet tried against it) | `accounting`, `invoice` |
| [`payment`](https://github.com/zyrojs/zyro-plugin-payment) | bank gateway payments, booked in accounting | `accounting` |
| [`payment-pep`](https://github.com/zyrojs/zyro-plugin-payment-pep) | Pasargad (PEP) bank gateway | `payment` |
| [`payment-sep`](https://github.com/zyrojs/zyro-plugin-payment-sep) | Saman (SEP) bank gateway | `payment` |
| [`posts`](https://github.com/zyrojs/zyro-plugin-posts) | posts and feeds by any kind of owner | `safety`, `follows`, `reactions`, `comments`, `bookmarks` |
| [`progress`](https://github.com/zyrojs/zyro-plugin-progress) | a person's progress through onboarding and other multi-step flows |  |
| [`reactions`](https://github.com/zyrojs/zyro-plugin-reactions) | likes, emoji and votes on anything |  |
| [`reports`](https://github.com/zyrojs/zyro-plugin-reports) | user reports on anything, with a staff review queue |  |
| [`safety`](https://github.com/zyrojs/zyro-plugin-safety) | blocks, mutes and suspensions |  |
| [`sites`](https://github.com/zyrojs/zyro-plugin-sites) | public websites built from CMS pages, with custom domains | `cms`, `domains` |
| [`verification`](https://github.com/zyrojs/zyro-plugin-verification) | verified badges granted by staff after an application | `approvals`, `forms` |
| [`voip`](https://github.com/zyrojs/zyro-plugin-voip) | manages and reports on a workspace's Issabel phone system | `archive` |
| [`wallet`](https://github.com/zyrojs/zyro-plugin-wallet) | wallets of users and workspaces, top-up and withdrawal | `accounting`, `payment` |
| [`workflows`](https://github.com/zyrojs/zyro-plugin-workflows) | pipelines and automations with people, forms and timers | `forms` |

The frontend counterpart is **[wan](https://github.com/wan-js)**: a Next.js core that mirrors zyro screen for screen.
