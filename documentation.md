# Documentation & Thought Process

> [!NOTE]
> **Project:** Stop The Spy (`HON1100` "Paper" 3) | **Live Site:** [angel-miya.github.io/stopthespy](https://angel-miya.github.io/stopthespy/)
> 
> **Build Stats:** 4 days, 8 Monster Energy drinks, 12+ Git commits, and zero regrets.
> 
> 
> **Why This Page Exists:** The official class reflection was capped at 2 pages (formatted in MLA just in case), so this repository serves as the extended director's cut of the genre translation process.
> 
> 

---

## The Pivot: From Animation to Web Development

I must admit—procrastination was inevitable, so the final reflection came together two days before the deadline.

Originally, I planned to produce an **animated YouTube video** for this assignment. Midway through planning, reality hit:

* **Skill vs. Timeline:** My animation skills weren't anywhere near where they needed to be to pull off a clean, engaging video on a tight deadline.
* **Redundancy:** While gathering research, I realized the video documentaries I was citing already explained the core events visually and far better than a rushed animation could.



So, I scrapped the video idea and went back to the drawing board. I remembered that I had built websites before—both for fun and for a past class—and decided a **satirical tech blog** would be the ultimate medium. After brushing off some rust in HTML and CSS with a few quick refresher tutorials, I jumped straight into VS Code and started building.

---

## Anatomy of the Genre Translation: Paper 1 vs. The Blog

Translating a 6-page academic rant (*"Why Chromebooks Suck At Their Job"*) into a modern web article meant rethinking the core hook, pacing, and tone from the ground up.

### 1. Flipping the Thesis Hierarchy

In Paper 1, the main focus was tearing apart cheap Chromebook hardware and ChromeOS limitations, with school spyware acting as a supporting point. For the blog, I flipped that ratio completely:

* **The Clickbait Hook:** I shifted the title from *"This Is Why Chromebooks Suck"* to ***"Your School Laptop Is Watching You."*** It is punchier, way more clickable, and immediately frames the stakes around digital privacy rather than just complaining about slow school hardware.
* **Rebalancing the Content:** I kept the core argument about how locked-down Chromebooks fail to teach real tech literacy, but condensed it to roughly **25% of the page** using a scannable **comparison table** contrasting the "advertised perks" of school laptops against what students actually deal with.
* **Broadening the Scope:** Instead of isolating Chromebooks as the only culprit, the blog zooms out to the broader reality of **managed devices**—laptops, tablets, and phones issued by both schools and workplaces.



### 2. Calibrating the Tone (Vlog Rant to Internet Satire)

Paper 1 leaned heavily into unfiltered, conversational vlog energy—calling ChromeOS a *"booty naked OS,"* comparing it to a *"Temu version"* of Windows, joking about *"rotisserie thighs"* from fanless overheating, and citing *"source: trust me bro"*.

When moving to a public-facing blog aimed at **students, parents, and faculty** simultaneously, I channeled that same personality into structured internet satire. Instead of relying solely on jokes in the body text, the humor moved into the **layout itself**—parody ads, clickbait framing, and mock social media embeds—allowing the actual research sections to hit harder.

### 3. What Got Left on the Cutting Room Floor

To keep the blog readable and prevent wall-of-text fatigue, several deep-dive rants from Paper 1 were trimmed or condensed into table rows:

* **The Hardware Breakdown:** The full rant about 5-to-8-year-old low-tier processors, flimsy all-plastic frames, 4GB of RAM choking on two Chrome tabs, and batteries that only last all day because they are powering outdated specs.
* **Missing Desktop Software:** The deeper frustration over being unable to run real desktop tools like Adobe Photoshop, 4K video editors, or hardware-accelerated apps, forcing students onto watered-down web alternatives.
* **The "Microslop" Tangent:** A whole sidebar in Paper 1 roasting Microsoft for shoving AI Copilot features into basic apps like Notepad just to prove usage metrics to investors—funny in an essay, but off-topic for a tight surveillance blog.



---

## Envisioning the Layout & Satirical Style

Instead of designing a plain, academic webpage, I wanted the site to look and feel like a **stereotypical modern internet blog**—complete with scrollable short-form sections interrupted by chaotic, over-the-top advertisements.

> [!TIP]
> **Design Philosophy:** If the medium is a tech blog, the UI shouldn't just *host* the argument—it should *parody* the exact internet ecosystem the article is talking about.
> 
> 

### Visual & Structural Choices

* **Satirical Fake Ads:** I initially considered using real promos or standard filler banners, but decided it would be way funnier (and more effective) to design **parody advertisements** mocking companies and administrators who blindly embrace student spyware and cheap Chromebooks.
* **"Super Real" Social Media Reactions:** I built custom tweet-style reaction cards featuring relatable perspectives to mimic how real tech blogs embed public commentary.
* **Curated External Sources:** Rather than forcing readers to take my word for it, I embedded article snippets with brief summaries and external links so visitors—whether students, parents, or faculty—can inspect the evidence and form their own judgment.



---

## Research, Spyware & Personal Experience

With the layout set, the bulk of the blog focuses on the hidden ecosystem of **managed device surveillance** and the long-term cost of overly restricted school tech.

> [!WARNING]
> **The Illusion of Privacy:** Many students and parents assume school-issued laptops only filter inappropriate websites during class—when in reality, many monitoring tools log activity 24/7, even at home on personal Wi-Fi.
> 
> 

### Key Case Studies & Tools Highlighted

* **The "WebcamGate" Scandal:** Summarized snippets and video context from **Sky News** covering the Pennsylvania school district lawsuit, where administrators misused anti-theft software to secretly activate laptop webcams inside students' homes without notice or consent—only getting caught after interrogating a student with a photo that clearly showed his own bedroom in the background.
* **The Surveillance Ecosystem:** A breakdown of how school monitoring evolved from legacy IT tools like **LANrev** into modern platforms like **Gaggle**, **Smoothwall**, and **GoGuardian** (including its **Beacon** AI alert system). Drawing from **SnipeSnap's** breakdown, GoGuardian lets teachers view live screens without warning, open or close tabs, pause browsers, keylog activity, and trigger AI alerts that can escalate to authorities.
* **Personal High School Connection:** My own high school used **Linewize**. Looking back, we got lucky—the district only knew how to configure basic web filtering, and the faculty was never trained to use *Linewize Classroom Manager* (which, just like GoGuardian, lets instructors watch student screens and live browsing history in real time).



### The Tech Literacy Gap & The "Sandbox Paradox"

A major thread carried over from Paper 1 is that locked-down devices don't just invade privacy—they actively hold students back from learning how real computers work:

* **Missing Basic Skills:** Because ChromeOS replaces traditional file management with cloud keyword search in Google Drive, students never learn file directories. I have personally had to teach a 16-or-17-year-old high school junior how to locate files in File Explorer, and friends have asked me basic questions like where to find a browser or how to drag and drop on Windows and macOS.
* **The IT Convenience Trap:** From an IT perspective, Chromebooks are cheap, easy to configure en masse through Google Workspace, and sandboxed so students can't accidentally touch critical system files or break the OS.
* **Why Sandboxes Backfire:** Shielding students from ever making mistakes prevents them from learning real digital hygiene. I learned the hard way—having to wipe my own PC clean after trying to install a pirated copy of Adobe Premiere Pro—and that single mistake taught me more about cybersecurity and system consequences than any sandboxed school laptop ever could.



---

## Nuance & Solutions: Security Without Surveillance

One of the biggest upgrades in moving to a blog format was the **Solutions** section. In a standard essay, solutions often get crammed into a dense concluding paragraph; on the site, using clean bullet points and short descriptions let me answer practical questions directly without overcomplicating the message.

The goal was never to argue against *all* school IT management—it's about drawing a clear line between **basic safety** and **Big Brother overreach**:

| **Reasonable IT Safeguards** | **Invasive Surveillance (Where to Draw the Line)** |
| --- | --- |
| Basic web filtering that blocks genuinely harmful or inappropriate sites. | Watching live student screens and open tabs without warning. |
| Anti-theft location tracking activated **only** after a student files a missing-device report. | Secretly activating webcams or tracking devices at home without consent. |
| Investing district budgets into durable Windows or macOS laptops that teach real OS navigation. | Buying disposable 4GB RAM Chromebooks that frustrate students into hating technology.

 |

As the saying goes, **a strict parent creates sneaky kids**—no matter how aggressively schools lock down or spy on devices, students will always hunt for loopholes. Less invasive educational technology builds trust instead of fear.

---

## Why a Website Beats a Standard Essay

> [!IMPORTANT]
> **Core Takeaway:** Standard papers tell you what to think through rigid formatting rules; an interactive website lets you *experience* the argument visually.
> 
> 

Writing a traditional academic essay often feels restrictive because you are boxed into strict paragraph structures, page limits, and plain text. Treating a webpage as a blank canvas allowed me to communicate my message on a completely different level:

| **Standard Academic Paper** | **Interactive Blog Website (`Stop The Spy`)** |
| --- | --- |
| Relies purely on walls of text to explain digital tracking. | Uses **tables, parody ads, and mock tweets** to mirror real internet culture. |
| Forces a single linear reading path. | Lets readers **skim summaries, watch embedded clips, or dive into full sources**. |
| Solutions often read like dense, theoretical paragraphs. | Presents **actionable privacy tips** in clean, digestible sections that directly answer reader questions. |
| Capped by rigid formatting rules and page limits. | Acts as an open canvas where visuals and interactivity carry half the message.



Ultimately, building this site pushed me to combine technical coding skills with persuasive storytelling—proving that visuals and interactivity can say far more than a standard essay ever could. I feel like once again I proved myself by doing this on this semi-visual page rather than just pure words and strict format. Anywayss thats all for this yapping document. Cyaa ( ´ ω ` )ノﾞ

---
<pre>
     へ  ♡       
  ૮ > <) 
  / ⁻៸ |                                                                                      
乀(ˍ,ل ل  .✦ ݁˖
</pre>

Angel,

November 27, 2026
