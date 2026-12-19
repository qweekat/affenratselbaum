# affenratselbaum: the owner's own copy of "all systems you" (1.x)

Read this first. It saves relearning the app every session.

## Which repo is which
- **qweekat/affenratselbaum** (this repo) is the owner's personal phone app, version 1.x, served by GitHub Pages. It is **build output only**: every push wipes the repo (all but `.git`) and copies in the built site. Never edit files here by hand, because the next push overwrites them.
- **qweekat/all-systems-you** is the public shared app, version 0.x. Its `src/` holds that app's real source, and `docs/` is built output.
- The owner's personal laptop zip and the private setup file never go in any repo.

## Where the source lives
The source is in the project files share (`/mnt/project-files/`), not in git:
- `daily-helper/daily-helper.html`: the main app (Today, Lite, Quick, reports and the rest). Its `APP_VERSION` and changelog are at the top.
- `pantry-planner/src/app.template.html`, built by `pantry-planner/src/build.py`: the pantry and meal planner.
- `meal-checker/meal-checker.html`: its `BUILTIN_RULES` (`[level, regex, label, why]`, with levels ok/avoid/ask/limit/note) feed the pantry too.
- `pantry-planner/eatcheck/eatcheck.js`: the source of truth for "How today is going". It is pasted into daily-helper.html and the shared lite.js.
- `phone-app/src/build_phone.py`: makes `phone-app/site/` (this repo's contents) and `phone-app/private/my-setup.json` (private, never pushed). It also copies this file.

## Build and push (in this order)
1. `python3 pantry-planner/src/build.py pantry-planner/pantry-planner.html`, if the pantry or checker changed.
2. `sh daily-helper/build.sh` (Ubuntu zip).
3. `python3 phone-app/src/build_phone.py`. It stops if any DENY word (private names, medicines, conditions) shows up in the site.
4. Clone this repo, delete everything except `.git`, copy in `phone-app/site/.`, grep again for private words, commit, then `git -c push.negotiate=true push`.
Push this repo as changes are made. The public repo is pushed once at the end of the day, unless the owner says otherwise.

## Versioning
MAJOR.MINOR.PATCH. Bump MINOR for a feature and PATCH for a fix. Edit `const APP_VERSION`, then add `{v, date, items:[plain-language lines]}` at the top of the changelog list. The owner reads these entries in the app, so write them as plain sentences.

## Lite tab: the owner's daily driver
Keep Lite changes small and one-tap. Everything is event-based rather than clock-based:
- Big buttons log moments in `lg.ev`: I'm up, Eating now, Done eating for today, Going to bed.
- `liteSupps(key)` turns each supplement or routine `whens` (moments) plus `afterH` (hours before or after) into a due time. Ticks go in `lg.lite`. Ticks on the full checklist count too.
- `liteCarry()`: a dose tied to a skipped meal moves to the next free meal and never doubles up. A late dose that goes with food says to eat first.
- Eating now: pick from saved meals and pantry foods, with partial servings. Entries go in `lg.ate` as `{m, t, items, meal}`. Picking a saved meal adds its foods to the list instead of replacing it.
- Time chips can be tapped to change the time. Folds remember their state through `LITE_FOLDS`.
- Bowel movements section (`bmHtml`): one tap per movement, logged in `lg.bm {t, q, n, ease, size, tags, note}`. The user's own buttons and details are in `S.bmOpts`/`S.bmTags`, and the goal is in `S.bmGoal`.
- Sections: Take now / Coming up, Water, How you feel, Bowel movements, As needed, Eaten today, How today is going, then the folded routine lists.

## Conventions
- State is one object `S` in localStorage, and the day log is `dayLog(key)`. Use `save(); render();`. A click is handled by one delegated handler keyed on `data-*` attributes.
- Every factor must be one the user can set. Never invent a dose or target.
- Food rules follow the owner's own lists strictly, and the mold-diet tiers are settled in project notes. White rice is avoid. Brown, black and red rice are limit. Wild rice has its own note.
- Test headless with Playwright against `python3 -m http.server` (`require('playwright')` works as is). After a fix, re-run only the check that failed.
- Commits are made as `qweekat <qweekat@users.noreply.github.com>`.
