# Label-batch batch_0247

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
Schrijf het resultaat naar `batch_0247.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: iq2l9c, 18l4u7d, 1ebtg9b, 13ly6f0, 1tuodxv, 4g6clh).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD iq2l9c ===
SUBREDDIT: r/Supplements
DATUM: 2020-09-10  SCORE: 4  REACTIES: 13
TITEL: Magnesium Glycinate 1000MG per Day
POST (source_id=post):
Hey guys, at the moment I'm taking 30mg of Optizinc (contains copper) and 500mg of Magnesium Glycinate per night as my own ZMA formula for sleep as I have insomnia (minus the b6 as it speeds me up too much to sleep).

I am just wondering if it's safe to take an additional 500mg of magnesium Glycinate every morning as it significantly reduces my anxiety and compulsive behaviour.

I also plan to add NAC to this stack to reduce compulsion further and also help my lungs recover from years of smoking after having now quit a few months ago.

For reference I am a 90kg male, 6"2' and very physically fit.

Cheers.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g51bjth] (score 4, diepte 0) 700mg of magnesium glycinate results in ~100mg of elemental magnesium and the RDA is 400mg. So taking 1g daily should be fine and in fact if you want to meet RDA you probably want to at least double that too.
[g4p8opg] (score 2, diepte 0) B6 improves sleep only when your total systemic levels increase from daily consumption, never take it before bed. It causes stimulation acutely so should be taken in the morning only. After taking it for a while in the mornings it can indeed improve sleep. 500mg of magnesium glycinate is a tiny dose, neither will 1000 matter. RDI is 400mg of elemental mag and you’re only getting like 140mg from 1000. Only issue is if you don’t want more glycine if it makes you too sedated.
[g4q24a6] (score 2, diepte 7) Great. Thanks for the info
[g4q16p7] (score 2, diepte 4) Yes magnesium is fine especially if its magnesium glycinate as glycine is an inhibitory neurotransmitter and can help with sleep. Zinc improves sleep overall but it depends on your personal reaction to it. For 10% of people it has a paradoxical reaction and can cause stimulation and disrupt sleep, however if you don’t get stimulated from it then before bed is fine.
[g4pqph2] (score 2, diepte 1 OP) Ahh thank you so much for the detailed reply! This is exactly what I was looking for :)
[g4q27ag] (score 2, diepte 2) Np (:
[g4pkoee] (score 1, diepte 1) Heh? Iam taking b6 before bed for 2 years straight now
[g4pmtam] (score 1, diepte 2) Time to start taking it in the morning. Might also be fake depending on what brand its from.
[g4pn9r5] (score 1, diepte 3) I want to believe you but hard to switch my whole protocol because of 1 guy of reddit. 

Can you please elaborate?
[g4q0j02] (score 1, diepte 4) If you want to research it further you can find studies on google scholar about b6 that show that when taking acutely before bed it can decrease sleep quality due to acute doses being stimulating for a lot of people. It does however improve sleep if your total levels jn the body are high so its best to take in the morning in order to still increase systemic levels without disrupting sleep. Other than that, the supplement industry is a huge shitshow and 99% of companies sell fakes or random untested garbage from china. B6 should be fine if its from jarrow or life extension though. You can dig through r/nootropics to find more about it and all the crap that went down with test results and the state of the industry on there
[g4q10bq] (score 1, diepte 5) Do you know the brand natures aid?
[g4q1xdm] (score 1, diepte 6) Nope only ones I know are legit is #1 Nootropics Depot as they have everything pharma grade, company was created by a mod on r/nootropics to change the industry, long story. They don’t carry basics like vitamins yet, so for those you can use jarrow or life extension or now foods, they are mostly ok on basic things. Other brands have been proven over and over to be scammers or chinese mystery powder resellers.
[g4popdt] (score 1, diepte 3) Did some quick research, seems youre right. Thanks for that.

Should I still take the magnesium en zinc before bed?

=== THREAD 18l4u7d ===
SUBREDDIT: r/Supplements
DATUM: 2023-12-18  SCORE: 8  REACTIES: 13
TITEL: Truly feel like a corpse -- unhinged nutso rant -- & copper, chromium, & manganese deficient/low question
POST (source_id=post):
I'm extremely analytical and verbal vomiting everywhere I post due to being at WIT'S END & truly having no idea how I can get through this.  If you're an insomniac & bored, come along,  but if obsessive rambling novels aren't your thing, skip to the bottom for the point of the post, which is questions about minerals.

So I've been feeling relatively to extremely unwell for at least a year. I'm 35, 5'1", 135 lbs, & take a couple psych meds that control my impulses enough to keep me from ranting like this in public.

So many guesses & no real answers -- what makes sense to me so far  is second covid infection coupled with high emotional stress at the same time triggered some kind of autoimmune disease. RA panel was negative -- waiting for lupus and sjorgen's now. It took months for them to even test for anything, and an unremarkable MRI and two-minute conversation with neuro led him to diagnose me with fibro because "you remind me of my wife."

Mild cognitive impairment dx in June with severe deficits in memory and fine motor skills (1st percentile for dominant hand). No fucking clue why, but I even noticed during the test how much better my other hand was and was WTFing in my head. Repot notes results "don't fit a psychiatric profile" so fuck you "it's anxiety" practictioners who can't just admit, "We have no idea what the hell is going on" and "we don't want to deal with your constant verbal diarrhea either."

My symptoms are endless with different body systems, rarely stay the same, and come and go. Bouts of rage and utter frustration like now give me some cognitive juice that I use to my full advantage. 

 This flare has lasted almost a month and not to be dramatic but the only time I've felt this close to death was extreme blood loss a bit away from a blood transfusion.

I'm freezing all the time, skin is almost translucent, yet when I get under blankets and overheat, creepy crawly chills up and down my legs.  Flares of cognitive effects to the point of crazy slurred speech & things like writing the word "shady" when I meant to write "legs" or writing "light heady dizzing" instead of light-headed dizziness. I only catch these when I read them after because I'm keeping track of symptoms. 

 None of this makes sense. I used to be a court reporter writing up all kinds of technical testimony for hours with q 99.8% real time translation rate. Not bragging -- just highlighting that the noggin used to run extremely well.  

When it flares I feel like I'm hearing the wrong words when people speak or I somehow can't understand them. I feel poisoned or malnourished -- no idea how to explain. Last week my legs started feeling like heavy bricks or like I'm swimming while walking & while trying to pick up a shirt off the floor something glitched and I was hunched over teetering back and forth and it felt like a magnet was keeping me from sitting on the bed. 

When there are flares at night when I go to bed or get up go pee I feel disoriented and drunk, like I'm going to topple over, stumbling and trying to steady myself by grabbing at AIR. None of these symptoms persist for more than a few days or a week & I have even gone a couple months feeling pretty okay -- but lately it's like every week bracing self for unknown and never knowing if plans will be kept  or if house will get cleaned or if I can even adequately feed self depending on severity and, tbh, amount of fight I have left.

I found mold behind every baseboard in my apartment two weeks ago. We had record rainfall this spring beating the old record from the late 1800s. Why mention this trivia at all? Water pools up through my laminate during heavy rain & I'm dumb & didn't know it was any big deal & I''m thinking it might have caused the mold. My symptoms were at their worst ever all spring and early summer & I began to advocating for self (where the majority of the time I was told I had anxiety and to exercise).

Persistent symptoms that are getting progressively worse are visual and neurological. 

During flares, it is hard not to Google my brain out trying to figure out anything that could help me and also to try to have some false sense of control when my body feels OUT of control. 

My biggest concern is MS probably just due to pattern recognition, but for kicks: Boxes checked for major risk factors are family history, chronic D deficiency, eppstein bar, & living in one of the top states w MS pop. And of course I found some articles about the species of mold I've been breathing for God knows how long potentially damaging or destroying myelin sheath... 

I do realize if you're only searching for specifics you're likely to find them & there's a bigger picture that I just don't and won't know.


Okay so I'm not even sure what my objective was for the rant, but fuck it -- here's my questions that probably don't mean shit or will do shit:

I went back to some old bloodwork and saw it included a population percentage. My docs never had a concern -- didn't even tell me my copper was low.

Says copper (47) is lower than 99% of population. 

Chromium (.1) is lower than 99.6% of population.

And manganese (6.5)  is lower than 89.6% of population. 

Unsure the mang & chrom are even an issue low bc I decided not to Google & rant instead, but

Does anyone know if these three relate to each other in any way, other markers I should check to ensure they're running smoothly, or experienced deficiencies yourselves & noticed specific symptoms?

Also have suspicion there's a problem with folate. It's off the charts yet homocysteine elevated & normal MMA with okayish B12.

From time to time my sodium & potassium are deficient or at bottom end of normal.

What am I even asking or what is the point. 

I just want this to end.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kdvh68e] (score 5, diepte 0) It's mold, trust me. You are *literally* being poisoned. 

Exposure can cause a multitude of autoimmune and cognitive issues (look up the documentary called Moldy by Dave Asprey, but that's just the tip of the iceberg tbh). Personally, I didn't even get any respiratory symptoms like asthma or wheezing, but rather I started experiencing a host of neurological disturbances & severe hormonal imbalance. I felt like I was going insane, but it happened so gradually that I almost came to accept it. Are you a female? 

Anywho, get out of the environment. It will get progressively worse if you stay. Find a naturopath doctor once you're out, do a serious detox, eliminate sugar/carbohydrates from your diet - go ketogenic or very low carb initially. Definitely start taking high dose D3K2 for now, along with a significant amount of magnesium glycinate. But most importantly, find a urine Mycotoxin test ASAP. Please just do it.

It could take up to a year of detoxing after you've removed yourself from the environment, but you will recover. And be glad it isn't worse, I've read absolute horror stories...

Also, you mentioned vision problems. Biotoxins (MOLD!) can cause a lot of visual disturbance. There are even some free tests for this, e.g.: [https://www.vcstest.com/](https://www.vcstest.com/)

Godspeed
[kdvue36] (score 5, diepte 2) I sent you a long message. Unfortunately, urine mycotoxin tests don't seem to be approved for clinical use in US, which I was unaware of. 

I live in Europe myself. Regardless, I must be blunt: get the hell out of there. Do whatever you need to do, but make it happen. That is the only solution. Alternatively, you will continue to degenerate over time (to the point that any damage will be irreversible).
[kdwffbg] (score 5, diepte 0) Copper is a great antifungal, antimicrobial, etc. Solgar makes a great copper glycinate, good price.

Copper regulates iron, high or low. Unregulated iron can damage organs, nerves, etc.

Copper deficiency causes many neurological symptoms.
[kdvhgnf] (score 3, diepte 1) Also, it's obvious that mold toxins negatively affect the methylation cycle.
[kdvl9qo] (score 3, diepte 2 OP) Dumb again. 

Can you explain at all? 

& I just re read your comment so disregard me asking if you were exposed.

Are you better?
[kdvjsoh] (score 3, diepte 0) Seconded the other comment. You're being poisoned homie, get out of there. Mold is no joke. I lived at a dodgy rental with mold problems and it destroyed my health for years.
[kdwhg7a] (score 2, diepte 4 OP) Wow. I completely forgot. I had a sleep study referral but had to schedule it myself (never had that happen before) and after finally tracking down whover handles these things, wasn't emailed the clinics that would accept my insurance.

I will add that to the list this week.

I hear that -- my nose has been clogged for months but it is also a common side effect to the medication I take for insomnia -- sleep study would be great to rule things out, definitely.

I am hoping getting away from exposure, alleviating stress, getting back to clean eating & esp no sugar & fixing known deficiencies plus some physical activity will make a big difference.

I will keep researching the mold detox.
[kdvk1q5] (score 2, diepte 1 OP) I did the VCS test and  checked 12 out of the 13 boxes & was below average for both eyes, but one eye was significantly worse than the other. I wish there were definitive *recognized* testing I had access to through standard med treatment. I did get a referral to allergist but can't get in until April!! I have no respiratory symptoms either. 

I was just denied disability after waiting eight months and at the end of my rope/running out of options. I don't even know if they will let me move into another unit on higher floor. I have so much on my plate I don't even know how to be persistent enough to handle an entire move & adjusting to new surroundings (I think ptsd contributes to weakened immune system & I am isolated with agoraphobia).

I barely have enough resources to keep up with supps and eye routine at this point & daydream at night about working with an alternative practitioner or a solid plan for a way out of this. The one doc I could find in my state that specializes in mold (have even heard great things on mold tox sub) has a rate of $500/hr. 

Is there a mycotoxin test you recommend? I've done a ton of research & found such conflicting information that I wasn't sure it was necessary. Since I already know the strains in air and swabs, would you say that's good enough?

I had the mold tested myself.  penicillus, aspergillus, but most concerning stachy and chaetomium. I've read those two are heavy/sticky and rarely show up in air yet still had 300+ spores. Swab sample showed 27 colonies of aspergillus & 11 chaetomium. Believe me I am trying to stay out of here as much as possible and have thrown away a ton of stuff and already packing the rest  whenever I have the energy.

I have been taking 5000 in D3 and K2 with two active forms (can't remember if correct verbiage) since April but only raised the D from 20 to 30.  I did amazing over the summer revamping diet to a neurotic level and almost all of my gut issues resolved with no sugar/low carb indeed. Fish oil helps cognition, magnesium helps heart rate & sleep, & multi with iron helps energy so far.

God, I sound full of excuses but I just need the STRESS to die down so I can rest and heal a bit to take REAL action & come up with a step-by-step plan. 

Were you exposed to mold as well? Thanks for listening & for the suggestions.
[kdyz7od] (score 2, diepte 0) Black mold can cause a kaleidoscope of neurological symptoms.
[kdvnqqd] (score 1, diepte 3) I guess you can find out if waking in the night to pee is from structural, or if it's sleep-disordered breathing.  Might be good to have sleep measured, and find out if there's any problem, since if there's a major thing it'll make the rest of the problems worse and harder to figure out.  My nose used to totally plug after even a slight mold exposure and sleep was awful.
[kdwqcm8] (score 1, diepte 5) The blocked nose, that's key.  Some OTC sprays are safe longer-term.  breathe right strip.  Ventilate, filter, might work.  Blocked  nose causes jaw to open while asleep, then tongue can shift back more easily, interrupting breathing a little.  That can stop the sympathetic nervous system from ever getting any rest, and the system gets unbalanced.  If you get to a sleep study, make sure to not use any nasal treatments for a week or two ahead, to make sure the test represents what things were usually like.
[kdvs4cb] (score 1, diepte 3) Hang on I'll message you.
[ke4i4do] (score 1, diepte 0) Pumpkin seeds are high in some of the vitamins you are missing especially copper.

They have the added benefit of being anti fungal. They have a chemical...I forget it's name that actually paralyzes invaders making it effective at removal with less die off.

=== THREAD 1ebtg9b ===
SUBREDDIT: r/Supplements
DATUM: 2024-07-25  SCORE: 8  REACTIES: 13
TITEL: Rate my stack!
POST (source_id=post):
Male 28. Latino, 172 cm, 70kg. Relatively fit and going to the gym 3 times per week.

Sorry, my kitchen is not as beautiful as the ones people present here 😅.

I've been building my stack in the last 4 years, adding or quitting things from time to time. Recently I was listening to an endocrinologist in a podcast in my home country and she recommended a few things that I decided to include. 

Explanation:

- I take D3, Magnesium, and creatine everyday. Just after waking up or after the morning dump. Creatine has been a total game changer in the gym. 

- I only use Citrulline after the gym session or before sexual intercourse thanks to the betterment of erections. Yes, I know, most people recommend Citrulline BEFORE the gym and not after. But in my experience, I tried for 6 months taking it before the training and it killed my gains. Those 6 months, I gained nothing in muscle (I'm bulking right now). 

- I definitely can not stop recommending Aswaghanda and 5htp. In my case it's maybe special, because I had terrible crippling depression for most of my adult life. It didn't matter wathever I did or what people told me, it never went away until I started 5htp. Life changing pill. 

- Zinc, Selenium and D3 for testosterone production. As people always says, be careful with zinc because is an antagonist of copper. I take just 25mg everyday and does wonders for my mood, my skin, nails, and hair. The Selenium dosage is a little bit high (it's 100 mcg, when it should be 55mcg) but I'm experimenting right now to see what happens.

- I added the Vitamin B complex, Q10 and omega 3 after listening to the endocrinologist. I haven't noticed a lot of change (at least in weight) but my mind feels more "energyzed". I have much more energy in the morning and my short term memory seems to be a little bit better (probably because of the B complex, it contains LOTS of B12).

- I stopped taking lecithin, maca and pygeum. Reason? I  don't have a girlfriend right now 😂. As you probably know already, this combination is explosive in bed. I don't see any point in taking it now if I don't have no one to use it lol. 

If you have any questions, recommendations, say in the comments. If you want to know mg and dosage of some specific bottles, I can edit the post and upload new images.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lexc53m] (score 3, diepte 1 OP) It is a mix of experimentation and some supplements that really changed my life. 

For example, Im just taking magnesium because it is very recommended and D3 because, as the other user guessed, I'm based in Northern Europe. I'm dark skinned and here sun doesn't exist, so I take D3 as a "precaution".

Other supplements like ashwaganda and 5htp are a must. They completely changed my life and help me with sleep.
[leww7pu] (score 2, diepte 0) From your stack, it seems you're based in Germany or Europe.

My suggestions:
I could suggest using a quality multivitamin (e.g. from Natural Elements, or Sunday Naturals). This could be replace your D+K2, Zinc, and Vitamin B complex.

1. For Magnesium, I'd suggest getting a mixed Magnesium supplement eg. from Naturetreu/Vegavero which includes Magnesium glycinate etc and not just Magnesium oxide.

2. Vitamin B-complex - try one from Naturetreu/Vegavero or Sunday Naturals. The one you currently have uses pyridoxine-hcl for Vitamin B6, which is not bioactive. You'll want something that uses pyruvate-5-phosphate form of B6.

3. Fish oil - look for product that provides fish oil in triglyceride form, which is up to 70x more bioavailable than the cheaper ethyl ether form (if it's not stated then it's EE form). You can look Sport Wehle, Gloryfeel 2000 mg triglyceride, Natural elements etc. Pay attention where they mention triglyceride form.
[lf03dbw] (score 2, diepte 1 OP) I did some search on Maca (including scientific papers) and I was surprised to see that actually, Maca only increases libido because it helps with "spermatogenesis", the biological process by how sperm is made by your body. 

In the beginning, it was thought that it could help men with libido and sterility problems. But for some reason recently, many women report increases in libido too. No one knows why.

Moreover, when I was studying, Maca seemed to have low to none effect on hormones. People think because they are "horny" their hormones have increased somehow, but actually it doesn't work like that.

L-citrulline have vasodilation properties thanks to the increase of NO (nitric oxid) in the bloodstream. Because of this, many gym bros recommend taking it before training sessions. In my experience, I prefer after, because in my case it seemed more effective as a post-workout tissue-regeneration helper than anything. When I took it before training, it killed my gains. So be carefull with it.
[lf3mpng] (score 2, diepte 3 OP) Nope, I stopped Maca long time ago. I have no one "to use it to" right now hehe.
[leuz20y] (score 1, diepte 0) Rules of r/supplements 

1.
Do Not Suggest Prescription Drugs
Posts & Comments
Reported as: Do Not Suggest Prescription Drugs
Prescription drugs are not Supplements; do not recommend prescription medication. 
Sensible/Suggest talking to DR. can be allowable etc
                  

2.
Dangerous Grey Area Substance
Posts & Comments
Reported as: Dangerous Grey Area Substance
Potentially dangerous grey area substances can not be recommended.


3.
Be Polite
Posts & Comments
Reported as: Rude/Personal Attacks
You shouldn't ever be personally attacking another user in this subreddit.


4.
No Advertisements
Posts & Comments
Reported as: Advertisement. No selling / buying / trading posts
No advertisements. No selling/trading posts between users.”


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Supplements) if you have any questions or concerns.*
[levn605] (score 1, diepte 0) u sure you need any of this? :D
[lexaq0e] (score 1, diepte 1 OP) Wow! Thak you for the recommendations! I will look into this for sure.
[lexc2ci] (score 1, diepte 0) 5 htp gives me terrible nightmares
[leyx5fn] (score 1, diepte 0) I see Maca often for female libido as it increases estrogen, I think you are a dude? Did you notice any effect?

Also curious on l-citrullin, I assume for physical exercise?

For me, for these, testosterone, including mood and exercise I personally am liking Fadogia (with Tongkat Ali but think it’s mainly  Fadogia)
[lf0kqop] (score 1, diepte 2) Nice bro thanks a lot for the info. So you’re taking maca mainly for horny effect? (Even tho not testosterone?)

Have you tried yohimbine for pre workout? I heard dudes say that makes them horny and pumped too lol
[lf04ls2] (score 1, diepte 0) copper with zinc
[lf07iko] (score 1, diepte 0) That is definitely one of the stacks of all time, maybe ever!
[lfdfkl9] (score 1, diepte 0) Nice stack!

=== THREAD 13ly6f0 ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-05-19  SCORE: 54  REACTIES: 77
TITEL: Best Zappos shoes for an AR FC
POST (source_id=post):
The shoes I’ve been wearing since they mandated the safety shoes feel like my feet are walking on fire. With my credit expiring at the end of the month, what are yall wearing that’s below the $110 threshold (male). Cheaper the better so I can add on some of my favorite insoles

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jks72zl] (score 22, diepte 0) Loving my Keens.  Can't remember the actual name of the shoe atm but they are solid.
[jkso1f9] (score 15, diepte 0) Just get timberlands trust
[jkt1wft] (score 13, diepte 0) Timberland Pros
[jkssjrd] (score 11, diepte 0) I use timberland pros, I love ‘em.
[jkstxjm] (score 11, diepte 0) Timberland or Reebok
[jkt1s8v] (score 10, diepte 0) Timberland pro composite toed shoes. I’ve had three different versions of the shoe and they’re all great. Though I will say if you’re in a position where you do a lot of walking you will wear the insoles out pretty fast. So when you notice signs of wear, be sure to replace the insoles.
[jksepoj] (score 6, diepte 0) Keen or Reebok.
[jkt6tr2] (score 6, diepte 0) I've used the zappos credit for about 4 years now, and the best shoes I've found are the New Balance 589s. They're only about $60, so I got 2 pairs and they are the only safety shoes that don't tear my feet up thusfar
[jktcgi4] (score 6, diepte 0) Reebok composite toe shoe. Definitely go wide and a size up. Look for dr scholls memory foam insert like $4, or the all day walking ones for $20. Wear them at home for an hour or two each day to help break them in. I promise you it’s worth and stay hydrated always
[jkuck6m] (score 6, diepte 0) I always tell people get a $200 pair of boots for like $60. Worth it
[jkt1etb] (score 5, diepte 0) I got the Reebok boots. They are comfortable.
[jktr55b] (score 5, diepte 0) Keens are the way to go but dude, don't cheap out on your shoes. Take whatever credit they give you, save a couple weeks then match it. The quality difference between a hundred dollar pair of shoes and two hundred dollar shoes is night and day. Way more comfortable and you won't be wrapping them with duct tape in six months.
[jksjk95] (score 4, diepte 0) I love the Avenger boots, they are super soft like memory foam. I’ve gotten them 3 times now. I couldn’t link it for some reason, but here’s a pic: https://ibb.co/7vD9X4P
[jktpxft] (score 4, diepte 1) Seconded. On my second pair now, only because I wanted another color. They're great and I find myself wearing them on my off time if I'm going for a hike or out trailing.
[jkur8q8] (score 4, diepte 0) The lady I work with, said Reebok is the best you can get at Zappos which is true.  They are comfortable for me.
[jktbdf8] (score 3, diepte 1) I second that...
[jkso0jv] (score 3, diepte 0) I have a pair of Puma composite toe, the $99 ones. Been very comfortable.
[jktyu2v] (score 3, diepte 3) Ditto. Im RME and used to have to play AFM frequently due to no AFMs on shift. Tim Pros are legit for all the running needed on the floor.
[jktcu6e] (score 3, diepte 0) Timberland pros they’re the best ones I’ve had. The keens I can’t remember which pair exactly, are pretty good too. The new balance ones are awful.
[jku0twr] (score 3, diepte 0) Being on your feet that much you definitely don’t wanna go cheap on them.
[jkurr8k] (score 3, diepte 0) When I started I went through 4 pairs of safety shoes because I was absolutely not about to limp out of the building lugging bricks on my feet all day. I eventually went with a pair of composite toe blue Reeboks. They were literally the cheapest on the zappos site at about $55 but they have by far been my best pair. I even got a pair of $50 insoles that are still unopened because the shoes are that much better.
[jktx17m] (score 2, diepte 1) I have the fake docs.  Once I finally got them broken in, they're pretty good.
[jktuhsh] (score 2, diepte 1) I’ve worn Tim Pros since like the late 90s/early aughts. When one of the two pairs I lean on is available in my size on the Zappos list, I get them. If they aren’t on the list, I come out of pocket for em because that’s how much a creature of habit I am. My old man has never liked em. He wears wides and says the toe boxes always feel too tight, so that’s something to consider. 

I know most of the people in my FC that have had similar toe box issues with various brands have mostly settled on the Reeboks.
[jktyli7] (score 2, diepte 2) I only needed to get new pairs because I AFM. I use my foot to steer the drives by sticking it between the drive and the pod and doing so tears holes in the material above the toecap after awhile.
[jkudtx4] (score 2, diepte 0) Rockport works. I’ve picked and stowed and wore the sketchers. The rockport works are incredibly flexible as the upper is all cloth and they are STUPID light. I used to switch shoes on breaks b4 safety shoes. These shoes are the 1 pair I would recommend to anyone.
[jkugwmr] (score 2, diepte 0) The Reebok Work Sublite Cushion shoes are pretty comfy and true to size. I changed out the insoles on both mine and my husband's with the anti fatigue MEGAComfort ones from zappos. The shoes were about 89.99 when I got them and the soles were about 28?
[jkup16q] (score 2, diepte 0) I’d say even more important than the shoes has been good insoles. I got the MegaComfort PAM ones off Zappos using my credit and they have made all the difference. These provide a lot of extra cushioning, which is much needed if you walk on the concrete all day. Other positions might require more structured support, but these are what have worked for me. 

I tried like 9 different Zappos shoes before I settled on the Wolverine Durashock. I got the extra wide size so that the composite toe doesn’t touch my foot at all. This seems to be a key issue for people with these safety shoes.

I’d definitely recommend something more athletic-shoe like, rather than boots. Boots are heavy and unnecessary for most jobs here.
[jkv6a60] (score 2, diepte 0) Use up whatever you can from Zappos and sale them on fb marketplace or offer up. Then take that money and go buy Furuian. They run about 40-50 on amazon steel toe and comp toe super light weight and comfortable. YMMV
[jkwvtwe] (score 2, diepte 1) Good to know. I have these in my shopping cart RN and wondered if it was a good choice!
[jkwr3dz] (score 2, diepte 0) I have had several pairs of safety shoes in the three years I’ve been at Amazon.  I’ve had Keen, Timberland, Doc Martins, Sketchers and NONE of the have ever felt as wonderful as these!

https://preview.redd.it/btxjab60k11b1.jpeg?width=1170&format=pjpg&auto=webp&v=enabled&s=72da91649368c6507166c7e3ece4416272968e4f

No “break in” time like the other shoes and these are like 44% off.
[jks490r] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[jkuzx12] (score 1, diepte 1) I have the 2 pair of Keen's boots and they're awesome.
[jkw0qyu] (score 1, diepte 1) I loved my keens, but they fell apart pretty fast.

My New Balance MID589v1 were just as nice and actually held up to my abuse.

Definitely would recommend them as they're also composite toes with the same safety rating.
[jksj5rh] (score 1, diepte 0) Reebok rapid response boots.
[jkwvt2j] (score 1, diepte 2) I threw my Sketchers away after the first month, they are trash.
[jkx1vh1] (score 1, diepte 2) I think any shoes with composite toes that are supposed to be “wide” will be bad. Only problems that I’ve seen with my timberlands is that they fall apart/rip after awhile
[jkzb0q0] (score 1, diepte 1 OP) Which specific timberland pro shoes? I’m seeing a lot on there!
[jkzm7ly] (score 1, diepte 2) I’ve honestly had three different pairs and have no idea which ones they were. You’ll notice a lot of the shoes are the same just different color ways listed as different shoes. 

Pretty sure mine were just called timberland pro composite toe shoes. I’ve gotten three different pairs all with the same name, and they were all pretty similar. Each time I’ve gotten one to get new shoes, there’s a new shoe with that name. The ones that I already bought were still there just listed cheaper, so I buy the most expensive one in the color way I want. I assume that’s the most recently released version of the shoe.
[jkt3m52] (score 1, diepte 0) I’ve heard the timberland pros are the way to go but I spent my money and got one from Amazon myself
[jkth7zz] (score 1, diepte 1) New Balance make good shoes.  Before the toe requirement I got a pear of New Balance running shoes for picking and oh my god it was heaven.
[jkt97gs] (score 1, diepte 0) Timberlands
[jkt998y] (score 1, diepte 0) Timberland pros are amazing
[jktb724] (score 1, diepte 0) New balance, got used to them in the first week
[jktc4nu] (score 1, diepte 0) I’ve been liking my Irish settler.
[jktcm7e] (score 1, diepte 0) https://preview.redd.it/zxdpiz4yvv0b1.jpeg?width=800&format=pjpg&auto=webp&v=enabled&s=0a5bffde8470c2e11030dd9514921c9dbfdb4f8d

These boots
[jkvmdr5] (score 1, diepte 1) Do you recall weight difference between keen and timbs?
[jkthe4n] (score 1, diepte 0) I usually get Reebok but recently got some hoss basketball style ones that were very good I bought them out of pocket because they were a good price
[jktjg9m] (score 1, diepte 0) Reebok shoes are the most comfortable work shoes I've ever had.  The bottom of the shoe is some sort of soft Styrofoam material.
[jktqq7q] (score 1, diepte 0) Spend the extra money and get better shoes for work. Anything under 150 is probably cheap and will hurt your feet. Merrels Moab are great
[jktqtgh] (score 1, diepte 0) I’m in RME so different requirements. I also walk about 9 miles a day. Nautilus guard CT I think are my daily wear. Super comfortable for me. They are only about $90.
[jkvmcb2] (score 1, diepte 1) Are they light?
[jkw01ba] (score 1, diepte 2) Compared to the boots I own for RME yes they are light. I think they are considered as a high top shoe.
[jkwvm0x] (score 1, diepte 1) IDK why this comment got down voted. You should 100% send the shoes back if they are defective/cause injury.
[jktyz4l] (score 1, diepte 0) The Reebok high tops with an extra insole works for me i have 3 pairs
[jkuadpk] (score 1, diepte 0) My free zappos code didn't worked and Amazon could give a flying fuck to help. So im wearing my boots i already owned, they're very comfortable too so no biggie
[jkualjv] (score 1, diepte 0) The grey Reebok’s with the pink highlights. Soooooo comfy and light
[jkue002] (score 1, diepte 0) when do we get another $100 zappos credit after getting it on the first day?
[jkujt49] (score 1, diepte 0) Timberland Pros. They are the best fitting shoes for me. I tried Reebok and Skechers, the latter was the worst.
[jkurr0b] (score 1, diepte 0) Nike air max surplus comp toes
[jkusjr8] (score 1, diepte 0) I bought the Avengers, normally a size 11 fits me in boots and Zappos said they ran small, but I bought 11's and they're like a half size bigger. But not wobbly or anything.
[jkuttu0] (score 1, diepte 0) Add some funds and get the wolverines!!
[jkvjwom] (score 1, diepte 0) Irish setters
[jkvq3c2] (score 1, diepte 0) My sketchers are SUPER comfy but idk how long they would last, only had them for 2 months maybe lol

My reeboks made my feet so sore
[jkw8lr2] (score 1, diepte 0) I have flat af feet, also I use a wider than normally required toe box when I kneel or bend just right. So I can’t have super supportive shoes, I tie them a tad lose so I can slip them on and off, and that’s just about perfect to allow movement and still be a support. 

If you need a lot of support you’re going to want better insoles, with the harder support, and change the insoles out regularly, bc they start falling as you use them and after a certain point they don’t support your feet as needed anymore and cause more pain.

My luck has been Avengers flight 6” buy a size or so up from your normal, with Carhartt inserts I change out every month or so. They are soft, and for people with flatter feet.

I get the perk of feeling like I’m walking around barefoot, but in protective shoes. I used to have really bad plantar fasciitis and this has been how I avoid getting back, by forcing my foot be supporting and not relying solely on support.
[jkwapgw] (score 1, diepte 0) The caterpillar Sneakers are shockingly good for foot support. After owning SIX pairs of Zappos work shoes, the cats are the only one which showed my feet MERCY.
[jkwkolu] (score 1, diepte 0) Side note for you all- are your FCs dishing out a lot of VET? If so what state are you in? Thanks
[jkx8oa2] (score 1, diepte 0) Don’t buy your shoes from Zappos… just buy them from Amazon and not their shoe store they also own. 

I got two steel boots that are comfortable and they cost like $300 to $500
[jl1vro2] (score 1, diepte 0) New balance anything is good.  I’ve started telling dad jokes and wearing socks with sandals since I got them though.
[jl25bsn] (score 1, diepte 1 OP) The new balance I tried first sucked (I wear new balance everything).
[jkwvcun] (score 0, diepte 1) These ones gave me a scar across my foot. They will save your foot in a bad work related accident, but that inside toe killed me. Also, I think they're pretty good if you don't have to walk a lot. Hell for waterspider/toterunning.

I switched to Skechers Uno's with the airflow/memory foam.
[jktujum] (score 0, diepte 0) Send the shoes back
[jkth1c7] (score -1, diepte 1) TRUE!
[jkstydk] (score -4, diepte 0) Don’t get Zappos they are ass

=== THREAD 1tuodxv ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-06-02  SCORE: 27  REACTIES: 49
TITEL: It’s time for the Zappos reset for shoes.. what’s everyone picking and what are the most comfortable?
POST (source_id=post):
I know some facilities have resets for the voucher in January, but mine just got one yesterday….

What does everyone wear and what are the most comfortable long term? And do y’all use the free insoles they give us?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[opb07b2] (score 36, diepte 0) They are out of everything.
[opawpd4] (score 18, diepte 0) Anything Keen
[opbnoo9] (score 12, diepte 1) This. I couldn’t find anything that I liked in my size..
[opb5upx] (score 10, diepte 0) I went in and got the insoles in one transaction, because if I get shoes and insoles they charge 50% for the insoles for some reason. But if I do 2 orders they are free.

Then I went in and found shoes for $114.95, which means they are free after discount. I like Vionic. And then checked out. 

Last year they had many shoes on sale so I got 1 Keen and 1 Vionic for under $110

This year, no sales and most shoes are $164.95 and up. I will not paying that and I’ll just add to my collection of shoes that will fall apart in 2 months and I will rotate them until next year and hope a coupe survive
[opb69wl] (score 9, diepte 0) Picking nothing at this moment in time. Can’t find anything within the credit in my size
[opaxh29] (score 7, diepte 0) Reeboks for me
[opc8rff] (score 6, diepte 2) Make 2 separate orders on Zappos. 1st order your shoes. 2nd order the green insoles. If you add them both into 1 order the credit doesn’t apply to both. You will get charged what the credit doesn’t cover. If you make 2 separate orders they’re both free.
[opc6iu3] (score 6, diepte 0) Best to wait a bit as everyone is ordering now and it's low stock.  I get wide and half size up to allow for natural swelling being on feet or hours and allow for movement in the shoes so feet and toes dont rub.  I use the free insoles being sure to remove the Insoles the shoes come with.  I pick the shoes that say lighter weight or lust the lightest weight.  Also buy the iramy ankle compression socks on Amazon.  A bit thick not hot and protect feet from rubbing.
[ope3u84] (score 5, diepte 1) Have you tried the carbon fiber toe? Just wondering if it's better than composite toe.
[opbtyke] (score 5, diepte 0) I have to wear boots being on TOM I have had really really good experiences with Carhartt and I just recently tried the timberland pros. I always shell out $50 extra or so to get the nicer ones and those two brands have been good to me. 

Timberland had the unfortunate inclusion of the ankle destroyer 9000 for the first two shifts I wore them and I was about to get rid of them but they ended up breaking in real nice and have been good boots.
[opbmyvn] (score 4, diepte 1) Thanks for the tip about splitting them up 🤙 Was doing same for me, charging half for the insoles!
[opatpvh] (score 3, diepte 0) I get the puma suedes, comfy and stylish, added bonus they double as an out of work shoe if you want to go out in them ( don’t forget the free insoles)!
[opau4um] (score 3, diepte 0) Just order some Proshift LX 6" Waterproof Composite Toe to see if they feel better than my Keen Utility Mid comp boots, I need that ankle support badly otherwise I'm using UPT midshift to alleviate my feet
[opdua0d] (score 3, diepte 1) I get the keen Kenton’s…. Very light weight for comp toe
[opbyxol] (score 3, diepte 1) Reeboks were the most comfortable but I wore through the tread in about 6 months.
[opb6lfp] (score 3, diepte 1) I wear a size 9.5 in womens and a 9 in men. I get wides to protect my toes from the shoe itself. I have found nothing in my size within the credit. I refuse to pay out of pocket and I’m not wearing boots. Nothing is available
[opc9dkp] (score 3, diepte 1) I ordered the opposite gender just did a size conversion as there weren’t many options available at first and my current pair are toast. I hope it isn’t a problem though as last time I ordered shoes a different size from the previous orders and I got questioned by the system.
[opdgd2a] (score 3, diepte 2) Think I'll try that too
[opg5c0v] (score 3, diepte 1) *allegedly* they’re restocking sometime next week. that’s what we’re being told at my site. I’m hoping it’s true 🤞
[opfigur] (score 3, diepte 3) Yeah, for some reason it doesn't register that we have a separate credit for shoes and insoles when you do both on 1 order. It's weird.
[opbm5ul] (score 3, diepte 0) They're not even in stock
[ope4tsj] (score 3, diepte 1) KEEN Utility
Speedworks Work Sneakers (Carbon-Fiber Toe)

KEEN Utility
Speedworks ESD Work Sneakers (Carbon-Fiber Toe)

KEEN Utility
Arvada Shift (Comp Toe)

They have 5 and 5.5
[opc7w3e] (score 3, diepte 0) The Timberland Pro Radius shoes have been the most comfortable for me, so I ordered another pair of those. I snagged the very last pair they had in stock of the size and color I wanted.
[opf2aea] (score 2, diepte 1) How do I you get the free insoles are they also on zappo?
[opf9atn] (score 2, diepte 2) Yeah through zappo
[opay2na] (score 2, diepte 0) I've heard that Zappos is out of a lot of sizes right now so I haven't even checked the site. But honestly, I love my carhart shoes. The ones I have are actually 2 years old and still holding up relatively well. I did get another pair last year, I just haven't really worn them. I stepped in human shit (I don't wanna talk about it) and just took them off and switched back to my old pair because I didn't have the time to clean them right then. And then since they were out of sight, out of mind, I forgot about them.
[opb94mk] (score 2, diepte 2) Yeah, several people have complained about it on the VOA board at my site. Honestly, it's probably because of all the onboarding they've been doing.
[opde3fh] (score 2, diepte 2) Have you tried using the filter to narrow down a specific size and width? I’m the same size and specifically wanted the extra extra wide and had several options in men’s that aren’t boots (I’m 9.5 women and 7.5 men but I size up to 8).
[opfqai1] (score 2, diepte 1) U know you don't have to wait for the credit next year if your pair breaks!? You can get a credit reset due to damage mid year or before..
[opb8wz3] (score 2, diepte 0) When are we suppose to be getting them? Because I want some new ones but it’s been awhile since they offered
[opbeqin] (score 2, diepte 0) There was almost nothing left in my size but I heard good things about timberland pro so I ordered the timberland pro work boots.  I've tried everything in the past, keen, skechers, merrell, air walk, nothing is comfortable.  My ankles been sore and i'm hoping they might offer a little extra support.
[opbmifa] (score 2, diepte 0) I usually have to wait forever to get shoes from Zappos I wear a size 5 and they are always out of them. Timberlands are the only ones that seem to have them.
[oped0lv] (score 2, diepte 2) You are a life saver!!! Thank you!!!!!
[opbn6fk] (score 2, diepte 0) I usually get reebok astroride because they are so light but they didn't have them so im trying some rockports.
[opbtr55] (score 2, diepte 0) Good luck. The DC Mongo mid tops are super comfortable but they only had the lows in stock recently. Good but not nearly as good as the mid.
[opbum85] (score 2, diepte 0) I bought my own shoes from u power and they're remarkable.    I wish Amazon would give us a stipend instead 


Zappos doesn't even have a lot of sizes in right now
[opc6hzm] (score 2, diepte 0) The one's I found and loved for a couple of years now have been out of stock for awhile now so I have to find something new. 😒😒.
[opc9m8a] (score 2, diepte 0) Got some sketchers that were like only 2 in stock. Free shoes but that site needs to be updated
[opcz9xu] (score 2, diepte 0) keen utility boots. 

I tried some Reebok shoes at first and they sucked so bad. I wore them for 3 months. Then I did a little research reading reviews and went with Keen.  I had significantly less foot pain when I switched. I also put a pair of insoles from Walmart in there a couple months later because I have high arches and need the extra support. The first couple days were a little rough because I had to adjust to them and figure out how to lace them because my heel was rubbing blisters but now I have no issues at all.  I don’t think they are that heavy at all considering they are boots, or maybe the Reebok shoes were just heavy AF.  Maybe I’m just used to wearing work shoes now. I would size up at least a half size. I did a half and when I wear thicker socks I wished I’d gone up a whole size. 

They are about $140 and more than the voucher but i snagged them on sale for about $110 iirc in January.
[opdi1v5] (score 2, diepte 0) New balance ones are the beessstt!! I have the high ones.
[or7nkv0] (score 2, diepte 2) I always half size up.
[opdvsp5] (score 2, diepte 0) Timbs. Beat the hell out of them before you wear them, bend them, twist them, line them with plastic bags filled with water and freeze them, throw them, step of them down anything to loosen the leather. Then swap the insoles. Like walking on a cloud. I do 30,000-40,000 steps a day.
[opeedka] (score 2, diepte 0) Ariat moc toe boots with the insoles chiefs kiss **
[opfq5c5] (score 2, diepte 0) I've been wearing Sketchers arch fit, and really like them - right out of the box.  However, they didn't have them in stock, so I am going try New Balance Cremorne Fresh Foam Low - Composite Toe.   The Reeboks people talk about often never worked well for me.  The insoles from Zappos didn't work out, either.
[opatbe3] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[opax6jv] (score 1, diepte 1) keen is terrible
[opn5096] (score 1, diepte 2) I think composite and carbon fiber toe are pretty much the same thing
[opb1421] (score 1, diepte 0) Are other FCs allowed shoes with metal in them? We rolled out standard screening a few weeks ago and I got dinged and they tried to tell me the Zappos funded shoes I have aren’t allowed anymore. Currently I have 3 timbs boots and their shoes which I hate due to lack of ankle support. And the most expensive insoles suck btw, don’t make that mistake
[opb4jep] (score 1, diepte 0) Brooks
[opc55nj] (score 1, diepte 1) I don’t understand the free
[opgkw31] (score 1, diepte 2) I believe you can speak to your manager and they’ll either get you one or point you into the right direction for a voucher.
[opo2gjf] (score 1, diepte 2) Going to try the Speedworks Work Sneakers (Carbon-Fiber Toe) - Wide. We shall see how they go. I’ve been loving my Reebok’s but it’s time to try something else.
[oqxv933] (score 1, diepte 1) Do they run big or true to size?
[opn3n50] (score 1, diepte 0) Reebok work shoes with cloud insoles have saved my feet. Think I’m gonna buy another pair but honestly I could never get rid of my current ones
[os41r10] (score 1, diepte 1) Which insoles did you put in yours?
[opbzoby] (score 0, diepte 0) None since I no longer work there lmao
[opb9683] (score -2, diepte 0) Spent my own $ bc Zappos sucks dick

=== THREAD 4g6clh ===
SUBREDDIT: r/hiking
DATUM: 2016-04-24  SCORE: 282  REACTIES: 46
TITEL: My feet hurt
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d2f4gsr] (score 28, diepte 1) (Geology pun, escarpment is a type of fault)
[d2f4gbj] (score 22, diepte 0) Well that's your own fault.
[d2ezuiz] (score 15, diepte 0) What app is that?
[d2f2d58] (score 15, diepte 1) Google Tracks. It's shutting down in a week :(
[d2fi3l6] (score 12, diepte 4) What a terrible answer.
[d2f4397] (score 8, diepte 2) Why is it shutting down?
[d2f3bgy] (score 6, diepte 3) Looks very similar to Strava.
[d2f34us] (score 5, diepte 2) Have you found a replacement yet? I still haven't found an app that I like as much as that one :(
[d2f9vhm] (score 5, diepte 3) I would try Gaia GPS
[d2f2cp1] (score 5, diepte 1) Oh if you scroll down it shows he did it in 13 hours total
[d2f108c] (score 4, diepte 0) I was planning on doing this hike soon. Is the trail in good shape? Muddy from snow melt?
[d2f5c1q] (score 3, diepte 3) Get a suunto watch. I've had the ambit 1 since 2012 and it's great. You can do different sports (change settings and what it records) and change what the watch face will show. They are a bit pricey but well worth the value. Also a bit chunky for a watch but you get used to it. Highly recommend them. Check out one of my rides, nothing special but you can see what sort of interface you have

http://www.movescount.com/moves/move98799386
[d2fil47] (score 3, diepte 5 OP) It's a completely nonsense thing. MyTracks is so great, and they don't even need to do anything to maintain it! It makes no sense.
[d2f18zs] (score 3, diepte 0) Been looking for a good multi day hike in the catskills. Did you do it in one or?
[d2fcj20] (score 3, diepte 1 OP) It was great! I would recommend every trail in the Catskills. More specifically, the Escarpment Trail peaks were all awesome and I love the Devil's Path peaks. The Northeastern Catskills arey favorite part of the chain.
[d2fetta] (score 3, diepte 0) I'm having trouble rolling outta bed today after hiking 5 miles that wasn't even 1/4th of the elevation that you hiked. You are a beast!!!
[d2fos96] (score 3, diepte 0) Surprised that's only 3000 calories to be honest... I would expect 6000 with those elevation gain and distance.
[d2f5ash] (score 2, diepte 3) Have you tried runkeeper?
[d2fel0v] (score 2, diepte 3) Alltrails maybe
[d2fr36r] (score 2, diepte 4) Hiking novice here, used alltrails for a few years.  Love it.
[d2frzx7] (score 2, diepte 5) I like it for when I'm traveling through a new area for work or whatever. Easy to find interesting trails.
[d2g11bq] (score 2, diepte 3) I use "S Health" that came with my samsung s7 edge but im not sure if you can get it on the play store, maybe an apk off the internet. But again the app is great!
[d2feslm] (score 2, diepte 3) For 23.23 mi. so I guess so.
[d2fjzaw] (score 2, diepte 2) Damn, booking.
[d2f195a] (score 2, diepte 0) Nice pace.
[d2fmmaf] (score 2, diepte 2) Explanation of your post gets more points than your joke. That's some next level karma whoring right there, I applaud you good sir/madam.
[d2ft44u] (score 2, diepte 3) You can make any kind of pun and get karma. 

I hate puns
[d2fc7xo] (score 2, diepte 0) Hey, I live right in the area. How was it? Any peaks you would recommend?
[d2ffcg3] (score 2, diepte 2) Any good day hikes that you know of. I've been doing the ones around Lake George and I'm looking at getting into the Catskills and the Adirondacks
[d2fp5zs] (score 2, diepte 1 OP) I don't really trust the app's calorie estimation. It's fun too luck at but there's no way for an app to be able to get a good read on how much you burned. I agree that it was probably well over 4k.
[d2fyyx6] (score 2, diepte 2) Well over... Hiking 23 miles with significant elevation changes? No doubt that's 6k + calories.
[d2exjba] (score 1, diepte 0) And now I want to go skiing.

Nice hike though...hope you enjoyed it.
[d2fdck5] (score 1, diepte 4) How's the navigation feature? I'm eyeing an Ambit2.
[d2fhegd] (score 1, diepte 5) It's not meant for navigation. The Ambit line, as well as GPS watches from other manufacturers, are meant to record the route. The only navigation, and I use that loosely, is a route you've setup ahead of time and while in the course of following the route you'll receive some guidance. The only watch that has actual maps is the Garmin Epix.

That being said, I have an Ambit3 Peak and wouldn't trade it for anything else right now. When I want additional help on the trail, I take a Garmin Oregon 650 that's loaded with various maps.
[d2g16zz] (score 1, diepte 5) basically what \u\user_none said. I've never used any navigation feature. I only use it to record where I've gone and if I'm hiking I take a physical map. I never attempted to try create a route but I know you can upload or create one en route by creating way points (I've tried it a couple times on a run but usually know ahead of time and it's not completely necessary for me). I've just never used it. I'm sure on the newer ones it's more intuitive and has a better interface.
[d2fhghw] (score 1, diepte 4) AlpinQuest is an old stand by and works offline. It's more of a mapping app but does track the basics.
[d60kbql] (score 1, diepte 4) I highly recommend [Roots Rated](https://rootsrated.com).
[d2fc3m5] (score 1, diepte 1 OP) Overall it's in good shape.
[d2fe5lk] (score 1, diepte 2) Is that one way?
[d2ff091] (score 1, diepte 3 OP) Yeah, we spotted a car at the other end.
[d2f31oa] (score 1, diepte 0) Nice. My friend and I are going for Devil's Path over the summer. Might have to try this one too.
[d2fp3jl] (score 1, diepte 3 OP) I love the Northeastern Catskills, which is probably closer to you if you're coming from the north. Hunter Mountain is great, the blackheads are great, the devil's path region is great, the Escarpment region is great. Further south, Panther, Wittenburg/Cornell/Slide are definite highlights. I just really dig the whole mountain chain. This guy's website has a lot of great guides: http://www.catskillmountaineer.com/hiking-CMBH25.html
[d2ftgbe] (score 1, diepte 1 OP) Believe me man, today I am dead.
[d2fydn8] (score 1, diepte 0) That looks like a fun hike.
[d2feu8j] (score 0, diepte 1) [^(**Mouseover** or **click** to view the metric conversion for this comment)](http://fiddle.jshell.net/ConvertsToMetric/xhk4y5h5/show/light/?5%20miles%20=%208.0%20km%0A "5 miles = 8.0 km
Post feedback in /r/ToMetric")
[d2fyz4v] (score 0, diepte 3) [^(**Mouseover** or **click** to view the metric conversion for this comment)](http://fiddle.jshell.net/ConvertsToMetric/xhk4y5h5/show/light/?23%20miles%20=%2037.0%20km%0A "23 miles = 37.0 km
Post feedback in /r/ToMetric")
[d2f507k] (score -1, diepte 3) For the same reason Google Reader no longer exists.

