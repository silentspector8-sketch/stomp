# stomp
# Stomp project portfolio

An independently deployable website for **Stomp — AI Desktop Companion**, by **Mohammad Faizan**. Built with React, Vite, TypeScript, Tailwind CSS, Framer Motion, Lucide React, and HTML Canvas.

## Run locally

Requires Node.js 20.19+ or 22.12+.

~~~sh
npm ci
npm run dev
~~~

Open the Local URL printed by Vite.

~~~sh
npm run build
npm run preview
~~~

The build checks TypeScript and creates the static site in `dist/`.

## Deploy on Vercel

1. Put the contents of **this folder** in their own repository, or select `stomp-website` as the Root Directory in a repository approved for publication.
2. Import that repository into Vercel using the **Vite** preset.
3. Set the build command to `npm run build` and output directory to `dist`.
4. Deploy. No environment variables or backend are required.

Keep the desktop source, database, model files, logs, executables, and local test data outside the website repository. Only character PNG assets are copied into the website. This deliverable is prepared locally for Vercel.

After assigning a public domain, set an absolute `og:image` URL and canonical URL in `index.html` for crawlers that require absolute metadata URLs.

## Project evidence

| Statement | Evidence in the desktop project |
| --- | --- |
| Walking, dragging, climbing, reaching, balancing, descent | `stomp/motion.py` and `stomp/app.py` |
| Two characters, animation, mirroring, click reactions | `stomp/sprites.py`, `stomp/assets/`, and the two art generators |
| Icon bounds, DPI, transparency | `stomp/icons.py` and `stomp/windows.py` |
| Today planner, persistent reminders, Nap, Done, Snooze | `stomp/reminders.py`, `stomp/planner.py`, `stomp/app.py` |
| Tray controls and saved pet selection | `stomp/tray.py` and SQLite preferences |
| Experimental local screen Q&A | `stomp/screen_qa.py`, `stomp/screen_text.py`, `stomp/vision.py`, `stomp/vision_setup.py` |
| Windows packaging | PyInstaller and `Build Stomp.bat` |

Screen Q&A is marked in development because accuracy, speed, and resource use are still being improved. A desktop focus timer, skins, voice, and calendar integration are planned. No completion percentages are claimed.

No Git commits were available during the audit. The timeline describes milestones supported by the source without inventing dates. The story, developer identity, and HillyDrive link came from the brief. The desktop source is not included in the website.

## Browser interactions

- Real character sheets drive Canvas animation, mirroring, dragging, and boundaries.
- Controls include Walk, Jump, Sleep, Wake Up, Follow Cursor, Happy, Study Mode, and Reset.
- Icons support pointer dragging and keyboard arrows.
- Focus timer supports pause, reset, and a short demo duration.
- Tasks support add, complete, undo, delete. Temporary reminders fire after five seconds.
- Browser tasks and reminders last for the visit. Sound starts muted.
- Dark mode remembers the preference when browser storage is available.
- Type **STOMP** outside text fields for an Easter egg.
- Gallery supports images, video, Escape, arrow keys, and dialog focus containment.
- Canvas pauses offscreen and in hidden tabs. Decorative motion can be paused. Reduced-motion preferences are respected.

The website requests no screen access and runs independently of the desktop app. Gallery sheets are genuine assets. The gallery screenshot and recording are labelled browser demonstrations.

## Verify

~~~sh
npx playwright install chromium
npx playwright test
~~~

Playwright starts Vite and checks controls, tasks, timer completion, reminders, gallery, theme, mobile navigation, reduced-motion mode, and horizontal overflow with synthetic data.
