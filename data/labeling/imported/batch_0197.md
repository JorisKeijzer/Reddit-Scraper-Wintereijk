# Label-batch batch_0197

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
Schrijf het resultaat naar `batch_0197.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1qypxnr, 1owg1fz, cb2pv8).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1qypxnr ===
SUBREDDIT: r/WorkBoots
DATUM: 2026-02-07  SCORE: 18  REACTIES: 52
TITEL: Recommendations for COMFORTABLE safety footwear.
POST (source_id=post):
I work as a construction supervisor and the risk of something falling on my foot is minimal, which is why I'm currently using Salomon hiking boots that, obviously, don't have a toe cap, but are extremely comfortable. I bought some Caterpillar boots (yes, I know it's more marketing than anything else) thinking they'd be lightweight and comfortable... but they're heavier than the safety boots the company provided, and the arch support is too high (or stiff, or I don't know what, but I feel uncomfortable). I was thinking of buying Reebok, Puma, or New Balance, although I've also heard that Timberland are also quite comfortable. Besides comfort, I look for something with decent construction, because although I'm not at risk of something falling on my foot, I do frequently bump into sharp objects and rough surfaces.

What do you think?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o45t192] (score 16, diepte 0) Definitely get the reeboks.  The other guys will love them.
[o45d9ze] (score 13, diepte 0) Well for starters if you need comfortable work boots I'd recommend buying them from a company known for their work boots and not sneakers.

My Red Wings are probably the most comfortable shoes I own, but you're gonna have to break them in.  That might be a long break in if you're not on your feet much.
[o46hqdq] (score 7, diepte 0) Thorogood
[o460tkx] (score 5, diepte 0) Red Wing Traction Tred lites are the most comfortable boots I've ever worn.
[o45cg2t] (score 4, diepte 0) Redwing exo lite have been serving me well for a couple years now. Lightweight and comfortable.
[o45h02x] (score 3, diepte 0) I own the new balances and can confirm they are extremely comfortable and durable with my concrete job
[o46hotm] (score 3, diepte 1) Seconded.
[o45w1io] (score 3, diepte 0) Can’t go wrong with Carolina’s
[o46andu] (score 3, diepte 0) I personally love carolinas. They're great if you have wide feet like me.
[o45guiw] (score 2, diepte 0) After break in, my Canada west boots are like slippers. If the soles wear out I can replace them. After break in on the ones pictured, you’re already through the soft sole that you can’t replace and buying another pair of boots.
[o46nqt2] (score 2, diepte 1) Will run narrow. If you need a wide toe box (like me) thorp goods may not fit well
[o461chh] (score 2, diepte 0) I tried the new balance calibre and the safety toe digs into the top of my foot. Ended up going with the new balance evolve, the regular shoe one with alloy toe, and love them.
[o467cy9] (score 2, diepte 0) Keen San Jose. Extremely comfortable and as light as sneakers.
[o4dcydi] (score 2, diepte 1) So long as you know going in they run super narrow.
[o474ucw] (score 2, diepte 0) One things for sure… if you came here looking to narrow your search down… you have failed!

You started with 4 boots, now you have to research 16 different brands
[o47ijgf] (score 2, diepte 1) Everytime 😂🤣
[o47mk2j] (score 2, diepte 0) Thorogoods, no break in period tbh. I also have pnw boots. after a while breaking them in there is nothing that comes close in comfort. Everything good in this world must be fought for. Lol
[o45c0mb] (score 1, diepte 0) I find anything in the three to $400 range that doesn't look traditional or modern is the best
[o487ypd] (score 1, diepte 1) Had the same until the sole separated.
[o49b4vr] (score 1, diepte 2) How long did that take
[o49eayh] (score 1, diepte 3) https://preview.redd.it/cta7t710caig1.jpeg?width=2160&format=pjpg&auto=webp&s=4e36fd3eb5f590ce897f90f4e98618cd00b4a574

45 days. Walking roughly 14-24k steps a day. Once they did this, they started with the water ingress. That was super shit. 💩
[pgrnqdb] (score 1, diepte 1) I second this, about to buy my third pair
[o45jj19] (score 1, diepte 0) Timberland Tempe or Keen Utility Red Hooks are awesome. The Timberland has an alloy toe and the Keen is comp toe. I swap them out during the week. They are both waterproof. I’m a remodeling contractor and they hold up well for under $200
[otfzrht] (score 1, diepte 1) Can I ask about the Keen Utility Red Hooks sizing? I was wearing a size 9 wide toe box wolverine overpass mid waterproof, would size 9 also work for me for the red hooks (regular width toebox because of it's design)? I was reading I should go up half a size but I am worried it'd be too big. I wear size 9.5 nikes and brooks running shoes but size 9 typically for boots and dress shoes so I am unsure.
[otgedbc] (score 1, diepte 2) I’d probably do a regular width size. I have a moderately wide foot and have a few pairs of Keens and regular width works for me. But there’s also a store near me that stocks them
[otgtdcn] (score 1, diepte 3) Hey thanks! I just ordered the 9.5 regular width. I have other sneaker-like work boots (not steel/comp toe) and they're just barely too small at size 9. My steel toe sneakers are 9.5 (Brahma) as are my standard Nike/Brooks sneakers. I've been told these Keen boots are pretty much true to size relative to your day to day size, so I'm hopeful this will fit perfectly.
[o45kna3] (score 1, diepte 0) One word. Thorogoods
[ogktgms] (score 1, diepte 2) I know this is old but I got a pair at work and everything but the toe is so comfy. What do you wear?
[o45mt5e] (score 1, diepte 0) Lacrosse
[o4eq9w5] (score 1, diepte 1) I’ve only bought them and I love them!
[olp68ve] (score 1, diepte 1) I bought some Carolinas and they hurt my feet so bad, I went back to my carhardts after 2 days. The sole was so pronounced and stiff, similar to OPs situation.
[o4667p0] (score 1, diepte 0) I got a pair of those new balance a few months ago- terrible. The sole is rock solid like standing directly on concrete. Wore them a few times and now they’re just sitting. I was also using nice insoles, still terrible. Mine are EH rated though which tend to have thicker stiff soles.
[o46ae1k] (score 1, diepte 0) What are those new balances called?
[o50rt3l] (score 1, diepte 2) They make a wide which I wear, most comfortable boot I've ever owned.
[o517yp0] (score 1, diepte 3) I have wides and my feet aren't super wide but the steel toe box murders my toes. If it weren't for that I love absolutely everything else about the boot. But there are time where the best part of my day is taking those boots off
[o4pwyd0] (score 1, diepte 1) I keep seeing thorogood. Are they that comfortable?  I have an option for a steel toe thorogood or a danner composite from my work
[o4zo4n4] (score 1, diepte 2) Go with anything other than Thorogood. The steel toe is horribly balanced, which translates into a heavy toe. This is compounded by the toe being as narrow as a formal shoe. 

While the wedge sole gives the appearance of comfort, the foam is dense, hard, and rigid. 

While the leather is as soft and supple as a slipper, it's as delicate as a slipper is as well. 

The culmination of all of this is a boot that feels as comfortable as gluing a slipper to a cinder block and jamming your toes into a vise.
[o4zpkh3] (score 1, diepte 3) So my work gives a select option and the only thorogood option was steel toe so that’s outs.  Any of these composite toe option stand out between Danner Viscous, timberland Pro boondock, Wolverine Cabot EPX, Blaklader elite, or an ugly pair of redwing king toes
[o4zuciv] (score 1, diepte 4) I was able to get away with wearing my Solomon boots at work on occasion... which gave me a needed break from my Thorogoods. 

Eventually I discovered Keen's and I absolutely fell in love with the comfort and durability. I went with the rubber toe cap and carbon-fiber toe-box. I work with pallets and jacks all day long..  which makes the rubber toe-cap essential. The boot is heavy, but balanced perfectly along with a perfectly contoured mid/insole.
[o46qewx] (score 1, diepte 0) Keen Skokie work hiker is made for what you do.
[o46zwg5] (score 1, diepte 0) I snagged some of these on sale, so far I like em. 

https://www.merrell.com/US/en/fullbench-speed-mid-carbon-fiber-work-boot/58328M.html?dwvar_58328M_color=J003319#cgid=sale&prefn1=isOnSale&prefv1=true&start=1
[o46zzay] (score 1, diepte 0) Red Wing
[o4719kl] (score 1, diepte 0) I have wide feet, Keen makes the most comfortable work boots I have ever owned
[o496csb] (score 1, diepte 1) Yup! Love you my whites and frank's! I work in thorogood heritage but I have a nicks delta arch inside the em! And I love my false tongues. Crazy how a small piece of leather makes such a difference in the way a boot feels. Keep on pushing it brother! You already have the recipe.
[o47prax] (score 1, diepte 0) I loved my Merrell boots. But they didn’t last long for me as a pest control guy. But if you’re not doing loads of work on sites then give those a try.
[o47qtri] (score 1, diepte 0) I was given some timberland pros that look similar to this.. In wide size.. Very ugly in my opinion. But super light and comfortable, also has a composite toe. Broken in, in about a week. They were black with a bit of red.. Never got the name.. But shouldn't be hard to find. I put a beating on them for 4 months. And the bottoms looked new when I last looked at them. Also stepped in some water after the beating. And not a drop inside. If I ever do similar work.. I would buy them.
[o7mbmjn] (score 1, diepte 1) Timberland Pro and Keen are the answer for those smart enough to keep asking questions. It's 2026, no need for a boot to still wear like a boot.
[o48g8v6] (score 1, diepte 0) Birkenstock qs 700. they have an actually wide toebox, unlike most other peoples recommendations.
[o48mh5y] (score 1, diepte 0) I’ve got a pair of the reeboks shown.. my biggest complaint was the comp toe tore my pinky toe up pretty bad until they broke in a little, and there very stiff because of the internal met guard, if you do alot of kneeling I would not recommend
[o495wmm] (score 1, diepte 0) Depends on if you need comp or steel toe.. I wear whites Perry selects out work and at work I wear frank's rainer custom build with a comp toe and also a throughout heritage with a nicks delta arch insole and I have false tongues in all of em. But I highly recommend whites, nicks or frank's in that order. Jk 300 series seems like a great boot also but I don't own any jk. Just don't buy shit brunt or timberland, Carolina. Or any boots made in China or somewhere in Asia. Some boots made in Leon Mexico are excellent quality also but I buy union and American. Origin also has some nice boots but I haven't owned any yet. A buddy of mine has a pair and they are nice but they are not built like pnw boots.
[o4993dd] (score 1, diepte 0) Rock Rooster 

Same materials as others, just costs less

Only available in wide sizes
[o49av8p] (score 1, diepte 0) I wear 6" JK forefronts comp toe and they are comfortable.
[o49j9nh] (score 1, diepte 0) Keen Renos
[o4ak4fz] (score 1, diepte 0) I dig my keen redhook with some different insoles
[o4arwvx] (score 1, diepte 0) The timberland pros are amazing. I love wearing them
[o4b9z5c] (score 1, diepte 0) Asics hands down. I had Achilles Tendinitis...not anymore.
[o4bdg5v] (score 1, diepte 0) These are like working in a warehouse boots that will still blow out in a couple months. Even if you don’t work construction the boots we use are far better in almost every way including durability.
[o4by0zd] (score 1, diepte 0) Keen.
[o4caxou] (score 1, diepte 0) Dannners
[o4clvu9] (score 1, diepte 0) I have really enjoyed my Keens
[o4eq2ho] (score 1, diepte 0) I’m sorry for being ignorant, but do they make nice women’s ones, if so any recs? My wife has wide feet
[o4hutcr] (score 1, diepte 0) I have these in a shoe rather than a boot, but these are the most comfortable shoes I own. If you can buy these for work or not, DO IT!
[o4hyt9p] (score 1, diepte 0) Danner Vicious. 

Very comfortable and capable boot, safety-toes don’t weight much, you can go from the jobsite to a rugged 15 mile hike without so much as maybe swapping socks. My only gripe is that the leather is soft and I couldn’t get more than a year and a half when I was framing, but as a supervisor they shouldn’t be subjected to as hard of wear as the field crew.
[o4l78oa] (score 1, diepte 0) it only needs to fall on your foot once
[o4lzez2] (score 1, diepte 0) Red ring king toe. No break in. Comfiest shoes i own out of the box.
[o4mpy2k] (score 1, diepte 0) Ga boots have been the best I've had.
[o7mcce2] (score 1, diepte 1) Model and your trade/job? 

I first tried them first twenty five years ago and then recently. For my conpany's needs they are inferior in almost every way.
[o4p6sy8] (score 1, diepte 0) Check out the Irish Sitter Crosby boot. I wear these for work on the railroad for the last 8 years and absolutely live them. Most comfortable pair of boots right out of the box I have ever worn.
[o4w6gdp] (score 1, diepte 0) High quality work boots are often uncomfortable for the first couple of days until they are broken in and then are very comfortable. Work boots that are comfortable right away are usually not super durable with some exceptions.

Spend the money to get quality, re-solable boots. These days, boots that are under $150 and especially under $100, are usually not worth the money.
[o4xlihf] (score 1, diepte 0) Keen utility
[o51fbzt] (score 1, diepte 0) Salomon Grivola Mid is ok
[ohgg4lk] (score 1, diepte 0) JK or Nicks. Nicks is better but the lead times are long. Fit is the most important factor!
[omggm6b] (score 1, diepte 0) For long industrial shifts, comfortable high ankle safety shoes make a huge difference. Good slip resistant shoes help maintain grip on oily or smooth factory floors, while lightweight cushioning reduces foot fatigue during extended work hours. The best safety shoes for industrial use should feel supportive without being overly heavy. A durable pair of Work safety shoes with breathable lining and shock absorption is always worth investing in.
[owcn9dv] (score 1, diepte 0) Birks Defender kevlar series boots.
[p4sbfih] (score 1, diepte 0) Hi!

If you like the comfort of Salomon hiking shoes but want something with actual safety protection, have a look at Safety Jogger’s lighter ranges as well.

The **FREEDOM S1PS LOW** might be especially interesting for you. It has a wider, anatomically shaped toe area for more natural movement, plus a lightweight nanocarbon toe cap and metal-free puncture protection. It also has a scuff cap, which sounds useful if you’re regularly bumping into rough or abrasive surfaces.

**LIGHTSTAR S1PS** could be another one to check out if weight is your main concern. It has more of a lightweight, sporty construction while still giving you toe and puncture protection.

Might be worth trying those alongside the Puma/Reebok/New Balance options and seeing which fit works best for your feet.
[p69cbv6] (score 1, diepte 0) what about new balance cremorne?
[p6l1dht] (score 1, diepte 0) Hello I am interested with the shoe,,how will get it,am from Nakuru Kenya
[o475byg] (score 0, diepte 1) Mine did something weird in the toe where the leather deformed and pressed against my 2 smaller toes. Was disappointing after breaking in.
[o4881b7] (score 0, diepte 1) This.
[o46b0is] (score 0, diepte 0) HVAC tech here,

For a while I was against timberland pros but give them a try and they are very comfortable and not much breaking in. No safety toe either

https://preview.redd.it/i2w1uday46ig1.jpeg?width=1320&format=pjpg&auto=webp&s=699d5b6129c612d78b0b310ddf3a54642c8c26a0
(1 reacties met lagere score weggelaten)

=== THREAD 1owg1fz ===
SUBREDDIT: r/Residency
DATUM: 2025-11-13  SCORE: 57  REACTIES: 52
TITEL: Long shifts completely ruin my feet. Anything actually help with odor?
POST (source_id=post):
After 10–14 hours in shoes, the odor is rough—even with clean socks and daily showers.

For those who work long shifts, does anything actually make a difference?  
Breathable shoes, materials, powders?

Would love to hear what’s helped you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[noptvon] (score 92, diepte 0) Fresh socks. Over 24 hour shifts, I would pack 2 extra pairs of socks. If that doesn't work, also pack some baby wipes and wipe your feet down before changing the socks. Do this in the bathroom to avoid weird stares.
[nopv9w1] (score 65, diepte 0) Eminently qualified advice as I have worn shoes for most of my adult life /s. Also was a professional foot checker in a previous life.

1. Take care of any athletes foot or fungal infections.

2. Wash inside of shoes with laundry soap and warm water to remove most current bacteria.

3. Rotate shoes every other day at least. Use anti bacterial spray in shoes and anti-odor foot powders. Even better if you have 3-4x pairs to rotate through.

4. Use silver-treated or merino wool socks. Can change out midday PRN but merino socks often don’t need to be changed and are comfy and not wetted out by end of day.

Rotating shoes and treating your current pairs with a wash and antibacterial spray should cut like 99% of smell. Merino wool socks still feel comfy at the end of the day and are well worth the investment as they have natural antibacterial properties and help your feet breathe.

"Take good care of your feet. Two, try not to do anything stupid like getting yourself killed."

/- Lt Dan, _Forest Gump_
[nopufg2] (score 26, diepte 0) I switched to socks that are wool (Darn Tough Element crew socks are my personal preference). Helped a ton and keeps my feet more comfortable
[nopxiu6] (score 24, diepte 0) Benzoyl Peroxide cleansers at least 4% concentration 

Not only it treats acne, it also treats body odor including stinky feet. It doesn't matter what brand. You can try Panoxyl, Cerave, La Roche Posay Effaclar, or whatever
[noq5nzq] (score 22, diepte 2) Honestly rotating shoes every day cuts odor drastically and should be your first priority.
[nopyapr] (score 18, diepte 0) Need more shoes.  Never wear the same shoes 2 days in a row.  Keep 2 pairs in the call room and swap out mid shift.  Change socks the same way.
[nopz5e4] (score 14, diepte 1 OP) You sound like the expert on the matter. I've been looking into this a lot.

And have found a very promising solution. Socks that kills the culprit responsible for odor
[nopvacb] (score 10, diepte 1) Darn Tough are the best!! And lifetime warranty
[noq3ey2] (score 5, diepte 0) Wash you feet and inbetween toes. 100% wool socks. Wool socks don’t smell
[nopuwjl] (score 4, diepte 0) Put your shoes in a shopping bag and throw them in the freezer. Kills odor causing bacteria.
[norqfly] (score 4, diepte 2) Merino is an actual game changer for clothing odors. Have some shirts that I could wear all week without them becoming concerningly smelly vs cotton which takes a day or two.
[norssdp] (score 4, diepte 1) When's the RCT being published?
[nopwood] (score 4, diepte 0) If you're doing 10-14 hrs every day (ie you're on service), your shoes will never really stop growing bacteria as there isn't enough 'downtime' so to speak. On top of what you're doing, get another pair of shoes and rotate. You will see the difference.
[nopxny0] (score 4, diepte 0) Sodium Bicarbonate (baking soda) sprinkled in, will eliminate any odour even after 12 hours pacing around the entire hospital, and keep it away.
[noq0h8o] (score 4, diepte 0) Wool socks. Not cotton , not synthetic. Wool breathes, wicks moisture, diesnt stay damp.
[noq0uox] (score 4, diepte 0) I use the Dr Schols food spray every morning
[nopv5fe] (score 3, diepte 0) I don’t work as long of shifts as you, but helps a lot to wash your feet when you get home. That was a game changer for me. I did it every time I could smell my feet, now I hardly wash them but they don’t stink anymore
[nopvnx4] (score 3, diepte 0) I threw little miconazole powder in my shoes 6 months back...

Worked wonders.
[nopx6q8] (score 3, diepte 0) Lysol spray your shoes every now and then, bring a change of socks, and wash your feet with benzoyl peroxide wash to kill the odor-causing bacteria. For chronically stinky feet, a bit of daily clindamycin solution helps.
[nopyaek] (score 3, diepte 0) Lots of good suggestions here. I also use pumice stone on feet daily in shower
[noq2ks6] (score 3, diepte 0) Wool socks. Period.
[noq3jfr] (score 3, diepte 0) Baking soda
[noq3rb6] (score 3, diepte 0) Exfoliate your feet regularly! Each time you shower, use a foot file on the bottoms of your feet. Use a cuticle pusher/scraper to gently work around the nail beds and under the toenails to remove dead skin cells. Dead skin cells can hold onto yeast and bacteria, so keeping that area clean and smooth really makes a difference. I’ve been doing this for years, and it has truly been a game changer.
[nopsoe0] (score 2, diepte 0) Thank you for contributing to the sub! If your post was filtered by the automod, please read the rules. Your post will be reviewed but will not be approved if it violates the rules of the sub. The most common reasons for removal are -  medical students or premeds asking what a specialty is like, which specialty they should go into, which program is good or about their chances of matching, mentioning midlevels without using the midlevel flair, matched medical students asking questions instead of using the stickied thread in the sub for post-match questions, posting identifying information for targeted harassment. Please do not message the moderators if your post falls into one of these categories. Otherwise, your post will be reviewed in 24 hours and approved if it doesn't violate the rules. Thanks!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Residency) if you have any questions or concerns.*
[noz4om5] (score 2, diepte 1) Came here to say exactly this, OP! They’re pretty expensive, but you can sometimes get them on sale (open packs at Dick’s Sporting Goods or websites like GOVX).

Their lifetime warranty is no joke either. Even if you wear them out through typical use, they will send you credit for a fresh pair once they receive your old ones in the mail.
[noq71pd] (score 2, diepte 1) Wash your feet thoroughly every time you shower with ketoconazole soap or shampoo.
[nopvydc] (score 2, diepte 0) foot powder and change socks
[noq5ggc] (score 2, diepte 0) Breathable shoes. Change of socks. Honestly fresh socks and underwear half way through a 24 really brighten up the mood. *I don't work 24s anymore, at least not right now.
[noq893c] (score 2, diepte 0) Foot powder in shoes daily.
[noqg2re] (score 2, diepte 0) Hibiclens (or use benzoyl peroxide) to wash the feet 3x/ wk or less, always dry your foot especially interdigital spaces after showering, fungal foot spray (not the powder), bleach your socks, Lysol spray shoe and allow to dry overnight. Signed DPM resident
[nor18ux] (score 2, diepte 0) Powder deodorant spray
[notgk3c] (score 2, diepte 0) Wool socks, Dr. scholls odor eater insoles, chlorhexidine soap your feet nightly
[notmais] (score 2, diepte 0) Never wear synthetic socks. Always just cotton or other natural materials. Treat the fungus you probably have with ketoconazole shampoo, treat the shoes you wear at work too, do antibacterial wash/spray. I wear Crocks now, they seem fine, not really that breathable as I thought they might be but I can get my feet out of them whenever which helps. I switched from sneakers to them this year and they are totally cool.
[nor66a6] (score 1, diepte 1) So I should stop cleaning my feet in the cafeteria?
[nosq4qi] (score 1, diepte 1) This with the injinji liners is a winning combo for me.
[nopv2ah] (score 1, diepte 0) Fresh socks
[oo5z7se] (score 1, diepte 2) so.......the socks kill the person wearing them?? got danggg thats ruthless lol
[noq8up2] (score 1, diepte 0) I’m really picky about socks and wool makes me itch. I had this issue at the start of intern year and I switched to only bombas at work and my super Birki clogs and have had zero issues since working 28 hours in the same socks
[noqbp1q] (score 1, diepte 0) Clean your shoes. That’s the biggest source of the smell.

Spray it down with Lysol.
[noqc69a] (score 1, diepte 0) When you shower, do you specifically wash your feet and keep your toenails trim? 

How often do you buy new socks and shoes? 

What type of detergent do you use? 

The older I get, the more I have realized how the details matter in how I perform my basic care and how well everything holds together for a shift. 

If youre an individual who struggles more with body odor, having a few touch-up items in a fanny pack really goes a long way. 

I have some beard care items, deodorant, and a toothbrush, mouthwash, and floss in mine. I have friends who pack extra socks. 

I have always had work shoes that I rotate with my runners, and I replace them at least annually, if not sooner. I also wash my shoes if they have any odor, and I always keep a box of baking soda handy by my shoes if I think I need to deploy some overnight in a pinch.
[noqt3v9] (score 1, diepte 0) Leather shoes and wool/wicking socks
[nor0z28] (score 1, diepte 0) Odor eaters
[nor4a4c] (score 1, diepte 0) Wool socks or Birkenstocks to let the dogs breathe
[norty62] (score 1, diepte 0) I had this problem. Merino wool socks really helped. Vinegar foot soaks may have helped as well. My shoes are mid breathable but comfy so I didn’t change them
[norv6z1] (score 1, diepte 0) Antiperspirant, works wonders.
[nosiwky] (score 1, diepte 0) Showering is not enough. You have to manually scrub and rinse your feet with a good soap/solution. That's going to help a lot more than many of these powders and sprays that just mask the cause. Wash your shoes as well but let them completely dry before wearing them again. If your shoes are too far gone/rotten then you may need to reset with new shoes but don't ever wear them with smelly feet or else you'll just start the cycle again.
[nosjsju] (score 1, diepte 0) Bro you ever wash your shoes?
[nosqlz3] (score 1, diepte 0) hibiclens foam several times per week, leave it on for a few min before washing
[noy1ykm] (score 1, diepte 0) I bought activated charcoal inserts for my shoes on Amazon. Helps deodorize them when I don’t have them on
[noymjh6] (score 1, diepte 0) bad smell in shoes is almost always because of bacteria buildup in the shoes. You have to completely wash your shoes every so often or cover it in alcohol (although idk how you would do that). Having clean feet/socks but bacteria-filled shoes will not work, the heat and any moisture will just make them start smelling strongly within a couple hours.
[np9tmhf] (score 1, diepte 0) Everyone here is saying to rotate shoes when that’s not even addressing the root issue - you need source control. Do your feet smell as well? I had the same issue and getting sprays/baking soda to fix my shoes didn’t work, I was also changing socks and showering daily. I got athletes foot cream from target and after showering (and DRYING my feet and in between my toes) I applied the cream every morning. Switched my socks to 90% cotton socks from Amazon. After I fixed that issue (resolved in like 3 days), my shoes went back to smelling normal.
[npmml0o] (score 1, diepte 0) make sure your using a high quality breathable walking shoe

ventilation matters

also two pairs to rotated and breath
[okxsyf4] (score 1, diepte 0) Lapula's socks did it for me. 

Im a Chef and we share dish responsibilities most nights, so my feet are constantly just gonezo. 

Got these socks on a whim, my MIL recommended them to me because she uses them for golf. 

Night and day difference. Changing to new socks in general can help; but I can say confidently this is the best overall change Ive ever made in my career. Feet dont stink, shoes dont stink as bad, and somehow the damn socks dont stink like a 10 hour soggy kitchen shift should make them smell.
[omfweg1] (score 1, diepte 0) I tried almost everything to get rid of my foot odor — shoe sprays, vinegar foot soaks, new socks, and even new shoes — but nothing worked until I tried the $1.25 athlete’s foot cream from Dollar Tree. That completely solved the problem. About six months later, the odor came back, and the same cream cleared it up again. Even if your feet don’t show obvious signs of a fungal infection, it might still be worth trying.

=== THREAD cb2pv8 ===
SUBREDDIT: r/pharmacy
DATUM: 2019-07-09  SCORE: 28  REACTIES: 52
TITEL: I [24M] am starting my first job as a retail pharmacist and am looking for recommendations on footwear
POST (source_id=post):
I previous worked as an intern in a hospital so I would just wear scrubs and sneakers and never had a problem with 12,000+ steps in a shift. After a few days of training in the retail store, I've noticed my feet are getting extremely fatigued from just standing for 9 hours. 

Currently I'm wearing a 5 year old pair of dress shoes from Kohls which clearly is not helping. Now that I'm looking for a new pair, I was curious what other users in this sub enjoy wearing. 

Are there a certain brand/pair of shoes that are comfortable by themselves? Should I go for a pair of inserts and just buy whatever pair I like? If I go the inserts route, any recommendations? 

For reference I'm 155lb with no flat feet or support problems, just looking for comfort!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[etcmq8v] (score 43, diepte 0) I just wear adidas ultraboosts. No complaints of feet problem or corporate. Although running shoes paired with dress pants don’t look appealing, I’d rather be more comfortable. This ain’t high school anymore.
[etcxotm] (score 11, diepte 1) Yeah I used to be so 'fashionable' as a student with my cute dress shoes but those dont cut it anymore. I wear ultra boosts as well and so far they're the best shoe I've tried.
[etcmw26] (score 11, diepte 0) I love my Danskos. Many 10-14 hour days in these babies. Oddly enough I wear a woman’s pair as they fit me better than the men’s. They take some time to break in, but once you do, you will never go back
[etcpqff] (score 10, diepte 0) Crocs flats. Don’t knock it til you try it.
[etd56rq] (score 9, diepte 1) This + Compression Socks. I bought six pairs of 20-30mmgh socks on amazon for 40ish bucks. (Cheap yes, but they have held up really  well.) My leg, foot, and lower back pain disappeared within two days. Just make sure the shoes fit loose. That is they key. You *don't* want them to fit snug.
[etdfeh9] (score 6, diepte 2) Don’t get ultraboost 19 just get the regular ones. The 19 are too tight and I can’t wear them longer than a couple hours before the sides of my feet are on fire. $200 down the drain
[etcn33a] (score 6, diepte 0) Cole Haan. (They’ve got a few different lines but I personally like the Zero Grand.) Allbirds. Adidas ultra boost.
[etcoqmq] (score 6, diepte 0) I've been wearing Skechers Go Run Forza 3s for about a year now and I LOVE them. Those + compression socks and I can stand for days. I usually stand for about 10 hours (minus bathroom breaks) and my feet literally never hurt (my back and neck on the other hand...). I also wear them when I go to the gym so that's a plus.

I've heard great things about adidas ultraboosts as well but I personally haven't tried them. Can't go wrong with either imo.
[etcy0tu] (score 6, diepte 0) I love my dress shoes from Clark’s. They are the most comfortable dress shoes I have ever owned. If you are looking for sneakers, I am a fan of ASICS.
[etdqhsq] (score 5, diepte 1) Going on 10 years in danskos and compression socks (multiple pair, obv).
[etcv4hb] (score 5, diepte 0) If you want the "business", try Brooks or Cole Haans.
If you want the comfort, try Adidas Ultra Boosts (walking around), or NMD R1s (standing more than walking around).
[etdin0q] (score 5, diepte 0) I'm a huge baby with my foot pain from standing and have gone through some decent length to find some comfort.

I've been wearing New Balance for a while - the 928s for the past three years that I'd buy yearly, now I'm going with the 990s. They may seem rock hard, but that support is actually gonna do better than something super squishy. I'd also have shoe inserts with them - some Spenco Max Supports that I would change q 3 months. Spenco has some good stuff, which is surprising for some Amazon specials. I'm using different ones now to work better with the new shoes (Superfeet greens). For my brown pair I have Drew Toledos - most comfortable "dress" shoes I've had. Other comfortable dress shoes are Eccos, but standing on them all day can still cause some pain. Compression socks are recommendable - it prevents some of the blood pooling in the legs that can cause fatigue.

I have been to a few comfort shoe stores - the ones that measure your feet all up with equipment that measures your feet in all directions. They are quite helpful and get you a good pair of shoes, but sometimes overprice their shoe inserts. Best take-away from those is to figure out your arches - whether you have them or are flat-footed- and getting the shoes / inserts that go with your foot type. I have high arches

Also, shoes and inserts don't hold up very well support-wise if you're standing on them all day. They may only have a few months to a year before they lose the intended degree of support - you may have to start getting new shoes more often.

Or you can try to get a stool. It's a hard sell for most retail pharmacy positions though - I sprained and broke my ankle in February, so I'm gonna ride that excuse as long as I can.
[etdxw3x] (score 4, diepte 1) >wasting $400+ on an ugly and garbage shoe like a Yeezy

Why?
[etd62po] (score 3, diepte 1) Ultraboosts as well. I found a pair that didnt look sporty and more professional looking.
[etdjt9r] (score 3, diepte 0) Allbirds tree runners in all black. Subtle enough to pass for business casual, lightest most breathable, comfortable shoe I’ve worn.
[etdrdf8] (score 3, diepte 0) Ecco are by the the best shoes I have ever had for being on my feet all day-it does not matter which style-
[ete2p1s] (score 2, diepte 1) \+1 for Ultraboosts. I also use the supefeet insoles as well. Close runner-up would be Allbirds. Its nice to not worry about socks sometimes.
[etef6y4] (score 2, diepte 4) Oh mine probably should have been replaced before that haha. I def recommend replacing them sooner than 4-5 years BUT they can function for that long before the staples start giving out, I can attest to that 😂 I buy this deodorizer stuff on amazon that seems to work well with the less than fresh aspect
[etcuk1n] (score 2, diepte 0) I had great success with Johnston and Murphy trampoline support system dress shoes. They’re refurbishable too.
[etczaf3] (score 2, diepte 0) I was wearing some Adidas EQT 93/17 but recently switched over to New Balance 990 v5. Boost is great, but I much prefer the support from the New Balance 990s when standing all day. Quality is also top notch, so I feel like they will last a long time.
[etdxsh5] (score 2, diepte 0) Anyone have sock recommendations? Anti-odor preferably? 🤢
[eteyhok] (score 2, diepte 0) MD anesthesiologist. I started wearing dansko clogs in medical school about 8 years ago during my surgery rotation where I was on my feet for 8 hours continuously. I am on my second pair. They take some getting used to, especially for guys because they don’t fit snug and there is a bit of a heel on it.
[etf6irn] (score 2, diepte 0) New Balance are very good sneakers at that but generally I would try an insole like Powerstep or Superfeet you should have access to those at the pharmacy

https://podiatryadvice.com/best-orthotics-or-insoles-for-standing-all-day/
[etd0f7w] (score 1, diepte 1) +1
[etfo8b6] (score 1, diepte 2) Are you saying you don’t wear socks with your Allbirds? Any reason why? Just curious - my husband got a pair recently but hasn’t really worn them out yet
[etg58cd] (score 1, diepte 3) That is correct, no socks with Allbirds. I have the wool ones that already feel like socks. I honestly hate socks/stockings so whenever I have the opportunity not to wear them, I take it. They're easily washable just takes a couple days to dry.
[etduppr] (score 1, diepte 2) Yep. Finally replaced my old pair after 5-6 years and thousands of hours of use
[ete8yyf] (score 1, diepte 3) I tend to replace mine because they start to smell... ummm... less than fresh... before they look or feel worn out.  I'm on my 4th pair right now.
[etcn5ks] (score 1, diepte 0) New Balance.
[etcq75f] (score 1, diepte 0) yeezy boost 350
[etczfyq] (score 1, diepte 0) Timberland all the way
[etd7pfd] (score 1, diepte 0) I'm wearing work boots.  


I have arch problems and support problems and I'm double your weight.  


But they're still comfortable unsurprisingly being things made for people on their feet all day heaving heavy crap around and doing much more strenuous work.
[etd8fjf] (score 1, diepte 0) Hoka oneones are like walking on clouds.
[etdif7y] (score 1, diepte 0) I wore doc’s for a while since they looked classy but they are very uncomfortable during long shifts, I wear nike fly knit so I can breath & they help with my wide feet, I got them a few years back so they’re broken in but they are the most comfortable due to their stretchy material & it allows my feet to breathe!
[etdj765] (score 1, diepte 0) Crocks really aren’t that bad. We wear them in our clean rooms and other than the fact that my foot sweats a lot in them they’re very comfortable.
[etdmsz1] (score 1, diepte 0) I wear sketchers go walks that are all black with memory foam sole.  It might be too informal for some companies, but fuck them.  Any company who wants to make you stand for 12 hours a day in leather shoes is a turd company.
[etdr4ni] (score 1, diepte 0) Rockport makes good dress shoes that are comfortable. I can’t do the tennis shoes with dress pants thing.
[etmhrrt] (score 1, diepte 1) This guy knows! Ecco are best I've tried
[etduo2w] (score 1, diepte 0) Adi Ultraboosts or nothing.
[etduodz] (score 1, diepte 0) [Shape ups](https://i.imgur.com/mWOLxnr.png). Get those juicy gainzzz while working.
[etdxxqw] (score 1, diepte 1) Except those are a scam
[ete94qn] (score 1, diepte 1) Vim and vigr are my favorite, but quite pricey.

Avoid the nylon ones if you're concerned about odor...stick to the cotton or wool.
[ete5cbf] (score 1, diepte 0) LEMS. The only shoes I will wear for anything and everything. Minimal and zero drop
[ete7qm5] (score 1, diepte 0) If you want tennis shoes, Brooks > boosts. I've tried both and there is no comparison.

Otherwise, I wore nicer workboots + insoles, Allen Edmonds, Aldens, solid construction.
[etee2sn] (score 1, diepte 0) I came from the warehouse floor before I worked in pharmacy, so I kept wearing my work boots for a while. On my full days now I wear Red Wing Iron Rangers or my Blundstones.
[etegruj] (score 1, diepte 0) Nike Vomero with super feet inserts and compression socks. Well worth the investment!
I toughed it out in dress shoes for a while, but it messed my feet up pretty bad. My feet haven’t hurt since switching 3 years ago
[etezxmq] (score 1, diepte 0) ALLBIRDY
[etg4qnz] (score 1, diepte 0) Go to a full service shoe store. Not something in the mall that sells all brands of shoe. 

Get measured length AND width and try different shoes.

I finally sprung for a pair of Allen Edmunds a few years ago and never looked back. I have multiple pairs I rotate through now.
[etg9vbr] (score 1, diepte 0) I rock Crocs but I put another insert in them. Can work 12 hours no problem. And I’m independent so I get a break!
[ethcm6r] (score 1, diepte 0) [Sign the Petition](http://chng.it/6Z7dm962V9) sign this everyone!!!
[etjmcbd] (score 1, diepte 0) My wife just suggested I switch to AllBirds.  They are a real nice fabric material that you don’t really need socks to wear.  Very comfortable but firm enough to stand for a 12-hr shift.  

PLUS!  They are super quiet so I feel like a ninja walking around.
[etcsma4] (score 0, diepte 0) dude straight up, go for brooks.  Literally the best shoes, i will never go back to nike, addias, or any other brand for running shoes

