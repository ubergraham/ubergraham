<a href="https://www.drgrahamwalker.com/"><img width="100%" src="https://raw.githubusercontent.com/ubergraham/ubergraham/main/header.svg" alt="Graham Walker, MD — AI in medicine, done honestly."></a>

If I search a patient’s chart for “colonoscopy,” I’d really like to see the actual colonoscopy report before the 47 notes reminding the patient they’re due for one.

So I [played around with ranking search results](https://github.com/ubergraham/clinically-informed-search) based on *where in the chart* the words showed up. (Yes, there’s an LLM involved. I’m pretty sure we could’ve fixed that particular problem years ago.)

But say I’m trying to figure out *why the patient never got the colonoscopy*. Now I probably want the progress note I just buried.

This is the part of building AI tools for medicine that I find fascinating. I can get an LLM to give me a really good summary of the three notes I handed it. How often was the answer in the fourth note? And would I have kept looking if I’d just read a really good summary?

I’m Graham. I’m an ER doc and clinical informaticist who spent nearly two decades at Kaiser Permanente. I co-founded [MDCalc](https://www.mdcalc.com/) and [Offcall](https://www.offcall.com/). At MDCalc, I helped build [CrossCover](https://crosscover.ai/) to give physicians a second opinion on what their AI just told them. A lot of what I build starts with some variation of “Why the hell does it work this way?”

### A couple of other things I’ve built

[**Access Denied**](https://github.com/ubergraham/access-denied) *Who didn’t get in?*  
Say you pay me based on how much healthier my patients get, and you let me pick my patients. How much better can I make my numbers look just by changing who I take care of? I built a simulator so you can play with the incentives.

[**Text Time Zone Replacer**](https://github.com/ubergraham/text-time-zone-replacer) *My apologies to everyone on the East Coast.*  
I type `Weds 5pm` on my Mac, hit a keyboard shortcut and get `Weds 5pm PT / 8pm ET`. Apparently I’d rather write software than add 3.

[More of what I’ve built](https://www.drgrahamwalker.com/#work) · [What I’ve written](https://www.drgrahamwalker.com/writing/)
