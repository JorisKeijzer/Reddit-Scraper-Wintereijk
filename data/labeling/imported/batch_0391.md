# Label-batch batch_0391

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
Schrijf het resultaat naar `batch_0391.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1fa2h8j, 1svtfsb, 315w73, 343hft, fecp45).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1fa2h8j ===
SUBREDDIT: r/diabetes_t2
DATUM: 2024-09-06  SCORE: 23  REACTIES: 32
TITEL: Help.  My feet are so uncomfortable even after getting my A1C to 5.4
POST (source_id=post):
They burn, they are numb, sensitive, sometimes I feel like I’m losing mobility.  Feels like electric current or walking in sand.   At night I sometimes have or pour cold water on them.  I thought they would get better but in some ways they are worse.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[llq6hj0] (score 25, diepte 0) The hard truth is that it's more than possible that you will have to live with it. There are two mechanisms of nerve injury with diabetes. One is direct injury from high blood glucose. The other is the damage to microvessels that nourish the nerves. It's impossible to tease apart the two causes, and damaged and dead nerves either never heal or so do poorly and slowly. Mostly never. 

I have been controlled below the likely level of such damage for nearly a year and have had no improvement in sensation. I lost about half of the sensation in my feet, more in the left than in the right. It was enough that I had trouble driving because I could not feel the controls well. I switched to moccasins which have a sole of two thin leather layers, and that allows me to drive more of less confidently after I adapted to it and learned how it felt and how I had to be aware of different things, since I couldn't judge pressure so well. 

I already had balance problems from losing my inner ear balance function and became wholly dependent on vision, which may or may not be related. But the lack of sensation contributed to having less certain balance since I have less feedback from my feet.

I would expect the damage to not progress further, so long as blood glucose is under control. It's even possible that if it truly was in part, damage to microvessels, that it may improve. But extension of new circulation is very slow, and it would still depend on the nerve damage being mild enough for them to regenerate, and without circulation, they are being wrecked further all the time. At 75, I have no real hopes. But physical therapy helped me refocus for balance and to build skills that help.

While it is one of the more annoying diabetic complications, it's relatively benign. Less benign is damage to the autonomic nerves that control mediation of blood pressure, heart rate, and digestion, the unconscious adaptive functions. Those are sneaky because they're not obvious and are usually taken to be just aging. But I believe what's considered aging of those systems is also sugar damage, whether it reached diabetic diagnosis or not. And some diabetic medications disrupt digestion anyway. I have found my blood pressure to be more controlled since glucose came under control. I still have A-Fib, but my rate has some down some.  Both are hopeful signs.

The fact is that no one knows much for sure. It's an almost impossible field to study, because it's grossly unethical to induce high blood glucose and its damage in subjects. And mice can't tell you much about how their feet feel, And as you have found, some pain and pressure sensors may still work reasonably well. I sure know it when I step on a small rock in moccasins. 

I strongly advise a routine of foot hygiene. I inspect twice a day when dressing and undressing, looking for any wounds or pressure hot spots. I then apply Eurcerin lotion and put on diabetic socks. That makes me feel them all over. And I keep nails trimmed short enough not to wound neighbors or get ingrown. When I started, I used 40% urea cream to soften and remove thickened hard skin that is prone to crack, creating an open wound. 

I know that some people report improvement in their neuropathy. Some believe TENS helped I think anything that improves circulation in the lower limb has a chance. So walking is good, and perhaps soleus push-ups, which has the additional benefit of lowering blood glucose. Some have used taurine and reported some improvement. It's known to enhance nerve healing. But the DiRECT Project in the UK, found the pancreas healing in SOME diabetic subjects in remission who received weight control services and kept weight normal. But some who did both had no healing. 

I suspect that the story all over the body. There's a point where damage cannot be healed, and it's different for each system and individual.
[llq5dql] (score 11, diepte 0) The damage is done. Same with me. Alpha Lipoic Acid, 600mg a day makes it bearable.

Getting your blood sugar under control for years *may* help regenerate nerves. It depends.
[llrbbih] (score 8, diepte 0) Well if you are taking metformin you are b12 deficient you might be anyway from other meds in any case start taking b12 it helps me and numbness goes away and it helps support your nerves. Good luck!
[lls4cl7] (score 7, diepte 2) Transcutaneous electrical nerve stimulation. A TENS unit uses low-voltage electrical currents to relieve pain. I have one that I use when my back seizes it, I find it quite helpful.
[llrkueu] (score 7, diepte 1) I have had bad, one-sided  neuropathy despite pre-diabetes A1c glucose levels.  Have had lots of medical tests to rule out other potential causes -- all  negative.   

 Found this online Diabetic Neuropathy Primer  from 2019 in the  periodical Nature Reviews. It helped me become more knowledgeable about variations and what to expect.  Good motivation for making changes.

Feldman, E.L., Callaghan, B.C., Pop-Busui, R. et al. Diabetic neuropathy. Nat Rev Dis Primers 5, 41 (2019). https://doi.org/10.1038/s41572-019-0092-1
[llq0p3t] (score 6, diepte 0) I'm sorry for you buddy. I felt that way and it sucked. I wish you success.
[llqz0k4] (score 6, diepte 0) Have you had your insulin checked as well? It could still be quite high and doing damage.

Start adding some fasts. Build up to 18+ hours - this is when there is a boost in autophagy which is healing.
[llq34x9] (score 4, diepte 0) Have you heard of soleus pushups?
They could help increase the circulation and improve any swelling in the legs and feet. 
Might potentially help with the pain/mobility.
[llsl3s7] (score 4, diepte 3) And available quite cheaply at Amazon and probably Walmart. I'm sure there are many good ones, and I wouldn't shy from a cheaper one, but I've had this one since 2017, and it still holds a charge and work as intended. 

[https://www.nature.com/articles/s41598-023-29791-7](https://www.nature.com/articles/s41598-023-29791-7)

[https://www.aafp.org/pubs/afp/issues/2010/1015/p991.html](https://www.aafp.org/pubs/afp/issues/2010/1015/p991.html)
[llsasbp] (score 4, diepte 2) Thank you for posting the link to this informative medical information.   I’ve bookmarked it.
[llr1aid] (score 4, diepte 0) I have permanent damage that only  lessened slightly with glucose control. I now take Lyrica, and that helps a lot. I know other people take gabapentin (script) or alpha lipoic acid (otc), but neither personally worked for me. Maybe discuss it with your doctor. They need to know that you are dealing with neuropathy.
[llr0zbj] (score 3, diepte 0) I have really bad neuropathy in my feet and compression socks help a lot. Maybe try those.
[llsbab5] (score 3, diepte 0) Cold pack helped burn spots,  but there are times when, out of nowhere, I experience a pain as if I’m been stung by a wasp.  Often brings a tear to my eye. Hope go better for.
[lpzmc4c] (score 2, diepte 3) Like you. well controlled glucose  levels though not as low as you, and at times, functionally disabling, painful neuropathy.  Very frustrating.  Working real hard to keep numbers low since worry sensitivity to developing neuropathy  despite low and well controlled numbers could mean sensitivity to developing other side effects.   

Thanks for your comments.
[llqr0fk] (score 2, diepte 0) Aw I'm sorry to hear that. I know you probably feel/felt defeated knowing you are doing everything right and that issue still persist. There is medication to try to make it bearable, but it's probably going to be lifelong. Go see a neuropathy therapist.
[llrtp6l] (score 2, diepte 1 OP) 49, 5’5, 175 lbs.  lost 30 and working on 20 to 30 more.  I’ve always exercised.  Walk, ride bike, elliptical.  My feet are so dry also and nothing helps.
[llsiytw] (score 2, diepte 0) Ok this is going to sound extreme but there are 2 things you can do. Stem cells are released after 73h fasts at vastly larger numbers so a 3-5 days monthly fast  will help repair tissue. Turnover for nerve cells is many months/years so dont give up just yet.
[llrgybb] (score 1, diepte 1) What is “TENS”?
[llua0w6] (score 1, diepte 2) That is a great link - thank you - explains it well and the basics of it correspond with my experience with neuropathy which is my main problem I’m having with diabetes despite being well controlled (HbA1c in the low to mid 5’s since 6 months from being diagnosed about 4-5 years ago) which has really pissed me off to tell the truth.

Interesting the differences between T1 & T2’s 🤔
[llqel5i] (score 1, diepte 0) Check your vitamins and minerals.
[llqzk8w] (score 1, diepte 0) I forgot which vitamin B but those help a lot. The trouble is so t over do it as too much can cause damage too.

Also get a side bigger and wider shoe.

But I feel your pain, it’s horrible. If it makes you feel any better you get used to it after a while.
[lltuy0j] (score 1, diepte 1) How can you even get those on! I feel like I'm trying to get my foot into a rigid pipe of PVC instead of an elastic fabric sock :(
[lm300gb] (score 1, diepte 2) Try these:

Women's Calf Length Light compression socks:

https://www.amazon.com/stores/DoctorsChoice/page/1177C3B4-9720-4A5E-9D97-78E8335C24BE?

I use dickey's brand for me  the light compression are easy to put on.
[llrd5kl] (score 1, diepte 0) It’s common effect in Pre-, T2D, mine started while still pre-,  I did all the same, especially the cold water soaks.

Most impt to correct your diet now before it’s gets worse. Correcting now may also lower the inflammation so it can heal.

May I ask age? Height? Current weight?  Regular resistance exercise?
[lm31fqb] (score 1, diepte 2) Re  leg pain, ask your docotr to try gabapentin. I suffered for sev  yrs before asking a neurologist to help and first thing he did was test & suggested that gabapnetin might provide relief.  I a also ona strict HIGH PROTEIN,  VERY LOW CARB,  LOW-MODERATE WHOLE FOODS DIET  which has worked wonders and really has lessened the swelling alot.  Light compression socks CALF LENGTH  are a gamechanger too.   make sure to get light ones so they are easy to put on.

  
Re  diet/exercise:

  
( NOT medical advice, just fr my own T2D exp lowering my A1c fr 9.3 to 4.4 & lost 5o lbs so far)

Try this:

At 5' 5"    your avg reference (leanest) weight for your height is:

125 lbs  so eat 1g  per lbs of your reference weight as daily protein.

A good goal might be:

**135 lbs at 22% bodyfat.**  

  
At your current fitness activity & for weight loss:

**Eat about   \~1300 kcal**

**PROTEIN: 130g    especially high protein (40g) at first and last main meals of the day.**

**CARBS:   TOTAL  40g/ NET 25g      NET=(Total - fiber)**

**FATS:  Try to eat only the natural fat that comes with the whole food like chicken skin is ok**

**If you need to add,  stick to unrefined coconut, grass fed butter/ghee, EVOO, avocado   only add if needed for taste.**

  
This higher protein, low carb approach can definitely keep you fuller  longer  less sugar crvings and less stress on your nerves so hopefully,  as it does for me,  less neuropathy sensation.

  
Combined  the diet , compression socks and poss  gabapentin from your dr if s/he decides  might be big help.

I also bought inexpensive pair of memory foam slippers when at home and they are AMAZING..  Almost instantly relieve my feet tingling.

  
Just some thoughts for you!!  Hope its helpful
[llrjh7p] (score 1, diepte 0) Benfotiamine helps
[llrmbma] (score 1, diepte 0) B12 supplements should help. Think it repairs the layer covering the nerve.
[llrntok] (score 1, diepte 0) Someone else mentioned it too, but seriously look into taking B12 supplements. I had a severe burning sensation in my feet and it went away entirely once I started them. B12 deficiency is a side effect of taking metformin
[lltzhlz] (score 1, diepte 1) Having diabetes can supposedly decrease B12 too.
[llsa9wg] (score 1, diepte 0) I massage my feet with Shea butter every night. It seems to help a little.
[llthshp] (score 1, diepte 0) You have to get your A1c to a level of 4.8 for years to reverse it.
[ms7b8d5] (score 1, diepte 1) How? Is that even possible?
[lltjtvx] (score 1, diepte 0) I finally got a podiatrist of all people to prescribe me gabapentin. I’ll never forget the look on his face when I told him doctors had been ignoring my neuropathy & other symptoms for years. I’ll probably never get back all of the feeling, but most of the other symptoms that made me want to remove my own feet are 99% better. In the end, it’s a neurologist the podiatrist referred me to for nerve conduction testing who continues my care and prescription for gabapentin. She also was horrified that I’d been ignored for years and my conditions not treated earlier.
[lltvc2d] (score 1, diepte 0) I've tried cbd oil and it eases the pain, doesn't stop it, but eases it.
[llu7oza] (score 1, diepte 0) Look up hurdle apparel inc.  hurdleapparelinc.com

My brother got these socks that were recommended to him by a construction worker that had horrible pain in his feet.  He swears by them.  So my brother got three pair.  It takes like three days to really start working well.  He told me his feet are great now.  No more pain, burning nothing.  He has had his for three weeks now.  He also ordered four more pairs.
[lluwa6m] (score 1, diepte 0) Might not be a blood sugar issue
[m720m5b] (score 1, diepte 0) This post is depressing

=== THREAD 1svtfsb ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2026-04-26  SCORE: 8  REACTIES: 32
TITEL: Is the best shoe with a good cushion, or arch support or barefoot?
POST (source_id=post):
I watch videos that talk about how it is necessary to train your feet, etc. But I don't think they count on crumbling joints. But at the same time I know that muscles are important so as not to get worse. then...? 

I saw that some eds site that appears first on Google recommends several sneakers... and all star converse? 🫠

I know PT and such. But for now I can't go to one.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oiau24v] (score 10, diepte 0) It's so individual. Everyone's feet are different. Hell, even my left and right foot need slightly different things. And it depends on the activity too
[oib8h97] (score 8, diepte 0) Are you generally comfortable going barefoot? I switched to barefoot shoes when I realized that I was more comfortable walking a mile barefoot than in my “good”, supportive shoes. I have significantly less leg pain now and I don’t get as fatigued as easily when I’m on my feet for a long time. 

But if you hate being barefoot, barefoot shoes are probably not for you. In that case try and find a supportive shoe with a wide toe box that doesn’t pinch your toes.
[oiau4uk] (score 6, diepte 0) So, yeah, the barefoot shoe ideologues might be on to something for the general population, idk. But they tend to apply their line of thinking too broadly. Yes it's important to keep muscles strong.... but not all anatomical structures are equally reliant on muscles for stability. Feet and ankles are very, very reliant on ligaments and tendons for stability, and our ligaments and tendons are permanently compromised. No amount of muscle strengthening can compensate for that. And when you're in a situation like that you have to be really careful with any muscle training because of injury risk. Hands are similar; I was explicitly told by an EDS-friendly hand specialist NOT to do hand strengthening exercises because the areas that lack stability aren't supported by muscles and I would be more likely to cause needless wear and tear at best or injure myself at worst.

Personally I spent most of my life spending most of my time barefoot indoors but after doing so for 30 yrs I have a ton of issues from my feet not being properly supported (both chronic issues and acute injuries from walking normally barefoot) and I'm increasingly needing very supportive shoes even in the house.

I personally don't think there's a universal brand of shoes that's "best". You need to determine your own feet's needs. For me, working with an EDS-familiar pedorthist to get custom orthotics and realizing I have wide feet/getting into shoes that actually properly fit went a long way. A boot that comes up the ankle a bit can be a big help. I tend to favour things made for hikers as they're usually more supportive of the foot and ankle but not always. A lot of running shoes have surprisingly little arch support or support in general but swapping the footbeds can help.
[oic0elr] (score 4, diepte 0) As others have said, it's very variable  with a lot of trial and error..

For me, with what the podiatrist calls low profile arches, barefoot is definitely best.  I've been barefoot most of my life, only wearing shoes when I have to.  I've tried all the recommended supportive shoes over the years,  but the last few years have been wearing very minimalist barefoot ones when I have to, and nothing at all the text of the time.   Podiatry agree that insoles wouldn't help in my case.  I find that the proprioception and feedback from being barefoot helps me know where my joints are far more, aids my balance and keeps me walking longer than I would in a supportive shoe.
[oid72ux] (score 4, diepte 0) The general advice I learned from my podiatrist is to wear wide toe box shoes to give our toes room to actually do their jobs instead of being cramped and squished together. 

I've heard good things about the site Hobibear and they seem to have less expensive shoes compared to some other wide toes box brands. I've heard people have found some good ones on Amazon too, but idk what brands, and Amazon seems kinda random or hit-or-miss at times.
[oiasiz2] (score 3, diepte 0) A really good pair of running shoes that properly fit is a game changer (ie. Brooks, Hoka, Saucony, good new balance (not the department store ones), etc. and have them fit by a running shoe store (not a normal shoe store)). I also use powerstep low arch supports that my podiatrist recommended (use the appropriate arch height, again, a good running shoe store can guide you on this one as well). They are not cheap, but they make all the difference.
[oidr6ym] (score 3, diepte 0) The barefoot vs cushion vs arch support is a personal preference. Some people need the extra arch support and cushion and some don't. From an arch support perspective, you may want to get fit for running shoes in a specialty running store. They can look at your gait and recommend shoes with arch support if needed. 

The most important part of the shoe is the shape of the toe box. Most closed toed shoes get narrower towards the toes and this actually shapes our feet starting in childhood. Our toes are crammed together in shoes now allowing our toes to broaden out in almost a square shape. Biomechanically, a more square shape, allows for the best connection up the kinetic chain. 

We can't really change our foot shape as adults, but wearing wide toe box shoes can help you tap into some underused muscles in the lower leg and start to improve your gait over time. Having full access to your toes feels really great! 

That being said, if you have kids, if you put them solely in wide toe box shoes, their feet will develop in this more square fashion and they will grow up having full access to their toes and an stronger biomechanics!

I recommend Altras, Topos, Lems, whitin brand on Amazon for cheaper options. I wear Altra Eacalantes all day long, they have a zero drop like barefoot shoes, a wide toe box, and a nice small layer of cushion to keep my joints happy.
[oien8xa] (score 3, diepte 0) For me personally the best combo has been the Altra experience ST, which is a barefoot stability shoe with a stability orthotic I got fitted for at a running store. I think having less cushion and therefore more feedback when I walk has helped with my proprioception. I also wear compression ankle sleeves most of the time. Thanks to this combo I have accomplished a personal record of not spraining my ankle for over a year lol
[oiaw4fg] (score 2, diepte 0) For me personally, its arch support and a good cushion. Only one or the other is going to be painful somewhere.
[oiejpbo] (score 2, diepte 1) I have a pair of high top Hobibears  and I like them a lot.
[oiedlcv] (score 2, diepte 0) Completely depends on the people

I have super high arches and deformed toes (born with clubbed feet) plus thin ankles, need arch supports, prefer open toed, and heel padding, I also now wear ankle supports
[oig0fpq] (score 2, diepte 1) Seconding altras. I like the lone peak wides bc I can fit my orthotics in without feeling like I’m going to roll my ankle right out of the shoe 😭 I also bought the torin shoe which is more cushioned, but I prefer the lone peaks bc I also like to be closer/more connected to the ground. I feel like the more cushioning or thicker the sole the less I understand what’s going on with my body and the more likely I feel to roll an ankle or something. 

I wish I could just be truly barefoot everywhere bc that’s my actual favourite. I feel like no matter what footwear arrangement I have I’m trading one kind of pain for another and nothing is actually “good” or “great” despite trying almost everything over the last couple years. In summer time I often default to crocs bc they are simple and I can walk the furthest in them without much pain. But, I think long term they do harm bc I have suuuuper squishy/floppy/lax feet, but anything with too much structure or support ends up causing pain too so idk,
[oiau72m] (score 1, diepte 0) Honestly? The reason why foot health is so hard and there aren’t universal recommendations is because it depends on your individual feet. Do you have high arches or low? High but they’re collapsing? You you pronate or overpronate your foot? Do you tend to walk on your toes or heal? 

Some fancy shoe stores can evaluate your feet for these types of things and help you determine the right kind of shoe. The consults are free, so you can say you need to think it over and buy cheaper shoes with similiar attributes if you want.
[oiejfoa] (score 1, diepte 1) Correct. I have high arches that were collapsing. Barefoot shoes and a focus on gait compensations helped strengthen my feet.  I also wear boots somewhat regularly due to the many bad sprains I’ve had and I’m getting stronger feet. Everyone is different. I also don’t walk much in concrete so that helps.
[oic848x] (score 1, diepte 1) I don't like to wear shoes and although I walk around with shoes most of the time, my PT forces me to wear cushioned shoes for ateast sports. I destroyed the padding of my feet with cushioned already, and my joints started to suffer. And in general, things like running and putting pressure without padding, isn't great for my joints. It is very personal!
[oib2sd9] (score 1, diepte 0) I like my memory foam skechers. Need a new pair tho
[oibgb9j] (score 1, diepte 0) I find Taos brand has the best support for me
[oibgvpn] (score 1, diepte 0) Even in supportive shoes I still buy insoles with gel cushions
[oiblrgm] (score 1, diepte 0) All my sneakers are Saucony, wide toe, with orthotics.
[oic187e] (score 1, diepte 0) I personally need arch support and good cushion. I was on my feet today with no arch support and I'm in pain
[oic532e] (score 1, diepte 0) My feet hate converse. The best thing for me is my custom, podiatrist made, orthotics. They make all my shoes hurt less. Still not signing up for any marathons, but, y’know, everything still hurts until they invent antigravity shoes and beds.
[oicyj1y] (score 1, diepte 0) It’s really individual to the person. I personally recommend going to a running store to get fitted for shoes. They’ll be able to tell you the characteristics of your feet and what type of support you need and give you recommendations for shoes that best fit your needs. I’ve had a lot less pain since I switched to properly fitted running shoes for my everyday wear, more expensive but definitely worth it.
[oiegrwb] (score 1, diepte 0) My feet are so flexible, cushioned work best for me, then barefoot. Arch support always winds up hitting me in the wrong place becoming incredibly painful.
[oieicyb] (score 1, diepte 0) I switched to barefoot shoes when my goal became improving my posture and gait. 

My PT said my feet were a lot stronger than he thought they’d be then made fun of my barefoot shoes. Jerk. Fired.
[oiem8x3] (score 1, diepte 0) My experience: I’ve always had a high high arch. Podiatrist recently told me to get insoles. I told her not really helpful cuz I mostly only wear sandals, including a few pairs of Birkenstocks. She said she loved to wear her birks and those would do instead. The real ones, not the knock offs. There’s science behind the design. They have closed toe options as well. Not cheap but imho worth it.
[oiev942] (score 1, diepte 0) I wear with arch support in the city and barefoot to walk on natural surfaces. If you want to start with barefoot start from walking on trails in the park/forest or smth this so your feet bend slightly different on each step and the load on muscles would be more uniform and don’t get hurt.
[oif5dwz] (score 1, diepte 0) I have high arches that collapse when I walk. This didn’t happen often when I was younger, but it’s gotten worse as I’ve aged. I stick with Superfeet insoles in a shoe with a foam, squishy sole. 

I went through a barefoot shoe kick and they were great when I was already in shape. I had the balance and muscles to properly support my joints before switching to barefoot. Regular sneakers provide stability protection you can’t get from barefoot.
[oifagxo] (score 1, diepte 0) Look at the soles of the shoes you have worn most often. 
You are checking for the wear pattern. Turn them upside down, and look at them side by side.

That will tell you whether you tend to supinate, pronate, have most of your weight forward or back on your heels. You will also see if there is a difference between the right and left foot

This is one of the few DIY clues about figuring out what you need to do for your feet that seems to be true for everybody.

If you can find a board certified prosthetist orthodist, it would be like the equivalent of getting somebody with a PhD instead of a nursing assistant to guide you.

Good luck on.
[oifchi3] (score 1, diepte 0) Birkenstock comfort soles are the best for me hands down
[oifffr8] (score 1, diepte 0) Everyone will say something different, you have to find what works for you, for me that’s Brooks glycerine shoes and oofos for my house shoes
[oifje4l] (score 1, diepte 0) For me, Barefeet indores and train feet and keep the exposed to diffren't typ of grounds or you will lose the skill you got and it will affect all the rest of your body.
Reasonably flexible soles outside. I usualy wear my adidas sneakers or flat thin soled shoes. Kcasionaly Docs in winter. Rarly a blockheel for fashion.
[oifucje] (score 1, diepte 0) Needs change, so what works best at one stage of life may not continue to work best.  I did barefoot or barefoot shoes for many years with great success - until I started having hip and back problems.  Now I can't go barefoot for more than a few minutes without having excruciating hip/low back pain.  I've switched to wearing Dr. Scholl's shoes almost exclusively.
[oir1rgh] (score 1, diepte 0) I swear by Asics Kayano. My arches collapse under weight and I have some tendinitis and toe issues too. I haven’t found anything else that works as well. If I go without them, I will get ankle pain so I have a few different pairs in different colors.

=== THREAD 315w73 ===
SUBREDDIT: r/goodyearwelt
DATUM: 2015-04-02  SCORE: 27  REACTIES: 31
TITEL: Early Impressions - J. Crew Ludlow Suede Cap-Toe Boots
POST (source_id=post):
I'd like to start out by apologizing for not having the images grouped in an album. I'm a mobile user and haven't found a way to make an imgur album yet. 

I ordered these boots last Friday from the J. Crew retail website and received them today. 
http://imgur.com/Yn3DnQq

I opened the box to find a nice shoe bag along with a joker tag from the company used for the suede. 
http://imgur.com/i6Tthgk

My first surprise was how nice the suede feels; incredibly soft and... Inviting, actually.  The stitching really does seem solid, no visible defects on the exterior. The Vibram sole as opposed to that of the oiled leather variant of this boot, which has a leather sole, is another great feature (in my opinion). However they do have a nasty squeak, so I'm hoping that changes over time.  
http://imgur.com/vQFMsMf
http://imgur.com/8w6ZEKo
http://imgur.com/EYOnCTB

When I ordered them I was worried about the sizing. The one review didn't mention them running large or small, so I was wary to order my regular 9 1/2, which is snug in certain shoes (Nike Killshots, for example). However, these fit my foot *perfectly*. I seriously can't stress how amazing it is to have a shoe that feels like it was made just for my foot. It was also nice discovering they have a leather insole. 

My experience with most boots or dress shoes is that they are generally uncomfortable for the first few wears, especially if worn for a long day. But after working a shift in these, my feet couldn't be happier. It hardly felt like they needed to break in, which is great since they'll only get more comfortable. 

I'm also extremely pleased with their appearance. The toebox is much slimmer than the Red Wing Beckmans I've gotten used to and the leather is a beautiful brown that's both striking and subtle. I received compliments from coworkers and clients throughout my shift. Sorry for the poor quality on the fit pics. 
http://imgur.com/Hjff2wS
http://imgur.com/YtWm77i
http://imgur.com/iU6Vw5z

It's also noteworthy that I do work as an associate for J. Crew; however, the only bearing that has is the discount I received.
 
If I left anything out or you have any questions please let me know. I have a few questions myself, actually. Thanks for the read!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cpyqmyu] (score 10, diepte 1) How to care for your suede 101: Get a suede brush and nano sprays. Every Wal-Mart/Target/mall should have these. And maybe colored nano sprays if your suede starts to loose some color. If you completely trashed your shoes: no worries! Wash them. Really. I'm serious. http://thenordicfit.com/how-to-heal-your-suede-shoes-after-a-night-out

And yes you can wear suede in rain, slush and snow. Even untreated, it's going to get trough it.
[cpyoi7u] (score 9, diepte 0) They look great. I went back and forth before deciding to pass. I'm worried that I will scuff them up too bad. Could you post an update sometime in the future on how they are wearing?
[cpyqnqn] (score 8, diepte 1) If suede gets scuffed you just need to brush the scuffs away. The nap can't get scuffed permanently unless you like, have a very deep scuff but that's going to need some knives or something.
[cpysyi7] (score 6, diepte 0) does anyone have any opinions as to the quality of the suede? i know it says repello (stead) and was curious what the difference in quality of leather and construction would be compared to say AE or meermin.
[cpypl0n] (score 5, diepte 1) Suede brush should do the trick in getting scuffs out.
[cpynjh5] (score 4, diepte 0 OP) How diligent should I be on the upkeep of the suede? Should I try to brush out every scuff or let them accumulate?
[cpysev9] (score 4, diepte 1 OP) I definitely will! Probably at the end of the season.
[cpyvqil] (score 4, diepte 1) CF Stead is highly regarded as one of the better tannery out there. Many reputable shoe companies use them. I know Alden and I think Meermin both use CF Stead for their suede offerings. I am not sure if AE get their suede from Stead. My hunch is no. with that said it's most likely that Stead offers different grades and price points of the same leather. Therefore it's tough to say that the Jcrew uses the same exact leather as Alden and Meermin without comparing the two side by side. 

http://www.cfstead.com/
[cpyvgaa] (score 4, diepte 0) Does it say where these were made?  The site says import, but not where from.
[cpz4irr] (score 4, diepte 4) Conflict of interest is defined by circumstances, not the actual presence of impropriety, and reviewing a product made by your employer is a conflict of interest. By disclosing, he lets you and me decide how much it matters. In this case I probably agree with you in that it didn't change my reading of the review much. But other people could disagree, and for other reviews/reviewers it might matter more. Disclosure lets readers make that call, instead of the person with the conflict.

And by asking for disclosure I certainly don't want to discourage retail associates from reviewing products they've gotten through work. I thought it was a very informative review.
[cpz08gg] (score 4, diepte 0) You wear 9.5 in nike, and you got 9.5 in these boots too? Im really considering buying these right now cause of the current sale.  So, no sizing down needed?
[cpzgike] (score 3, diepte 1) suede is so nice. I find it to be very durable, but live in a place it barely rains.
[cpyy8nh] (score 3, diepte 1 OP) I actually work for J. Crew... /r/hailcorporate?
[cpz1bkg] (score 3, diepte 4) Thanks!
[cpz3nna] (score 3, diepte 3) I would say it is unnecessary to disclose that he works at J.Crew since he isn't in some sort of corporate position. I'm sure there are tons of people here who work at retail shops as a sales associate and post pictures of their clothes/footwear.

I guess that's just my opinion though.
[cpzgrv8] (score 2, diepte 2) I'm moving from LA to Seattle so....yeah
[cpyvsn2] (score 2, diepte 1 OP) I'll inspect em when I get home from to find the origin.
[cpyyok8] (score 2, diepte 1) Jcrew shoes are MIChina. JCrew owns their whole supply chain in China.
[cpyzfvq] (score 2, diepte 2) Afaik they do not own the factory these are contacted to
[cpzqq26] (score 2, diepte 1 OP) http://imgur.com/rXFTm6n
[cpywq4e] (score 2, diepte 0) Agh so nice!  I've been on the fence about these for a few days now but I think this post just sealed the deal for me.  Thanks for the review.
[cpyy40v] (score 2, diepte 1 OP) Of course! I couldn't find many reviews for them out there, so I wanted to contribute.
[cpyxb2l] (score 2, diepte 0) Where do you work?
[cpz0z5a] (score 2, diepte 3 OP) Edited
[cpz4o4y] (score 2, diepte 5) Fair enough!
[cr4ba8m] (score 1, diepte 2) The link was super interesting! Did not know you could do that.
[cpz0bfa] (score 1, diepte 2) I would have appreciated a disclosure in the review.
[cpz0o32] (score 1, diepte 1 OP) These have a little more room in them than my Nikes, but I wouldn't say it warrants sizing down.
[cpzguuc] (score 1, diepte 1 OP) No
[cq0wnp0] (score 1, diepte 0 OP) Thanks for all the feedback!
[cpzflht] (score 0, diepte 0) Did u paid $299 for them?

=== THREAD 343hft ===
SUBREDDIT: r/goodyearwelt
DATUM: 2015-04-28  SCORE: 33  REACTIES: 31
TITEL: Viberg derby shoe in brown fatty calf - first impressions
POST (source_id=post):
[Album](https://imgur.com/a/tdfs6)

[Product link](http://viberg.com/collections/footwear/products/derby-shoe-brown-fatty-calf)

**Intro**

I've been a member of this subreddit for some time, mostly lurking but with some participation, but this is my first time doing an unboxing/impressions post. This is mostly due to having fairly run of the mill boots/shoes that had mostly been covered before - namely, a couple pairs of Allen Edmonds, Red Wings and some LL Bean mocs.

**Initial Impressions**

The shoes themselves are gorgeous. I'm not sure what defines the "fatty" nature of this calf, but it feels gorgeous and supple and smells fantastic. The packaging was secure but rather minimalistic - the shoes and a set of laces inside a shoebox packed in a larger shipping box with a spacer. Some dust bags, spare laces, etc would've been a nice touch, but I'm not too upset by their absence.

**Sizing**

Though this is my first pair of Vibergs, I'm lucky enough to have a coworker that has a pair on the 2030 last in size 11. Our feet are of similar length but mine are significantly wider. After trying his on and consulting with /u/les_diabolique I decided to go with an 11 for this derby as well. After walking around my apartment for a bit the fit feels really good - perhaps a touch long, but the overall width and heel feels great. On the heel specifically - I really find the curve of the heel cup to be super comfortable on my foot and seems to prevent any heel slippage that might be expected when breaking in new dainite soles.

For reference, I'm a size 10.5EEE in Allen Edmonds (511 last snugly, 65 last more comfortably) and probably a 10.5 in Red Wing (though i've sized up for width).

**Final thoughts**

I had been sitting on the fence on getting a pair of Vibergs for a long time - partially due to the high price and partially due to not knowing what makeup I wanted. When pictures of these derbies first surfaced I was intrigued - the tan horsehide derby was on of my favourites. When rumours then began to surface that these would be the last stichdown models, I decided to pull the trigger.

So far, I'm very happy with the decision. In some ways these are kind of a bland choice (brown leather shoe), but my personal style is fairly conservative and I was looking for something that I could wear all of the time. I'm really looking forward to putting some time into these and seeing how they break in.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cqqxie5] (score 4, diepte 0) Tracking led me to believe mine were supposed to arrive today also but they did not :(

Still iffy on the toe box, eager to see it for myself.

Kind of surprised dust bags were not included. Their boots always have.

Even the product page lists

>All boots ship with alternate laces, dust bags, a polishing cloth and a 1oz bottle of Venetian Cream or Viberg Leather Preservative.

Which seems odd to include if they aren't going to provide them. I'd shoot Viberg an e-mail.
[cqqwq0q] (score 3, diepte 0) The partially structured toe on these looked horrible on the instagram photo initially posted of these.  Looks much better on your pair though.
[cqqwvj6] (score 3, diepte 1 OP) Yeah, I agree. It's noticeable in some of the shots I took, but not really noticeable in real life - certainly not from eye level.
[cqqyc2k] (score 3, diepte 1 OP) Yeah, I think I may shoot them an email. As I said, it doesn't really bother me that much, but they would've been nice touches.
[cqqz6gd] (score 3, diepte 0) they are definitely well constructed but the toe box for me still leaves something to be desired as well as the bulbous nature of the toe box itself. but if your style is conservative, make these work!
[cqr66jx] (score 3, diepte 0) I love how the heal is stacked with rubber, leather, then rubber, but not a huge fan of this last. Bit too stumpy for my tastes.
[cqr7sbf] (score 2, diepte 1) Everything looks terrible on Instagram though
[cqqy95f] (score 2, diepte 0) Gorgeous, any more on feet pictures for the fans?
[cqqye94] (score 2, diepte 1 OP) Not yet! I'll likely be wearing them tomorrow, though - will post to the daily thread!
[cqqzdpn] (score 2, diepte 1 OP) Thanks - I think photos blow the size of the toebox out of proportion. It's definitely bigger than unstructured, but not really as pronounced in person (imho of course). I get where you're coming from, though - I was really tempted by [this guy](http://viberg.com/collections/footwear/products/derby-shoe-matte-black-calf) but the toe looked too pronounced on it - almost like the [RW Beckman shoes](http://www.redwingheritage.com/USD/product/footwear/oxfords/oxford-brick-round-toe-08052).
[cqr08ov] (score 2, diepte 0) That fatty calf looks beautiful and I have to say they look much better in your photos than the product shots.
[cqr0nz0] (score 2, diepte 1 OP) Yeah I agree! Looking forward to hearing your impressions on the black.
[cqrdni8] (score 2, diepte 0) I may be in the minority here, but I think these derbys might actually benefit frim moving to GYW. If they do, I might very well pick up a pair as I think they're just about what I'm looking for.
[cqr8s3g] (score 1, diepte 1) Care to link?
[cqrfn3q] (score 1, diepte 2) [Here](https://instagram.com/p/1rkT0TrpiA/)
[cqrdjv8] (score 1, diepte 1) I remember that. At first I thought it was a cap toe.
[cqt5ns4] (score 1, diepte 2) FWIW, received mine today and they came shipped in the dust bags along with spare laces and some venetian cream.
[cqt5tu5] (score 1, diepte 3 OP) Yeah, I've heard that from others as well. I shot them an email Monday evening and haven't heard back yet.

Which ones did you end up getting - black or brown?
[cqt6cao] (score 1, diepte 4) I went with the brown. I feel like the structured toe is definitely more noticeable than I'd like, but at the same time only people obsessed with footwear would notice it. Wonder how it will look after some wear into the upper.
[cqrg19e] (score 1, diepte 1) You are.... But seriously I agree.  Stitch down on a derby looks odd.
[cqrll63] (score 1, diepte 0) How deep is that cut (or imperfection) on pic 7? Any cause for concern?
[cqrlss8] (score 1, diepte 1 OP) Not 100% sure what you're referring to - maybe the sticking on the tongue? Look at the picture with no laces.
[cqrmujk] (score 1, diepte 2) There is a cut on the toe, right by the stitching. These should go back, imo.
[cqro9le] (score 1, diepte 3 OP) Hmm, I didn't even notice that before, even when looking back at the picture. Looking at it in person it feels more like a surface scratch and doesn't seem to be very deep. Here is a close up picture - it obviously looks worse here due to how close it is as compared to looking at it with the naked eye.

http://i.imgur.com/dkARb5S.jpg

I'm not too concerned about this, cosmetically. Do you actually think this could fail in the future?
[cqroc7t] (score 1, diepte 4) Ah, it looks a lot better in this angle. I still wouldn't be happy, but it doesn't look like a spot of failure.
[cqroiek] (score 1, diepte 5 OP) Cool - it failing would be my primary concern. I'm not super happy to have found the flaw, but the cosmetics are mostly moot - I hadn't noticed it prior when handling them and it will be all but invisible from eye level.
[cqrys45] (score 1, diepte 4) Eek, I would never keep that
[cqrz5xa] (score 1, diepte 5 OP) For cosmetic reasons or for concerns about the longevity? Pictures greatly exaggerate how noticeable it is in person.
[cqsdwlp] (score 1, diepte 6) Depends on how deep. Cuts such as that greatly affect the strength and pliability of the leather
[cqug2fl] (score 1, diepte 7 OP) FYI, I exchanged a few emails with Guy from Viberg and he was really awesome about this and we arrived at a solution that I thought was more than fair.
[cqun73u] (score 1, diepte 8) Good to know, if you don't mind sharing, what was it?

=== THREAD fecp45 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2020-03-06  SCORE: 21  REACTIES: 31
TITEL: Even though I wear lightly cushioned 'flat' shoes like Vans/Converse, you can see the effect narrow toe boxes have had on my feet!
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fjnbjuz] (score 9, diepte 1) to be fair, I noticed that my son's toes took this shape long before I ever put him in any shoes. I'd always assumed my own twisted toes were shoe related but now I'm not convinced.
[fjnghs3] (score 7, diepte 5) Very much so! And I especially recommend unshod training on paved surfaces. Minimalist shoes certainly do allow your feet and toes to move and flex but they still have one big thing in common with any other modern athletic shoe: grippy tread and a snug fit.

Our legs are amazing shock absorbers second only to kangaroo legs for the sheer volume of elastic tendons. An inch of cushioned foam underfoot doesn't do jack squat compared to that. Researchers have tried to find a link between veritcal impact and injury for decades and not found anything conclusive. [But some recent studies point to horizontal braking forces as potentially more consequential](https://www.theglobeandmail.com/life/health-and-fitness/article-how-running-gait-increases-injury-risk/).

So when you run on pavement with loads of artificial grip and a snug fit "protecting" your foot from friction your body is given a lot of very misleading signals. Your reflex and instinct is encouraged to land a little too far ahead and push off a little too far behind. At best that's an inefficient way to move, especially landing in front (over-striding) which is a braking move.

That's why truly bare feet can really help improve your running. You learn to rely on secure footing directly under your hips rather than constantly over-extending your feet and using them in sub-optimal ways. It's not about building up tough skin. The skin on my feet has thickened and that makes them slightly more puncture resistant. But if I engage in too much ground friction that thicker skin still blisters just as easily as thinner.

We evolved to handle rough, super hard, super harsh surfaces in bare feet just fine. Our feet didn't evolve to handle getting scuffed on the ground, though, and our legs certainly didn't evolve to handle the jarring horizontal braking forces that artificial grip allows for.

You can try running in minimalist shoes better but for me reflex and instinct are just too powerful. It's like: I'll throw a basketball at you and you try not to flinch or blink. Even if you don't flinch I'm betting you'll blink. Similar to shoes: despite your best conscious effort your body is going to react to what your feet feel.
[fjn4aqr] (score 4, diepte 0 OP) My pinky toe area is red and curved in. Finally going to get TRUE barefoot shoes for both in and outside work after all these years supporting the barefoot movement. Trying to find good looking ones as I feel most are either ugly or overly clown shoe shaped. Current top choices:

-Vivobarefoot Stealth 3

-Vivobarefoot Ra 2

-Feelgrounds original

-Xero Hana

-Inov8 Bare XF 210 v2

-Muki Shoes
[fjnduql] (score 4, diepte 2) I'm curious if what happens is as kids grow up if they don't have their toes boxed in do the pinkies tend to straighten out over time. The feet of adults in parts of the world where most people are unshod don't point in like that.
[fjnfhou] (score 3, diepte 4 OP) Oh ok, so the switch is still definitely worth it all things considered
[fjnh1di] (score 3, diepte 3) oh, yes!! absolutely. Vans/Converse are just awful for me and from looking at your image, there is no way on this earth they are wide enough for you.
[fjn78b4] (score 3, diepte 0) I've Stealth 3, Feelgrounds Original and XF 210 v2. All of them are nice.

Stealth 3 is the widest. It has plenty of space midfoot to forefoot, actually a bit too much midfoot space for me. I just bought them a few weeks ago.

Feelgrounds Orgs are nice, but they are less wider and more rounder around the toes, to the extent that I get a bit of chafing on my pinky toes, as both of them have been broken in the past (Muay Thai) and are like hammer toes more or less. Narrower heel & midfoot, so the fit is more fitted (which I like). The material is mesh, but it's not stretchy, which would be nice. They are coming out with a new slip-on, and if I'm not mistaken, that might have stretchy material. 

XFits are good workout shoes, plenty of space midfoot & forefoot. I use them for working out in the gym.
[fjnak9i] (score 2, diepte 1) At least your big toes look pretty straight. A good friend of mine has really wide feet and horrible bunions on his big toes due to a lifetime of standard athletic shoes. I always lamented that I had such narrow feet but it does seem like that may at least have saved me from big toe bunions. My pinky toes do point in like yours still, though, even after nearly a decade of minimalist shoes and many years of unshod running.
[fjndg5v] (score 2, diepte 2 OP) Oh the minimalist shoes didnt sort the pinkies out? Interesting. What would fix that? Toe spacers?
[fjndpez] (score 2, diepte 3) I've heard toe spacers are what's really needed for pinkies pointing in like that. But I've also heard it might not be that big of a deal.

Now, going minimalist and unshod has spread my toes out more in general. I used to be about an A width and now I'm between B and C. My toenails used to also dig into neighboring toes but that hasn't been true now for years. So removing the restrictions on your toes does help them spread but for extreme cases toe spacers might be needed. I have yet to try toe spacers, though.
[fjngxmb] (score 2, diepte 3) I'd also be interested. I am happy enough for now with the evidence that his twisted toes are not the direct result of any choices I have made for his feet though!! (He is unshod as much as possible and always has wide fitting shoes). My own toes are uniformly twisted on both feet, so I suspect that this is a genetic thing - according to a foot surgeon, I have very short ligaments.
[fjnhe4p] (score 2, diepte 4) I've been encouraging my own two kids to be unshod as much as possible and getting them into minimalist footwear. My 12yo daughter's loves Xero Prios for school. My 8yo boy is a bit too much a slave to fashion and insists on Nikes. But he does love going unshod when it's warmer. I've also finally convinced my wife and she's got some Lems Primal 2s. Her family has loads of hammer toe and bunion problems so all I had to do was tell her I hoped to save our kids from that to get her on-board. :)
[fk09ind] (score 2, diepte 5) I only wear minimal shoes and an unshod where possible and my toes no longer cause me any issues at the very least! I've always been a fan of being barefoot anyway. I need to live somewhere warmer...
[fjndkbw] (score 2, diepte 2) I have 48 in Feelgrounds and 13 in others, so pretty much accurate sizing. Feelgrounds are the snuggest fit.
[fjnesuy] (score 2, diepte 0) Take a look at:

Wildling shoes

Muki shoes
[fjnk2jq] (score 2, diepte 1 OP) Ive looked at these before and the look didnt really appeal to me. But looking at the Mukis again I guess they arent so bad. Might add em to my list!
[fnhdx85] (score 2, diepte 1 OP) Ended up getting my top 5-6 pairs and the only one I didnt return were the Mukis (black leather high tops) even though they were pricey. Thanks for the recommendation!
[fk0hgs1] (score 1, diepte 6) I'm in MN myself but that just means one of my favorite types of footwear attaches to a pair of skis. :) I leverage winter in different ways for running, such as seeking out slippery conditions and use the opportunity to work on running form where you can't leverage artificial traction. I'm a big believer that excess horizontal braking forces are the big enemy of running not verical impact. Super grippy rubber tread on pavement plus a snug-fitting shoe hides those braking forces from you and subtly cues your body into over-striding and pushing off too late. Unshod when it's warmer certainly teaches you to not do that because bare skin doesn't have as much grip and if you scuff that skin it will blister. Glare ice is an extreme example and you're really slow on it to be safe but, boy, does it encourage feet under the hips and quick steps!
[fjnf9yd] (score 1, diepte 2 OP) Interesting. Still think the switch from Vans/Converse to Barefoot is worth it?
[fjnbr2f] (score 1, diepte 1) FYI the Inov8's are great minimalist shoes for narrow footed peeps. Definitely won't work with what you got there.
[fjndu75] (score 1, diepte 2) I find that XFits are regular width, and they (Inov8) also have a 1-5 width scale, so they have a variety to suit different feet. Xfits are wider than NB Minimus and have a more spacious toe box whereas Minimus has more pointy, traditional shape.
[fjnerdq] (score 1, diepte 2 OP) Lol alright. Even this version of em? And I see that NB minimus flair. Thats the only other one others than the ones listed that really caught my eye. I like the look of the Prevails but Im not sure how minimalist they really are. The 10v1s seem like a fan fav. And then years back they sold one called something like MTR00s(?) road running NB mimimus shoes. I liked the look of those and wanted to get em but they only came in obnoxious colors for my personal pref
[fjnm5iv] (score 1, diepte 3) I'm talking about 10v1s which I also own. Most other models are less minimalist.
[fjnd9hq] (score 1, diepte 1 OP) Oh wow, I didnt expect anyone to have these 3. Thanks for the descriptions, I might buy all of em and return the ones I dont like. Whats the sizing like on these 3? Id say im a true size 10 but size down to 9 for chucks and 9.5 for Vans. And do you have any NB Mininus (like Prevail or 10v1s). Those are the only others I considered.
[fjnmbjc] (score 1, diepte 3) Talking in EU and UK sizes, as for 10v1s I've US14D.
[fninxrf] (score 1, diepte 2) Glad to hear you found a pair you liked!
[fjo5rbq] (score 1, diepte 1) Don't lie to the man.
[fjoodim] (score 1, diepte 0) Try Xero sandal. Cloud. Amazing. 5,000 mile warranty. I've done several marathons in them.
[fjoqx8c] (score 1, diepte 1 OP) Forgot to mention the shoes Im getting are intended for work, gym, and casual situations. And im not a runner. But Ive heard great things about these!
[fjsxfbi] (score 1, diepte 0) Try [https://www.correcttoes.com/foot-help/shoe-list/](https://www.correcttoes.com/foot-help/shoe-list/) . Correct toes recommend shoes that have wide toes and work with correct toes. I don't use correct toes but wear Softstar Primal Run Amok and Altras, both of which have very wide toe boxes and are very comfy!
[fjnf9ba] (score -2, diepte 0) Beautiful feet man!

