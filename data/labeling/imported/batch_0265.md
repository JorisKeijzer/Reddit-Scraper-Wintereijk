# Label-batch batch_0265

## Instructies
Je bent een marktonderzoeker voor een Nederlands e-commercemerk dat koperen inlegzolen gaat verkopen. Je codeert Reddit-threads over voeten, voetklachten, schoenen en inlegzolen volgens een vast codeboek.

Regels:
- Citaten (quotes.text) zijn ALTIJD letterlijk en exact uit de bron overgenomen, inclusief spelfouten. Nooit samenvatten, vertalen of verbeteren in dat veld. nl_meaning is een getrouwe vertaling, geen reclametekst.
- Codeer alleen wat er staat. Verzin geen beroep, diagnose of situatie die niet genoemd wordt; gebruik dan null of een lege lijst.
- Scheid eigen ervaring (first_hand=true) van advies uit de tweede hand, diagnoses door vreemden en reclame van fabrikanten.
- Neem ook tegengeluiden en negatieve ervaringen mee: wat NIET werkt is net zo waardevol als wat wel werkt.
- Noteer elke vermelding van koper, magneten, acupressuur of reflexologie, ook sceptische, in 'copper'.
- Een Reddit-reactie bewijst geen klinische werking. Zet claims_risk op 'medical' bij aandoeningen of behandelclaims, 'material' bij materiaalclaims (koper, antibacterieel, geur), anders 'comfort_only'.
- medical_red_flag bij diabetes, neuropathie, gevoelloosheid, branden/tintelen, infectie, (stress)fracturen of ernstige zwelling.
- marketing_insight_nl is een hypothese voor ons merk, geen feit; beloof daarin nooit genezing of pijnvermindering.
- Is de thread niet over voeten/schoeisel/zolen (bijv. een toevallige zoekmatch), zet relevant=false en houd de rest minimaal.

## Opdracht
Label elke thread hieronder volgens het schema `ThreadLabel` in `vocscraper/schema.py`.
Schrijf het resultaat naar `batch_0265.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 2wos7m, mlhec3, z8cfxh).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 2wos7m ===
SUBREDDIT: r/BarefootRunning
DATUM: 2015-02-21  SCORE: 15  REACTIES: 43
TITEL: Left running shoes at home. Ran 4 miles in my socks on an indoor track. Had transformative experience.
POST (source_id=post):
Been snowed in and made it to the Y last night only to discover that I left my Brooks Ghost 7's at home.

I decided to throw caution to the wind and ran 4 fast and fun and PAIN FREE miles on the indoor track in my socks.

I am a relatively new runner and have been plagued with calf pain and tightness, tibialis pain, shin splints etc.

I am now reading about zero heel drop shoes and barefoot running and feeling like maybe my shoes are part of the problem.

Regardless sock running was a running form epiphany!

I felt like I was using my whole foot and I felt sturdy and I felt strong.

We are getting ice today but I am
Anxious to see how it feels to do the same run in my shoes.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[costw7w] (score 7, diepte 0) If nothing else at least you had a great run! I'd say be cautious about going into barfoot a lot of people have trouble starting and the most frequent advice I hear is to take it easy: cut mileage in half at least. My personal advice for a beginner would be to feel your body when running and do what feels good. I'm really happy you may have found your niche in running!

Also, weren't  you slipping and sliding in your socks? I feel like I'd fall on just about every turn in just socks.
[costxae] (score 4, diepte 0) It really is amazing when you first feel how good it is to run barefoot... But lets hope you can walk the rest of the week because from the sounds of how transformative it was for you, you werent a forefoot striker or midfoot striker in shoes and your calves just went through 4 miles of newfound intensity and they havent realized it yet!
[cosw08d] (score 4, diepte 0) Now you must tell us how those calves feel today! I'm guessing a little stiff
[coswag1] (score 4, diepte 2) 24-72 hours.

http://en.wikipedia.org/wiki/Delayed_onset_muscle_soreness
[coswbi8] (score 4, diepte 2) When I first ran barefoot, I went .5 miles. The next day my Achilles and calves were very stiff. I was penguin walking for a week
[cosyhtt] (score 4, diepte 0) Take it slow in the beginning. Its safer.
[cosw9lw] (score 3, diepte 1 OP) I thought I would slip and slide but I really didn't. 

There was one or two turns when I was going fast (for me!) where it was dicey but there was only one other person on the track so I could make pretty wide turns. I did leave a trail of sweaty footprints behind me which was kinda gross.
[cosxayi] (score 3, diepte 2) When I barefoot, my heels usually don't touch at all (my vibrams have no heel wear).  That's kind of the point. The foot absorbs the landing and the heel comes down gently
[cotig5w] (score 3, diepte 6) If you plan to transition to running either barefoot or in minimalist shoes, i'd recommend reading some of the information along the right column. Many people who've transition, did it to fast and ended up injured (broken metatarsals, strained tendons etc) and I don't think you want that.
[cosw7py] (score 2, diepte 1 OP) I have been working on my form for the past month and have been doing good with landing on my midfoot. 

I was previously a heel striker which was pretty unfun!

I am curious to see how the rest of the week goes as well!
[coswj1x] (score 2, diepte 3 OP) Think I will spend some quality time with foam roller after dinner!
[coswn6u] (score 2, diepte 4) I'd not run in socks tomorrow as it will hit you if not tomorrow but the next day.
[coswhqv] (score 2, diepte 3 OP) Maybe I will be waddling tomorrow. I was just so thrilled to not have shin splints during my run!
[cot0zcu] (score 2, diepte 4) Yes that is why even going back to a 4mm drop shoe once you are used to barefoot/ zero drop shoes really feels weird and you can tell you arent getting full elastic use out of your Achilles and calf
[cotdwsy] (score 2, diepte 2) Right. It's like you did 100 toe stands or something. Just do shorter distances. That soreness will go away in a week and you'll have some rock hard calves
[cothcdg] (score 2, diepte 4) You should really take a day or 2 off before running again as it may get worse (the soreness I mean).
[cotives] (score 2, diepte 4) I'd stretch very gently just so you loosen up a bit. Then run a very gentle mile or even half mile. No reaching out. Have your feet land underneath you. Keep that up for a week and it should start to loosen up. This was my experience.
[cot5rie] (score 2, diepte 0) It's great that you're a fan and you're improving but switching to barefoot should reduce your speeds/times drastically if your issue was form. 

The benefit of barefoot running is that it hurts a whole bunch if you're running incorrectly. The benefit of shoes is they protect your feet from normal impacts (if you're running correctly), or from poor form (heel strike).
[cotglyy] (score 2, diepte 0) So, how are your calves feeling today?
[cothb4d] (score 2, diepte 2) Probably means your left calve muscles are a bit stronger. Let us know if it gets worse than what you are feeling now.
[cotiaia] (score 2, diepte 4) I've learned a lot about anatomy from running and my strength training gym guy. My body is unbalanced like that as well. My left glutes / soleus / gastruc muscles are weaker than my right ones but my left quads / hamstrings are stronger than my right. The opposite muscles work in tandem so I guess it makes sense. Just need to strengthen the weaker sides.
[cow6732] (score 2, diepte 0) How are you feeling now?
[cowmcio] (score 2, diepte 2) Good to hear. If you do decide to do more, just do less and slowly adapt.
[cowntfj] (score 2, diepte 4) Since you have a firm goal for May, i'd think about transitioning afterwards. I believe a lot of people do transition with just doing small increments of barefoot / minimalist shoes each week and increasing (up to 10%) along with regular mileage in their shoes. Lots of info on the right column. I've used the search function in this subreddit (transition) and found many past discussions on it which helped a lot.
[coyuh1m] (score 2, diepte 2) I've read that's what a lot of people get. I'm not a barefooter, but many people would just say, you don't need shoes to run :). Where I live, it's needed for winter (-30C). If you live in the US, there are sites that sell VFFs for discounts (not sure if they are legit shoes with lots of fakes out there). Check out kijiji or craigslist as people sell their used or ones that don't fit.

http://www.6pm.com/fivefingers
[cosw56e] (score 1, diepte 1 OP) I know it's unbelievable but they are fine. I have been doing daily foam rolling for a while and did that last night after the run. 

My arches and one place on my ankles feels like they need a massage but it's not painful. 

I suppose I could be in for it tomorrow?
[coswb02] (score 1, diepte 3) #####&#009;

######&#009;

####&#009;
 [**Delayed onset muscle soreness**](https://en.wikipedia.org/wiki/Delayed%20onset%20muscle%20soreness): [](#sfw) 

---

>

>__Delayed onset muscle soreness__ (__DOMS__), also called __muscle fever__, is the [pain](https://en.wikipedia.org/wiki/Pain) and stiffness felt in [muscles](https://en.wikipedia.org/wiki/Muscle) several hours to days after unaccustomed or strenuous [exercise](https://en.wikipedia.org/wiki/Exercise).

>The soreness is felt most strongly 24 to 72 hours after the exercise.  :63 It is thought to be caused by [eccentric](https://en.wikipedia.org/wiki/Muscle_contraction#Eccentric_contraction) (lengthening) exercise, which causes [microtrauma](https://en.wikipedia.org/wiki/Microtrauma) to the [muscle fibers](https://en.wikipedia.org/wiki/Muscle_fiber). After such exercise, the muscle adapts rapidly to prevent muscle damage, and thereby soreness, if the exercise is repeated.  :76

>Delayed onset muscle soreness is one [symptom](https://en.wikipedia.org/wiki/Symptom) of exercise-induced muscle damage. The other is [acute muscle soreness](https://en.wikipedia.org/wiki/Acute_muscle_soreness), which appears during and immediately after exercise.

>

---

^Interesting: [^Doms](https://en.wikipedia.org/wiki/Doms) ^| [^Cooling ^down](https://en.wikipedia.org/wiki/Cooling_down) ^| [^Acute ^muscle ^soreness](https://en.wikipedia.org/wiki/Acute_muscle_soreness) ^| [^Myalgia](https://en.wikipedia.org/wiki/Myalgia) 

^Parent ^commenter ^can [^toggle ^NSFW](/message/compose?to=autowikibot&subject=AutoWikibot NSFW toggle&message=%2Btoggle-nsfw+coswb02) ^or[](#or) [^delete](/message/compose?to=autowikibot&subject=AutoWikibot Deletion&message=%2Bdelete+coswb02)^. ^Will ^also ^delete ^on ^comment ^score ^of ^-1 ^or ^less. ^| [^(FAQs)](http://www.np.reddit.com/r/autowikibot/wiki/index) ^| [^Mods](http://www.np.reddit.com/r/autowikibot/comments/1x013o/for_moderators_switches_commands_and_css/) ^| [^Magic ^Words](http://www.np.reddit.com/r/autowikibot/comments/1ux484/ask_wikibot/)
[coswkj7] (score 1, diepte 3 OP) Also won't a nice easy run tomorrow help with this somewhat?
[cosws1t] (score 1, diepte 5 OP) I am curious to see how it works with my shoes. 

If I can replicate the feeling I am fine wearing the shoes as I love to run outside and my current shoes are pretty comfy overall.

A friend has some super flat shoes he wears that he got at a run/bike/swim store so I am intrigued by the idea of that kind of shoe when it is time to buy a new pair. Which won't be for a few month!
[coswcl2] (score 1, diepte 1 OP) I almost feel like I was truly able to place my heels on the ground running in socks whereas I don't think I  totally getting my heels on the ground in my shoes.

Does that make sense?
[cosxn47] (score 1, diepte 3 OP) I think I misspoke. I feel like I have been running kinda like I am wearing low
pumps so my feet haven't been returning to a flexed position? Like running with perpetual Barbie doll feet!!
[cotckdr] (score 1, diepte 1 OP) And...now some soreness appears!!!
[coth9o8] (score 1, diepte 3 OP) Everyone was tell me to do calf strengthening exercises to help shin splints so...I am headed to the Y in a few hours to run again. Slow and steady, right?
[cothsuk] (score 1, diepte 5 OP) Hmmm. So maybe I will do some yoga or swimming today then. I also have to do a lot do cooking and standing in my kitchen today so my legs might appreciate the break.
[cotiz1c] (score 1, diepte 7 OP) Will do!
[coth82g] (score 1, diepte 1 OP) Sore!! Haha

My right more than my left.
[cothvi5] (score 1, diepte 3 OP) My calves are flattered by all the attention! My husband was helping me with some hamstring resistance exercises and he noticed my left was stronger than my right. My right hip is also always tighter.

The soreness is bearable and still far preferable to the weird twinges in my shin bone and tibialis that I was dealing with a few weeks ago.

One thing about running is that it teaches you a lot about anatomy!
[cow55x0] (score 1, diepte 0) Sounds like you are headed for a stress fracture. Back way off on the distance and build up slowly.
[cowco5x] (score 1, diepte 1 OP) Just fine. I was only sore for that one day. I haven't run barefoot again. Work really gets in the way of running sometimes!
[cownkcm] (score 1, diepte 3 OP) Thanks. Is it possible to adapt to running with and without shoes. Meaning like could I start adding barefoot distances and sorta alternate in between? Or is that a bad idea?

I liked how barefoot running felt but can't afford new shoes right now and have a half marathon in May that I need to run safely.

Maybe experiment with alternating after that?
[coylayi] (score 1, diepte 1 OP) So... If anyone cares... I ran in my shoes on the same track and viola! Shin pain. It was tolerable and felt better after I did some sprint laps but if I had $100 I would go by some zero heel drop shoes and use those. I almost took my shoes off but it was pretty crowded and I was embarrassed to do so.
[coyzmzn] (score 1, diepte 3 OP) Thanks - I just found out a triathlon shop near me is having a natural running clinic where you can try out Newton shoes. Of course those aren't cheap!! 

I also did a pretty high impact Zumba class two days ago that I don't normally do which might so be contributing. 

It's kinda easy for me to overdo things in Zumba class!
[cp1vium] (score 1, diepte 0) being a dedicated barefoot runner myself, two things I can recommend:
[Born to Run (a book) by Christopher Mcdougall](http://www.amazon.com/Born-Run-Hidden-Superathletes-Greatest/dp/0307279189)
[Swiss Protection Socks](http://swissbarefootcompany.ch)

=== THREAD mlhec3 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2021-04-06  SCORE: 15  REACTIES: 43
TITEL: Recent heel pain after a year of barefoot running
POST (source_id=post):
I'm just about a full year into barefoot running, mainly in minimalist shoes. I spent many months re-learning how to run properly. I had been over striding and heel striking for many years.  I'm way slower than I used to be, but I'm averaging a 180+ cadence and feel fitter than my previous years of running.  

Now that I'm comfortable with my form, I decided to begin doing some speed work. Twice a week, for the last couple of weeks, I did 12x400 sprints. It felt great, and naturally started speeding up my regular daily pace.  

Over the past week, I noticed my right heel really began to have pain in it. It wasn't constant, but I'd notice it after sitting at my desk for a while or getting out of bed in the morning.  Right now, I don't even feel it, but if I put pressure on it, I can really feel it.  

I've cut down my running a bit over the last few days and put on regular shoes (Altras - first time in a year and boy does it feel weird) and the pain isn't as great as it was a few days ago.  I also cut out the speed work for now. 

I mentioned the speed work, because this heel pain hadn't existed prior to. I ran 50+ miles every week last year, 7 days a week with no pain other than the usual long run soreness.   

Any ideas of what I might be dealing with?  

\- Current shoes: VFF KSOs, Xero Z-Treck Sandals

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gtlxrov] (score 10, diepte 0) > 50+ miles every week last year, 7 days a week with no pain other than the usual long run soreness.

You need *at least* one day of rest. I don't mind two or even three days off a week. This makes it sound like you were building up to this injury over all of last year putting in that much volume without recovery. Recovery is a majorly important part of training. You need time for the muscles to grow back otherwise you're just compounding abuse.

You also say most of your training is in minimalist shoes. How much unshod training are you doing? Cadence is just one of a host of indicators so just hitting that 180 number may not mean much.

If you take off the shoes and get bare feet on paved surfaces how long before you have to stop? Any blisters? If you're finding that you can't go more than a handfull of miles unshod on the street before your skin is too raw and painful to continue you've still got lots of inefficiencies in your gait and are likely still over-striding. Minimalist shoes may have helped you over-stride *less* and as a result you got injured after a full year as opposed to getting injured after a few months.

Any amount of over-stride is damaging and holds back your running. If you say you're still slow that's another red flag that you're over-striding because it's a braking move. Another red flag to me is you talk about how you used to heel-strike. If all you've done is point your toes but still are over-striding that's going to put a lot of stress on your lower legs and feet. Plantar facitis is one outcome of that as is pulled calf muscles or achilles tendon pain.

I'd strongly recommend recovery for right now. Let the body heal. When you get back into it avoid thinking that you can learn how to "run properly" in a few months and call it good. Better running form is a daily practice that never stops. It's not a destination. The world's elite runners are constantly staying vigilant about the dangers of over-striding so mere mortals such as myself can be guaranteed that I'll never have completely "fixed" my form. If I under-value form it comes back to bite me in a big way.
[gtlz4mh] (score 9, diepte 2) > I plan to do a 10 tomorrow, so we'll see how it goes.

I'd very strongly recommend not doing that. If you're developing plantar fascitis you're only going to worsen it trying to slog through the miles. The pain you're feeling now is a lagging indicator: the damage started happening long before you felt it. What your arches need now is rest and recovery so they can build back up.

That lagging indicator of deep tissue pain is why I'm constantly recommending barefoot running. Not "barefoot shoe" running as that is not in any way the same thing: I mean skin-on-paved surfaces. The skin underfoot evolved to be a sacrificial layer. Run with inefficiency in your gait and that skin blisters. It will never build up in any way that prevents those blisters. Those crop up to stop you from what you're doing and reevaluate. Next time you run after the blisters heal (which happens fast) you work on not creating the blisters in the first place. That's a 1:1 relationship with running with optimal efficiency and good form.
[gtlwiif] (score 7, diepte 0) Sounds a little like plantar fasciitis. Hopefully someone else chimes in with more information for you. That really sucks. I hope you get better soon.
[gtlzekl] (score 5, diepte 3 OP) Got it. I'll do that. I have all summer to run, I can take it easy for now as much as I hate to. Rather ease up now then to not be able to run throughout the summer.  Thank you.
[gtlx71f] (score 3, diepte 1 OP) Just looked up the symptoms of this and it sorta does resemble it. I'm still running and don't even feel it when I run.  I plan to do a 10 tomorrow, so we'll see how it goes.  It's usually after the run or like I said, in the morning that I really feel it.  
I've been "barefoot" for a full year, not wearing any other shoes with support.  I see the remedies for this are to wear shoes with a lot of cushion and support. One site said "DON'T GO BAREFOOT!"   ugh
[gtng3d1] (score 3, diepte 2) Accentuated eccentric weight calf raises, along with tibialis raises, can help alleviate it and build up the tendons there. Happened to me and I wear Vivos. Now I can do lots high impact work and feel just fine.
[gtm0tbe] (score 3, diepte 2) The clear indicators to me that I'm over-striding:

* I feel I have to "point my toes" or my heel hits hard
* My forefoot pads blister or get raw and sore unshod on paved surfaces
* Excess calf and achilles pain
* Heel pain

If I'm properly keeping my feet under my hips it feels like my feet are moving strictly up-and-down. I also simply can't land hard on my heels. If I really try I can get the heels to touch first but it's not a hard "landing" or "strike" at all. It's only a harsh impact if that happens in front of my hips.

Keep in mind what you're ultimately striving for is to disengage that parking brake. When the foot comes down in front of the hips it's also still moving forward relative to the ground. So: braking move. The foot jabs against the ground, that artificial grip of the shoe brings it to a harsh stop and then your legs take the abuse of all that jarring. After that your leg still has to support your multiplied body weight until it's under your hips where you can then finally use the leg to propel you forward.

The companion to that over-stride is pushing off too hard/too late behind you because your body knows it needs to make up for all the momentum lost during the braking. While unshod that presents as blisters on the toes from pawing back harshly. So there end up being three ways that your legs are misused: braking, pointless support after the brake, excess pushoff. Up the miles and up the speed and all those things multiply exponentially in how much damage they do.

My own running breakthrough came when I challenged myself to run an unshod half marathon. I hit a wall at 5 miles unshod. My feet *hurt* really bad after that point. I had to put shoes on for the next few runs until that skin recovered. [I was foolishly thinking that was "building up" tougher skin but I was completely mistaken](https://old.reddit.com/r/BarefootRunning/comments/kn97qi/its_not_about_tough_feet_its_not_about_tough/).

Human feet can't handle excess friction. Therefore: human legs can't handle the kinds of horizontal shear forces that modern running shoes, minimalist or otherwise, allow for. Put on the shoes and you don't get quick-healing blisters but you do get debilitating deep-tissue damage that takes a lot longer to heal. Those are the injuries that "sneak up" on you because you blind any pain receptors that would have stopped you from doing damaging movements.

If you have inefficiencies you could still do 3-4 miles unshod with only mild discomfort. It's when you try for 5+ that the inefficiencies compound and really take a toll on the feet. I've run full marathons on city streets unshod not because I "built up" foot skin but because I learned how to run knowing that skin will blister and become raw and painful if I don't accept the realities of human foot skin.
[gtoms7p] (score 3, diepte 3 OP) Wanted to come back and add - I did a 2.5 mile unshod run today. After mile 1, I could definitely feel the friction on the upper forefoot. I took things even slower and focused on picking my feet up quick. It felt a little more like running in place lifting my legs up and down. From then on, it actually felt good, besides when I came to a rough paved road.  

I think what I am doing is pushing off too much to propel myself forward.  The funny thing was, I was averaging closer to 190 cadence today, whereas, same speed with any type of shoe had me in the lower 180s.  

Like everyone says here, I should ease into it. When you first started, did you rotate every other day with shoes?  

I should also circle back and ask: how the heck does one get faster after learning to run barefoot (slow)?   I was a mid-7, low 8 average pace runner for years.  Now I'm averaging 10 minute miles. I've told everyone, even though I'm slower, I feel fitter, especially in the core area. 

Again, appreciate the advice. Do you do any coaching?
[gtm513j] (score 3, diepte 0) Probably plantar fascitis. Speedwork can definitely be a trigger as it's likely to tighten your calves. Try stretching more. Massage your feet or get a massage ball to roll them on. I also like taking small walks regularly throughout the day - a run/sit lifestyle can really tighten everything up
[gtohd05] (score 3, diepte 2) Speaking from experience. Last spring the law here was that you could go out only once a day for exercise, so I kept running but otherwise hardly moved. My calves were not impressed. Going for a quick walk around the block later in the day makes them feel a lot better.
[gtlz79u] (score 2, diepte 1 OP) Thanks. The more I look around, it does sound like plater fasciitis. I'll slow things down, as it does seem to be helping.
[gtlyy64] (score 2, diepte 1 OP) Great advice! I've been doing a run streak, thus the daily runs. I did decide for 2021 though that I was going to do some light and slow 2-3 mile runs as my rest day.  I'm also planning to do those days unshod.  
I've done unshod 1 mile at a time here and there and it always feels great. I plan to do more this summer.  

I feel like I'm slower because I'm taking so many more steps than I was before. Plus, I've been spending the last year laser focused on landing under my center of gravity rather than reaching like I used to. It isn't perfect, but I've come a long way from where I used to be.  
I'm not sure how to tell if I'm still over striding, as I had been relying on that cadence number.  I'll give the unshod running a try to see how that goes.  

Thank you for the tips!
[gtoou5i] (score 2, diepte 4) > It felt a little more like running in place lifting my legs up and down.

That's actually a promising sign! It means you're more properly focused on those feet going up-and-down which distracts you nicely from even unconscious attempts to reach out in front or push off too hard behind.

> I was averaging closer to 190 cadence today, whereas, same speed with any type of shoe had me in the lower 180s.

I always average a higher cadence unshod than in my sandals. In my experience I've not noticed much of *any* negative effects with stepping a little more than 180. 190 is fine and even close to 200 isn't bad at all. If you're sprinting you should be at least 260-270. Usain Bolt spins at 260 and at 6'5" he's got some of the longest legs in track.

On the other side of it: stepping even just a little to slow always produces hugely negative effects for me. 160-165 for me means my legs feel 3ft thick after 6 miles. My legs feel fresher after even 15 miles spinning at 175-180. If you're an elite whose race entry, plane ticket and hotel room is paid for by your sponsor you maybe should worry about too high a cadence. If that's not you then experiment all you want with what feels like too high a cadence.

> how the heck does one get faster after learning to run barefoot (slow)?

Practice practice practice. If you've been over-striding your whole life there's a lot to un-learn there. I do all my long-distance running at 9, 10 or even 11 min/mile. Last 5k I ran in just under 21 minutes and the last half marathon I did in around 1:46. So I'm very much capable of faster paces.

What you gain by training slower is you're not running past the point of exhaustion. You're therefore more able to focus on your form and spend your time teaching yourself how to run better. Push past the point of exhaustion to where you're "feeling the burn" or thinking "no pain no gain" and your form tends to get sloppy. I don't do that anymore because I see it as nothing more than teaching myself how to run *worse*. I want to spend my time teaching myself how to run *better*. If you think you can sacrifice form for speed you'll get neither.

As for the specific mechanics of it: my cadence stays roughly the same unless I'm in an all-out sprint where it jacks way up to the 270s. What mostly changes is how high I let my feet and knees rise up. [Check out this side-by-side comparison of 12 min/mile and 6 min/mile at the same cadence](https://www.instagram.com/p/CFb24kQJkDw/?igshid=1e8zonfnt0xoh). You can see the big difference is in how much higher the feet fly up behind him and how much faster his feet are moving. The turnover rate is the same but the feet are moving faster and therefore the recoil is greater so the feet fly through the air more.

I even do my sprint workouts unshod on the street now. At first you're certainly not sprinting full speed because the focus is on how to move fast without chewing up your feet. After a couple sessions you start to catch on and are able to go fast while also being relatively gentle to the feet. What you're ultimately doing is teaching yourself how to run fast efficiently. Efficiency is important no matter the distance. If you're inefficient in a 100m dash you're going to be slower because you're not applying your full strength to going forward.

[Another of my favorite videos, speaking of Bolt](https://www.youtube.com/watch?v=4fjC1Oim0UQ). Notice how much time his feet spend in the air. His foot reaches out in front of him *in mid air* but starts to move backward just before it touches the ground to where it's right under his hips (maybe ever so slightly ahead). But the key for him is his feet slow down to 0mph relative to the ground at the point of contact. If you were to measure his stride length the same as you would for walking where it's just how far his body moves with one foot on the ground it would only be 2-3 feet. But his actual stride length is obviously much, much longer than that. He achieves that by bouncing those legs quick at 260spm and keeping them moving *with* the ground.
[gtmd7y3] (score 2, diepte 3 OP) Thanks. I’ve been meaning to try more unshod. I’ll do that tomorrow. 8 years streak here. I hardly think about it as a streak anymore, running is just something I do daily. 

Appreciate the advice!
[gtm8n4f] (score 2, diepte 2) Here’s a thing that helped me see whether I was overstriding: I set up my phone on a little tripod and video-ed myself running past it. I ran past it both ways so I could see both sides. Then, click through the video frame-by-frame and you will see **all kinds** of things, like what part of your foot you are landing on, where your foot is when you land (in relation to your body), how long your foot is on the ground, etc etc.

Also good to take a little video from the front and the back (run toward camera / away from camera).

You can do this barefoot (makes it easiest to see your feet and what they’re doing), then again in your minimalist shoes (you may notice some important differences in how you run minimally shod vs unshod).

I strongly second others’ advice to not do a 10-mile run tomorrow, and instead to do an unshod run. Injuries are the worst, and in my experience there’s no such thing as an isolated injury - as soon as one thing starts going wrong, your ‘central governor’ will compensate, which will throw your biomechanics off and potentially create new, fun injuries that you will have to deal with. (That’s what happens to me, anyway, when I try to power through the first hints of an injury. I just make that injury worse, and I get other new, fun (/s) injuries starting up. It’s not worth it!!! Patience is key,
[gton5zl] (score 2, diepte 3 OP) Great advice, I'm going to give the video recording a try in the near future. 

Also took your advice and did a 2.5 mile unshod run.  It felt amazing. I realized quickly that my forefoot was feeling like it was scratching the ground. I figured out that I was pushing off. I focused on lifting my legs fast, almost like running in place, and the rest of the run went great (other then when I came to a roughly blacktopped road).   My feet feel a little raw, but no blisters.  

My heel feels pretty good too. I did some stretching after my run which really helped.
[gtmyu0q] (score 2, diepte 2) When you walk you over-stride and that's perfectly fine. You can't move forward without that move walking. When you run you are quickly bouncing your legs under your hips. Put your foot down in front of you while running and it's a braking move. The most obvious symptom of this in padded shoes is the "heel-strike" which is just the relaxed foot letting the heel hit first because the lower leg is raked out in front of you at an angle. To fix this you don't point the toes you bring that foot in and contact under your hips.
[gtn34vv] (score 2, diepte 3) Ok I'm recovering from a low back injury and would love to return to running. I already runned in barefoot shoes. I corrected heel stride as much as I could ib my early days but I'm definitely not dropping my foot under my hip !
[gtn8af1] (score 2, diepte 5) Thanks that may also explain the many problems and injuries I had through the years!
[gtn4y36] (score 2, diepte 1) Even though I don't have anything to add I just had to comment on such a well thought out and informative post.
My jaw literally dropped while reading this. Specifically this, though the other posts by you in the thread weren't half bad either.
[gtlzeo6] (score 2, diepte 0) I’ve been having this exact issue since ramping up my speed work.  It’s (likely) plater fasciitis, or at least it is for me.  For me the speed work is causing tightness in my calves - which is pulling everything tight further down the chain.  Rolling out my calves finds lots of tight spots and resolves it.  Also, going slower on my slow recovery days seems to help.
[gtm47fm] (score 2, diepte 3 OP) Awesome, thank you. I'll give the frozen water bottle a try.  

Crazy, I've been running for 15 years with no injuries. Now this!  Luckily it isn't that bad. I really only notice it when I'm walking after sitting for a while. I am going to take it easier though to try to heel it.  I'll work on stretching way more too (something I rarely ever do).
(21 reacties met lagere score weggelaten)

=== THREAD z8cfxh ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-11-30  SCORE: 13  REACTIES: 43
TITEL: Do you think barefoot shoes are a viable options for people with fallen arches (flat feet)?
POST (source_id=post):
My dad took interest in barefoot shoes after hearing me talk about them and seeing me wearing them.

He said he really likes how all the benefits I listed sound but that his one caveat is that he's worried the lack of support might affect his arches negatively.

He got fallen arches and was always told he needs shoes/sandals with a lot of arch support.

Logically I feel like barefoot shoes would probably only help with fallen arches by strengthening the muscles and tendons and forcing them to actually do the work themselves.

But I'm not sure... Does anybody know if my line of thought is correct? Maybe some research papers or personal experiences you can share about the subject?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iyb50li] (score 19, diepte 0) Wearing barefoot shoes (as long as he eases into it) should actually help strengthen his feet and arches. 

This podcast ep goes into some interesting findings on the topic. 

https://peterattiamd.com/irenedavis/
[iyazk8r] (score 15, diepte 0) I have flat feet and wore orthotics for a number of years before switching primarily to barefoot shoes nearly 15 years ago. I find barefoot shoes to be significantly more comfortable and quickly tossed all the orthotics I’d accumulated over the years, including custom ones from the podiatrist. I started out wearing various Softstar models, however, something like Lems may provide your father with a smoother transition to barefoot shoes.
[iyb948a] (score 10, diepte 0) The arches need to be strengthened BEFORE barefooting. At least for the most efficiency and building motivation through constant improvement.

Check TikTok for foot arch building exercises. Quick, to the point and extremely informative. A good one is standing at the short end of the towel and with one foot, heel planted, use the front half of foot to pull the towel toward you, over and over.

Next is building a foot-brain connections to the smaller muscles to improve reaction time and flexibility of the tendons. Learn to move your toes individually. Start by separating out your pinky toes. This took me about 3 hours over 2 days to move my pinky toe the first time. Now I can properly splay them.

Lastly, massage the crap out of that arch. Consider this a forearm exercise if it helps.

Do AT LEAST these three bare minimum every day. You can start walking barefoot immediately if you're doing this, but stop walking if you get any pain. You'll probably also need to stretch your Achilles and calf, but you'll figure that out on your own.

Source: I couldn't stand for more than 15 minutes for the past 15 years. Taking a shower barefoot was excruciating. My foot problems caused leg and back problems. Doctors couldn't help. I've been barefoot training for 6 months now.

I run at least one 5k per week and just did my first half marathon 2 days ago. All barefoot. Highly recommend doing it right so he sticks to it and can appreciate the effort.
[iyb7a7a] (score 7, diepte 0) I have fallen arches due to connective tissue disorder. Barefoot shoes have been amazing. I also don't twist my ankles anymore.
[iybht24] (score 6, diepte 0) I had fallen arches and barefoot shoes let me regain some arch over time. But there are alot of reasons why someone could have fallen arches so results may vary. But unless truly needed for a slim part of the population long term support in my eyes is a negative as your body just gets weaker and depends on it more.
[iyb3yve] (score 5, diepte 1) Thanks for sharing. I'm waiting on my first pair and I have custom molded carbon fiber orthotics to slip into soccer cleats. I don't see how I'll be able to stop using those unless I get some barefoot style cleats.
[iyeyq1q] (score 4, diepte 2) They have a thicker sole and not all models are zero drop compared to a manufacturer like Softstar. I just ordered a pair of Lems Boulder boots, my first order from them and am looking forward to something different.
[iyeyz29] (score 4, diepte 3) Ok thanks!  I’ve been warring vivos for years and am trying to find a zero drop shoe with softer soles than vivo’s thin soles.
[iybghgl] (score 4, diepte 0) Barefoot shoes have significantly strengthened my feet.  My feet are as flat as possible, so flat that doctors are often amazed (pull in others in the office to come see).

I still do about 50% of my runs in normal shoes, and it’s been roughly a year.  However, before this I never thought I’d be a regular running.  When I played soccer as a kid I’d have to tape my feet and ice them completely after practice and games, it was miserable.  None of that now.

It doesn’t magically fix them though, it takes time and effort to build the muscle in your feet.
[iycooih] (score 3, diepte 1) Badass!  Thanks for the help.
[iybi2ht] (score 3, diepte 1) If not already it's worth doing some arch strengthening. But like everything there is no magical exercise. I enjoy some balance work and towel scrunches but tons of things can work to help strengthen the feet and ankles .
[iyd6koi] (score 3, diepte 0) My feet are as flat as pancakes. Go slow with your transition and listen to your body. If it hurts, stop and rest.
[iyekbgz] (score 3, diepte 0) No one had flatter feet than me. After surgery and non weight bearing for 12 weeks, it made it even worse. I tried everything. Finally tried transitioning to Xero shoes as well as lots of Achilles stretching and I’m 8 months out and see really great progress. I’ll never have a high arch, but I definitely have an arch now and will continue to work on it. My Balance is much better. The other thing I was surprised about was how many other imbalances it brought to light throughout my body that had been hiding under all the cushioning of my old sneakers. So my knees and hips needed work as well, and I’m stronger for it. I’d recommend a physical therapist to address weaknesses as they arise.
[iyekc1p] (score 3, diepte 0) No one had flatter feet than me. After surgery and non weight bearing for 12 weeks, it made it even worse. I tried everything. Finally tried transitioning to Xero shoes as well as lots of Achilles stretching and I’m 8 months out and see really great progress. I’ll never have a high arch, but I definitely have an arch now and will continue to work on it. My Balance is much better. The other thing I was surprised about was how many other imbalances it brought to light throughout my body that had been hiding under all the cushioning of my old sneakers. So my knees and hips needed work as well, and I’m stronger for it. I’d recommend a physical therapist to address weaknesses as they arise.
[iyfnxtf] (score 3, diepte 0) It depends if it's your fallen arc is rigid or not. For fallen arch that you can correct with muscle control for at least a few seconds, barefoot shoes can actually be a great way to strengthen your feet without having to do a lot of exercice. Just ease into it the same way you would do with running. Wear it for a few hours every other day at work at first then more and more until you can wear it all day everyday.. It is possible that barefoot shoes cause you pain even if you do it progressively. Foot strength or mobility of the foot/ankle can be a problem. If you have a rigid foot (see a physical therapist or podiatrist) then you can try barefoot shoe anyway but if pain keep coming back you should go back to your normal shoe as rigid foot are often not reversible.
[iykbtfn] (score 3, diepte 0) I had really flat feet and within a few months of transitioning to minimalist shoes, my arch came back!  Joints are a tad sore from time to time as I make the transition but am happy with the results.
[iyp3y0o] (score 2, diepte 3) Yea, these are the only ones I've seen and they're not even available yet and they are crazy expensive. 

https://codeftwr.com/store/biocleats-preorder
[iyr0yht] (score 2, diepte 5) Here's a sneak peek of /r/lacrosse using the [top posts](https://np.reddit.com/r/lacrosse/top/?sort=top&t=year) of the year!

\#1: [Found out recently a lot of young guns don’t know the iconic Brantford Winstonworth. Please tell me you guys remember this legendary video.](https://youtu.be/Nqg01Nk3SYI) | [42 comments](https://np.reddit.com/r/lacrosse/comments/voc4kk/found_out_recently_a_lot_of_young_guns_dont_know/)  
\#2: [I do art and I like lacrosse so I drew a thing](https://i.imgur.com/EDSS7NB.jpg) | [16 comments](https://np.reddit.com/r/lacrosse/comments/wlwi55/i_do_art_and_i_like_lacrosse_so_i_drew_a_thing/)  
\#3: [Easter was 🔥](https://v.redd.it/ex1m6cdfn3u81) | [16 comments](https://np.reddit.com/r/lacrosse/comments/u5oaml/easter_was/)

----
^^I'm ^^a ^^bot, ^^beep ^^boop ^^| ^^Downvote ^^to ^^remove ^^| ^^[Contact](https://www.reddit.com/message/compose/?to=sneakpeekbot) ^^| ^^[Info](https://np.reddit.com/r/sneakpeekbot/) ^^| ^^[Opt-out](https://np.reddit.com/r/sneakpeekbot/comments/o8wk1r/blacklist_ix/) ^^| ^^[GitHub](https://github.com/ghnr/sneakpeekbot)
[iyrb8ky] (score 2, diepte 5) Yea, unfortunately I need cleats. I'm not looking for something for indoor or artificial surfaces.
[iyeux2i] (score 2, diepte 1) Why do you say lems?  What about them?
[iyp2saa] (score 2, diepte 1) With the towel crunches:
Do you do it on hardwood/tile?
How many reps, and do you add weight?
How long did it take for your arches to become strong again?
[iyqm7tj] (score 2, diepte 2) I did them on tile.

I did not add weight but people do.

Reps/sets I got for TUT. Time under tension. You go until the muscle is cramping and your foot feels dead. Always start and end with a bit of a stretch/massage to increase blood flow, at least I felt it helped.

It took about a week or two before I could do the "arch crunch" (like a reverse situp, pulling your foot into the letter C kinda) to the extent that a normal person would think "ew that's weird". However, my problem was my arches were too high, even though they were super weak. My uncle was kicked out of the military for it. Apparently "with that high of arches it's impossible to walk long distances without excruciating pain". But when doing research I found plenty of people that grew an arch they never had doing the same things.
[iyr18pf] (score 2, diepte 3) Thank you for the information!!! The high arch problem in the military is very interesting. I wonder if they’d research the topic, as that doesn’t make much sense.
[iyrpays] (score 2, diepte 4) I don't know if it's still true. My uncle is almost 60 now so it was a while ago. Also, not to be rude, but you never know with that generation. Something is mentioned incorrectly once and it's spread as fact for decades (car battery on cement kills the battery, etc). But what I CAN confirm is that we both have the same foot problems. Except he buys $600 orthotics twice a year and I don't.
[iypu5x4] (score 2, diepte 1) What kind of shoes are you wearing? Thanks, dude.
[iyqmuul] (score 2, diepte 3) Thanks, a lot. I'm trying to forget my habit to land on my heel. And do you play any sports besides running?
[iyu6di9] (score 2, diepte 6) No, I stopped using all that when I began the exercises. I used to. I had the special soles, cushion sandals, those rubber arch supports, and the foot wrap.
[iyustsf] (score 2, diepte 7) Thank you. Hope you the best foot 💪
[iyd7nxo] (score 2, diepte 0) My experience is all anecdotal so I can't quote any studies just my personal experience. 

If he's sedentary and doesn't plan on making any other life changes then he might want to stick with supported shoes. 

However if he's active and also has fallen arches; I'd say go for it. I used to have a ton of ankle pain that would be really sharp. My ankle mobility in both ankles is much better than it's ever been and I'm almost equal in mobility between both my ankles which was the biggest holdup preventing me from being able to do a deep caveman squat. 

Also my balance is getting better. Something about narrow shoes and my left foot caused me to just favor my right foot more. Now I don't do that.
[iydxufi] (score 2, diepte 0) It should help :) but he should ease in slowly and probably do some food strengthening exercises as well. Anyas Reviews has good guides and you can see her before and after too.
[iyp2ar1] (score 1, diepte 2) I don’t think there are any minimal cleats. I’ve seen 2 different ones, and they were astronomically expensive or not big enough.
[iyr0xm5] (score 1, diepte 4) Someone on r/Lacrosse bought the Xero HFS iirc, but I haven’t see anything of it yet. Hopefully they work so we have something to use.
[iyrydfj] (score 1, diepte 6) I looked back, and they bought the Mesa trail 2. People say NewBalance is the widest, so try those?
[iywgn3x] (score 1, diepte 1) Can I ask if you had functional or structural flat feet
[iywy8fj] (score 1, diepte 2) No idea sorry.
[iyxzv2m] (score 1, diepte 3) If you take one foot and put it across your other knee, so that you can see the side profile and there is no pressure on the bottom of your foot…is there any arch to speak of? If no, it’s structural.

If yes, and it simply collapses under weight (e.g. standing), that’s functional flat feet.
[iyqlrtk] (score 1, diepte 2) I was wearing Reefs Cushion sandals for about 6 years and special insoles in my work boots with arch support. After doing these exercises (OH! And you need to learn how not to land on your heel, at least that helped me a ton) and walking landing on the front outter edge of your foot, I was able to go barefoot around the house in the grass, then on carpet, then on tile, then around the block on pavement etc.

Now I wear Vibrams five fingers, I have 3 different pairs. I also have a pair of Shammas Warrior sandals and Splay shoes. The Warriors are great and I can run in them, but Vibrams are the best imo. I walk a 5k every day barefoot on pavement and run a 5k at least once a week, also barefoot now. It's really amazing considering where I was just like 8 months ago.

I recommend trying to find Vibrams in a store, even if you have to drive 45 minutes. I've had horrible luck getting junk quality when ordering online and had to return 3 pairs in a row. Their sizing is a pain in the ass too, it's kinda all over the place.
[iyrow6v] (score 1, diepte 4) Nope, I don't. Even though the Vibram FF have very thin soles, my brain still makes me want to land heel first when anything is on my feet. When barefoot it's so much easier to walk comfortably. I land on the outer front edge, then roll to the ball, then my heel *barely* touches. When seen at normal speed it pretty much looks like I'm landing flatfoot since it all happens in about 0.1 seconds, but I can feel the difference. I just had to start slow around the house until it became muscle memory. Good luck!
[iytt3u8] (score 1, diepte 5) Thank mate, I will try that way. And do you use Plantar Fasciitis Arch?
[iz2li5v] (score 1, diepte 1) If he is sedentary I would say advise to wear socks or nothing in the house if he is not already.
[iz34brv] (score 1, diepte 2) If he's spending most of his time at home I would go straight barefoot. If he's out and about though thin socks + barefoot shoes
[iz3ifb7] (score 1, diepte 3) My Dad would wear shoes all day even if he spent most of it in front of the TV!
[iz3mqus] (score 1, diepte 4) Oh. That's weird tbh. I've seen slippers but like...soft slippers. Not shoes though. That sounds like a foot fungus nightmare
[jghvcds] (score 1, diepte 0) Has your dad tried them yet? How does he feel in them?
[jgl1o0g] (score 1, diepte 1 OP) He loves them! 

He just came back from a week long trip overseas where he exclusively used his barefoot shoes :)

He is planning on switching to a different brand tho (currently has Whitin) since like me, he has extremely wide feet
[ld0q03c] (score 1, diepte 0) Your feet are muscles, and regular shoes do not let your muscles work so it causes all these problems, go barefoot and stick with it, I am wearing the Hykes Escapes and I will never go back to regular shoes. [https://hykesbarefoot.com/product/hykes-escapes-natural-movement-barefoot-shoes-outdoor-non-slip-unisex/](https://hykesbarefoot.com/product/hykes-escapes-natural-movement-barefoot-shoes-outdoor-non-slip-unisex/)

