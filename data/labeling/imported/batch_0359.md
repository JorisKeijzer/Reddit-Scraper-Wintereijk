# Label-batch batch_0359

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
Schrijf het resultaat naar `batch_0359.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 3q7vjh, 4ej4fu, s60abp, 5g80eo, g3h5d1, tjzy8l, ish1si).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3q7vjh ===
SUBREDDIT: r/BuyItForLife
DATUM: 2015-10-26  SCORE: 63  REACTIES: 34
TITEL: [BIFL Request] Winter slippers for people with foot odor issues?
POST (source_id=post):
I'm looking for something that'll keep my feet warm but not sweat, i'm willing to pay premium for quality. Any ideas?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cwcxvjv] (score 7, diepte 0) You want wool for keeping warm but breathing well. As far as I can tell, [Haflingers](http://www.zappos.com/haflingers) are pretty much the gold standard.
[cwd3ebe] (score 7, diepte 1) My first thought was that you were just very delighted at the thought and feeling of a good pair of slippers.
[cwd5e69] (score 7, diepte 0) If you have foot odor issues, you should be going barefoot more often.  Most issues come from moisture not being allowed to evaporate.  If you don't NEED to wear slippers in your heated home, then don't wear them. THey are just going to soak up your foot's moisture and keep your feet moist.

Ever since I started going barefoot at home and wearing open toed sandals in the summer I no longer have any foot odor issues.  Even in winter, when I get home it's shoes and socks off, a quick wash of the feet and barefoot all night long.
[cwd523e] (score 6, diepte 0) Socks, wool socks especially. Slippers will smell eventually since your can't wash them.
[cwcybru] (score 5, diepte 0) Any old slippers will do, but wear socks. Cotton, not synthetic.
[cwdbec9] (score 5, diepte 2) Because it's completely ignoring the fact that they are requesting slippers *to keep their feet warm*
[cwdfbmu] (score 4, diepte 2) They aren't meant to be shearling lined, they are meant to be wool slippers, which they are. They also have comfortable foot beds. Shearling leads to much sweatier feet, which is what OP is concerned with. I apologize for being unclear though: I meant the gold standard of wool slippers, and obviously if you are in the market for shearling slippers, there's a different gold standard.
[cwd0ndz] (score 4, diepte 0) I'm a huge fan of LL Beans [Wicked Good Slippers.](http://www.llbean.com/llb/shop/511926?&mkwid=sPknBjrcZ_dc&pcrid=75893931253&pkw=ll%20bean%20wicked%20good&pmt=e&qs=3091739_google&cvosrc=ppc.google.ll%20bean%20wicked%20good&cvo_crid=75893931253&Matchtype=e) As someone with gnarly, embarrassing foot odor, I just sniffed my 3 (?) year old pair - not bad at all. And they've lasted amazingly well! Still super warm and comfy and pretty darn BIFL. I see no need to buy new ones, but probably around the 8 to 10 year mark I might get a new pair. Can't recommend them enough.
[cwdfvbc] (score 3, diepte 4) Shearling itself wicks moisture, sure. It's wool! But the leather around it prevents air circulation, and there's only so much that wicking without air circulation can do. If it was shearling held in place with net, that absolutely it would breathe well. 

[The Sweet Home](http://thesweethome.com/reviews/best-slippers/) had an article about this.
[cwczykn] (score 3, diepte 0) Ugg slippers are wonderful.
[cwddwut] (score 2, diepte 1) Haflingers are definitely not the gold standard. None of their house shoes are shearling lined and they run 50%-100% more expensive than L.L.Bean's Wicked Good slipper line, despite Bean's slippers being objectively superior in every way.
[cwczsgr] (score 2, diepte 0) I have ugg slippers, and the first year I wore them without socks a lot. They ended up smelling.

Now u wear them with non cotton socks, and problem solved.
[cwdq1sh] (score 2, diepte 1) Good, wool socks are the answer.  They are warmer and more breathable than cotton (which will retain moisture).

Pair them with a cheap pair of [house sandals without a toe posts](http://g03.a.alicdn.com/kf/HTB1bIlqIFXXXXbIaXXXq6xXFXXXn/2015-Summer-House-Indoor-Antiskid-Cane-Rubber-Slippers-Bamboo-Leisure-Flat-With-Sandals-Sewing-Covered-Slides.jpg) (the part that can go between the big toe and the rest), and you're good to go.

You won't win any fashion awards, but your feet will be warm, dry, and you'll have grip.
[cwd58kl] (score 2, diepte 0) Cedar chips or tea bags
[cwdf2yj] (score 2, diepte 1) Thank you for this explanation.  Screw the haters.  You just helped this guy!
[cwdbo4r] (score 2, diepte 0) I love my gelrups, woolen slippers from Denmark. Best slippers I've owned.
[cwdcin6] (score 2, diepte 0) You can't go wrong with LL Bean's Wicked Slippers. They are wool so they will wick away moisture. Also, if your feet sweat you should look into getting a pedegg. After using one on my feet, they sweat and stink less.
[cwebkng] (score 2, diepte 0) Agree with the wool socks or booties.

Uniqlo makes sweat room shoes (basically just comfy indoor slippers) that are machine washable. I wash mine all the time, and a bit of bleach gets rid of any odor.

Also try exfoliating your feet with a foot file and regularly clean under your toenails. Dead skin cells building up anywhere on your body tend to stink up things.
[cwdfefo] (score 1, diepte 3) >Shearling leads to much sweatier feet

Genuine shearling wicks moisture, and very effectively at that.

edit: If your feet are damp in a pair of shearling slippers, then the shearling is synthetic.
[cwdh7p5] (score 1, diepte 5) It's a good article and I understand that logic would dictate even the thin yearling hide that makes up the outer on shearling slippers would be less breathable to some degree, but the reality is that the outer hide is still water-permeable and my own anecdotal experience with them has been that they breathe at such a pace that the interior of the slipper remains dry. I even wear shearling slippers in the summer around my house and without socks.

Either way, both options are going to be superior to the rest of the market. But I will stand by L.L.Bean's shearling slipper as the all around best, for my feet at least.

edit: I forgot to mention it, but I wear the L.L.Bean shearling slippers that are backless, the same design as the Haflingers they tested. The backless design makes both slippers much dryer than the Mocs that Sweet Home tested. So just to be clear, [these are the ones that I would rank at the top of the house shoe mountain](http://www.llbean.com/llb/shop/70638?feat=503380-GN3&page=men-s-wicked-good-scuffs-iii)
[cwdomwe] (score 1, diepte 2) Lots of reviews saying the construction has changed on all the Wicked Good line so I wouldn't rec these myself now. Seems they now have less wool inside and less support on the taller version.
[cwdv6ln] (score 1, diepte 3) I replaced a ~5 year old pair with a new pair late last year and there was no less pile in the lining.

Unless they've changed the construction of one of their best selling winter items at some point during mid 2015, and I'm not sure they actually have, I'm still recommending them for sure.
[cwguxid] (score 1, diepte 3) I think the L.L.Bean Wicked Good scuffs are the best slipper for winter to keep your feet warm & combat odor issues.

I think they are better at this task overall, and in particular the keeping feet warm aspect, than Haflingers while retaining the same resistance to odor.

I don't think I missed the point.
[cwd9fm3] (score 1, diepte 1) Not sure why you are getting devoted for getting to the root of the issue. Slippers arent going to solve a foot odor problem.
[cwdl8dt] (score 1, diepte 2) Yeah, I used to wash my feet and change my socks VERY often to avoid foot odor, but now that I just walk around barefoot more often, my feet are drier my feet smell wonderful.  Cheers!
[cwddpld] (score 1, diepte 0) You need real shearling lining to combat odor and provide warmth. Synthetics provide a prime environment for odor causing bacteria to form from fatty deposits left behind during wear.

L.L.Bean pretty much defines the real shearling-lined house shoe category. [Here's a link, and you can look up any of their "Wicked Good" slippers to find the style that you prefer](http://www.llbean.com/llb/shop/88422?page=wicked-good-slipper-venetian-mens).
[cwddwzk] (score 1, diepte 0) Just a side note, but Zinc Oxide will permanently cure your foot odor issues.  
  
Worked for me bigtime...  Look up "on your toes" on google
[cwdee4m] (score 1, diepte 0) I threw out my "nice" slippers because they made my feet sweat, despite keeping the indoor temp fairly low.

I wear wool socks (thin, medium, or thick) around the house and slip on boots when I take the dog out at night. Socks breath much better, are washable, and I adjust the thickness for comfort.
[cwdqq13] (score 1, diepte 0) Wash your feet more often.  I've had pretty horrible foot odor problems, and washing more frequently really cleared them up.  Try using an anti-bacterial soap on your feet as well.  The smell is all coming from the bacteria growing on your sweat.  The sweat will never go away, but you can at least carpet bomb the bacteria.

Oh also the LL Bean slippers are the best
[cwmnmem] (score 1, diepte 0) A tip for regular shoes but not shearling lined ones: put cinnamon in your shoes. Keeps your toes dry, and makes your feet smell good. But it will stain your socks or inside your shoes a bit. I use it in my sneakers and have since I was a teenager.
[cwguvzp] (score 0, diepte 2) You're missing the point
[cwdbmd0] (score 0, diepte 3) ...that also help with/mask foot odors...

There ain't no slippers like dat, son!
[cwdc5y9] (score 0, diepte 4) Except for all the comments above this one that are actually being helpful....
[cwcwna0] (score -2, diepte 0) Dearfoams makes a Huge  selection of  slippers, I couldn't  begin to narrow down. There's bound to be something that  fits your  criteria

=== THREAD 4ej4fu ===
SUBREDDIT: r/nursing
DATUM: 2016-04-13  SCORE: 14  REACTIES: 34
TITEL: Nurses of Reddit, let's talk about our feet...
POST (source_id=post):
I've tried everything...applying lotion before work...the little dremel tool for my calluses...a straight up cheese grater like file for them....pedicures weekly (expensive!)what do you do to keep your feet soft?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d20safr] (score 17, diepte 0) I gave up on soft feet years ago. I just keep 'em clean & the nails trimmed, file away the fungus, and just embrace my gnarled troll feet as gifts from the profession. You will never win the war with your nurse feet! NEVAAAARRRR
[d20lugi] (score 4, diepte 0) Besides having a nice set of shoes that provide a lot of support, I also wear compression socks with normal socks.
[d214ngb] (score 4, diepte 1) I have to second the Asian foot peel! I used Baby Foot (but you have to follow the directions in the top comment on Amazon). I got the recommendation from a beauty sub here on reddit, and it was very worth it. My feet peeled like a snake skin (gross) but the end result was the softest, smoothest feet I'd had in a decade.
[d20ob96] (score 3, diepte 1 OP) I also wear compression socks. Really keeps my legs fresh.
[d20oap2] (score 3, diepte 2 OP) I've tried this, can't sleep with socks on....makes my whole body hot.
[d23iigq] (score 3, diepte 3) Quite disgusting.  Nurses talk about the grossest stuff.
[d216own] (score 3, diepte 1) Freezer. The bacteria that causes a decent portion of the odor can't live at freezer temps. Downside is you end up with really cold shoes, so maybe not the night before you have to wear them again. I'd recommend putting them in a ziploc bag before putting them in the freezer though, dont want that nasty shoe bottom all over your freezer.
[d20nh4p] (score 2, diepte 0) Before you sleep, put vaseline in your feet then put socks on. You will see the difference when you wake up!
[d20pe35] (score 2, diepte 3) I don't like it either. But try the stuff even without the socks. And maybe with socks for a half  hour or something when you aren't working.
[d20qpga] (score 2, diepte 0) Wow! Are you wearing compression stockings that might help a little. Also consider consider taking baths with epsom salt. That may help. And try elevating your legs when you're not working. You may also want to consider trying more comfortable shoes.
[d20sqql] (score 2, diepte 0) Make sure your shoes fit your feet properly. If the shoes are loose in some areas your foot can move around causing callouses. This happened to me when I tried wearing nursing shoes from a uniform store. I switched to Nikes because that's what I've always used for running and my feet are much better (I have a wide toe and narrow heel). Shoe inserts may also help.
[d21a11i] (score 2, diepte 2) I just did baby foot for the first time like 2 weeks ago, it's amazing!
[d221s8a] (score 2, diepte 1) I followed the top comment on Youtube for Baby Feet. The first few days I thought the product garbage, no peeling or evidence of peeling.  I was actually at work when it started working.  I was walking and felt my foot slip ever so slightly.  I went to my break room and removed my shoe and sock, and a whole sheet of skin in my sock.  It was gross but so worth it.
[d211yji] (score 2, diepte 0) Crocs + socks seems to be working fine for me so far.
[d213qu3] (score 2, diepte 0) Trim nails. Surgical tape to high blister areas (learned this from an experienced ultramarathon runner). My co worker swears by Hoka One One shoes; I say go to a professional shoe fitter and get fitted. My local running store went so far as to get specially trained for shoe fittings for laborers who spend tons of time on their feet because a lot of nurses and paramedics and even machinists and such were going to their store. They do gait analysis and go way beyond "neutral, stability, etc" fitting.
[d21d2cf] (score 2, diepte 1) There are odor-removing sprays (I think they're meant to treat athletes foot) you can get in the supermarket. I keep it in my locker and spray it into my shoes after my shift. Works like a charm.
[d21gkns] (score 2, diepte 1) I mix a little spray bottle full of rubbing alcohol and tea tree oil and spray my shoes before and after work.
[d21i3l7] (score 2, diepte 0) This makes me appreciate the fact I'm sitting down most of the day. My feet are bad enough as is.
[d20nub0] (score 1, diepte 1) Or something like aquaphor, or "udderly smooth".
[d21eyqx] (score 1, diepte 4) That's what I do. I'm a damn icicle by nature but I can't sleep with socks on.
[d23175j] (score 1, diepte 5) I can't sleep with socks on because I sleep hot anyways, and I hate my toes being restricted.  I cut the toes off a pair of cheap socks and J can at least keep them on through half the night, if not all night, with the aquaphor.
[d20seo3] (score 1, diepte 0) O'Keefe's for feet! Look for it near the Gold Bond type medicated lotions. I've always had hard feet and after my recent pregnancy all the swelling and then un-swelling left me with cracked heels too, I use a pumice each time I shower and then out on the O'Keefe's and the cracks and hardness are totally gone!
[d20v69q] (score 1, diepte 0) I would suggest a few things: 

1) Try checking out [DHC skin care products](http://www.dhccare.com/?kwrd=DHC2&OrgID=1&gclid=CI324YT1iswCFYpbfgod0pAGGw) .. I recently bought [this lotion - "dry skin care cream"](http://www.dhccare.com/Dry-Skin-Care-Cream) .. a little expensive I guess, but I really like it. I also like the smell of it.  Check out the reviews on it. Also, you can call the company and request free samples and they will send them to you. They're really good about that.  All of their products are high quality. 

2) Aside from creams and lotions and stuff... Keep up with your pedicures. Maybe not weekly, but maybe q2wk, or monthly.  Remember that you deserve to treat yourself, regardless. 

3) At your own digression, you can take a [callus *razor*](http://www.drugstore.com/products/prod.asp?pid=347638&catid=325798&aid=338666&aparam=347638&kpid=347638&CAWELAID=120142990000057849&CAGPSPN=pla) and use it on your feet. It's not the grater .. but an actual razor. You can also use a regular razor (like the kind you would shave your legs with.. which I do on occasion. I use to go to a spa that used these, but I think it's now considered illegal so you probably wont find many spas doing this... If you do it yourself, first soak your feet in water to soften the callus and dead skin. Then use some [body oil](https://c4.staticflickr.com/4/3022/5762515235_7c97e48170.jpg) to rub on to your feet before using the razor to gently shave off the dead skin/callus. 

4) Good shoes. I personally really like Sketchers. The memory foam that they use is f'n glorious. Also... Good socks. 

5) Massage. Because like I said about the pedis, you deserve it. 

Our feet, our backs, and our dry ass skin are things we have to take care of.
[d213i6o] (score 1, diepte 0) It's sounds like you're on the right track. I do all of that as well but I also use a sugar scrub with Essential Oils after showering and tending to my feet, then put on some socks for a few hours. I shower at night so this works well for me. But, if you take a morning shower then you may want to try soaking your feet at night then trim and grate then sugar scrub and put on socks.
[d216b3y] (score 1, diepte 0) Mine are pretty smooth but all I do is exfoliate them in the shower and then apply lotion about 2-3x a day (valseline intensive care). 

My problem is with odor. My shoes and feet smell so bad at the end of my clinical shifts/work. Does anyone have tips or products for odor control? Since my clinical shoes are white i take them all apart after each rotation and bleach and wash them. Helps a bit but they still smell after a few wears.
[d21dsdk] (score 1, diepte 2) Thanks! I'll look into that
[d217ny3] (score 1, diepte 0) I put coconut oil all over my body... Seems to do the trick plus I'm finding I'm allergic to a lot of things now.
[d21bpag] (score 1, diepte 0) I pour foot powder into my socks before putting them on ugh. I used to have such nice feet.
[d21hoo8] (score 1, diepte 0) Always wear socks. No sandals. Invest in good shoes that are very comfortable to work in; when I work on units I wear sketchers with the memory foam/ yoga mat inserts, these have by far and away been the best shoes Ive found in the last 4 years. Wear socks all the time. Have I mentioned socks yet? But not super thick socks nice breathable cotton socks, that arent too thin like "dress socks." Also, just come to terms with not saving every callous from forming. I have some of the softest feet, but no matter what I do the bottom left side of my left foot always has a small little cracked spot. GL.
[d21l7n7] (score 1, diepte 0) I'm going to throw some input from the EMS side of things, but, I think the kind  of shoe matters. We wear boots that are meant to be worn for hours and for long extended periods of time. Some nurses (at least male nurses) have switched over and gotten them approved for use at our trauma center. I definitely recommend it. Some can be downright fashionable if you know where to look.
[d25t7x4] (score 1, diepte 1) Why straight across when clipping nails?
[d25ubrm] (score 1, diepte 3) Oh right. I should start doing that... Cause running around with sore toes sucks butt.
[d222hgc] (score 1, diepte 0) I don't have issues with my feet being dry or callousy, but my toenails are always giving me grief. I will just get rid of an ingrown toenail on one foot when another one pops up on my other big toe. Anyone else?

=== THREAD s60abp ===
SUBREDDIT: r/nursing
DATUM: 2022-01-17  SCORE: 3  REACTIES: 34
TITEL: Nurses of reddit, what shoes do you use?
POST (source_id=post):
Im not a nurse but I work in a care home and I think the characteristics are similar. My feet always hurt so much after 7 hours of work. What shoes do you use to make your feet comfortable during the work day?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ht0s82j] (score 7, diepte 0) New Balance Fresh Foams
[ht0skby] (score 7, diepte 0) Hoka
[ht0tqnp] (score 6, diepte 0) I have a few pairs, and I rotate em. This has been what has worked for me (I used to have pain and foot cramps after my shifts). I have a pair of NB fresh foams, hokas, UA HOVRS and cloves. Honestly, the fresh foams are really comfy. But I personally have to rotate!
[ht0szgi] (score 5, diepte 0) Merrell low top hiking shoes the most comfortable work shoes I’ve ever had. Now when they wear out I just go by another of the exact same shoe .
[ht17jh8] (score 5, diepte 0) Brooks Ghost
[ht1bmsp] (score 4, diepte 0) If you have a store that specializes in running, go there and see if they can give you an assessment regarding your foot shape and your arches.

What works for someone will not necessarily work for you.  There are different shoes for people who pronate, those who supinate, and those in between.  Varying widths too.

Good luck!
[ht1djxm] (score 3, diepte 1) I have 3 pair, I’m addicted!
[ht0v43m] (score 2, diepte 0) I have three pairs of NB fuelcell rebels v. 1. I got them because the outside edge flares out and I have severely sprained my ankle so many times that it is seriously unstable. But, they are super comfy and since there is now a version 2, I might need to change out
[ht0zba3] (score 2, diepte 2) I have sprained it before, in the past, multiple times. Everything is most likely torn/stretched. Never wearing these shoes!
[ht17gwg] (score 2, diepte 0) Altra
[ht1gyvl] (score 2, diepte 0) Cloves! Super comfy.

Also have a random pair of Nikes that I got at Marshall’s for $15. I had a foot injury at the end of 2021 that did a number on me. They are one of the few things I can wear comfortably (besides the Cloves).
[ht1sx7l] (score 2, diepte 0) Whatever you choose, replace at least every 6 months.  The internal support wears out before the outside looks worn.
[ht0ty8e] (score 1, diepte 1 OP) Thank you!
[ht0txwk] (score 1, diepte 1 OP) Thanks, I'll have a look!
[ht120hu] (score 1, diepte 1) Same! I’m on my 3rd pair
[ht0slbt] (score 1, diepte 0) Birkenstocks
[ht0txeg] (score 1, diepte 1 OP) Thank you!
[ht0tx3m] (score 1, diepte 1 OP) Thank you, I'll have a look!
[ht0twm6] (score 1, diepte 1 OP) Thank you, I will consider rotating!
[ht0w159] (score 1, diepte 1 OP) Do you mean you sprained your ankle while wearing them or you sprained it before and that's why you got them?
[ht0w13m] (score 1, diepte 0) I work night shift LTC now and sometimes I wear house shoes.
[ht14iyi] (score 1, diepte 0) Sketchers
[ht16fxs] (score 1, diepte 0) Alegria and Hoka
[ht1ewoq] (score 1, diepte 2) Funny. I currently have three as well and another two pair ordered. I like the 13 more than the newer 14.
[ht1kur1] (score 1, diepte 0) Hokas!!!
[ht1w1xu] (score 1, diepte 0) UA
[ht20xve] (score 1, diepte 0) Doc Martens
[ht21ecx] (score 1, diepte 0) Best shoes I’ve worn have been $120 or above. I’m a heavy set guy so they last about 8 months to a year (if I’m lucky) before my back and feet start hurting again. Anything Brooks is my choice but I’ve heard great things about Hoka, Sketchers (good on price), or buying nursing clogs. Never went the clog route so I can say anything about them.
[ht22pt8] (score 1, diepte 0) On my 3rd pair of hokas
[ht2asi8] (score 1, diepte 0) I alternate between Hoka Clifton, Brooks Glycerin and Altra Paradigm. Overall, the Altras are probably my favorite.
[ht2m8g4] (score 1, diepte 0) I wear Allbirds and replace the insoles after 6 months. Consider wearing a medium compression sock, also. If you have access to amazon, search for Dr. Motion. They are reasonably priced.
[ht2n95w] (score 1, diepte 0) Nike Free Run
[ht2srd2] (score 1, diepte 0) Love my new balance fresh foams.
[ht3kdcu] (score 1, diepte 0) Asics GT-1000s are my go to shoes

=== THREAD 5g80eo ===
SUBREDDIT: r/pharmacy
DATUM: 2016-12-03  SCORE: 0  REACTIES: 34
TITEL: Dear CVS RPh's, please dont drag your feet with Tricare transfers.
POST (source_id=post):
CVS lost tricare contract, walg picked it up.  lots of transfers, I know. please dont intentionally inhibit the process.  I was placed on hold for literally 20min (not exaggerating) before I hung up, called back and got placed on hold indefinitely again.  Sorry you're losing your patients, but I have nothing to do with it. lets be courteous to each other.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[daq84gf] (score 28, diepte 0) We're also transferring 30 other patients. We can't do it all at once. No one is going to intentionally put you off. We're incredible busy and it takes a long time to transfer entire profiles which is what a lot of people are trying to do. Only one RPH and five transfers at once? Guess what, you get put on hold. Hang up? You go back to the end of the line. Try and understand what hell this is playing with our workflow before you insinuate that and RPh at CVS is going to try and sabotage their patients' well being.

Edited for spelling.
[daq8tyo] (score 17, diepte 0) so far they've been pretty good with transferring things over to me, if you're on hold its because they're extremely busy. don't forget that cvs doesn't do pharmacist overlap unlike us, so its one pharmacist and a bunch of techs.
[daqeyln] (score 15, diepte 0) Psssst, hey everyone, all of us that work for chains are dealing with a whole heap of shit constantly. Can we like, not be dicks to each other on top of that?
[daqaaav] (score 13, diepte 2) Yeah no one cares about transferring prescriptions out of cvs other than it's just annoying to do entire profiles. No one's putting you on hold to punish you. You're being put on hold that long because they're busy. That happens sometimes. You either must be new to retail or have been incredibly lucky to have not experienced that before.
[daq8m2g] (score 12, diepte 0) Sooooo...a lot of Wags RPh's do this too. Not just CVS. We're both big retailers so obviously this change will take a long time on both ends.
I'm a wags rph so I know other pharmacists from Wags will put you on hold forever. (however I hate hearing the phone ring and pick up every phone call the moment I hear it ring and try to get the call over with ASAP)
[daqh0yr] (score 10, diepte 0) LOL at OP thinking the CVS pharmacist actually isn't just ridiculously busy and is consciously making them wait as if they actually give a single damn about Tricare transfers.

Sometimes that just happens.  Put the phone on speaker and multitask.
[daq9fsx] (score 9, diepte 0) ITT: guess who I work for.
[daqaghf] (score 9, diepte 0) Wow. What an ass. CVS isn't dragging their feet transferring scripts. No CVS pharmacist is getting a commission based on on how many Tricare scripts they can keep around for two days. Just like every other chain, they're swamped in new scripts, auto fills, short staffed, cut hours, and then profile transfers that take forever.
[daqcp52] (score 8, diepte 4) Fax with "urgent". Confirm fax 10 minutes later. Wait. They're obviously overwhelmed. The world doesn't revolve around you.
[daq9t97] (score 7, diepte 2) You really, really, really overestimate the amount of tech help we get. Did you think those posts were satire?
[darmu7m] (score 6, diepte 2) Worked at CVS for over a year. Overlap never happened in my district or the surrounding areas. Friends work for CVS in FL and AL no overlap. I've never heard of it. 

Shit I was alone, no tech, one Saturday and did 250 on my 12 hour shift. Of course those retards from corporate asked me why drive thru complaints rose. Don't miss Come Visit Satan one bit.
[darf4jm] (score 6, diepte 0) Lol I like how people think you're being an ass. Was I the only person whose DM told them to keep Walgreens on hold and hang up on them as much as possible ~3 years ago when they got ESI back and everyone transferred out? I wouldn't be surprised if this is happening now.
[daq9x2k] (score 5, diepte 0) It's shit like this that makes me glad my state allows me to do transfers.
[dar1zbz] (score 4, diepte 2) Wags also ignores its own people lol
[daqx0pb] (score 4, diepte 0) Have you tried asking for the transfers to be faxed?  Not all pharmacies/pharmacists will do that, but if I'm getting someone's whole profile then I always ask if the pharmacist would rather do a fax as opposed to a verbal transfer.

It always takes me forever to get a transfer from big chain pharmacies and it's because the pharmacists are hellishly busy.  There's no personal vendetta.
[dastvpk] (score 3, diepte 3) Everyone ignores everyone sometimes.  Yeah it sucks.  Deal with it.  /end thread
[darghae] (score 3, diepte 1) No overlap is store-by-store. Most CVSs have overlap, but if they're not busy enough to need it, then they don't.
[darwpap] (score 3, diepte 0) With the large quantity of unprofitable transfers, it is probably better for you to just have your doctor sent a new script to Walgreens.
[daquvqc] (score 2, diepte 1) Wags has caller ID and ignores us
[dartsyn] (score 2, diepte 3) Sounds like you worked in a shit area. I've worked at a store with three RPh's and 9 techs on at once haha

Granted, that store did 1k prescriptions a day, but don't assume CVS doesn't do overlap just because you never had it.
[das9zbq] (score 2, diepte 4) Yeah and the fact I have pretty large geographical areas that don't do overlap as examples. Weird how a lot of shit added together is still shit with three red letters stuck on top.

But yeah it's a bit moot cause I don't even do retail anymore and you're just a P2 so the world hasn't fully shit on you yet. Good luck with WAGs or CVS.
[dasa0vx] (score 2, diepte 4) Our District supervisor just gave us 2 hrs of pharmacist overlap on the Monday changeover - it's the been pretty big news around these parts
[dat7ktg] (score 2, diepte 1) Yeah...  the entire process needs to be retooled to free up RPh's time.
[daqlg3p] (score 2, diepte 0) Don't be a dick. Almost every CVS is notoriously understaffed for the amount of volume they do in my area. If it's not something you need right away, tell the tech what you want and tell them to have the pharmacist do it when they're not as busy or fax it over to you. Work smart, not like an asshat. Remember, there's another pharmacist on the other end of that line who is probably drowning in prescriptions just to keep shareholders happy. How would you like to be in that position?
[daufbgd] (score 2, diepte 1) Isn't there a law that says that lawful transfers must not be inhibited? That DM should be fired and prosecuted.
[davpa9a] (score 2, diepte 2) This is true. I don't think it was officially publicized anywhere but was told to us via a conference call. 

To be honest though it's not like it's hard to call your doctor and ask them to send a new script to the other pharmacy. If it is you should probably switch doctors because that person clearly doesn't care about you.
[dasw7lh] (score 2, diepte 0) Hanging up and calling again can work if you're on hold for 5-10 minutes and you suspect they've forgotten about you, but once you pass the 10 minute mark, I think it's pretty safe to assume they're insanely busy and calling back doesn't do jack? I don't 'inhibit the process' but I am not gonna lie that if the pharmacist has a flu shot to do, 3 waiters to verify, a person at consult, and a drug interaction question on line 4, I'm gonna direct the pharmacist towards all those other things first. It's not to say we won't get to you but a lot of other things take precedence.
[dat7n87] (score 2, diepte 0) It's not the hold time that bothers me. It's that there is zero acknowledgment.   Have a tech or cashier pick up the phone every 5 minutes or so to say "Sorry. We are very busy but I promise we didn't forget about you".
[dat96wc] (score 2, diepte 0) Depending on what store you call this is a short wait time. I've been on hold plenty of times for 40 mins at least when working retail and calling a CVS. This was BEFORE I said I needed a transfer, so it wasn't intentional (at least as far as I could tell). BTW, WAG isn't the only retail pharmacy that picked it up. TriCare is fair game for RA, Kroger, and Walmart now.
[dbgffj3] (score 1, diepte 2) Not in my district. I only know of 1 that has a few hours of overlap for the week.
[db00mwl] (score 1, diepte 0) I used to think the same thing before I started working for CVS inside Target. They don't do it on purpose, it's because their computer system is slow and hard to use and the store is crazy busy. Be patient - CVS is a hard job!
[db15jas] (score 0, diepte 0) Why would anyone be upset with the actual patients because their insurance company did something?

I work at cvs and I can assure you that no one cares. When it gets super busy sometimes no one can get the phone and sometimes people do get forgotten. It isn't intentional at all. I work at a couple of cvs stores and they're all understaffed with more hours being cut. When it's phone versus someone at the pick up area the phone loses.
[daq8t6o] (score -10, diepte 1 OP) you dont have to tell me about a pharmacy being busy.  as much time as it takes you to close it, it takes me twice as much to take it in.  Gonna be a while? ask to call back, ask to fax them over, just let us know.  Maybe mine was an isolated case, but theres no doubt in my mind it was done with malintent (I've had issues with transfers in the past with her).  I doubt you, even when busy, would leave someone on hold for 20 full minutes (phone shows the call duration).  point being, we're all stressed with this, lets be considerate of each other.
[daqath8] (score -10, diepte 3 OP) you silly

=== THREAD g3h5d1 ===
SUBREDDIT: r/pharmacy
DATUM: 2020-04-18  SCORE: 9  REACTIES: 34
TITEL: Looking for some good shoes. (Confessions of a shoe monster.)
POST (source_id=post):
I've been working in the pharmacy for about 2 years now and I can't for the life of me find a good pair of shoes to last. I'm wondering if I could get any recommendations. My feet have been killing me and the Nike shoes I've been wearing are already getting holes. I've run though 2 pairs of converse, some adidas, some Fila running shoes, and my current ones have lasted me about 5 or 6 months. At first I thought maybe I was using the wrong shoe size but after several opinions and even trying wide shoes they all last a about the same or less than 5ish months. Preferably something I can buy online as well seeing as every shoe store is closed. Maybe I just walk very violently? Maybe I have weird monster feet? Idk but recommendations appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fnrhsk7] (score 19, diepte 0) Ultraboost gang
[fnran1d] (score 11, diepte 0) I swear by Sketchers GoRun line with the "Goga Mat" insoles.  12 hour shift and my feet feel fine.

https://www.skechers.com/en-us/style/220001/skechers-gorun-fast-venger/bkor
[fnrcw6d] (score 7, diepte 0) Allbirds Wool Runners!
[fnrd9e5] (score 6, diepte 0) Adidas ultraboost
[fnrejd9] (score 6, diepte 0) Ghost 10

Mine have been solid for just over a year now. Almost time for a new pair though.
[fnrm1w4] (score 5, diepte 1) I can second this. Best shoes for those 14 hour shifts.
[fnryqhp] (score 4, diepte 2) You can get plain black ones, and I've never had a single person comment on how ugly mine are. Comfort is 1000x more important than aesthetics when you're standing for 12 hours a day
[fnrlmf6] (score 4, diepte 0) Brooks. I wear the ghost 12
[fnraixl] (score 3, diepte 0) ecco
[fnraeni] (score 2, diepte 0) Vionics have worked great for me.  Expensive but worth investing in high quality shoes if you are on your feet all day.  I don’t know if I would buy them without trying them on first though...
[fnvcvwo] (score 2, diepte 3) That attitude will ultimately lead you to wearing crocs
[fnsemug] (score 2, diepte 1) Second this! Allbirds are so comfy, I have the tree runners (women’s) and they are like wearing slippers
[fnrhkgr] (score 2, diepte 0) I got Vionics a month or so ago. Didn’t try them on just trusted they would fit. You do have to break them in but they’re the best shoes I’ve ever had for pharmacy. This fall makes 9 years for me.
[fnrm4xf] (score 1, diepte 1) Those shoes may be  comfortable, but they are so ugly that I'd be embarassed to wear them.
[fns9zjd] (score 1, diepte 2) They are, but IDGAF.  Feet do not hurt.
[fo24t5y] (score 1, diepte 3 OP) Decided to give these a whirl. In all honesty I could not give a single fuck about the appearance so long as they do what I need them to. Thanks for the suggestion!
[fnt1el1] (score 1, diepte 1) I grabbed a pair of these for myself at Christmas. Oh. My. Gosh, they're so comfortable! I used to get really bad spasms in my hip, too, because of the way I stood with my old shoes, and that's completely gone away. I don't even have to take the muscle relaxants my GP prescribed anymore!
[fo6g19u] (score 1, diepte 1) These rock
[fnrgbe5] (score 1, diepte 0) Cole haan loafers! Super comfy and they look decent with the slacks I wear.
[fnrj02a] (score 1, diepte 0) I use Redwings work boots, with some superfeet insoles. My ankles sort of suck so I need that extra support from the boots; and it helps they're sort of made to be worn through long days on ones feet.
[fnrjvsy] (score 1, diepte 0) NB 928s were gamechangers for me.
[fo6g1tn] (score 1, diepte 1) These rock
[fns3gdh] (score 1, diepte 0) I wear dansko or Algeria. Both have lasted me about a year to year and a a half before they break down.
[fns4cl6] (score 1, diepte 0) Nike Roshe got me through many a 13hr day
[fns6x6v] (score 1, diepte 0) I’m a big fan of Ecco.  Great combination of cushion and support.
[fns7312] (score 1, diepte 0) Columbia Fairbanks low
[fnsa1hz] (score 1, diepte 0) Cole Haan zero grand shoes. Wear them every day without exception and I don’t hurt after 10 hours. They look professional and have soles that are equivalent to running shoes. They are as light as running shoes as well. They are expensive but a pair lasts a year and it’s your health and you’re using them most days of the week.
[fnsd3vv] (score 1, diepte 0) I love nurse mates. They can be purchased from Zappos.com. Personally for me they have been the only thing to help my plantar fasciitis, bone spurs and a stress fracture in my feet while working long hours
[fnsi8xf] (score 1, diepte 0) Merrell jungle Mocs with compression stockings.  The only way to go
[fnuk3ci] (score 1, diepte 0) I tried everything. I have very bad plantar fasciitis. A friend recommended Z-Coil. I wear them with diabetic, bamboo compression socks. They look kinda funny, but man, are they comfortable. They're a game changer. Expensive, but worth every penny. I love them.
[fnv6pue] (score 1, diepte 0) Gotta step up your game!


https://m.shop.nordstrom.com/s/santoni-fremont-double-monk-strap-shoe-men/5650978/full?origin=coordinating-5650978-0-2-MOBI_FTR-recbot-recently_viewed_hybrid_snowplow_v1&recs_placement=MOBI_FTR&recs_strategy=recently_viewed_hybrid_snowplow_v1&recs_source=recbot&recs_page_type=category&recs_seed=0&color=TAN%20LEATHER
[fnxf1yt] (score 1, diepte 0) look, I know they're not stylish but honestly, new balances have always been comfortable for me.
[fo6g0ld] (score 1, diepte 0) Brooks adrenaline
[fnsi5zg] (score -2, diepte 0) Just look for some cheap clogs at jcpenney

=== THREAD tjzy8l ===
SUBREDDIT: r/cna
DATUM: 2022-03-22  SCORE: 24  REACTIES: 34
TITEL: Let's talk shoes because my feet are throbbing! What's a good brand of shoe to buy?
POST (source_id=post):
Omg I just got off work and my feet are just hot pulsating shooting pain. It hurts to move anything on them. I bought a descent pair of nurse shoes (Savvy, I think) but my toes cramp from the pain still. It's not as bad as wearing off brand Crocs but it's still horrible. I work 8 hour shifts and I'm mostly on my feet.

Edited to add: I woke up to so many great suggestions! Thank you. I'll reply later this evening.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i1nofp4] (score 25, diepte 0) Buy compression stockings. Saved my feet on long shifts
[i1o1dgi] (score 18, diepte 0) HOKAS! They’re not cheap but I’ll never wear anything else to work. I loooooove my Bondi 7s!
[i1nbvtj] (score 7, diepte 0) I wear sneakers. Some of my favorite bands are Asics, Skechers and New Balance. Skechers are very plush, have really good cushioning. All have nice arch support and are breathable. Make sure that your socks are breathable too. Consider getting diabetic socks; you can buy those at Walmart or pretty much anywhere. If possible look into some cooling inserts. The gel is nice on the feet. Consider being fitted by a real shoe store and maybe go wide if you don't already. Btw, you will go through your work shoes quickly; as they need to be washed more often. Good luck and hope you find what you're looking for.
[i1o1v0g] (score 7, diepte 0) brooks and compression socks. I'm on 12's constantly going and it saves my feet and legs. I also want to touch on something else that's very important: physical fitness. Perhaps join a gym, strengthen your legs. DO CARDIO! It will make a difference, trust me.
[i1odgoc] (score 6, diepte 0) Brooks tennis shoes are the best in my opinion
[i1okwgn] (score 6, diepte 0) Whatever shoe you do get, make sure there is enough room in the toe box. Your feet can swell during a shift and having them rub up against the shoe all shift hurts! I wear compression sleeves and regular socks. They save my legs.
[i1o6q7p] (score 4, diepte 0) ommmg I used to wear off brand crocs too!! I switched to Brooks sneakers and have absolutely LOVED them!
[i1oqeui] (score 3, diepte 1) I got a pair of ASICS in middle school and literally wore them up until last year because the bottom has completely disappeared. Over ten years, and those things were ABUSED
[i1ox0h9] (score 3, diepte 1) I second this. I used to swap them out yearly from how much I was on them. Also, find out how your feet are shaped and get appropriate insoles to go with them. Dr. Scholl's foot mapping thing has been a foot saver. And as u/Sparkinson01 mentioned, compression socks. They are now widely available in cute patterns so you can avoid the sort of fugly basic ones. 

When at home, I recommend rolling a tennis ball under your foot while you're playing games, watching tv, etc. The shooting pain, if located on the bottom of the foot, may be the beginning signs of plantar fasciitis, which is exceedingly common. The tennis ball helps with that.
[i1pbwyn] (score 3, diepte 0) I wore Adidas Ultra Boosts today to work and my feet have literally never felt better after a shift. On Clouds are my second favorite and Hokas third.
[i1q5k4z] (score 3, diepte 0) Alegria. Great shoes. About $150. Best shoes I ever owned. Nike are the worse shoes ever for work. I don't know how people wear them.
[i1qb592] (score 3, diepte 0) I love my Nike air Pegasus sneakers. I have a very highly arch so most sneakers don’t give me enough support.
[i1qgcwl] (score 2, diepte 1) +1 for New Balance sneaks. Downside is the newer shoes may have issues with sole delamination (easy enough to fix - tube of Shoe Goo, apply liberally, let cure and away you go) depending on where it was made. Upside - for me (I have duck feet) they're about as close to a "plug & play" shoe as I've found. Fresh out of the box I can slap on a pair and go for a 5 mile walk without blisters or foot fatigue. Sock-wise, I've switched over to compression socks, primarily because of BLE edema (what can I say, I'm old) when working the floor. YMMV, but taking good care of your feet (and the rest of you) in this line of work is essential.
[i1nhano] (score 2, diepte 0) If I sit for more than. 5min ti chart and have to get up I feel like my legs are gonna fall off. I wear asics
[i1nzwig] (score 2, diepte 0) I had the same problem when I first started. A new pair of Asics and a pack of compression socks (knee length) have made all the difference! They even have some socks out there with really cute designs on them like heart beats or stethoscopes, haha.
[i1q14cl] (score 2, diepte 2) Runs one size small so order up!
[i1o2npk] (score 2, diepte 0) I'm a huge fan of Crocs but I also have a pair of Adidas that has been comfy for 8 to 12 hour shifts. I also recommend compression stockings!!!
[i1pyz7e] (score 2, diepte 1) How does Brooks run compared to other shoes?
[i1okfd5] (score 2, diepte 0) Everyone in my country reccomends Peter Legwood shoes. I just bought them today so I can't really reccomend them myself, but they seem good :)
[i1p8shs] (score 2, diepte 0) I’ve got a pair of Saucony ISO Rides that have lasted me a few years now! I know some co workers that love their Hokas as well, might be what I get next ✌️
[i1qqa8d] (score 2, diepte 0) I went to Happy Feet. They do a diagnostic test on your feet. Turns out I have a high arch. Depending on your needs, they’ll find the perfect shoes and some insoles to go with them. My shoes are not fashionable, but it’s like walking on air.
[i1tawf9] (score 2, diepte 1 OP) Is that a store? Or something else? I'd be interested to know if I have any foot issues.
[i1tc4m2] (score 2, diepte 2) It’s a store!
[i1rblm3] (score 2, diepte 0) I am 100 , no 1 million percent pro HOKA, I use the Clifton 6 they are a bit older but I sware by them and won’t wear any other shoes, I’m in the medical field and on my feet all day long as well as Uber eats as a side hustle, they are worth every cent and honestly if you want to save I get mine on eBay especially since mine are an older model!!!! ❤️🌺
[i1s47xx] (score 2, diepte 0) I like sketches or the ankle high xtra tiffs. Compression socks and insoles are also your best friends
[i28b30z] (score 2, diepte 0) I have hokas. Make sure to waterproof them!
[i1pbzrx] (score 1, diepte 1) I use the Arahi 5 and 6. Love them! I have narrow feet that overpronate so the stabilizing factor is great for me. I also like the Gaviota because it is more cushiony yet still stabilizing.
[i1pz17i] (score 1, diepte 1) How does Brooks run compared to other shoes?
[i1q172b] (score 1, diepte 3) Thank you!
[i1q04lq] (score 1, diepte 2) My feet never hurt when I go home even after being here all day. I haven’t even tried other ones
[i1nxr19] (score 0, diepte 0) Danskos with conpression socks do it for me

=== THREAD ish1si ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2020-09-14  SCORE: 9  REACTIES: 34
TITEL: What’s your go to trick for sore ass feet?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[g57p27v] (score 23, diepte 0) Better shoes.
[g57wmow] (score 12, diepte 1) + insoles
[g57pp0q] (score 10, diepte 0) If I want REALLY sore feet, I go with four doubles, followed by two clopens then Sunday Brunch.

 Never fucking fails to make your feet feel like you have had your bare feet restrained and then beaten with a cane for a hundred Strokes. 10/10 wouldn't recommend.

On a serious note, get some better shoes. I love my Birkies with the cork insoles.
[g57sdp0] (score 10, diepte 0) Hi. Please make sure you have proper footwear. Many people in the service industry underestimate this. I've been a server for a number of years and I made the huge mistake of neglecting proper footwear, and it was costly. Literally and figurately. As a result, after wearing Vans for 3 months while working full time, I developed extremely painful inflammation in my sacroiliac joints in my lower back. I couldn't stand or walk for more than 10 minutes without needing to sit down. It was horrible. Many physio and chiropractic sessions later, along with $400 shoe inserts, I will likely be prone to inflammation in my lower back for the rest of my life if I'm not careful as to avoid a flare up. Oh and I'm 21, and this happened when I was 19. So... Don't think you're invincible because you're young. Invest in your feet!
[g57w6ny] (score 5, diepte 0) Save the cardboard tube from plastic wrap.  Roll your foot back and forth over it.  Balls work but I found they would shoot out from under my foot.
[g58cprp] (score 4, diepte 3) Spend the time and money to get custom ones made for your feet, worlds better than the standard "over the counter" ones.
[g581c2r] (score 3, diepte 2) All of the above.
I also prefer wearing a Chelsea style work boot. My blundstones have lasted 2 years plus they are lightweight, waterproof up to 2 inches, great traction, and provide ankle support.
[g57uwfk] (score 3, diepte 0) Raise your legs above your chest level when you sleep at night and put ice packs
[g57ypbn] (score 3, diepte 0) Good shoes, and golf balls. Roll out your feet.
[g57oxog] (score 2, diepte 0) Tennis balls.
[g57pdek] (score 2, diepte 1 OP) Tennis balls?
[g57qdwr] (score 2, diepte 2) Yea stand on them and massage your feet works great.
[g57rho9] (score 2, diepte 4) My actual favorite is using the bar footrest after service.
[g5fchec] (score 2, diepte 3) super feet have a good selection..They're cheaper than custom ones but still have a lot of styles for different feet
[g58gjg9] (score 2, diepte 1) Former mechanic here (cement floors 95% of the time). Problems in your feet will also transmit up into the rest of your body. Absolutely get orthotics.
[g5ar1uz] (score 2, diepte 0) when you come home from work, take a power nap. lay on the floor, put your feet and knees up on the bed (90° angle), arms above your head, pillow/blanket underneath your head for comfort. this gets all the blood out of your lower extremities and circulating in your shoulders/upper torso/brain where it hasn't been able to get to all day because you've been on your feet. putting your feet in an ice bath also works wonders. there's a cosmetic company called Origins that makes a product called Leg Lifts and it's a little pricey but it's essentially mentholated lotion that makes your skin tingly and relieves tension in your muscles. i did all three of these when i was an assistant pastry chef at a very well regarded Portland restaurant, and my shifts were 10+ hours long with no breaks, constantly going up and down stairs, etc.
[g57r9t5] (score 1, diepte 3) This, or if you can, just rolling them along the sole while sitting, and moving up to a golf ball/baseball/softball
[g582oaz] (score 1, diepte 4) if you really want to make yourself pay for your sins use a lacrosse ball
[g5bj958] (score 1, diepte 2) Ping pong balls?
I thought you said King Kong balls.
[g586q1a] (score 1, diepte 2) Any recommendations on insoles? Brand at least?
[g58e0nf] (score 1, diepte 4) Fair enough. How much damage should I expect price wise?
[g58mqo7] (score 1, diepte 3) I use dr Shultz, working 60 hours between two jobs and my feet are only semi sore all the time
[g5b9nah] (score 1, diepte 4) Thanks!
[g5fcsnz] (score 1, diepte 4) Hey thanks man! Sincerely appreciated
[g5fdb0c] (score 1, diepte 5) Im a fan of good insoles and  cheaper shoes  ..these days I'm wearing Treadsafe Vans knockoffs from Walmart.. they actually have very good nonslip soles  ..they only last 6-10 months but they're only $22  ..and I've got old tired feet ( 35 years in )
[g58rn8n] (score 1, diepte 1) Memory foam
[g58e609] (score 1, diepte 0) Spending ten minutes with my legs up against a wall, feet in the air to reduce swelling. That and compression socks/runners compression calf tights.
[g58eptt] (score 1, diepte 0) Like others have said, invest in a good pair of custom orthotics. It will cost a good $250+ but will save your feet AND body in the long run. Also, compression socks. As for when you get home, doing the yoga pose- legs up the wall- is a great way to recalibrate. Epsom salt soaks/baths for you feet and/or body are also very beneficial. Take care of your body and your body will take care of you.
[g58ndyv] (score 1, diepte 0) Put bottles of water in the fridge and after work roll your feet over them. The grooves kinda massage with the cool water.
[g58pztm] (score 1, diepte 0) As others have said, investing in high quality shoes will make a world of difference. I also ice my feet on particularly bad days, and do an epsom salt soak about once a week, or as needed.
[g58t1rw] (score 1, diepte 0) The day I decided to get good shoes, that worked for me, changed my life. Seriously, you’re on your feet all day. Doesn’t it make sense to have really good shoes?
[g58ygvo] (score 1, diepte 0) Find a podiatrist who can make custom inserts for your shoes.  Good shoes are important too.  I like Red Wings & Dr. Martin makes good work boots
[g5bpqdx] (score 1, diepte 0) I would add wool socks like darn tough or smartwool they keep your feet cool and dry in the summer and warm in the winter
[g585msc] (score -1, diepte 0) Run more.

