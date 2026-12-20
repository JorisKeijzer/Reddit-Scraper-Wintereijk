# Label-batch batch_0328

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
Schrijf het resultaat naar `batch_0328.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: jk1iq9, 3etqbw, aygohk).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD jk1iq9 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2020-10-29  SCORE: 14  REACTIES: 37
TITEL: Lems, Xero, and Vivobarefoot comparisons?
POST (source_id=post):
Hi everyone :)

TL;DR at bottom!

About... 5 years ago I decided to take the plunge into minimal shoes with the Lems Primals and loved them even if they were a little dorky at first ;) I immediately jumped over and grabbed a pair of 9to5s as well and they became my absolute go-to shoe as a Substitute teacher that was running around all day. Later on I was super lucky to nab a couple of vivobarefoot shoes, I honestly don't know their models but they are both casual shoes.

It's getting to be about time to get a new pair and I ran into this question because the Lems were the most 'cushy' of the two brands easily. There is a bit more stack in the sole that, while taking away a little ground feel, makes it much easier on the joints. The vivobarefoots on the other hand feel like paper beneath my feet and I'll notice (especially at the old age of 30 XD) that my joints are aching just a bit because I'm almost exclusively plodding around a concrete jungle and I would appreciate a little extra cushion.

TL;DR here!

My understanding of the brands is that Lems has the thickest of the soles, while Vivobarefoot has some of the thinnest, would Xero fall in between? I'd like to get a pair of shoes that has juuuuust a little more cushion and the Prio looks perfect for that.

EDIT - just a bit more cushion than the Vivobarefoot\* sorry. Other brand recs are highly welcome!

Thanks!

Edit again!
So at the advice of u/philthepenguin I checked out the insole more carefully. Apparently Box of the past was an idiot and decided to take a pari of insoles out of a regular pair of shoes and put them into the Vivofits because the old insoles had disintegrated. Those insoles had a small heel lift, not super big but enough to bother me. I took out those insoles and put in some completely flat dingy insoles from a pair of boots I have and BAM next two days no pain.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gagd65z] (score 12, diepte 0) I have had a half dozen pairs of Lems, one pair of xero, and two pairs of Vivobarefoot. Vivobarefoot is going to be your best bet of the three in general. Lems are not particularly true to the barefoot marketing they put out, and Xero is poor quality and (imo) ugly as sin. Not a week goes by that I don’t read either an entire post or comment chain dedicated to how disappointed someone is with Xero. Yes, they have a good warranty,  but also you will be needing it. 

Now, I know I haven’t answered your direct question, but honestly it’s more about the quality of the brand imo. The difference in stack height will be in millimeters. After a few weeks your body will adjust.
[gage7t1] (score 3, diepte 2) Could be a form thing. Could be something some zero drop insoles might fix?

Edit: I should also admit I have an extremely strong bias against Lems and a pretty strong one against Xero. Full disclosure
[gagqmjr] (score 3, diepte 0) Xero Shoes has quality control issues but often  has the most affordable sales. The sandal straps in the back look out of place with some styles, but I like it with the Hana. Lems Primal 2 is more minimal than their casual shoes I believe, but Xero Shoes being between Vivobarefoot and Lems in minimalism is probably generally accurate. ANI Brand is even a little more flexible and low stack than anything but Vivobarefoot, but narrower in the toe box than all of the above and might need sizing up if your feet are even a little wide.

Any others I can't speak for from personal experience.
[gajlha8] (score 3, diepte 0) Here are the stack heights:

Lems: 9 mm

Xero: 5.5 mm

Vivobarefoot: 5 mm

So the Vivo and Xero stack height differences are negligible. However, Vivo's insoles are also quite short, while Xero insoles are similar to Lems in height.

>I'd like to get a pair of shoes that has juuuuust a little more cushion

My advice is to buy a Lems replacement insole and put that in your Vivo shoe. (That's what I did for my Ra II)
[gage0qh] (score 2, diepte 1 OP) Thank you for your response! I actually already have several years of experience with vivobarefoot and they're what's causing my concern. I used to alternate between my Lems and my Vivo but as my Lems just got too rough to wear I started wearing almost exclusively for the past.... Year?   

And in that time I've noticed that on particularly long days my knees and hips would ache a bit which is causing my search now.
[gagghj8] (score 2, diepte 3 OP) I have no problem with your biases at all :) it helps me to understand if anything because I've read quite a few negative things on Xero quality.  I admit I never really gave any concern to form because I never experienced pain during my transition. My feet are still as flat as ever and I still have some knee valgus but my feet also never had any injuries after transitioning.

Thank you for giving me things to think about :)
[gmtnrbz] (score 2, diepte 3 OP) I didn't end up getting anything. With Covid I'm not really walking a whole lot so I can keep limping my Lems and Vivo forward. My eyes are on Freet right now. Attractive shoes that have a simple look and a price that's easier for me to stomach.
[gagp10m] (score 2, diepte 0) I wear Lems and they’ve left me nothing to complain about.
[gagxuh7] (score 2, diepte 0) Hope it’s ok to piggyback onto this question... it’s been about 8 years since I last purchased a pair of primals from lens... they were perfect width wise back then but have heard of/experienced other companies making their shoes more narrow... has anyone experienced this with Lems Primals?
[gagz9hp] (score 2, diepte 0) The Prios would give you a bit more cushioning than the Vivos. And you can remove the insole too if need be. (I  have both for different uses)
[gah49kt] (score 2, diepte 0) Don't have any experience with Lems or Xeros, but have experience using Vivo's  (I run & hike a lot on the Primus FG's currently). Although generally I find the cushion/stack plenty as it is, I can understand sometimes needing a touch more cushion on occasion - one suggestion I'd make is changing up insoles. Might not work with all models, but with the FG's I've tried switching up the insoles from Altras (Escalante's work well) or you can get Ortholite insoles from Freet (which fit perfectly) for example, and that few extra mm makes a real difference  (plus saves buying another pair of shoes?).
[gah97fg] (score 2, diepte 0) No experience with vivos, but I have lems primal2 and Boulder boots (my winter option) for several years and have had no issues.

For xeros I have Hana's, prios, and  coaltons.   The prio is my fav gym shoe with the insole out.   Hana's have the most wear, but I also wear them every day in the office and in summer when not in sandals.    The toe had started to separate but epoxy has held it together for months.     The coalton is the stiffest sole out of all of them.   I don't wear them much other than having to look a bit dressier


As far as sole thicknesses...   Thinnest to thickest is hana, prio, coalton, primal 2, Boulder boot.
[gaixnfq] (score 2, diepte 3) I bought the Prios to replace my 1st gen Merrell Trail Gloves that I've had since 2011. I was hoping they would have similar durability, but obviously that is not the case. I was really hoping they would hold up better, because they are very comfortable. 

On a positive note, I will say that their customer service has been really good. But that is to be expected, as I'm sure they get a lot of practice!
[gai64s6] (score 2, diepte 0) Not sure where you are located but you can check out SOM Footwear. They are in Colorado and do ship international. They make a zero flat wide toe box shoe and it is manufactured all in Montrose Colorado. Might be a shoe to consider, They are not cushioned but if you are a barefoot type these shes are great.
[gak85j0] (score 2, diepte 1 OP) There it is! That's perfect thank you for a great suggestion!
[gak8gs5] (score 2, diepte 1 OP) They have a really unique look that is badass thank you for the suggestion!
[gau67w0] (score 2, diepte 1 OP) To be fair they're very comparable, My Lems Primal upper is a bit rough but still completely wearable, the 9to5 upper still looks new. The soles on both are a bit bald but there was a while when I wore the 9to5 nonstop at work and travel because they were just so comfy, again though, that's like 5 4-5 years of wear. I would not hesitate to recommend them.

The vivobarefoots that I have still look like new with just a slight bit of wear on the soles. I admit that my lifestyle changed a bit that prevented me from walking quite as much as with the Lems but I wouldn't hesitate to recommend them either as both the upper and lower has been fantastic. I decided I'm just going to dye my Vivobarefoots to see if I can inject some new life into them and get a pair of dedicated running shoes on the side :)
[gagy4wq] (score 1, diepte 2) The last Vivo pair I owned caused me insane metatarsal pain... an issue I never ever had before Vivos. I was completely pain free while wearing my Primals years ago... and recently bought some Xero winter boots (first time trying Xero) and they’d not wide enough and are a smidge too snug around my instep... going to try buying another pair of Primals for now, I think.
[gahrgbd] (score 1, diepte 3 OP) Primals were my first and, while they weren't PURE barefoot, they were amazing, just ugly XD I didn't know that about Xero but I seem to keep seeing problems with their stuff through this Reddit.
[gahtvrl] (score 1, diepte 4) Interesting, I didn’t realize that Primals weren’t pure barefoot... years ago they were endorsed by Correct Toes as being completely barefoot friendly (why I bought my first pair, and my I introduction to barefoot shoes) and I thought they checked all the boxes... maybe not though 🤷‍♀️ but from all the others I’ve tried so far, probably my best bet for now. I actually think in the black they don’t look too bad, kinda look like boxers shoes, but in the other colors it does reveal more of their funkiness haha
[gdw538b] (score 1, diepte 1) I second this. I have both Xero and Vivobarefoot and can’t feel/tell a difference in cushion. The main difference I’ve noticed is aesthetics: the Xero shoes generally look gross enough to draw disgusted faces (even black) for anything outside running, whereas Vivobarefoot shoes are more in style. The loops for the laces on my Xero Prios have worn out quickly (I’ve had them for about 6 months) and look like they’ll rip by the end of winter. So, I recommend Vivobarefoot.
[gagm6y2] (score 1, diepte 0) Xero has a removable insole to help you adjust your cushioning. I don't have the other shoes to compare it with but I'm happy with them. Try getting a pair on clearance from any of those brands and return the ones you don't like.
[gahrsrv] (score 1, diepte 1 OP) I saw that with their optional 2mm insole. It's what makes it tempting, I saw somewhere else about them getting good sales around black friday too.
[gmsv09y] (score 1, diepte 2) Yeah, I've been going on 5+ months without the insole and they have been holding up well. What did you end up getting?
[gah7jdy] (score 1, diepte 1) How do the vivos size compared to the Escalantes?
[gahd3xk] (score 1, diepte 2) I can only say from my experience - but I wear 12UK (47EU) in Vivo FG's and 12UK (48EU confusingly) in Escalante's. The insole is a perfect match for swapping over - with the Escalante having slightly thicker cushion. You can also buy the Freet insoles in 6mm which also fit well (in my case those are 48EU).
[gaheslx] (score 1, diepte 3) Good to know. I'm usually a 12 UK in most shoes, however I am a 11 UK in Escalantes (since the longest point is now at the big toe, and not in the middle of the shoe, and I have a large big toe). So I will try a 11 UK in the Vivos. I also think vivos may be a little too thin, but I will swap the insole. Thanks
[gah9ghe] (score 1, diepte 0) The Prios are comfortable, but they are poor quality. I had to replace my first pair after a few weeks because one of the strap loops broke. And I'm currently in the middle of a second warranty claim because the sole is separating from the upper. Fortunately, Xero is going to let me switch to an entirely different model, but I'm not too confident that is going to make much of a difference.
[gahsy3d] (score 1, diepte 1 OP) That, sadly seems to be a sentiment that I've heard about their shoes in this sub. I was so close to getting them but I'm uncertain now.
[gaifjte] (score 1, diepte 2) I've also purchased some Prios and also the Z-Trail sandals. Both of them are some of the most comfortable footwear I've ever worn (great soles) but they started falling apart after one or two months. Sole coming away (prio) and upper getting badly worn and flaking and the sandal strap breaking (while hiking up a trail!!). I wasn't happy, but they replaced quickly.

&#x200B;

Merrell Trail Glove and Vapor glove are both solid, well at least the soles won't come off. But the uppers will need a little fixing after a while.
[gaii1ck] (score 1, diepte 3 OP) That first part is definitely what scares me too. A great policy standing behind your products is amazing but... if it's constantly used because your products constantly fail...

My Lems are 5 years old and I STILL wear them, the 9to5 are in fantastic shape if not for the almost completely bald sole, the Primals are actually kinda beaten up but they were my do-it-all shoe. My Vivobarefoots were purchased second hand maybe a year or so later and they're still in surprisingly good shape, the soles are just starting to show wear, and the uppers are still in great shape, I just hate the color XD

y'know... maybe I could just dye them and get another few years out of them. The Vivo's I wear most are grey and I want black. Shouldn't be hard. Thanks for the unintended eureka!

Also I've checked the Merrells and have been super tempted before. Just never pulled the trigger.
[gahcgzx] (score 1, diepte 0) Other Options: 

Joe Nimble
Tadeevo 
Feel Grounds 
Soft Star Shoes 
Wildings 

I am not a fan of Xero, and I like some of the Vivios, but not all. I find some of them too narrow. I’m a contractor, and I work in Lems Boulder most of the time, or if I’m just painting, the Mariners. I like the cushion for work, but it’s still zero drop and a wide toe box. I’m able to transition easily to being unshod when home or jogging and hasn’t had any negative impact for me.
[gahws0q] (score 1, diepte 1 OP) I think that's kind of where I'm at right now, I'm a sub, soon to be teacher, and I'm on my feet quite a bit so I was interested in trying to get something with a little more cushion. I didn't really consider adding padded insoles as an option. I appreciate your recommendations and will check them out. Just prices hurting XD
[gai1x48] (score 1, diepte 2) For sure. Totally get it. When I was working in a kitchen, I wore a non slip Birkenstock Boston - I was worried about all the progress I’d made switching to barefoot, but it was fine. 

The cushion works for me at this point, I’m on my feet all day. I have days where I’m sore, but I’ve tried switching shoes and different things, and I learned some days there may be some pain, but I realized it wasn’t my shoes, it was usually a tough day at work or something. I don’t have it very often
[gaibrwx] (score 1, diepte 1 OP) Southern California so that fits perfectly for me and those are nice! A little pricy for me but if I can get several years out of them then that's perfect thank you so much :)
[kq1g3rd] (score 1, diepte 2) I know this is a few years old. I’m looking to get a pair of barefoot shoes. And was wondering if this worked out for you? Or what you did….

I’ve been wearing sneakers my whole life and boots and never could find anything the worked for my feet and I’m getting older and just tired of what I find in the stores. I have some toe shoes and another pair of minimalist shoes in the past. TIA
[l88ozl1] (score 1, diepte 3) Classic reddit moment, no answer. LOL
[mayubh3] (score 1, diepte 4) Indeed
[no66cf3] (score 1, diepte 3) WE REQUIRE ANSWERS!
[gajy45t] (score 1, diepte 0) Maybe check out https://wildling.shoes, i recently got a pair of Wombats i'm very happy with. I don't know how the summer shoes are like though.
[gau4wjd] (score 1, diepte 0) Been wearing the Primal for the last 2 months and they've been great.

How is the Vivobarefoot durability compared to the Lems?
[imeuito] (score 1, diepte 0) dude the sole on the aqua x sport is just amazing. road running feels like have nothign on too
[lcad3mi] (score 1, diepte 0) I am wearing the Hykes Pinnacle and love them.
[lgsjtfy] (score 1, diepte 0) I’m here because I’m thinking about buying a pair of Motus Flex and I’m balking at the $190 price. I have three pair of Xeros that I’ve worn the hell out of for the last few years. I do everything in them: walk, hike, train. And they’ve held up amazingly. No problems. I’ve only seen anecdotal evidence as to why one is better or worse. My only negative thought about Xero shoes is that I don’t like the color options—but Motus Flex is no better.

=== THREAD 3etqbw ===
SUBREDDIT: r/BarefootRunning
DATUM: 2015-07-27  SCORE: 4  REACTIES: 37
TITEL: Is bare foot running more efficient?
POST (source_id=post):
I finished c25k a couple of weeks ago and I've been running 5k every couple of days since then.

Last week, I had the idea of running barefoot (without a clue as to what I'm doing or how to ease in to it).  I did my 5k barefoot, and not only did I get my best 5k time (that I haven't equalled again since going back to shoes), it didn't seem to tax me as much in terms of heart rate etc. I maintained a steady constant pace for the entire length of the run instead of tailing off in the last couple of ks like I normally do.

However, the run taxed me in other ways. My calves hurt for days afterwards, along with the arch of one of my feet.

What I'm trying to do now though is tease apart what happened.  Is running barefoot more efficient, hence me feeling better during the run (and the calf pain etc simply because I didn't ease in to barefoot running and overdid it)?  Or did I simply run a better run and being barefoot was incidental?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ctidz8d] (score 20, diepte 0) It's probably more correct to say that running barefoot promotes a more efficient running form. Not wearing shoes does not automatically make you a more efficient runner.
[ctib0ai] (score 7, diepte 0) I just picked up my old nike runners (I just use them as normal shoes nowadays) and they must weigh at least half a kilo, that's one objective metric, 250 grams on each foot each step, adds up.

Then there's the cushioning aspect, your achilles tendon is supposed to absorb the impact and reuse it to propel your leg forward, so any cushioning is going to rob energy from that process. 

And finally, heel striking means your leg is hitting the ground at an angle that is slowing you down every step as the vector of the opposing force to your strike points behind your center of mass. 

Just some ideas. 

BTW, take it slow, you sound like you might be setting yourself up for injury there.
[ctichus] (score 5, diepte 2) do a 5k shod once or twice a week to preserve the endurance, and do the remainder of your runs unshod with a mileage reset
[ctidzee] (score 5, diepte 0) This is one of those somewhat loaded questions that tends to draw ideological people rather than solid evidence. That said, the data I've read indicates barefoot and minimalist running is less efficient, both for energy expenditure and top speed.
[ctin5lp] (score 4, diepte 1) > That said, the data I've read indicates barefoot and minimalist running is less efficient, both for energy expenditure and top speed.

Do you have a link for this?
[ctj2iu9] (score 3, diepte 2) The link you sited says: 
>Numerous studies have shown that adding mass to shoes increases submaximal oxygen uptake (V˙O(2)) by approximately 1% per 100 g per shoe.  

Increasing shoe mass does increase metabolic cost.
[ctic9ga] (score 3, diepte 0) From what I've read*, running barefoot is actually slightly less energy-efficient. Your stride is more efficient, but you generally have to take more steps and make more minute adjustments. But to me, the benefits of preserving my body outweigh it.

*I believe it was written by Jay Dicharry, but I forget which book.q
[ctideq4] (score 3, diepte 1) I would agree, even if only mentally, you have to be paying active attention to every footstep, while with normal shoes you can pretty much forget about your feet. Vibrams strike a happy medium in that you can stop worrying about every little sharp stone but still you feel the ground.
[ctieljh] (score 3, diepte 0) Minimalist running is more efficient for those individuals who are comfortable and proficient in doing so.

Running in regular shoes is more efficient for those individuals who are comfortable and proficient in doing so.

http://www.runresearchjunkie.com/the-effect-of-footwear-on-running-performance/
[ctiml2h] (score 2, diepte 1) I came here to say this as well. and it's from Jay Dicharry's book *Anatomy for Runners*.
[ctinat6] (score 2, diepte 2) Do you recall the methodology he used to determine that barefoot is less efficient? Any theories as to why it's less efficient?
[ctiffnk] (score 2, diepte 2) Don't discount the psychological edge.

"Baseball is 90 percent mental; the other half is physical."
[ctnoxv7] (score 2, diepte 0) http://naturalrunningcenter.com/2011/09/18/winning-air-force-marathon-natural-running-centers-dr-mark-cucuzzella-44-238/

Dr. Mark talk about shoes vs. barefoot.
[ctib7in] (score 1, diepte 1 OP) Don't worry, I have no intention of repeating that. My body clearly told me it was too much. If I keep at it, I'll be easing back in...

The issue is after just getting to 5k, I'm reluctant to ease back to shorter runs to get my body used to barefoot running...  But if my run wasn't an anomaly, it sounds like it'll be worth doing anyway...
[ctiftfv] (score 1, diepte 2) If you enjoy running unshod, but appreciate cushioning, consider running on a nice trail. Sand provides even more cushioning and is more challenging.
[ctig3yp] (score 1, diepte 3 OP) I really enjoyed the barefoot run *during* the run, but it was the after effects that got me.  As long as I can mitigate those effects by building tolerance over time, then I think I'll be doing more of it.  I didn't miss the cushioning during the run at all...

No trails near me though.  I've got a path through a nearby park, with plenty of paths (paved cement) through it, and those are what I run on.
[ctighb4] (score 1, diepte 4) If you enjoy running unshod, then continue doing so. I started 5 years ago, still find it exhilarating.

Contrary to some, I think that smooth cement is the best surface for running elastically, if one has healthy feet.

Good luck!
[ctimkc3] (score 1, diepte 1) unfortunately the literature does not support your statement that the shoe mass increase metabolic cost. In fact, running in lightweight cushioned trainers may be more efficient. 

http://www.researchgate.net/profile/Jason_Franz/publication/221864031_Metabolic_Cost_of_Running_Barefoot_versus_Shod_Is_Lighter_Better/links/02e7e529f7995805b9000000.pdf

Perhaps due to the increase muscle activity required to reduce the magnitude of impact during barefoot running.
[ctiw8dj] (score 1, diepte 2) Huh, weird, I'd have thought that at least was a slam dunk argument like calories in, calories out in dieting...
[ctixuqg] (score 1, diepte 2) Wow, 12 test subjects. Impressive.

Not meant as criticism to you but to the scientists out there. There are too many of these small sample size studies. In my opinion their capability of proving anything is severely diminished.
[ctkhbje] (score 1, diepte 3) Yes, the small sample size definitely limits the ability to make any large inferences. It would be great if we could get a larger sample size for these kind of studies, but this at least provides us with a small data set to begin to solve the problem. We have to start somewhere right? You're not going to get any funding to continue this sort of work without any results showing that an area is worthy of more research.

You should remember though that it can be very time consuming and costly to complete these sort of research studies, so they almost limit themselves to small samples from the get go.
[ctkh43l] (score 1, diepte 3) If you read into the introduction more they begin to separate the results of the studies they are talking about. A more in depth look proves that the problem of shoe mass is not as simple as if first appears and depends on many factors such as how one's mechanics change with different shoes (ie. increasing knee flexion during swing would decrease the torque required of the hip flexors to complete the swing phase which could offset any negative metabolic effect). 

In the most comprehensive of these studies, Frederick et al. (17) quantified that, across a range of running speeds, V ̇O2 increases by 1% for each 100 g of mass added to each shoe. Thus, if all other factors remain constant, running with shoes that each have a mass of 300 g should increase V ̇O2 by 3% compared with barefoot running. However, of the seven studies that have compared barefoot and shod running (5,12,13,17,18,25,29), only two (12,13) have found a difference of that proportion. In fact, only those two studies have found any statistically significant difference in V ̇O2 between barefoot and shod running.
[ctkjdmw] (score 1, diepte 4) > Thus, if all other factors remain constant, running with shoes that each have a mass of 300 g should increase V ̇O2 by 3% compared with barefoot running.

All other factors don't remain constant...the 1%/100g thing is for shod running.  Barefoot vs shod is a different animal considering that other gait aspects change, hence the 2/7 you mentioned.  

I think there are two separate questions: 

1) does shoe mass affect shod running economy? 

2) Is there a difference between barefoot and traditionally shod running.  

Are you a researcher in the field by chance?
[ctkmn0d] (score 1, diepte 5) Yes, I would agree that there are a multitude of questions that can be asked by reading this article, and that is the beautiful thing about research! 

How I interpret this paper is that regardless of footwear choice, adding mass does increase the metabolic cost of movement (not surprising). What is interesting, is that shod running was more efficient than barefoot running regardless of the amount of mass on the foot. So standardizing the mass of the two conditions allow us to see that it is likely differences in gait mechanics (say increased knee flexion during barefoot running) that makes it more costly. 

Going back to your main point, it seems that not a clear consensus has been reached as to whether running barefoot is more efficient than running shod. Here are two studies, one that shoes barefoot is more efficient and one that shows it is not until you compare it to the same individual wearing a 350g pair of shoes. 

http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.454.3985&rep=rep1&type=pdf

www.researchgate.net/profile/Guillaume_Mornieux/publication/5820585_Barefoot-shod_running_differences_shoe_or_mass_effect/links/00b7d530b1ef25c31d000000.pdf

So, I think we still have a lot of work to do to answer our question. which also requires us to consider the surface being run on. Perhaps BFR is more economical when performed on grass or dirt?

And yes, I do study running, but not specifically barefoot vs. shod. This is just interesting to me as an intermittent barefoot runner. Yourself? by your flair I take it you work for new balance?
[ctiw2xz] (score 1, diepte 3) I'm not familiar with that material, but I know one area of inefficiency in barefoot running.  Because you are generally moving your legs faster (shorter, quicker strides) you have more frictional losses both within and around them.
[ctj3cdh] (score 1, diepte 4) Hmm, I always thought quicker strides was more efficient because there's less breaking force when you land. With fewer strides, each stride takes more time and your feet spend more time on the ground per stride. Therefore, your feet land farther in front of you and leave the ground farther behind you. The force you exert with your foot is generally a straight line from your center of mass to the ground, so if you land farther in front, you're exerting more horizontal breaking force (because the line from your center of mass to the ground is less vertical). That means you have to use more energy to push off horizontally in order to maintain speed.

But I concede that with more strides, you are lifting your foot and lower leg more, so I guess there's some tradeoff.
[ctju7gs] (score 1, diepte 4) Dr. Mark moved his legs quickly enough to win the Air Force marathon twice! :D
http://naturalrunningcenter.com/2011/09/18/winning-air-force-marathon-natural-running-centers-dr-mark-cucuzzella-44-238/
[ctie4pi] (score 1, diepte 1 OP) > This is one of those somewhat loaded questions that tends to draw ideological people rather than solid evidence.

Yeah, I was aware that by posting in a sub dedicated to it, the answers may be biased, but so far, people seem to largely agree with you that it's *less* efficient.

Guess that just means I was "in the zone" on that day :)
[ctiwt6n] (score 1, diepte 2) Not handy. I can google it for you later, or you can do it yourself. ;)
[ctifwqu] (score 1, diepte 1 OP) Awesome!  Thanks for the link!
[ctignmr] (score 1, diepte 2) The problem with the studies is that they are conducted on the habitually shod.  Also, becoming good at unshod running can take years, which is beyond the scope of any study.  Running shoes typically don't even fit the habitually unshod! Then again, most people who are trying out unshod running, don't stick with it anyway.  However, those of us who do, wouldn't have it any other way!
[ctiy88n] (score 1, diepte 1) Finally, a meta-analysis. Sadly enough still no real definitive answer though. SidRunshod makes a good point that these tests are often done on the habitually shod. Also, these tests were not done by time-trial or time to exhaustion which basically excludes long distance running.
[ctj9sgz] (score 1, diepte 0) No. But it does feel good.
[ctk3mka] (score 1, diepte 0) I've found that landing on the middle of your foot is much less taxing on your legs than landing on your heel when barefoot. I think it redirects the shock of landing. I did research before starting barefoot, you should too. And definitely start out slow. And also keep in mind that running barefoot uses a different set of muscles than running with shoes, so that's probably why you felt sore.
[ctnp185] (score 1, diepte 1) http://www.newtonrunning.com/blog/running-science/from-the-expert-dr-mark-cucuzzella-on-single-focus-running-studies/

Here are Dr.  Mark's thoughts about landing.
[ctou243] (score 1, diepte 0) I felt the same way the first time I ran a 5k barefoot, and after it did suck a lot. If you like what barefoot running has to offer, just bring your mileage down and work back up. The first couple weeks I ran barefoot I had a lot of top of foot  and calf pain... But just keep running! I ran a half marathon last week and my legs felt fine after. I tried running in my normal running shoes and it just sucked!
[ctplaok] (score 1, diepte 1 OP) > If you like what barefoot running has to offer, just bring your mileage down and work back up.

I'm trying to avoid that for now, as my running is supporting my weight loss.  After just having reached 5K recently, I'd like to sustain it for a while.

I have however grabbed myself a pair of Brooks Pureflow shoes.  They're not minimalist shoes as such, but they only have a heel of 4mm above the toes.  I figure once I'm used to running in them and have hit my weight loss goal, I'll start looking further at a proper transition, with reduced mileage...

=== THREAD aygohk ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-03-07  SCORE: 18  REACTIES: 37
TITEL: Barefoot shoes are great but what about when walking on hard/unnatural tiled floors 40hrs/wk?
POST (source_id=post):
A lot of my experienced co-workers have knee/back/arthritis issues that they believe is largely related to the harsh flooring. I know those issues are inevitable as humans age but I want to try to maximize my longevity. Are barefoot-ish shoes still the most ideal option?

LifeProTips has a massive post on workplace footwear and one of their main points is wearing arch support. https://www.reddit.com/r/LifeProTips/comments/2z5l3j/lpt_servers_chefs_teachers_retail_people_etal_how/

At work I typically wear light cushioned flat shoes like Vans and am wondering if Im hurting myself more than helping.

I realize the responses might be a little biased considering this is a barefoot subreddit, lol

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ei0pady] (score 35, diepte 0) Arch supports won’t help you in the long run. The only way to strengthen your feet and ankles is to use the muscles in them. 

Hard, tiled floors are actually great for barefoot minimalist shoes, because they are consistent and you don’t have to worry about stubbing a toe on a rock or something like that. 

Wearing shoes that aren’t perfectly flat puts your hips at a bad angle which is fucking up all your coworkers’ backs. 

I do a lot of walking on tile floors for my work and while my feet sometimes get tired, my back and joints have never had any problems. 

I wear vivobarefoot shoes. They have plenty of styles to choose from
[ei0s51x] (score 15, diepte 0) > they believe is largely related to the harsh flooring.

Completely not the problem. Too much reliance on overly supportive shoes putting your hips and back at all the wrong angles as well as over time letting the muscles in your feet and ankles weaken is the problem. It's posture and how you move not the floor.

We evolved to run and walk barefoot on *rocks* in addition to other harsh surfaces. Hard, smooth flooring is not a problem.
[ei0tsvw] (score 15, diepte 0) I manage a plumbing supply warehouse. I'm on my feet 10hrs a day on concrete. Used to wear Lems primals. Got my 1st pair of primals when they were still "Stem". Now I wear Boulder boots. My feet, legs, & hips are never sore at the end of the day. I wear em loose so I can slip em on & off in the morning & evening. 

Still have my primals. Just prefer my boots for work. A little more protection if I spill my coffee, lol.

I'll never go back to regular shoes.
[ei0v48c] (score 10, diepte 1) I’m gonna be honest here: walking around on concrete was a hard push for me, and I would have to ice my feet all the time. I was getting so sore I would have to switch back for a few days. I’m a portly fellow, so that helps explain it.

I would say it took about 2 full years to become fully adapted to the point that I can do Crossfit and stuff and basically never get a strain or bad bruise on my feet. I also switched to the new balance minimus which has a vibram sole, which gave me a bit more padding. I tried the merrell vaporglove 2s, but they were too minimal for me.

Don’t be afraid to go back and forth between your old shoes and barefoot shoes, it took your whole life to get to this point, switching to barefoot is also going to take time to get used to.

Edit: also I want to report that I wore two pairs of vivobarefoot motus until the soles were completely blown out, they were my favorite by far. Unfortunately, they don’t seem to make them anymore. Super comfortable after the break in period though.
[ei0olmf] (score 9, diepte 0) Would love some input on this question as well.  I'm in the same boat. Transitioning to zero drop and I work 40 hrs per week in a warehouse on concrete slab. I've tried athletic shoes, hiking shoes, flat bottom shoes, and still haven't found the answer for my feet. Lately I wear boosts from adidas , but have had some plantar flare up so I've been looking into minimalist footwear such as Lems Primals.
[ei0qanm] (score 8, diepte 0) I've been wearing minimal shoes to work for about 10 years, and much of that has been working on my feet on hard surfaces. The transition was a little uncomfortable, but once I had adjusted and strengthened my feet it was a huge change. I almost never felt like my feet were tired or sore. Even after 12 hour shifts when my coworkers were struggling my feet would feel fine. That has been my experience anyways. I will note I was just 20 when I made my transition which most likely made my transition relatively easy.
[ei0r8ln] (score 5, diepte 0) Ive been wearing a pair of Xeroshoes coalton to my 40-50+ hr a week retail job for the last year with no issues, other than having to change the insoles since i wore the original ones out. I usually only wear them at work too, they go in the floorboard of my car as soon as work is over for the day
[ei0s3mr] (score 5, diepte 0) From personal experience, they do wonders for walking on hard floors. I was working at a bakery for a few months where I spent between 7-10 hour shifts standing, walking, and carrying heavy things. When I started out I wore my usual hiking shoes to work, and my feet, lower back, and neck would start aching after a few hours. I tried wearing my Nike Free running shoes and it actually made it worse. I switched to tadeevo minimalist shoes and aside from some initial soreness on my soles, I didn't experience any pain upstream from all the standing and walking on the hard tile floors.
[ei1d2f0] (score 5, diepte 0) Short answer, its probably lack of active joint range in hips, midfoot, ankle, tibia etc that are causing knee/back/arthritis issues.  Wearing cushioned shoes helps accommodate those limitations "comfortably", but over the long term you will feel that compensation in your back, knees, feet.  

I'm a huge fan of minimal footwear, but I also believe its not realistic for most people.  It can take a long time to switch, can be painful, causes style issues for many people, and is not generally supported by people's social circle, medical contacts, or their own world view.

However, I believe that most who successfully transition to minimal shoes have also acquired more active joint ranges.  When you get to that point and also have the basic requisite strength, it doesn't really matter what you're walking on.

But if you don't end up with proper joint range, it can be hard on the body and something will pay the price at some point - as that type of footwear change will put even more demand on your body.

Having more controllable joint range is imho the reason why plenty of people wearing regular shoes don't have any issues at all.  People with good active joint range control have less pain and injury no matter what shoes they're wearing.

It seems obvious that we should have full controllable range on your joints - but how many people have evaluated their hip or tibia range, much less tried to change it?  And how do you change it?   I never knew until recently.

I experienced long term physical disability that was on par with someone much older.   A serious foot injury and poor prognosis left me with foot pain, back pain, knee pain, whole body pain, mobility issues, using a walker for extended periods and much more.  

Most people think being immobile for a few months is difficult, I went from surfing, running, backpacking to the couch for 6.5 days a week for several years.  I could barely sit, stand, or walk.

While there was a little bit of success from all sorts of things like stretching or yoga, acupuncture, strength training, pilates, pain meds, physical therapists, etc - they all only helped slightly, even in aggregate.  

I finally worked with a trainer on restoring control at the end of my joint ranges, and everything changed within a couple months.  Once your body mechanics work more as intended, it distributes the load around correctly.  Hips working right means less load on your back and knees.

There are some relatively easy skills you can learn to re-acquire more active joint range.  I would suggest looking into functional range training or kinstretch, once you learn a few things you can incorporate on your own a few minutes a day:

[https://functionalanatomyseminars.com/find-a-provider/](https://functionalanatomyseminars.com/find-a-provider/) 

&#x200B;

Here's a couple posts to check out:

Football team doing hip work: [https://www.instagram.com/p/BuuQgbKhT2J/](https://www.instagram.com/p/BuuQgbKhT2J/) 

Tibia stuff: [https://www.instagram.com/p/BtvuVPnBQ0O/](https://www.instagram.com/p/BtvuVPnBQ0O/) 

Cossack: [https://www.instagram.com/p/BujnKryBISc/](https://www.instagram.com/p/BujnKryBISc/) 

(I never thought I'd be able to do a cossack, wasn't training for it, but am now capable of that move as a side effect of working on joint range.  I'm almost 50 btw.)

&#x200B;

Honestly, I can hardly believe I've gone my whole life without knowing that anyone can restore joint range, and how much impact it has on feeling strong, reducing injury, flexibility.  You would expect pain walking with a bad knee, but somehow its totally cool to have bad hips, or a tibia or midfoot that doesn't rotate?!

End range joint control should be the starting point for anyone coming off injury, dealing with back or knee pain, and before any real strength training, and should be taught to everyone from a young age.

Thanks for reading, I know its long!  Please let me know if any questions.

&#x200B;
[ei0twur] (score 3, diepte 0) My experience isn't with work, but I have found that over time, my feet hurt less with zero drop footwear or a lack thereof.  I do think the addition of some cushioning from a shoe helps while getting used to it.  I am happy barefoot in my kitchen for hours now, but I would have pain initially, which was relieved by wearing anything with a flat sole.  

To translate that to work 40 hours a week, you might want more cushioning to start.  Note, I don't mean especially soft stuff, just a thicker layer of rubber or whatever firm sole, because that firm sole is still much softer than tile or concrete.
[ei0xucd] (score 3, diepte 0) I think,
On flat unatural surface :
barefoot > barefoot shoes > shoes

On uneven natural surface:
barefoot > barefoot shoes > shoes

I recommend going outside (barefoot if possible) into nature (dirt trails perhaps, leaf litters forest, grass at the park, sand etc.) so that you can train your gait on  uneven terrain. 

The beauty is that no two steps will be the exact same. This forces you to be aware of how you are stepping and trains your foot to make all of those micro adjustments to keep a strong footing. 

It is not the flat surface that causes bad form, it is that we can get lazy when we are subject to a repeating movement pattern. 

What happens is your muscles will get tired and exhausted if you are constantly doing the exact same motion. Which occers when walking on a flat surface, we often don't become aware of the worsening form because there is little attention that needs to be brought to the feet because 1. we have desensitized our foot from the ground using shoes 2. we subconsciously feel as though we do not need to pay attention to the ground as we assume it is constantly flat and our body has memorized how to walk on a flat surface.

The reason it is important to practice walking on natural surfaces is that it teaches you to become aware of your feet and how you step, and this also helps you relearn  how to naturally step. So that now when you go back to the flat surface you will hopefully remember to give your footing more attention. 

It is possible to walk on flat surfaces with a natural gait but it is easier to become lazy and tired. The body craves variation, it does not like doing the exact same motion repeatedly as this gives no brakes to the muscles in question. It likes to be able to feel as much variation as possible as this gives you a better idea of your environnement and also your body so that when something like a crack in the floor occurs it won't twist an ankle or some shit cause it didn't remember how to work a slightly different range of motion. It also tires less easily when there is more variation. Sorry for the long comment and rant, I hope you get something out of it.
[ei0y4lk] (score 3, diepte 0) Arch support is crap. Don't use it. It harms your feet instead of adding stability.

I remember before I started with barefoot shoes I could get a back pain. It went away when I got rid of regular shoes (along with my chronic ITB inflammation).

But if your interested in trying barefoot shoes, please be careful and start slow. I world definitely recommend against doing 8 hours a day from the start. Start with just one hour, and gradually build it up. Your feet need a long time to strengthen, if you go too hard you'll probably injure yourself.
[ei2r23b] (score 3, diepte 0) There are a lot of self appointed experts in this debate, and I don't believe there's a scientific consensus on the issue.  That said, I'm squarely in the "minimalist shoes build stronger arches and better posture" camp.  I wear Prio's on 16-30 hour shifts in a hospital, and my feet are pleasantly sore after I finish a shift like I had just finished a workout.
[ei1xrr3] (score 2, diepte 1) I've found that using plantar fasciitis socks helps when the ball of foot, heel, plantar tendon, back heel tendon, or calf muscle feels sore. The sock stretches the lower leg which helps relax the muscles and reduce pain. I'll wear them a couple of hours or more at night when I feel pain from the day in those areas.
[ei2have] (score 2, diepte 1) You're mostly right . . . but the truth is that hard smooth flooring (as well as the streets, sidewalks and paved trails that most runners - even barefooters - run on) do present a problem. 

Without any lumpiness to the surface, our feet contact the ground the same way every time.  We aren't forced *at all* into contracting our arches in specific and myriad ways.  And with the ground being perfectly level, our hips and ankles and low backs don't experience any variation either.  

There's neither much feedback during planting nor any variation forced in the stride.  Running like that, on perfect surfaces, quickly becomes an actually repetitive motion.  Repetitive actions are the ones that are damaging.  Combine that with the fact that our form is not corrected by any obstructions, and thus can persist for years without consequence, and I think it is clear that hard smooth surfaces can definitely lead to problems.

But you are right that it is not in the way people traditionally imagine i.e. hard impacts etc you just are overlooking and oversimplifying things :) no big deal.

Mostly we imagine that rough terrain is more difficult when barefooting.  In my opinion, and from my extensive experience, it is  only more difficult at the inception of training.  Once feet toughen up and get "smart" enough to react responsively to what they feel, rough ground is far better than smooth pavement.

Retaining good form on perfectly flat level surfaces is much more difficult and nuanced.  You pretty much have to already have good form and body awareness and even then bad habits can creep in without you knowing.  

And all this is somewhat exacerbated when you start wearing shoes or sandals.  The thicker they are, the more they homogenize every step anyway.  All of the nuanced feedback is lost, and thick sandals are so inflexible that the foot can't change its shape much.  Wearing thick footwear (even if it is otherwise "minimal" via zero drop etc) makes almost all surfaces into something akin to flat pavement where we do not have to react much to the ground and our feet do not change shape much with each step.
[o2nklso] (score 2, diepte 4) Mostly Escalantes.
[o2noivv] (score 2, diepte 6) I haven’t had the Lems in awhile but I just wore them out and wanted to try other shoes. I had no complaints. I wear the Altras mostly for rucking now. I have moved on to Xero and Luna sandals for running and Merrell Vapor Gloves if I want closed toe.
[ei0xvgu] (score 2, diepte 0) I wear Xero Prios, spend 4-6 hours per day on my feet in the warehouse.

I switched back to Nike Free RNs for a few months, only a 6-8mm drop, but they killed my feet, the arch support kept digging in.  Never again.
[ei15mc2] (score 2, diepte 0) Tile floor sounds great for barefoot. A friend worked security for a very large old building, and he used to let me in after closing to run on the smooth marble floors. Lovely.
[ei1ul30] (score 2, diepte 0) I’ve been running completely barefoot for six years. Flat surfaces are ideal for strengthening feet and arches.
[ei21nku] (score 2, diepte 0) I uses to work in a warehouse that didn't have osha standards, so we weren't required to wear steel toe boots. We definitely should have been required too, but because they didn't make is I got away with wearing Vibrams there. It took a while to work up to it, maybe a few months of me bring sneakers and switching back and forth between the vibrams and sneakers, but eventually I started exclusively wearing vibrams there. 10 hour days 4 days a week, sometimes overtime too. It felt great and did it for over a year without any problems, and there was another vibram-nut there that did the same thing.
[ei26sdi] (score 2, diepte 0) Think about it. Walk around barefoot at home and think how effortless it is. Go for a long ass walk barefoot. And i promise you, you will not have pain. Personally i get hip pain from regular shoes if i walk a lot, and i know it disappears once i take them off.
[ei2cend] (score 2, diepte 0) Your feet are squishy! Remember that.
[ei0o4ke] (score 1, diepte 0) I would guess the problems are related to the exact same wear in the same places every day.  And some walking on irregular terrain, like a trail in the woods, would help.  

Don't know what kind of shoes would be best while you're working.
[iw9vawr] (score 1, diepte 2) I know your comment is 3 years old - lol - but what kind of socks do you have?
[iwa00dv] (score 1, diepte 3) I have two [Strassburg Socks](https://smile.amazon.com/gp/product/B001AW3O00/). I'll wear both at the same time.

Other things that can help are rolling the foot with a ball, or massaging the calf with massage gun, or rolling the calf with a foam roller (less intense) or ball (more intense).
[i27g1nd] (score 1, diepte 1) Have you found a good insole replacement? I’ve been struggling with that part.
[i2cabb2] (score 1, diepte 2) No i never did, i actually wore that pair of shoes out a long time ago, im hard on my work shoes, i was just putting the cheap walmart insoles in
[i2e32nn] (score 1, diepte 3) Thank you so much for the reply! At a new job wearing my non slip Prios they just came out with. Hope I figure it out, and hope your feet are doing great.
[ei29uyh] (score 1, diepte 1) This is really interesting, I work in an environment where boots really are preferred, with a mix or walking/standing on concrete or outside.  I can tell it's my work boots (regular) that are messing up my back, the only minimal type option I have found is the Boulder boots, but I was hesitant with all the concrete.  If I have to stay at this job another year, I might have to get a pair of them.  My body is so much happier in my minimal shoes & sandals.
[ei0up4o] (score 1, diepte 0) For work I bought the Merrel Parkway Emboss, 0 drop, black leather but sporty, good cushion (my ankles are broken due to an accident so I can't train my feet running anymore), and I love them!
[ei0wd3w] (score 1, diepte 0) I alternate between Altras, Lems, and Xeros. I work 50+ hours a week in a medical office, largely on my feet. I only have foot pain when I first come back from extended time off.
[ei2blpz] (score 1, diepte 1) Could I get your opinion on Lems compared to Xeros?
(15 reacties met lagere score weggelaten)

