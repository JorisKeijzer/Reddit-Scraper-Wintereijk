# Label-batch batch_0244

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
Schrijf het resultaat naar `batch_0244.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: w03u9r, 1mvohtx, oe8p6l, vf9vf9, 1wsvq92, 18hjgin).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD w03u9r ===
SUBREDDIT: r/cna
DATUM: 2022-07-16  SCORE: 50  REACTIES: 46
TITEL: New CNA here and holy sh*t do my feet ache.
POST (source_id=post):
Shoot me all of the advice! shoes, inserts, stretches. All of it! The poop and throw up isn’t even my biggest complaint, it’s my feet.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[igcdg0m] (score 42, diepte 0) Compression socks for sure. I have sockwell brand- they’re pricey but much better quality than the cheaper thin nylon ones
[igc5wwn] (score 26, diepte 0) I use hoka brand. Also brooks. I think it’s important to switch shows every other day and whatnot! They are so comfy but super expensive. But, worth it as I work 12+ hours. I’m looking into buying “on cloud” brand bc my coworkers swear by them too!

Also, when done with work… take an Epsom salt bath for feet!!!!
[igcfewf] (score 12, diepte 0) i third compression socks!!!
[igcgrki] (score 9, diepte 1) I live in the On Cloudflows. They’re so comfortable. I use them as my running shoe, so I bought an extra pair for work. I had issues with my feet hurting in Brooks and Hokas always gave me blisters. I’ve had no issues with the On Running brand.
[igchq7g] (score 9, diepte 0) You can also customize your shoes with an insert. I have a couple inserts I rotate because I only have one pair of work shoes. We have to use a specific non-slip kind of shoe and they are expensive. On longer shifts I also bring a second pair of socks and do a sock change half way thru the shift. At home I have a small roller or ball and roll my foot on it for a few minutes after I shower.
[igc9c33] (score 8, diepte 0) Crocs 🫣🫣 I know this is hit or miss and even some places won’t allow them but I SWEAR by them. I’ll work 16+ hour shifts and my feet won’t even feel it. I thought maybe I had gotten used to the work so I switched to tennis shoes for a shift bc they’re cuter and I swear my feet were bleeding at the end.
[igci21d] (score 7, diepte 0) I swear by compression socks! When I first started as a CNA, I wore pumas but now I just wear hey dudes! I love em!
[igcjspf] (score 7, diepte 0) Hoka brand shoes (I love my Bondi SR + waterproof) and compression socks (I like bombas)
[igc8tfn] (score 6, diepte 0) Good quality compression socks seem to also go a long way.
[igcgfxj] (score 6, diepte 0) Do compression socks help with chronic knee pain?
[igcbgu5] (score 5, diepte 1) Compression socks all the way. Your shoes don't matter as much when you wear compression socks.
[igcljs4] (score 5, diepte 1) No, you need a shoe with more stability (per my PT’s recommendations)
[igd3xhg] (score 4, diepte 0) Advice: don't lift patients off the floor without a lift. Screw any nurse or tech that tries to force you to physically pick them up. Your body will thank you.
[igcnst8] (score 3, diepte 0) I wear Hoka Bondi 7 and Clifton 8. I also wear compression socks.
[igfkqwk] (score 2, diepte 2) Same here! I have a pair of $130+ Hoka Bondi just taking up space in my closet because they caused massive heel pain. I’m on my second pair of On Clouds and I will never go back.
[igddllz] (score 2, diepte 1) Depending on the nature of your pain/injury, you might want to consider a knee brace. I don't have chronic pain, but I had some age-related achiness. Just been using a cheap brace I got at target and it's been working fairly well.
[igcmdad] (score 2, diepte 0) My knees ache too. Compression socks and hot bathes help
[igcntp2] (score 2, diepte 0) Absolutely Oofos clogs.
[igcpkt9] (score 2, diepte 0) Switch shoes at lunch! Doing half of a shift in supportive athletic shoes — and then switching to clogs — helped my feet a ton.
[igcqou2] (score 2, diepte 0) I have zero leg or foot pain after switching to Altras! If you’re used to something like a Hoka that has a higher heel it can take some getting used to for your Achilles to stretch. I highly recommend them.
[igf8xfg] (score 2, diepte 0) If you like wearing jogger scrubs like me, get compression sleeves on Amazon! They go from your ankle to your knee and work wonders :) and you can’t even see them
[igo213a] (score 1, diepte 1) I second crocs, I believe it’s because their wide toe box allows your feet to remain in the natural position instead of crammed together. Better balance!
[igcm47f] (score 1, diepte 0) Compression socks, good NON SLIP shoes.
[igd3j5b] (score 1, diepte 0) Compression socks.
[igd9bfm] (score 1, diepte 0) I recommend adidas ultra boost your feet will be great full or clove shoes comfy and waterproof
[igdnhx0] (score 1, diepte 0) Compression socks and Brooks are what keep my feet from hurting
[igdo4eh] (score 1, diepte 0) I'm just gonna say the same as a lot of comments here. Compression socks and good shoes. I personally wear Nike and even if they don't do it all of for me, they are still amazing. I would also recommend stretching whilst at work, standing up, with standing on your toes and then your heals for a few seconds at the time and repeat it for a few times (don't know what the exercise is called in English, sorry). That's one thing I learnt when I got into nursing. Good luck!!
[igduzuq] (score 1, diepte 0) On Clouds, Hokas, and compression socks! They will save your life!
[igdya15] (score 1, diepte 0) Compression socks
[ige5008] (score 1, diepte 0) I use sketchers airwalkers. They have memory foam, and are amazing for keeping feet comfy even through a 12 hour shift. The only complaint I have is that memory foam absorbs odors like no other, and the shoes will REEK if you get them wet ( as tends to happen during showers) and then spend the rest of the shift in them. They're best paired with a healthy dose of foot powder/odor eaters. I haven't had achy feet in years.
[ige5r1a] (score 1, diepte 0) Compression socks! And shoes a half to whole size bigger!
[igejbpy] (score 1, diepte 0) Compression socks for sure. I also went to a shoe store near me and got fitted! I stand by ASICS sneakers they’re so supportive!!
[igekpqe] (score 1, diepte 0) Omg did I make this post. I just started this week and spent all day after work yelling about how my feet hurt…
[igelxqt] (score 1, diepte 0) definitely compression socks. brooks are goven a lot of hype but it was absolutely torture trying to break mine in !!
[igeu1pt] (score 1, diepte 0) Compression socks and Birkenstocks, I live and die by them!! Some people don’t like them, and they’re ugly. Get either the Tokyo or Boston for the non slip.
[igeys55] (score 1, diepte 0) Yup compression socks. Also suggest if you have the time and funds to go to a podiatrist and get the fancy insoles made specifically for you. 

Best $100 I’ve ever spent.
[igfjh98] (score 1, diepte 0) definitely compression socks and a good pair of shoes. I have some brooks and asics. I switch them and wear a different pair each day . i heard that helps. My feet never hurt but damn it my legs are sore sometimes. I take a bath with Epsom salt if it gets too bad.
[igfpvgn] (score 1, diepte 0) Memory foam crocs changed my working life!! So supportive and let your feet breathe too 😂
[igg4wzx] (score 1, diepte 0) hokas and compression socks 💯
[igh1xba] (score 1, diepte 0) Compression socks are just as important as shoes in my opinion! I like the comrad ones
[igd7dy0] (score 0, diepte 0) Nike shoes, highly recommend it

=== THREAD 1mvohtx ===
SUBREDDIT: r/Chefit
DATUM: 2025-08-20  SCORE: 0  REACTIES: 46
TITEL: Which shoes to get- Bistro Clog or On The Clock Clog
POST (source_id=post):
Debating between getting the crocs Work On The Clock non slip clogs or the croc Bistro clogs. I have super flat feet and my heels tend to take a beating after a long day. I use the Dr. Scholl’s work inserts right now and they are okay, just like I mentioned before, my heels are in rough shape after a couple of long consecutive days. Any advice would be greatly appreciated!:)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n9rn0yk] (score 16, diepte 0) So I got my bistro Crocs probably a year and a half ago. I really enjoyed them at first but at this point they are destroying my feet. They have zero arch support and the non slip tread is straight up falling off. My feet and knees are killing me at the end of every shift.

It was a good experiment considering that I didn't want to spend a bunch of money on Birkenstocks at the time and the Crocs were a cheap alternative, but I seriously recommend just spending a bit more now for an ergonomic shoe that won't fuck you up in the long run.
[n9ryv72] (score 8, diepte 0) Bistros for me. I’ve been wearing them for about 10 years now. I’ve become a little evangelical about them.
Each pair lasts a couple of years, then chuck em.
Still works out cheaper than Birkenstocks. 
Birks are really overrated for the price imho.
[n9rm40z] (score 6, diepte 0) ¿porque no los dos?
[n9rlpq1] (score 4, diepte 0) I was gonna get the bistro ones but someone mentioned getting stock in their shoes and… yeah, I’m alright. I don’t need wet socks all day or burns
[n9sia6t] (score 4, diepte 1) I’ve had mine for going on five years. Is this why I have plantar fasciitis?
[n9sweu7] (score 3, diepte 2) Yes. I had it and it went away on its own, but I guarantee it was from the Crocs.

Which I still wear the cheap ones that my company buys for me lol
[n9smq0u] (score 3, diepte 2) hate my crocs
[n9rz2t6] (score 3, diepte 0) I personally found the On The Clock way more comfortable for 10-12 hour shifts.
[n9s25lw] (score 2, diepte 1) Yep, I got fish poaching liquid into mine and a 2nd degree burn on my foot cause I had to focus on plating and not throwing the fucking fish lol.
[n9thm2g] (score 2, diepte 1) Yeah but you can kick em off real quick if you accidentally splash kettle water in them. No burns for me. My old sketchers/SFCs would have just held the boiling water against my foot.
[n9rmkoe] (score 2, diepte 0) I'd go bistro.  Your feet are going to sweat like crazy in the other ones.
[na2ncor] (score 2, diepte 5) Same. I had it go away for a span of time. Rehab for a year and’s I forgot about it. Back into the force a few months in, I forget my heel has a railroad spike in it and had for six years
[n9skj1b] (score 2, diepte 1 OP) which birkenstocks are you thinking of? i’m new to work shoes as i usually use buy the cheap ones from walmart but i want to get ones that will last and help lol
[n9uh15e] (score 2, diepte 2) I like the non slip kitchen birks. Hadley and Bennet has some Vans I also enjoy, the vans wore a bit faster than the Birkenstock Clogs
[n9rq6a6] (score 2, diepte 0) I've worn Bistros forever, and I cut little vents in the sides with an exacto knife so my feet stay dry.
[n9rsxgz] (score 2, diepte 0) I've been buying bistros since they first came on the market and just bought a pair of on the clocks as my newest pair of clogs. 

They BOTH get super sweaty. 

I prefer the on the clocks for comfort, the removable insoles are great. 

Your feet will have more "wiggle room" in the bistros.
[n9s1y58] (score 2, diepte 0) I got the on the clock clogs maybe two years ago. They were fine until the fabric backing on the inserts began to peel away and now the inserts bunch up under my toes. I should probably just get some new inserts but uhhhhh I want a whole new pair of something else, maybe the Mise shoes.
[n9s28vz] (score 2, diepte 0) That's a toughie chef. Both good options
[n9sfo7h] (score 2, diepte 0) Neither. They are so unsafe. Get a proper shoe. I swear by my keens.
[n9smug2] (score 2, diepte 2) There’s a ton of utility keens options. I have one with a composite toe, protective but also lightweight.
[n9sn3q2] (score 2, diepte 1) would love to know which pair of shoes from keens
[n9t0wov] (score 2, diepte 3) thanks! i hate my bistros
[n9sknaw] (score 2, diepte 0) All the plastic/rubber clogs break in me quick.  I’d recommend the leather ones by Keen
[n9sw6bk] (score 2, diepte 0) Cross bistro can't really go wrong
[n9t0w6h] (score 2, diepte 0) I had the bistros and I used a Dr sholls insole. Wasn’t horrible but wasn’t great. My co worker had Birkenstocks with insoles also.  But he said his were amazing
[n9tbjhr] (score 2, diepte 0) I personally like the on the clocks, I know many people prefer the bistros though. I think it’s to each his own
[n9trlmg] (score 2, diepte 0) Dansko or sanitas?
[n9ua031] (score 2, diepte 0) Neither the crocs bistro pro with orange inside. More arch support.
[n9yae1z] (score 1, diepte 2) Clearly the only decision we’re left with is to get high heels
[n9rme59] (score 1, diepte 0) I like the bistro clog because my achilles gets rubbed a lot on shoes, so its nice to be able to choose if you want the back strap. I have a higher arch so not sure what would help for you. Hope that helps
[n9sabds] (score 1, diepte 1) Add some good insoles and maybe some compression socks. Made a world of difference for me.
[n9w6rf3] (score 1, diepte 3) Hm. Any idea what did the trick?
[na1u182] (score 1, diepte 4) I wish I knew. Sometimes if I schedule the doctors appointment, the symptom goes away…I wonder if that’s what happened.

I know I didn’t do anything differently bc I never do lol
[n9uonye] (score 1, diepte 2) Probably, I have it too lol
[n9sx24m] (score 1, diepte 2) Birkenstocks are overrated, I’ve had two different types and neither lasted more than 3 months in a busy kitchen. I swear by Abeba, they come in all price ranges but a top price pair for £90 will have steel toe, gel inner for comfort, great anti slip and a tread that will literally be the same in 3 years as they were when you first bought them, Highly recommend.
[n9tp25e] (score 1, diepte 3 OP) did you just get the classic model with the heel strap or something else?
[n9ur2sa] (score 1, diepte 4) Heel strap
[n9us8vs] (score 1, diepte 5) Abeba Anatom Protective Clog the ones I use and are available in Russums if you’re Uk based
[n9up2y2] (score 1, diepte 2) I've had the super Birkis in the past and they lasted a very long time, there are a ton of different insole options as well which I recommend. The stock cork insoles are good because your feet will form to them but they do tend to wear through pretty quick. I had a two piece arch support insole at one point and they were fantastic.
[n9rpc0v] (score 1, diepte 0) Neither. Personally wouldn’t buy a 
non-asjustable shoe.
[n9skp30] (score 1, diepte 1 OP) what would you recommend then?
[n9sa0ag] (score 1, diepte 0) I love the Bistro Clog!
[n9skv3y] (score 1, diepte 1 OP) which keen model?
[n9sn2b9] (score 1, diepte 3) [keens](https://a.co/d/7qA9rbz)
[n9sy5ib] (score 1, diepte 2) I linked
[n9syegl] (score 1, diepte 2) I posted the link. I’m female, and have a women’s model, but there are a wide variety of keens utility shoes for all genders.
[n9umu5y] (score 1, diepte 0) Highly recommend the Bistro Pro Literide
[n9w1jq3] (score 1, diepte 0) I don’t want to be the guy that hates on both options you presented, but I would highly recommend just paying the extra and getting the Birkenstock clogs. They are durable, supportive, and your back and knees will thank you for it. 

If you’re dead set on one of these, or if birkies are too expensive, then I would get the full clog. It will be more supportive and durable overall.
[na4race] (score 1, diepte 0) some places require closed back shoes, so I'd vote for option 2 unless you are very certain you are going to be working for the next year or two at places that don't require them.

=== THREAD oe8p6l ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2021-07-05  SCORE: 21  REACTIES: 46
TITEL: Any shoe recommendations for plantar fasciitis/foot pain?
POST (source_id=post):
Hey all, I’ve been dealing with plantar fasciitis for the past month since I started serving again. Podiatrist gave me orthotics which are helping but I still think I need more support from a sturdy, comfortable shoe. What do you guys recommend?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h44vym6] (score 10, diepte 0) Freeze a water bottle full of water ( disposable plastic type) and roll it under your foot while frozen. It 100% worked for me.
[h455805] (score 8, diepte 0) Place your barefoot toes on the edge of a stair riser. Drop your heels slowly, feel the stretch in you calf tendon, (achilles?). Repeat, slowly a few times each day until the pain is gone.
[h44ymlb] (score 7, diepte 0) Hoka OneOne and New Balance 1080.  Both of which come with the added benefit of adding a couple inches in height
[h44snat] (score 6, diepte 0) My mom has plantar fasciitis, and her three favorite brands are Dansko, Keen, and Merrell
[h44xe6b] (score 6, diepte 1) I use support socks. You can get them on Amazon if you type in plantar fasciitis socks. They are amazing!
[h451b3k] (score 6, diepte 0) I had it so bad the first time I missed like five days of work. I tried several shoes, insoles, etc. Danskos worked for me for a wile but I got anther bad flare up a year or so later. I bought these kybuns in 2018 and haven’t had a flare up since. They are crazy expensive but I can’t afford to miss work every flare up. I’m also still wearing the same pair and I put 50 hours on them every week so they hold up extremely well.

https://shop.kybun.us/?gclid=Cj0KCQjw24qHBhCnARIsAPbdtlLgkJn9gFrKJojRXCtd1qT7PFbtUIBmdExt69R0RbG9W92QUKtaR7AaAprUEALw_wcB
[h456kpg] (score 5, diepte 2) My SO also has it in the balls of her feet. She used some custom orthotics from a local store and found those combined with Keen shoes (some Keen models are tagged "orthotic friendly") helped immensely. She wore Merrill shoes prior to that but is much happier with Keen.
[h46no9p] (score 5, diepte 1) This is what I do as well, works great. I would like to add though, that you probably need to keep doing it after the pain is gone, maybe not every day but do keep doing it so the pain doesn't come back.
[h44t007] (score 4, diepte 0) Sorry no, but I have help for when you get off work. Get hold of a golf ball. Store it in the freezer. After work roll your foot on the ball while it's on the floor. That stretches the the fascia and gives ice therapy  at the same time.
[h44w8l4] (score 4, diepte 1 OP) Yup, I’ve been doing this. How many times a day and for how many minutes did you roll? Did your pain completely go away after a while? 

I find that a few hours into my shift the pain usually gets really bad around the balls of my feet, right under the toes. Which leads me to believe my shoes might suck.
[h44zltx] (score 4, diepte 2) I did it for about 10 days in a row, maybe 15 minutes a day. I no longer have the pain.
[h44yrbm] (score 4, diepte 1 OP) I’m already 6’4”, don’t think I need any more height 😉 thanks!
[h44smgc] (score 3, diepte 0) Good feet store.
[h45c6mr] (score 3, diepte 1) Dansko shoes changed my life. And get a tens unit. I almost couldn’t walk at one point my PF was so bad. Started using the tens unit everyday and wearing my Danskos and now, as long as I wear good shoes, I am pain free.
[h45l5ak] (score 3, diepte 2) They are the best! I also use arch supports.
[h467t80] (score 3, diepte 3) Ditto on the arch supports in work shoes. Good call
[h44w36r] (score 3, diepte 0) Also, you should try to figure out how to sleep without pointing your toes. Once I learned how to do this, my PF cleared up. Two methods worked for me. 1) I git some heavy wool socks and sewed a heavy piece of elastic from the toe to the front calf. 2) I wedged my feet between the mattress and the foot board with my feet flat. This was more difficult, but I couldn’t sleep in wool socks when it was warm.
[h45sseo] (score 3, diepte 0) Good orthotics can help a lot. The night splint below also provided some structure to keep it from tightening up over night (but it really sucks when you have to get out of bed for any reason.) I didn’t find true relief and healing until I had 2 cortisone injections over the span of about a year. Almost immediate relief after each shot and haven’t had any reoccurrence in about 5 years (knock on wood) can’t speak highly enough about it. The injection is not fun but it’s tolerable and it was beyond worth it for me.

Plantar Fasciitis Night Splint, 2021 New Upgraded... https://www.amazon.com/dp/B097SJTRHY/ref=cm_sw_r_sms_api_glt_fabc_D6D7X97587B2N6X69XQ8?_encoding=UTF8&psc=1
[h44xcrm] (score 2, diepte 0) Brooks Ghosts, expensive, but worth it. Completely stopped my foot pain.
[h4516pm] (score 2, diepte 2) Think of it as 1.5" of extra foot support! :)
[h45130u] (score 2, diepte 1) These are the shoes I use, and they are amazing!
[h454bt9] (score 2, diepte 1) Both great shoes!
[h44zx23] (score 2, diepte 0) Acupuncture cleared mine up.
[h465daz] (score 2, diepte 1) These look like wonderful shoes, but I can't seem to find any that are nonslip. How has that worked out for you?
[h451xdc] (score 2, diepte 0) I don't have a shoe recommendation, but if you fill a 16 oz, plastic soda bottle 3/4 full with water and freeze it, then roll your foot over it (after work, of course) for 15-20 minutes at a time, it can help the pain.  The cold can ease pain and reduce inflammation.
[h4579qi] (score 2, diepte 0) Go to the Good Feet store and invest in their orthotics. In my experience they are better than the custom fit from the foot doctor. Also, Brooks are the only shoe I can wear due to multiple foot problems. They are great and Good Feet store carries them. I purchase overshoes made for restaurant work and my husband cuts the soles off and attaches them to the Brooks so I can wear them safely at work. Obviously this is costly but I would be unable to work due to severe pain if I hadn’t found this solution. 
Also, daily stretches are a MUST! Get a lacrosse ball and roll it under your foot a few times a day. Fill a Dixie cup 3/4 way with water and freeze it. Peel back the top and run the ice over your foot for 15-20 min after each shift.
[h458uza] (score 2, diepte 0) I have inserts for my shoes. The inserts have really helped. Also the inserts are specifically designed to relieve planter fasciitis/foot pain.
[h45ef2l] (score 2, diepte 0) Vionic brand shoes. Made especially for this.
[h45ekew] (score 2, diepte 0) The only shoes I can currently wear (for exercise) are New Balance Fresh Foam 1080s. I’ve suffered from PF for years and these things have been a godsend.
[h473ty9] (score 2, diepte 1) This is what my fiance uses.  He also had one round of cortisone injections, but he said he didn't get much relief.  He also uses orthotic inserts from the podiatrist and calf stretches.   For the most part he is doing so much better.
[h461inx] (score 2, diepte 0) Stretch out your Achilles’ tendons twice a day for ten minutes. Toes up, heels down.  You can stand on a rolled towel while you brush your teeth, get dressed etc. 

You can sleep with an orthotic boot to keep your feet in flexion. 

My podiatrist prescribed ASICS. I don’t have PF anymore
[h4fdpfo] (score 2, diepte 0) Rockport or Clark’s
[h4733ti] (score 1, diepte 1) My fiancee bought some kind of leg brace from Amazon that he wears a few times a week that points his toes up and stretches his calf. This combines with leg stretches and inserts he got from his podiatrist have really helped him.
[k1ztr1o] (score 1, diepte 1) So did Hoka one one help in alleviating pf?
[k2087dc] (score 1, diepte 2) No shoe is going to reverse pf, but mine did not get worse after I switched to hoka.  After a set of injections,  the new shoe in addition to stretching has cut my symptoms down to practically nothing.
[h476154] (score 1, diepte 2) They really are. Not the best looking but insanely comfortable, so much that it actually takes a few days to get used to the bounce, kinda feels like you’re walking on a trampoline. 

If I remember correctly they only make nonslip shoes so they may not distinguish it clearly. The nonslip aspect is as good or better than any shoe I’ve ever worn.
[h461qcs] (score 1, diepte 1) Can also buy on amazon
[h45ifhu] (score 1, diepte 0) Nike Air Max work better for me than anything else.
[h45pyyb] (score 1, diepte 0) Hoka’s. I personally wear the Clifton 8
[h45vfeu] (score 1, diepte 0) I've found the over-the-counter inserts from Sole to be very helpful.  I keep them in every current pair of shoes in my normal rotation.
[h45vkgh] (score 1, diepte 0) This obviously doesn't apply to everyone, but after I lost weight (210 to 135) I haven't had any problems with my plantars fasciitis... and it was to the point where I had to walk on my tiptoes after working all day, then sitting down, then getting back up... and first thing in the morning. I'd say it completely disappeared after I had lost about 40-50 lbs.
[h45zxfh] (score 1, diepte 0) Asisc shoes have an excellency footbed. 

[This](https://vm.tiktok.com/ZMdQJTbrp/) is an easy exercise
[h462btf] (score 1, diepte 0) I switch to Keen’s they are non-slip too. They helped. Will your Podiatrist tape your arches for you? You can look up how to do it yourself on utube. All you need is KT tape. I would leave the tape on for days at a time, just shower and do everything as normal. I got the most relief from that.
[h465pdh] (score 1, diepte 0) What helped me the most was wrapping my foot and calf with KT tape.  There are specific wraps for plantar fasciitis.
[h46bv4l] (score 1, diepte 0) I have a pair of clogs from spring step that I really like and I add the dr scholls plantar fasciitis insoles. I also use the copper compression arch support bands and they help a lot
[h46dmz8] (score 1, diepte 0) KURU shoes have really made a difference for me. I tore my Achilles last year and my old shoes just didn’t cut it anymore. I have almost no foot pain after shifts with them!
[h46dnvz] (score 1, diepte 0) Get compression socks from Sockwell. They make ones specifically for plantar fasciitis. I don’t have PF but have found that their other compression socks have helped my feet not to throb so much after every 8 hour shift.

=== THREAD vf9vf9 ===
SUBREDDIT: r/retailhell
DATUM: 2022-06-18  SCORE: 49  REACTIES: 46
TITEL: My feet hurt 😩
POST (source_id=post):
Do any of you have any suggestions on how to make your feet hurt less? My shifts would go a lot better if my feet weren’t on fire the whole time. It’s bearable, but it really sucks. Any suggestions? Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[icuiodc] (score 46, diepte 0) Better quality footwear is a must. Generally wear Trespass hiking shoes while working because I'm on my feet about a good 7-8 hours a day
[icuk3uy] (score 32, diepte 0) The best shoes you can afford.  I like Sketchers restaurant workers shoes.  

But beyond that, taking care of your feet.  Lotion, nails trimmed, and having any issues such as callouses or bunions taken care of.
[icuoou4] (score 21, diepte 0) - Good gel insoles and gel heels. Don’t bother with foam ones cause they just sink after your weight has been on them for a while. 
- Sketchers are great if you’re on your feet all day. 
- If your feet rub, pop some vaseline where they rub and reapply throughout the day if you need to.
[icul4px] (score 14, diepte 0) HOKA shoes. I’m on my feet all day, tried everything. Got a pair of HOKA  One One & it’s made a World of difference.
[icuktl7] (score 10, diepte 0) I am loyal to my Aetrex insoles! My feet never hurt after a long shift. These were recommended by a podiatrist several years ago.
[icunlq5] (score 8, diepte 0) I'm a Fila wearer. They are the most comfortable for me. I tend to wear compression socks to help with foot fatigue. I also change my insoles every three months because I'm on my feet 7-8 hours a day, five days a week. I probably clock ten to fifteen miles a day at my store. 

Fila's tend to last on average a year of hard wear, for me. I did have one pair that only lasted six months before the soles were wearing smooth in spots.
[icv1k65] (score 7, diepte 1) I actually liked the shape ups when they were still a thing. Not because I thought it was a workout, but it helped my feet and my back!
[icvhnog] (score 6, diepte 1) Getting on here to say aetrex. A lot of people think cushy is best. It’s support, not softness.
[icv3wgm] (score 6, diepte 0) Buy insoles with very good arch support since thats cheaper than buying a whole new pair of shoes most stores have a thing that can show u if u need low, medium, or high arch insoles
[icuubjx] (score 5, diepte 0) Get doctor Scholl's they're like 17 bucks and theyre a life saver.
[icuu9cn] (score 4, diepte 0) Insoles, good shoes, ibuprofen before my shift, and do foot stretches with a tennis ball
[icvh5xy] (score 4, diepte 0) Compression socks are a god send if you’re on your feet all day. Nurses and doctors wear them from the jump but no one tells us.
[icvoeua] (score 3, diepte 1) My aetrex shoes are the best work shoes I’ve ever gotten. Totally worth the extra money I had to spend on them.
[icuoxjv] (score 3, diepte 0) Happy feet insoles . They saved me. First found them at a home show. Than found them online. If you sign up they always specials
And good quality shoes.
[icuyut2] (score 3, diepte 0) Wear footsoles. Go to a doctor specialised in feet. It helped me a lot. Also nike air max sketchers or new balance are the shoes you need.
[icv1i4d] (score 3, diepte 1) New balance saved my feet! 9 hour days are nothing now!
[icvyv18] (score 3, diepte 1) Good arch support made a HUGE difference for my feet, knees and back.
[icvkaoy] (score 3, diepte 0) I'm a nurse doing 12 hr shifts at bedside running room to room all night. Compression socks to start then arch support in your shoes. If you work every day, rotate your shoes to give them time to recover. I love my Danskos so much and if I had them when I was working at the returns desk/customer service counter, they probably would have saved my feet during Christmas. See also good Skechers and make sure you also wear support at home on your off time.
Retail is rough.
[icvtcoa] (score 3, diepte 0) Really good insoles can be life-changing. I'm wearing vans that have no arch support, but I have no problem with them because of my insoles. 

I've also had the Keen work boots, which are nice and worth every penny. They lasted 3 years. Probably could have lasted longer but I wanted something new since they were pretty old looking. lol
[icv4kr7] (score 2, diepte 1) another fila person :0
pair with some good insoles and its heaven
[icx5jg3] (score 2, diepte 1) Just stopping to say that a lacrosse ball is a better tool. Smaller and firmer.
[icv4kzr] (score 2, diepte 0) Gel insoles worked for me
[icw0isk] (score 2, diepte 0) *Tips people have already mentioned*

1) Don't skimp on shoes (don't buy the cheapest but don't force yourself to buy the most expensive). Just buy one with a decent sole.

2) Good insoles will make any shoe better and will make even a bad shoe feel better

*Tips people HAVEN'T mentioned*

3) DON'T lock your knees. What do I mean by this? Well stand up right now and fully straighten your leg. See how your knee 'locks'? Well this is actually bad for you if you do it for a long time (source: Bob and Brad who are physical therapists that have 10 tips for standing for a long time - https://www.youtube.com/watch?v=yyaVzfk0BOU&ab_channel=Bob%26Brad ). Don't lock your knees. Having worked as a cashier it was very hard to not do this because you do it without thinking but my legs felt WAY better and I immediately felt a difference (and could actually do something after work if I wanted rather collapse on the couch and have my legs up)
[icxcw4v] (score 2, diepte 1) \#3 most certainly!  Most of us don't even realize we're doing it either. You can feel the pain creeping in and it also can affect your lower back. I tend to shift my weight when I'm standing in place more than a couple of minutes to keep from locking my knees. 

Since I have a tendency to run my feet over with a string of carts and kick the counter bumpers in my rush, I had to switch to steel toe shoes, which are murder on the feet without the proper insoles. Love my gel insoles. They help so much.
[icw4wvg] (score 2, diepte 0) Is there a chance your not drinking enough water?

I notice my feet and knees stop hurting if I make it a hard point to drink water at work.
[icw9snm] (score 2, diepte 0) Sketchers ... being Diabetic and on my feet, a lot .... they are a lifesaver!
[icwgbfk] (score 2, diepte 0) Invest in good shoes with support. Gel insoles are good, too!
[icwin57] (score 2, diepte 0) You're shoes need to be reassessed but you also can work on your foot flexibility and strength with stretches and exercises!

Some people feet are wound really tight and that can make pain from standing up worse. 

But again also, shoes shoes shoes! 

I got sketchers they're are cute and have lastest me 5 years.
[icxw48r] (score 1, diepte 2) I think theirs an updated version by a different style name
[icv7r8g] (score 1, diepte 0) I wear under armor shoes with insoles in them. I have sweet feet or dr scholls work orthotics in them and they help a lot.
[icvhach] (score 1, diepte 0) Better shoes and the shoe inserts
[icvp9v4] (score 1, diepte 0) Used to wear Brooks all the time but my last pair wasn’t cutting it for some reason, my feet were always hot. I started wearing just some regular Sperrys because they have open holes on the side and put some insoles in. I can do 8-9 hour days now no problem.
[icvvtx8] (score 1, diepte 0) i swear by my platform crocs!! they're the only shoes i'll wear to work since the platform is basically extra padding for an already comfy shoe
[icvymo3] (score 1, diepte 0) Wear fuzzy socks and orthopedic shoes. I recommend checking out [orthofeet.com](https://orthofeet.com)
[icwjw1c] (score 1, diepte 0) Good quality broken in shoes, some of my coworkers wear boots, other wear resturant worker shoes I wear good quality broken in running shoes and when I say good quality I mean like $80 a pair running shoes, its expensive but they last and the lack of pain at the end of a shift is well worth the price.
[icwmgeu] (score 1, diepte 0) I will always recommend asics
[icwr3x2] (score 1, diepte 0) Honestly, I have bought the expensive shoes and the cheap ones. I am lucky to get 6 months out of a pair of shoes since I'm on my feet for 8-9 hours a day on concrete/tiled floors. 
I have not found a solution yet. However I strongly suggest that you invest in a pair of compression stockings or socks. They will help a lot in the long run, and do help a bit with the sore feet.
[icwy89p] (score 1, diepte 0) I wear steel cap trainer style shoes. Check out your local safety store and they'll have 'workwear' style shoes, moreso boots but trainers as well.
[icxla6p] (score 1, diepte 0) One really good trick I do, is double sock it. It will make the space inside of your shoe full so it won’t be as much pressure on your feet. You will feel some pain/pressure in your feet regardless because you’re standing on your feet 8 hours I would assume.
[icxmrrq] (score 1, diepte 0) Memory foam trainers or walking shoes (not hiking shoes - I mean like slip on Skechers style). I get mine from Primark and even though they’re cheap they’re so comfortable and last well, so you don’t always have to spend a fortune to get what’s best. If you get lace up shoes, don’t overtighten them, it makes your feel feel cramped and horrid. Have them as loose as you can get away with without being unsafe. I always made this mistake and it was such a relief when I stopped.

Move around as much as you can. It’s way more comfortable to potter about than stand still! If you’re stuck on a till, then walk on the spot between customers, etc. I hate standing still so if I’m stuck at the tills I’ll always be popping round the counter to tidy up the SCOs etc, just to get moving. 

Let your feet breathe when you get home. No socks, etc, just let them enjoy freedom! Peppermint foot gel is soothing.

Also - it gets easier. I’ve been doing my job for about 13 years and I rarely get properly sore feet, I don’t even sit down on my break cos I don’t feel I need to, but when I first started the job I felt like my feet would drop off half way through my shifts 😂 your body will acclimatise!
[icxv9us] (score 1, diepte 0) Dr sholes gell insoles. They might help a bit. Also a new pair of shoes if yours are worn out
[icxzzes] (score 1, diepte 0) Vionic shoes changed my life. They are expensive but definitely worth it.
[icydqk1] (score 1, diepte 0) Good insoles are an absolute yes. Also, I like doing a quick foot soak in my tub then using some kind of a scrub. That seems to make the massaging of the muscles more effective as well as being a good cleaner. The higher your arch is - mine are ridiculously so - the more support you'll need.
[icyopkr] (score 1, diepte 0) YES!  Before working at Lowe's, I bought just regular, off the shelf, insoles for about $15-$18 US currency.  They aren't a miracle in and of themselves, but they help quite a bit.  If you have that much to throw away, I think you'll be pleasantly surprised at best, and out little money at worst.  I walk all shift, every shift, and lift heavy stuff while doing it for a good 10 minutes out of every hour.  These help me a lot.
[id844g7] (score 1, diepte 0) Crocs, I love Crocs so much. My feet didn't hurt at all in the end of my shifts, and it feels so light weight too. Problem is I got fired because apparently you have to have aching feet at the end of the day and I wasn't the favorite employee LOL one of my coworkers wore Crocs every day
[id9xv6f] (score 1, diepte 0) I bought Brooks ghost 13 off ebay maybe 40$ and were brand new. I work 8-9 hours sometimes more on my feet. I've been through several insoles and different brands of shoes, these actually made it feel like I wasn't standing on jagged hot rocks all day and I can go home and not be shuffling around like I'm 90 after I take my shoes off.

=== THREAD 1wsvq92 ===
SUBREDDIT: r/Target
DATUM: 2026-09-29  SCORE: 11  REACTIES: 46
TITEL: I work at a super target and i average 8-12 miles per 8 hours shift. what shoes do you find comfiest for long days on your feet? :D
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pcoz0mf] (score 17, diepte 0) I buy >!ASICS!< and Hokas. Make sure you never wear the same pair two days in a row, rotate them each day. The foam decompresses. 

They are also only good for so many miles. I did the math once and I am supposed to replace mine like every two months. I don’t, would if I could.
[pcoyj31] (score 10, diepte 0) I do about the same amount of walking in a day. I switch between Brooks, Hoka and Asics depending on style/color and clearance options available. They are costly and I find at about 8 months of use I'm ready for a new pair. Your feet will thank you though.
[pcoyq2j] (score 9, diepte 0) Sketchers with memory foam
[pcoz7vn] (score 7, diepte 1) Also if you have a nicer 2nd hand store in your community (around me that would be stuff etc) it doesn't hurt to check their shoes. I've found the above brands slightly used second hand for between 20-45 bucks. Has really saved me when I can't afford full price which is closer to 160.
[pcq5xwb] (score 4, diepte 0) Doc Martins for Service Advocate days,
Wolverine boots for F.O.S. attended, 
Durango boots for S&E T.L. cover

Its not about comfort, its about the fit
[pcru59t] (score 4, diepte 0) Compression socks help, whatever you choose.
[pcp0aiq] (score 3, diepte 0) Asics gel nimbus 28
[pcr428e] (score 3, diepte 0) Timberlands..walk about 10-12 miles a day

https://preview.redd.it/bzxa4hm5dfsh1.jpeg?width=2252&format=pjpg&auto=webp&s=a7d683458b06f72308a58e57729d63594bc3561a
[pcrvvms] (score 2, diepte 1) Not to argue but sketches are designed to only last 2-3 months
[pcozhm4] (score 2, diepte 0) I use brooks, and I keep a seperate pair of shoes for when I’m not at work so I’m cutting my use in half
[pcpf18r] (score 2, diepte 0) Dr Scholl’s custom fit insoles. Find a place that has one of those machines that scans your feet and get whichever ones it recommends for your current shoes (provided your current shoes are relatively comfortable).
[pcphrwv] (score 2, diepte 0) Add some compression socks too!
[pcpyroc] (score 2, diepte 0) I like New Balance running shoes and I add the inserts too.
[pcpzmqs] (score 2, diepte 0) New balance 530s have not let me down!
[pcqaa1t] (score 2, diepte 0) I’m in Brooks currently, wear them at Target and my CNA hospital gig. If you don’t like the look of Hokas, I highly recommend Brooks
[pcqgtgq] (score 2, diepte 1) I have the Brooks glycerin in black and in gray
[pcqgo6f] (score 2, diepte 0) Brooks glycerine
[pcr5omc] (score 2, diepte 0) Hokas, I'm really fat and the allow me to walk 5-7 miles every shift without my feet hurting
[pct4hw7] (score 2, diepte 0) I wear asics!
[pcrycqm] (score 1, diepte 2) Every time I've gotten sketchers they fall apart so quickly. They simple cannot handle the workload of OPU or GM retail (no experience with how they hold out front end staff). Sure they're cheaper, but it's not worth it to drop money every few months if you can just get a shoe that lasts you at least a year.
[pcu68t3] (score 1, diepte 2) No way! Lol You’re the first person to tell me 😂
[pcu99qn] (score 1, diepte 3) That's how they stay in business. I recommend hokas like one of the other comments mentioned
[pcp7cd6] (score 1, diepte 0) Hoka.  Keep an extra pair in your bag and switch out halfway through your shift.  And HYDRATE.
[pcpoexj] (score 1, diepte 0) I wear vans with really good insoles and it does the trick for me. I also walk 8-14 miles depending on the day
[pcprefh] (score 1, diepte 0) I just wear whatever shoe fits well. The insoles are key. I suggest getting some specifically for your feet. Cvs usually has a Dr. Scholls machine that will tell you what will support you the best. Absolute game changer.
[pcq0ur3] (score 1, diepte 0) My feet are wider so I wear these Shaq shoes that I found at TJ Maxx for like $30. I need to purchase some insoles for them definitely since they’re starting to wear out but they’ve been comfortable for me. That and compression socks or socks with padding inside, like every one else is saying on this thread. (Also my shoes happen to be red so they’re my “Target shoes” XD)
[pcq5psg] (score 1, diepte 0) Kuru!! I actually have plantar fasciitis in my left foot it makes it extremely painful to walk sometimes and these shoes save me SO much! I also love brooks or hokas depending on the style they need to be made for running or walking
[pcq82lr] (score 1, diepte 0) New balance 574
[pcq9ias] (score 1, diepte 0) my docs & dr. scholls
[pcqgvey] (score 1, diepte 0) they were stupidly expensive but when i was working fulfillment, i wore hokas and they were so comfortable. i went to a running store that had this thing to scan my feet as i walked and see where i was putting pressure etc to recommend the best pair of shoes so i would recommend looking to see if somewhere near you offers something similar
[pcqpwik] (score 1, diepte 0) Brooks Glycerin
[pcr2ved] (score 1, diepte 0) I only wear Skechers.

I have a plate in my ankle and many other shoes irritated it right after the surgery.  Skechers didn't and I don't bother trying anything else when they work.

I also get ones with a thick sole cause I'm short so there's lots of cushioning.  The only time my feet or legs hurt at work is when there's a weather change and my ankle wants to painfully remind me how metal reacts to pressure changes
[pcr4kyo] (score 1, diepte 0) I bought New Balances. They have been my saving grace and I have not had feet pain since. They where pricy but so worth it.
[pcr4rxj] (score 1, diepte 0) Find some insoles that work for you. I've been through so many expensive shoes that don't last, nothing holds up as well as just a worn out pair of chuck taylors and replacing the gel soles a couple times a year.
[pcrz4mg] (score 1, diepte 1) I'm a big dude as well and I second this. I have put in 10 mile days easily during the holiday season and switching to Hokas has been game changing. I just purchased some Gaviota 6's in a wide fit and tossed some arch focused insoles in to help my flat feet. 

Since I started with using Hoka's they last at least a year instead of a couple/few months and I have notably less foot/ankle/knee pain.
[pcr8i81] (score 1, diepte 0) hoka clifton 9s. i have chronic pain and theyre the only shoes that ive been able to work full time in
[pcrf71p] (score 1, diepte 0) I rock vivos and so does my boyfriend.  They're a barefoot brand lol lots of toe room and  they really mold to your feet, after 7 years in newbalances and other sneakers the vivos have been a game changer.  My feet only start hurting at the end of my work week instead of every day.
[pcrxzuu] (score 1, diepte 0) Hokas are my go to as someone who is overweight, has medication managed fibromyalgia, and has also actively gotten 8-10 miles on the regular. 

You can seek out a style that's better designed for your feet (such as flat or wide feet) and their customer service has been absolutely phenomenal whenever I've encountered any problems. 

I buy a new pair once a year before the heavier part of the holiday season kicks off.
[pcs3bd0] (score 1, diepte 0) Adidas Ultraboost 22, it's like walking on clouds

![gif](giphy|9zZhnYUb0JmKDA7IUd)
[pcsfan9] (score 1, diepte 0) Brooks adrenaline or ghost shoes
[pcslnz7] (score 1, diepte 0) Love my Hokas with my PowerStep inserts
[pcsmzt4] (score 1, diepte 0) https://preview.redd.it/b1unvesxxgsh1.png?width=828&format=png&auto=webp&s=bea2a79d705c0b561fefd742d49257b6c88145c9

  
I put these in every pair of shoes I own. I use to get shin splints in college, dance major. Once I started putting these in my sneakers they went away. It’s been over 10 years now. The one time I tried to go with out at a music festival, because I wanted to wear cute sandals, the shin splints came back. So I know they’re still working. I usually buy Nikes. Something with arch support and space for your toes.
[pcu0xkp] (score 1, diepte 0) I wear Hoka Bondi 9 s. Do have two to three pairs because the foam needs time to decompress and then they last longer.
[pcwoqyx] (score 1, diepte 0) Brooks, Dr Scholls insoles, and compression socks. Really love the Brooks.
[pcpmuf6] (score 0, diepte 0) Air max 95
[pcrcj8r] (score 0, diepte 0) I wear any shoe that does with my outfit. If your shoes are broken in, they should all be comfortable. I wear different shoes every day with no complaints, dr martens, samba, Air Force ones, ballet flats.

=== THREAD 18hjgin ===
SUBREDDIT: r/Costco
DATUM: 2023-12-13  SCORE: 432  REACTIES: 46
TITEL: She officially G’d up from the feet up
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kd6x0v6] (score 49, diepte 0 OP) https://preview.redd.it/e5hy1gof236c1.jpeg?width=3024&format=pjpg&auto=webp&s=9131105e5ff054806f569ad5f45c8441a729824a

And the man of the house
[kd6yk4u] (score 45, diepte 0) https://preview.redd.it/fmcjq2m5436c1.jpeg?width=1008&format=pjpg&auto=webp&s=f27a13ab0517883b2798727434172b0dbba062ad
[kd79fl9] (score 31, diepte 2) Costco is an expert at creating and supporting awkward body types 😆
[kd6zu41] (score 28, diepte 1 OP) I’m genuinely surprised how well they fit lol, finding jackets/coats for them is usually such a chore because of how awkward corgi bodies are
[kd7wzjq] (score 25, diepte 0) https://preview.redd.it/1t7hh6br546c1.jpeg?width=3024&format=pjpg&auto=webp&s=fa915768dae25e92584b4587e49421a19c263be7

I got my pom one in each color. They’re hilarious 😂
[kd7448p] (score 13, diepte 1 OP) The girl in the pic is a petite corgi, she’s only about 21lbs and 21” long from the back of her head to her butt. For her the medium fits perfect.

The boy (attached) fits a large fairly well. He’s 31lbs and about 26.5” long

https://preview.redd.it/8v73c0tca36c1.jpeg?width=6048&format=pjpg&auto=webp&s=30a82438897c4442ccd6898e79c63cc156170bb7
[kd71g36] (score 8, diepte 0) I’m looking to buy one for my corgi! Did medium fit well or do they run big?
[kd7fa7k] (score 8, diepte 0) ![gif](giphy|Bz8oUMij8y7dK)

Because Kirkland Signature is designer and that’s facts
[kd8531v] (score 8, diepte 1 OP) We’ll be waiting

https://preview.redd.it/kbs03oj8g46c1.jpeg?width=1486&format=pjpg&auto=webp&s=f5f88865a09d1351ac0205ab614ead7c7afb46bd
[kd7f5bo] (score 7, diepte 1 OP) In store. The website keeps saying they’re sold out. I had to call around, 1 warehouse said they never heard of them, the other said they’ve never had them in stock and said no one currently has them, then the last one said they had 180 in stock sooo yeah seems like some kind of inconsistency in the stocking system
[kdaekrq] (score 7, diepte 0) https://preview.redd.it/lnw7n2bwb76c1.png?width=1080&format=pjpg&auto=webp&s=e26da36fea319b7caef7d9feb472cf565ef00d2c

This was a team effort.
[kda7qmo] (score 3, diepte 3) Just in case you didn’t see the other post, the KS Logo Pet Hoodie is available online again - https://www.costco.com/Kirkland%20Signature%20Logo%20Pet%20Hoodie.product.1723570.html
[kd84stx] (score 3, diepte 3 OP) Same aisle as dog food/toys
[kd7jw7d] (score 2, diepte 2) Thanks for the info! Yeah corgis are a deceptive breed for sizing. Mine is 26 pounds and a little on the small side but hopefully a medium does it. I got them online so I didn’t feel like ordering a bunch
[kd7foit] (score 2, diepte 1 OP) Also we ended up just buying one of each size, S, M, and L, so we could get the correct sizes without them selling out. Just need to go back to return the small.
[kd75v00] (score 2, diepte 0) Did you find this in store or the website? I can't seem to find it on the website
[kd75zfs] (score 2, diepte 1) Andddd I found it. Nevermind
[kd841xn] (score 2, diepte 3 OP) Yeah give them a call, just say you’re wondering if they have the Kirkland signature pet hoodie in stock
[kd84uaf] (score 2, diepte 4) Thanks, I’m off to make some phone calls! I think as a new member I’m just generally Costco obsessed right now. 

I’ve been looking for something like a sweatshirt for my boy. We’re part of a weekly dog training group on Wednesday evenings and I noticed he was cold last week. He’a a short-haired Beagle/Boston Terrier mix and this would be perfect.
[kd88q7m] (score 2, diepte 5 OP) My location also has other warmer looking winter coats for them, but they’re not dorky like these Kirkland hoodies lol
[kd7m0n0] (score 2, diepte 0) Thank you for your post! I have been wanting to get this for my corgi and it has been sold out online. Seems to be back in stock this morning! Picked up a large based on your feedback.
[kd7ob6x] (score 2, diepte 1 OP) I would grab a medium too just in case! Medium is prob the closer size unless your munchkin is a giant
[kd7p97k] (score 2, diepte 2) He is a pretty consistent 35lbs and 26.5" long head to tail but I grabbed both sizes just to be sure in case it sells out again. Gonna be a nice family Christmas picture.
[kd84a6i] (score 2, diepte 0) Where the corgi butt
[kd84kke] (score 2, diepte 0) That’s it. I’m off to Costco to get 2 for our Corgs. Will report back with plenty of side eye to go around.
[kd9odu5] (score 2, diepte 1 OP) San Diego. They seemed to have an even selection of grey and black but it took me like 2 weeks to finally find them in stock somewhere
[kdbngeo] (score 2, diepte 0) https://preview.redd.it/yumm6dehs96c1.jpeg?width=4284&format=pjpg&auto=webp&s=6d25bc434492fa32bb022d02e75279daf6a1e70b

Works for a small springer to!
[kd6v4cp] (score 1, diepte 0) Posts that don't follow r/Costco subreddit rules may be subject to removal. 

When applicable, please make sure that you're using a descriptive post title with product name(s) mentioned as it yields better subreddit search results. Thank you.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Costco) if you have any questions or concerns.*
[kdwbpw6] (score 1, diepte 1) https://preview.redd.it/zohrokn8i27c1.jpeg?width=3024&format=pjpg&auto=webp&s=cd04e48cdacf8a91b3aced816efcd69e545090ea
[kd9e10z] (score 1, diepte 2) Not in our Costco. Surprised how many things on this 
Thread have not been seen in WA. Ever.
[kd7z4ye] (score 1, diepte 2) Will they actually do a stock check if you call? Or can they look it up on the computer? I’m a new member so I don’t know how everything works yet but I’m DESPERATE to find one for my pup!

I think he would be a medium and would be thrilled if someone who has an extra can send me one if that doesn’t break the sub rules.
[kd84p3d] (score 1, diepte 2) Were they with the pet stuff or the clothes?
[kda7rty] (score 1, diepte 1) Just in case you didn’t see the other post, the KS Logo Pet Hoodie is available online again - https://www.costco.com/Kirkland%20Signature%20Logo%20Pet%20Hoodie.product.1723570.html
[kd7wuzj] (score 1, diepte 0) I got my pom one in each color. They’re hilarious 😂
[kd7xukq] (score 1, diepte 0) https://i.redd.it/acpxgdcr646c1.gif
[kd7zotq] (score 1, diepte 0) Such a beautiful girl!
[kd7ztdp] (score 1, diepte 0) 😂😂😂😂😅😅😅😅😅😅😂 get at me dog rrrrr ruuuuf ruuufff ruuuuf ruuufff
[kd85aj4] (score 1, diepte 0) 🤣🤣🤣 love it
[kd8gzgu] (score 1, diepte 0) Awwwww!!! I saw a corgi puppy being walked the other day… O…M…G. First time I ever wanted to puppy-nap, almost tucked that lil cutie-pie under my arm like a football and ran for it 🏈💨
[kd8jg0v] (score 1, diepte 0) I just impulsively bought one for my corgi too, she is a runt at 19lbs but I thought if the medium is a little baggy it might shrink in the wash, or I can tailor it.
[kd99p1i] (score 1, diepte 0) These are the posts I’ve been waiting for ever since I saw these pop up in our warehouse, thank you for sharing!
[kd9lbid] (score 1, diepte 0) Where are you that had the grey hoodies? I could only find black ones at my Costco.
[kdus1h8] (score 1, diepte 2) Which club in SD?
[kdux077] (score 1, diepte 3 OP) Poway. Not sure what they’re stock is looking like now
[kd9m3ja] (score 1, diepte 0) Where are people finding these?
[kd9mkpf] (score 1, diepte 0) https://preview.redd.it/oervthjs666c1.jpeg?width=3024&format=pjpg&auto=webp&s=5679b3916d4311c6befe92d78a76030c4e5533e2

went with the black
[kdadol2] (score 1, diepte 1) What size?
[kdang3b] (score 1, diepte 2) Small
[kd9vynk] (score 1, diepte 0) https://preview.redd.it/pjbssf1ui66c1.jpeg?width=3072&format=pjpg&auto=webp&s=0d8cd066ddab9362d89f0955809eda5ace1e9adc

Our Luka officially became a part of the club too!
[kduresy] (score 1, diepte 0) Thank you for the link but out of stock again.
[kdurzt6] (score 1, diepte 0) Which one in San Diego?
[kdwo3xi] (score 1, diepte 0) Damn too far north I am down in the southbay area

