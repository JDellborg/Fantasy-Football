# ⚽ FPL Weekly Roundup for Teams

This publishes a designed weekly web page for our Fantasy Premier League
leagues, and posts a short card with a "Read the full report" button into a
Microsoft Teams chat. It runs by itself, for free, on GitHub. Once it's
set up, you don't need to touch it.

**Leagues covered** (set in `config.json`):
- Classic: 462321
- Main H2H: 462400
- Champions H2H: 939684
- FPL Challenge: 3846
- FPL Draft: 37029

**Web page:** https://jdellborg.github.io/Fantasy-Football/ (latest week), with
past weeks at `/gw/<number>.html`.

**What's in each update:** a news-style headline picked from the biggest story
of the week, a one-paragraph summary, the week in numbers, the classic table
(top five and bottom two), results from all the leagues, title odds, Manager of
the Month, "What if?" (everyone's original team, untouched), "Behind the
numbers" stats, and up to five short notes. Past gameweek data used by "What
if?" is saved in `state/cache/` so each run fetches less.

**When it posts:** the workflow checks every hour. It posts once per gameweek, at the
first check after FPL has officially finished and checked the gameweek (this can
be up to a day after the last match, as FPL keeps adjusting points until then)
**and** our league tables show the final points. GitHub's own hourly schedule
often runs only every 6-12 hours, so an outside scheduler (cron-job.org, see
"Reliable hourly checks" below) also starts the workflow every hour with
mode = `auto`. Both kinds of check can run; a gameweek is still only posted once.
If a post is late, run the workflow by hand with mode = `post`.

---

## One-time setup (about 10 minutes)

### Step 1: Create the Teams Workflow (this gets you a secret web link)
1. In Teams, open your FPL group chat.
2. Click the **…** (more options) at the top of the chat and choose **Workflows**.
3. Search for **"Send webhook alerts to a chat"** (it may be called
   *"Post to a chat when a webhook request is received"*) and select it.
4. Give it a name such as `FPL Weekly`, then click **Next**.
5. Check that the chat selected is your FPL chat, then click **Add workflow**.
6. Teams shows you a long web link. **Copy it** and keep it private: anyone
   with this link can post into your chat.

### Step 2: Give the link to GitHub as a secret
1. Open this repository on GitHub: <https://github.com/jdellborg/fantasy-football>
2. Click **Settings**, then in the left menu **Secrets and variables** and then **Actions**.
3. Click **New repository secret**.
4. Name: `TEAMS_WEBHOOK_URL`. Secret: paste the link from Step 1. Click **Add secret**.

### Step 3: Preview it (nothing gets posted)
1. In the repository, click the **Actions** tab. If GitHub asks, click to enable workflows.
   (If it says "No workflows found", go to **Settings → Actions → General**, choose
   **Allow all actions and reusable workflows**, click **Save**, and ask Claude to re-push.)
2. Click **FPL weekly update** on the left, then **Run workflow**.
3. Leave **mode** on `preview` and click the green **Run workflow** button.
4. Wait about 1 minute, then click the run. Scroll down to see the full update
   as it would appear. (The *fpl-update* download at the bottom contains the
   raw files.)

### Step 4: Switch on the web page (one time)
1. **Make the repository public:** Settings → General → scroll to *Danger Zone* →
   **Change visibility** → **Public**.
2. **Turn on GitHub Pages:** Settings → **Pages** → under *Build and deployment*,
   set **Source** to **GitHub Actions**.

### Step 5: Send the first one
Run the workflow again, this time choosing **mode = `post`**. (Choose `page` to
update the web page without posting to Teams.) It should appear in
your Teams chat within seconds. After that, it posts automatically every gameweek.

---

## Previewing

- **The Teams card:** every run's summary page (Actions → click the run) starts
  with a "Teams card preview". For the real thing, set up a test chat (below)
  and run with **mode = `test`**.
- **Test chat:** in Teams, start a chat with just yourself (or a group with one
  colleague), add the same "Send webhook alerts to a chat" workflow there, and save its
  link as a GitHub secret called `TEAMS_TEST_WEBHOOK_URL`.
- **The web page:** run with **mode = `page`**, then open the site link above.

## Customising

- **Colour:** change `"accent_color"` in `config.json` (e.g. your exact brand
  orange as a hex code like `#ff6b1a`). The crest follows the same colour.
- **Logo:** upload your own `logo.svg` or `logo.png` into the `site/` folder and
  it replaces the crest in the page header.

- **Names / nicknames:** in `config.json`, map the name shown (or a full name, or an
  FPL team ID) to the name you want, e.g. `"nicknames": { "Jie": "Jie Sheng" }`.
- **Length:** the numbers at the top of `fpl_weekly/stats.py` control how many
  table rows (`CLASSIC_TOP`, `CLASSIC_BOTTOM`) and notes (`MAX_NOTES`) are shown.
- **Fonts:** the web page uses Montserrat. Teams cards always use the Teams font.
- **Re-send an older gameweek:** run the workflow manually and type a gameweek number.

## Troubleshooting

- **Nothing posted this week:** the gameweek may not be finished yet (the FPL
  site confirms points the morning after the last match). Check the Actions
  tab for a red ❌ and open it to see why.
- **The Teams link stopped working:** recreate the workflow (Step 1) and update
  the secret (Step 2).
- GitHub pauses scheduled jobs in repositories with no activity for 60 days.
  Each weekly post records the gameweek it sent, which counts as activity, so
  this shouldn't happen during the season.

## Reliable hourly checks (cron-job.org)
GitHub delays scheduled runs, so a free cron-job.org job starts the workflow every hour.
1. On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained
   tokens → Generate new token**. Repository access: only this repository.
   Permissions: **Actions: Read and write** (nothing else). Pick the longest expiry
   you're comfortable with and note the date: the checks stop when it expires.
2. On cron-job.org (free account): **Create cronjob**.
   - URL: `https://api.github.com/repos/jdellborg/Fantasy-Football/actions/workflows/weekly-update.yml/dispatches`
   - Schedule: every hour (e.g. minute 47).
   - Advanced → Request method: **POST**. Headers:
     `Authorization: Bearer <your token>`, `Accept: application/vnd.github+json`,
     `Content-Type: application/json`, `User-Agent: fpl-weekly-cron`.
   - Request body: `{"ref":"claude/fantasy-football-teams-update-dntqx8","inputs":{"mode":"auto"}}`
3. Use **Test run**: it should return HTTP 204, and a new "FPL weekly update" run appears in
   the Actions tab saying "No new finished gameweek" (or posting a new one).

## For the technically curious
Python 3, standard library only, using the public FPL API. Run the tests with
`python -m unittest discover tests` (they use made-up data). Run it locally with
`python -m fpl_weekly` to preview, or add `--post` with `TEAMS_WEBHOOK_URL` set.
