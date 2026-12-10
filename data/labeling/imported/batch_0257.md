# Label-batch batch_0257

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
Schrijf het resultaat naar `batch_0257.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: bggn03, ybtw30, 1jynose, 1baer12).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD bggn03 ===
SUBREDDIT: r/goodyearwelt
DATUM: 2019-04-23  SCORE: 124  REACTIES: 44
TITEL: Five-Year Review: Thorogood Moc-Toe in Tobacco (814-4200)
POST (source_id=post):
I know there's been a lot on Thorogoods on this sub. I read a great review about four or five months ago—but I thought I'd share mine as well. While I included most everything here, [the full review with a bit more background info on the boots, why I bought them, and some Thorogood brand history is on Stitchdown.com](https://www.stitchdown.com/brands/thorogood-boots/thorogood-moc-toe-boot-review-red-wing-comparison/).

&#x200B;

[Pics first, obviously](https://imgur.com/a/EvAiKQB)

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**THE BRASS TACKS**

**Shoemaker:** Thorogood (owned by Weinbrenner Shoe Company)

**Model:** 6-Inch Moc-Toe in Tobacco leather, model 814-4200

**Price:** $165 when purchased in 2014 from Moulded Shoe in Manhattan, around $195 now

**Years Worn:** Five

**Worn How Often?:** At least 2-4/times week, every week, although many of those days have been for a three-mile dog walk in the AM before switching out to other footwear during the day.

**How I Cared for Them:** Cedar shoe trees occasionally inserted when not being worn following hard wears; wiped down and brushed with a horsehair brush after getting muddy; full Red Wing mink oil treatment 2-3 times per year.

&#x200B;

**LOOKS**

Again: this boot looks like a work boot, but in all the best ways. It’s definitely chunky, but not overly so. Three sets of eyelets lead to three speed hooks, and then another set of eyelets on the top, which I imagine nobody has ever even considered using. But they’re there! I love the triple stitch that runs from the vamp to the backstay, the branded Thorogood logo on the rear, and of course that distinctive little flag on the toe. The MAXWear wedge outsole isn’t the lowest profile, as it’s built for long life over looks, but it’s also not as thick as some others (which I personally find to get a little ridiculous after a certain point). The rear pull loop and classic multi-colored work boot laces (I’m on my second pair; the first ones broke maybe two years in) complete the look.

Its main limitation looks-wise is that this isn’t a boot that you can dress up in any meaningful way. But especially when kept in decent condition (more decent than mine are at this point, honestly), it can be used in the majority of casual situations, and obviously countless work boot-work ones.

**Rating:** 8.5/10

&#x200B;

**SIZING, FIT, AND COMFORT**

I was pretty certain I was going to be a 10.5D or 11D, but got sized into a 10EE at Moulded Shoe. My feet are *slightly* but certainly not crazily wide—so I worried, wrongly, about what seemed like an extreme width—and I’d never been a 10 in too many shoes of any kind since I was maybe 12 years old. So I had my doubts! But the EE also provided more space in the length than a standard D in size 10, the width was perfect, and I can confidently say 10EE was and is 100% the right size for me.

These boots, dear shoe-addled reader, are *comfortable*. I imagine a major part of that is owed to the flexible wedge outsole and high quality although not rigidly bulletproof leather, but I attribute the bulk of that comfort to Thorogood’s Ultimate Shock Absorption Footbed and Comfort Cushion insole made by PORON. It’s a dual-layer removable foam insole, unlike the leather footbed found in Red Wings and many other higher-end boots. I love how said leather footbeds on my other boots conform to my foot over time for a truly custom fit, and was a little worried that the Thorogoods wouldn’t offer that, but oh, they most certainly do. And while I haven’t come close to needing to replace the insoles in five years (there’s just a little bit of surface wear on the right insole), if you wear yours especially hard, you can grab a new pair for like $10—something you can’t do it anything goes wrong (water damage, etc) with a leather footbed.

Tip: Definitely at least consider a wider width than you might think you need, but size down a half-size or so, if you go with that.

**Rating:** 9/10

&#x200B;

**BREAK-IN**

I’d read nice things about Thorogood boots’ comfort levels out of the box, but my feet still dripped with fear—I mean, they’re work boots, right? But those nice things were all very true. When I cranked them down and walked around the shop, they felt a touch stiff, but there was literally nothing uncomfortable about them, at all. That sense of relief continued through the first true wear, and I was home already—I’d found an indestructible boot that doesn’t require a hellscape month of deep, unrelenting break-in sacrifice.

**Rating:** 10/10

&#x200B;

**LEATHER AND CARE**

The leather wasn’t something I spent hours rubbing against my cheek right out of the box, but it’s definitely softer and more supple than you’ll find in many work boots. Over time, Red Wing moc toe boots may give you longer wear and form to your feet a bit more, but five years in my Thorogoods have withstood a ton of abuse and only have a few scuffs that probably would’ve happened no matter what leather was on there.

Like I said, I’ve worn these things very hard and with essentially zero care for what abuse I’m going to put them through: chainsawing trees, yard work, walking a dog in an extremely muddy park work. And it shows. Five years in, the toe shows significant creasing, along with a few other parts of the upper. That might be because of how hard I wear them, or, possibly, because of the quality of the leather itself.

But you have to remember that Thorogood Moc Toes are $185 boots designed to hold up in general under extreme work conditions, not dress boots made of shell cordovan that are designed to stay beautiful—and be babied. The other issues are some unfixable scuffs along the toe on the right boot—*definitely* because of what I use them for—and some coloration differences thanks to wear on the medial rear around the heel area.

&#x200B;

But all that is honestly to be expected and in no way troubling, and on the whole they’ve held up incredibly well. The leather always bounces back from a hard, muddy wear, and has developed a wonderfully deep patina over time. 

Like most work boots, they’re unlined, but wearing them with dress socks isn’t exactly encouraged, so no points deducted there. When they get a little sad every three or four months, I treat them with a moderate dose of Red Wing mink oil, which perks them up in a major way at the expense of the leather darkening a shade or two, but a week or so later they shift much closer to their original color.

**Rating:** 7.5/10  

&#x200B;

**OUTSOLE**

The polyurethane MAXWear wedge is designed for workplace conditions with slippery floors, and it definitely fares well on most surfaces when wet. That said, I would NOT recommend them as your snow or ice boots—the tread isn’t deep at all, and it obviously wears down over time. But pretty much anything else, these guys can handle. I climbed a fairly challenging 1000-foot-vertical-rise mountain (in the dry climes of Joshua Tree, in very nice weather. Also it turns out that there’s more than one Joshua tree in that place! Like, at least a dozen of them) and they held onto every step just fine. Are they as high-end as Vibram’s Christy wedge outsole used in some more expensive similar boots? Technically no, but you’re honestly not likely to notice.

Over time, the once-white outsoles will definitely get discolored by picking up whatever you’re walking in, but you can scrub them back to something closer to where they started if needed. Or just walk in white paint every now and again. I also know someone who uses Mr. Clean Magic Eraser on his. I tried it on mine and it seemed to work pretty well, but it was just turning into too long of a process considering I was going to do something horrible to them the next day, and so I gave up. But again, it seems to work. The key ingredient, I believe, is magic. 

**Rating:** 8.5/10 

&#x200B;

**CONSTRUCTION AND DURABILITY**

If there is shit to be kicked, you needn’t be afraid of kicking it with your Thorogood Moc Toe boots. While certain parts of my boots are in less-than-new shape five hard years later—especially the toe-scuffing I mentioned above in the Leather section, and a few stitches near the toe and top of the boot that have have loosened ever so slightly—the overall boot is still eager for more. The soles have worn down at that ol’ 45-degree angle that most of my shoe soles do, but I’m pretty sure I’m still multiple years away from a resole. Aside from a bit of surface abrasion, the insoles are no worse for the wear and have never been more comfortable.

The boots are Goodyear storm welted, which adds a second stitch between the upper and midsole for additional waterproofing, and of course allows for the re-soling mentioned above. I’ve been unable to get a response from Thorogood, but I believe the welt itself is some form of plastic—not the leather welt you’ll see on many more expensive boots of this style, most notably Red Wings. However, I’m fairly certain that it may be an intentional choice because it—in addition to keeping costs down—holds up well to liquid abuse that plagues job sites. I’ll update if I hear back. Either way, there doesn’t seem to be any major impact on comfort or longevity, at least at this point. We’ll see how they hold up over the next five years.

The leather upper has withstood sawdust, paint, power sanders gone astray, many different kinds of beer, getting completely caked in mud (and not getting cleaned all that quickly), and, once, becoming completely saturated when I got caught in the real-life equivalent of a storm that *almost* ends the protagonist’s grand hopes in a movie about sailing around the world (don’t worry, they survive and win the race or whatever was happening). Oh, and a teething baby who loves delicious, delicious boots. Do they look brand new? Oh lord no. Are they beautiful in the way that only a pair of work boots sitting next to a stack of freshly split wood can be? Absolutely—especially with a fresh mink oil treatment.

**Rating:** 8.5/10

&#x200B;

**VALUE**

I bought these for $165 five years ago, and they’re about 20 bucks more now. For what I’ve gotten out of them considering what I’ve put them through, I can’t imagine there’s a better value out there in boots, period—especially considering that Red Wing mocs start at $290, and you just see fewer Thorogoods on people’s feet than the Red Wings.

Now, might I own a pair of Red Wing 875s one day as well? Probably! But I feel like they’re a totally different boot, one that would live a slightly more dignified (although possibly less rewarding) life—for me at least. And while I revere Red Wings and recommend them endlessly (and currently own two pairs of Iron Rangers, plus a pair of chukkas that I loved but gave to my brother in law because they just didn’t fit me right in the toe, and he’s just a swell dude), there’s little chance I invest in a pair of their moc toes before I buy those 8-inch Thorogood round steel toes to handle the serious shit.

**Rating:** 10/10

&#x200B;

**FINAL TAKE**

A timeless, unflappable, adaptable, deeply comfortable boot. I’ve recommended them to maybe a half-dozen close friends over the years, and they are all very happy people (in general, but also about the boots).

If I had to go back and do it again, **I’d buy the Thorogood Moc Toe 6-Inch boots 10 out of 10 times, then try to find additional times to buy them again**.

**Overall Rating:** 8.9/10

&#x200B;

Thanks for reading!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[elkq3h2] (score 16, diepte 0) I was just given a $200 allowance for steel toe boots and went with the 6" Moc in Tobacco.  They're a lot lighter and more comfortable than other steel toes I've worn over the years.
[elkozb6] (score 10, diepte 0) Love the Thorogoods! I wear them over my 875 for vacations. Super comfortable for huffing around.
[ellcvye] (score 10, diepte 1) > Okay seriously, what is the deal with the top eyelet?!?

[Logger's knot](http://www.silkysaws.com/site/PKnots/LoggersKnot.jpg)
[elkqliv] (score 7, diepte 1) I was given $150, and I paid extra to get their 804-4205 steel toe Wellington. Couple days of breaking in, but they're amazing now.

[https://www.thorogoodusa.com/product/804-4205/](https://www.thorogoodusa.com/product/804-4205/)
[ellcay5] (score 7, diepte 1) Try them in person. Most people who are concerned with the "clown shoe" look want boots that are a slimmer profile than dress shoes.
[elkqtte] (score 6, diepte 0) I have a pair of 804-4203. Thorogood boots I believe to be some of the best value propositions in the GYW boot world. They will not dress up like you said, but they are a statement when paired properly with casual outfits.

Question though, when needing to get resoled. Can one get a traditional heel and outsole, or do you have to get another wedge?
[elkv3m2] (score 5, diepte 1 OP) Whoops! Realized that was a very sloppy typo in the original draft that got carried over to the GYW post. Corrected in the story but can't change it here (I think). I purchased them in 2014—sorry for the confusion.
[ellcwvl] (score 5, diepte 0) Man, Thorogood makes great boots, and they're all union-made, to my knowledge. I've seen a lot of people start out on Red Wings, then switch to Thorogoods and never look back. 

The top eyelet is super funky. What the hell is the point of that?
[ellirfz] (score 4, diepte 0) I got 8 inch moc toes two years ago and my only regret is not getting two pairs and having one to beat up and one to wear casually.

I picked them specifically because they didn't have a liner (I can take off or add socks) and they didn't have that flimsy cushion around the top that I'm sure only exists to rub through and be destroyed.
[elm9al2] (score 4, diepte 0) I’ve had these exact boots for about 3 years. I’m hard on my boots and these are so comfortable. Great boot!
[elkt7rs] (score 3, diepte 1 OP) They're Goodyear welted so you a good cobbler can essentially put on any outsole/heel that you want. [This is a Thorgood Roofer with a Vibram Gloxi-Cut sole](https://www.instagram.com/p/BoD0cgjlFHs/?utm_source=ig_share_sheet&igshid=1bk9o1nsuyo9c) from one of my favorite re-soling Instagrams, Schuhgott Custom Shoe Repair in Cologne, Germany. I'm sure if you scroll around you'll find some Thorogood Moc-Toes on their feed too. They do a TON of cool stuff with Red Wings—pretty cool to see Iron Rangers with a completely different look. I'm definitely considering doing something special and unique for my IR 8111s when it's time.
[elkuup6] (score 3, diepte 0) How've you worn these 5 years if you purchased them in 2016?

Edit: spel guud.
[ell6hg3] (score 3, diepte 0) I tried to skim quick as I’m short on time, but have you resoled them yet?
[ell9e12] (score 3, diepte 1 OP) I have not—the tread is definitely worn but still very much there, so they haven't needed one despite spending tons of miles on city streets. May still be a year or two away, honestly.
[ell7p93] (score 3, diepte 0) I want a pair of moc toe boots, and I looked into the Red Wing Moc Toes 6" as well. However, one Reddit commenter said they look like "clown shoes" at how bulbous and big they are on your foot, and I could never shake that image from that moment on. Do these also have that "clown shoes" sizing/proportions?
[ell7vwk] (score 3, diepte 1) No. More often than not the “clown shoe” description comes from pics of the boot from an ant’s-level view of the boot, which accentuates the slight upturn in the toe. Nobody actually looks at footwear that way IRL
[ellcv79] (score 3, diepte 1 OP) It's solid stuff and the leather is made to hold up to it. And a tin of it will last for like 100 years. Just always be careful not to overdo it, it can be easy to get carried away. You can always add another coat if you feel like they needs it after it settles in and gets a good brushing! I'm actually considering trying something new next time I condition them (not because I'm unhappy with the mink oil, just...because why not, really), so I'll let you know how that goes too.
[ellh16x] (score 3, diepte 3) For reference, I literally googled `speed hooks with top eyelet`. Found [this link](https://www.bladeforums.com/threads/speed-lace-question.1379056/) then googled `loggers knot` and found that image reference. Not something I knew off-hand lol but I had found a similar thing related to the extra eyelet you see on [running sneakers](https://www.rei.com/content/dam/images/Expert%20Advice/2017/02/running-shoe-laces_runners_loop.jpg) a long time ago and was curious about this similar concept on boots.
[elks554] (score 2, diepte 2) I bought those same boots a month ago.  Most comfortable boot I've ever worn.  Sadly I did buy a half to full size too large.  So I get some heel slippage on my left foot (might go away with break in) and a lot of slippage on my right foot .  I'm hoping some thicker insoles will help.  At any rate, they're mostly for welding.  So I'll be standing or walking short distances most of the time and it shouldn't be a huge deal.  I'll definitely be replacing with the same boot, just a smaller size.
[elkqxeg] (score 2, diepte 1 OP) Oh yeah? As I mention in the writeup, I'm keen to pick up a pair of 8-inch steel Thorogood round toes, but in an idea world I'd be able to wear them for at least a little bit more than just the beat-'em-up work stuff that's their primary purpose. The 6-inch isn't too much to lug around town when off-duty, too?
[elkrcyl] (score 2, diepte 2) No, they're fine.  I have a pair of steel toe Chippewa Apache's and they weight quite a bit more than the Thorogood's.  I actually wore them on a dog walk within the first few hours I bought them.  I'm also an IT guy with 19 sites and a few hunded employees by myself.  I'm walking a good part of the day, most days, and these are great.
[elktmzp] (score 2, diepte 4) If you're looking for a Thorogood round toe, consider the Beloit model from their 1892 line. Milworks still has them marked down to $200. [https://milworks.co/collections/thorogood-boots](https://milworks.co/collections/thorogood-boots)

I'd love to hear a comparison between their dress line and workwear line.
[ell6mdd] (score 2, diepte 6) The 1892 Collection is one of my favorite lines!  Great review dude!
[elks41k] (score 2, diepte 1) You can definitely convert a wedge sole to regular sole and heel.
[elksuhe] (score 2, diepte 1) I'm no expert, but I've read of others interchanging outsoles.
[elkz53d] (score 2, diepte 2 OP) And I CAN edit the post...it's been changed. Thanks for the catch.
[ellckta] (score 2, diepte 1 OP) Strong agree with u/JOlsen77 — definitely not clown shoes. It's not as if they have toe spring or anything like that. And over time that moc toe settles in and loses some of its form. If you see (non-steel-toe) Thorogoods worn really hard by construction workers the toes end up much wider and flatter with wear, especially if you don't use shoe trees.
[ell7poj] (score 2, diepte 0) I'm going to have to try the mink oil. Mine are in better shape than yours after 5 years due to less wear, but don't have that oiled look yours do. Love it!
[ell9yn8] (score 2, diepte 0) Okay seriously, what is the deal with the top eyelet?!? How are we 'supposed' to be using that after 3 speed hooks?

 I have had a similar pair for about four months and got so sick of either having to lace the eyelet or have long laces/loose upper ankles that I paid a shoe repair guy $30 to swap in speed hooks, certainly glad I did, but feels like I am just fundamentally not understanding something about those eyelets
(17 reacties met lagere score weggelaten)

=== THREAD ybtw30 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-10-23  SCORE: 8  REACTIES: 44
TITEL: What are some good shoes for my flat feet? My feet are wide. Barefoot or any shoe recommendations, Also my feet hurt when walking or running.
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[itik3qo] (score 15, diepte 0) Shoes, barefoot or otherwise, aren’t really going to help. You need to talk to a podiatrist or physical therapist
[itiq75c] (score 14, diepte 2) To be blunt, fixing foot and arch strength takes time and if you just give up on it now then you'll continue to be in pain or require surgery. I've been working on mine for almost two years now and I still have a long way to go, I'm 33.
[itiow2o] (score 10, diepte 0) There's tons of free foot/arch strengthening information on the interwebs. Look up @gaithappens on instagram
[itiknvc] (score 9, diepte 1) Ya there’s an issue with his arch. Or lack thereof.
[itirphn] (score 8, diepte 4) Then I'd suggest reaching out to one of those instagram podiatrists that actually want to help you correct your feet issues through exercise rather than surgery.
[itiol91] (score 5, diepte 3) see if you can fit it into your budget in any way. Health is a priority as you want to avoid living in pain. 

Find a good podiatrist who will customize the approach to you based on reviews or a phone call.
[itit7eb] (score 5, diepte 0) Flat arches aren’t genetic. Unshod populations don’t experience flat arches. 

Your ligaments supporting your arch  have been weakened, and cannot be rehabilitated. 

If you wear an orthotic with arch support, it may bring you pain relief, but then you begin to limit your foot’s  range of motion, which leads to other problems. 

What’s the answer to your dilemma, I don’t know. Definitely start following gait happens on IG, like someone else mentioned. 

I found a PT through them. 

A traditional podiatrist or PT will only accommodate your existing condition with custom orthotics or recommend a cortisone shot. They don’t really tackle the issue on a fundamental level.
[itiwu1m] (score 5, diepte 0) Oof...are both feet like that?

Your feet have a pretty good natural shape...but you really need to strengthen up those arches!

Visit r/footfunction for advice. The mod there is very knowledgeable on foot mechanics, and exercise routines for them!
[itiq7lq] (score 4, diepte 5) There are some podiatrists who promote zero drop shoes, like in this interview here. He talks about working with people who are born with flat arches as far as I remember.

https://youtu.be/ne8DJmpHcfY
[itiyrsf] (score 4, diepte 4) Exercises helped me more then barefoot shoes. Grown and healthy is pretty decent he also started his journey to fix his fallen arches. My family is like you but the funny part is my home schooled little brother who is barefoot almost all the time had an arch when me and my other brother both had fallen arches that's part of what started my journey.
[itirvtv] (score 3, diepte 1) Podiatrist is just going to give him arch support shoes. 

It’s not going to fix the arches.
[itix45m] (score 3, diepte 1) To be fair it can be genetic as there are disorders out there that can lead to the inability to form an arch. But most of the people who get told they have flat feet have fallen arches like you mentioned are just weakness in muscles and ligaments. I do agree orthotics are a short term solution and should be avoided.
[itix8yl] (score 3, diepte 1) Yes both are like that, and I dont think the arch will ever lift, how do u even get it to lift?
[itj01bm] (score 3, diepte 2) I would think the proper exercise would do it, unless you have some hereditary/congenital problem where your feet didn't develop quite right. 

Ask in r/footfunction !

I found this rather impressive to say the least! This guy's feet were rough...

https://www.reddit.com/r/FootFunction/comments/kogf6n/happy_new_year_is_2021_the_year_to_begin/
[itixcw1] (score 2, diepte 3) Orthotics will make you more comfortable...but won't do anything to strengthen your feet.
[itimxh6] (score 2, diepte 0) Get your feet properly assessed by a PT or Podiatrist.

They actually do not look particularly wide to me, except in toe box area due to long toes, but your heel looks narrow......... they do look somewhat flat and low-volume though  because your instep is not fleshy at all, it's relatively flat.   You may end up swimming in wide shoes.
[itip9ur] (score 2, diepte 1) >Thanks for the suggestion bro, but ive done many exercises and barefoot stuff and I dont think my arch would ever get lifted other than surgery, if anything I feel like the arch just collapses more the older I get, im 21 right now
[itivyhu] (score 2, diepte 2) Unless it's a bone problem or genetic loose tendon issue. Then you can probably strengthen the tendons and muscles that contract your arch. When no weight is on your foot are you able to make an arch? If you have the ability to make an arch and it just collapses under any weight then there is hope. How long it will take is anyone's guess as fixing why your arch falls is a person to person basis. But the standard podiatrist answer will not help as support never fixes things long term and should be left for injury or cases where improvement is not possible. As others have suggested there are some good foot docs out there. There are also a lot of good foot exercises online these days and just walking barefoot if you're comfortable is also great. One thing to remember is your feet have had a lifetime of issues so quick fixes to get an arch back won't be the expected result.
[itiyi7a] (score 2, diepte 3) I had it since the beggining of high school, my brothers also have it, so I think its genetic, and yes when theres no weight there is an arch, but its a small arch, but there is an arch when there is no weight, when I put weight on it, it completely flattens. How do u think I can strengthen my arch? Barefoot shoes?
[itixmq9] (score 2, diepte 3) Grown and healthy is a YouTuber who did just that. I had fallen arches when I started and currently have an arch. It's not a high arch as that's just my genetics but I had fallen arches growing up all through high school and maybe earlier. But each person is different so whatever muscle weakness or ligament weakness causes the arch to fall may not be 100% the same as another. or get fixed as fast as someone else.
[itin2o9] (score 1, diepte 2) Well they charge money for talking to a podiatrist, what am i supposed to do, the podiatrist would probably just say get custom orthotics
[itip0rf] (score 1, diepte 4) Yeah but dont most podiatrists say the same thing like oh custom orthotics would be the solution, I dont think theres anything u can even do other than insoles to help with the pain. Surgery is dangerous also
[itir36n] (score 1, diepte 6) Yeah im still experiencing with them and tbh they do help with the pain. Ive tried zero drop shoes but u have to keep strengthening ur feet also, the problem is my arch is so flat that it like makes most shoes narrow so i noticed i felt the most comfortable being completely barefoot
[itir8ne] (score 1, diepte 6) I actually bought the xero prios, but I feel like I need to cut the straps to make it wider so my feet could fit better in them, my arch is so flat it kinda sticks out
[itisrr1] (score 1, diepte 7) Anya's reviews allows you to put in your foot dimensions for different options to see what brands fit your footshape. If you do decide to go down the podiatrist route for feet exercises then at least you can look up someone who wont just put you in an orthotic. There are also YT channels like barefoot strength that have exercise videos for feet and ankles.
[itio44n] (score 1, diepte 1) Most PTs and Podiatrists charge money for appointments, and i dont think there is a solution to this... The Podiatrists would probably say to use orthotics or get surgery. Surgery is dangerous and could mess my feet up even more. idk
[itj1hxt] (score 1, diepte 2) >he Podiatrists would probably say to use orthotics or get surgery.

Actually, that has not been my experience.   Find a good PT or physiotherapist who knows feet, then.  Or see if someone at a good running place that analyzes gait can at least point you in the right direction.   


Surgery has never been suggested to me, nor orthotics.    Eat rice and beans and oatmeal and save up for a consult at least.     


My plantars fascitis from 15 years ago was cleared up by changing out my shoes a few times a week, correct tape-ing with some kinetic tape, and some foot exercises.  It did take a while though.   Hasn't come back in 15 years though.
[itio609] (score 1, diepte 1) But ill try to go to a podiatrist and see what they say soon
[itj0bk4] (score 1, diepte 2) >But ill try to go to a podiatrist and see what they say soon

PAIN is an indicator.   Don't ignore it.   When you used that word, that's when I decided to respond.  GL
[itiqt9q] (score 1, diepte 3) Ive had flat feet ever since the beginning of high school, maybe even since i was born but i didnt check my feet that time, ive run barefoot, done exercises for the past two years, my foot has a slight arch when theres no weight on my feet but when i stand or run/walk the arch completely collapses, i dont think any type of exercise would raise the arch in any way, I think this is a genetic issue or i didnt develop my feet properly when i was younger, and trust me ive ran barefoot, tried insoles, done stretches, gym exercises and nothing has raised it.
[itjdamy] (score 1, diepte 2) you may not like this buuutttt my mom lost her arches when she was pregnant, and she got them back....by wearing heels around the house
[itirlfj] (score 1, diepte 0) I have never tried vibram or vff shoes, would any of those work for my feet and which kind?
[itixeul] (score 1, diepte 2) I guess the question is can fallen arches be rehabbed?  I don’t know, I haven’t seen visual evidence so far. I’d love to see some and how that person accomplished it.
[itiz6sv] (score 1, diepte 4) My brothers also have flat feet so I think it is genetic. WHat barefoot shoes do you recommend for my feet? I have tried the xero prios but I think my arch is a little wide and sticks out of the shoe, might be a little narrow.
[itizb94] (score 1, diepte 5) I personally like be Lenka champ they are wider then xero. But outside of work I like sandals a lot more
[itj5ixw] (score 1, diepte 0) https://youtu.be/DiqxwHH5DPY

https://youtu.be/bQTU1ix8Wu8

Watch these videos, they helped me a ton. The first video is two different parts, and the info in there helped me.
[itjd834] (score 1, diepte 0) I also have genetically flat feet and have been in pain. Here's my suggestions for the time in the interim before seeing a podiatrist.

Figure out where you hurt and strengthen those muscles. It takes time but it works. As for the arch, sit at a computer chair with a tennis ball on the floor and apply medium pressure to the arches using the ball on the floor and lift on the chair to get the right pressure.

I had a series of problems with my feet due to having a longer second toe. I found exercise and changing my strike and stride helped a lot.
[itjghk1] (score 1, diepte 0) You need to start working out your feet several times a week. I imagine you never stuck to this for long.
[itjm3ez] (score 1, diepte 0) https://www.youtube.com/watch?v=bQTU1ix8Wu8
[itisexw] (score 0, diepte 3) Orthotics, at their best, are a non-invasive way to nudge your physiology towards “normal”. Compared to surgery it could be a great way to improve the function of your feet

But pretending orthotics is a cure-all is dubious. That’s why physical therapy can help too
[itj8p85] (score 0, diepte 0) Sorry guys, I’m leaving this sub because there are way too many foot photos. Foot fetish folks probably trolling on here
[itja27k] (score 0, diepte 1) Im not trolling
[itjcg6j] (score 0, diepte 1) Check your dm
[itipb9m] (score -2, diepte 1) I think its a genetic issue idk tho

=== THREAD 1jynose ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-04-14  SCORE: 4  REACTIES: 44
TITEL: Best shoes for walking/standing all day?
POST (source_id=post):
Now I'm currently searching for the **best shoes for walking/standing all day** that offer great comfort, support, and durability. I want something with good cushioning, arch support, and breathability to keep my feet comfortable throughout the day.

I've come across several options during my research, but I’d love to hear about your personal experiences and recommendations. Some options I’ve been considering include:

* **Hoka One One Bondi 8**
* **Brooks Ghost 15**
* **ASICS Gel-Nimbus 25**
* **New Balance 990v6**
* **Skechers Arch Fit**
* **Nike ZoomX Invincible Run 3**
* **On Cloud 5**

If you have any personal favorites or additional insights on these shoes or others that might be better for comfort, arch support, or all-day wear, please share!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mn19p3v] (score 15, diepte 0) OK, I keep seeing things like this. What exactly is the deal here? Checking this person's profile, they have asked for recommendations for about 50 different unrelated products in as many subreddits in the past week. I'm assuming some sort of bot, but to what end?
[mmzznnf] (score 13, diepte 0) I'm a nurse and swear by Hoka Bondis but I strongly suggest going to a running store and getting properly fitted.  Not all feet are the same and what works for one will not necessarily work for another
[mmzvj60] (score 9, diepte 0) I honestly think EVA running shoes are horrible to stand in all day, too soft and break down so painfully quickly. You'll need 4 new pair per year on top of a couple pair to rotate through at a time. So many better suited shoes for that use case that will cost more up front but will be a better cost per mile over time
[mmzx8c0] (score 7, diepte 0) What do you do that requires that? We can be more specific on what would cater to you, but none of these are BIFL really. Great shoes for running and walking most of them.
[mn00tni] (score 7, diepte 0) I have tried many brands, and Merrell shoes are the best I have ever worn.  I have been buying them for 20 years.  They are so comfortable and supportive right out of the box and my feet are never tired.   I walk about 15 Kms a day for work.  Also the Vibram soles are extremely durable which means that the tread can take an extreme amount of punishment before any wear appears.
[mn1p8lv] (score 6, diepte 1) +1 on OP being a fuckface bot.  Nice find!
[mn1eskc] (score 5, diepte 1) I have some Merrell hiking shoes and not a super big fan personally. They’re durable which is good for hiking but they are not what I would describe as comfortable. My brooks ghost completely blow them out of the water when it comes to comfort.
[mmzw1wo] (score 4, diepte 0) Ive had a pair of Brooke's Ghost 15s for a couple years now, they are amazing, i ran in them every day and they are super comfortable and the quality was very good!
[mmzw2jd] (score 4, diepte 0) I’m in healthcare and on my feet all day and the only thing I can wear is Birkenstock
[mn1uvvy] (score 4, diepte 1) Automated chat bots created by brands, is much cheaper and more effective than buying ad space. Makes sense that this is the case.
[mmzxt3r] (score 2, diepte 0) Birkenstock

Dansko

Mephisto

Adelante
[mn0adm4] (score 2, diepte 1) Got the Bondi SRs for winter season and they are kick ass. Been through 2 winters and 2 summers and they're still good to go
[mn0xn8g] (score 2, diepte 1) Merrells are worth every penny. Initially I was worried Vibram might be too hard, but it’s actually really pleasant, light and durable. Can’t recommend enough!
[mn013et] (score 2, diepte 0) If you really want the best, and you really want bifl, you're going to have to get some boots, and you're going to have to be in pain for a few weeks. Anything else is just tennis shoes you'll replace every year.
[mmztd52] (score 1, diepte 0) Hello /u/Defiant_Fix8658! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[mmztd6g] (score 1, diepte 0) Hello /u/Defiant_Fix8658! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[mn1t2o5] (score 1, diepte 1) \+1 for Hoka Bondi SR, I love their Wide sizing and the comfort when walking all day.
[mn1vike] (score 1, diepte 1) This 100% 

I am walking on bare concrete 10hrs a day/ 10-15k steps per day. I also work around saltwater which destroys shoes, so I have a hard time shelling out big money for something that's going to last 3 months at the most, but I have tried x,y and z recommended 150+usd shoes and my feet didn't like them.  I ended up buying some shoes i didn't realize were actually made for golfing - Johnny O range runners at TJ Maxx for 30 bucks, they have been great so I have been buying up every used or old stock pairs I can find on ebay. Lol
[mn0a1ta] (score 1, diepte 2) Depends a lot on what you're doing. In general I'd recommend a wedge sole and avoid things that are waterproof. Water resistant will be much more comfortable and keep the vast majority of people perfectly dry. 

Thorogood, Keen, Red Wing, Danner and Carolina are good choices.

Nick's and White's are great choices.

For casual/dress boots I'd check out Thursday Boot Company, Red Wing Iron Rangers, and Grant Stone.
[mn0c6sn] (score 1, diepte 1) I agree. Something with a wedge sole will be the most comfortable on a hard floor. But leather footwear in general that can be re-soled will last decades if properly cared for.
[mn01ekn] (score 1, diepte 0) Try Oofos! They are made for this purpose (vs. running shoes which are made for running lol)
[mn1pn74] (score 1, diepte 1) My husband has them and loves them, but the soles wear out pretty quickly.
[mn06ipq] (score 1, diepte 0) I have two pairs of Hoka Mafate. They are unisex so a bit wider and comfortable with thick socks. I only got a second pair because they were a collaboration with End, and they only had one color, a green and beige one. I wanted a more neutral one. I also like that in this style, the Hoka brand is not prominent. Also the colors are not circus-inspired combos like in most other styles.
[mn07ef1] (score 1, diepte 0) Mephistopheles
[mn09pp0] (score 1, diepte 0) None are BIFL, but my personal favorites are Hokas. I love my Hokas, and I am also in a job that needs me on my feet all day. My shoes are wrecked in a year so take that as you will. But given the shit ton of OT I do and the sheer amount of physical work I do, I will vouch for them being comfortable and long lasting.
[mn0hld9] (score 1, diepte 0) People say hooka, new balance and nike, all are absolute crap if you have foot pain, those are definitely not the brands to go for they also don't hold up well either
[mn0in1x] (score 1, diepte 1) Why? What is your preference?
[mn0zaxb] (score 1, diepte 0) hykes escapes (barefoot, very lightweight (ideal summer shoe)) under 60 bucks on sale right now
[mn10s9c] (score 1, diepte 0) I have the bondi sr should be the same as the  8 super mega whatever. Can say they're very good. Insoles wear out kinda fast. They're cheaper unless they have better ones in the mainline. Either way worth it imo
[mn15u08] (score 1, diepte 0) Clarks wallabees
[mn1aic0] (score 1, diepte 0) ECCO, Keen, Wolverine.
[mn1atrb] (score 1, diepte 0) New balance 928..... Ugly as sin but cannot be beat
[mn1d2dj] (score 1, diepte 0) Crocs. Not even joking.
[mn1oznv] (score 1, diepte 0) 1. Good cushioning is a personal metric and asking online is wasting everyone's time.
2. Arch support in shoes is not a thing and asking online is wasting everyone's time.  If you want support for the shape of the bottom of your foot, you get inserts from a podiatrist or a foot store and use those in XXX shoes.

You are conclusion shopping which is the worst kind of shopping.  ASK YOUR QUESTION or better yet, use the search engine.  Without knowing any real metrics, I'd say Adidas Sambas or Nike AF1.
[mn1pew2] (score 1, diepte 0) I love love love my On Cloud 5's (now they're selling On Cloud version 6, which I haven't yet tried). I also have a Asics Gel Nimbus which I quite like, but they’re older and an earlier version. But actually I don’t think any shoes are BIFL!
[mn1raq1] (score 1, diepte 0) Nike Pegasus 41 premium
[mn1slez] (score 1, diepte 0) Not all of your list, but just last weekend I tried on Hokas, brooks, ascis, and on cloud. I have been wanting a good comfortable pair of shoes for a while now and decided to bite the bullet before tariffs lol. 

Anyway I ended up going with the hokas. I don’t think the bondi though, they are Mach 6 (unless that is under the bondi umbrella). I felt a noticeable difference in arch support than the others I tried on. 

But as someone else said, you should go get your feet properly sized! Different feet need different things.
[mn1snrb] (score 1, diepte 0) NB 990 v6.
[mn218j1] (score 1, diepte 0) Crocs

/s
[mmzu09j] (score 0, diepte 0) new balance 880/860 depending on your pronation. Vans too - their classic skater shoes.
[mmzyh5o] (score 0, diepte 0) Do you walk and/or stand all day right now? What pain do you experience now and where? Do you have a neutral or metatarsal arch? 

For me personally, running shoes suck for standing all day.

I have 2 styles of Hokas. I wear the Clifton 9 casually and when I go for my walks. I wear the Bodhi 9 shoes at conferences when I’m standing a lot.
[mn008rx] (score 0, diepte 0) Brooks Glycerine Max. Like them even more than my Hookas Bondi 8. My coworkers also liked the Nee Balance 1080’s but I found the Brooks to be slightly nicer.
[mn06h5c] (score 0, diepte 1) What kind of boots?
[mn06nm7] (score 0, diepte 0) Hoka Bondi SR

I average 15,000 steps a day and they've been game changers for me.
[mmzzh86] (score -1, diepte 1) Second this. Wear these at work too and my feet never hurt

=== THREAD 1baer12 ===
SUBREDDIT: r/nursing
DATUM: 2024-03-09  SCORE: 12  REACTIES: 44
TITEL: Help! New grad & I wanna cut my feet off! 
POST (source_id=post):
Guys my feet hurt so bad by hour 8. I have good shoes (brooks glycerin) and wear compression socks but my heels kill me by the end of the day and when I work shifts in a row I feel like I’m gonna die! And I’m spending my day off letting my feet recover and repeat. Any tips/tricks to help are so appreciated 😅 I feel like such a baby complaining but my feet aren’t used to 15k+ steps a day from working

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ku25b7p] (score 26, diepte 0) Maybe your shoes isn't the right fit for your feet? Maybe you are wide sized like me. Doesn't matter how good the shoes are, if it's not the right fit, it will hurt like hell at the end of your shift.
[ku21a4q] (score 13, diepte 0) I’m old but I’ll always swear by Danskos, they’re the only thing that keep the bottoms of my feet from burning after long stretches. I worked 72 hours this week and my feet are ok still
[ku21y24] (score 8, diepte 0) What about orthotics?  I hit over 10k+ steps per day and my feet are good to go!
[ku25aog] (score 6, diepte 0) Sometimes shoes don't work for everyone all the time. Shoes I can wear for a 50k don't work for my job. The shoes I wear at work, I hate for long distance hiking and running.
[ku30evb] (score 5, diepte 0) See a podiatrist and see if you need orthotics! You might have a foot imbalance that is causing the pain. I alternate days between sneakers, one with orthotics and one without since I have a low arch (and that tires my feet out)
[ku311g4] (score 4, diepte 1 OP) I don’t think I have a wide foot but it could be! I keep reading about feet fleet and how they’ll test your foot so I think I’ll try that to see if I’m even wearing the right shoes for my feet!
[ku2ehjp] (score 4, diepte 0) Try clustering and delegating care whenever you can. As a former tech I tried to do everything myself when I first started, but that’s just not feasible. Use your resources and ask for help when you need it.
[ku2yeta] (score 4, diepte 0) Seconding that you need different shoes. I wore Brooks for over a decade for running and loved them. But if I wear them to work, I feel like my feet are gonna fall off.


Go to a specialty shoe store, the kind that can measure/mold your feet. They'll tell you the right things to do. Different shoe brand, orthotics. They're used to dealing with the needs of nurses.


(Personally, I ended up with a brand called Kuru that you can't find in stores. They're amazing for me.)
[ku25ci1] (score 3, diepte 0) It’ll get better. Your feet just have to get used to it. You’re doing everything right.
[ku2jp42] (score 3, diepte 0) It'll get better with time. My feet used to hurt so bad I'd get home and cry. Hokas & compression socks helped. I also sit at every given opportunity. When I get home I elevate my feet & I bought some SCD like leg massagers off amazon which feel nice.
[ku1yfox] (score 2, diepte 0) Sounds like you're doing everything right. It'll get better with time.
[ku30vnv] (score 2, diepte 2 OP) I’m thinking orthotics is what I should try! Thank you!!
[ku3o0mk] (score 2, diepte 3) Mine are custom from a podiatrist. He wrapped my feet in this plastic cast stuff then sent it off. Much better than non custom.
[ku30ths] (score 2, diepte 1 OP) I do feel like since I’m new I feel bad delegating and try to do it all so I def need to be better at this 😅
[ku2gdja] (score 2, diepte 0) When I worked phleb, I would have to go to the bathroom every hour to cry bc that's how bad my feet are. Vicodin wouldn't even touch the pain. Ortho wasn't helpful. Nursing is a no go for me.
[ku31aci] (score 2, diepte 1 OP) Crocs hurt my feet for long periods, the little dots on the inside start hurting me 😅 I wish!!
[ku2mdl3] (score 2, diepte 0) Compression stockings (my favourite are sockwell) and Calzuros with insoles. Never ever sore feet/legs.
[ku31r1y] (score 2, diepte 1 OP) I’m def going to the foot store first! Thanks for the rec for shoes tho I will try those if all else fails :)
[ku35blc] (score 1, diepte 1) Yep I wore the same pair of danskos for almost 10 years, anytime I wore a different shoe I'd end up in way more pain.
[ku3breh] (score 1, diepte 1) I wear Danskos as well.
[ku58kn3] (score 1, diepte 1) Yes. I swear I could walk a marathon in mine and be fine.
[ku5r3u6] (score 1, diepte 1) Yessss been wearing danskos since 2011. People always say they’re like walking on bricks, but if I walk extended periods in squishy shoes my arches will be burning
[lc7y03r] (score 1, diepte 1) Could you tell me what you love about them? I've never tried them, have only seen photos of them online, but they look like they're so hard. Is there any cushioning?
[ku2uzpp] (score 1, diepte 1) Never felt better spending $300! I love my orthotics with my new balance
[ku38px2] (score 1, diepte 3) I got some off of Amazon for like 30 bucks that helped a lot
[ku4f5k1] (score 1, diepte 3) Def go for custom ones. They are a little more expensive but it's worth it for pain free feet.
[ku22pzl] (score 1, diepte 0) Crocs
[ku314i0] (score 1, diepte 1 OP) This makes me feel better!!
[ku3hob6] (score 1, diepte 2) Oh same here fam. Whenever I have to call my tech, I’m thinking like “how do I say this in a nice way without being too much” and I usually end our calls with “thanks your awesome.” It’s tough with being a former tech too, how to show them that yeah I want to be that cool nurse too.
[ku2jrne] (score 1, diepte 0) I’m a solid croc queen. Ugly as sin, but could walk days on my feet
[ku2ozsn] (score 1, diepte 0) Brooks were too hard for me.  I switched to Hokas and love them.  Even wearing Asics right now and don’t have any problems.   Just because Brooks is a good shoe brand doesn’t mean they are good for you.  
Also, I read an article once by a podiatrist.  They said no shoe could withstand compression and still hold up after six hours.  They recommended changing shoes midshift.
[ku2relt] (score 1, diepte 0) Try stretching your feet & calves every day.  I get bad heel pain even with good shoes, stretching and increasing my water intake helps. Well that and ibuprofen.
[ku3jvgr] (score 1, diepte 1) This! You have to take care of your feet now! Shoes will be trial and error since everyone is different. A pair of custom orthotics will change your life! I used to come home and elevate my feet with ice bags in my heels, and now have zero problems.
[ku3ed8a] (score 1, diepte 0) Custom orthotics save my feet
[ku3h694] (score 1, diepte 0) I have 3 different pairs of work shoes and switch out each shift
[ku3sm2d] (score 1, diepte 0) You might need wide shoes or inserts or something
[ku4abgi] (score 1, diepte 0) My heels used to kill me too. Good compression socks are a must - I tend to reach for my Pro Compression most often. For shoes I went to DSW, a running store, and REI and tried on tons of shoes before I found the ones that work best for me. Brooks, Hokas, ASICS, etc did not work for me. Now I have 2 pairs of Altra Rivera running shoes that I switch between which I’ve worn for over 2 years now. Might upgrade to the Rivera 4 soon because I love them so much and they have a new navy/pink combination that looks cute.
[ku4hyrv] (score 1, diepte 0) Alegrias are the only thing that doesn’t kill my feet. I have fat flat old feet. Swear by the Keli or Debra style. A bit pricey, but I shop off the sale page and they last 18-24 months.
[ku4wd37] (score 1, diepte 0) I worked with a nurse whose spouse was a podiatrist, they would change shoes every 4 hours as recommended by the spouse.  It worked well for them, changing pressure points in different shoes.
[ku50pei] (score 1, diepte 0) Foam roll your anterior, medial, and lateral thigh muscles. When you roll onto a pressure point that hurts a lot, hold it at that spot for 2 minutes. It will hurt like a bitch but that's because your muscles are so tight. Once it loosens up you'll feel better. 

Also I suggest switching to crocs recovery shoes. I feel like I'm chillin at home. I used to wear ASICS, and I stopped using em at work and just use them for actual running.
[ku58o9u] (score 1, diepte 0) Danskos and good compression socks.
[ku5c2r9] (score 1, diepte 0) If your feet are hurting that badly then I’d get different shoes, or go up a size. Good shoes don’t mean the right shoes for you. Perhaps go to a running store or somewhere that does the feet analysis and get some recommendations for the right shoe for you. It’s been a while since I worked the floor but I loved Alegrias when I did.
[ku6awa4] (score 1, diepte 0) This was me!! (12-14 hour shifts, 30 minute commute) 

Except I was also like 20 weeks pregnant when I started my first job 🥲😂 that definitely DID NOT HELP. BUT I have a set of SCDs I use at home that helped during and after pregnancy!
[ku765pv] (score 1, diepte 0) This started happening to me when I was new, turned out it was bilateral tendinitis. Started in one, made its way over. Went away after I was off for more than two weeks for unrelated reasons, also implemented a wedge pillow.
[l25oubm] (score 1, diepte 0 OP) 2months has passed and I got inserts for all of my shoes and switch my shoes out each shift so I’m not wearing the same pair everyday and it’s 85% better! IStill have sore feet at the end of the day but nothing like it was!! I also try to walk a lot on my days off to keep my body used to it!

