<div align="center">

<img width="88" src="public/icon.png" alt="Forge logo">

# Forge

A new way of building dashboards

[![Stars](https://img.shields.io/github/stars/mvriu5/forge?style=flat&color=e8622c&labelColor=151515&logo=github&logoColor=white)](https://github.com/mvriu5/forge)
[![Last commit](https://img.shields.io/github/last-commit/mvriu5/forge?style=flat&color=e8622c&labelColor=151515)](https://github.com/mvriu5/forge/commits)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-e8622c?style=flat&labelColor=151515&logo=nextdotjs&logoColor=white)](package.json)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Drizzle-e8622c?style=flat&labelColor=151515&logo=postgresql&logoColor=white)](drizzle.config.ts)

[Widgets](#widgets) | [Self-hosting](#self-hosting) | [Environment variables](#environment-variables) | [API reference](#api-reference)

<img width="860" src="public/mockup.png" alt="A Forge dashboard with inbox, clock, countdown, GitHub, meetings, weather and todos">

</div>

Forge brings your most important dashboards and tools into a single self-hostable app, so you do not have to juggle multiple websites or programs. Your data stays on your own infrastructure.

## Widgets

| Meetings | Inbox | GitHub |
|:---:|:---:|:---:|
| <img src="public/meetings_preview.svg" alt="Meetings widget"> | <img src="public/inbox_preview.svg" alt="Inbox widget"> | <img src="public/github_preview.svg" alt="GitHub widget"> |
| Upcoming meetings from your Google account | Gmail in one place | Repositories, issues and pull requests |
| **GitHub Heatmap** | **Todo** | **Kanban Board** |
| <img src="public/githubheatmap_preview.svg" alt="GitHub Heatmap widget"> | <img src="public/todo_preview.svg" alt="Todo widget"> | <img src="public/kanban_preview.svg" alt="Kanban widget"> |
| Your contributions over time | Tasks and to-dos | Tasks in columns |
| **Markdown Editor** | **Bookmark** | **Crypto** |
| <img src="public/editor_preview.svg" alt="Editor widget"> | <img src="public/bookmark_preview.svg" alt="Bookmark widget"> | <img src="public/crypto_preview.svg" alt="Crypto widget"> |
| Notes, documentation or blog posts | Favorite websites and quick links | Coinbase markets and price movement |
| **Clock** | **Countdown** | **Weather** |
| <img src="public/clock_preview.svg" alt="Clock widget"> | <img src="public/countdown_preview.svg" alt="Countdown widget"> | <img src="public/weather_preview.svg" alt="Weather widget"> |
| The current time | Time left to an event | Local forecast |

The 13th widget is **Frame**. It embeds any other website in an iframe, for everything that has no widget of its own.

## Building a dashboard

- Drag, drop and resize widgets, with separate layouts for desktop, tablet and mobile
- Keep several dashboards, for example for work, personal, planning or monitoring
- Find widgets in the marketplace by name, description or tag, or filter by category
- Light, dark or system theme
- Realtime notifications that are stored per user

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd> / <kbd>Cmd</kbd> + <kbd>E</kbd> | Edit the current dashboard |
| <kbd>Down</kbd> in the widget search | Jump into the results, then move with the arrow keys |

## Self-hosting

You need Node.js 20.9 or later and a PostgreSQL database. Redis (for example Upstash) is only needed for notifications, OAuth apps only for the widgets that use them.

```bash
git clone https://github.com/mvriu5/forge.git
cd forge
npm install
```

Create a `.env` file in the root of the project:

```env
NEXT_PUBLIC_APP_URL=http://localhost:3000
BETTER_AUTH_URL=http://localhost:3000
BETTER_AUTH_SECRET=a-strong-random-string
DATABASE_URI=postgresql://user:password@localhost:5432/forge
```

Create the tables and start the app:

```bash
npx drizzle-kit push
npm run build
npm run start
```

Forge now runs on the URL from `NEXT_PUBLIC_APP_URL`.

## Environment variables

| Variable | Description | Needed for |
|---|---|---|
| `NEXT_PUBLIC_APP_URL` | The public URL of your application | Always |
| `BETTER_AUTH_URL` | Full BetterAuth URL, usually the same as the application | Always |
| `BETTER_AUTH_SECRET` | Secret key for session encryption, a strong random string | Always |
| `DATABASE_URI` | PostgreSQL connection string | Always |
| `BLOB_READ_WRITE_TOKEN` | Token for your blob storage, for example Vercel Blob | File uploads |
| `NEXT_PUBLIC_NOTIFICATIONS_ENABLED` | Set to `true` to show notifications in the app | Notifications |
| `UPSTASH_REDIS_REST_URL` | REST URL of your Upstash Redis instance | Notifications |
| `UPSTASH_REDIS_REST_TOKEN` | Access token of your Upstash Redis instance | Notifications |

<details>
<summary>Integrations: GitHub, Google, Notion and Coinbase</summary>

| Variable | Description |
|---|---|
| `GITHUB_CLIENT_ID` | Client ID of the GitHub OAuth app used by the GitHub widgets |
| `GITHUB_CLIENT_SECRET` | Client secret of the GitHub OAuth app |
| `GOOGLE_CLIENT_ID` | Client ID from Google Cloud for Calendar and Gmail |
| `GOOGLE_CLIENT_SECRET` | Client secret from Google Cloud |
| `NOTION_CLIENT_ID` | Client ID of your Notion integration |
| `NOTION_CLIENT_SECRET` | Client secret of your Notion integration |
| `COINBASE_CLIENT_ID` | API key for the Coinbase Exchange crypto widget |
| `COINBASE_CLIENT_SECRET` | Base64 API secret for Coinbase Exchange |
| `COINBASE_PASSPHRASE` | Passphrase of the Coinbase Exchange API key |

</details>

## Development

```bash
npm run dev        # Start the Next.js dev server
npm run build      # Create a production build
npm run typecheck  # Run TypeScript checks without emitting files
npm run lint       # Run Biome linting
npm run format     # Format files with Biome
npm run check      # Run Biome formatting/lint checks
npm run storybook  # Browse the widgets in Storybook
```

Built with Next.js, Tailwind CSS, Drizzle, React Query, BetterAuth, Zod, Biome, Scalar and Upstash Realtime.

### API reference

Forge serves an interactive Scalar API reference at `/reference`, during local development at `http://localhost:3000/reference`. It reads its OpenAPI document from `/openapi.json`, so keep `public/openapi.json` in sync whenever API routes are added or changed.

## Contributing

Have a bug report, feature request or question? Please [open an issue](https://github.com/mvriu5/forge/issues).

<div align="center"><sub>MIT License | Maintained by <a href="https://github.com/mvriu5">@mvriu5</a></sub></div>
