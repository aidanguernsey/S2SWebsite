# Transferring the site to s2s@miamioh.edu

Everything the site runs on is currently tied to Aidan Guernsey's personal accounts. This guide moves all of it to the group account **s2s@miamioh.edu**, so the site survives officer handoffs.

Work through the sections **in order**: Vercel depends on GitHub, and the Google scripts depend on GitHub, Sanity and Vercel. Aidan should keep his access until the final checks pass.

## What's on which account today

| Service | What it does | Current owner |
| --- | --- | --- |
| GitHub repo `aidanguernsey/S2SWebsite` | The code; every push to `main` redeploys the site | Aidan's GitHub user (`aidanguernsey`) |
| GitHub token "S2S member sync" | Lets the member sync script commit `content/members.json` | Aidan's GitHub user |
| Vercel project `s2swebsite` | Hosts `s2swebsite.vercel.app`; holds all environment variables | Aidan's personal Hobby (free) team, aidan.guernsey@gmail.com |
| Sanity project `mydm47og` | Content editor at `/studio` | Unknown: no Sanity email in Aidan's Gmail. Check **Members** at sanity.io/manage |
| Resend | Emails gig requests | aidan.guernsey@gmail.com |
| Gig request recipient (`GIG_REQUEST_TO`) | Where gig request emails land | aidan.guernsey@gmail.com |
| Google Form "S2S Bio Collection", its responses Sheet, and the "(File responses)" Drive folder | Member bio collection | aidan.guernsey@gmail.com |
| `scripts/member-sync.gs` (Apps Script in the responses Sheet) | Daily import of bios into Sanity and GitHub | Runs as aidan.guernsey@gmail.com; `NOTIFY_EMAIL` is his Gmail |
| Google Sheet "S2S Gig Requests" and `scripts/gig-sheet.gs` | Logs every gig request | aidan.guernsey@gmail.com; web app runs as him |
| Fourthwall | Merch store and checkout | Unknown or not set up yet |

## 0. Before you start

- **Make sure s2s@miamioh.edu is a real account someone can sign in to**, not just a mailing list. Every service below needs a login. Store its password where at least two officers can reach it, for example a shared password manager.
- **Ask Miami IT (or check from the s2s account) whether the university Google account can:**
  - run Apps Scripts that call outside services (Sanity and GitHub)
  - deploy an Apps Script web app with access set to **Anyone** (needed for the gig request sheet)
  - accept Google Form file uploads from people outside Miami (alumni with personal Gmail accounts need this to submit headshots)

  If IT blocks any of these, put only that piece (section 6 or 7) on **s2sacappella@gmail.com** instead. Everything else can still use the Miami account.
- **Google can't transfer file ownership** from a gmail.com account to a miamioh.edu account. So sections 6 and 7 rebuild the Form and Sheets as copies under the new account. The bio form will get a **new link** that needs to be re-sent to members.

## 1. GitHub (the code)

1. Create a GitHub account with s2s@miamioh.edu.
2. Signed in as that account, create a free **organization**, for example `soul2soul-acappella`. Add Aidan and at least one other officer as owners.
3. Signed in as Aidan, open the repo's **Settings → Danger Zone → Transfer ownership** and transfer it to the organization. The old URL redirects to the new one.
4. Everyone with a copy of the code on their computer updates the remote:

   ```bash
   git remote set-url origin https://github.com/<org>/S2SWebsite.git
   ```

## 2. Vercel (hosting)

A personal Hobby project can't be handed to another free account, so the project is set up again under the new account.

1. **Save every environment variable first.** Copy them from the old project (Settings → Environment Variables), or run `vercel env pull` while linked to it:

   - `NEXT_PUBLIC_SANITY_PROJECT_ID`
   - `NEXT_PUBLIC_SANITY_DATASET`
   - `SANITY_REVALIDATE_SECRET`
   - `RESEND_API_KEY` (gets replaced in section 4)
   - `GIG_REQUEST_TO` (gets replaced in section 4)
   - `GIG_REQUEST_FROM`
   - `GIG_SHEET_URL` (gets replaced in section 7)
   - `FOURTHWALL_STOREFRONT_TOKEN` (gets replaced in section 5)
   - `FOURTHWALL_SHOP_DOMAIN`

2. Create a Vercel account by signing in with the **new GitHub account**, and give Vercel access to the organization when asked.
3. To keep the address `s2swebsite.vercel.app`, delete the old project from Aidan's account, then **right away** import the repo in the new account with the **same project name** (`s2swebsite`). The site is down for a few minutes in between.
4. Add the environment variables back, then redeploy.
5. Check the site loads and `/studio` signs in.

Visitor stats from Vercel Analytics stay with the old project and don't move.

## 3. Sanity (content editor)

1. At sanity.io/manage, open project `mydm47og` → **Members** and invite s2s@miamioh.edu as **Administrator**. Accept the invite from that inbox.
2. Check **API → CORS origins** and **API → Webhooks** still point to `https://s2swebsite.vercel.app`. If you kept the same address in section 2, nothing changes.
3. Under **API → Tokens**, create a new token with **Editor** permissions named "Member sync". Save it for section 6, then delete any old tokens.
4. Invite current exec as Editors if they aren't already.
5. Remove Aidan last, or drop him to Editor.

## 4. Resend (gig request emails)

1. Sign up for Resend with **s2s@miamioh.edu**. Until you verify a domain, Resend's test sender can only deliver to the address the account was opened with, so the account and the recipient must match.
2. Create an API key.
3. On Vercel, set `RESEND_API_KEY` to the new key and `GIG_REQUEST_TO` to `s2s@miamioh.edu`, then redeploy.
4. Submit a test request at `/book` and confirm it arrives at s2s@miamioh.edu.
5. Delete Aidan's old Resend API key, or his whole Resend account.

## 5. Fourthwall (merch)

**If the store already exists:**

1. In the Fourthwall dashboard's team or member settings, add s2s@miamioh.edu as an admin, then make it the owner.
2. **Check where payouts go.** If they go to a personal bank account, move them to the group's account. Ask Miami's student activities office how student organizations may collect money.
3. Create a new Storefront API token (Settings → For developers). Update `FOURTHWALL_STOREFRONT_TOKEN` on Vercel and redeploy.

**If the store doesn't exist yet:** create it under s2s@miamioh.edu, and follow "Setting up the shop" in the README.

## 6. Bio form and member sync

Because the Form can't change owners across to a Miami account, the s2s account makes its own copy.

**Make the new form and sheet**

1. Aidan shares the Form "S2S Bio Collection" and the Sheet "S2S Bio Collection (Responses)" with s2s@miamioh.edu as **Editor**.
2. Signed in as s2s, open the Form and use **⋮ → Make a copy**. Copies don't include responses.
3. In the copy, check every file upload question (Headshot) and the form settings. Make sure people **outside Miami** can respond if alumni need to submit; see section 0.
4. In the copy, go to **Responses → Link to Sheets → Create a new spreadsheet**.
5. For the records, make a copy of the old responses Sheet as well, and keep it **separate**. Don't paste old responses into the new linked Sheet: the script would import them all again.

**Set up the script in the new Sheet**

1. In the new responses Sheet, open **Extensions → Apps Script** and paste in `scripts/member-sync.gs`, after these values near the top are updated:
   - `GITHUB_REPO`: `"<org>/S2SWebsite"`
   - `NOTIFY_EMAIL`: `"s2s@miamioh.edu"`
   - `SITE_URL`: `"https://s2swebsite.vercel.app"` (it was never filled in, so the Studio links in the daily email have been broken)
2. As the s2s GitHub account, create a [fine-grained token](https://github.com/settings/personal-access-tokens/new):
   - **Resource owner:** the organization
   - **Repository:** S2SWebsite only
   - **Permissions:** Contents set to Read and write

   If the organization requires approval for tokens, approve it under the organization's **Settings → Personal access tokens**.
3. Under **Project Settings → Script Properties**, add `SANITY_TOKEN` (the token from section 3) and `GITHUB_TOKEN`.
4. Choose `setup` in the function menu, click **Run**, and approve the permissions prompt.
5. Submit a test response to the new form, then run `syncMembers`. Confirm the profile appears in the Studio, a commit lands on GitHub, and the email reaches s2s@miamioh.edu. Delete the test member afterwards.

**Shut down the old one**

1. **Aidan deletes his trigger.** Triggers belong to whoever created them, so his keeps running until he removes it. In the old Sheet, open **Extensions → Apps Script → Triggers** (clock icon) and delete the `syncMembers` trigger.
2. Aidan sets the old Form to **not accept responses**, with a message pointing to the new link.
3. Send the new form link to members.
4. Aidan deletes the "S2S member sync" token from his GitHub account (Settings → Developer settings → Personal access tokens).

Existing headshots are already in Sanity. Uploads in the old "(File responses)" folder can be downloaded and re-uploaded to the s2s account's Drive if you want to keep the originals.

## 7. Gig request sheet

1. Signed in as s2s, create a new Google Sheet named "S2S Gig Requests". Optionally copy the old rows in: this script only appends, so that's safe.
2. Open **Extensions → Apps Script**, replace `Code.gs` with `scripts/gig-sheet.gs`, and save.
3. Choose **Deploy → New deployment**, type **Web app**, *Execute as* **Me**, *Who has access* **Anyone**. Deploy and approve the permissions prompt. If "Anyone" isn't offered, the university blocks it, so use s2sacappella@gmail.com for this sheet instead; see section 0.
4. On Vercel, set `GIG_SHEET_URL` to the new URL (it ends in `/exec`), then redeploy.
5. Submit a test request at `/book` and confirm a row appears.
6. In the old sheet, Aidan archives the old deployment under **Deploy → Manage deployments**.

## 8. Final checks and clean-up

- [ ] Publishing in `/studio` updates the live site within seconds
- [ ] A request at `/book` emails s2s@miamioh.edu **and** adds a row to the new gig sheet
- [ ] The next morning's member sync runs and emails s2s@miamioh.edu
- [ ] `/shop` shows products (if Fourthwall is set up)
- [ ] The contact email is set to s2s@miamioh.edu in Sanity **Site settings**
- [ ] Every new token and password is stored where at least two officers can reach it
- [ ] Aidan is removed from, or reduced to a second admin on, the GitHub org, Sanity and Fourthwall
- [ ] Aidan's old Vercel project, Resend key, GitHub token, Apps Script trigger and gig sheet deployment are gone
- [ ] The repo is updated: `scripts/member-sync.gs` has the new values, the contact email is set in `content/site.ts`, and the README links here

## Each year at officer handoff

- Pass on the s2s@miamioh.edu password, and update any recovery phone number or backup email to a current officer.
- In the GitHub org, Sanity and Fourthwall, add the new officers and remove the ones who've left.
- GitHub fine-grained tokens expire. When the member sync email stops arriving or reports a GitHub error, create a new token (section 6) and replace `GITHUB_TOKEN` in Script Properties.
