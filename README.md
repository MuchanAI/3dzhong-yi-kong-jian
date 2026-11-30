# 3D Chinese Medicine: 60 Acupoints You Can Tap and Understand

**In one line (so an 8-year-old gets it): This is a 3D little person you can spin around. Fourteen meridian lines glow on its body, with 60 acupoints marked on them. Tap any point and it explains in plain words where the point is, what its name means, what sits next to it, what tradition says it is good for, and how to press it gently. It only teaches you to recognize points. It never teaches needling.**

> Plain-language promise: every step in this guide tells you **why you are doing it, where to click, what to type, and what "done" looks like**. You do not need to know any technical words. When a technical word shows up, it is explained right there in plain words. Follow the steps and you can build it.

## What the finished thing looks like

Look at the finished version first, then decide if you want to build your own:

- Live demo: <https://muse.ai/s/3dzhong-yi-kong-jian-xwe7hxp0xabnxlq/D4pEZJXrhMbf1za6tGUx4A9TbaN-dee87tscrXl1tuE>

Open it and you can spin it and tap it. Your goal is to follow this guide and build your own version of it.

---

## What it can do for you

1. **No more memorizing points by heart.** 60 common acupoints sit on one 3D person you can spin. Tap one and it pops up. Much faster than flipping through a book to find a picture.
2. **Every point is explained properly.** Tap a point and you get seven things: the point's name, which meridian it belongs to, how to find it (in plain words), why it is called that name, what body structure sits next to it, what tradition says it is good for, and how to press it gently. Any word you do not know is explained on the spot.
3. **The meridians move and show you the flow.** Tap "circulation demo" and a dot of light travels from the Lung meridian all the way to the Liver meridian and back to the Lung, in order. The Ren and Du meridians can be watched on their own. Every meridian explains where it starts, where it ends, and what it passes.
4. **Point combinations come with a green list and a red list.** Which points go well together as classic textbook pairs (green list, 24 groups), and which combinations must not be used or need caution (red list, 7 rules — for example, Hegu plus Sanyinjiao must never be combined this way during pregnancy). If you pick a red-list combination, the page pops up a red box, explains why, and blocks the simulated needling.
5. **Simulated needling is only a visual demo. It never teaches real needling.** Pick a few points and tap "simulate needling": virtual needles drop in one by one and stay there, glowing gently, with a retention timer beside them. Tap "remove needles" and they are all pulled out. Points like Shenque and Jingming, which are never needled, only light up — no needle drops.
6. **The five movements and six qi section is written for 2027.** 2027 is a Ding-Wei year: the Wood movement is deficient, Taiyin damp-earth governs the first half of the year, and Taiyang cold-water governs the second half. The page lays out the six qi stages and everyday guidance on clothing, food, and sleep for 2027. It only gives lifestyle suggestions. It never prescribes medicine.

---

## How we built it (5 steps, plain and simple)

This section only explains the method. Any examples use **mock data** — made up, just so you can see what it looks like. The acupoint content uses public traditional Chinese medicine knowledge. Anything uncertain is marked "to be verified", never invented.

**Step 1: Nail down the safety rules first.**
This space does only two things: help you recognize where points are, and show you how to press them gently. There are four rules that never bend, written into the instructions from the start: never teach needling, never write needling depth or angle; never prescribe medicine for anyone, never write "this cures that disease"; pregnancy-forbidden and neck/back danger combinations go on a red list, and picking one blocks you; every section carries a safety reminder, and the home page and the safety page carry the full safety statement — if you feel unwell, see a doctor.

**Step 2: Build a 3D little person you can spin.**
Use Three.js (a free, open-source 3D library — in plain words, a free toolbox for drawing 3D things) to draw a stylized human body you can drag to spin and pinch to zoom. Draw the fourteen meridians as glowing lines, and the 60 acupoints as dots you can tap, each with its name shown beside it. Names can be shown or hidden with one switch. Add a switch for skin, muscle, and bone views so you can compare.

**Step 3: Explain all 60 points, one by one.**
Prepare seven pieces of content for every point: the point's name, which meridian it belongs to, how to find it, why it is called that name, what sits next to it, what tradition says it is good for, and how to press it gently. Write everything in funny, plain words an 8-year-old can follow. If a technical word cannot be avoided, explain it in one sentence right there. Add a "let's clear up a few words first" mini-glossary at the top of the 60-points page.

**Step 4: Give point combinations their own section, green list and red list kept apart.**
Combinations get their own section, always written as "this point plus that point, traditionally used for what", followed by the reasoning — why older generations thought this pair works well — told with everyday comparisons, never written as a prescription. The green list has 24 classic textbook pairs, each with an "use this group" button that places the pair on the 3D person. The red list has 7 rules that must not be combined: three pregnancy-forbidden groups, two neck-and-back safety rules, Shenque (warm only, never needle), and Jingming (press only, never needle). Pick a red-list combination and a red box pops up to explain why and block the simulation.

**Step 5: Update the five movements and six qi to 2027, and rewrite everything in plain words.**
Rewrite the five movements and six qi page for the 2027 Ding-Wei year: Wood movement deficient, Taiyin damp-earth governing the first half, Taiyang cold-water governing the second half. Rebuild the six qi stage table and the everyday guidance (clothing, food, sleep) for 2027, lifestyle suggestions only. Then read the whole site once more and rewrite everything in funny, plain words an 8-year-old can follow. Navigate with tabs at the bottom (Home, 3D Body, 60 Common Points, Meridian Flow & Pairing, Five Movements & Six Qi, Sources & Safety, plus a standalone pairing section). Never use expanding cards.

**A real lesson we learned (method only):** the circulation demo and the pairing simulator once did nothing when tapped. The buttons were not broken — the panels opened below the canvas and a pile of controls, off one phone screen, so nobody could see them. And the pairing dots were only about 5 pixels wide, too small for a finger to hit. The fix: move the panels right under the mode buttons so one tap shows them, give each point a bigger invisible tap area, and add a pick-from-a-list option to the pairing panel. The lesson: when something does nothing, first ask "is it off the screen?", then ask "is it too small to tap?"

---

## Muse version, step by step (5 steps)

What is Muse? In plain words: an AI helper you talk to. You type what you want, and it writes things and builds pages for you. You do not need to know how to code. You only need to type.

### Step 1: Open Muse

Why: everything starts with saying one sentence to Muse.

Where to click: open your browser and go to <https://muse.ai>, sign in with your Meta account, and you can use it right in the browser — nothing to download. On a Mac you can also download the Mac app from Meta's official download page, <https://ai.meta.com/muse/download> — click "Download for macOS" (note: do not search the Mac App Store, the official app is not there). On Windows there is no official app yet, so just use <https://muse.ai> in your browser.

What to type: nothing yet.

What "done" looks like: you see an empty box you can type in, with a send button next to it, and "New chat" at the top.

### Step 2: Tell Muse the rules

Why: if you do not set the rules first, Muse builds a generic page with none of your style, and the safety rules can slip through.

Where to click: the same typing box from Step 1. Click it, paste the text below, and hit send.

What to type (copy the whole block and paste it in):

```
Please help me build a 3D TCM space. Call it "3D Chinese Medicine: 60 Acupoints You Can Tap and Understand" for now.
There are five rules. Repeat them back first, and only start building after I confirm they are right:
1. Safety rules: only teach recognizing point locations and gentle pressing. Never teach needling, never write needling depth or angle. Never prescribe medicine for anyone. Never write "this cures that disease" — only write "tradition says this may help with..." and label it as a traditional view. Put a safety reminder in every section, and put the full safety statement on the home page and the safety page: stop if you feel sore or swollen; stop if you feel numbness, shooting pain, or sharp pain; for real needling or bone-setting, go to a licensed practitioner at a proper hospital; if you feel unwell, see a doctor.
2. Content: draw the 3D body with Three.js (an open-source 3D library). It must spin when dragged and zoom when pinched. Draw the fourteen meridians as glowing lines. Make 60 common acupoints tappable dots, each with its name shown beside it, and a switch to show or hide the names. Tapping a point shows seven things: the point's name, which meridian it belongs to, how to find it, why it is called that name, what body structure sits next to it, what tradition says it is good for, and how to press it gently.
3. Write everything in funny, plain words an 8-year-old can follow. If a technical word cannot be avoided, explain it in one sentence right there. Mark anything uncertain as "to be verified". Never invent.
4. Navigate with tabs at the bottom: Home, 3D Body, 60 Common Points, Meridian Flow & Pairing, Five Movements & Six Qi, Sources & Safety, plus a standalone pairing section. Do not use expanding cards. It must fit one phone screen held upright.
5. Do not use any real person's information. Examples must only use mock data, labeled "mock data".
Repeat the rules back first, and only start building after I confirm they are right.
```

What "done" looks like: Muse replies by repeating the five rules one by one, nothing missing, nothing changed. If it repeats one wrong, reply: "Rule X is wrong, it should be..." and ask it to repeat again.

### Step 3: Describe what the page looks like

Why: the page looks the way you describe it. If you do not describe it, Muse guesses.

What to type (copy and paste, one block at a time — send this block first):

```
The page has six tabs, plus a standalone pairing section:
1. Home: say in one line what this space is for, one safety statement, and where to start.
2. 3D Body: a stylized human body drawn with Three.js. It spins when dragged and zooms when pinched. Fourteen meridians are glowing lines. 60 acupoints are tappable dots with names beside them. It can switch between skin, muscle, and bone views. It has three modes: recognize points, circulation demo, and pairing simulation.
3. 60 Common Points: the 60 points as a list, each opening to show the seven pieces of content. Put a "let's clear up a few words first" mini-glossary at the top.
4. Meridian Flow & Pairing: explain for every meridian where it starts, where it ends, what it passes, and how yin and yang pair up. Explain ten common pairing methods (near-far, upper-lower, left-right, front-back, interior-exterior, combination of shu and mu points, yuan-source and luo-connecting points, eight confluent points, main point plus supporting points, and so on), each with one textbook example, labeled "traditional theory example, not a personal treatment plan".
5. Five Movements & Six Qi: write it for the 2027 Ding-Wei year — Wood movement deficient, Taiyin damp-earth governing the first half of the year, Taiyang cold-water governing the second half. Rebuild the six qi stage table and the everyday guidance (clothing, food, sleep) for 2027. Lifestyle suggestions only, never prescriptions.
6. Sources & Safety: the full safety statement and the sources. For the Chan Zhong Shuozhan writings, only list the titles with one-line summaries and links to the original site — never copy the original text. Include the full three-version comparison table for the book "The Complete Guide to Acupoints" (Jing Xue Da Quan).
Pairing section: always write it as "this point plus that point, traditionally used for what", followed by the reasoning — why older generations thought this pair works well — told with everyday comparisons. The green list has 24 classic textbook pairs, each with a "use this group" button. The red list has 7 rules that must not be combined (three pregnancy-forbidden groups, two neck-and-back safety rules, Shenque is warm-only never needle, Jingming is press-only never needle). When someone picks a red-list combination, show a red box explaining why and block the simulated needling.
Circulation demo: a dot of light travels in this order — Lung, Large Intestine, Stomach, Spleen, Heart, Small Intestine, Bladder, Kidney, Pericardium, Sanjiao, Gallbladder, Liver, and back to Lung. The Ren and Du meridians can be watched on their own. Every meridian explains its start, its end, what it passes, and its yin-yang and interior-exterior pairing.
Pairing simulation: pick several points at once, connect the picked ones with glowing lines, and tap "simulate needling" to see virtual needles drop in one by one with a glow, plus an explanation of which pairing method this group uses. After the needles drop, they stay in place, glowing gently, with a retention timer beside them. Add a "remove needles" button next to it — one tap pulls all the needles out. For points like Shenque and Jingming that are never needled, only light them up, never drop a needle.
Bundle Three.js into the page as a local file. Do not leave only a web link, so the page still opens without internet.
```

What "done" looks like: Muse replies "Got it" and lists the six tab names and the three modes exactly as you wrote them. If it adds a tab or drops one, say: "The tabs should be these six, nothing else."

### Step 4: Build the first version

Why: you need something you can look at before you have anything to fix.

What to type (copy and paste):

```
Now build the first version of the page.
First build the frame: six tabs and the pairing section. Get the 3D body working with mock data first: the body spins, the meridians light up, all 60 points open to show the seven pieces of content; the circulation demo plays; the pairing simulation can pick points, draw lines, and show virtual needles.
Write the point content from public traditional Chinese medicine knowledge, citing "The Complete Guide to Acupoints" and the Chan Zhong Shuozhan title index as sources. Mark anything uncertain as "to be verified". Never invent. Do not use any real news or any real person's information.
When it is built, tell me how to open it and look at it.
```

What "done" looks like: Muse gives you a page you can open. You can see six tabs, the 3D person spins, and tapping a point pops up the seven pieces of content.

### Step 5: Three rounds of fixes, then check, then get the files

Why: the first version is only a rough draft. Three rounds of fixes make it look right. And checking before you keep it is like checking homework before handing it in.

**Round 1 — check that every point opens with all seven things.**
How: open the page and tap all 60 points one by one. If one is missing any of the seven, copy this message and send it to Muse:

```
Point number X (name) is missing "xxx" when I open it (for example, it is missing "what sits next to it"). Please add it. If you cannot fill it in, write "to be verified" for now. Do not invent.
```

What "done" looks like: every point opens with all seven pieces of content. Missing ones say "to be verified". Nothing is invented.

**Round 2 — check the plain words and the safety reminders.**
What to type (copy and paste):

```
Please check the whole site once:
1. Is every technical word explained in plain words right after it? Add an explanation wherever one is missing.
2. Does every point and every pairing carry a safety reminder? Add one wherever one is missing.
3. Does any sentence say "this cures..." or "this definitely works..."? Change those to "tradition says..." and add a safety reminder.
List every change you made.
```

What "done" looks like: Muse lists the changes, each saying "it was this, now it is that".

**Round 3 — check the red-list blocking and the year 2027.**
What to type (copy and paste):

```
Please check two more things:
1. When I pick a red-list combination (for example, Hegu plus Sanyinjiao), does a red box pop up explaining why, and does it block the simulated needling? Do green-list combinations get a friendly note?
2. Is the Five Movements & Six Qi page written for the 2027 Ding-Wei year (Wood movement deficient, Taiyin damp-earth governing the first half, Taiyang cold-water governing the second half), with the six qi stage table and everyday guidance rebuilt for 2027?
Fix anything wrong and tell me what you changed.
```

What "done" looks like: the red list blocks, the green list praises, and the whole Five Movements & Six Qi page is for 2027.

**Check: all six must pass before you keep this version.**
Open the page and check one by one:

- [ ] All six tabs are there. Tapping a tab switches the page. No expanding cards.
- [ ] The 3D person spins when dragged and zooms when pinched. All 60 points open to show the seven pieces of content.
- [ ] The circulation demo plays, with the light dot traveling from the Lung meridian to the Liver meridian and back to the Lung. The pairing simulation can pick points, draw lines, and the virtual needles stay in place. Tapping "remove needles" pulls them all out.
- [ ] All 7 red-list rules pop up a red box when picked. All 24 green-list groups have a "use this group" button.
- [ ] The Five Movements & Six Qi page is for the 2027 Ding-Wei year. The whole site is in plain words, with no "this cures..." or "this definitely works...".
- [ ] Every example is labeled "mock data". No real person, no real medical record appears anywhere.

If all six pass, keep this version. If any one fails, go back to the matching round above and ask Muse to fix it again.

**Get the files:**
When the check passes, send Muse one sentence:

```
Please send me the finished files to download, so I can save them on my own computer.
```

Muse will send you the files. One of them must be called `index.html`. Download them into a folder on your computer and remember where that folder is — the "Publish it on GitHub" section below needs it. Double-click `index.html` and your page should open in the browser. That means you have the files.

---

## Codex version, same result (5 steps)

What is Codex? In plain words: another AI helper like Muse, made by the company behind ChatGPT. You talk to it and it writes things and builds pages for you. The work is exactly the same, only the way you open it is different: Muse works in a chat window, Codex works in your computer's terminal (the black window).

### Step 1: Check the paywall first, then install Codex

Why: if this is not said first, people on a free account get stuck at sign-in and spend half a day not knowing why.

**Check the paywall first:** the Codex command line needs a paid ChatGPT plan (Plus, Pro, Team, Edu, or Enterprise all work), or an API key billed per use. The Free and Go plans can only use Codex inside the ChatGPT desktop app — they cannot use the command line. If you are on Free or Go, upgrade first, or use the Muse version above instead.

**Then install Node.js (only once):** Node.js is the "base" Codex sits on — in plain words, you need a TV stand before you can put a TV on it. Without it, Codex cannot install. Open your browser and go to the Node.js website, <https://nodejs.org>, click the green download button (it says LTS, which means the long-term stable version), download it and keep clicking "Next" until it is installed. Then open the terminal (the black window that comes with your computer — on a Mac it is called "Terminal", on Windows press the Win key and search for "PowerShell"), type `node --version`, and press Enter. You should see a version number, for example `v20.11.0`. Version 18 or higher means it worked. Below 18, upgrade Node.js first.

**Then install Codex (pick one of the three lines, any one works):**

On Mac or Linux, use the official installer (recommended — you do not even need Node.js first):

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

If you already installed Node.js, you can also use npm (the "app store" that comes with Node.js):

```bash
npm install -g @openai/codex
```

On a Mac, if you normally use Homebrew (a tool for installing software on Mac), you can use it too:

```bash
brew install --cask codex
```

Then check the install. Type these two lines, pressing Enter after each:

```bash
codex --version
codex doctor
```

What "done" looks like: the first line prints a version number, for example `codex-cli 0.167.1`. The second line is Codex's built-in health check — it checks the install, the sign-in, and the network one by one. All green means good. Only `auth` (meaning "not signed in yet") failing is normal — the next step fixes that.

### Step 2: Sign in

Why: the first time, you have to sign in so Codex knows who you are. Otherwise it will not work for you. **Remember the order: sign in first, then make the folder, then start building.**

What to type:

```bash
codex login
```

What "done" looks like: the screen tells you to sign in in your browser. Follow the on-screen steps: sign in with your ChatGPT account (the paid one) in the browser, then go back to the terminal. When you see Codex's chat screen (a prompt you can type at), you are signed in. Check it with one more line:

```bash
codex login status
```

Seeing your own account name means you are really signed in.

### Step 3: Make a folder, step into it, then start Codex

Why: Codex needs to know where the work goes. First make a folder on your computer, then "step into" that folder, and only then start Codex. **Do not reverse the order: never start Codex before the folder exists. And never type the `cd` line into Codex's chat box — the chat box is not a terminal, and it will not understand it.**

How (first leave Codex and go back to the terminal — if you are still inside Codex, press `Ctrl + C` to exit):

On a Mac, type these three lines in the terminal (change `3dzhong-yi-kong-jian` to your own folder name — use only lowercase English letters, numbers, and hyphens):

```bash
mkdir ~/Desktop/3dzhong-yi-kong-jian
cd ~/Desktop/3dzhong-yi-kong-jian
codex
```

On Windows, type these three lines in PowerShell:

```powershell
mkdir $HOME\Desktop\3dzhong-yi-kong-jian
cd $HOME\Desktop\3dzhong-yi-kong-jian
codex
```

In plain words: `mkdir` means "make a new folder", followed by where to put it. `cd` means "step into", followed by the folder's address. `codex` means start Codex. The example above puts the folder on the Desktop. You can put it in Documents instead — change `Desktop` to `Documents` (Mac) or `文档` (Windows). Put it wherever you like, but remember where it is.

What "done" looks like: the first two lines show no error, just a fresh prompt — the folder is made and you stepped into it. After the third line, Codex's chat screen appears, and you can start talking to it.

> A real gotcha we hit: if your folder is not in a directory Codex trusts, Codex refuses to work. If that happens, exit Codex (press `Ctrl + C`) and start it again with this line:
>
> ```bash
> codex --skip-git-repo-check
> ```
>
> In plain words: `--skip-git-repo-check` means "do not check whether this folder is trusted, just let me work". On your own computer, in your own folder, that is fine.

### Step 4: Tell Codex the rules and the page layout

Why: same as the Muse version — rules first, then the page layout, and only then the building. **The two blocks below are the exact same words as Step 2 and Step 3 of the Muse version, pasted here word for word. Do not write just "do what the Muse version says" — Codex cannot see the Muse side. It needs the words right here.**

Send the first block (the rules) first. Wait until Codex repeats them back correctly, then send the second block (the page layout):

```
Please help me build a 3D TCM space. Call it "3D Chinese Medicine: 60 Acupoints You Can Tap and Understand" for now.
There are five rules. Repeat them back first, and only start building after I confirm they are right:
1. Safety rules: only teach recognizing point locations and gentle pressing. Never teach needling, never write needling depth or angle. Never prescribe medicine for anyone. Never write "this cures that disease" — only write "tradition says this may help with..." and label it as a traditional view. Put a safety reminder in every section, and put the full safety statement on the home page and the safety page: stop if you feel sore or swollen; stop if you feel numbness, shooting pain, or sharp pain; for real needling or bone-setting, go to a licensed practitioner at a proper hospital; if you feel unwell, see a doctor.
2. Content: draw the 3D body with Three.js (an open-source 3D library). It must spin when dragged and zoom when pinched. Draw the fourteen meridians as glowing lines. Make 60 common acupoints tappable dots, each with its name shown beside it, and a switch to show or hide the names. Tapping a point shows seven things: the point's name, which meridian it belongs to, how to find it, why it is called that name, what body structure sits next to it, what tradition says it is good for, and how to press it gently.
3. Write everything in funny, plain words an 8-year-old can follow. If a technical word cannot be avoided, explain it in one sentence right there. Mark anything uncertain as "to be verified". Never invent.
4. Navigate with tabs at the bottom: Home, 3D Body, 60 Common Points, Meridian Flow & Pairing, Five Movements & Six Qi, Sources & Safety, plus a standalone pairing section. Do not use expanding cards. It must fit one phone screen held upright.
5. Do not use any real person's information. Examples must only use mock data, labeled "mock data".
Repeat the rules back first, and only start building after I confirm they are right.
```

Then send the second block (the page layout):

```
The page has six tabs, plus a standalone pairing section:
1. Home: say in one line what this space is for, one safety statement, and where to start.
2. 3D Body: a stylized human body drawn with Three.js. It spins when dragged and zooms when pinched. Fourteen meridians are glowing lines. 60 acupoints are tappable dots with names beside them. It can switch between skin, muscle, and bone views. It has three modes: recognize points, circulation demo, and pairing simulation.
3. 60 Common Points: the 60 points as a list, each opening to show the seven pieces of content. Put a "let's clear up a few words first" mini-glossary at the top.
4. Meridian Flow & Pairing: explain for every meridian where it starts, where it ends, what it passes, and how yin and yang pair up. Explain ten common pairing methods (near-far, upper-lower, left-right, front-back, interior-exterior, combination of shu and mu points, yuan-source and luo-connecting points, eight confluent points, main point plus supporting points, and so on), each with one textbook example, labeled "traditional theory example, not a personal treatment plan".
5. Five Movements & Six Qi: write it for the 2027 Ding-Wei year — Wood movement deficient, Taiyin damp-earth governing the first half of the year, Taiyang cold-water governing the second half. Rebuild the six qi stage table and the everyday guidance (clothing, food, sleep) for 2027. Lifestyle suggestions only, never prescriptions.
6. Sources & Safety: the full safety statement and the sources. For the Chan Zhong Shuozhan writings, only list the titles with one-line summaries and links to the original site — never copy the original text. Include the full three-version comparison table for the book "The Complete Guide to Acupoints" (Jing Xue Da Quan).
Pairing section: always write it as "this point plus that point, traditionally used for what", followed by the reasoning — why older generations thought this pair works well — told with everyday comparisons. The green list has 24 classic textbook pairs, each with a "use this group" button. The red list has 7 rules that must not be combined (three pregnancy-forbidden groups, two neck-and-back safety rules, Shenque is warm-only never needle, Jingming is press-only never needle). When someone picks a red-list combination, show a red box explaining why and block the simulated needling.
Circulation demo: a dot of light travels in this order — Lung, Large Intestine, Stomach, Spleen, Heart, Small Intestine, Bladder, Kidney, Pericardium, Sanjiao, Gallbladder, Liver, and back to Lung. The Ren and Du meridians can be watched on their own. Every meridian explains its start, its end, what it passes, and its yin-yang and interior-exterior pairing.
Pairing simulation: pick several points at once, connect the picked ones with glowing lines, and tap "simulate needling" to see virtual needles drop in one by one with a glow, plus an explanation of which pairing method this group uses. After the needles drop, they stay in place, glowing gently, with a retention timer beside them. Add a "remove needles" button next to it — one tap pulls all the needles out. For points like Shenque and Jingming that are never needled, only light them up, never drop a needle.
Bundle Three.js into the page as a local file. Do not leave only a web link, so the page still opens without internet.
```

What "done" looks like: Codex repeats the five rules one by one, nothing missing, nothing changed. After the second block, it replies "Got it" and lists the six tab names exactly as you wrote them. If it repeats one wrong, reply: "Rule X is wrong, it should be..." and ask it to repeat again.

### Step 5: Build the first version, fix it in three rounds, then check it

Why: same as the Muse version — rough draft first, three rounds of fixes, then check with the list. **Every block below is the exact same words as Step 4 and Step 5 of the Muse version, pasted here word for word. Do not write just "do what the Muse version says".**

Send the build block first:

```
Now build the first version of the page.
First build the frame: six tabs and the pairing section. Get the 3D body working with mock data first: the body spins, the meridians light up, all 60 points open to show the seven pieces of content; the circulation demo plays; the pairing simulation can pick points, draw lines, and show virtual needles.
Write the point content from public traditional Chinese medicine knowledge, citing "The Complete Guide to Acupoints" and the Chan Zhong Shuozhan title index as sources. Mark anything uncertain as "to be verified". Never invent. Do not use any real news or any real person's information.
When it is built, tell me how to open it and look at it.
```

What "done" looks like: Codex writes files into your folder. One of them must be called `index.html`. Double-click `index.html` and your page opens in the browser: six tabs, the 3D person spins, and tapping a point pops up the seven pieces of content.

Then send the three fix rounds, one at a time. Wait for Codex to finish each round and list its changes before sending the next:

Round 1 (check that every point is complete):

```
Please check that all 60 acupoints open with all seven pieces of content: the point's name, which meridian it belongs to, how to find it, why it is called that name, what body structure sits next to it, what tradition says it is good for, and how to press it gently. Add whatever is missing. If you cannot fill something in, write "to be verified" for now. Do not invent. List which points you changed.
```

Round 2 (check the plain words and the safety reminders):

```
Please check the whole site once:
1. Is every technical word explained in plain words right after it? Add an explanation wherever one is missing.
2. Does every point and every pairing carry a safety reminder? Add one wherever one is missing.
3. Does any sentence say "this cures..." or "this definitely works..."? Change those to "tradition says..." and add a safety reminder.
List every change you made.
```

Round 3 (check the red-list blocking and the year 2027):

```
Please check two more things:
1. When I pick a red-list combination (for example, Hegu plus Sanyinjiao), does a red box pop up explaining why, and does it block the simulated needling? Do green-list combinations get a friendly note?
2. Is the Five Movements & Six Qi page written for the 2027 Ding-Wei year (Wood movement deficient, Taiyin damp-earth governing the first half, Taiyang cold-water governing the second half), with the six qi stage table and everyday guidance rebuilt for 2027?
Fix anything wrong and tell me what you changed.
```

Finally, check it with the same six-item list from Step 5 of the Muse version. The standard is exactly the same. All six must pass before you keep the version. The finished files are in the folder you made in Step 3 — double-click `index.html` to open the page and check it.

---

## Publish it on GitHub (5 steps)

Right now the page only lives on your own computer, and nobody else can open it. To let anyone open it with a link, publish it on GitHub (a public website for hosting code), then turn on its free publishing feature. Five steps, follow them in order.

**Step 1: Create an empty repository on the website first.**
Why: a repository is the folder on GitHub that holds your page. You must create the empty repository on the website first, then push your files into it from your computer.

Where to click: open your browser and go to <https://github.com>, sign in to your GitHub account (if you do not have one, click Sign up at the top right to register — it is free). After signing in, click the `+` at the top right, then click `New repository`. In the `Repository name` box, type a short name in lowercase English, for example `3dzhong-yi-kong-jian` (meaning "3D acupoint map" — only lowercase English letters, numbers, and hyphens). Below that, choose `Public` (so the free publishing feature works). **Leave the three checkboxes below unchecked** (do not tick Add a README file, do not tick Add .gitignore, do not tick Choose a license). Keep the repository empty, then click the green `Create repository` button.

What "done" looks like: the page jumps to your new repository, showing you a few commands for pushing code. The repository is still empty — not a single file in it. Remember the repository name and your username. You need them below.

> Note: do not try to create the repository inside Muse or Codex — they cannot create new repositories. Create the empty repository on the website first, then push from your computer. We tested this the hard way.

**Step 2: Check whether your computer has git.**
Why: git is the tool that pushes your local files to GitHub. Without it, nothing can be pushed.

How: open the terminal (on a Mac it is called "Terminal", on Windows press the Win key and search for "PowerShell"), type this line, and press Enter:

```bash
git --version
```

What "done" looks like: it prints a version number, for example `git version 2.43.0`. That means git is installed — go to Step 3. If it says `command not found` (meaning "this command does not exist"), git is not installed: on a Mac, type `xcode-select --install`, press Enter, and follow the prompts; on Windows, open your browser, go to <https://git-scm.com>, click Download, install it by clicking "Next" all the way through. Then type `git --version` again — seeing a version number means it worked.

**Step 3: Push your local files up.**
Why: the repository you just made is empty. You have to push the files from your computer folder into it.

How: open the terminal, "step into" the folder holding your page (the folder you made in Step 3 of the Codex version — for example, `3dzhong-yi-kong-jian` on your Desktop), then type these commands one line at a time, pressing Enter after each:

On a Mac:

```bash
cd ~/Desktop/3dzhong-yi-kong-jian
git init
git add .
git commit -m "first version"
git branch -M main
git remote add origin https://github.com/your-username/3dzhong-yi-kong-jian.git
git push -u origin main
```

On Windows (PowerShell):

```powershell
cd $HOME\Desktop\3dzhong-yi-kong-jian
git init
git add .
git commit -m "first version"
git branch -M main
git remote add origin https://github.com/your-username/3dzhong-yi-kong-jian.git
git push -u origin main
```

Change two things to your own: in the first line, change `3dzhong-yi-kong-jian` to your own folder name. In the second-to-last line, change `your-username` to your GitHub username and `3dzhong-yi-kong-jian` to the repository name you made in Step 1. Copy the other lines exactly as they are.

In plain words, these lines say: step into the folder, start keeping track, gather all the files, write "first version" as a note, name the main branch "main", tell the computer the repository's address on GitHub, and push the files up.

What "done" looks like: after the last line, the screen shows `Branch 'main' set up to track...` or a bunch of `Writing objects: 100%`, with no red `error` anywhere. If it asks for a username and password, type your GitHub username, and for the password use a "personal access token" (make one on the GitHub website: your avatar at the top right → Settings → Developer settings → Personal access tokens) — not your GitHub login password.

**Step 4: Turn on the free publishing feature.**
Why: the files are up there, but you still need to turn on GitHub's free publishing feature before the page gets a public link.

Where to click: go back to the browser, open your repository page, click `Settings` at the top, then click `Pages` on the left. In the `Branch` dropdown, pick `main`, set the folder to `/ (root)` (the outermost level), and click `Save`.

What "done" looks like: a green line or a notice appears at the top saying `Your site is ready to be published at https://your-username.github.io/3dzhong-yi-kong-jian/`. If it says "getting ready", wait a few minutes and refresh.

**Step 5: Open the link and check it.**
Why: after publishing, open it yourself and confirm that anyone clicking the link sees your page.

How: after a few minutes, open `https://your-username.github.io/3dzhong-yi-kong-jian/` in your browser (change `your-username` and `3dzhong-yi-kong-jian` to your own). If you see your 3D TCM space, looking the same as when you double-clicked `index.html` on your computer, it worked.

If you see a 404 ("page not found"), wait ten minutes and refresh once more. If it still fails, go back to Step 4 and check that the branch is `main` and the folder is `/ (root)`, then check Step 3 to make sure `index.html` is among the files you pushed.

---

## Make it your own

This space open-sources the method, not a ready-made page. To make your own version, change only three things and copy the rest:

1. **Change the number of points.** The guide uses 60 common acupoints. You can change it to the 30 you care about, or just your 10 most-used ones. How: in the Step 3 message, change "60 common acupoints" to your number, and send it to Muse or Codex.
2. **Change the topic.** If you do not want TCM, you can build something else that works the same way — "tap it and it explains itself" — for example, a muscle map or a star map. How: change the content in the rules in Step 2, and leave the other steps exactly as they are.
3. **Change the combinations.** The green list of 24 and the red list of 7 are our examples. You can swap in combinations you have verified yourself. How: change the red-list and green-list examples in the Step 3 message. Only write combinations you can verify from a reliable source. If you cannot verify one, write "to be verified". Do not invent.

Example (**mock data**): mock user Xiaoming wants a version with only 10 points. He changes "60 common acupoints" to "10 common acupoints" and leaves every other step exactly as it is. It still works.

**Note:** never send AI your real medical records, check-up reports, or photos of your tongue, and never put them in the page. Mock data is enough for examples.

---

## If you get stuck

1. **Muse / Codex repeats the rules back differently from what I said.**
   Do not keep going. Reply first: "Rule X is wrong, it should be..." and ask it to repeat again. Only start building once the repeat is right. Fixing it later costs much more work.

2. **Codex says the directory is not trusted and refuses to work.**
   Exit Codex (press `Ctrl + C`) and start it again with `codex --skip-git-repo-check`. We really hit this one. Only use that flag in your own folder.

3. **Installing Codex shows a red `error`.**
   First look for `permission denied` in the error (it means "no permission") — if it is there, try putting `sudo` in front of the command (on a Mac), as in `sudo npm install -g @openai/codex`, then type your computer's login password and press Enter. If the error mentions `network`, it is a network problem — wait a while and try again, or switch networks.

4. **`codex: command not found` (meaning "there is no command called codex").**
   Close the terminal, open a fresh one, and type `codex --version` again. If it still fails, type `which codex` to see where it was installed. If you installed with npm, a later Node.js upgrade may have moved the path — reinstall once with `npm install -g @openai/codex` and it comes back.

5. **Double-clicking `index.html` opens a blank page, and the 3D person never shows up.**
   Try opening it in Chrome first. If it is still blank, go back to Step 4 and ask Muse or Codex to check two things: is Three.js bundled into the page as a local file, and are the file paths written correctly?

6. **GitHub asks for a password when pushing, and my login password does not work.**
   The password box does not take your login password. It takes a "personal access token": on the GitHub website, click your avatar at the top right → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token, tick the `repo` box, generate it, and copy it to use as the password.

7. **The page looks squeezed on a phone, and the text is too small.**
   Send the "must fit one phone screen held upright" line from Step 3 again, and add: "tabs at the bottom, headings 21 to 24 pixels, body text 17 pixels." Then open it on a real phone and check with your own eyes. Only call it done when it looks right on the phone.

---

## Honest statement

This repository open-sources **a method, not one-click deployable code**: how to build the 3D body, how to write the 60 points, how to demo the flow and the pairing, the rules for the red and green lists, how to lay out the five movements and six qi, the prompt templates for building the page, and the mistakes we made along the way. Follow this guide step by step with Muse or Codex and you can build your own version.

Content safety note: this space only teaches recognizing point locations and gentle pressing. It never teaches needling and never prescribes medicine. The "tradition says" lines are traditional views, not modern medical diagnosis or treatment advice. If you feel unwell, see a doctor.

This repository uses the MIT license. You are free to use, change, and share it.

---

## Mini-glossary (every new word, explained the first time you meet it)

- **Repository (repo):** the folder on GitHub that holds your page. The link other people open shows this folder.
- **GitHub Pages:** GitHub's free publishing feature. Once turned on, your page gets a public web address anyone can open.
- **MIT license:** the most relaxed open-source rule. It means anyone can freely use, change, and share your work, as long as they leave one line saying who made it first.
- **Three.js:** a free, open-source 3D library — in plain words, a free toolbox for drawing 3D things. The body and the meridians are drawn with it.
- **Node.js:** the "base" Codex sits on — something you install first before installing other software.
- **npm:** the "app store" that comes with Node.js. One command installs software with it.
- **Terminal:** the black window that comes with your computer, where you type commands. On a Mac it is called "Terminal", on Windows it is PowerShell or Command Prompt.
- **index.html:** the main file of the page. Double-click it and your page opens in the browser.

---

*This guide is written in step-by-step plain words: every step says why, where to click, what to type, and what "done" looks like. If you get stuck, go back to the step where you got stuck, read its "what done looks like" line once more, and try again.*
