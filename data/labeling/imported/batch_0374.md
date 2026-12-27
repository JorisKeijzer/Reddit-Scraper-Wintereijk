# Label-batch batch_0374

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
Schrijf het resultaat naar `batch_0374.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1004p3q, reuq2s, 5kop35, 7rbrm2).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1004p3q ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2022-12-31  SCORE: 7  REACTIES: 33
TITEL: Plantar Fasciitis - Any point in going to a doctor?
POST (source_id=post):
I have a moderate case of plantar fasciitis…I can’t run with it but can walk to okay. Working on scheduling a doctor/PT appointment but is there anything they can really do (short of surgery). I’m doing icing, stretches, compression, insoles, scraping, etc…basically the advice you can find online. Is there realistically anything else a doctor can suggest?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j2fni47] (score 21, diepte 0) When I developed PF, my PT put me on a regimen of foot and ankle strengthening exercises. I still do them every day and it keeps the pain at bay. Note that I did a verrrrry slow buildup (roughly 7 months) but I'm now running 90+ miles/week pain free. Try some of these and see if they help:  
  
Arch lifts. Do 3 sets of 10 reps per foot  
Toe curls. Get a towel and scrunch it towards you for 2 minutes  
2 minutes of rolling your foot on a spiky ball  
Eccentric calf raises. 3 sets of 10 reps  
Get a balance board and balance with one foot at a time, 2 minutes per foot  
  
YMMV with orthotics. I tried them for about 5 months and felt that they were making my runs/pain worse
[j2fl91w] (score 11, diepte 0) I got a Hoka with the most support from their orthopedic line. If you go to a doctor it should be a sport medicine person or they are useless. I went to a regular podiatrist who suggested an insole and told me to find a different sport. And I had to pay for the visit.
[j2gsg1n] (score 9, diepte 2) Strengthening is the only thing that will really cure it. The eccentric calf raises were the key one for me I think. Plus the toe scrunches.
[j2fis4f] (score 6, diepte 0) None of the things you listed will help.  It needs tension and load, progressively getting harder.

In contrast an arch support wont help but the support can stop you overloading it during normal duties.
[j2gu659] (score 6, diepte 0) My "secret" plantar fasciitis cure is to walk 3 - 5 minutes barefoot outside over varied terrain (ie dirt/roots/nature trail type terrain) 2 - 3 times a day.  The varied terrain is like the massage/golf balls etc except better because it is more varied and dynamic.   I was able to resolve my pf within a couple weeks doing this, whereas I battled it for months previously.
[j2g0kbt] (score 5, diepte 0) The first thing you need to do is find the reason why your PF developed in the first place and change your behaviors immediately. This is of utmost importance.  In my case it was do to being a cheapskate with footwear at work and making a pair of cheap work boots last an entire year. I researched extensively and through trial an error found workbooks with custom inserts that actually do what I need them to do. 

The next most important thing, and you will not like this, is rest. I had a really bad case and unfortunately it meant 36 months of rest. I know that sounds shocking, and it doesn’t seem like yours is that bad. However, I had to find other ways of staying in shape that didn’t involve running. I could still walk OK.

I have been running consistently now for about 4 months with very limited PF pain, although I still feel it.

I waited as long as I did because the pain was unbearable, and I never what to experience that again.

Avoid walking barefoot, and do make sure to complete all of the suggested PT. Stretch a lot. Get a golf ball to roll your foot on.

Doing the above plus giving it time will get it to go away. PF is one of those things that if you continue the same behaviors that led to it, you could be sidelined for years. Don’t let it get that bad.
[j2g74c3] (score 5, diepte 0) I went to my orthopedic doc for plantar fasciitis and he didn't do shit.  Just told me to buy Sole Insoles, which helped alleviate the pain, but didn't treat the issue.  Went to PT on my own for 2 months and she was able to get rid of it by having me work on my calf.
[j2j41ku] (score 5, diepte 1) Not saying this didn't work for you but typical advice is to avoid walking barefoot. Wear supportive shoes both inside and outside the house.
[j2fhsrf] (score 4, diepte 0) I had bad PF for a long time. I did a cortisone shot (would not recommend) and eventually did PRP and shockwave therapy. A doctor can give PRP and shockwave. Both helped me a lot, although quite expensive. It was worth it to me. It was devastating not being able to run. I should also mention that I did quite a bit of physical therapy too. Also expensive. Mostly focused on single leg exercises and stretches. Heel raises. Lots of stretching. A podiatrist will try to sell you custom orthotics. Whatever you do, do not get surgery.
[j2gqm2d] (score 4, diepte 1) Really bad advice. Cortisone shot should only ever be an absolute last resort
[j2gul0r] (score 3, diepte 0) https://youtu.be/72p58Iy6u7M

This is a great video on explaining the causes and how to treat PF.
[j2ilfgk] (score 3, diepte 0) Personal opinion. Running a lot will expose your weakness and it is your chance to fix it. Unless your are grossly mechanically misaligned, some strength training will usually fix it.
Aside from all the usual exercises mentioned above, I would pay attention to the foot strike. If you favor the outside foot strike or forefoot strike, the stabilizing muscles will need a lot of eccentric strength to stabilize, and most people don’t have the necessarily strength, or if they do have the strength, not the most efficient way to do it. This will cause plantar fasciitis. I would focus on foot landing with as much surface area of the bottom of your feet (flat) as possible while walking or running to minimize overworking those muscles. Try it walking and running slow first, you may feel that you are off balance. If it feels weird, strengthen the corresponding upper leg, or hip muscles. Even core strength. They are all connected.
It may sound like a lot, and may take some time, but unless you spend time to understand the true cause, you will be in a never ending cycle of pain.
People will say changing gait will injure you, but you are injured now so consider that. Make the necessary changes slowly. You will probably need a good PT.
[j2jbbd1] (score 3, diepte 0) Strengthen your feet and posterior chain. Find your weakness and eliminate it. For me, my issue was hip weakness.  Once I started hip exercises and worked on mobility/flexibility, I elIminated my issue. Prior to that, I spent 18 months doing all the typical PT work (including all the things you listed) for PF to no avail.   

I also found toe separators to provide relief and I started going barefoot for the first time in my life to strengthen my feet.
[j2fj1ut] (score 2, diepte 1 OP) Yeah,  surgery is for sure out. Not sure I can afford PRP or shockwave therapy…we will see.

I am stretching quite a bit…maybe it will eventually work
[j2fj6d0] (score 2, diepte 2) I bought the Fasciitis Fighter that I found on Amazon. It’s an Australian company. It really helped me strengthen my feet.
[j2gwtzq] (score 2, diepte 1) Straussburg sock relieved it once, Hokas a different time. A friend had good success with dry needling. PT is huge.
[j2gd2tn] (score 2, diepte 1 OP) Thanks…I do some of these but I’ll do the others as well.
[j2ftkjf] (score 2, diepte 0) Injections are very helpful, a course of 3 over 6 weeks to 3 months is all you can have. PRP and shockwave are ok. A night splint is a must, I repeat get a night splint online and stick with it. Don’t walk barefoot, repeat don’t walk barefoot at all. Ice that area as much as possible I repeat ice that area. As a general rule Tendons and ligaments like ice and no touch were as muscles like heat and massage so don’t roll anything on that area or massage it just leave the ice there 20 mins on 20 mins off as much as you can tolerate. Get super feet insoles for the time being put those in your regular shoes. Custom orthotics are better but without low due tapping you need the arch support of some kind. If you don’t agree look at the biomechanics of the plantar fascia and the windlass mechanism. Try to use berkinstock or cork based sandle with arch support around the house, halflinger is a good slipper for that. Remember this is an injury you are walking on so you need to do it all.
[j2glp6q] (score 2, diepte 0) Your doctor may be able to pinpoint a cause which might suggest one therapy over another; that's unlikely though. 

Some insoles are better than others as well. 

Have you tried voodoo? PF is horrid. It may require a blood sacrifice.
[j2h9gaj] (score 2, diepte 0) I had a bad case of PF back in 2005. Didn't tear it so no surgery. What eventually worked for me was to do a lot of foot strengthing exercises and getting rid of any extra insoles/support arches etc. I would tape my foot everyday for the first six months while it healed, and then didn't run for a few months and started back slowly getting back up to a regular 15-20 miles a week. I taped similar to this [https://www.healthline.com/health/plantar-fasciitis-taping#instructions](https://www.healthline.com/health/plantar-fasciitis-taping#instructions)

but only did step3 and then step 1. Haven't had an issue since then but I have kept up with doing some exercise in bare feet or vibraam type shoes. Good luck, it is an annoying thing
[j2i71ys] (score 2, diepte 0) Change footwear regularly throughout your day.  Doesn't matter what.  Just change it up. I read it here and it works.
[j2i9ud1] (score 2, diepte 0) shockwave therapy!

I tried for months doing all the advice on this subreddit attempting to heal mine (which got incredibly bad, > 8mm scar tissue on my right heel). Really regret not going to doctor earlier.
[j2ik4hu] (score 2, diepte 0) my doc gave me a cortisone shot. it worked great for me.
[j2jljwt] (score 2, diepte 0) I had it on/off for 2+ years from summer 2020. It was pretty bad initially. Took 7mo off. Saw podiatrists and a lot of PT. Got back to running in March 2021 and got good again. It took time. Then did Berlin/Chicago 2w apart in autumn 2021 and it came right back. But not as bad. Continued to run but had to withdraw from Boston end of Jan 2022 as it was bad enough. 

Then approached it sensibly. This year I’ve focused on speed and short distance. 5k - 5M. PRed a 5M. Training for Boston again. 

Do not get surgery. If it goes wrong you’re done for. I did shockwave - mixed results. But do see a doc as it could be an Achilles issue. 

My cure was - take it slow and gentle. Thats not to say you cant go fast - I’m running sub-6 min 5k’s and I’m 51 but you have to be prepared to back off a week or two if you feel a twinge. Time and sensible running (2 marathons wasn’t that) will get you through
[j2jqa3r] (score 2, diepte 0) Strassberg socks and oofos sandals (never barefoot) changed the game for me.
[j2wme60] (score 2, diepte 2) Many people are suspicious of them,but as a life long runner and especially in my training phases, my chiropractor has been the number one go to when my body starts acting up. Great for maintenance. 
No drugs, no pain meds, no surgeries  so far, been pretty fortunate.
[j2mzyal] (score 1, diepte 1) I have the same experience. Tried all of the things listed above and nothing improved my PF. It was first when I started doing some serious strength training that things eventually got better. For me, eccentric calf exercise with increasing additional weights was the #1 exercise that really started to yield improvements. It was a bit scary to do at first, since it was painful. But the pain faded (over the course of a few weeks)
[j2gju6v] (score 1, diepte 0) A good PT is crucial.
[j2kqsbv] (score 1, diepte 2) The idea is that it is only for a few minutes a few times a day specifically for therapeutic purposes. Providing support the rest of the time for rest purposes.
[j2iqwag] (score 1, diepte 0) I'd get yourself a Toe Pro and a Mobo board. Strengthen your feet and lower legs. Maybe also look into dry needling--that's my go-to when I've got something going on.
[j2ldem4] (score 1, diepte 0) After a disappointing bout with an orthopedic, PT, and time off running, I turned to a sports chiropractor. She adjusted my feet and ankles, and found a very specific bone in foot out of place. After 2-3 months of dealing with it and literally trying all the classic go tos, that first adjustment literally had me back pain free running. I kept up adjustments for a couple months, and never had the issue return. Just a thought to check your alignment in feet and ankles. Can’t hurt!
[j2lf9at] (score 1, diepte 1 OP) It’s worth a shot…haven’t been to a chiropractor before but I have friends that swear by them.
[jfu2mgy] (score 1, diepte 0) Plantar is the worst. Another vote for shockwave therapy to "jumpstart" the healing process. It seems like one of the main reasons plantar so reluctant to heal (compared to other running injuries) is that location just doesn't get a lot of blood flow (and it's virtually impossible to stay off it even if you rest from running). Shockwave (and to a lesser degree rolling it with a ball, ice, etc) can help stimulate blood flow in the area. It is expensive though.
[j2gpn7z] (score -2, diepte 0) Cortisone shot

=== THREAD reuq2s ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2021-12-12  SCORE: 25  REACTIES: 33
TITEL: Fast race day shoes for those with flat feet?
POST (source_id=post):
Hey all,

I'm a recreational runner that started running organized races again this past fall (I used to run XC in HS nearly 20 years ago, this year I did the following races: 1M, 5Ks, 10Ks, 10M, a half mara, and an 18M qualifying event). I'm currently signed up for one marathon in the spring and, as you may guess from the race lengths above, recently did the 9+1 to qualify for the 2022 NYC marathon in November (whoohoo!). My feet have always been VERY flat and since suffering a plantar fascia injury 5 years ago playing basketball, I've worn custom orthotics in my running shoes and OTC inserts in my day to day shoes. This includes wearing my custom orthotics in my pair of hyperion tempo shoes that I currently wear for speed workouts and races.

I love the energy return and design of carbon plated shoes with more of a foam sole than my hyperion tempos and would love to race the two marathons next year in a shoe of this type. After going to a couple of running stores and talking to sales reps there, it seems that there isn't much information readily available for what people tend to do if they have flat feet/generally wear orthotics AND are seeking an ambitious marathon time where top of the line shoes would typically be in the picture.

I'd been lurking on this sub for a while, so I figured I'd ask you all (and introduce myself while I'm at it). For all my flat footed friends, what kind of shoes do you wear for race day? Do you just bite the bullet and wear neutral shoes with no additional support? Are Nike Vaporflys too narrow given fallen arches? Do you go with a shoe with a roomier profile like the Hyperion Elite 2 (or maybe something else)? Do you wear any inserts (and if so, what kind)?

Sorry to cover so much ground, but I figured I wasn't the first person with these questions. Thanks so much in advance and looking forward to any responses.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hoa10xv] (score 22, diepte 0) Severe overpronator here, always train with custom orthotic insoles. If I don’t, I get injured. Run all my races (5k to marathon) on Vaporflies next% with the standard insoles. For such a short time (yes that’s even true for marathons) your feet will be able to handle some abuse.
[hoadpi3] (score 15, diepte 0) Flat footed here, returned my rc elite 2s and vaporflys, haven't raced in them yet but the asics metaspeed skys are looking really really promising. Think they could be the ones. r/runningshoegeeks could be more helpful though
[hoapurs] (score 6, diepte 1) MSS are amazing. They really come alive when you push them. 

That being said, I chose my VaporFly Next% 2 this morning for a half marathon. The king is the king lol.
[hoal8t3] (score 5, diepte 0) I'm a flat footer. Ran XC in HS, also about 20 yrs ago and got back to running about a year ago.

I have gone the wear neutral shoes with no additional support. I pretty much never plant my heel with my stride and have a mild burn of plantar fasciitis most of the time. I run a lot of flat terrain. My recovery slides have a ton of arch support which is nice when I'm not running. For normal walking, I have to wear my orthotics in running shoes or else will have tons of pain. When my feet are really torn up, I'll throw my orthotics in my Hoka's for running but have gotten some nasty blisters when mixing things up from the norm. I ran Vaporflies for my October marathon, which worked out well.. went 2:48. I honestly think my shoe approach for flat feet is probably pretty dumb, but I've been able to maintain running this past year.. so doesn't seem that dumb after all...
[hoa5dyt] (score 4, diepte 0) Hey! I was in almost the exact same boat you were in. Have flat feet, wear custom orthotics, LOVED the vaporflies but was worried about messing up my feet. A couple thoughts:

-My orthotics were too big to fit them into the Vapoflies. I could get them into the NewBalance and Hoka carbon shoes, but I didn't like the energy return. The custom orthotics also tend to add some weight to the shoe.

-First race I did in vaporflies I wore without orthotics, half marathon. They messed my feet and calves up something mighty, but I did break my 5k pr in the middle of the half, lol. 

-The newest version of the next% wears a little wider than the older one. You might be able to get the orthotics in the newest version, or have custom orthotics made to fit in that shoe.

-In the end, I took one run a week and ran miles in the vaporflies, starting at 2 miles and bumping up 2 miles a week until I got up to 20. My feet and calves were annoyed at the beginning, but this worked for me, and I wore the vaporflies for 2 marathons with no problems at all.  Might be worth trying a really slow acclimation.

-If you try that, it does likely involve springing for 2 pairs, one for acclimation, one for the race, because you'll put more miles than you want on them before race day.
[hoaz46o] (score 4, diepte 0 OP) Thank you everyone! A lot to work with here and I'm happy to confirm that I'm not in this boat alone!
[hobc82c] (score 3, diepte 1) >For such a short time (yes that’s even true for marathons) your feet will be able to handle some abuse.

Seconding this. I ran my first marathon in shoes that were too tight. Feet hurt for a few days but they recovered before my legs!
[hob3c30] (score 3, diepte 2) I only used them once so take it with a grain of salt but i overpronated in those more than i ever have in any shoe, be it my foot or my form or lack of ankle strength i have no idea, but every step it felt like my midfoot was 'falling of' from the foam, genuinely felt like i could twist my ankle with every step. They were gonna be my marathon shoe but it wasn't to be. Stuck with a new pair of my trusty rincons!
[hob4cyr] (score 3, diepte 3) Thank. I can see that happening, especially with how soft the foam is. I just got a pair and haven’t run in them yet but I think I’ll be ok with my upper end of regular width feet.
[hob4nt9] (score 3, diepte 4) I usually like soft shoes, i was 100% convinced they'd be perfect for me but it just wasn't to be. Ah well. Everyone's different, the majority love them so hopefully you will too!
[hob0mjo] (score 3, diepte 1 OP) This is very encouraging to hear! Especially your Oct marathon time (congrats by the way! I'd love to eek below 3:00 for my Oct race--great to hear someone else returning to the sport two decades later can blow past it)

I think one place to start is to try and do some short runs/speed workouts in my existing shoes without orthotics and see how I'd feel
[hoam61n] (score 3, diepte 0) Wife has flat feet.  For years it was Brooks Dyad and Saucony Echelon.  These days she is rolling in Brooks Adrenalines.

None of the three are what I would call fast shoes.  

Thus is the drawback to not being a neutral runner. (I am part of the club also, as I need some stability.  I recently tried the Saucony Endorphin Pro's with the carbon plate, but they were squishy as fuck and collapsed inward on me with every stride.)

Won't someone think of the non-neutral runners?!
[ho9y17f] (score 2, diepte 0) I use my custom running orthotics in both the Speed Elite and Speed Freek. Foot levelers xp3+
[hoarf3j] (score 2, diepte 2) I've only used them a tiny bit but they feel so so good!

Tbh they just didn't fit my feet, little too narrow so i blistered straight away and overpronated a little too much for my liking
[hob04mv] (score 2, diepte 3 OP) Great tip on the metaspeed skys. It's interesting because some people below seem to have had success toughing it out with the vaporflys despite the narrow profile. I'd love to be that courageous, but I think it would mean buying them from a brick and mortar that would allow me to return or exchange them if they weren't the right fitting model
[hps198o] (score 2, diepte 2) True. I will still use mine for half marathon. But what about full? My last full I felt they “broke down” for me after 18 miles.
[hpsq015] (score 2, diepte 3) That’s also a mystery for me. Before the half, the longest I had taken them was 5 miles. I think I plan to run my next full in the Metaspeed Sky, but also could see myself getting a fresh pair of RC Elite V2s (what I used during the Great Chicago Death March of 2021).
[hob0okk] (score 2, diepte 1) Did you return the NBs due to fit also? They're supposed to be pretty roomy by comparison.
[imyvzwh] (score 2, diepte 1) Sorry to hear about your experiences with the Endorphin Pro. The Pro 2 is still my preferred marathoner, though I still broke down the last 4 miles. The Zoom Fly 4 was seconds faster, but I was better trained. Both of those shoes were way more stable than the VaporFly (gets me to the 30k) and Alpha Fly (pulls a hamstring before I can start). Feet are too big for Adidas and Asics.
[hoaug5b] (score 2, diepte 0) I have a flat foot as well.  My sole used to hurt back when I used to have bad form.  I would always heel strike and overstride.  I fixed my stride and strike forefoot and have not had any issues since.  I'm not saying this is the solution, or that forefoot is always better than heelstrike.  This is what worked for me however and may be worth a shot.  More importantly however see if you have any form issues or weaknesses in your body.
[hoavm88] (score 2, diepte 1) Oh yeah I use lowish from shoes.  They feel more comfortable for me.  Currently trainings. Saucony freedom 4.
[hobcbtt] (score 2, diepte 0) I have a pretty flat foot. I love my next% 2s
[hpqlyp6] (score 2, diepte 1 OP) thank you!
[hps1tts] (score 2, diepte 0) After running CIM in VaporFly 2 3:28, no insoles, I’m determined to wear the zoom fly 4 for Napa. I ran my fastest 20 in them with no pain (and a decent mile shortly after). I’m betting the react and wider platform is going to beat the VaporrFly. But I’m also a relative big guy, lean 200+.  Goal is 3:20 if that helps.
[hob3jwv] (score 1, diepte 4) Honestly perhaps if i stuck with them I'd have been okay i have no idea, but at their price (even though i got them cheap) it wasnt a risk i fancied taking in all Honesty
[hoauo5w] (score 1, diepte 0) Overpronator and flat-footed as well. I tried the Vaporflys and Alphaflys several times and they never sat right with my feet (too narrow so the inside edge of the sole felt like it was in the middle of my foot when I took a step). I found the adidas Adios Pro 2s just bearable—not perfect, but I used them for my first marathon and had no major issues. I also think the Adios Pro 2s, of all the super shoes I tried, are the only shoe that’s competitive with the Vaporflys/Alphaflys at the marathon distance.
[hobj3im] (score 1, diepte 0) I’ve put my insoles into the endorphin speeds and they work quite well (I have collapsed arches). I cannot speak for carbon plated tech as my feet are pretty picky and I actually prefer the comfort and safety of regular lightweight trainers to the few seconds I’d shave off from a carbon plated shoe. I’m not paid or trying to win at my hobby. I’d personally rather my feet and body not hate me that way after a race.

TLDR insoles work for the Saucony speed shoe :)
[hocfw8b] (score 1, diepte 1 OP) Thanks for responding! If I may ask, are your insoles rigid or flexible?
[hog6p7b] (score 1, diepte 2) Flexible, they’re arcteryx. I got fitted for them using the scanner technology at my local running store.
[hpf1kzp] (score 1, diepte 0) Asics Meta Speed Sky work well enough for me. I do get some foot pain but its bearable and they have plenty of space inside so I bet your inserts will fit. Following this thread
[hpk84j5] (score 1, diepte 0) I overpronate but can run in neutral shoes with support features. I’ve owned alphafly, Vaporfly, endorphin pro, brooks Hyperion elite 2 - the Hyperion elite 2 is the most stable and found it useable but which the midsole was bouncier.  The alphafly seems to be much more stable than the Vaporfly as I’ve actually ran a marathon (although not comfortably nor confidently) with it but don’t see how I could do the same with the Vaporfly. I feel the endorphin pro is more stable than the endorphin speed (which is really unstable for me to the point where it is unusable) and maybe as stable as the Vaporfly. It goes with without saying that it’s going to be different for everyone. Good luck.
[hwhtwlu] (score 1, diepte 1) Which of those super shoes is your top choice?
[hwiltd3] (score 1, diepte 2) I prefer the Alphafly.
[hwivsla] (score 1, diepte 3) Thanks!
[imywiw1] (score 1, diepte 1) Did I write this? Haha! Ditto, except I never raced a marathon in the Alpha Fly, just half.
[imywbcb] (score 1, diepte 1) Used Endorphin Pro 2 at Napa instead, and did better. Finally used Zoom Fly 4 at Santa Rosa, tougher course but better trained, and did even faster. Still have not hit my 3:20 goal though. Next one tentatively will be in Endorphin Pro 3 with Upstep Orthotics.

=== THREAD 5kop35 ===
SUBREDDIT: r/Disneyland
DATUM: 2016-12-28  SCORE: 52  REACTIES: 33
TITEL: Who else Finds Mickey's Fun Wheel Terrifying?
POST (source_id=post):
I've ridden on many of the most demanding rides in places like Magic Mountain. But riding on Mickey's Fun Wheel on the swinging gondolas was easily the most unnerving experience I've ever had on a ride. And what's amazing about it is that this is a ride with no age or height restrictions and no need for any restraints!

Here is what it felt like:

It feels rather boring and mild when the gondolas don't move much. Then it is just a run-of-the-mill Ferris Wheel ride. But once you crest the top and the gondolas start moving, it feels like the gondola is about to snap off from the Ferris Wheel and the whole vehicle is about to be thrown into the ground from 150 feet in the air. As you are swinging back and forth, it just FEELS like the gondola is barely being held in place. Mentally I know that it is safe and the gondolas aren't going to be flung from the Ferris Wheel but it definitely FEELS like it is about to any moment!

Anyone else feel this way?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dbptukx] (score 39, diepte 0) There's a reason they call it "Mickey's Death Wheel".
[dbpjj1u] (score 16, diepte 0) You're not alone. It's definitely one of the more surreal experiences between both parks. Moving Ferris Wheel gondolas isn't something, to my knowledge, that people see often.
[dbpjptp] (score 14, diepte 0) I'm fine on the non swinging gondolas. But damned if I'll ride in the swinging ones again.
[dbplf1a] (score 11, diepte 0) I'm already scared of regular ferris wheels, but I was forced onto a swinging one last time I went. I was TERRIFIED.
[dbpyo4b] (score 10, diepte 0) Everyone.

But you know what's fun? Ride one of the stationary gondolas and then laugh at the people in the swinging ones who didn't know what they were getting into.
[dbpqli0] (score 9, diepte 0) I love it because it feels unsafe.  In so many modern rides, you are strapped in so tightly you can't move.
[dbpuiu1] (score 9, diepte 0) While I feel the cage is attached securely, I don't like the feeling that I'm being tossed around inside the cage...
[dbqc2ye] (score 8, diepte 0) My boyfriend and I no longer ride this ride because they always pair us up with two other people, making it silence and awkward, being stuck in a small cage with randoms for a good amount of time.

That's the scary part.
[dbpltct] (score 6, diepte 0) When I first went on it, I was shocked at how scary it was.  You're up high, you're claustrophobic, and if it did fall, it'd fall into the lagoon and you'd drown.  But over time, I've gotten acclimated to it.  But every time one of my friends rides it for the first time, they get freaked out so it's a nearly universal experience.
[dbqczcx] (score 6, diepte 1) My family has always called it "Mickey's Terror Wheel"
[dbpw5ri] (score 6, diepte 0) i shared a swinging gondola once with a young couple and the girl (maybe about 16 years old) was absolutely terrified. like death-grip on her bf's arm, shutting her eyes as tightly as possible, saying "no no no no no" each and every time the car would sway.
I thought i was gonna go deaf when she let out an ear-piercing scream the first time the gondola slid down the long side of the loop. 
when it was over she was so mad at he bf I couldn't help but laugh. "You told me it doesn't move that much! You said it just rocks back and forth a little bit!"  
i felt ok because the bf was laughing too.
[dbpzjhq] (score 6, diepte 0) Brought my kids to tears last year, and they like California Screaming fine 😕
[dbpzszw] (score 6, diepte 0) I can ride any roller coaster and feel nothing but thrill, but I have to hold onto the sides of Mickey's Fun Wheel. 

My wife and I went in there with some random tourist from Japan. I was clinging for dear life while the tourist was calmly checking the ride off his map and planning what to hit next.
[dbpuu1m] (score 5, diepte 0) Well, it's not known as Mickey's Fun Wheel of Death for nothing! Haha!
[dbq3y9h] (score 4, diepte 0) I was once stuck on there with two real estate agents and a mortgage banker, I have never gotten on that ride since.  I believe Mickey is the only one every smiling on that ride.
[dbpzjyw] (score 3, diepte 0) Yeah...there's a video of me having a less than fun time on one of the swinging gondolas. My daughter thinks it's absolutely hilarious =[
[dbrscmh] (score 2, diepte 2) We call it "Mickeys not-so-fun Wheel" but yours is short, sweet and to the point. It makes me nauseous just thinking about being on those swinging death traps..
[dbsga70] (score 2, diepte 1) That's what I call the wrong kind of "swinging" gondola.

Annnyway, they have to pair you up with other folks so the gondola isn't out of balance.
[dbqp5vh] (score 2, diepte 0) My friend and I finally braved the swinging gondolas on the last trip. I will say I really regret doing it because now I question the safety of every ride. I know that it MUST be safe, or it wouldn't be there, but it did NOT feel that way. I should also add we are two tiny 5"0 less than 100 lb girls and they put two... larger people across from us. It felt like we were going to fall into the other two or vice versa and it felt like it was swinging a LOT instead of the small amount it appears to from outside the ride. From inside it felt like we were swinging pretty parallel to the ground. I won't go on either of the swings now. I almost cried while riding it and I will go on basically any ride and not be too concerned.
[dbrigdt] (score 2, diepte 0) I like calling it "Mickey's Wheel of Regret".
[dbqcn13] (score 1, diepte 0) I remember it being terrifying a few years back. Rode it last Spring and was full-on boring.  I think they dialed back the swing-ee-ness of the thing dramatically when they refurbished it.
[dbqk50j] (score 1, diepte 0) I love the gondolas! They feel so unsafe and I love it.
[dbqxb1f] (score 1, diepte 0) It's horrifying but AMAZING. I love it. I've never ridden it in a stationary gondola. I love the fear, man. I love it. It's so scary!
[dbr8g0q] (score 1, diepte 0) It is based on the [Wonder Wheel](http://campoutkid.com/wp-content/uploads/2012/07/The-Wonder-Wheel-at-Coney-Island-Luna-Park.jpg) at Coney Island, swinging gondolas and all, which has existed with its original wooden/steel gondolas and **zero** accidents for over 90 years. Though I will say the Wonder Wheel is still the smoothest rotating ferris wheel I have ever ridden, it feels like its standing still...until the gondolas slide.

There are stories that the Wonder Wheel, not the Statue of Liberty, was the first landmark ships saw when arriving in NYC harbor/Ellis Island.
[dbw3xno] (score 1, diepte 1) That's why I have never ridden Mickey's Fun Wheel, because the Wonder Wheel scared the bejeezus out of me!
[dbrc54r] (score 1, diepte 0) The fixed seats are fine, the rocking seats are...problematic for me.

I don't have a fear of heights, but I have a stupid phobia of elevators.  For some reason the rocking seats trigger the elevator panic.
[dbrs7ar] (score 1, diepte 0) My wife and I both enjoy the swinging gondolas, but I agree that the experience is more intense than anyone would reasonably expect it to be. It's certainly a very inconsistent ride. It's tame 90% of the time, until you stop in that *one* spot where the gondola goes bonkers.
[dbs8nrr] (score 1, diepte 0) My son (9) wanted to go on it. I said I'd ride with him, but only on the fixed gondolas. When it came time to choose, he hounded me into the swinging ones. I thought I was going to be sick.
[dbsg9eg] (score 1, diepte 0) 3 years ago, my sister and I got on a swinging gondola with a mother and her 12-year-old son. After we got to the top, the swinging got a little more intense and the boy couldn't hack it. Once we got towards the bottom, they tapped out, so the cast members stopped our car and let them out, then let us continue on our ride without them.

What they DIDN'T think of is that my sister and I were still sitting on the same side of the gondola without anybody on the other side to counterbalance. About a fifth the way back up, the gondola pitched WILDLY, like 75-degrees up wildly. My sister shrieked like I've never heard her before, she's usually a tough gal too, prides herself on that. I'm laughing my ass off because I have total faith in Imagineers to design a safe ride no matter how it seems, and figure if I am having fun I can't be scared in that way that causes horrified shrieking. She quickly composes herself and puts herself to the other seat instead which starts to balance the car's swinging, but by then the CMs have caught wind of the situation and reverse us, ending the ride for everybody without our second pass around.

Since then, I haven't convinced one sucker, I mean "friend", to ride that thing with me. Who knew a silly ol' ferris wheel could cause such concern in so many grown folks?
[dbtqvd4] (score 1, diepte 0 OP) One thing that makes the ride terrifying is knowledge of your outside environment. Falling and swinging on a gondola 150 feet in the air is a big part of the fear factor. I bet if you rode in a totally enclosed gondola, the fear factor would reduce considerably.

It is the opposite of Space Mountain. There the ride is intensified due to darkness. SM outside and in the light would be much tamer.
[dbtt3f6] (score 1, diepte 0) I'm absolutely terrified of this ride. I've been on it one time and I was at Grad night. I got into a "non moving" gondola, I was in it with 5 people, and they didn't let me sit in the middle. I promise you I will never ride the "fun" wheel again.
[dbuld57] (score 1, diepte 0) I had a panic attack on the regular ones...can't imagine the swinging ones..
[dbpnj4a] (score -2, diepte 0) Just ride it enough times and you'll get over it. Now I like to shake the gondola and freak people out. Trust in Disney I M A G I N E E R I N G.

=== THREAD 7rbrm2 ===
SUBREDDIT: r/xxfitness
DATUM: 2018-01-18  SCORE: 18  REACTIES: 33
TITEL: I need new running shoes but I don't know where to start!
POST (source_id=post):
I started C25k last week (I am on week 2) and because of my location/work schedule, it is all done on a treadmill. Last night was the best run I have had yet! But this morning I woke up with interior ankle/heel pain. Like right under the inner ankle bone? It is painful when I rotate my foot inward or point my toes or pull my foot up (like if I was to rest it on my knee).

I am thinking I need new shoes - I am wearing some basic Asics that I bought a few years ago. Does anyone have recommendations for shoes that will be helpful running on a treadmill for long periods of time? I have historically had weak ankles anyway so maybe something that will support them?

If this isn't the right place to ask, please point me in the right direction!

ETA: I searched and there isn't a running store near me (I take the bus and there is nothing within achievable time). Any online recommendations or brands/styles are appreciated! Just tell me your favorite shoe to run in!

ETA#2: Should I wear a brace if this gets worse or doesn't go away? I'm planning to take a few days off while I stretch my ankle.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dsvwj5s] (score 29, diepte 4) Ehhh I wouldn't do this for your first pair because it is a dick move if they work of commission.  When I got new shoes, the gentleman at the running store spent an hour with me analyzing my gait and having me try on several shoes before the Cinderella moment. It would have been super rude to be like COOL THANKS and go order them on Amazon.  Obviously you are in no way obligated to buy anything you don't want, but is kind of rude, for your first pair at least.  After I wore through them, I got several more pairs on sale online. 

And regards to the model thing? I have not found that to be true at all(I know I sound so argumentative, I am sorry!)  They do generally change more than the colorways.  Sometimes they are lighter, or stiffer, and it can(and usually does for me, anyway).  Make a difference. I had to change brands entirely because of the changes Nike made to my former favs :(
[dsvod0n] (score 26, diepte 0) The best thing you can do is go to your local running store and get assessed for shoes. The good ones will have you run and watch how your feet hit the ground. The good ones near me have treadmills in the store and a camera that films you from calf down so they can slow motion watch how your foot lands on each step. Then they can recommend shoes that will work for you based on the type of foot strike you have. These shoes may be a bit pricier (tend to be in the $70-100) range, but will be much better for you in the long run. 

Also, happy cake day.
[dsvzne8] (score 16, diepte 5) >Ehhh I wouldn't do this for your first pair because it is a dick move if they work of commission. When I got new shoes, the gentleman at the running store spent an hour with me analyzing my gait and having me try on several shoes before the Cinderella moment. It would have been super rude to be like COOL THANKS and go order them on Amazon.

Yep! And if people don't support them they won't stay in business.
[dsvyc4g] (score 14, diepte 5) ^^ Exactly this. Please don't screw over your local store.

Also, most running stores have quite lenient return policies if a shoe they recommend doesn't work for you. You won't get that online.
[dsw9qqs] (score 12, diepte 0) Please don't take any specific brand and model recommendations from people! This can seriously backfire, because your body and gait are unique to you. I strongly advise you to go to a local running shop — not a big box store — and have your gait analyzed (it doesn't matter whether they do this by eyeball or video). I usually advise not to get your gait analyzed on a treadmill because many people change their gates on treads, but since you're primarily running on a treadmill, go for it.

When your gait is analyzed and you find a shoe, please purchase it at that store and not on a discount site. Consider returning to that store and buying their older models, as well. Local running shops have sales, too, and many have casual runs to join for free! Plus, if you have a problem, smaller stores generally provide exceptional customer service in taking the shoe back and re-fitting you.

A look at your body from the feet on up and gait analysis will determine roughly what structure of shoe is going to work for you, and then you can try several different brands of that type to see what feels good. You also should take into account proper sizing at the store's advice, because most people buy their running shoes too small. It might feel weird to have extra space.

Running on a tread doesn't really require specific shoes. Cheap to mid-line treads are always going to be less comfortable than running on asphalt or trail. I would advise no minimalist shoes, because you'll want the cushion; on the other hand, a chunky heel can feel like it gets in the way.

source: worked in big box shoe dept, local running store, coached 5k training programs for new runners, worked in a boutique HIIT gym that received national attention for tread classes
[dsw9wrb] (score 7, diepte 1) Just noting that an experienced gait analyst won't need a video, and that a ton of people change their gaits from street to treadmill. It's kind of gimicky to draw in customers, to be honest.
[dsvxdde] (score 4, diepte 5 OP) Hey thanks! I haven't really run since high school so I am taking all suggestions and opinions.
[dsvurz2] (score 4, diepte 0) The first comment is best but if you’re looking for specific recommendations, I’m a huge fan of the Brooks Ghost range and Adidas supernova. However it is entirely what is a good fit for you and feels nice on your feet. My SO hates all Brooks shoes. Saucony and Asics are also both decent brands to look at. I’m personally not a fan of Nike’s as I feel they favour fashion over function, but then I have runner friends who swear by their flyknits.
[dsvv09b] (score 4, diepte 1) Brooks run very narrow. It's why I've been recommended them, on my first pair, and boy do I notice a difference. So much more comfortable.
[dswazba] (score 4, diepte 0) Like others have said, it depends entirely on your feet and what's comfortable for you. You can figure out a little about your gait by looking at the shoes you've had for a while -- if the soles wear on the outside vs inside, for example. Zappos has free shipping (I think) and free returns, so that might be a good way to try several at once. I have heard that Sketchers are a well-liked lower-cost option but have never tried them. I've used Asics, New Balance, and Brooks, and the Brooks were my favorite. But again, it's a very subjective thing.
[dsvouw6] (score 3, diepte 1 OP) > Also, happy cake day.

Oh I didn't even notice. Thanks! I will look up local shops. I don't even know what is around me.
[dswa04x] (score 3, diepte 2) That's really odd because Brooks are generally a wider brand. Asics and especially Mizuno are generally narrower.
[dsw4el8] (score 3, diepte 0) Per your edit, is there a way for you to take a video of yourself running on a treadmill?  This would allow you to go a DIY route for figuring out what would be best for your form and feet.  You'd want to get video from the side AND from the front or back at ground level.  This will let you see if you over- or under-pronate, heel-strike, or have poor alignment. 

You'll also need to get photo comparisons for your feet to see how high of an arch you have, and measure them for exact size and width (keeping in mind your size might be bigger when you have your weight on your feet).  

Because you mentioned you have weak ankles, I'm going to drop a mention for my shoes: the [Brooks GTS Adrenaline](http://www.brooksrunning.com/en_us/brooks-adrenaline-gts-17-running-shoes/adrenaline-gts-17.html?kclickid=92cf8197-aec7-4e9a-9b5a-eba818e05612&gclid=CjwKCAiAqIHTBRAVEiwA6TgJw6P646_Nnoqho7JqHBgpTFm4nUicoJ309FyIVV1kmRFxkW02uf_KVBoCoNwQAvD_BwE&c).  They are extremely high-stability (notice that very thick sole along the inner edges), and meant for high-impact (vital, since I run on pavement).  

If you find a pair that's not *quite* right, you can always find inserts that are more tailored to your foot shape.  And if you find yourself getting blisters or minor annoyances, there are different lacing patterns you can look up.

My recommendation would be to find a sporting goods store or online store that has some kind of quality or hassle-free return guarantee.  Maybe that way you can buy multiple pairs and return any that don't work.  Remember: the perfect shoes should feel great from mile one.  They don't need breaking in, and there shouldn't be any pain or discomfort.  

Keep track of your mileage, too; shoes should be replaced every 300-500 miles (depending on the brand).
[dsw59p7] (score 3, diepte 0) Congrats on the progress! 

Since you mentioned that getting to a running store is a challenge, I'd recommend using the [shoe finder ](http://www.brooksrunning.com/en_us/ShoeFinder) tool on the Brooks website. 

It's not perfect, but it'll give you a good starting point. If you don't necessarily want to buy brooks, you can take the results and search for a similar shoe type across other brands. (Neutral, guidance, minimal, etc.) 

I also recommend buying from a place that will let you return worn shoes even after you've had a chance to try them out (indoors/outdoors) - at least until you find "your shoe" and are confident in your choice.

In addition, I would consider buying some running-specific insoles (I don't mean the drugstore kind) if you have high arches or flat feet. I love had great success with the Superfeet brand, but I'm sure there are others that are available. 

Don't forget to track how many miles you wear your shoes so you know when to replace them! (There's a bunch of apps/sites to do this)
[dsw5b9m] (score 3, diepte 0) Not sure if you are male or female but I tend to get pain in my feet/ankles if I don't have enough interior ankle support and these shoes have rectified that problem for me https://smile.amazon.com/Brooks-Ravenna-Fuchsia-Anthracite-Cockatoo/dp/B017O1GRPE/ref=sr_1_3?ie=UTF8&qid=1516317031&sr=8-3&keywords=ravenna+7
[dswj5x5] (score 3, diepte 0) I'm actually currently compiling a list of running shoes and I've narrowed it to these based on support (I prefer a neutral shoe), heel to toe offset (not sure if I want a 4mm, 8mm or 10mm), weight of shoe (prefer lighter shoe), Ease of purchase online and popularity:   
      
Saucony Kinvara 8, Neutral 4mm 196g      
Saucony Breakthru 3, Neutral 8 mm 213g     
Nike Elite 9, Neutral 8mm 190g    
Nike Winflo 4, Neutral 10mm 210g     
Adidas Adizero Adios Boost 3.0, Neutral 10mm 203g    
Adidas Adizero Tempo 9, Stability, 10mm 215g    
Adidas Adizero boston boost 6, Neutral 10mm 213g    
        
I did most my research on [runrepeat](http://www.runrepeat.com), [runningwarehouse](http://www.runningwarehouse.com), [runningshoesguru](http://www.runningshoesguru.com), and [solereview](http://www.solereview.com).    
      
Also re: your ankle problem.   
Sounds very similar to when I had [perioneal tendinitis] (http://www.moveforwardpt.com/SymptomsConditionsDetail.aspx?cid=d57d9776-a6a8-4d20-a3bb-3ea55ab5928e). Its worth going to the podiatrist and getting it checked out. I had to lay off my ankle for ages before it got better.
[dsvv8ze] (score 2, diepte 2) Yeah that’s what my SO says. I find them super wide compared to the supernovas! It’s why a proper fit is important in the early days.
[dswex4v] (score 2, diepte 3) It could be based on region what width the sell as standard. Brooks being narrow came from my podiatrist.
[dswhtmf] (score 2, diepte 4) I've never heard that. Curious — brands sell narrow 2A for women and B for men; standard B for women and D for men; wide D for women and E/2E/4E for men. Do your stores stock more 2As?
[dswjdc9] (score 2, diepte 5) I have no idea. I've never been given the choice of width of shoe.

I can't find my Brooks box, but on the Nike and Asics boxes I still have there is no indication of width of shoe. Just shoes size.

Having basically no options, for anything, is pretty normal in Australia though.
[dsvv1s3] (score 2, diepte 1 OP) Thank you! I'll check those out.
[dsw59uq] (score 2, diepte 1 OP) Thanks so much for the detailed response, I really appreciate it. I can definitely record my running/walking stride to get a good look.
[dswrup4] (score 2, diepte 1) I agree with this comment! Getting fitted is the way to go; it's worth it to go the extra mile (what a pun).

When I got fitted at Fleet Feet for my first pair of shoes, the sales associate was able to analyze how I ran and picked shoes accordingly. I had many recommended choices from the associate, tried them out, and picked the ones that felt comfortable for me. I've ran 5ks and regular 6-mile runs in them. When I was wearing random New Balances that I bought in college, I experienced so much knee and calf pain, it was ridiculous. Properly fitting running shoes are pricey (mine were around $130), but I don't regret my purchase one bit.
[dsxbegb] (score 2, diepte 0) For running shoe recommendations, i'd check out runrepeat.com
they have ratings from professionals as well as everyday runners based on a variety of factors. they also have a list shoes that are on sale so you can snag a pair from amazon or runningwarehouse.com (both of which i use to buy my shoes! they usually offer free returns). 
so buy a few pairs, try them out, and return or keep as needed :)
i've bought and returned soo many pairs over the past couple years even if these shoes had great reviews. it really just depends on how it feels for you.
good luck!
[dsxgw4z] (score 2, diepte 0) Runner of 20+ years here.

Saw your edits that you don't have any running specialty stores around you.  Since you have your old shoes, you can still get a rough idea of what kind you need to wear from analyzing the wear pattern on the bottom.  Here are several guides

* [Link 1](https://www.runnersworld.com/running-shoes/whats-your-wear-pattern)
* [Link 2](https://runnersconnect.net/read-wear-pattern-running-shoes/)

Shoes fall into 4 basic categories:

* Lightweight/minimalist: for runners with good motion patterns and a neutral footstrike
* Cushioned - better for supinators (foot rolls to the outside) and heel strikers.  Also fine for neutral footstrike
* Stability - Better for moderate pronators
* Motion Control - better for aggressive pronators.  Some will argue for heavier runners as well

At the very least, you should be able to tell if you need a shoe with some motion control properties.  Look for a section with darker or marbled rubber on the interior [like this](http://thebestrunningshoes.info/wp-content/uploads/2015/09/running-shoe-anatomy3.jpg)) if that's the case.  A light stability shoe is generally a good starting point if you're not sure.

Shoe brand is a person to person decision, as they all fit differently.  I prefer sticking to a running specialty brand like Asics, Mizuno, Brooks, Saucony, or New Balance.  Hokas also have somewhat of a cult following in the community.

Nike makes some good stuff in the lightweight category and if you ask me they have the best racing shoes for serious athletes.  At the same time, I think their main line leaves a bit to be desired.  I've never been happy in anything from Adidas, and don't think I've ever seen someone in Reeboks in all my years on the trails or road.
[dsvv21p] (score 1, diepte 3 OP) That's really smart. Thanks!
[dsxod53] (score 1, diepte 3) i will buy the previous model when i have a shoe that works but when just starting out you dont know how something will feel in 20 or 30 miles. one of the best perks at my store is they will take shoes back regardless of use until you find the right one.
[dsxctpm] (score 1, diepte 1) Long run.... pun intended? Ha
[dsvzqsf] (score 1, diepte 2) I think they have widened up a bit. I just picked up a pair (my feet are wide) and they feel amazing.
[dt5njcm] (score 1, diepte 3) I've found Brooks to be quite narrow, actually! I was initially recommended the Brooks Ghost because my feet are very narrow, but found that the toe box was way too small. Switched to the Asics and haven't had a problem since.
[dsw63ul] (score 1, diepte 1 OP) Thank you! This is very helpful!
[dswfc4w] (score 1, diepte 1) Yes. What works for someone who rolls their feet outwards would be terrible for someone who could use neutral shoes.

Someone recommended Brooks Adrenaline and someone recommended Ravenna. I love Brooks, I run in Ravennas, but Adrenaline are for severe overpronation (rolling your feet in, low or collapsing arches) and Ravennas are also for pretty severe overpronators but have a cushier heel area. Neither of these shoes would be good if you roll your feet out when you run.

Plus there are countless other brands (no there isn't one best brand and brands with low-end street shoes like Nike ALSO have high end running shoes.) Different brands run wide/narrow/big/large toe box/etc. so I personally would not rule out any brand before you go just because Saucony run small or some other silly reason.

You're about to spend probably $80-120 on running shoes, spend the extra $20 to take a cab to a running shoe store so that your money isn't wasted on shoes that cause damage to your legs.

Not only can you experience shin splints from shitty shoes, you can also develop plantar fasciitis or IT band problems. None of those things are fun.

Also, the person I am responding to knows their stuff. I am an entire size larger in running shoes than I am in any other shoes. I was wearing shoes just half a size larger but then I lost a toenail and switched up (waaaay more comfortable now!). **Visit an expert!**
[dszlf9x] (score 1, diepte 0) Lots of good  advice already about getting fitted for shoes, but one thing that I also helped me when I started running (which I read online somewhere) with ankle strength was to stand on one foot while brushing your teeth. Alternate foot each day. It sounds silly and not like much, but between that and getting proper shoes it really helped with he ankle pain.
[dsvusuy] (score -7, diepte 2) Here’s a tip to save you money. Once you find the shoe they recommend, that you like, just remember the brand/model and size. Go online and order the previous years shoe. For most running shoes all that really changes is the coloring. Should save you $30-$40 unless the shoe you choose is a brand new model.

