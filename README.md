# Campus Helpdesk

Campus Helpdesk is a browser prototype of a facilities and IT request portal for SRM Institute of Science and Technology, Tiruchirappalli. A visitor can file a request, follow its status, and walk through requester, staff, and administrator views of the same local register.

Live demo: [https://campus-helpdesk-deploy.vercel.app](https://campus-helpdesk-deploy.vercel.app)

## What it does

- Overview page with request counts, recent items, and the three desk roles
- Request intake with category, location, title, and description
- Request list, search, filters, and ticket detail with status history
- Staff queue for assignment, priority, and status changes
- Administrator view for categories and the local user list
- Scope, architecture, and delivery pages that describe a proposed campus system

The desk starts with six categories and three placeholder identities (`Workspace requester`, `Workspace staff`, and `Workspace administrator`). New requests are created in the current browser.

## Tech stack

- React 19 and TypeScript
- TanStack Start and TanStack Router
- Vite
- Tailwind CSS
- Zustand with `localStorage` persistence
- Recharts for the dashboard counts

The architecture pages describe a proposed Spring Boot and MySQL design. This repository implements the browser prototype only.

## Run locally

1. Install Node.js 22 or another current LTS release.
2. In this folder, run `npm install`.
3. Run `npm run dev`.
4. Open the local address printed in the terminal.

Useful commands:

```bash
npm run lint
npm test
npm run typecheck
npm run build
```

## Limitations

- Requests, comments, and status history are stored in the current browser's `localStorage`. They are not shared across devices or browsers, and clearing site data removes them.
- The "Viewing as" role selector is a local workflow preview. It is not campus sign-in, and it does not authenticate a real student or staff account.
- There is no live campus backend, email, SMS, or file upload.
- The placeholder identities use `@local.invalid` addresses. They are not real campus users.

## License

MIT. See [LICENSE](LICENSE).
