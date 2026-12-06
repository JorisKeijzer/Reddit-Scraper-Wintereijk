# Label-batch batch_0224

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
Schrijf het resultaat naar `batch_0224.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1lkuffx, g03jb8, 1p0pol6).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1lkuffx ===
SUBREDDIT: r/medicine
DATUM: 2025-06-26  SCORE: 75  REACTIES: 87
TITEL: So.. any other MDs and RNs get foot swelling or is this just me?
POST (source_id=post):
So.. am a surgeon and god I feel lame posting this because I feel like I should know the answer. But, here goes.

Am I literally the only one with moderate to severe foot swelling on occasion? Am a surgeon, stand a lot. On days I walk a lot there’s not much swelling but if I sit a long time (eg when charting) my feet can get kinda swollen. I think it’s venous stasis related because if I walk a lot that day or wear compression socks (aka my new bffs I wish I had been wearing all these years)  it completely goes down, but tbh it  can be kind of alarming how much swelling I get sometimes.

I have been trying to make best efforts to get healthier since becoming an attending… but before I stress to rush to get labs done and potentially tank my disability insurance I was just hoping other nurses and MDs might be able to reassure me that sometimes they get pretty swollen feet too and that this is not just a me thing? Thanks in advance for any reassurance, please don’t flame me

Edit: literally all of you have been so kind and compassionate with your responses. What a great community. I really appreciate all the tips everyone gave and I’m going to put all of these into my repertoire. I’m also gonna take this as a wake up. Call to get healthy. Even if nothing is wrong, and we all experience swelling, it was a nice reminder for myself to get my labs done and do all the things I need to take care of myself. So much love for all you for helping reassure my I’m not about to drop dead from CHF in the next week

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mzuvy8b] (score 134, diepte 0) Used to get foot and ankle swelling before I started using compression socks- Sockwell are my favorite
[mzutovv] (score 75, diepte 0) Intensivist here: happens every shift. 2+ and sometimes even 3+ depending on the shift. I average 5 miles a shift on the stepometer plus standing for procedures. 

Knee high compression socks are a game changer.
[mzuxyw3] (score 66, diepte 0) Same.  Outpatient mostly with inpatient consults about every 4th week. 

A few years ago I brought it up to my pcp, but it was morning and no pitting.  

It worse when my weight is up and when I’m exercising less regular.  I’m likely salt sensitive too.

I think it’s reasonable to check urine for protein, check bp, consider echo…I would do this if my patients reported this as a new concern, but probably just some venous stasis vs minor capillary leak?  Worsened by not pumping the calves enough.

I’m glad for this post because I’m almost embarrassed by it, but it’s just part of being alive and aging.

Sometimes I show students/residents/fellows/colleagues for fun or dramatic effect.  (Rarely I show patients who are c/o of this and leaning into the second half of their century, to help reassure them that it can be in the normal range.)
[mzux57h] (score 32, diepte 0) Get some compression socks 

Also find a functional podiatrist and get evaluated to see if you have something like a flat or cavus foot or something that you could get corrective inserts for
[mzvw8vg] (score 26, diepte 1) Agreed. Tried 2 other brands, hate them and sad I wasted the money. For non-medical grade compression, Sockwell is the way to go.
[mzv42c4] (score 14, diepte 0) Nope, not the only one. Started getting that my first year out of residency. Compression socks galore now.
[mzuzwdv] (score 13, diepte 0) Wait, why would anything tank an existing disability policy?  Doc, get checked out if you’re worried!
[mzv38e1] (score 13, diepte 0) This is normal and if it doesn’t happen on the other days/is gone when you wake up in the AM, your pcp isn’t going to do anything but tell you to move more and wear compression stockings.
[mzwd90f] (score 9, diepte 1) Sockwell is the best. I’ve tried lots of options, and Sockwell is worth the money.
[mzysu5o] (score 9, diepte 2) also get at least 2 pairs of podiatrist-approved shoes so that your shoes can "breathe" and decompress every other day.  I find my shoes last 4 times as long if I have 2 pairs to rotate rather than just 1 pair I wear every day.
[n00200e] (score 9, diepte 1 OP) Omg. This was the most empathetic reply I could have asked for. I’m def gonna get the gold standard workup done with all the stuff you described but honestly you mentioned everything I’ve been noticing and I’m so grateful to you for shedding some light on it. Man aging is hard but honestly  ngl aging as a doctor or as anyone in healthcare I feel is slightly worse bc a) you know what the worse case scenario is and drive yourself nuts b) you literally can’t stop some of the precipitating factors. In any event I cannot thank you enough
[mzve0xj] (score 9, diepte 0) Yes. Compression socks are my best friend- I’ve been wearing them since I was a teenager working in a pharmacy. Pro Compression Marathon are my favorite. 20-30 mmHg knee highs
[mzyviag] (score 7, diepte 2) Sockwells are great but I prefer Bombas. They seem to last longer and are the best ones I’ve tried.
[mzvqwjz] (score 7, diepte 0) Compression socks + calf pump while standing still for long periods of time. I don't have this problem *yet* but probably 60-70% of our team wears compression socks. I should start...
[n001ddd] (score 5, diepte 3 OP) Ooh I’ll try one! Have loved Sockwell but willing to throw lots of money at this problem lol
[n001pla] (score 5, diepte 4) I was a previous sockwell stan but am shifting over to bombas. I do 8 hr cases pretty regularly and no issues
[n001an9] (score 5, diepte 2 OP) Appreciate you so much. Just got Sockwell a few weeks ago and literally have zero swelling with them. Very grateful to you for taking the time to reply. Gonna go buy like 10 more pairs now
[mzycrva] (score 5, diepte 2) Agreed, and you can find them on sale frequently at Sierra and (surprisingly) the Container Store (in their travel section).
[mzuyarg] (score 5, diepte 0) I wear compression socks all the time…
[n003lb3] (score 5, diepte 1 OP) Yes it is definitely not persistent and it completely goes away when I wear compression stockings. And I have definitely not been exercising much for the past year. So I plan to make some changes. I really, really appreciate the reassurance. Gonna go get checked out regardless but all of your kind comments will tide me over and cause me not to stress until I can actually make time to go see the PCP. Which means I should probably find a PCP first sigh…
[mzwpbkl] (score 5, diepte 0) I’m just a med student but my feet would kill me when I was on surgery or OB. I was also a lot heavier at the time so of course that’s a factor. 

I would wear compression socks and Oofos
[mzxwr86] (score 4, diepte 1) Ditto, what he said.
[n00303y] (score 4, diepte 1 OP) Dahhh literally thank you. I was thinking I’m gonna need to get on some entresto like yesterday
[mzw2w1f] (score 4, diepte 0) Get some labs and and echo just to be sure.
I’ve diagnosed amyloid this way.
I don’t think you have amyloid, but it’s better to look
[n002jrn] (score 3, diepte 1 OP) I am so grateful to you for this reply. Thank you for sharing your experience with me. I’m definitely gonna start using my stepometer instead of leaving it on my desk. And maybe I’ll get one of those under desk cycling things and I’m gonna try to walk several miles like you  on the days. I’ve been doing admin work like charting. I totally agree about the compression socks. I’ve noticed complete resolution on the days  I’ve used them and then on the days I forget and am sedentary the swelling is right back. Again, totally appreciate you, feel less alone and less like I’m a ticking timebomb
[n006e3s] (score 3, diepte 2) I downloaded an app on my phone that is a stepometer. Easier than buying a new gadget.
[mzyuwov] (score 3, diepte 3) The container store? Wow! I never would have guessed lol
[n0016md] (score 3, diepte 1 OP) Literally appreciate you so much. I actually got Sockwell a few weeks ago and holy hell they make a huge difference. Like zero swelling with them on. About to go buy like 10 more pairs. Thank you
[n003e5f] (score 3, diepte 1 OP) Oh no, I am definitely going to get checked out. You’re absolutely right. I gotta take care of myself. But the reassurance in the middle of the night when I was spazzing out from all these kind comments help me out a lot. In all likelihood, I don’t think my disability insurance will be affected by something if it’s found, but definitely back of my mind  you worry about it a little.
[mzw2b7a] (score 3, diepte 0) Probably normal, but I'd echo what someone else said, if it's a significant change for you it doesn't hurt to get some screening labs.
[n006h4r] (score 3, diepte 1 OP) Oh whoa.  Ok. I definitely was planing on doing labs and an echo at some point regardless so I really appreciate this. I mainly posted because I was seriously stressing out that it was something super serious overnight and it really helped to read everyone’s replies that a lot of people go through this.
[mzwbscl] (score 3, diepte 0) Compression socks are where it's at
[mzwo0du] (score 3, diepte 0) Just started in the past year. I do get regular labs for other stuff anyway and my doctor isn’t worried. Compression socks are your BFFs. I also bring them on planes now.
[mzwp5t3] (score 3, diepte 0) Definitely compression socks. 

I had this worse when I was full time. Now I work part time and don't need it, but the compression socks helped immensely with the swelling and pain. I used to get a lot of pain in my calves and feet from standing all day.
[mzwtbsa] (score 3, diepte 0) Compression and well fitting shoes (HOKA or ALTRA are my favs). 

Standing calf raises will help as well.
[n00a90q] (score 3, diepte 2) I advise my patients to continue conservative measures (compression, exercise, elevation) until symptoms break through, and then consider ablation.
[mzxpkp3] (score 3, diepte 0) Pgy7 surgery fellow. Have been wearing compression socks from day 1 of residency except on super light days. Still get swollen and achy after long cases (like 8+ hour single cases without a sitting break in between). It’s not super bad but definitely notice and the little imprints from the sock design stay in my legs for a while. 

I try to put my legs up at night if I can and husband (anesthesiologist - no edema complaints lol) and I invested in tempurpedic within the last year. Nice to use for elevating overnight and also some lumbar support after those body wrecking OR days. I have noticed it helps some. Pricey but worth it imo to expedite recovery.
[mzzbrcy] (score 3, diepte 0) If this happened relatively recently this needs to be evaluated. 

  
\- Are your Blood Pressures normal? Do you drink lots of fluids? Do you move around at all whilst doing procedures? 

  
\- Calf raises, compression socks, foot pedal whilst doing notes, something to keep your feet active and moving. 

  
\- But, I am a Nephrologist, so I would also want to check your Urine Protein to Creatinine Ratio, your blood pressures, and your Magnesium / Potassium / Bicarb.
[n00dhzd] (score 3, diepte 0) In addition to compression socks (which I've worn religiously since medical school because my legs and feet would swell and hurt like hell), also consider getting SCDs for your home. They range from cheapo $30 Amazon ones to advanced recovery ones like Hyperice (often used by high-level athletes). After a long shift, a bit of time with those babies will have you feeling much better!

Also, as an aside: when I worked in a former Soviet republic, the surgical culture there was that it was almost mandatory to see a massage therapist at least once a week. It wasn't just accepted but expected that this would be part of your longevity plan. Something to consider.
[n01ic6w] (score 3, diepte 0) Everyone has great points.

The only thing I'll add is to check (or have someone check) for varicosities. I was an R4 gen sx resident who had religiously wore prescription (20-30mmHg) compression stockings since day one of residency, and I wore a skirt to work for some reason. The night charge nurse commented on my varicose veins, and then my now-husband said they'd been there for years. I hadn't noticed at all. 

I'm not talking about little superficial veins, more like my saphenous system is shot and a giant bag of snakes, because worms don't get to 1.5-2 cm diameter. I have a 3cm difference in leg circumference at the end of a normal day with my more affected leg (and have had all the imaging to rule out clots, may-thurner, etc). A couple of pregnancies didn't help. 

Anyhow. I have an appointment to see what my friendly neighbourhood vascular surgeon can do about it in a couple of weeks.
[n001ivu] (score 2, diepte 3 OP) Whatttt that’s crazy. Thank you for the tip.
[n001h1f] (score 2, diepte 2 OP) Really appreciate you. Got some Sockwell a couple weeks ago and have zero swelling days I wear them. Gonna go buy like 10 more pairs now lol. Wish they had some cuter colors
[mzxm3t1] (score 2, diepte 1) I really like Vim & Vigr as well!
[n001l6v] (score 2, diepte 2 OP) Appreciate this recc!! Thank you
[n006i3n] (score 2, diepte 3) np!! my absolute favorite is the moisture-wick nylon
[mzy26ml] (score 2, diepte 1) CEP graduate compression socks are pretty solid
[n002wxc] (score 2, diepte 3 OP) Ah yes this needs to be done! I haven’t bought shoes in the past couple of years so this is def on the list of things to do. Very much appreciate this tip!
[n002sgw] (score 2, diepte 1 OP) I just tried Stockwell a couple weeks ago and holy hell they have made such a huge difference. Like literally no swelling on the days I wear them but on days I am sedentary and don’t wear them, the swelling comes right back. I will definitely see if an insert will help because the swelling is a little worse on the right foot and I am pretty sure I have some pes planus going on. Again super appreciate your input and the great suggestions
[n003xou] (score 2, diepte 1 OP) Ah thank you! Yes got some a couple weeks ago and they def make a world of difference!
[n003734] (score 2, diepte 1 OP) You are so kind. I literally wish I had listened to friends in residency. Appreciate you sharing your experience. I got Sockwell a couple weeks ago and they have made such a huge difference. On days I wear them I have literally no swelling but then on days I don’t wear them because I’m just at home and sedentary charting, the swelling makes my feet look like straight up Teletubbies. So proud of you for taking care of yourself from a young age. I will have to start now.
[n004dox] (score 2, diepte 1 OP) Sadly I just learned this a couple weeks ago. Idk why tf I am so tardy to this party
[n004kca] (score 2, diepte 1 OP) I really appreciate this reply. I’m definitely going to go load up on the compression socks, because as you described, they have been a huge game changer for me. When I wear them on days, I operate, I don’t have any swelling when I get home. But on days, I am at home charting and not wearing them, that’s when I get the swelling. The swelling completely goes away in the morning. So I gather it’s just venous issues, but I definitely need to be like you and get checked up more regularly. I really appreciate the reply and the empathy.
[n006pqv] (score 2, diepte 1 OP) I really appreciate this so much. I got personally acquainted with  compression socks for the first time just two weeks ago (which is embarrassing because I literally prescribe  them for some of my postop patients) and holy hell they have made so much of a difference. On days I wear them I have zero swelling but on days I don’t wear them. I have a ton of swelling. I will go out and buy like 20 to 30 more pairs now lolol
[n003w1e] (score 2, diepte 1 OP) Yes am definitely a little heavier than usual right now. And I am doing the compression socks and they make a world of difference. I can’t believe I didn’t do this when I was your age. I’m so mad at myself lol. Proud of you for taking care of of yourself from the get go. Also, best of luck to you. You can always PM  me if you need career advice. Also wtf are oofos lol, gonna go chat gpt those now
[n006brz] (score 2, diepte 1 OP) I got the compression socks in, but I am definitely gonna do the standing calf as I suggested. I have not been doing them. Also, I just tried Hokas for the first time, the Gaviota 5’s and I am in LOVE (after years of slamming it with New Balance and ASICS). Damn they  are expensive tho.  But seriously yo thank you for the suggestions. Much appreciated
[mzwueaa] (score 2, diepte 0) Pop on over to ultrasound and have the tech do a quick and dirty venous insufficiency scan. But if compression is doing the job, no need to go for venous ablation (yet).
[mzxmimh] (score 2, diepte 0) Also watch what you’re eating. Cafeteria food, restaurant food, prepared foods are loaded with sodium. As I got older, I became more and more salt sensitive, labs being otherwise normal. That said, please tell your doc if the easy things (diet change, compression socks) don’t fix it.
[n005vxw] (score 2, diepte 1 OP) Oh dude this is solid advice. I will totally make the changes. Compression socks (which I literally just discovered two weeks ago and I’m ashamed that it took me this long to discover because I literally prescribed them to my patients) completely got rid of the swelling on days I wear them. The days I don’t wear them the swelling is kind of severe. My diet has been absolute shite though since I became an attending so I will totally work to fix that. It’s literally like I know these things in my head, but for whatever reason I don’t do them I need to get my stuff together. Again I cannot thank you enough for your advice.
[mzxpr1i] (score 2, diepte 1) Oh and I use pro compression brand socks and usually do a bulk deal of 5 pairs on sale. They seem to hold up well with compression over time and lots of washing.
[mzxqens] (score 2, diepte 0) Mine don't swell, but damn they hurt if I don't wear compression socks. I never had to wear them in residency (bc I was in my 20s), started wearing them as a fellow on long days, and now I have to wear them every day at work. As long as I wear compression socks, I have little/no pain.
[mzyc5ua] (score 2, diepte 0) I always wear compression socks on days when I’m operating. Started doing it back in residency, now pgy10+. Whenever we had holiday white elephant gift exchanges in residency, compression socks were a popular gift (usually coupled with a bottle of vodka or something).
(34 reacties met lagere score weggelaten)

=== THREAD g03jb8 ===
SUBREDDIT: r/medicine
DATUM: 2020-04-12  SCORE: 154  REACTIES: 72
TITEL: SARS2 aerosolizes over a dozen feet from patients
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fn7ktn3] (score 91, diepte 0) To be honest, I took this study as somewhat reassuring given the low number of positive tests on a general ward. Obviously the ICU is going to be high risk for aerosolization. I'm not sure that it's explicit evidence of airborne spread, as if so we'd expect to see similar contamination on wards. I think it just speaks to the number of aerosol generating procedures and potential circuit leaks taking place.


Also remember this is detection of RNA, not necesssrily viable virus.
[fn7jp6r] (score 79, diepte 0 OP) Are there still people saying this isn't airborne? This study basically says anyone in the physical proximity of an ICU needs full airborne PPE at all times
[fn7pgx6] (score 71, diepte 2) I'll be curious to see the results when antibody tests become widely available. My hunch is that a lot of HCW were asymptomatic carriers.
[fn7zppl] (score 68, diepte 0) Having viral particles replicated by RT-PCR is not the same as having a high enough viral inoculum to cause the illness. 

Studies have been made with influenza and a viral shroud up to 3-6 feet radius was detected. This does not mean you will get the disease.
[fn7rf96] (score 66, diepte 2) Probably would be if hospitals were actually testing their employees. But at least in my neck of the woods, that’s not happening unless they’re sick enough to be in the ED themselves. Otherwise, people have just been told to take their temp before coming to work.
[fn7uc5b] (score 54, diepte 2) This whole thing is a spectrum of qualities. Symptoms range from none to you're dead. Transmission includes direct contact, droplet, and airborne. Viral load matters except for when it's a kid and then they can be totally asymptomatic with super high viral loads. 

This thing follows no rules.
[fn7kc2h] (score 40, diepte 1) To be fair it’s not like it is airborne or not, it’s more of a spectrum of qualities, though I do agree in that this thing seems pretty airborne...
[fn9ewsy] (score 27, diepte 2) Coughing generates Flow rates of >400L/min, coughing is much more aerosol than intubation

https://www.atsjournals.org/doi/full/10.1513/AnnalsATS.201406-264OC
[fn8jygs] (score 26, diepte 4) Well, there is a whole sub dedicated to dead HCW.
[fn8cz3q] (score 26, diepte 1) Really good point about the RNA- also makes me wonder whether patients who do test positive but are asymptomatic can actually transmit the virus? Maybe they should do cultures and see if  they actually grow?
[fn9krm2] (score 21, diepte 1) Many of them have limited their practice to emergencies only in my neck of the woods, thus there a much fewer opportunities for exposure. Your hunch that they’re at very high risk is correct, but oral procedures are totally doable with appropriate PPE.
[fn7kvr3] (score 19, diepte 1) hasn't it already been pretty well documented certain procedures that occur in the ICU generate aerosols. I don't see what is new about this
[fn8i9w0] (score 18, diepte 3) "Asymptomatic with super high viral loads."

This seems like it should be an indicator of something.  Are you seeing any adults with super high viral loads but are totally asymptomatic?
[fn85tld] (score 18, diepte 1) Yes. My hospital says droplet / contact except for procedures like intubations.

That is the standard Canada is using. I think it needs to be considered airborne.
[fnaiqrd] (score 15, diepte 0) I will post this every time I see a post/comment like this.


-----

March **10th**: http://web.archive.org/web/20200310024015/https://www.cdc.gov/coronavirus/2019-ncov/hcp/caring-for-patients.html

> Use Standard Precautions, Contact Precautions, and **Airborne Precautions and eye protection** when caring for patients with confirmed or possible COVID-19

March **11th**: http://web.archive.org/web/20200311065835/https://www.cdc.gov/coronavirus/2019-ncov/hcp/caring-for-patients.html

> Use Standard and Transmission-Based Precautions when caring for patients with confirmed or possible COVID-19.

-----

Nothing changed in those two days besides the sudden realization that there is not enough PPE to recommend proper guidelines. The CDC has seemed to decide public health is more important than individual health.

Somebody had to make a decision to explicitly remove Airborne precautions - either they had evidence supporting their decision or they willfully put HCW at risk. Given this paper, you'd have a hard time convincing me that it was the prior case.
[fn9yyer] (score 14, diepte 4) I read that Chinese healthcare workers were getting infected at super high rates before they understood how infectious this strain was. Then they switched to full hazmat-style PPE and healthcare infections dropped to near-zero.
[fn9sddg] (score 13, diepte 1) A disproportionately large number of HCW deaths are in ENTs and other groups performing head and neck surgeries. There was a statement from Stanford’s ENT department with references attached regarding this.


https://reddit.com/r/medicine/comments/flunon/warning_from_ents_about_covid19_in_the_upper/
[fn9rwcr] (score 11, diepte 1) Well, we know SARS can spread from at least 1.5 meters with a curtain in between.
[fnb1ek8] (score 10, diepte 1) Aerosolization does not mean airborne. 

Think of Covid as a waterfall. If you stand under it you’ll drown. If you stand 12ft away you’ll still breath in aerosolized water but you wont drown. 

Think of measles as a waterfall of liquid parathion. If you stand under it, you’ll die. If you stand 12ft away and breath in aerosolized parathion, you’ll die. 

Covid is not airborne. Measles is.
[fn9kd7g] (score 10, diepte 2) Sure, but that doesn't mean it's necessary; it just means they're being paranoid. Don't get me wrong, I'd rather err on the side of caution, and I'd love a fresh N95 for all of these patients, but I'm not convinced of airborne type spread. I think it's far more likely that this is analogous to RSV in healthcare settings: similar R0, spreads via droplet/contact, but is highly infectious and tends to spread despite precautions, due to poor donning/doffing/hand washing and due to its sheer infectivity.
[fndfijw] (score 9, diepte 2) > To be fair it’s not like it is airborne or not,

Agreed. Technically, it is not airborne. Unlike Measles where individual virus particles can survive in air, SARS-2 requires a host material (aka a droplet). That being said, SARS-2 seems to have an above average aerosol risk - to the point where droplet precautions simply aren't enough. 

When droplet precautions aren't enough, airborne precautions are the next appropriate level of precaution.
[fn9pkb1] (score 9, diepte 2) Can someone enlighten me on viral cultures? Never gave it much thought, but how does it actually work? Which cell line is used etc
[fna03rv] (score 8, diepte 6) https://www.reddit.com/r/medicinememorial
[fn9yi2w] (score 8, diepte 3) A bunch of different cell lines can be used - anything that expresses an ACEII receptor, in theory (there was a paper from SK/China that used T cells... and now some corners of the internet are calling this the new HIV...). 

In practice, you want to use a model of human airway epithelial cells, because those are the cells that are most likely responsible for severe disease + initial infection.

Old school viral culture: essentially you grow the human cells without virus so they cover the entire surface of a cell plate, 1 layer thick. Then, add virus. Where the cells die as a result of infection, there will be gaps in that monolayer. The amount + speed of cell death corresponds to infection

New shiny method of viral culture: Grow human cells, add virus. Then use RT-PCR on supernatant. If there's more virus in the supernatant than when you started, viable virus must be present. RT-PCR can be used to quantify the amount of virus by seeing how many PCR cycles it takes before you detect the virus + other methods too. Fewer cycles = more copies of the virus in the initial sample.
[fn9t29z] (score 8, diepte 3) My question was just more targeted towards your "low number of positive tests on the ward" comment. If their PPE is more significant in its protection of healthcare workers, it's hard to compare then, no? If they were all wearing PAPRs and N95s, then that might explain their low incidence of infection even if this is aerosolized.
[fn9n2yg] (score 8, diepte 2) They only recently limited their practice and there was already community transmission before then. Not many dental practices had N95/P2 masks until shit hit the fan and most only had level 2 masks.
[fnc851q] (score 7, diepte 4) I'm pretty sure almost everyone in the 2-3 units I work on have been infected. Including day/night shift employees. 85% of people have been sick at one point over the last 4 weeks. Mild fever/diarrhea, almost universal complaint of chest tightness amongst everyone. 

No one has been super sick though. One nurse her entire extended family is positive, 6 people, but she hasnt been tested and only had mild symptoms. No way she isnt positive. We all are. Our protocols were too poor in the beginning.
[fna4hpg] (score 7, diepte 2) We have been seeing a lot of nosocomial infections in patients. So my manager decided to test the nurses since it’s a high risk patient population (oncology). Most of the nurses are (+) although the sample size is pretty small to make that conclusion. 10 asymptomatic nurses tested positive out of 15.
[fncawvi] (score 7, diepte 3) are they asymptomatic or presymptomatic?  


and I'm sorry that y'all are dealing with that. I am already a ball of nerves, worrying that I am an asymptomatic/presymptomatic 'rona carrier who is going to spread it to vulnerable patients, but at least I only have one patient at a time and not all of my patients are in a high risk category.  


i am thankful that feel healthy but i worry all the time, with every patient and with every grocery store transaction, that i'm an asymptomatic/presymptomatic carrier.  


i feel so dirty all the time and not at all in the fun, sweaty, lip-biting, & exciting way.
[fn9jlsn] (score 7, diepte 1) Isn't the PPE in chinese hospitals far better than ours? I saw pictures/video that made it look like they were all getting PAPRs...
[fn9sa2m] (score 7, diepte 0) We're supposed to be in N95 or PAPR for an aerosolizing procedure... but a cough isn't aerosolizing?
[fn9jjo0] (score 6, diepte 3) V underrated comment
[fna6a82] (score 6, diepte 1) We're only doing emergencies now, and avoid aerosol-generating procedures as much as possible. No drills, no irrigation, no rinsing, no ultrasonics. Pharmacological + non-operative treatments if possible even if they're only temporary measures.
[fn878c4] (score 5, diepte 4) They only offer guidelines
[fn8cqcj] (score 5, diepte 3) Even if people weren't tested, wouldn't you expect a lot more doctors and nurses getting sick and even dying then, if indeed this was airborne?
[fn9wscb] (score 5, diepte 3) Over here in Southwest Finland, in my city they cancelled all public dental appointments on March 17th. First there was talk of it on the 16th, then they posted about it on social media somewhere around 8am to confirm it's true, and then I got a call about 30 minutes later that my appointment has been cancelled.

Then I got another call an hour later that another appointment had been cancelled, they ended up expanding how far back they'd be cancelling appointments.
[fn9z6kl] (score 4, diepte 3) Various cell lines are used. I’m sure an actual virologist can tell you more about how to choose one, but the number one requirement is that they must be permissive of viral infection, i,e., able to be infected by most viruses (or more importantly, the virus you’re studying), without having the necessary receptor for viral entry.  I specifically remember using BHK cells for my few virus experiments, but I’m not sure how common these are across different viruses. 

Essentially, the cells are grown in a culture dish, virus is added, and you begin looking for cytopathic effect (CPE). If the the virus is alive (and not just viral RNA), it will begin to kill the cells. If the viral dose was small enough, this becomes obvious in that you start to see patches of cells dying off. The virus infects one cell, that cell begins to die and the replicating virus begins infecting neighboring cells. So, you start to see death in an inward-to-outward kind of way. You can stain these cells after a certain point of time, count the number of dead cell patches, and infer the number of viruses you originally infected with if it was diluted enough. 

If the viral dose you gave the cells was very high, you can’t necessarily quantify how much you added, but essentially you’ll see massive cell death of your culture instead of patches.

Edit: typos
[fn949mo] (score 4, diepte 0) This makes sense. I mean, we need something to explain the ridiculous contagiousness of this virus. Transmission prior to symptoms is a good one too.
[fn9ijhr] (score 4, diepte 0) Doesn't explain why dentists or hygienists aren't dying by the dozen as they produce huge amounts of aerosoles for most of their procedures and are in super close proximity to the nose and mouth. It really is a curiosity.
[fnfcdyo] (score 3, diepte 4) These individuals were well described from the original SARS and MERS pandemics, they are called Superspreaders. 

It takes quantitative RT PCR to distinguish them.
[fndziax] (score 3, diepte 4) And the weirdest thing is how uninterested CDC is in talking about the issues with coughing. I think they/the white house are worried about hysteria. Honestly!

I think there are basically zero true conspiracy theories in this world. But I chock this one up to plain old incompetence/negligence.

*Why attribute malice to what you can just as easily call idiocy.*
[fn8lck9] (score 3, diepte 1) ? most countries are saying is not airbone, why? cause the WHO says is not

and the WHO is wrong
[fna03k9] (score 3, diepte 4) Looks like we had posted around the same time. ACE2 wouldn’t be completely necessary to demonstrate live virus, but would be especially useful if you want to demonstrate you’re growing virus with the correct receptor. Any idea which method has been used more for SARS-CoV-2 (ACE2 expressing cells or generally permissive cells)?

Also just curious, have you done the RT-PCR method? I’m curious what the threshold is where you can definitively say “there is more viral RNA here than there was before.”
[fna2t0y] (score 3, diepte 5) No, sorry, I don't know anything about the RT-PCR method other than that it exists :( I haven't used PCR much myself, so I'm still trying to get used to interpreting experiments that use it
[fnahwew] (score 3, diepte 4) This study isn't looking at health care infections, it's looking at detection of viral RNA on various surfaces and in the air at certain distances from patients. So what's reassuring is the low number of positive results from various objects and places around the COVID ward. If this was an airborne infection this would be less likely.


This study has nothing to do with infected health care workers and can't comment on infection rates because it detects RNA, not whether there's viable live virus in the samples.
[fnfc7jv] (score 3, diepte 1) This is a critical point. There different ascending levels inoculum in order to cause seroconversion, infection and severe disease. This obviously varies by virus.
[fncjtkq] (score 3, diepte 0) This type of study or findings should be taken with some dose of rational skepticism for the following reasons. The quality of science and information in the publication is mediocre. 

The study provides no figures to show valid positive quantitative Real-time PCR graphs for positives samples in ICU and ward areas. The study fails to mention which set of PCR primers were used for detecting ORF1ab and N genes that are conserved in coronaviruses to qualify as positive samples. In other words, how we can check for the specificity of ORF1ab and N genes for SARS-CoV-2 (or COVID-19) as being present in these samples as opposed to other commonly occurring strains of human coronaviruses such as HCoV­229E, HCoV­OC43, HCoV­NL63 and HCoV­HKU1 that are continuously circulating worldwide in human population. 

Most aerosols droplets greater than 50 uM fall to the ground even in 6-8 feet radius. The study checks for SARS-CoV-2 (COVID-19) viral RNA on various surfaces and air samples, but fails to isolate or detect presence of virions or viral particles that are infectious from these samples. The detected viral RNA could be incomplete viral genomic RNA (or partially degraded viral RNA) that can be picked up by RT-PCR methodology. Degraded RNA is not same thing as infectious viral particles or fully functional virions. Also, there is no way to translate or correlate quantity of RNA copies per ml. in positive samples despite some glaring technical limitations of this study to original viral loads in collected swabs of various sampled surfaces and air.
[fndxwmt] (score 2, diepte 3) But there will be problems in PPV and the extremely low prevalence. Lots and lots of false positives to come.

I think it's important we do sero-surveys, but the results have to come with a MASSIVE grain of salt.  


Should be better on a survey conducted just in HCWs, but still won't be perfect. I hope there are a lot of asymptomatic carriers too.  


But you also ave to remember there will likely be an association between symptom severity and strength of IgG response. There is such an association for many other viruses/diseases, just like there is sometimes with viral load and incubation period:

\-[Cedar Allergies](https://pubmed.ncbi.nlm.nih.gov/19054927/)

\-[SARS (2003)](https://wwwnc.cdc.gov/eid/article/11/11/04-0659-f2)

\-[SARS-CoV-2](https://www.medrxiv.org/content/10.1101/2020.03.02.20030189v1.full.pdf) (pre-print from Shenzhen)

\-[Puumala (a hantavirus)](https://www.sciencedirect.com/science/article/pii/S1198743X14608648) actually had the inverse relationship: Low IgG correlated with more severe disease. But PUUV is a different beast and fatality is very related to viral replication in the kidneys.
[fn7ye4g] (score 2, diepte 3) Isn't the CDC and/or FDA limiting who can be tested?
[fncc8f2] (score 2, diepte 5) If that's the case, then why are people even bothering to wear PPE? Because it makes us feel safe? I'd be interested to see a study on healthcare worker infection rates and mortality compared to the general public.
[fngzpsf] (score 2, diepte 6) I honestly don't know. I say the same thing almost daily at work. 

Infection control isn't something you can half ass unfortunately. Our Healthcare worker skew to the younger side though so that might be why no one has been extremely sick. 

We have had multiple longterm patients getting sick and testing positive now though and we believe the staff is infecting these patients that came in for something else weeks ago. One of them died the other day unfortunately, and tested positive post CPR. We did CPR on covid positive patient with no PPE. Its all locked up and there was no extra in a designated area in case of an emergency. A few of us had on surgical masks, the ER doc had full PPE. Everyone else nothing. 

These exposures keep happening over and over and at this point I don't even care. I talked to anyone who would listen, CNO, CEO, infection control, and so did some of the doctors (who are awesome) and it didn't matter. Finally they enhanced protocols when 2 docs threatened to stop sending patients to our hospital because they didn't feel safe even stepping into our hospital. But it was too little too late.
[fnceyov] (score 2, diepte 4) Most of them are fine, so I’m guessing just asymptomatic.  

Stay safe out there though. You guys are the first responders!
(19 reacties met lagere score weggelaten)

=== THREAD 1p0pol6 ===
SUBREDDIT: r/pharmacy
DATUM: 2025-11-18  SCORE: 24  REACTIES: 60
TITEL: Best shoes for standing up all day?
POST (source_id=post):
Hello! I’m a pharmacy student on my final year (finally!) and I just started an internship in a pharmacy for 6 months. After two days of doing a 9am to 8pm shift without breaks, my feet are literally killing me. What shoes would you recommend besides the usual running shoes? Hiking shoes maybe? Thank you in advance👩‍⚕️🐍

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[npkk8v7] (score 40, diepte 0) Standing 11 hours a day, at one point it won’t matter the kind of shoes you’re wearing. I would recommend a damn break and a chair. You’re not getting paid. I let all my students sit.
[npkksoc] (score 28, diepte 0) No shoe solves this.  Custom orthotic inserts and compression socks can help any shoe to a certain point.  Perhaps a leaning stool might help.   This notion that we should stand for hours on end is antiquated
[npkkvo6] (score 14, diepte 1 OP) I am getting paid because it is mandatory where I live but this pharmacy runs like a factory. We’re 10 behind the counters and patients are still queuing up so breaks aren’t really an option…
[npkjtuu] (score 10, diepte 0) Hoka Bondi, asics gel nimbus, or brooks ghost max. The extra cushioning does wonders for standing on concrete. The only issue is youll go through about a pair every 6 months or so
[npkxfxl] (score 7, diepte 0) Favorite tennis shoes

Good (aka new) insoles (store bought is fine because overtime, they flatten out anyways)

Compression socks (at least 25mmHg strength- Amazon)

Stretches - ones that target all angles of your leg (hamstrings, quads, calves) AND joint mobility stretches

Lift / raise legs end of day so gravity helps being blood and fluid back to heart faster

Bonus: massage machines on the legs lol
[npldico] (score 6, diepte 0) I've been in retail pharmacy for more than 33 years.  Many of those years I averaged 50-60 hours per week.  That's more than 100,000 hours on my feet, if my math is correct.  I have zero back, hip, or knee issues. I can tell you the 4 keys to zero joint pain after all these years:

1. Be part of the lucky 50-80% that isn't predisposed to joint issues.
1. Maintain a healthy BMI (22-27).
1. Exercise 4-5 times a week.  Mix cardio and weights and workout hard enough to make your shirt wet with sweat.
1. Wear running shoes to work and buy new ones at least once per year.

That's what works for me.  Good luck to y'all!
[npklz29] (score 5, diepte 1 OP) Thank you I thought about compression socks too! And yeah we have very few stools but the rare times we do use them, I noticed patients don’t spontaneously come towards the counter (since I’m short it doesn’t help either). But I agree, completely outdated
[npkvoqu] (score 5, diepte 0) Aside from shoe recs already stated, add compression socks
[nplcako] (score 5, diepte 0) I'm a a monster and wear minimalist barefoot shoes. however like others have said the solution isn't shoes, it's a chair/stool. I have found that a single post wobble stool works the best for me. it's a good balance of relieving pressure off your feet and being able to quickly stand up to councel as needed.
[npkk703] (score 3, diepte 1 OP) I’ll look more into that thank you for the recommendations :))
[npknc3w] (score 3, diepte 1) I second these!! I usually buy two pairs and rotate between them. Also buy compression socks.
[npln3pt] (score 3, diepte 2) Yep I do too. Even rotating though at around 6 months I start to notice a lot of compression and decrease in comfort
[npklabq] (score 3, diepte 1 OP) Not everyday fortunately! I do 35h/week
[npkyrv9] (score 3, diepte 1) Custom orthotics can prevent a myriad of foot, leg & back problems. Definitely worth spending the $ to be fitted & get a durable set.
[npolcie] (score 3, diepte 1) This is the way. Work on your leg and feet strength. Don’t depend on cushioned shoes without working out and being healthy. You’re using a crutch without improving underlying problems.
[npoaepj] (score 2, diepte 2) You want the knee high 30-40mmHg
[npkn7oc] (score 2, diepte 1 OP) Thank you so much for the recommendations, I’ll try to talk to them into the anti fatigue mat :)
[npkwrji] (score 2, diepte 0) Adidas ultra boost
[npkz8k2] (score 2, diepte 0) Nike zoom vomero 5! Make sure to get the men’s styles. I have found they’re more comfortable than the womens!
[npl7da6] (score 2, diepte 0) Nope. You are legally entitled to breaks. You are a new pharmacist and you will be making mistakes. Not taking a break actually increases that risk. I recommend changing shoes halfway through the shift. No shoe is going to do 11 hours long term. Protect your knees, hips and your back preemptively. If you can, really work on your posture. 

I have liked a variety of shoes- On Cloud, adidas ultraboost, brooks ghost and levitate, Nike max air and new balance
[npqdkvh] (score 2, diepte 1 OP) This was super insightful advice ty!!
[npp2id4] (score 2, diepte 0) Tried different shoes but best one for me was the one I got fitted for at the running store. They’d match it with insoles too.
[npxlylg] (score 2, diepte 0) Been using hoka bondi 6 .. help a little for sure 
Good luck 👍
[npkyxg4] (score 1, diepte 2) Where is it mandatory to get paid for an appe?
[npkkmwh] (score 1, diepte 0) You’re doing 11 hours a day for an appe?
[npqcotg] (score 1, diepte 2 OP) I’ll go check that out then ty :)
[npkmln6] (score 1, diepte 0) Go get fitted at a running store. Switch shoes either midday or every other day. Get an anti fatigue mat to stand on. Wear compression socks.
[npkutsw] (score 1, diepte 2) Bring your own with you every shift if you have to. Solve the problem yourself instead of waiting for approval.
[npko475] (score 1, diepte 0) New balance 530 or on cloudnova
[npkoa5d] (score 1, diepte 1 OP) I’ll look into that thank you!
[npkr1ey] (score 1, diepte 0) Hoka Bondi
[npkwdol] (score 1, diepte 0) I wear business casual and have Dr Scholls dress shoes and they’ve been good for me. I will, however, sit down when I’m doing verification or data entry because fuck anyone who tells me otherwise.
[npl3fwk] (score 1, diepte 0) Cowboy boots, seriously
[npl4f53] (score 1, diepte 0) Hoka Bondi
[npl7z1v] (score 1, diepte 0) Really down to trial and error for the shoes that work for me is Adidas grand court ( or any of their lines that have cloud foam in it.)
I also do 11 to 12 hour days some times on my feet and these feel so soft!
[npl8pgb] (score 1, diepte 0) Clove forte
[npl9txa] (score 1, diepte 0) My New Balances and Skechers have been comfortable but as has been stated, they last maybe 6 months if used daily. 

Going to echo the others about the compression socks. They prevent the ache of tired muscles after a full day of movement/standing. 

I’d also mention the importance of hydration during the day to help ease joint and muscle pain.
[nplatkj] (score 1, diepte 0) brooks!
[nplay0m] (score 1, diepte 0) As a youngster 30 years ago I really liked rockports for the stability and support. Now, 30 lbs heavier and compressed lower back I wear adidas ultraboost all terrain mid. I’ve tried regular low cut ultra boost and didn’t find them as comfortable as the all terrain mid version, not sure why. Gone through brooks, Asiacs, on cloud, Nike and always come back to adidas. Depends on your personal feelings about wearing someone else’s shoes, but until I found what I like I’d cruise poshmark and find what I wanted, and throw out a low ball offer. You can get a decent pair of whatever for 30$ to see how they feel and fit, and then pull the trigger for your twice or so yearly investment new.
[nplb59z] (score 1, diepte 0) Nike Vaporfly they’re expensive but is worth it.
[nplbno2] (score 1, diepte 0) I’m a guy and I prefer to wear dress shoes. I’ve had really good luck with Clark’s unstructured collection. They have softer leather and comfortable soles. They are almost as comfortable as my asics running shoes, but look more professional.
[nplgg9g] (score 1, diepte 0) i wear mainline rick owens ramones nearly every day i throw nice insoles in imo insole is all that matters, i wear dr. scholl’s work replace like three times a year and you’re good
[nplk1s6] (score 1, diepte 0) I use Sketchers Go Walk, feels super comfortable and they make some that look like actual shoes too. The biggest help though was being physically fit - going for a daily walk or run really helped strengthen my leg/foot muscles and get rid of the pain.
[nplt50l] (score 1, diepte 0) ASICS gel nimbus. Hands down the best shoes I’ve found. They do wear out quickly though
[npltoff] (score 1, diepte 0) The shoes don't really matter standing all day takes conscious effort. Bend your knees instead of standing and locking them out, it'll help disperse your weight evenly. Don't lean or favor one side it'll ruin you long term.
[nplw5tv] (score 1, diepte 0) As others have said: custom orthotics! Worth every cent. My advice is to get them as soon as possible. Don't make the same mistake I did. Recovering from injury while standing full time is a long process. The orthotics prevent injury. Their staff will also help you pick the correct shoes for your anatomy.
[npm4tmp] (score 1, diepte 0) 600000% compression socks- shoes will wear out quickly so either getting custom insoles or getting new ones at very least once a year will help but not solve the problem. I have bunions so I do compression socks (love the copper infused ones from costco) and skechers. Still can be a lil sore some days but way less than without. If I forget my socks for a day I am F***ED. 10 hours a day for 13 years now and it's the best combo
[npm6sr0] (score 1, diepte 0) check out [Z-Coil](https://zcoil.com) ~ I got a pair during a crippling bout of plantar fasciitis, these shoes made the difference between barely hobbling and walking pretty much like a normal human being.
[npm8ne5] (score 1, diepte 0) Dansko clogs. Ugly af and it will take you some time getting used to wearing them, but with 10+ years of use, I can’t recommend them enough.
[npmbnhq] (score 1, diepte 0) I have a pair of the Hoka Bondi 9’s in galactic grey. It feels like you’re walking around on clouds. Your feet will thank you soon.
[npmcjur] (score 1, diepte 0) Im going to go against the grain here and say ive had terrible luck with these ultra cushioned running shoes these other people are recommending. I tried asics, hokas, Adidas, all birds, etc. Tried them with inserts to support arches when my midfoot was hurting, tried them with heel lift inserts when I was having achilles tendinitis to shorten the stretch, etc.

I thought fuck it, let me try the vivo barefoot. And no shit, all my foot pain went away when I went to a more natural foot shaped shoe with minimal padding.

We evolved over millions of years to be upright on two feet. Didn't evolve to wear shoes that are too small and narrow and squeeze your toes to give you bunions and hammer toes. And all the padding fucks with how your weight shifts while standing.
[npmgme2] (score 1, diepte 0) My new balance 1080 have been solid for over six months now. That and compression socks work well for me.
[npnrd6v] (score 1, diepte 0) Crocs! Saved my plantar fasciitis.
[npqcapz] (score 1, diepte 1 OP) Saw one of my bosses in them today, sounds like it checks out!
[npol2v5] (score 1, diepte 0) Work on your lower body strength and feet strength. If you don’t use it you’ll lose it. Dont depend on cushioned shoes without working those muscles out. You’ll regret it in long term.
[npqc4hl] (score 1, diepte 1 OP) I do ballet so feet and leg strength are the only things working well in my body haha but that’s very sound advice ty
[nppdbvd] (score 1, diepte 0) As someone going on year 4 rotations soon this is a very helpful post lol.
[npqda8m] (score 1, diepte 0 OP) Ty everyone for the recommendations, I’ll look into everything advised! And as mentioned a lot, I did wear compression socks today and I got through the day much more easily ;)
[npqmuzo] (score 1, diepte 0) Why is no break ? That violated the laws. You're student, not the rph yet. Rph at cvs barely gets the break but student should be fine
[npqxxuw] (score 1, diepte 0) I got plantar fasciitis bc of my work in inpatient pharmacy. I agree with what many have mentioned.

-some ppl are more likely to suffer from pain I happened to be one of the unlucky hyper mobile ones.

-compression socks that go all the way to your under your buttocks. You can find them at a medical device store and they’ll measure you as well. I spend about $70 on mine 

-stretching. Stretch from your hips to your toes and look on how your posture impacts your feet. Morning, night and take a few minutes on your break it’ll help. 

-have a stool. 

-when exercising do not fall for only working a specific area (example: only focusing on getting a bigger butt etc) do focus on functional exercises that balance each other out. I was a lifter and a trail runner. Make sure to rest. 

-inserts do help! Mine were different bc I got them post injury but prevention is always better so if you can get some custom ones that fit your needs 


-your posture will impact your feet. Kinda wild but it is just physics.
[npqy581] (score 1, diepte 1) Also if you are in a more retail setting ask for the standing cushion pads and a stool
[npr8bk9] (score 1, diepte 0) I’ve had 4 pairs of the New Balance Fresh Foam Roav (new pair yearly) and they’ve kept me pretty comfortable even through a pregnancy. I do wear compression running socks (not full calf they drive me nuts). I sit about 20 mins/11 hours and I’ll say the true game changer is standing on an anti-fatigue mat.
[nq2j7lm] (score 1, diepte 0) Compression socks. I know a couple of nurses who like dr woof.

