# This is a placeholder. These features are not part of XBVR yet. JAV scrapers (R18.dev)

XBVR can now scrape Japanese VR (JAVR) studios the same way it scrapes e.g. SLR or POVR studios: turn a studio on, run it, and every VR scene that studio has released shows up, then new ones as they come out. The data comes from [R18.dev](https://r18.dev), which mirrors FANZA (DMM).

**Where:** Options -> Scene data -> **Scrapers (JAV)**

<img width="837" height="516" alt="Screenshot of JAV Scraper Tab" src="https://github.com/user-attachments/assets/da8a7646-86b3-4666-affd-aa426fbe6f67" />

The old JAVR scraper that scraped individual scenes by ID is still present and has been moved to this tab. You can continue to use it like you did before, if you like, with effectively no difference, unless you previously preferred to use R18.dev as your source.

The updates that built the "new" scraper made some QoL improvements to the R18.dev "single scene" scraper.

---

1. Turn on the studios you watch.
2. Run them. The first run is slow on purpose (see [How long does it take](#how-long-does-it-take)).
3. Leave **Limit Scraping** on afterwards. Later runs only check for new releases.

Don't want to pick studios? Use a **quality mode** instead (explained below).

---

## Studio scrapers

Every row is one "studio" in XBVR, all are off until you turn them on. The **Site** column shows the "prefixes" you can expect that studio to pull in. You can hover over some elements in XBVR's UI for tooltips.

There is no "Subscribed" option displayed for any of these. Official/PPV subscriptions to any of these studios on paysites are on a one-year rolling release delay.

| Studio | "Site" in XBVR |
|---|---|
| KMPVR | VRKM |
| KMPVR-Color- | SAVR |
| KMPVR-bibi- | BIBIVR |
| P-BOX VR | PXVR (PXVRG/PXVRW) |
| Alice JAPAN VR | AJVR |
| TMA VR | TMAVR |
| S1 VR | SIVR |
| MOODYZ VR | MDVR |
| Idea Pocket VR | IPVR |
| CRYSTAL VR | CRVR |
| MadonnaVR | JUVR |
| kawaii* VR | KAVR |
| WAAP VR | WPVR (+DTVR +FRNVR) |
| Koala VR | KIWVR (+KIOVR) |
| VR PARADISE | VRPRD (+PRDKOVR) |
| Cute Meat Paradise VR | NKKVR (+NKWMR) |
| Natural High VR | NHVR |
| unfinished VR | URVRSP |
| AQUA | AQU++ |
| Attackers VR | ATVR |
| E-BODY VR | EBVR |
| kira☆kira-VR | KIVR |
| Fitch肉感VR | FCVR |
| DOC ERO VR | DEVR |
| Chijo Heaven VR | CJVR |
| GME 3D Mature | DPVR |
| Mr.michiru VR | MTVR |
| Das ! VR | DSVR |
| SabotenVR | SBGVR |
| Cosmo Planets VR | COSVR |
| FALENO VR | FAVR |
| HunterVR (the whole HHH group) | HUNVR (+OYCVR, more) |
| MAX-A VR | MAXVR |
| PREMIUM VR | PRVR |
| Hon Naka VR | HNVR |
| SOD VR | 3DSVR |

Studio not listed? See [Custom JAV scrapers](#custom-jav-scrapers).

## Quality modes: 8KVR and 4K60+

Instead of picking studios, scrape *everything* above a quality bar, any studio:

- **8KVR**: R18.dev's 8KVR category. About 5,000 scenes.
- **4K60+**: R18.dev's High-Quality VR category (4K60 and up). About 17,000 scenes. First run takes 9+ hours.

They're in the fold-out above the studio table. Only one thing can be on at a time:

- Turning a quality mode on turns every studio scraper (and the other quality mode) off, and remembers which studios you had on.
  - You cannot enable HQVR and 8KVR at the same time; scraping HQVR already brings in every 8KVR scene.
- Turning a studio on while a quality mode is on turns the quality mode off.
- Turning a quality mode off turns your remembered studios back on.

Switching never moves scenes around: a scene stays with whichever "scraper" got it first.

**Old library heads-up:** the modes only cover what R18.dev tags as 8K / High-Quality VR, which is nearly everything since 2020 and very little before. Old studios (TEPPAN VR, V:one, some others...) aren't in either mode, any releases from other studios that were not 4K60+ will not be scraped either. Use a default studio or a custom scraper for those.

## Japanese Mode

Want actress names and scene titles in Japanese? Open the **Japanese mode** fold-out (above Quality modes) and flip the switch.

<img width="700" height="260" alt="日本語難しい。" src="https://github.com/user-attachments/assets/64952b60-b2d0-4c9d-a0fa-889916fea935" />

- **Actresses** come in exactly as FANZA lists them: `美咲かんな`, `あかね麗（二階堂麗）`. None of XBVR's romaji name fixes apply.
- **Titles** are the DVD ID followed by the Japanese title: `VRKM-139 【VR】天井特化アングルVR ～隣のお姉さんの誘惑セックス～ 美咲かんな`. JAV titles are LONG.
- **The English title** goes in the scene's description instead.
- **Tags** stay English.
- Old R18.com-era scenes that have no Japanese title keep the English one.

It only applies to scenes as they're scraped or rescraped. To switch scenes you already have, use **Force update scenes** on each studio. Your old Romaji actors stay in the Actors list until you merge or delete them, and switching back does the same thing in reverse.

Scenes that came in through the manual import box only change when you re-import them through the box.

<img width="686" height="441" alt="日本語難しい。" src="https://github.com/user-attachments/assets/8782c986-296c-4155-9bcf-0faf2b85023a" />

This may break DeoVR or HereSphere when you try to feed it a 500 character light novel excerpt in Japanese masquerading as a scene title. You have been warned. 日本語難しい。

---

## How long does it take

One new scene costs about 2 seconds (R18.dev request + one image check). That's deliberate. R18.dev is one person's site, and XBVR backs off on its own if R18.dev says slow down (HTTP 429).

- A big studio (KMPVR, SOD) has thousands of scenes: a first run is an hour or more.
- After a clean full run, **Auto Limit Scraping** (checkbox at the top of Scrapers (JAV)) turns Limit Scraping on for that studio.
- With Limit Scraping on, if a studio's total scene count on R18.dev hasn't changed, XBVR reads page 1 only.
- A dead/defunct studio costs one request per run, but for most dead studios, you can scrape once and leave them disabled.
- Turned Limit Scraping on before a studio's first run? Then that run only got its newest scenes, same as any other XBVR scraper. Untick it and run once to get the back catalog.

If a run gets interrupted (XBVR restarted, PC asleep), just run it again. Scenes already saved aren't fetched again.

---

## What gets skipped (and why your scene is "missing")

Studio and quality mode runs both skip:

| Skipped | Why |
|---|---|
| **Compilations / best-ofs / lucky bags** | They're re-cuts of scenes you already have, there are thousands, and they bury the real releases. Caught by category, series, DVD prefix, a short list of known ones, and "42 or more actresses credited". Not every compilation gets caught. Nothing real should be dropped. |
| **Preorders** | R18.dev lists scenes weeks before release, often with a NOW PRINTING cover. They're held back until the real cover exists, then picked up on a later run. |
| **DVD / Blu-ray / rental** | Physical releases of scenes the digital listing already has. |
| **Non-VR** | Some studios mix VR and flat releases under one label. |
| **Western studios re-sold on FANZA** | SLR Originals, VirtualRealPorn and friends. XBVR scrapes those from the source already. |

Skipped scenes are remembered, so they aren't fetched again on the next run.

**Want one of them anyway?** Scrape it as a single scene (next section). Single scenes are never filtered.

---

## Single scenes

- Options -> Scene data -> **Create/Import scene**, just like other scrapers
    - Paste an `r18.dev` or `dmm.co.jp` scene URL. The scene goes to whichever JAV scraper covers its studio (enabled ones first), or to **Other Studios (R18.dev)** if none does.
- The **Manual: Import Japanese Adult VR (JAVR) Scene** box at the top of Scrapers (JAV) still takes comma separated content IDs, like it always did. For scenes that came in through that box, rescraping them there updates the same scene and keeps your edits. **Don't use it on scenes a new JAV studio scraper added (see below)**.

---

## Scene IDs, titles, and your existing library

**Your existing scene IDs never change.** No migration rewrites anything.

For a scene XBVR doesn't have yet:

- **Scene ID:** the DVD ID `VRKM-139` if R18.dev has one (scenes that were on R18.com before it closed in 2022) otherwise the FANZA content ID `hnvr00180`.
- **Title:** a DVD ID built from the content ID, then the English title. `84vrkm00139` -> `VRKM-139 ...`. If R18.dev's English title is a machine translation, the title is just the DVD ID and the translation goes in the synopsis.
- **Site:** the DVD prefix (`VRKM`, `HNVR`, `3DSVR`).
- Re-issues (`hnvr00144re01`) count as the original scene.

For a scene you already have: XBVR finds it by DMM contentID (from a dmm.co.jp URL or cover) or by scene ID, and updates that scene under its existing scene ID.

Before these new JAV scrapers, every JAV scene came in through the manual import box (**Manual: Import Japanese Adult VR (JAVR) Scene**): pick a source (R18.dev, JavLibrary, JavDatabase), paste IDs, and XBVR creates the scene, or overwrites whatever scene already has that ID. Those scenes don't belong to any scraper. The new JAV scrapers only protect one direction: they never overwrite or take over a scene that came from somewhere else (old R18.com scrapes, the import box, JavDatabase, ...). The other direction works the way it always did. Importing an ID through the manual box still forcibly overwrites the scene with that ID, even one a JAV scraper added, and that scene stops belonging to its scraper. It drops out of the studio's scene count, "Delete scraped scenes" and "Force update scenes", and the studio scraper leaves it alone from then on, like any scene that isn't its own. Your edits survive, because they're reapplied after the import.

To refresh a scene a JAV studio scraper added, use "Force update scenes" on its studio, or scrape it by URL (Create/Import scene). The re-scrape button on the scene itself only catches it if the scene is recent, or Limit Scraping is off for that studio. **Never use the old JAVR import box for these**.

Already split a release into parts? See [Splitting a scene into parts](#splitting-a-scene-into-parts).

---

## Who "owns" a scene

Each scene belongs to one scraper. That's what the scene counts, **Delete scraped scenes** and **Force update scenes** go by.

- The first "new" JAV scraper that adds a scene owns it. If two of your scrapers both list a scene (a studio and a quality mode, say), the second one leaves it alone.
- A scene whose scraper no longer exists (you deleted a custom one) gets taken over by the next scraper that lists it. Nothing is downloaded again.

---

## Custom JAV scrapers

For studios XBVR doesn't include.

**Where:** Options -> Interfaces -> Advanced -> **Create Custom Site (JAV)**

<img width="838" height="442" alt="Screenshot 2026-10-11 202519" src="https://github.com/user-attachments/assets/0f969164-ca90-4fc8-9d42-ae64f90f9119" />

With the link box empty, the tab shows **suggestions**: studios deliberately not included as scrapers for one reason or another. No new output in years, niche content, relatively new studios, or just plain VR. Those are ready to use with one click. They also serve as examples on how to create custom JAV scrapers.

1. On R18.dev, open the studio or label you want (from a scene page, click the studio or label) and copy the link. It looks like this `https://r18.dev/videos/vod/movies/list/?id=25913&type=label`.
2. Paste it. You will get a preview: how many estimated scenes, the site prefix(es), a best guess at the newest title, excluding compilations. You can hover the "jacket" style thumbnail for the full cover.
3. Name it and save.
4. **Restart XBVR.** It shows up on Scrapers (JAV), off, like any other scraper.

<img width="836" height="519" alt="Screenshot 2026-10-11 202438" src="https://github.com/user-attachments/assets/7d01965c-55ec-4721-ab3a-e8093773be8f" />

### Should I use a label or studio link?
_Usually_ the label. Many "makers"/studios put out thousands of flat releases with only a few VR sub-labels; the label list is just the VR. Use the studio link if it's all only VR. It's impossible to account for every scenario, which is why you have the flexibility.

### `XBVR already ships XYZ` when saving a custom JAV scraper
This means an included scraper already covers everything the custom scraper you're trying to create would. Turn that on instead.

### My custom scraper disappeared after an update
XBVR started including that as a default scraper. Your custom one was removed, and its "on / limit scraping" settings were copied to the new built-in option. Its scenes move to the built-in scraper automatically on its next run. The log says which.

---

## Splitting a scene into parts

Most JAV VR releases come as several files or parts. XBVR can turn one scene into one scene per file or part, so each part gets its own title, length, favorite, rating, and so on. This also effectively allows you to use separate .hsp settings and cuepoints for each part. Previously this was only possible by merging the video files.

**Where:** open a JAV scene, then the green **Split** button in the button row ("Split scene into parts"). It only shows on JAV scenes from R18.dev (the studio scrapers, the quality modes, the `Scrape a scene` import box, and the old ID based one), **never** on anything else by design. I am not responsible for the consequences of making a custom scene, pasting an `r18.dev` or `dmm.co.jp` URL into it, and then attempting to split it. Nor am I sure why you'd ever need to.

<img width="445" height="70" alt="splitbutton" src="https://github.com/user-attachments/assets/5d9f6350-358f-4d02-8a89-5ef2cf611c75" />

1. Pick how many parts. The scene's files are already sorted into them in order (Pt2 would come before Pt10, Part A before Part B, etc.). Supplementary `.hsp`, `.srt`, `.funscript` and `.cmscript` files automatically follow a video with the same filename. "Stray" supplementary matched files are guessed at, but should be assigned manually.
2. Fix anything that's wrong. Every filename needs a part or "none". Missing a part XBVR doesn't know about yet? **Add a filename**
3. On each part's card: title (starts as the original, editable), duration (calculated using assigned video files, editable), favorite / watched / hidden / rating (copied from the the original scene, except hidden, can all individually be changed).
4. Choose what happens to the original scene:
   - **Hide it**: the original stays, hidden, with any "none" or unassigned files. This allows you to undo the split later.
   - **Delete it**: like the regular "Delete Scene" button. **This makes your split permanent.**
5. Split.

<img width="840" height="515" alt="censored" src="https://github.com/user-attachments/assets/27d28422-8deb-456f-b697-9051d6fd9349" />

You get `VRKM-139_split1`, `VRKM-139_split2`, ... with an extra `split javr` tag. Edits you'd made to the original are copied to every new individual scene; after that, each part's edits are their own.

**It stays split.** Rescans keep every file on its part, and rescraping a part keeps its title, minutes, files and order.

**Order:** the parts get the original's release date, plus a few seconds, so that "newest-first" lists (XBVR's default sort order, HereSphere's Recent) show part 1, 2, 3, etc. and finally the original, if unhidden.

**Not copied to the parts:** cuepoints (they're on the original's timeline), watch history, StashDB links.

**Undo:** while the original is hidden, the original and every part show a yellow **Merge** button instead. Merge associates files back to the original scene, unhides it again, and deletes the "split" scenes, along with any edits made to them.

**No Split button?** It's not an R18.dev JAV scene, it's already a part (parts cannot be split again), it's already split (Merge shows instead), or the original was deleted (permanent).

---

## Actress names

R18.dev sometimes romanizes names it never had an "official" English spelling for as one word, family name first: `Aisemina` instead of `Mina Aise`. XBVR fixes that when it can tell from R18.dev's actress image filename, and keeps a short list of hand-written fixes. Names R18.com spelled officially are left alone.

Some names will still come through wrong. Fix them in the scene editor, and report them so they go on the list. A corrected name shows up the next time the scene is rescraped.

---

## FAQ

### A scene I know exists didn't come in.
Check, in order:
1. is it a preorder (released yet?)
2. a compilation?
3. a DVD/rental listing?
4. is it under a label the studio preset doesn't cover?

Scrape it as a single scene if you want it anyway.

### The log says "R18.dev rate limit (HTTP 429), waiting ...".
Normal. XBVR waits and slows down for the rest of the run. After 3 tries in a row it stops the run; run it again later.

### Can I scrape faster?
No, on purpose.

### A title is just `ABCD-123` with no words.
R18.dev's English title for it is a machine translation. It's in the synopsis instead. JAV titles are essays.

### Tags look censored (`D***k Girl`).
R18.dev censors some words in tag names. XBVR replaces the ones it knows; tell us about others.