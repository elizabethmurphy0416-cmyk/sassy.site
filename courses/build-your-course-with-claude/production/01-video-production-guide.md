# Video Production Guide: Build Your Course With Claude

How to turn the 13 scripts in `video-scripts/` into finished videos, with your avatar, a good voice, and your caption style.

> I'm guessing on some exact button names in HeyGen and ElevenLabs. Those apps change their screens often. The steps are right; the labels may differ a little.

## The three kinds of scenes in every script

| Scene type | What viewers see | How you make it |
|---|---|---|
| **AVATAR** | Your avatar talking to camera | HeyGen: paste the **Say** text into one scene |
| **SLIDE** | A branded slide (avatar small in a corner, optional) | Canva slide + HeyGen voiceover of the **Say** text |
| **SCREEN** | A screen recording of Claude, voiceover only | Record the **Do** steps, then lay the HeyGen voice over it |

Each script ends with a **Paste-ready voiceover** section, which is all the spoken lines in order.

## One-time setup (about 1 hour)

### 1. Make your digital twin (HeyGen)
1. In HeyGen, create a new avatar from your own footage (HeyGen calls this a digital twin or instant avatar).
2. Record about 2 minutes of yourself talking naturally, facing the camera. Use good front light, a plain background, and your brand colors on.
3. Record the consent statement HeyGen asks for. They require it before they'll build an avatar of a real person.
4. Wait for processing (often a few hours).

### 2. Pick your voice
| Option | Quality | Notes |
|---|---|---|
| **HeyGen voice clone** (recommended to start) | Good | Built from your twin footage. Everything stays in one tool. |
| **ElevenLabs voice clone** | Best | More natural. Record 1 to 3 minutes of clean audio. Connect it to HeyGen or bring the audio in separately. A paid plan is needed for commercial use. |

Test your voice on the Welcome script first. Listen for how it says **Claude**, **FERPA**, **TILT**, and **Bloom's**. If it says a word wrong, spell it out the way it sounds in HeyGen (for example "Ferpa").

### 3. Set up the brand in HeyGen and Canva
- Colors: Ink `#241019` and Bone `#F4EDE4` for backgrounds, Hot Raspberry `#FF3D7F` for the "WITH CLAUDE" accent on dark slides, and Gold `#D4A537` for the ampersand only.
- Fonts: League Gothic for slide titles, Poppins for everything else.
- Save one intro card and one outro card as templates.

## Making each video (about 45 to 60 minutes each)

1. **Open the script** (for example `video-scripts/m1-v2-watch-me-set-up-a-course-project.md`).
2. **Record the SCREEN scenes first.** Follow the **Do** lines in Claude, using the BCOM 2300 sample course. Use Canva's recorder or any screen recorder. Zoom your browser to 125% so text is readable. Hide bookmarks, other tabs, and anything personal.
3. **Generate the avatar and voice in HeyGen.** Make one HeyGen scene per script scene. AVATAR scenes show your twin. For SCREEN and SLIDE scenes, export voice-only audio, or keep your avatar small in a corner.
4. **Build the SLIDE scenes in Canva**, using the **On screen** notes.
5. **Assemble in Canva:** avatar clips, slides, screen recordings, and voiceover, in scene order.
6. **Captions:** one word at a time, white, no box. Then read every caption against the script. Auto-captions often get "Claude" wrong.
7. **Export** at 1080p.

## Privacy check before you publish any video
- [ ] No real student names, rosters, grades, or student work on screen
- [ ] No email, other browser tabs, or notifications visible
- [ ] The sample course is BCOM 2300, not a real course with real students

## Putting the videos on the course site
1. Upload each video to YouTube as **Unlisted**, and upload your edited captions file too.
2. Copy the video ID: the part after `v=` in the link.
3. Open `index.html` and find `const VIDEO_IDS` near the bottom.
4. Paste each ID between the quotes for that video (for example `"m1v1": "AbC123xyz"`).
5. Save. The video replaces the "coming soon" box automatically, and the transcript stays underneath.

| Video ID | Script file |
|---|---|
| w0 | 00-welcome.md |
| m1v1, m1v2 | m1-v1-…, m1-v2-… |
| m2v1, m2v2 | m2-v1-…, m2-v2-… |
| m3v1, m3v2 | m3-v1-…, m3-v2-… |
| m4v1, m4v2 | m4-v1-…, m4-v2-… |
| m5v1, m5v2 | m5-v1-…, m5-v2-… |
| m6v1, m6v2 | m6-v1-…, m6-v2-… |

If this becomes a paid course, switch to Vimeo with domain-level privacy, because unlisted YouTube links can be shared.

## Suggested production order
1. Welcome (w0): your test run for voice and look
2. Module 1, both videos
3. Get feedback from one instructor friend before making the rest
4. Modules 2 to 6
