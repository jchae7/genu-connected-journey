# GenU connected journey

The four BBS × GenU prototypes as one journey for one fictional young person, Halima. Each phase hands her one named
item, records it on her YoID (mocked), and links on to the next phase. Phase 4 closes the loop on the Phase 1 listing.

| Phase | Prototype | Folder | Hands on | Owner (upstream repository) |
| --- | --- | --- | --- | --- |
| 1 | **Ziqi**: verified opportunities within Yoma | `ziqi/` (submodule) | Saved Opportunity | Jongmin ([jchae7/ziqi-yoma](https://github.com/jchae7/ziqi-yoma), branch `feature/course-quality-judger`) |
| 2 | **PathFinder**: a plan across Yoma, Passport to Earning and WhatsApp/SMS | `pathfinder/` | Learning Plan | Anagha ([anaghataneja-stack/pathfinder-prototype](https://github.com/anaghataneja-stack/pathfinder-prototype)) |
| 3 | **SkillLens**: a 10-minute practical challenge after a P2E course | `skilllens/` | Skill Credential | Charisse ([wongkycharisse/skilllens](https://github.com/wongkycharisse/skilllens)) |
| 4 | **YoCV**: a verified CV, the QR check, and the application | `yocv/` | Job Application | greenglow7 ([greenglow7/yocv-prototype](https://github.com/greenglow7/yocv-prototype)) |

**Everything is fictional sample data:** Halima, the solar job, the courses and the credential all come from the team's
shared mock data v1.1. Every screen says "mock-up" or "sample data".

## What is in this repository

- **`pathfinder/`, `skilllens/`, `yocv/`:** each prototype with its full history, merged with `git subtree`, at the
  `connected-journey` branch. That branch is each owner's code plus the connected-journey changes. Those changes are
  offered back to each owner as a pull request; the owners' repositories are not changed by this one.
- **`ziqi/`:** a submodule pointing to the Yoma fork. Ziqi is a feature of the whole Yoma platform (.NET API plus
  website), so it is linked, not copied.
- **`journey.sh`:** starts PathFinder, SkillLens and YoCV.
- **The contract every app implements** (links, handoff card, YoID thread):
  `ziqi/docs/work/active/course-quality-judger/journey-contract.md`.

## Run the demo (one laptop; offline once installed)

You need Docker Desktop with about 8 GB of memory, Node 24, and git.

1. Clone this repository with Ziqi:

   ```bash
   git clone --recurse-submodules https://github.com/jchae7/genu-connected-journey.git
   ```

2. Go into the folder:

   ```bash
   cd genu-connected-journey
   ```

3. Start Ziqi (Phase 1) with the journey data and Halima's sign-in. It takes about 8 minutes the first time:

   ```bash
   ziqi/scripts/course-quality-demo/start.sh --journey
   ```

4. Start PathFinder (port 4173), SkillLens (3001) and YoCV (4174). The first run installs SkillLens's packages:

   ```bash
   ./journey.sh
   ```

5. Open the solar job on Ziqi and sign in as Halima, `halima.yusuf@example.org` / `P@ssword12` (local only):
   http://localhost:3000/opportunities/c0a7e000-0000-4000-8000-000000000301

Stop the three apps with `./journey.sh stop`. To rerun the journey from the start, use `./journey.sh reset`, which
un-saves the solar job. Stop Ziqi with `ziqi/scripts/course-quality-demo/stop.sh`.

## The click path

1. **Ziqi:**
   - Optional: My Yoma shows Halima's route on Yoma.
   - The solar job shows "Checked by Ziqi: Verified · Grade A". **Save** it.
   - The card "Handing on to PathFinder · Phase 2 / Saved Opportunity" appears.
2. **Continue to PathFinder:**
   - the plan across P2E, Yoma and a WhatsApp/SMS check-in, with the scam job held back;
   - "Handing on to SkillLens · Phase 3 / Learning Plan".
3. **Continue to SkillLens:**
   - the solar challenge, passed on the second attempt;
   - **Save to my profile**, then **Add Skill Credential to my YoID**.
4. **Continue to YoCV:**
   - the CV with the verified credential "from SkillLens", the QR, **Apply**.
5. **Back to the listing:**
   - Ziqi shows "Job Application received", with all four YoID steps recorded.

All in one browser tab. A strip on every screen shows the YoID thread: Saved Opportunity → Learning Plan → Skill
Credential → Job Application.

Presenter notes:

- **My Yoma** asks 4 quick questions on Halima's first visit; pick "Sales & customer service".
- **SkillLens:** switch to Computer view if it opens in Phone view.
- **YoCV:** check that the role is "Solar installation assistant".

## Status

- **Built and tested end to end on 28 November 2026**, in a Linux sandbox: one browser tab, signed in as Halima, 62 of
  62 checks passed, no new tabs and no page errors.
- **Not yet rehearsed on a Mac.**
- **Each owner still has to accept the connected-journey changes** in their own repository.

**One demo-only setting:** `start.sh --journey` makes Ziqi's job verdicts public, so the job listing can show
"Verified · Grade A". Yoma's defaults keep that off.

## Credits

PathFinder by Anagha, SkillLens by Charisse, YoCV by the greenglow7 team, Ziqi by Jongmin: a BBS pro bono project for
Yoma and GenU. The history of each folder keeps every author's commits.
