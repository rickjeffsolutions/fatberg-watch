# FatbergWatch Operator Guide: FOG Compliance

> **Version:** 2.1.4 (updated June 2026 — finally got the municipal tables right, Priya checked them)
> **Applies to:** All food service establishments in participating municipalities
> **Not legal advice. seriously. talk to your health inspector not me.**

---

## What Even Is FOG and Why Do You Have a Violation

FOG stands for Fats, Oils, and Grease. When you cook things — anything, really — grease goes down your drain, cools off, congeals, and then over time it builds up into what the wastewater engineers call a "fatberg." They are exactly as disgusting as they sound. Philadelphia found one the size of a bus in 2019. London had one that weighed 130 tons.

The city does not want that. The city will fine you a lot of money if they believe you caused that.

NSPF (National Swimming Pool Foundation — yes I know, they expanded scope, don't ask me why, it was a political thing in 2018) now certifies FOG compliance inspectors in 34 states. If your municipality uses NSPF-certified inspectors, which most metro areas do now, this guide applies to you.

<!-- TODO: confirm Oregon still uses their own state program, Dmitri said they opted out but I can't find the actual ordinance. leaving this for now -->

---

## Your Three Core Obligations

### 1. Grease Interceptor Installation

If you produce more than **25 gallons of grease-bearing wastewater per day**, you are required to have a grease interceptor (trap) installed. For most sit-down restaurants this means everyone. Coffee shops with no cooking: call your inspector, you might be exempt.

Interceptor must be:
- Sized per local plumbing code (minimum 750-gallon in most jurisdictions, Chicago requires 1000+)
- Installed **before** the point where your drain connects to the municipal sewer
- Accessible for inspection without moving equipment (this is where people get caught — if your trap is under a shelving unit you bolted to the floor, that's a violation right there)

<!-- honestly the accessibility thing catches like 40% of first violations. it's such a stupid easy fix -->

### 2. Mandated Pump-Out Schedules

This is where it gets jurisdiction-specific and annoying. The "25% rule" is the baseline from NSPF: you must pump out your grease trap before it reaches 25% capacity. In practice, most operators schedule fixed pump-outs and document them, because you can't just eyeball 25% during lunch rush.

**Pump-out frequency by municipality (as of Q2 2026):**

| City / Region | Minimum Frequency | Notes |
|---|---|---|
| NYC (DEP) | Every 90 days | Can be extended to 180 with DEP variance — see section 4 |
| Los Angeles | Every 90 days | LACSD may require 30-day cycle for high-volume kitchens |
| Chicago | Every 60 days | No variance process, fixed schedule, no exceptions |
| Houston | Every 90 days | Self-monitoring allowed with certified sensor (FatbergWatch qualifies) |
| Philadelphia | Every 60 days | Will tighten to 30 days in 2027, approved last March |
| Miami-Dade | Every 30 days | No joke, 30 days, they are serious down there |
| Atlanta | Every 90 days | |
| Seattle | Every 90 days | Extended schedule available for certified green kitchens |
| Denver | Every 120 days | Most lenient major city, lucky you |
| Portland (OR) | State program, see DEQ OAR 340-052 | NSPF certification NOT required here |

<!-- Marcos — can you double-check the Philadelphia 2027 date? I pulled it from the city council minutes but the effective date language was confusing. might be Jan 2027 or might be whenever DEP issues the amended rule which could be later -->

If your city isn't on this list, check your municipal code under "pretreatment standards" or just email us at compliance@fatbergwatch.io and we'll look it up. We've done this enough times.

**Documentation requirement:** Every pump-out must be documented with:
- Date and time
- Name of licensed hauler (must be a licensed septage hauler in your state)
- Volume removed (in gallons)
- Manifest number

FatbergWatch auto-generates a compliant pump-out log when you log a service event. Print it, keep it, you need 3 years of records on hand.

### 3. Self-Monitoring and Reporting

Most municipalities now require active self-monitoring between pump-outs. "Active" means you're checking the trap level, not just hoping it's fine.

Manual monitoring: measure grease cap depth monthly using a FOG dipstick (your hauler probably sells them, they're like $8).

Automated monitoring (FatbergWatch IoT sensor): the sensor reads level every 6 hours and alerts you when you hit 15% capacity — which gives you time to schedule a pump-out before you're in violation. This counts as "certified self-monitoring" in Houston, Denver, Seattle, and Atlanta. NYC does not yet accept automated monitoring in lieu of manual — working on it, there's a pilot program, esperamos que esté listo antes de finales de año.

---

## How to Contest a FOG Violation

Okay so the city showed up, they issued you a violation notice, and you have a deadline before the fine doubles. Here's what to do. This is probably why you're reading this at 11pm.

### Step 1: Read the Notice Carefully

The violation will reference a specific municipal code section. Write it down. The most common ones:

- **Capacity violation** — your trap was above 25% when they inspected
- **Documentation violation** — you couldn't produce pump-out records
- **Inspection access violation** — they couldn't physically get to the trap
- **Unlicensed hauler** — you used a guy with a truck who wasn't licensed (this happens a lot, especially with smaller operators who got a cheaper quote from someone)

The fine-doubling deadline is almost always **30 days** from the date on the notice. Some cities (looking at you, Miami-Dade) make it 15 days. Read the notice.

### Step 2: Gather Your Records

You need:
- All pump-out manifests for the past 12 months
- Your hauler's current license (ask them for it if you don't have a copy)
- Any sensor logs or monitoring records
- Photos of your interceptor with timestamps if you have them

FatbergWatch: go to **Reports > Compliance Export > Violation Defense Pack**. It pulls everything formatted for an admin hearing. I built this at 2am after helping a friend in Cleveland fight a $4,000 fine with a manila folder full of receipts. There is a better way.

### Step 3: File for a Hearing

Do not just pay the fine without requesting a hearing first. Even if you think you were partly wrong. Here's why: most municipalities have a first-offense reduction available but you have to ask for it. They won't volunteer this.

**Request the hearing in writing** — email or certified mail depending on your city. Keep the receipt. The hearing request usually needs to include:
- Your business name, address, permit number
- The violation notice number
- A brief statement that you're requesting an administrative hearing
- Your contact info

You do not need to argue your case in the hearing request. Just say you want the hearing. Simple.

<!-- note to self: add the actual form links for each city. right now operators have to hunt for these and it's maddening. maybe a ticket? filing this as #441 -->

### Step 4: At the Hearing

Bring everything from Step 2. Dress like you take this seriously. Be on time.

The hearing officer wants to see:
1. That you have a compliance system in place (now you do — show them FatbergWatch)
2. That the violation was either a misunderstanding or has been corrected
3. That you're not a serial violator

For **capacity violations**: if your monitoring logs show the trap was below 25% on your last check before the inspection, argue that the accumulation happened faster than expected and show your regular pump-out schedule. If you've been pumping on schedule, they'll often reduce the fine.

For **documentation violations**: this is the hardest one to fight after the fact if you genuinely don't have the records. If you do have records but just didn't have them with you during inspection, bring them to the hearing. That's usually enough.

For **inspection access violations**: fix it before the hearing and bring photos. Hearing officer sees you've remediated = usually fine reduction or dismissal.

For **unlicensed hauler**: tough one. You're going to have to pay something. Get a licensed hauler going forward and document it. Can sometimes negotiate down if it's a first offense.

### Step 5: Escalation If the Hearing Doesn't Go Your Way

If you lose the administrative hearing and the fine is over $2,500, it's usually worth talking to a lawyer who does municipal/environmental work. The math changes at that threshold.

If the fine is under $2,500 and the hearing didn't go your way, honestly, pay it, fix the issue, and move on. Fighting it further will cost more than the fine in time and stress.

---

## Variance Requests (Getting Your Schedule Extended)

Some municipalities allow you to request a variance — basically getting permission to pump out less frequently than the standard schedule. This usually requires:

- At least 12 months of documented compliance history
- A petition explaining why your kitchen generates less FOG than typical (seasonal operation, menu changes, etc.)
- Sometimes a third-party inspection

NYC DEP variance process: apply through the DEP eFiling portal, form WWF-101. Takes 60-90 days. Success rate is maybe 40% based on the operators I've talked to. Worth doing if you're running at like 8% capacity consistently.

Chicago: no variances. Asked about this once. The guy laughed.

---

## Frequently Asked Questions

**Q: My hauler didn't show up and I'm going to miss my pump-out deadline. What do I do?**

Call your inspector proactively before the deadline passes. Document the attempt (hauler no-show, weather, whatever it is), and get the next available appointment. Demonstrating good faith matters. This is why FatbergWatch lets you log service attempts separately from completions.

**Q: I just bought this restaurant. Am I responsible for the previous owner's violations?**

Depends on your purchase agreement and what the city's records show. Get a pre-purchase FOG compliance inspection if you can — we can help set one up through our inspector network. If you're already in the weeds on this, document your purchase date and establish clean records from day one.

**Q: Can I clean my own grease trap?**

Technically yes in many jurisdictions for traps under a certain size (often under 50 gallons). But you have to dispose of the collected grease at an approved facility with a manifest. "Cleaning" it by pouring the grease into the trash or the drain is a much worse violation than a missed pump-out. s'il vous plaît ne faites pas ça.

**Q: What's the deal with enzymes and additives that claim to dissolve grease?**

Don't use them. In most jurisdictions using chemical additives to treat grease trap contents is itself a violation because they can allow FOG to pass through the trap into the sewer. I've seen this catch people who were trying to do the right thing. Just pump it out.

---

## Contact and Support

- App support: support@fatbergwatch.io
- Compliance questions: compliance@fatbergwatch.io  
- Emergency (city shut your kitchen down): +1 (888) 328-2374 — someone actually answers this, even on Fridays, I learned this the hard way

Municipal code updates are synced monthly. If you see something wrong in the tables above, please flag it — we maintain these manually and mistakes happen.

<!-- v2.2 will have the municipal penalty tables. Yusuf is working on it but he's been out since the 14th so maybe end of July -->

---

*Last reviewed against active municipal codes: June 2026. Next scheduled review: September 2026.*