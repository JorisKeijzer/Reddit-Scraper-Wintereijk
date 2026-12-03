# Label-batch batch_0206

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
Schrijf het resultaat naar `batch_0206.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: f6e1ay, 1ps7fef, y5umpn, d0hgrr, d2ea3c, 14zt6pq).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD f6e1ay ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2020-02-19  SCORE: 32  REACTIES: 15
TITEL: My favorite pain relieving tools
POST (source_id=post):
I think a lot of us gradually collect braces for every limb and potential pain relievers of all kinds in our search for relief. I'm starting to become happy with my own collection of about 3 years and thought I would share my favorite amazon and walgreens purchases. They're specific to me so it'd be great to see other spoonies favorite tools too, I got a good number of mine off comments from this subreddit already and it could help someone else!


**Nerve Pain**

Fingers - [Spiky sensory finger rings.](https://smile.amazon.com/gp/product/B06XKD9WCK/ref=ppx_yo_dt_b_asin_title_o08_s00?ie=UTF8&psc=1). They aren't actually that spiky, but apply nice pressure you can roll up and down swollen or stinging fingers. 

Hands - [Copper fit compression gloves.](https://smile.amazon.com/gp/product/B07K1KJ5LF?pf_rd_p=ab873d20-a0ca-439b-ac45-cd78f07a84d8&pf_rd_r=3SN09E4W1N6X94N1TAYW) They had the right level of compression for my hands and fingers without killing circulation in my fingertips.


**Wrist pain**

This is the one I spent the longest searching for... I ended up with a pretty weird set of braces over several years for specific circumstances. Mine was misdiagnosed as carpal tunnel first and so I searched for those types of braces.

Sleeping - My doctors recommended sleeping in a particularly strong, bulky brace kind of [like this](https://smile.amazon.com/BraceUP-Support-Lightweight-Splint-Cushioned/dp/B06XKTYT1S/ref=sr_1_12?dchild=1), but mine was given to me by the doctors office and also covered and braced my thumb. Its too bulky and uncomfortable to be used if you're trying to do anything.

Driving - [Wellgate women's brace.](https://smile.amazon.com/Wellgate-Women-PerfectFit-Wrist-Support/dp/B000GHJVXO/ref=sr_1_32) This brace wasn't the most supportive and could get uncomfortable with long wear, but it left my fingers free so it was the easiest to drive in. It was pretty subtle to wear under my sleeves to work as well. I got it from Walmart, the amazon price right now has one side like twice the price of the other, no idea what's up with that haha. Sorry this one might be gender specific.

General use - [Mueller wrist stabilizer.](https://smile.amazon.com/Mueller-Stabilizer-Medium-1-Count-Package/dp/B00267SFN4/ref=sr_1_16?) Also originally from Walmart but I think this is the same thing. I found this one the most supportive and comfortable, though it was fairly restrictive on what I could do wearing it. This was my favorite and most used one during that period or carpal tunnel like wrist pain.

Thumb pain - [Wrist and thumb compression glove.](https://smile.amazon.com/gp/product/B00DQR61VG/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1) Lately I haven't needed the full support of a brace, and have preferred the compression glove feel. This one is good for pain at the base of the thumb for me and lightly compresses my wrists too.

Okay, that was a lot of braces.

**Knee pain**

This one is newer to me. So far I like-
[Knee Compression sleeve.](https://smile.amazon.com/gp/product/B07QKTRS59/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1) Light compression without restricting my movement much. Lets me walk with much less knee pain.

And another one, which I found at Walgreens but [looked like this.](https://smile.amazon.com/Futuro-Stabilizing-Symptoms-Arthritis-Moderate/dp/B0057D7ZOE/ref=sr_1_4) The knee opening is nice and there is more rigid support with the bars on the sides, but I think the other will be more comfortable for mild pain.

**Back/Shoulder/Neck**

Neck pain - [Neck and shoulder heating pad.](https://smile.amazon.com/Pure-Enrichment-PureRelief-Shoulder-Charcoal/dp/B01KVYJJBK/ref=sr_1_8) This never reduced the cramps or headaches as much as I hoped, but feels nice.

Muscle knots/spasms - [Theracane.](https://smile.amazon.com/Thera-Cane-No-Model-Massager/dp/B00NH0XG7E/ref=sr_1_5) You place the rounded end of the hook into the muscle knot, then lever the other end away to apply really intense pressure without hurting your own hands in the process. Use with caution, while it can relax a knot it can also leave lasting bruised sort of pain for me.

**Other**

TENS Unit - [Ultima 5 TENS Unit.](https://www.newegg.com/p/0DJ-04S0-00007?item=9SIA8PD32D9935&nm_mc=knc-googleadwords&cm_mmc=knc-googleadwords-_-hw) I have no idea why Newegg is the only place I could find this particular unit that a relative first let me try. The one I tried from amazon had a stingy pain feeling, this one was much better. 

Self help book - [Managing Pain Before it Manages You.](https://smile.amazon.com/Managing-Pain-Before-Manages-Fourth/dp/1462522777/ref=sr_1_2) Going to therapy is both really helpful and really scary for a lot of us. This book has been a nice way of approaching the information and learning some exercises, but at my own pace and with privacy.

But if I could only have one thing out of all of this, it would probably be my big soft heating blanket!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fi44gle] (score 6, diepte 0) Thank you for sharing that🙏🏼
[fi47x9u] (score 3, diepte 0) I use the exact night brace you linked, and have been using a brace when I sleep for about 4 years now - kind of nice to see I’m not the only one. 
As for wrist braces, I don’t wear them all the time, but my “flare” braces are similar to yours.  I have a shorter pair that I keep in my bag for sudden pains which are less restrictive and a bit more comfortable for doing things (https://www.amazon.com/dp/B003BEECT2/ref=cm_sw_r_sms_c_api_i_NLxtEbGRPD5WN). 
Also, if you have carpal tunnel like issues and also type a lot - I swear by ergonomic keyboards. It makes a world of a difference.
[fi4gd6q] (score 3, diepte 0) I’m laughing because I think I have all the same wrist braces that you do... I also have a small black one (Velcro) that just wraps around the wrist (a bit wider than a sweat band) that I use when my pain is very minor. 

Tell me about the Tens unit... what is it supposed to do, and does it actually work?
[fi4wiro] (score 3, diepte 0) Definitely getting the shoulder and neck heating pad. Thanks so much for this!
[fi57w6p] (score 3, diepte 0) I think it’s interesting how a lot of the compression and heat items bring relief.  I wonder if that has been included in any studies on Fibro...I know Fibro isn’t inflammation but i know I can feel different pressure when I use these items for use.
[fi5n4qr] (score 3, diepte 1 OP) Yeah, it's super weird! Sometimes I feel like if I could have an even compression on my whole body it'd feel amazing. I wonder if it helps some through the same concept that the tens unit works? Like the gentle pressure on your nerves causing them to not carry as many pain signals or something.
[fi4o0ra] (score 2, diepte 1 OP) Oh my god, I have one too and use it occasionally but much less.

The tens unit basically gives you a light shock that feels tingly but shouldn't be painful and can make your muscles twitch, continually or in pulses. By giving your nerves that light stimulation it can overload them/cover up pain signals. I find that it works best on a muscle cramp or spot of tendonitis. I've used it on my shoulders and wrists before, but don't think it'd work well for nerve pain in my fingers and toes. I don't think it helps the general ache a lot of us feel much either. I mainly break it out in headache emergencies since mine come from neck or shoulder spasms a lot of the time.
[fi4ojxi] (score 2, diepte 2) Interesting! Do you think it might work for trigeminal neuralgia?
[fi4prbc] (score 2, diepte 3 OP) I didn't know what that is but after a quick Google search I do see a NCBI study that found TENS safe and effective for it. What I'm not sure about is where they put the pads exactly, it just says over the affected nerve. 

The tens unit has electrode pads that work in pairs. You place them on either side of the area that's hurting so the current runs from one to the other over it. The pads can vary in size so you might need smaller ones to place them correctly to cover an area on your face. They won't work through hair. But all that said if you could get the pads in a good place it might help!
[fi4r2an] (score 2, diepte 4) I currently only have a one or two attacks a month... but if it ever goes back to being daily or hourly, I’d happily shave my head to get relief. Interesting... when I stopped working (which involved a lot of talking) my attacks lessened. They only get more frequent if I’ve had to talk a lot (Christmas with the family, three days of chatter, for example). Surgeon said that if talking less makes it better, then I should just talk less (because the surgery is rough, and isn’t usually a permanent solution).
[fi612t4] (score 2, diepte 1) TENS can be used a few different ways, including to build strength by some PTs. It doesn't do anything to fix pain, but it does  distract and remove the pain signals while on, at least for me. That said, it also makes muscles contract and makes it impossible for me to do anything with my arms. So if I'm having a bad pain day, it can enable me to at least read on an e-reader or watch a show, but I can't use it as a way to help myself work or drive.
[fi5gmho] (score 2, diepte 0) Thanks for the info!
[fi5ywr5] (score 2, diepte 0) I’ve been looking for those rings forever!!
[fi61zzy] (score 2, diepte 0) I think I've used every sort of wrist brace out there. But I really like this one I found recently. I like it because it is super soft on the inside (and has a nice palm support) fits either hand and the main support is on *top*! So it doesn't "cut into" my hand. The caveat is that it is primarily for sleeping.  
[https://www.amazon.com/Brownmed-Smart-Glove-Universal-Pound/dp/B000RDNLAQ/ref=sr\_1\_1?keywords=IMAK+Smart+Glove+PM&qid=1582176327&sr=8-1](https://www.amazon.com/Brownmed-Smart-Glove-Universal-Pound/dp/B000RDNLAQ/ref=sr_1_1?keywords=IMAK+Smart+Glove+PM&qid=1582176327&sr=8-1)
[fi9b6xw] (score 1, diepte 0) This is amazing! Thank you so so much for sharing this! This list is so funny. I honestly thought I was the only one with wandering pains that travel all over my body. The other day it was my hand. Today was my knee. Sometimes I wear multiple braces lol.

=== THREAD 1ps7fef ===
SUBREDDIT: r/Peripheralneuropathy
DATUM: 2025-12-21  SCORE: 0  REACTIES: 0
TITEL: Can denture cause peripheral neurpathy?
POST (source_id=post):
Yes, fixative denture can cause peripheral neurpathy.

These denture contain zinc which can lead to copper deficiency. This lead to disruption of essential enzymatic process that are required to maintain normal functioning of nervous system.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):

=== THREAD y5umpn ===
SUBREDDIT: r/RunningShoeGeeks
DATUM: 2022-10-16  SCORE: 36  REACTIES: 66
TITEL: Did the use of a “super shoe” result in a personal best time?
POST (source_id=post):
I was listening to a podcast today which suggested that these super shoes (with carbon fibre insoles) have made an enormous difference in peoples attaining personal best times.

I’ve yet to spend that kind of money on a pair of running shoes but I’m considering one. Those who own one, have you noticed a difference in your running times?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[islxd4b] (score 45, diepte 0) Just look at marathon runners. So many use the vapor or alphafly, all of them are significantly faster with them. Even normal runners and new runners feel an insane difference. They are worth it. Vaporfly’s are also super durable for a supershoe, and aren’t awfully expensive
[islv169] (score 37, diepte 0) Yes. For me (and probably the majority of the rest of the world) it makes it much easier to keep the same pace with a lower HR. This allows me to run faster. Even more so I find the shoes help preserve my legs much longer so I've set distance PRs in them as well as broken most of my Ultramarathon distance PRs using them. Specifically using versions of the nike vaporfly.
[islur5f] (score 25, diepte 0) Yes. While nothing is a substitute for proper, structured training, these shoes give enough of an edge that makes it easier to reach PBs and particularly recover better/faster during hard training sessions. All my PBs have been reached using this sort of super shoe.
[isly15x] (score 17, diepte 0) I did my 10k and half PBs in the alphaflys in the last two weeks, have been a runner for all my life. There IS a caveat though, I started running a lot more in the past two months than I usually do, fixed my running form, "slowed down". So I would say the super shoes helped 10%, the rest 90% was running more.
[ismdt1d] (score 16, diepte 1) I was watching the Chicago Marathon and for the 30ish minutes I was there, VFs and AFs by far were the dominant shoe. Like 90%+ dominant. These would have been the faster amateurs, not elites.
[ismkcse] (score 14, diepte 0) They are not a substitute for proper training. I have set most PBs in super shoes, and I still wonder how much of it is placebo and how much is the shoe for alot of people.
[isn4so6] (score 10, diepte 3) What ?
[islxkij] (score 10, diepte 0) I happened to get my PB 5K by forgetting to reinsert the insole of my shoe after a wash. 

The ride was VERY responsive, but my feet hurt afterwards lol
[islyv7v] (score 10, diepte 0) I've set new PRs almost every time I've raced in super shoes. But it's really impossible to say how much of that is due to the shoes, and how much was due to my training. I probably would have also set new PRs in non-plated shoes, though perhaps not quite as fast.
[ismgbou] (score 8, diepte 1) Couldn’t agree more about the recovery benefits. I actually do most of my big workouts in them now because it only do I perform better, I am much less beat up afterwards.
[ism5ihb] (score 8, diepte 0) I’ve set all my PBS’s from 5k to marathon in a pair of Alphafly’s
[isnfxho] (score 8, diepte 0) My previous best half marathon time was a 1:38 which I set during Manchester Marathon, I ran the marathon in a pair of Nike Air Zoom Tempo NEXT% (half marathon training best was probably 1:40ish in some Pegasus 38). I bought the Adios Pro 2 because they were reduced to a good price, and knew I had a good few races within the coming months ranging from 10k to half marathon. I recently ran the Manchester Half Marathon hoping to shave maybe a few minutes off my 1:38 time and finish in around 1:35. To my surprise I was able to pull nearly 12 minutes off my personal best with an average of 6:40 minutes/mile. So for me personally, yes, the shoes will make a big difference👍
[isngc2n] (score 6, diepte 2) Excuse my plane ignorance, but what are Ultraflys? New Nike shoe?
[ism8pzj] (score 6, diepte 1) Lightweight stage 3.
[isnivgq] (score 5, diepte 1) Don't know that I'd call VFs "super durable" by any means, but I agree that they are absolutely amazing for faster times. The performance gain (at every level) has been well studied and publicized over the last few years.
[ism74qq] (score 5, diepte 0) I just started using them in races this year. I've run a couple PRs with them and one without. None of the PRs have been that huge and I give the credit to my mileage increase over the last 2 years rather than the shoes. In the marathon my feet felt good and my heart rate was lower, but it only got me a minute off the time I ran in the Saucony Type A.
[iso45ok] (score 4, diepte 3) It’s theIr upcoming zoomx plated trail shoe. It’s a long way from release but for some reason, probably hype, they gave it to a bunch of influencers/reviewer this summer to test.
[ism4sdj] (score 3, diepte 1) You gonna give the Ultrafly a shot when it comes out or are you pretty happy with Vapourflys on Ultras?
[ism7o46] (score 3, diepte 2) I'm gonna consider it for sure. Still not 100% sold on it though. I'm gonna wait until the full specs are released before i decided whether or not to pull the teigger. My concern is that the plate design will hinder performance as compared to the vaporfly, like what was done on the endorphin edge and that the stack height will be cut down to much and lit will lose some of the leg protection and energy return. I just want nike to put that outsole on the vapprfly.
[ism52qn] (score 3, diepte 0) I used a pair of ASICS metaspeed sky’s for my first half marathon and it certainly made a world of difference for me. Based on the times I was running going into it I was hoping for a 1:40:00 time. Instead I ran a 1:33:50. Now some of that benefit may have been the race day mood and access to water stations with Gatorade (I still haven’t gotten used to carrying water or gels on me), but despite running substantially faster than I was expecting too I felt incredibly fresh going into the final mile even though the course had some brutal hills in it.  For reference my training shoes going into the race were a pair of Brooks ghost 14’s and a pair of Saucony endorphin speeds.

The New York Times wrote an article where they analyzed Strava data to see if marathon runners made better times using the OG vaporfly back when it started becoming more available to the general public and it also showed a substantial benefit even when they controlled for different variables.
[ismdw5o] (score 3, diepte 0) 5k PB in alphafly's, obviously training regularly is the main reason but it was over 30 seconds in the space of 2 weeks so I put a lot of it down to the shoes.
[ismf48b] (score 3, diepte 0) I’ve been wearing vaporflys for about 5 weeks now during my workouts and recently In a half marathon. They certainly have more bounce than my previous shoe, I was wearing a pair of zoom fly 4s. The biggest difference I notice is that I feel like my legs are not as trashed after workouts than when I was wearing shoes more similar to an old style racing flat that has less cushion.
[ismp4di] (score 3, diepte 0) Not sure I could tell casually, but there are some serious sales on plated shoes now. I've seen maybe a last year clearance model below $90 us for sure. Saucony definitely uses slightly lower prices, with HUNDREDS of great reviews. Speed, pro.
[isn0i0r] (score 3, diepte 0) For my very first marathon I've been thinking about using Vaporfly or Alphafly's.
I've decided against them because there are to many unknown factors since it's my first and running in those super shoes would add another unknown into the mix.
I'll be racing the saucony Tempus instead, and I it all goes well and I want to run another maybe then I'll use Vaporfly or Alphafly.
[isn3r12] (score 3, diepte 0) I recognize part of it for me personally is prob placebo but all my “super shoe” runs (which I only pull out on occasion) result in noticeably faster times.
[isneiyn] (score 3, diepte 0) Not a super shoe, but went from a daily hoka Clifton 8 to a Saucony Endorphin Speed 3 (so not the pro), and took 5% off my 5K PB the first run.
[isomhai] (score 2, diepte 4) Just found them, thanks! :)
[isnhhlt] (score 2, diepte 3) Huh?
[isnvsg1] (score 2, diepte 3) Uh, lots of places have those. There is this other city that’s pretty big, New York City, that has them too.
[isp32oo] (score 2, diepte 5) I live in Chicago and run early morning, pretty much every day around 5 am. 

Only been shot 3 times and stabbed 7 in all these years 🤣
[isrb0jm] (score 2, diepte 3) Tell me you own a red hat and have never actually spent time in Chicago without telling me you own a red hat and have never actually spent time in Chicago.
[islyvxc] (score 2, diepte 0) They make you faster on race day and also allow you to workout harder more frequently so you get faster as well. It's not just the race day benefit, though that is noticeable, it's the cumulative training effect of being able to recover quicker from harder sessions.

I did two quality sessions in 3 days this weekend. A nice progressive run on Friday and a tempo effort today. Legs felt fine for the tempo effort the evening. I also ran Saturday but it was an easy run. Older shoes wouldn't have allowed me to hit and hold onto my tempo effort today after a hard-ish session on Friday. 

Think about being able to do an extra 8-10 quality sessions over the course of a training block, without fatigue or injury, and you get the idea of how they allow runners to bust through their PRs.
[ismfbvw] (score 2, diepte 0) Found a pair of lightly used New Balance RC Elite V1's for $50 on ebay and beat my half PR by 8+ minutes. I wouldn't attribute ALL of that time to the shoes but can't say they hurt.
[isnvraf] (score 2, diepte 1) It’s the shoe
[ismsqov] (score 2, diepte 0) I love super shoes, I use VFs for fast road work often and they decrease my recovery time significantly. I race in super spikes and have seen a decrease in my track times because of it.
[ismysyn] (score 2, diepte 0) Love my endorphin pro 2. For the same effort I'm easily 20 or 30 seconds faster per km than in Clifton 8s- 4:00 to 4:10 per km vs 4:30-4:45 min per km at the same (tempo/threshold) HR. Admittedly Cliftons do suck a bit of speed up being such a cushioned shoe with EVA not peba like the endorphins.
[isne08j] (score 2, diepte 1) *How many miles are*

*People getting out of the*

*Alphas and vapours?*

\- Traditional\_Force449

---

^(I detect haikus. And sometimes, successfully.) ^[Learn&#32;more&#32;about&#32;me.](https://www.reddit.com/r/haikusbot/)

^(Opt out of replies: "haikusbot opt out" | Delete my comment: "haikusbot delete")
[isnj3rx] (score 2, diepte 0) Anything amazing I've ever done has been in Vaporflys or Alphaflys.
[iso2x7d] (score 2, diepte 0) I use the saucony endorphin speed 2’s which I realize have a nylon plate and not carbon fiber but I will say that I definitely notice a difference between shoes with and without any plates.  I use it as an everyday trainer and notice that my feet and legs feel way less fatigued so I’m able to workout way more often now and I do tend to hit PR’s when I’m wearing them versus my other shoes.
[isoj9sd] (score 2, diepte 0) Not even a super shoe for me, I set out for a 10k yesterday after several weeks of picking up training and in my zoom fly 4 set a pb by about 3 minutes
[ispmles] (score 2, diepte 1) I got a pair of Speed 2's for training, to go along with race-only Alphaflys. Both pairs were on sale but the Alphaflys are so expensive they only go on for race day.
[isswqjx] (score 2, diepte 0) I think plated shoes in general (nylon and carbon) have the potential to assist in reaching new PRs, but the real thing that will help improve time (at least in my personal experience) is training. If you consistently train in a firmer shoe and then race in say a AlphaFly Next % or Endorphin Pro 3, you will certainly see improvements in times. The race oriented plated shoes literally push you forward which will most certainly improve times but the training leading up to the race is the real MVP IMO.

I've only been running consistently for the last 3 months and my PRs have been improving as the weeks go by, but I don't think it is due to a more expensive carbon plated shoe, it is purely due to consistent running and prepping. A good example is when I purposely carb loaded a day before a 11+ mile run, I wore my "trainer" shoe, the ASICS Magic Speed 2's, which aren't exactly great for achieving PRs as it is a firmer shoe targeted for training, yet I felt absolutely great the first 6-7 miles thanks to carb loading. This resulted in me PR'ing 5k and 10k times and even HR/Mile splits and overall pace.

Now that I know how my body reacts to proper nutrition prior to a long session, pairing that with a super shoe I'm most certainly in position to PR again. Super shoes are definitely important but I don't think they are the "be all, end all", I still think the most important thing is prepping the body and mind to achieve the results and PRs desired.
[isn098h] (score 1, diepte 1) For a shoe to cause a twisted ankle at less than 40mm of stack height the outsole area would have to be much thinner than the foot, which doesn’t make any sense for a shoe. If anything, shoe outsoles are getting wider nowadays
[ispdrv8] (score 1, diepte 1) Were metaspeed skys actually that much better than endorphin speeds? The speeds have a nylon plate so I would’ve guessed the effect from training to racing would be lower
[ite3qt4] (score 1, diepte 2) The nylon plates in the speeds lose their rigidity pretty quickly. Plus they’re lower stack than a modern racer so you get less of the benefit from the foam (or at least that’s what I’m guessing).
[ism9thb] (score 1, diepte 0) All my PBs (5k up to marathon) are in Alphaflys, but I also have been running nearly twice as much since I bought them.  They certainly helped because I ran many long runs in them and my legs didn’t take nearly as much of a beating as they would have before, but the difference on race days was probably more about the volume and training than how much the shoes helped.
[ismd9eo] (score 1, diepte 0) I think I'm generally faster in them than I would be in a more normal shoe. I find it easier to attain and hold a faster pace, but they won't guarantee a pb.

There's also some people that don't run well in the super shoes. Just doesn't seem to help with their particular running style.

Also there plenty of sales on older, perfectly good models of super shoes,so they're not necessarily extra expensive anymore.
[isn6d3l] (score 1, diepte 0) I think yes. Got my vaporfly 2 a few days ago and had 5k PB in my first run w/ them. (4:06/km) Btw I was in my regular pace the day before which is 4:28/km lol.

Context: Previous PB is 4:10/km, reached at the end of Sept. Been running everyday since then.
[isn6j45] (score 1, diepte 0) Yes.
[isnd0ug] (score 1, diepte 0) Yes, I bought a pair of VaporFlys and set my 10k PB straight out of the box. The hype is real
[isndzq2] (score 1, diepte 0) How many miles are people getting out of the alphas and vapours?
[isp12nm] (score 1, diepte 1) Yeah I managed my first sub 3 marathon with the speed 2, curious how it compares to a vaporfly. I remember an article saying the VF gave 3-4%, maybe speeds are 1-2% with the plastic plate?
[isnst2t] (score 1, diepte 0) I just started trying out super shoes this year. I have set PBs in 5K (vaporfly), 10K (alphafly), and half (endorphin pro 3). I've also started doing some of my long long runs in the endorphin pro and have never felt so good at the end of a 20mi run. Even the non-plated current shoes are so much better than what was available even 5 years ago. The rebel, novablast, endorphin speed, hyperion tempo, etc. are all so much easier to pick up the pace and just cruise than what I used to wear (ghosts, cumulus, etc.).
[isnw045] (score 1, diepte 0) I just did last Sunday. Went from a 1:39:10 pr for a half marathon to a 1:34:14 using the Nike alphafly next% 2. 

Funnily enough, I get great times in the shoe but feel so sore and achy afterwards. But when I use the Nike flyknit invincibles, I don’t get nearly as good times but generally *feel* better after those longer runs.
[isoojm2] (score 1, diepte 0) Yes.
[isp1z4l] (score 1, diepte 0) I've been in pretty good shape for me recently and set mile, 5k and 10k PBs. The first two were with endorphin speed 2s and the 10k was in metaspeed sky+. I couldn't say I really felt any faster in the metaspeeds than the endorphin speeds. Both still really fun to run in though
[isp8n82] (score 1, diepte 0) My 1st impression of Nike vapofly next%2 was that I ran fast from beginning to end and its like they make you run fast. Feels easier to run fast in them. You want to run fast. Great experience.
[isp9ja2] (score 1, diepte 0) Do you guys train in super shoes or just use exclusively for races?
[ispdf53] (score 1, diepte 0) Yes, alphaflys next%2 shaved an entire minute off my p/km speed whilst giving the same perceived effort
[ispfp86] (score 1, diepte 0) Well. 5am sounds safer than night!
[ispivt9] (score 1, diepte 0) Yes, my alphas helped me crush my 10k PB and i ran it not at 100% nor in good conditions.
[isq35cr] (score 1, diepte 0) I BQ’d in my Saucony Pro 3s this past weekend and I beat my marathon PR set in 1997.   This was my first time to go the distance in these shoes.   I’m not fast (56 yr old female) but I feel like my effort was not as hard and my recovery not as sore. I’m not sure I’ll wear them again. My feet felt pretty beat up by the end of the race and the furthest I had worn them in training was 15 miles.   I should add that I wore NB SC trainers for most of my long runs and maybe that was my mistake… going from super cushy in training to Pro 3s in racing.
[isrhtnu] (score 0, diepte 2) Hmm. Never been to Chicago. No red hat. But I'm good at this. "Beetle juice!"
[isp0fmo] (score -1, diepte 4) NYC, Philly etc. Nyc lately needs hatchet & machete detectors. Everyone (dear God get a sense of humor) that thumbed down... would you run in Chicago at night? BE HONEST.
[islxj45] (score -1, diepte 0) Also do you feel like you’re going to twist an ankle in them? I feel like I would
[ismpeqv] (score -60, diepte 2) But carbon plates can't make you faster than the random bullets in Chicago. It's the only place I've ever heard of with (seriously) gun shot microphones everywhere.

=== THREAD d0hgrr ===
SUBREDDIT: r/Construction
DATUM: 2019-09-06  SCORE: 16  REACTIES: 51
TITEL: How to keep the shoe tongue from falling like this every 5 minutes? I go to lift some 3/4 ply and my feet feel like garbage. Any suggestions?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ez9etji] (score 71, diepte 0) Better boots would help
[ez9gs1d] (score 19, diepte 0) Redwings. Take care of your feet and they'll take care of you.
[ez9fess] (score 15, diepte 1) Like they said better boots. You have to care of your feet. It’s a night and day difference between $50. Boots and $150. Boots. I consider my boots by far the best investment I make every year.
[ez9fuf4] (score 11, diepte 0) Go to a cobbler and get an loop sewn in at one or two spots on the top of your tongue. then put your laces through he loops. Pull your laces tight too.

Or get new boots...
[ez9gxrl] (score 11, diepte 0) Pull the tongue up and straight then tie your boots tighter. When I wore boots with laces I found they were more comfortable when the were tight, it may take a bit to get used to and break in though.
[ez9w7c0] (score 9, diepte 2) My favorite pair of boots that I’ve owned were Red Wings. I had really good luck with Irish Setters as well.
[ez9gz9h] (score 8, diepte 2) If you’re too cheap to hire a cobbler or you’re going to replace them soon anyway, you can probably cut vertical slits in the leather to make your own loops. To make it last, add some stitching to reinforce the ends of the slits where it would be likely to tear.
[ez9gbn6] (score 7, diepte 0) Your shoes look too lose, ty them tighter, or get Better boots
[ez9fsdw] (score 6, diepte 0) Better boots and tie them tighter
[ez9exe0] (score 3, diepte 1 OP) Well the problem is that I’ve been having a problem with it ever since they were new. They are Dicky’s BTW. Don’t know if they are bad or not but I’ve always had em.
[ez9g8h2] (score 3, diepte 1 OP) Ok. I’ll actually try that! Thanks!
[ez9jk93] (score 3, diepte 1) Wesco’s here.... But yup on the rest....
[ez9mrtz] (score 3, diepte 0) I like the Keen steeltoes
[ez9o2rn] (score 3, diepte 0) Never go cheap on your feet!!
[ezaw1at] (score 3, diepte 1) Can’t do high kicks in jeans mate
[ezbvyuq] (score 2, diepte 3) I know people will disagree with me but **Irish setters are shit.  Very poor build quality and FYI the "waterproof" ones have zero waterproofing at all.**  My irish setters (the version with molded soles) started falling apart after less than a year of light use.  The stitching popped out in half a dozen different places- including the stitching that holds the midsole onto the boot- and the outsole kept detaching from the midsole.  One time I came back from a short 1 mile hike and realized my midsole had split wide open- a 2" long gash- exposing my inner boot liner *and I have no idea how it happened* (safe to say it didn't take much force to make that tear).  I [shoe-gooed](https://www.amazon.com/Shoe-GOO-110212-Adhesive-Black/dp/B004PBOJE8) the hell out of those boots a few times before finally giving up on them.  And even though the label on the box (which I still have, in case anyone wants proof) says "Waterproof", they have no waterproofing at all!  I couldn't walk through grass with morning dew on it without my feet getting soaked!  And when I got that tear in the midsole I could see inside the boot and there was no waterproofing at all between the outside leather and cloth insole.  

Very disappointing for $200 boots!  I replaced them with a $130 pair of Carolinas that have been 10x more durable over the past year.
[f02qnp8] (score 2, diepte 4) I wore the same pair for 5 years only reason I threw them out is because they smelled awful. The waterproofing never worked though as you said.
[ezf55jl] (score 2, diepte 2) Maybe it’s a foot positioning/movement thing?  Redwing or any comparable boot shouldn’t do that, especially if they are waterproof. But then again I’m no doctor or cobbler.
[ezf5koy] (score 2, diepte 3) My 875s don't do it, but the tongue is webbed or whatever.

Shoes, boots all do it unless there's the lace loops on the tongue or it's webbed
[ez9iogt] (score 2, diepte 0) I loathe that same pair. my Schmidt from tractor supply have been infinitely repairable. While surveying we dig with our boots, trip over old barbed wire, etc and a little shoegoo puts the sole you wedged off back on and re waterproofs them too.
[ez9swem] (score 2, diepte 0) Ask your company for a boot voucher 

Whether you get one or not, I'd recommend red wings shoe store for the kind of boots you have on.

I wear slip-ons so I don't have this problem.
[ez9w142] (score 2, diepte 0) Try keens
[ezafuij] (score 2, diepte 0) Yeah...slip ons. I been rockin the Ariats this summer and really like em.
[ezay0xv] (score 1, diepte 3) My Irish setters are good, but the insides are falling apart, I replace the insole every 2 months. I've had them about a year and a half
[eza6o8v] (score 1, diepte 2) Gotta day redwings are the move. I’ve had my logger pro’s for quite some time now and they’re durable AF and comfortable too. Today I wore them biking along 12 miles of rail to do stormwater inspections and the boots made a world of difference.
[ez9f8xu] (score 1, diepte 0) Get some slide on
[ez9n5jf] (score 1, diepte 3) Or, use tie wraps in horizontal tongue slits (that you run the laces thru). Tie them tighter, and wear good socks, too.  If they're too wide, buy boots that fit. It will pay off in comfort.
[ezefnx8] (score 1, diepte 1) I had 9" Loggers that still did this.


Every piece of footwear does it to me unless there's the loops for the laces (which actually do work, as it turns out)
[ezfpgnv] (score 1, diepte 4) That is the answer right there. Webbed tongue.
[ezfw25z] (score 1, diepte 1) Whites smokejumpers for me
[ez9khpd] (score 1, diepte 0) Get new boots and good quality boots.  Redwings are among the best.
[ez9o8uw] (score 1, diepte 1) Thurogood and danner are good as well. I don’t fit on red wings too well but the other two are great
[ez9z4o6] (score 1, diepte 1) Most comfortable safety shoe I’ve ever worn, hard stop.  Wore ‘em 8 hours the day I bought them.
[ez9n3gs] (score 1, diepte 0) I wear red back slip on boots
[ez9nb85] (score 1, diepte 0) New boots
[ez9rpq2] (score 1, diepte 0) poke two holes about 1cm apart across the tongue near the height of the 2nd last lace loop, when you cross the lace for the last loop tie, put the lace through the holes in the tongue you made, then the lace will hold it up and in place.
[ez9ttab] (score 1, diepte 0) If you buy a pair of leather work boots, soak them in a pail of water and wear them wet the next day. As the boots dry the leather will form to your feet. If you take care to make sure the boots are fitting the way you want this sort of thing wont happen. Ive been doing that for close to 27 years and while its uncomfortable wearing wet boots, ive yet to get blisters from work boots
[ez9u3rl] (score 1, diepte 0) Tie your boots properly.  (Also get rid of the joggers. They're ridiculous.)
[ez9uiui] (score 1, diepte 0) Pop 2 holes in top of tongue run laces thru and bam it fixed i do this with mine. With insulated tongues not a great option but with these it will work great
[ez9vgpz] (score 1, diepte 0) Thorogoods are the best
[ezb7hfr] (score 1, diepte 1) Never going back! They just gave a dude at work a voucher for a free pair because his rubber was flaking a little bit. I’d say spend the extra for made in USA keens, the break-in is a little rough but well worth it.
[eza9xst] (score 1, diepte 0) Staple gun.
[ezaiysh] (score 1, diepte 0) Hoffman Boots. Buy a pair. They will outlast 10 pairs of anything else.
[ezajkfq] (score 1, diepte 0) I agree with everyone else saying better boots but you could also tie them a lot tighter and they would actually provide some support for your ankles. I just got my first pair of redwings so i cant speak on them yet but i had wolverine's the last 3 pairs and they last me about a year a piece for me, would probably last longer if i was building houses solely
[ezc5t8e] (score 1, diepte 0) Shoe laces behind it and more tightly
[ezcbo6c] (score 1, diepte 0) Never had that problem. I haven't had laces on any of my shoes for as long as I can remember. Gets you some cowboy boots, problem solved
[ezs6jyo] (score 1, diepte 0) Better boots.
[ez9h23x] (score 0, diepte 0) I thought it was just me dealing with the same problem! I have some red wings that do this to me. I just wedge the tounge over to the opposite side. Does it help you ask? No. No it doesn't. But I'm glad someone else experiences my problems!
[ez9sg04] (score 0, diepte 0) Red Wings would help.

=== THREAD d2ea3c ===
SUBREDDIT: r/electricians
DATUM: 2019-09-10  SCORE: 173  REACTIES: 51
TITEL: Teaching daughter the trade. i have never taught anyone and this is hard figuring out where to start. So I let her get her feet wet with power tools and we mounted some temp. boxes. I figure I will start with recpticle to switch to light. Yesterday we made 12/2 romex extention cords.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ezupnuk] (score 47, diepte 1) Dude, that’s your daughter.
[ezutkyd] (score 32, diepte 0) Lol when I read the title I thought your daughter was like a child, like under 10 or something 😂😂
[ezubkzk] (score 30, diepte 0 OP) She is 21 age for reference. I showed her some volt ohm meter basics and a wiggy. I drew a waveform and explained ac as best as I knew how and compared that to dc. Ive been explaining safety and shorts. She got to drill some holes with my dewalt 20v and best of all, she is eating all this up. She is hungry to learn.
[ezubqvq] (score 16, diepte 0 OP) Recpticle to switch to light tomorow! Then after she can prove she can do that on her own, I will teach her 3 ways.
[ezuncdj] (score 14, diepte 0) Do you have any unfinished walls in the garage or basement?  Do mock up installs.   You also could swap receptacles, switches and fixtures in your house. The more she gets her hands on actual situations the better. 

Also don’t limit it to just electrical.  Teach her everything you know about trades in general.   A little basic mechanical knowledge goes a long way.
[ezuuj97] (score 13, diepte 2) Wait till she learns about 4 ways
[ezuhi0h] (score 13, diepte 1) I reckon because they can at least be somewhat useful in a pinch and it demonstrates basic terminations and familiarizes one with stripping, terminating, and some hardware.
[ezuwlph] (score 9, diepte 1) Lol i was thinking a toddler as well
[ezuxkwe] (score 8, diepte 4) I don’t care what they do as long as they practice safety
[ezudbt6] (score 8, diepte 0) Why romex extension cords?
[ezupero] (score 8, diepte 3) ...SJOOW?

And I reckon likely because they had Romex on hand and the principles are mostly the same.
[ezui6qm] (score 7, diepte 0) Really well done. This is the best way to learn the basics. I always reccomend new guys go home and do this. Send them with a few scrap wires to practice stripping.

Even if she doesn't  get into the trades it's a life long skill to be able to confidently change a light fixture or switch.
[ezuq6x6] (score 7, diepte 0) The absolutely most important thing is that you extend patience and take a breath sometimes to collect your thoughts so they're organized for her.
[ezusvfo] (score 7, diepte 0) Teaching your kids trades. Something I’d watch.

Also great job being that dad figure. Need more guys like you
[ezuxabh] (score 6, diepte 3) That's nothing. Wait until she learns about 8-ways.
[ezv9jnq] (score 5, diepte 3) Her poor gang box
[ezvx9qv] (score 5, diepte 1 OP) Sadly her real dad is in prison for violence against mom and drugs. So I'm trying to be a good role model for her.
[ezv8sci] (score 4, diepte 0) Tell her she's lower than whale shit and make her crawl in some dirty crawlspace. That was day 1 shit. 😂 just kidding, you're off to a great start, but why isn't she working with a contractor?
[ezv9adx] (score 3, diepte 1) Day 1 was trenches for me. i'd take a crawlspace over some of the shitty trenches i've dug.
[ezvqtg9] (score 2, diepte 1) That’s great that you get to teach your kid the trade.  My father and brother are electricians and it is great how many people are multi-generation electricians.  Getting to see how a circuit works usually helps teach it, and keeps people interested.  When you explain switches I would recommend having her install lampholders with bulbs so she can visibly see the circuit work. You can also teach how to install a switched receptacle, and about transformers if you have a doorbell and low voltage transformer.
[ezuxh6w] (score 2, diepte 1) >I will teach her 3 ways.


( ͡° ͜ʖ ͡°)
[ezupt85] (score 2, diepte 4) Yeah SOOW, or SJOOW. More code applicable. Yes, the principles are the same, but midaswell teach some code early too.
[ezvxk9w] (score 2, diepte 5 OP) I will after I introduce the main panel and bonding.
[ezvkcv0] (score 2, diepte 3) Never heard of it, looked it up, it's "cabtyre".  Now I've learned something new for the day!
[ezvxdsp] (score 2, diepte 1 OP) I'm also going to teach her some auto mechanical and dc circuits too.
[ezve221] (score 2, diepte 1) Me too..... Then when he said his daughter was 21.. I was figuring 21 months lmao
[ezux5g0] (score 2, diepte 0) I did the same with my boy I put it on a board and done  plug  3way 4way 3way keyless and I explained it on paper they get so interested when they realize it's like train tracks
[ezvg8an] (score 2, diepte 0) this is super cool and she'll find these lessons helpful for the rest of her life!  Good on you.
[ezvhmf8] (score 2, diepte 0) I love love love this. I wish someone had taught me those kind of things for sure!
[ezw2uqn] (score 2, diepte 1) Probaly should address proper footwear with her soon as well.
[ezw4eh2] (score 2, diepte 2 OP) Good idea. Thank you.
[ezvwyf3] (score 1, diepte 2 OP) I'll teach anyone as best as I can. If your willing to travel to lakeland florida!
[ezwbsxq] (score 1, diepte 3) Treasure Coast sparky here. Great job dude. Don't forget to teach her how to change the oil in her car, and how to change a tire. Best to you and your family.
[ezvwvak] (score 1, diepte 2 OP) I bought a attic light fixture to add to the board. And the doorbell does not work here either. That would be a nice troubleshooting lesson with the volt meter.
[ezv5f8u] (score 1, diepte 5) Feel safe and go home.
[ezwbfdu] (score 1, diepte 4) Yeah then she’ll graduate to laying pipe and wire lube for. Those big jobs.
[ezwcip9] (score 1, diepte 5) Man, I hope no one in the trades talks to her like that.
[ezuos5f] (score 1, diepte 2) Why not use cab-tire though? Atleast then you'll have some actually handy extension cords you can use.
[ezwc3f4] (score 1, diepte 5) "midaswell" is an interesting new word.
[ezwe3o9] (score 1, diepte 6) Might as well*.   Whoops haha
[ezyu91m] (score 1, diepte 6) r/BoneAppleTea
[ezvxi8e] (score 1, diepte 1 OP) So I could introduce stripping wire and bending the wire to her will. Lol. 12 gauge is a challenge for noobs to bend and form the way they want it.
[ezv9mbs] (score 1, diepte 1) As well as patching up a hole in drywall! Such a useful skill when you move out. Made a lot of money from friends
[ezw9o2z] (score 1, diepte 2) Change a tire
[ezvxb2f] (score 1, diepte 1 OP) I learned this the first 10 minutes of doing this! Lol
[ezwc5b4] (score 1, diepte 2) Good for you for stepping up. She will rember this for the rest of her life.
[ezvx2rq] (score 1, diepte 1 OP) She is fresh out of school and she has never worked before.
[ezvxbbi] (score 1, diepte 2) Get her applying. People would love a helper so eager to learn the trade
[ezw0lex] (score 1, diepte 0) r/sneakybackgroundfeet
[ezvihy6] (score -1, diepte 1) ...I'm 33 I came to this sub for this... teach me lol
[ezuprtl] (score -7, diepte 0) What’s a recepticle? Is that anything like a Receptacle?

=== THREAD 14zt6pq ===
SUBREDDIT: r/UPS
DATUM: 2023-07-14  SCORE: 0  REACTIES: 51
TITEL: This childish driver wouldn't back up five feet to let me past
POST (source_id=post):
&#x200B;

[Something about a policy where UPS trucks can't back up. Maybe UPS could invest in better trucks? One's with reverse? Or more conscientious drivers, who can forecast possible blockages to the thoroughfare and stop a few feet before they create issues like this. She threatened to call the cops on me because I wouldn't back down a full city block around a blind corner so she could pass. \\"Policy\\" she said. Thanks, UPS!](https://preview.redd.it/vq5somc830cb1.jpg?width=640&format=pjpg&auto=webp&s=915aca171eca15284aa93fd9ea9dec179fdf3e76)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jrzsjcv] (score 31, diepte 0) He did a good job by making you wait
[jrzr7c0] (score 27, diepte 0) Good on you for giving someone working in the heat a hard time about 5 minutes when u know u ain't got shit to do your times just more important than everyone elses.... dumbass
[jrzs01l] (score 21, diepte 0) Policy is policy take the L and suck a D
[js02itf] (score 20, diepte 0) If the driver gives you just enough space, and you misjudge it and scrape him, ups is going to blame the driver for the accident.  They are VERY strict on how we park.  If we can't leave plenty of space, we block it completely, because there's always someone out there just dumb enough.

And yes, we are strongly discouraged to back, and end up on a report if our backing amount is too high, or if we back immediately after completing a stop.  Less than 1% of our day is backing, yet something like 95% of our accidents happen while backing.  It's taken very seriously at ups.  Just be patient
[jrzy101] (score 14, diepte 0) Cry
[js0lxwr] (score 12, diepte 2) FIRST RULE OF BACKING IS DON’T BACK
[js032kc] (score 11, diepte 0) Stop acting childish and just fucking wait. Or find an alternate route...
[js078av] (score 10, diepte 2) You waited and you lived to tell the story. Imagine that.
[js0epd4] (score 10, diepte 2) No. The trucks have telematics. It would immediately tag the driver for backing. And then he could have been reprimanded by management. You have no idea of all the rules and micro managing that is done to drivers. You sound like an entitled asshole.
[js0aogr] (score 9, diepte 2) Bro she's WORKING  if you don't have the common courtesy to yeld for someone working and lose a few mins of your time you lack empathy what if it was you working in 100 degree heat for 10 or more hrs a day having someone yell at you for not yelding to make their life's a little easier because their obviously more important than you.. wtf is wrong with u bro
[jrzzmm1] (score 9, diepte 0) I've met people like you on route before. I guarantee you there was a spot, maybe 2 car lengths back behind you, that you could've waited 30 seconds in until the driver finished their stop and you both go on about your day.
[js0hnnb] (score 9, diepte 2) So you backed up to let her pass? in your tiny  maneuverable car on your personal time while you aren’t working… and then you took more time to bitch on Reddit about the situation. Lol this driver is still probably working think about that.
[js0mn0g] (score 8, diepte 3) I back 50 times a day but wouldn’t have here.
[js0k7nn] (score 7, diepte 0) After reviewing the photographic evidence presented, it appears as though another vehicle is occupying your lane of travel, while the UPS driver has properly positioned her vehicle in her lane of travel. 

Based on your written statement, you would have us believe the only blocking vehicle is the UPS truck, while we can clearly see your vehicle traversing past the other vehicle in question. 

Also noted in photographic evidence is your vehicle, clearly positioned in the lane of opposing traffic, thereby indicating your attempt to pass.

Further review of your statement, we also see you lake basic comprehension skills, as delivery vehicles, like all other vehicles, *can* back up, but the drivers are not *allowed* to do so.

Additionally, considering the tone of your presented statement, this reader can sufficiently surmise that your behavior during the interaction in question was less than cordial. As such, this reader and this panel of redditors conclude the UPS driver to be fully within reason to call upon the services of law enforcement professionals to aid in her protection. 

In conclusion, grow the hell up, pound sand, go directly to jail, do not pass go, do not collect two hundred dollars, you whining waste of humanity. 

Sincerely, 

This reader, the panel of redditors, and every UPS and USPS driver
[js00il8] (score 6, diepte 0) They parked like that so you couldn’t get past for a reason. Get out of the way.
[js09sda] (score 6, diepte 0) If UPS invested in new trucks it would have to include AC and a heat shield. Not to make it more convenient for you. Yeah we have driver’s literally dying but customer always comes first lmao
[js06e7e] (score 5, diepte 2) Let people do there jobs Karen
[js0b4j4] (score 5, diepte 0) Love these people who think if they’ll drive up to my bumper I’ll back up lol. I guess they don’t teach people to look down a street while turning during their drivers test/practice anymore? I bet this person would’ve tried to make a trash truck back up.

I especially love it when they say they’ll call the police, I just tell them go for it, gives me a chance to smoke a cigarette while we wait.
[js0qwq5] (score 4, diepte 2) Upon further review of the photographic evidence presented, the viewers can clearly see the delineation of the curb. Viewers can also see an addional vehicle parked appropriately upon said curb parking area while the vehicle complainant protests as properly parked is, in fact, double parked.

The panel summarily rejects complainants' appeal and issues a sentence equal to, but not exceed, level 5 on The Machine in the Pit of Despair.

And finally, dude, get a friggin grip on yourself. Pull that panty wad out of your keister. The chafing is getting to you.
[js05d3z] (score 3, diepte 2) I LIVE to make people like you miserable. Just letting you know 👌😁 good luck with life my dude/dudette
[js2r3se] (score 3, diepte 0) The OP is a dipshit.
[js62hj8] (score 2, diepte 1) From your USPS logistic brethren, stay safe, you are appreciate, and STRIKE! F*** the man! It is time to get paid for what our bosses can’t accomplish. We both have public support and media presence. It’s more than about us, it more than about logistics, it is about fair labor contracts / laws across all industry. “The working man’s only friend is another working man.”
[js2qhi2] (score 2, diepte 1) Treat me and the truck like I'm an elephant you just walked up to on a hike. Would you demand the elephant move, or would you get out if it's way?
[js0oyjg] (score 2, diepte 2) Survey says:

[BZZZZZ] Wrong answer!
[js10ogr] (score 2, diepte 0) It’s already hard to become a UPS driver. Your time is not worth that driver losing his or her job. You probably have shit on that truck anyway. Be nice.
[js14r2p] (score 2, diepte 1 OP) It wasn't about the time. It's that by not leaving enough room for other drivers to use this road she created an unsafe condition where, instead of backing up 5 feet, she insisted I back up a full city block around a blind corner. Be nice goes both ways. Expecting someone to do a common courteous thing. But apparently all the UPS fans expect every other driver to driver should know that UPS has there own special rules for driving on public street and, (this is, I guess my ignorance) that includes not being able to back up. Expecting anyone to know or even guess that is unreasonable.
[js16apa] (score 2, diepte 2) You poor thing
[js10q80] (score 2, diepte 0) Sorry but we get disciplined up to and including termination.  It's not a driver thing or a truck thing.  It's a MANAGEMENT THING.  The driver was in my experience working as directed.
For instance on my new route when  I took it over I had to call and text a picture for each and every time I backed to keep my job.  I literally had to get permission to back at nearly every stop to keep my job as I'm in the country and farmers park where they want when they want.  Most driveways are narrow and 50 plus yards long with trees blocking my view to see if I can simply u turn or if I have to do a 3 point turn and back. So, I get it unfortunately that's just one example of stuff drivers do not because they want to, not because it makes sense, but because we Are Bullied too, we do it so we don't get fired and then have to fight for our jobs back.  Oh BTW the next guy would do exactly the same, Because Management Would Treat Them The Same!!!
[js1fj28] (score 2, diepte 0) You should organize a protest by never ordering anything delivered to your house. Or pressure your city to enforce tickets against delivery companies. Us drivers don’t care either way. We’ll follow whatever rules the company gives us to pay the bills.
[jrznsyg] (score 1, diepte 0) Please make sure to read the common questions. If you are posting tracking info don't include your tracking number as it contains personal information. 
https://www.reddit.com/r/UPS/about/sticky?num=1 


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/UPS) if you have any questions or concerns.*
[js21hzw] (score 1, diepte 2) Shows how important you are in the grand scope of things, huh?
[js6ythc] (score 1, diepte 1) The sheer gall and entitlement from some folks is enough to make you want to quit sometimes.
[js15uri] (score 1, diepte 1) This
[js0ryia] (score 1, diepte 0) This post went well.
[js1zp1g] (score 1, diepte 2) Given the choice of blocking traffic for 5 minutes or backing and risk losing my job I'm blocking the road. Its 5 minutes be patient
[js129fs] (score 1, diepte 0) Cry
[js15ybm] (score 1, diepte 0) Really you self entitled pos?? Wait 30
Seconds….
[js16p0a] (score 1, diepte 0) 🤣 stoopid
[js1hy9l] (score 1, diepte 0) It’s so cute how mad you are
[js28x7u] (score 1, diepte 0) I would have just turned the truck off and sat there..."There. Now neither of us is going anywhere. I'm getting paid by the hour and you're wasting time being petty."
[js2sw9r] (score 1, diepte 0) Play stupid games, win stupid prizes. You think because someone works in a place visible to the public that they won’t serve you back the energy you put out? Wrong. You’re lucky you weren’t on my route.
[js4788i] (score 1, diepte 0) I’m not here to argue. I’m just here to say it’s wild to me that a city has streets that constantly have head on traffic. Seems super dangerous. Is there wrecks all the time?
[js4cx8z] (score 1, diepte 0) Wow, u/jojomott. That's a lot of anger over a few funny replies and helpful explanations. Your raging update pretty much proves you have zero chill and are a likely aggressor. 

Do you have these types of interactions with others on a regular basis? 

Perhaps you could take a moment of self reflection on your own actions to see if you might be bringing these issues upon yourself. 

Consider seeing a counselor who can teach you to regulate your reactions to emotional stressors.
[js4wmhq] (score 1, diepte 1) Can you imagine entering a blocked one way street with a truck one whole city block away and thinking "jeez I'm sure they'll just back up even though they are already parked"
[js4vlyk] (score 1, diepte 0) You wanted someone in a 20ft box truck with 0 rear visibility and tons of blind spots to reverse because you didn't want to reverse your car that is small and doesn't have blind spots.

Lol, and it's definitely not childish to throw a tantrum online trying to shame them.
[js0lyrl] (score -6, diepte 1 OP) Not understanding the street in the city where I live makes you ignorant. This is a single lane road with two-way traffic and cars parked on both sides of the street. The car you reference is parked. It is customary in this city for two cars to drive down these streets head on and when one vehicle has the opportunity to cut out they do. Thus, my presumption that this stopped vehicle would be following the common courtesy rules of the roads in this city. So you might want to imagine you know what you're talking ab out. But you don't.
[js04f7c] (score -10, diepte 1 OP) I did wait. When she returned, she refused to back up to let me pass.
[js04945] (score -12, diepte 1 OP) There literary was not. The single lane road was full for an entire block to a blind corner. She could not back up five feet. Literary five feet dude.
[js042y2] (score -21, diepte 1 OP) They literary would not back up. It was not about waiting. I did wait. And when the driver arrived, she would not back up the five feet required for me to pass.

