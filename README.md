<p align="center">
  <img src="docs/board.png" alt="The board: roles ranked by fit, with Ready to apply, Write yourself and Skip tabs" width="100%">
</p>

<h1 align="center">Job search</h1>

<p align="center">
  A private job board for one person.<br>
  It finds roles every hour, writes the brief and the cover letter in your voice,<br>
  fills the application form, and tells you on whichever screen you are looking at.
</p>

<p align="center">
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="AGENT.md">AGENT.md</a>
</p>

<br>

## What you get

Every hour, a script pulls fresh roles from LinkedIn, the Hacker News hiring thread, Remotive, We Work Remotely, Working Nomads, Jobgether, Jobicy, Arbeitnow, Himalayas, Landing.jobs and the hiring pages of companies you name. It scores each one on the title, the level, where it is and whether you could take it. Only roles you could take get in, at most 30 new ones a scan. The good ones go to Claude, which writes a brief and a letter. You read, you decide, you send.

<br>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/drawer.png" alt="A role opened: the brief, the fit, the gaps, and the drafted letter" width="100%">
      <p><strong>Every role gets a brief.</strong> What the company does, what they want, what on your CV matches, what is missing, and a verdict: send as is, write it yourself, or skip. Then the letter, drafted in your voice, ready to edit or send.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/focus.png" alt="Focus mode: one role at a time, best fit first" width="100%">
      <p><strong>Focus mode.</strong> One role at a time, best fit first. Skip, Later or Apply. Apply copies the letter and opens the posting. When you come back it asks whether you did, and marks it.</p>
    </td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="docs/phone.png" alt="The board on a phone" width="100%">
    </td>
    <td width="67%" valign="top">
      <p><strong>It knows where you are.</strong> At the Mac, with the screen unlocked and not on a call, new roles appear as a small notice in Chrome. Anywhere else, your phone gets a ping through ntfy: title, company, fit, one line of why. Nothing more leaves the machine.</p>
      <p><strong>Forms filled, never sent.</strong> On any application page, one shortcut reads the form, asks the board for answers from your CV and profile, and types them in. Facts are copied, short answers are written in your voice, anything it cannot answer truthfully is left for you with a note. It never clicks submit.</p>
      <p><strong>Send from the board.</strong> When a posting gives an email address, the letter goes from your own address with your CV attached, after one confirm. Once per role, ever.</p>
    </td>
  </tr>
</table>

<br>

## The letters

They sound like you or they are useless, so the model gets three files and nothing else:

| File | What it is for |
|---|---|
| `data/cv.txt` | The only facts a letter may use. Nothing gets invented. |
| `data/profile.json` | Where you live, your timezone, whether you need a visa, what you want. |
| `data/voice.md` | Three to six lines of work worth telling, and one letter you would actually send. |

Every draft is checked for words that read as AI, retried once if it slips, and stripped of dashes. A role is "Ready to apply" only when the fit is 75 or more. That bar is in code, not in the prompt.

<br>

## Setup

There is nothing to sign up for. You run your own copy on your own Mac, and the board opens at http://localhost:4750 with no password. If you ever see a sign-in page, you're on some other address. Go to localhost.

You need:

- A Mac that stays on.
- Node 22.6 or newer (`node -v`; get it at [nodejs.org](https://nodejs.org)).
- Chrome, and the free [ntfy](https://ntfy.sh) app on your phone.
- Something to write the drafts: an Anthropic API key (about 6 cents a role), or Claude Code or Codex logged in on the Mac (runs on your plan, 3 briefs a scan instead of 8).

### The easy way

```
git clone https://github.com/codiejay/jobsearch.git
cd jobsearch
```

Open that folder in Claude Code, Codex or Cursor and say:

> Read AGENT.md and set this up with me.

It asks for your details, runs the commands and stops when it needs something only you have. About half an hour.

### By hand

Run these from the `jobsearch` folder, in order:

```
npm install
node bin/jobsearch.mjs init        # asks your details, writes data/
```

Paste your CV as plain text into `data/cv.txt`, fill in `data/voice.md`, and put your CV PDF at `data/cv.pdf`. If you use an API key, add it to `.env.local`. Then:

```
node bin/jobsearch.mjs doctor      # lists what is still missing
node bin/jobsearch.mjs scan --hours 24 --no-draft
node bin/jobsearch.mjs dev         # the board, at http://localhost:4750. Keep it open.
node bin/jobsearch.mjs scan        # in a second terminal: briefs and letters
node bin/jobsearch.mjs schedule install   # scan every hour
```

Then load `extension/` in Chrome (chrome://extensions, Developer mode, Load unpacked) and run `node bin/jobsearch.mjs ping --test` for the phone.

When the tool prints `jobsearch <something>`, run it as `node bin/jobsearch.mjs <something>`.

Want the full board on your phone too? That's optional and needs Vercel and a free database. See "Hosting the board" in [AGENT.md](AGENT.md). It's the only part with a password, and you pick it.

<br>

## How it works

```
bin/jobsearch.mjs      the command: init, doctor, dev, scan, ping, schedule, sync, extension
jobsearch.config.mjs   the rules: queries, places, regions, thresholds
scripts/scan.mjs       the hourly scan
scripts/score.mjs      the rule score, and the title regexes
scripts/ping.mjs       phone pings through ntfy
lib/                   store, brief, claude, auth, mail, desk, linkedin
pages/, components/    the board (Next.js)
extension/             the Chrome extension
data/                  your files, never committed
```

The defaults are for a frontend or product engineer who lives outside the EU and can move to Portugal. Change `jobsearch.config.mjs` for your places and titles, and the regexes at the top of `scripts/score.mjs` for your kind of job.

<br>

## Privacy

Everything runs on your machine. The CV and letters go to the model that writes the brief (Anthropic, or OpenAI if you use Codex), and nowhere else. A phone ping carries the title, company, location and fit only. The board answers only on localhost unless you set a password. If you host it and run `node bin/jobsearch.mjs sync`, your CV, profile and voice are copied to your own Redis or Firestore so the hosted board can draft too.
