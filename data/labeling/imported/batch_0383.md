# Label-batch batch_0383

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
Schrijf het resultaat naar `batch_0383.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1qd2g4e, 1r7o1td, 1peqgq7, 1njwmw7, nwpmse, 1czt8lo, on2f2w).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1qd2g4e ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2026-01-14  SCORE: 0  REACTIES: 32
TITEL: Just started culinary school, stressing about safety shoes
POST (source_id=post):
Okay so I just started culinary school this month, like my first official day of classes was this Monday and I'd like some advice from people who have been in the industry longer than 3 days.

So my uniform requires us to have "Footwear – black, closed toe, non-slip, leather upper" and the safety shoes the website links to are fuck ugly. Like no shade but I'm not dropping $190 on clunky leather slip ons that I wouldn't bury my worst enemy in. If I'm going to be wearing something everyday for the foreseeable future, I'd like it to not look gross.

Would Dr. Martens work? I'm pretty sure they used to be worn as work boots, plus they're supposed to last forever. But I've also heard that they can be really uncomfortable at first and I don't want my feet to hurt anymore after standing for 7+ hours a day. I'm just wondering if anyone has worn Docs as their go-to footwear and how it went. Also if they're not a good boot option, does anyone have any recommendations for shoes/boots that fit the requirements while not being hideous? Like something I can wear to work or a Bauhaus DJ set? TIA :-\]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nzmuu71] (score 5, diepte 0) I wear work safe Doc Martens, they are safe, feel good, and look great in my and many others opinions but aren’t everyone’s style, they will last you years and I wear mine out of work all the time but they aren’t cheap and they are heavy to some people

Or just get something cheap from the uniform store
[nzmw7js] (score 5, diepte 0) I always got my shoes from here:

[https://www.shoesforcrews.com/catalog/foodservice](https://www.shoesforcrews.com/catalog/foodservice)
[nzmug67] (score 3, diepte 0) If they require it as a part of their policies you might not have a choice. Yeah they're the ugliest shoes you've ever seen but its between that and a job.
[nzo28m4] (score 3, diepte 0) I go with SRMax for a professional look. People often ask if I'm crazy to wear dress shoes in the kitchen and I have to tell them they are non-slip kitchen work shoes. They have slip-on and laced options.
[nzmvb50] (score 2, diepte 1) Apparently I ignored the complete second half of this, wow yeah just get the docs if you already were looking at them
[nzncvsd] (score 2, diepte 2 OP) o7 yes chef
[nznhkfq] (score 2, diepte 3) Them being great for out of work really helps justify the cost too, I just give them a wipe every now and then if I’m taking them out, I hope you are as happy with them as I have been, good luck!
[nznbgcx] (score 2, diepte 1) Hell yeah I clicked on the comment to recommend shoes for crews
[nzn2knz] (score 2, diepte 0) A lot of culinary students get clogs from crocs here in Asia. Even I've been using them since my trainee/commis days. Comfortable, safe (some idiot dropped a cleaver on my toe and it did the job), I would highly recommend you get it checked at your uni first if you can use them.
[nzn75xy] (score 2, diepte 1 OP) I would rather drop a cleaver on my foot that wear Birkenstocks but thank you
[nzo3sqd] (score 2, diepte 1 OP) See, you get me. You know what's up
[nzo5v8d] (score 2, diepte 0) Shoes for Crews.
Skechers.
[nzolo2k] (score 2, diepte 0) I don’t understand why Nike just doesn’t make no. Slip af1s. Or vans make another shoe that is actually non slip. All the options are so damn ugly
[nzmw97l] (score 1, diepte 1 OP) They didn't specify brand or anything, the shoes they have linked are just the ones they sell at the uni store
[nzmxsnn] (score 1, diepte 1) Yes to docs.
[nznkj4c] (score 1, diepte 1) I liked my docs but the leather on them was so cheap they barely lasted a year.
[nzqurdh] (score 1, diepte 2) Idk what docs you were wearing, my pairs last me 4+ years of everyday use
[nzofjid] (score 1, diepte 1) I second this. I used to get shoes for crews. They just work in slippery conditions. They aren’t always the most fashionable although they may have changed in the 15 years since I was buying them. But I bet they still work.
[nzn2wdv] (score 1, diepte 0) Dansko clogs, while maybe not to your style, have been an industry standard for ages for a reason. For almost 12 years I’ve never worn another shoe for work. Birkenstock are another brand more in line with current trends in footwear but they don’t have the arch support needed for me.
[nzn6sgf] (score 1, diepte 0) Timberland Gladstone is the most comfortable and the only shoe I've gotten 2 years in a kitchen out of. They stopped making black, but black shoe polish exists. Also I'd like to take this moment to say fuck shoes for crews, do not underestimate how horrible they're shoes are
[nznlkq2] (score 1, diepte 0) Shaheen Gourmand by Keep. Kinda like a high top Vans. I blew em out in like 6 months but i was walking home 6 miles after 10 hour shifts so im sure they live a little longer under normal circumstances.
[nzno7d3] (score 1, diepte 0) Birkenstock Bostons kitchen edition, Mephisto kitchen shoes, Dansko. If you’re trying to be Mr.Fashionable in an industry when you’re a Linecook blundstones. I wear mine on the floor, and kitchen bean wearing them for 4 years now.
[nzr2btb] (score 1, diepte 2) I remember those days. During my fine dining days I had the 1460 black Docs. Wore the shit out of the soles since I cross utilized them as you’re going to. I was able to slide thru the kitchen by end. For a few bucks more you can get blundstones in black. Better made than docs, and a way better sole I feel. I can stand on them for over 12 hours no problem.
[nznt8r9] (score 1, diepte 0) Why the black requirement? Been in the game for yeeeaaarrrssss. I rock brown Keen Utility steel toes.
[nznvz81] (score 1, diepte 1 OP) Just part of our uniform ¯\\\_(ツ)\_/¯
[nznwpwo] (score 1, diepte 2) I think I saw someone post a shoes for crews link, earlier. I'd go that route.
[nzo52i6] (score 1, diepte 2) I wear them to interviews as well. I can tour the kitchen in style without worry.
[nzomzcv] (score 1, diepte 1 OP) Right!!! Like I have black, closed toe shoes. I have leather or pleather ones too. I have probably too many pairs of shoes. But nope, they all have soles that want me dead. My kingdom for a pair of non slip steel toe Converse
[nzooa8f] (score 1, diepte 0) Birkenstock Boston's saved my feet. Incredible.
[nznyc3i] (score 0, diepte 1 OP) It's not that I care about how I look in the kitchen, it's more that I don't want a pair of shoes or boots too offensively hideous to wear/use anywhere else. I'm a broke student, I want to get my money's worth

=== THREAD 1r7o1td ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2026-02-18  SCORE: 39  REACTIES: 32
TITEL: Maybe It’s Not The Shoes
POST (source_id=post):
We talk a lot about chef shoes here but maybe it’s not about the shoes but the inserts? With my $60 Croc Bistro Pros I use a cheap Dr. Scholl’s heel and arch support and it turns my Crocs into $100+ pair of chef shoes. I keep seeing these IG ads for Steppers and thought maybe a good insert is all we need? Also good socks too.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o5yv93r] (score 51, diepte 0) All I know is I spent $50 on ugly pleather Nunn Bushes supposedly specifically designed for servers and they felt like walking on planks and royally screwed up my back. I tried to put inserts in them but my feet didn't fit. 

Ultimately the best support I could get for my feet was doing shots throughout service. That worked really well.
[o5ysm66] (score 36, diepte 0) I swear to all things holy, I thought this was a reference to the Spike Lee Nike commercials of my youth.  Can someone find my walker and a minority to yell at?
[o5yuy2g] (score 15, diepte 0) Yep, been swearing by hard inserts for years now. Currently rocking red wings inserts, but used Super Feet for years before hand. They'll keep your feet from hurting even when you're wearing $20 Walmart shoes.
[o5yvafp] (score 14, diepte 0) It’s the shoes, the inserts, AND the socks.
[o5zpanh] (score 11, diepte 1) *Processing img ggydcgamb6kg1...*
[o5z4yku] (score 10, diepte 1) Fum fact: The red wing inserts were actually designed by Super Feets! I believe the only major difference is that the red wing ones are made in usa.

Source: i wear red wings and have their inserts
[o5zd0ye] (score 9, diepte 1) It’s gotta be the shoes
[o5z26p0] (score 8, diepte 0) It really all depends on your feet. It's not a one person solution.
[o5zy3sc] (score 7, diepte 2) I wear wool hiking socks yesr round. Smart wools are expensive but worth it. Wool blends make my feet sweat more than cotton. Compression socks are also great, helps with circulation, makes my legs feel less heavy at the end of the day. 


My partner and I always ask for wool socks for Christmas. We've had many pairs for over 5 years. I wear boots when I bartend and have never had a hole in my socks.
[o607buy] (score 7, diepte 2) Gotta wear compression socks, friend. They’re a lifesaver.  I don’t even notice being on my feet for 12+ hours a day. Additional bonus for zero varicose veins after 20 years.
[o5z6xjx] (score 6, diepte 0) You guys dont cook in ski boots?
[o5ysq6u] (score 5, diepte 0) "MISE" makes a great non-slip boot with Nubuck Leather Upper.
[o5z54u5] (score 3, diepte 2) That makes sense, they were very familiar
[o5ztusa] (score 3, diepte 1) what socks? im looking for comfort and ones that wont make my feet sweat
[o608v3i] (score 3, diepte 3) thanks yall, can you guys link a good pair? everything im finding is 20 bucks a pair and i cant afford that
[o60p7jb] (score 3, diepte 4) Gotta bite the bullet and spend the $20 on them. Build up your stash slowly. 

I can’t give you any suggestions. I’m a woman with size 8 foot and 22” calves. I have to specifically seek out wide calf compression socks that don’t size up in the foot.
[o61x0ac] (score 3, diepte 4) Get the Dr. Scholl’s socks. They should be decently priced at Meijer or Walmart. If you live near an agricultural store like Farm and Fleet or Menard’s, you can find them there, too, for the cheap.

FWIW I wear Skechers slip in non slips, Dr. Scholl’s compression socks or Dickies thick work socks, and insole inserts from Peak that go from my heel to the ball of my foot. Total cost for me for all was $60 but then again Meijer has some incredible shoe sales.
[o5zdsfw] (score 3, diepte 0) I have inserts in my boots and I still can’t wear them for a full 8 hour service. 

Having said that, I just got these compression socks with inserts in them that I currently sleep in. I’m noticing a little bit of a difference.
[o5zpwgu] (score 3, diepte 0) Magnum zip side tactical boots with good socks got me through years. The boots would last about a year or more and around where I live you could get them BOGO at Meijer on Black Friday.
[o5ze6rr] (score 2, diepte 0) It’s been a minute since I worked a flattop, but my drugstore Dr Scholls do the Lords work when I’m out and about
[o5zgs4m] (score 2, diepte 0) Snibbs
[o5zomcx] (score 2, diepte 0) I have been swearing by inserts for over a decade now. 

Any shoe or boot I buy, I take out the included inserts, use them as templates for the schols inserts for cutting, then put those into the shoes. 

Even name brand shoes have those cheap and flimsy inserts that do not seem to do anything. 

I change out the inserts once per year, especially in my running shoes that see a lot of mileage.
[o60ftf7] (score 2, diepte 0) You are speaking truth. Years before I worked on my feet, I sold shoes. The foundation is important. Add a layer of comfort and then go immediately and make fun of the new kid wearing the chuck Taylor's.
[o6127lb] (score 2, diepte 0) Just chiming in that crocs and dr scholls supports were the comfiest shoe of my career. I did more 12+ days than I should've, never would have made it without them
[o61gw9h] (score 1, diepte 2) Compression socks are the bomb. I like wool or wool blend when I can get them, but even the short multi pack from wallyworld or costco is good. 

I wear Alegria nonslips. I’m not currently even working in a kitchen but it’s winter and I don’t want to fall.
[o5zb19l] (score 1, diepte 0) Super feet inserts are a must.
[o61xazh] (score 1, diepte 1) Compression socks are awesome.
[o5zl6xq] (score 1, diepte 0) minimal zero drop. no pain baby
[o5zx6pq] (score 1, diepte 0) Steppers are great. Get some, you'll quickly get enough for all of your shoes
[o5zygr2] (score 1, diepte 0) Superfeet backpacking insoles with keens have been great for me and they last about 2 years which is like decades in kitchen shoe lifespan. I use the copper insoles.
[o60ubiz] (score 1, diepte 0) My Dr. Scholls save my feet with my Tecovas boots, but they only last 3-4 months. I'm thinking about looking into that Happy Feet company for a possible long term.
[o62800j] (score 1, diepte 0) I actually just bought two pairs of timberland pro non slip shoes, after several decades on shoes for crews,  and the timberland shoes are easily 10x more comfortable.

=== THREAD 1peqgq7 ===
SUBREDDIT: r/Chefit
DATUM: 2025-12-05  SCORE: 6  REACTIES: 32
TITEL: Work Shoes
POST (source_id=post):
My girlfriend works in a kitchen 40+ hours a week. She works on the line, doing freezer pulls, and doing just about anything and everything she can at a local restaurant. 

She currently has some clog type shoes that are falling apart and bruising her feet. I was wondering if anyone had any suggestions?
She’s a, “size 9 in women’s and size 7 in men’s”.

I really want to get her some durable, comfortable, new work shoes. That being said please put any and all recommendations in the comments! Hoping to get them ordered for Christmas TYIA!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nseb8mc] (score 6, diepte 0) Mellow Walk Safety Shoes  https://share.google/0ZDUEqinTXymM2nVH


I wear the boots and am on my third pair - they usually last about 5 years on average. 

I'd pick something without laces that has a composite toe for safety.
[nseyxfm] (score 6, diepte 0) Never liked the idea Birkenstocks or clogs. I like to reverse without worrying if my shoes stay on. 

Have worn Docs, Caterpillars, and Blundstones. All have eventually broken on me and caused shin splints. 

Have settled into Keens industrial. Composite toe, and non slip. Super comfortable. Longest lasting pair of shoes I have worn without them blowing out on me.
[nseu7t4] (score 4, diepte 0) Hoka Bondi SR
[nseoqrt] (score 3, diepte 0) I’ve tried them all and landed on blundstones. Used them the last decade,  sack feels much better, great slip resistance
[nsm2zdr] (score 3, diepte 3) I read about them on here and after no shoe i tried helped my foot pain, I was like I have to give them a chance... 

Literally in a single day, the pain was gone. Worth every penny
[nsfgan3] (score 3, diepte 0) Try redbacks i bought ones a little while ago and they are really good, maybe try blue tongue if youre tight on budget, (which are made from the same company but they are made in china and are cheaper) i also got recommended nortiv8 and blundstone but i cannot vouch for them as i dont own any. Look for something composite/steel toe and slip resistant, also id try to avoid laced shoes as they get yucky faster and are harder to clean.
[nsght41] (score 3, diepte 0) I'm a big advocate for crocs, specifically the Bistro Work Clog. You do not have to break them in, they're often on sale for around 40 bucks, they're easy to slip on and off, but they don't slip off randomly. Incredibly easy to clean and dry, you can just blast them with a hose with zero worries of ruining any part of them. And best of all, they're super comfy.

I've used a bunch of different kitchen shoes, including 150 dollar Birkenstocks that didn't even last a year before giving me significant back and foot pain.

For 40 bucks it's kind of a no brainer to at least give the Crocs a shot.
[nshzzye] (score 3, diepte 0) My Redbacks are undefeated.
[nsgadwh] (score 2, diepte 1) Second this worn blind stones in the kitchen for many years their the best with ankle support and protection against heat/sharp/heavy objects etc expensive but they last for years and years I also hiked hundreds of miles in them
[nslvvuu] (score 2, diepte 1) I second this, these shoes were life changing for me
[nsm2kt9] (score 2, diepte 2) Agreed. I tried to convince a coworker of mine to get them over the free nonslip shoes our company provides. She finally bought them after six years and has thanked me nearly every day since.
[nsmsli9] (score 2, diepte 3) Got a pair in great condition for $90 from Ebay, they're life changing
[nseyuq1] (score 2, diepte 0) Blundstones are the daily. Great for long days. No inserts but have been considering adding some.
[nsf5oum] (score 2, diepte 0) She most likely needs a closed toe shoe, that's oil and water slip resistant.

The website shoes for crews is a popular place to shop for these in the industry.

Clog style is extremely popular and a lot of people like them. You will have to replace them every year or two though as they wear out.

A regular looking slip resistant shoe with laces is an option. Especially if you toss the insoles they come with and replace them with some better ones for comfort.

I'm a big fan of duty boots myself. The kind of boots emts or the military wear. A lot of them are oil and water slip resistant, I never worry about someone dropping a knife on my foot or spilling fryer oil, or dumping a bucket of sanitizer water onto my shoe.i think they are more comfortable at the end of a shift even if something like a clog or laced shoe is more comfortable at the start.
[nsfdpit] (score 2, diepte 0) I really like clogs, idk why the ones she has are so low qual and hurting her - even my cheapest pair (crocs bistro) has held up through the year. I rotate with Danskos (my most expensive) and shoes for crews brand clogs. Having multiple pairs is the key here to reduce wear and tear and smell.
[nsh00gi] (score 2, diepte 0) You could also get her a pair of "recovery" shoes for after work. Oofos are great.
[nsicbkc] (score 2, diepte 0) Lady chef here. New Balance arishi is lightweight tennis shoe but it’s non slip and available from Shoes for Crews. I wear those with insoles made for construction workers, and alternate that setup with crocs, depending on how much walking I have to do.
[nsihy5m] (score 2, diepte 0) I do a lot of moving lifting and shifting around during my day similar to your girlfriend’s and I’ve prefered a closed shoe with a back on it over a clog bc of that. My younger brother is a private chef nowadays but even when he was a line dog he swears by the Birks Boston Clog. To each their own I suppose. 

Personally just switched to Keen’s utility shoe recently after trying almost every other suggestion. So far have been exceptional. Comfortable, supportive and super durable. Took little to no time to break in and reliable non-slip as well. Not cheap but not expensive.
[nu0yuyo] (score 1, diepte 1) I can't find my usual super birkis anywhere locally and they are sold out in my size on their website. I need some new shoes pretty quickly after a disastrous experiment with some bistro Crocs. 

I've been looking into Mellow Walks all morning but the reviews seem to be mixed. If you don't mind me asking, how long are you on your feet for/how many hours a week? I'm doing close to 70 hours right now and I need something that will last and help with my foot pain.
[nu21pb8] (score 1, diepte 2) I'm in the 50-60 hour range most weeks. I'm on my third pair of Quentin's and will probably get another pair in a couple months. 

They're comfortable and there's enough room to add a custom insole if you'd like to. They're a bit heavier than what most kitchen shoes are because of the composite toe but you get used to them after a day or so. Easy to clean, no laces, and the non slip works well enough.
[nseh0lb] (score 1, diepte 0) https://www.amazon.com/Dr-Martens-Originals-Eight-Eye-Lace-Up/dp/B000NY1VLA/ref=mp_s_a_1_1_sspa?dib=eyJ2IjoiMSJ9.SQb7RGMZTpJrZHOoOTQikrktER7aCdkY0EryNW9IrHme7rmUR3KLVgQhQ8AaAhOVi_-Abt-K8VHP_3Tfm02QjEWHp807hff4S1JXhspy2LgE1TZ4Asfn4yfIPpWSsMG_8kohip-oDaXgE763gvIKfdjqNEitFTvUaJqlKlYGzsytLFmz8_e7uBYW1FJD5TB9pEBAM3H66FE83DPzuEDRc3tMuuQAB8cfIoFFEiBxqVPo4-GQ0Izwwtcd98TecEc39x2FP4uVDhxpS2E8S-PMqajnq2dArLVGx7TydtcXD2U.YaeRew4P1uNedJTFuKgIysEniT_tsK-74KjsKZUT8i0&dib_tag=se&keywords=doc+martens+non+slip&qid=1764929507&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9waG9uZV9zZWFyY2hfYXRm&psc=1

Been using these in my kitchens for a decade now,
[nshzuy8] (score 1, diepte 1) I've been using blundstones for almost 4 years as well. Same pair, and they're daily drivers outside of work as well. Only now losing their water resistance because I could take better care of them
[nsnfh29] (score 1, diepte 1) How short are your legs that your sack feels much better switching shoes?
[nsom6y4] (score 1, diepte 2) Hahaha I meant back. That’s hilarious, I’m not editing it
[nyy3lmr] (score 1, diepte 1) Which style do you recommend?
[nz57jar] (score 1, diepte 2) the classic 550's would do it. they also make a work boot thats great. cant really go wrong.
[nssenmm] (score 1, diepte 3) Bow chicka wow wow? if so I am also going to recommend these shoes to colleagues!
[nssf07r] (score 1, diepte 4) lol, no, not like that!
[nsshwme] (score 1, diepte 5) oh that's a shame I thought I had unlocked a thing :)

(like a barman ever had to unlock a thing to get laid ahahahaha)
[nsg1ylb] (score 1, diepte 1) I second blundstones , the steel toe ones are excellent
[nsx9xqr] (score 1, diepte 1) Watched a chef spill boiling water. It splashed and got into her boot. She got burned pretty bad since it was all laced up and took a minute to take off. The only advice I give those that choose the boot, is to be prepared if/when worker's comp tries to fight you because of your footwear.
[nsg45te] (score 1, diepte 0) Crocs. Comfy and breathable and really lightweight. Make sure to get the kitchen light ride bistro pros.  They have an insole and kitchen ones done have holes on the top
[nsgpvxw] (score 1, diepte 0) Dansko xp pro series 1

She might like the series 2 though as I’m a bigger man
[nsiamfv] (score 1, diepte 0) I'm struggling with this too, wore a pair of Merrel light outdoor shoes for 8 years (lost most of the outer sole lol but they still worked). Left them in a kitchen that I left. Tried Birkenstocks (too heavy, can't move fast) and on Crocs bistro now (good for 6hrs). On 52hrs in the kitchen and my feet are fucked. Recommendations above very welcome, I can't think of a better Christmas present right now : )
[nsjnhqg] (score 1, diepte 0) Hoka one one's. Leather.  Kitchen rated.
[nsk3iqi] (score 1, diepte 0) Birkenstock London.
[nsk6a9h] (score 1, diepte 0) im using crocs the eco friendly ones and they are the lightest, grippiest and most comfortable thing i have worn in 25 years of cooking.
[nsl5v3o] (score 1, diepte 0) Birkenstocks. They have three types made for the kitchen and they turn my feet into little hooves. The cork takes about a work week to shape around your feet so don’t let her judge them until day 7-10. They are by far the co first easiest and most durable. I would look at Tokyo or the other type that has the back strap for your heel as an option.
[nsm2jax] (score 1, diepte 0) Bistro Crocs, best around imo, fancy ones with orange insert best, 
A formerly 500lb chef. If anyone knows foot pain it's moi.
[nsmoe5k] (score 1, diepte 0) Sketchers sells a non slip that works for me.
[nsr6nfl] (score 1, diepte 0) I don't think any answer will fill up her needs unless her feet has a similar form to someone.

There is no shoe that can give you everything you need, if it's comfy it might not be durable, if it's durable it might not be comfy long therm, or too expensive, or not that safe (I don't think crocs are safe for example) 

I've tried some brands, sketchers were my go to but I gave up price wise but I gave up.

Of course there are comfortable shoes out there, but sometimes they don't match with your foot type.

That being said, I'm also a basketball player and jordans were always my first choice because they feel extremely comfortable for me so I took a shot on Jordan Max Aura 7, full black, rubber material so safe for hot liquid spills. I don't need a anti slip sole where I work but if I ever need, you can buy it anywhere shoe grips. Honestly not my favourite, but better than my last shoes, at least they are much safer and reliable.

My first option would be Air Max 90 but the leather model are not as comfortable as the standard. I would recommend you to tell her to try the air max 90 standard model if she doesn't need leather protection.

And all of this is for closed shoes. If she wants to try crocs or slippers I have no knowledge at all.

But remember something very important, everyone can recommend shoes here but it's a personal choice for each and every type of feet so do not buy before a trial.
[nsxa6tk] (score 1, diepte 0) Just so you're aware, and I haven't seen anybody make the comment yet; it is uncommon to find men's shoes smaller than size 8.
[nt2tqh2] (score 1, diepte 0) No matter what you wear, your feet are going to ache after 8+ hours. I use 2 pairs so im not in one shoe longer than 4-5 hours. Also, never use your work shoes for the commute. That just adds to time in them.
[nseecks] (score 0, diepte 0) bare in mind. this industry has certain shoes you use. clogs are are one of the shoes. 


why is she still wearing them till they are falling apart? 


what country is she at? I would have a look at your tax laws. some countries you get a tax deduction on work shoes and uniforms.

=== THREAD 1njwmw7 ===
SUBREDDIT: r/Chefit
DATUM: 2025-09-18  SCORE: 0  REACTIES: 32
TITEL: What shoes are you guys rocking
POST (source_id=post):
I have lace up non slips as I need a little.bit more ankle support but I'm finding the arch support just isn't what I'd like it to be even with   special insoles what are people with weaker ankles using?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[netplpt] (score 39, diepte 0) https://www.reddit.com/r/Chefit/s/g2PaXWEbqk

https://www.reddit.com/r/Chefit/s/DB0kHdKUdU

https://www.reddit.com/r/Chefit/s/bXzm89wFCA

https://www.reddit.com/r/Chefit/s/8x7OZ49wg0

https://www.reddit.com/r/Chefit/s/N7PgSDyX8M

https://www.reddit.com/r/Chefit/s/QrbqQe0Vug

https://www.reddit.com/r/Chefit/s/QyalflDH1v

https://www.reddit.com/r/Chefit/s/9vl8XcakBB

https://www.reddit.com/r/Chefit/s/DQVeE7ICon

https://www.reddit.com/r/Chefit/s/duaAnJE5Fx

https://www.reddit.com/r/Chefit/s/pqAR9Sv6T5

https://www.reddit.com/r/Chefit/s/TyWnn2VeZa

https://www.reddit.com/r/Chefit/s/YcxAkXmfKm

https://www.reddit.com/r/Chefit/s/zIdyJoIPwO

https://www.reddit.com/r/Chefit/s/2tnpLCsYfJ

https://www.reddit.com/r/Chefit/s/gcrw9mMXVO

https://www.reddit.com/r/Chefit/s/0WHXaBpxdK

https://www.reddit.com/r/Chefit/s/GRDIppJjox

https://www.reddit.com/r/Chefit/s/8S2ACejsBH

https://www.reddit.com/r/Chefit/s/tWtr1IryC0

https://www.reddit.com/r/Chefit/s/AGOuNbWgxo

https://www.reddit.com/r/Chefit/s/60IvZexMks

https://www.reddit.com/r/Chefit/s/Nf0KbY7TGQ

https://www.reddit.com/r/Chefit/s/vB3nplsFhs

https://www.reddit.com/r/Chefit/s/SJ6wLgd9Tt

https://www.reddit.com/r/Chefit/s/L23cxI1rzk

https://www.reddit.com/r/Chefit/s/3B1Rx1hEQV

https://www.reddit.com/r/Chefit/s/DqT0AbcjwN

https://www.reddit.com/r/Chefit/s/nVw6RAmIfe

https://www.reddit.com/r/Chefit/s/nkcipYwlqj

https://www.reddit.com/r/Chefit/s/wRnjJb8tLK

https://www.reddit.com/r/Chefit/s/UJKU4wFJUF

https://www.reddit.com/r/Chefit/s/8pIvthyv5z

https://www.reddit.com/r/Chefit/s/pQEE305fps

https://www.reddit.com/r/Chefit/s/yFCzIZk5xs

https://www.reddit.com/r/Chefit/s/6fRX2ijIQE
[nettmn3] (score 10, diepte 1) 😂😂😂
[netmn76] (score 4, diepte 0) Idk how this sub feels about Birkenstocks, but I've been rocking a pair of the Boston super grips for a couple years now. One of the main reasons I ended up going with them is the arch support. I have horribly flat feet. So my ankles roll a lot when I walk. The way the the birks mold to my feet and have a nice bump of arch support...my feet feel fine after a 10 hours day. They are pain the first month to break in. But once they are, they feel good on my feet. My tread is starting to wear down and I'm looking at the Pros next to see if their tread is actually better.
[netndog] (score 4, diepte 0) Hoka Bondi slip resistant have good arch and ankle support.
[nettrm7] (score 4, diepte 1) This guy fucks!!! 




Couches
[nevhd0f] (score 3, diepte 0) Took a chance on an instagram ad and bought those Armadillo clogs.   I'm a heavy dude who has dealt with all kinds of foot pain, ankle pain etc.  they're a bit clunky but the non slip is amazing and I can honestly say that my feet do not hurt at all after working a 9' hour shift
[neu33dw] (score 2, diepte 1) just got them and have been wearing for a week, it hurt my feet for the first few days and its still a bit uncomfortable now but better. hope these break in soon
[neudizf] (score 2, diepte 0) Vans Half Cabs
[neudxfd] (score 2, diepte 0) Blundstones
With added insoles to ameliorate plantar fasciitis
[nevxtxe] (score 2, diepte 1) Same. Game-changing footwear.
[nf2qncg] (score 1, diepte 1) Mine broke my freaking toe and hurt my other foots instep!! I did so much research!! I wore them for one shift and hated them so much.
[nf0ca3z] (score 1, diepte 2) The guy at the shoe store warned that it can take a bit to break in/adjust your feet.
[nf1ai85] (score 1, diepte 3) I see, thanks!
[netoimo] (score 1, diepte 0) Docs
[nf15hur] (score 1, diepte 1) ;). Thanks. I'm new to this sub. Birks have had a bit of a contentious reputation in the culinary world.  Didn't know what to expect.
[nf2q0km] (score 1, diepte 2) The only birks I've ever purchased for work broke my toe and harmed my other arch. I'm afraid my opinion has faked greatly; however, I did have timberland steel toe work shoes that I wore to death, and I swear my feet never hurt. I miss them. A LOT.
[netr4zj] (score 1, diepte 0) Two weeks Into a pair of birkenstock super grips and regretting it. Guna go back to my vans slip ons
[netrrah] (score 1, diepte 0) Super Birkis since 25 years, some stuff from Germany is actually not that bad.
[netsqs5] (score 1, diepte 0) Redbacks - Australian made boots with more cushioning than JD Vance could hope for.
[nettk4e] (score 1, diepte 0) Non slip crocs with whatever insole you prefer
[netv2wq] (score 1, diepte 0) Birkenstock QO 400. Slip on, non slip, resistant leather top. The best kitchen shoes in my opinion. A bit expensive but last 2+ years with proper care. Personally, I’m very against clogs and shoes like sketchers as they tend to not be non slip or let lots of liquid into the shoe.
[netv97x] (score 1, diepte 0) I switched to Armadillos and my plantar fasciitis got better. They don’t seem to be holding up after six months though.
[netxmk8] (score 1, diepte 0) New Balance Foam for kitchen
[neun5v0] (score 1, diepte 0) Tecovas work boots
[neunsni] (score 1, diepte 0) 5.11 tactical boots with the zippers. Comfortable and made for paramedic and stuff to its none slip and I can slip them on and off with the zipper. If I need full support I tighten up the laces but I keep it so it gives just enough support while being able to slip off without undoing the laces. I usually after get aftermarket innersoles since I'm on my feet 12 hours a day but well worth it.
[nexao0z] (score 1, diepte 0) Mozo sharks
[nezy6mo] (score 1, diepte 0) Dankso 2.0
[nf2r3x1] (score 1, diepte 0) Timberland steel toe work shoes are amazing. My feet never hurt, and the cups around my ankles were perfect. I miss them. I wore them to the point that the shoelace holders were breaking.
[nf2v38k] (score 1, diepte 0) Srmax.com has some really good ones that are much better then shoes for crews
[nf2w31a] (score 1, diepte 0) I actually wear Justin ropers( the more nonslip version)

They are awesome.
[netlc8r] (score 0, diepte 0) Im a big sketchers guy for work  shoes, best arch support and comfort, no idea for ankle stability
[netpls7] (score 0, diepte 1) these are the best but a little pricey
[nett3y9] (score 0, diepte 1) The only shoe I can wear
[netuylk] (score 0, diepte 0) Crocs Bistro for like 20 years. Sometimes I'll break out the Birkenstock Montanas if my plantar fasciitis is acting up, but it's rare.

=== THREAD nwpmse ===
SUBREDDIT: r/Serverlife
DATUM: 2021-06-10  SCORE: 12  REACTIES: 32
TITEL: Let's talk about our poor poor feet.
POST (source_id=post):
We are on our feet all day and just crush those suckers. What do you do to take care of them? Insoles? hot baths? Massages?   


What do you do to stop them from reeking? I've tried everything and nothing seems to work.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h1abzg8] (score 7, diepte 0) if i work a double i always change my socks, but i get a break to go home so it’s not like im keeping the used ones in my bag.
[h1aed7u] (score 7, diepte 0) Scrub your feet with a loufa (sp?) and anti bacterial soap.  Also spray your shoes with foot spray, after each shift.
And ice baths for the feet.
Also invest in quality shoes and/or insoles
[h1afbf6] (score 5, diepte 1 OP) I'll have to buy some anti-bacterial soap. 

Probably look up and get some good stuff. 

What kind of insoles do you use?
[h1anoae] (score 5, diepte 2) Timberland and Wolverine make nice “anti-fatigue” insoles.  Work boot insoles have been my go to for years.
Source : I’m a restaurant manager and I average about 17000-20000 steps a shift for the past 5 years.  Also have stinky feet
[h1agrys] (score 5, diepte 0) Soak in hot water with Epsom salt and a few drops of peppermint oil
[h1au369] (score 4, diepte 0) Yoga Toes (look like fancy toe separaters) after every shift. They say to start out at 10-15 min at first. I usually wear them while I'm vegging out on my couch after work for probably a good hour. 

I spray my shoes with a vinegar water mix to kill the smell (the vinegar smell goes away). 

I have crazy high arches and have trouble finding good insoles (best I got were custom made from a running shop but were expensive) so I also wear an arch support band over my socks. Sounds weird but it works.

Compression socks really do help. I wear the ones that go to my knees so it helps with my calves too. 
I also use a foot scrub/soak with tea tree oil (scrub everytime in the shower, soak with Epsom salts added when my feet really hurt) and use a pair of those hydrating booties (like $3 at Target) bi-weekly. I just put them on, put on a pair of socks over them wear them while I'm at home for a good hour or so. 

Bonus: they also make hydrating gloves. I also bartend so my hands usually look like lizard claws by the end of my work week. I started sleeping with them on almost once a week and they make my hands look human again.
[h1ac5od] (score 3, diepte 1 OP) About 80% of the time I shower when I go home on my doubles, but I always change my socks for sure.
[h1asbg8] (score 3, diepte 3 OP) I'm going to invest. 

I actually don't think there is anything I can do about the stank unless maybe I rotate shoes.
[h1afiad] (score 3, diepte 0) Merino wool compression socks.  I discovered them when I was backpacking and they work amazing for work too.
[h1ajd52] (score 3, diepte 0) Socks and insoles are the most important. You get good socks that breathe or change them after half a day, you're already doing more than 90% of us.
[h1azq8v] (score 3, diepte 1) The compression socks have been a game changer. I have some $20 pairs and some $2 from Amazon pairs and they both get the job done.
[h1jg4v2] (score 2, diepte 1) you get to go home on doubles???
[h1aetvc] (score 2, diepte 0) You just reminded me about "Ooh my feet" from *Most Happy Fella* \- [here's a link from a recording of it in 1982](https://www.youtube.com/watch?v=NDA2Mk8JTDM).  Enjoy the song, ignore the video quality
[h1ak15f] (score 2, diepte 0) Best thing for me is to stretch them! Spread your toes, point and flex your feet etc. Best done while you’re laying flat on your back with your legs straight up in the air. Also, you can be in a similar position but with your butt/legs up against a wall and rest them there. It really helps relieve the inflammation from your ankles/feet/knees !
[h1avh1o] (score 2, diepte 1 OP) I'll have to try these things!
[h5qtq46] (score 2, diepte 4) Thank you so much! I can barely walk after a shift - I’m a size 16/18, crazy flat feet, and have plantar fasciitis, so it’s been so rough.
[h5stv0p] (score 2, diepte 6) In shoes I wear a 10 women’s I should add! Lol I have big feet but not that big
[h1cr6sa] (score 2, diepte 0) [Gold Bond Blue](https://www.ebay.com/itm/283185707908?chn=ps&norover=1&mkevt=1&mkrid=711-213727-13078-0&mkcid=2&itemid=283185707908&targetid=4581183927179147&device=c&mktype=&googleloc=&poi=&campaignid=418233787&mkgroupid=1241348861725295&rlsatarget=pla-4581183927179147&abcId=9300542&merchantid=51291&msclkid=144d4c97dc1914fb97582c551dbad8c9) on your feet pre-shift with fresh socks. Ideally, fresh dry shoes too.
[h1lpwwx] (score 2, diepte 0) I took a cue from a friend of mine who is an avid runner and got compression boots, which I use when I get home from work. They are supposed to help with muscle recovery I think, but it is the best instant relief that I’ve got from sore feet and legs. My friend has a really expensive set that was designed for athletes, but I just got a moderately priced one off the internet. 

A lot of other people have said it, but compression socks are incredibly helpful for me as well. I use the Comrad brand, which comes in different colors and patterns and it’s not “medical grade” so they are pretty comfortable/unnoticeable. I wear dress shoes or boots to work a lot and I notice such a big decrease in my fatigue on the days that I wear them!
[h1ji2qw] (score 1, diepte 2) i’m lucky enough that i live around the corner from where i work and also my night shift is a support position where my day shift is serving and we’re closed during the time and that’s when the servers for the night come in to set up. i basically struck a deal with the servers that day if i was gonna work the days they wanted me to.
[h1am4k8] (score 1, diepte 1 OP) I sweat the fuck through merino wool. I don't know what it is. I wear them traveling because they help with smell, but they do make me sweat more. Might be absorption? Idk.
[h1azdx0] (score 1, diepte 1 OP) I'll have to start stretching, especially after the 30 hour weekends. Sometimes the soaks aren't enough on their own.
[h1aoxy1] (score 1, diepte 0) I wear two ankle braces, an elbow brace, and a knee brace
[h1as7v3] (score 1, diepte 0) I blow dry my feet after I get out of the shower, making sure all the moisture is removed between my toes. 

I invested in a pair of Blundstone’s boots about 7 months ago and it was THE best purchase EVER. Pricey, but so worth it. I will never wear another boot.
[h1azhlj] (score 1, diepte 1 OP) I have to wear dress shoes unfortunately. Boots might be a lifesaver if I could do them.
[h1b34tp] (score 1, diepte 2) They do make dress boots if you can get away with it.
[h1ass6k] (score 1, diepte 0) Accupressure mat helps a lot. I stand on it before and after my shifts and walk on it barefoot throughout the day. And after a really hard shift, a soak is super nice. Invest in shoes for crews; it’s tempting to go to Walmart for work shoes but they aren’t great quality. Also look up yoga videos for the feet and try to stretch them regularly. It’s painful at first but it helps.
[h1ay1jb] (score 1, diepte 0) For smelly shoes use a mix of vodka and water and spray them. The vodka kills the bacteria that causes the odors and when they dry the vodka evaporates so they don't smell like alcohol (old cosplay trick). If you can rotate shoes it works better because they have time to dry.
[h1b8e4p] (score 1, diepte 0) One trick I use: don't wear shoes/socks when off work. Let the puppies breath. I'm in sandals 90% of the time I'm off work. 

Also, coconut and tea tree oil mixture after showering. Rub it in until dry.
[h1b8wj4] (score 1, diepte 0) anyone have any good ideas for flat feet?
[h1iwl7n] (score 1, diepte 1) Get shock absorbers and insoles with a good pair of shoes. Couple it with compression socks
[h1j0crr] (score 1, diepte 2) shock absorbers? I have insoles and what I think is a good pair of shoes. compression socks sounds like itd be bad no?
[h1kzxtl] (score 1, diepte 3) It really helped me tonight. I used compression socks with my insoles. I’m plus size, so I got plus sized insoles. It was much better pain level than the night before. I was in tears until this morning about it.
[h5sipmy] (score 1, diepte 5) Ugh my pain level is with you. I wear a size 9 in women’s but I’m overweight with flat feet. Definitely wearing good quality shoes like brooks with the shock absorber insoles and compression socks..*chef’s kiss*
[h5t4eb8] (score 1, diepte 7) I can imagine. The plus size insoles by dr scholls have worked for me. But also, I see superfeet insoles being talked about a lot
[h1ctgnb] (score 1, diepte 1 OP) Guh. Not allowed. I have to wear dress shoes.
[h1bstot] (score 1, diepte 0) Vinegar soaks. 1/4 cup white vinegar in a gallon of hot water. Kills all the bad fungi that cause odor and toe rot.
[h1bqkd5] (score 0, diepte 0) Crocs. Comfiest work shoes I've ever bought. I'm back doing regular 10h shifts now, and they only start to ache about 8.5h in. Not bad going.

=== THREAD 1czt8lo ===
SUBREDDIT: r/Serverlife
DATUM: 2024-05-24  SCORE: 18  REACTIES: 32
TITEL: Non slip AND comfortable shoes for serving? 
POST (source_id=post):
Hey guys, I’m looking for a new pair of shoes, I work 10-12 hours a day 5 days a week, I’ve tried several pairs of Skechers, Nike, and Shoes for crews and I haven’t found the perfect pair for me, me knees usually hurt and so does my feet in general, at this point, I don’t mind about the price, just need them to be comfortable and non slip.
I’m 6’3 a 235lb btw.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l5iyriy] (score 9, diepte 0) If you're working that many hours, you need two pairs of shoes, alternate them everyday so that the insoles have a chance completely recuperate.
[l5ir6n2] (score 6, diepte 0) Shoes for Crews have always been my preferred non slip shoe.
[l5ip0we] (score 5, diepte 0) Hoka has been a lifesaver for me!! Hoka bondi SR. They're super cushioned which has made them far more wearable for long hours than the more orthopedic styles from dansko etc.
[l5iya6c] (score 3, diepte 0) Would your place allow you to wear non slip work boots? I've noticed a lot of the taller/bigger guys I've worked with (FOH and BOH) tend to wear work boot style non slips. 

My ex always swore by shoes for crews and he was a bigger guy but not as tall. So brand wise that's usually my go to unless I'm hella broke and gotta get the Walmart special. Lol.
[l5j59h0] (score 3, diepte 0) I wear and love my Dansko clogs. My feet are tired after work but they don't hurt.
[l5j6n08] (score 3, diepte 0) I've discovered timberland work shoes with steel toes and my feet haven't hurt since. And I'm a line cook. They're amazing.
[l5k49lm] (score 2, diepte 1) I’ve been reluctant to pull the trigger on them. I wish there were still old school shoe stores where you could go and get an expert’s opinion. I go to running stores to get workout shoes, because they look at your feet and watch you walk, and recommend a shoe based on your foot. You could use a running store for getting inserts, but I wish there was a server store treat provided the same service.
[l5k6g8e] (score 2, diepte 2) Their running shoes may be different. The nonslip server shoe is shaped weird and I think that is the problem.
[l5k3w3a] (score 2, diepte 1) And make sure you replace them about every 6 months, a year if you are alternating. I argued with someone on another thread who said his shoes lasted him 5 years. I cannot imagine how little support they have after 5 years. I can’t imagine how little support they have after a year.
[l5iz04w] (score 2, diepte 0) Tbh tredsafe at Walmart has always been quite comfortable IMO. Especially for like $25–40 shoes
[l5j3k9k] (score 2, diepte 0) Non slip crocs bistros? The roominess really helps with how much my feet swell
[l5jeqng] (score 2, diepte 0) Dr Martens are expensive, but are super comfortable and long lasting
[l5ju0hc] (score 2, diepte 1) I’m on my 3rd pair in a decade working 45+ hours. These are new as well. So comfortable. Feet never ache. Love them. Just initial price is up there but I’ve spent $360 in a decade and would have doubled that buying cheap with achey feet.
[l5iq9vx] (score 1, diepte 0) Nola has been the opposite for me and for 225 they are just sitting in my house. My feet hurt so bad after taking them off I would walk funny then my thighs and hips started hurting. I do work 3 12 hr shifts and 2 8 hour shifts though
[l5kd671] (score 1, diepte 3) I’m talking about their server shoes. But I don’t think there’s anywhere with knowledgeable staff that sells the server version.
[l5kj2zz] (score 1, diepte 4) Yep. Those were a waste of 200 bucks for me
[l5irahg] (score 1, diepte 0) I have a pair of gales and idk about comparison to anything else bc I always just wore my champions for runners before this. But my calves and feet used to hurt a lot and now they don't, so ima stick with em. I think they were 80$. They were on a list of like "best shoes for nurses" or some shit and I thought... oh same thing lol
[l5j3rgt] (score 1, diepte 1) You crazy. The soles of tredsafe shoes are so hard like concrete and then they put the thinnest insole over it. I bought insoles for the shoes and they were still uncomfortable because of how hard the soles were.
[l5k3lo9] (score 1, diepte 2) Idk I like hardness, I’ve found softer insoles hurt my feet more but maybe I just have weird feet lol
[lo5wp5g] (score 1, diepte 2) Agree I wore them for 2+ years, good for short term
[l5j14fm] (score 1, diepte 0) Can I piggyback and find out some info on oofos?
[l5j91q3] (score 1, diepte 0) Snibbs
[l5jgdsf] (score 1, diepte 0) have you tried adding compression socks and insoles?
[l5k4sdu] (score 1, diepte 1) I just mentioned this in another comment, but if you go to a running store or someplace like REÍ where they have really knowledgeable staff, you’ll get inserts that are best for your feet. The times I’ve gone, they’ve had me take off my shoes and look at my feet and then walk barefoot and recommended inserts based on that. I’ve also found it helpful to bring the shoes with me so that I can make sure I get a pair that fit and don’t leave gaps or are too big.
[l5jsmxp] (score 1, diepte 0) I really love my Vivaia sneakers. They have a nonslip sole and a wide toe box and I can fit a gel insole inside of them.
[l5k9w6u] (score 1, diepte 0) https://a.co/d/bf3Wobb
these babies. cheap, comfy!
[l5kcptr] (score 1, diepte 0) If there’s a specialized shoe store near you, see if they have special in-sole inserts. They’d be pricey, but they should last a long time. There’s a store near me, Redwing Shoes, and a pair of their orthopedic insoles cost around $60. But they last me a good year, and that’s working in a warehouse on a concrete floor.
[l5kg0zz] (score 1, diepte 0) Birkenstocks, if there is a store near you they knock 10% off for servers
[l5kgeie] (score 1, diepte 0) I've been working in the service industry for about 20 years, I agree with the Dansko clogs to a point. I worked a job that was at minimum 9 hours and up to 15 hours... it took about 2 months to break them in but after that had years of decent comfort.  

But you can also look at soft mocs, I have planter fasciiatis and still serve. I buy a specific sketcher shoe.
[l5ku47o] (score 1, diepte 0) Kinda random, but I wear Keen nonslip shoes and I looove them.
[l5lxrxf] (score 1, diepte 0) Ecco. I have been in the restaurant business for 30 years, mostly bartending. If I ever got out of restaurants I would sell shoes for Ecco. They are non slip, polishable, durable, and hands down the most comfortable shoe I have ever worn. Especially being on my feet for 11+ hours. Get the Dr. Scholls insoles (The gel are okay, I prefer the memory foam) and soak your feet in hot water and Epsom.
[l5mnqpe] (score 1, diepte 0) Shoesforcrews.com
[l5ms7tk] (score 1, diepte 0) ![gif](giphy|DrwQCExbpjiDASO6n7)

=== THREAD on2f2w ===
SUBREDDIT: r/bartenders
DATUM: 2021-07-18  SCORE: 9  REACTIES: 32
TITEL: What is everyone wearing on their feet while working?
POST (source_id=post):
I've run through all kinds of shoes with non-slip. I figured I'd start asking all the bartender groups I'm in and see if someone knows something I don't. 
Post a link to them and why you love them, please.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h5p3wfh] (score 14, diepte 0) Depends on the environment. I've worn Doc Martens with insoles to Chuck Taylor's with insoles, but always insoles.
[h5q3ki2] (score 10, diepte 0) Dansko clogs.  Tried docs, red wing boots, all sorts of sneakers and insoles behind the bar for years.  Nothing left my feet feeling as good as these hideous clogs do.
[h5pqk6s] (score 8, diepte 1) Insoles are bae
[h5prk65] (score 6, diepte 0) Sketchers nonslip work shoes with some added insoles is the way to go.
[h5p1nd5] (score 5, diepte 0) In a mellow, safe bar I'd wear minimalist shoes like the Merrell Vapor Glove. When I worked at hectic bars with lots of slip hazards and kegs to change, I had Skechers steel toe work shoes.
[h5pr156] (score 5, diepte 0) Doc Martens
[h5qauql] (score 5, diepte 1) Yeah they look goofy sometimes but it’s the only safest most comfortable choice. It remains a staple in my rotation
[h5p25es] (score 4, diepte 0) Black Vans with Dr. Scholls gel insoles.
[h5q49mi] (score 4, diepte 1) Same! Resisted those ugly clogs for so long but now I can work a double and not have to hobble home. I'll never give them up.
[h5pw4mw] (score 3, diepte 1) Always, always custom insoles that are fit to what you need.

Also super jealous on the Chuck's, they're what I've worn 99% of the time since highschool and have never found a more comfortable shoe (for myself) but I'd never to be able to ware them where I work.
[h5p4214] (score 3, diepte 0) I get a lot of steps in so trainers, specially Reebok’s.  Just make sure if you go that route you buy a second pair if you like them and rotate everyday, they’ll last a lot longer.
[h5pczaa] (score 3, diepte 0) Vans made for makers.  They're the best work shoe Ive tried by far
[h5q2xue] (score 3, diepte 0) Red Wing Blacksmiths.  Game changer.
[h5q9aew] (score 3, diepte 1) Ran with blacksmiths for 2 year, had to do 3 re-soles. Been trying Tims. Better soles, but heavier and clunky.
[h5q8c84] (score 3, diepte 0) Steel toe docs, but the important part is the socks you wear with em. I like 100% wool long boot socks. Whenever anyone tells me docs are uncomfortable I tell them that’s the real secret.
[h5qaaoh] (score 3, diepte 0) Nursing clogs! 1/2 the weight of Danskos and nurses get way more disgusting stuff of their shoes so easy to clean
[h5shof5] (score 2, diepte 1) Buddy I bartend with loves his Allbirds, says most comfortable shoes he owns
[h5peb8x] (score 2, diepte 0) Running shoes, whichever is most comfortable for myself. Currently using Altras with a Sole insole
[h5p4ao8] (score 1, diepte 0) While we’re on the subject anyone try allbirds? They’re extremely comfortable and supposedly waterproof.
[h5sihs3] (score 1, diepte 2) They’re great, I immediately bought a second pair after my first, I was just hesitant about sacrificing them to work.  Haven’t experienced them with water and was worried about running through $115 shoes constantly
[h5pqqcg] (score 1, diepte 0) Hokas at the job that doesn't care what my feet look like and I need to move and shuffle quick, Klogs at the job that cares about the look and I can walk fast but am not maneuvering/shifting fast.
[h5rpwpt] (score 1, diepte 2) Yep, goofy grandma shoes > regular shoes. Just gotta have 1 bad slip to learn that foot grip is POWER! >: o
[h5pwe85] (score 1, diepte 0) I've worn shoes from shoes for crews, walmart braham boots, and currently dr. scholls.
[h5px638] (score 1, diepte 0) I wear this pair of nautica slip ons I got at Ross for like $5. Best shoes I’ve ever worn at a job. They weigh like nothing and have super thick, soft soles. My joints don’t hurt at the end of my 11 hours shifts, lol. And they’re relatively non-slip, non-slips aren’t required at my job but I’ve worked in a pretty wet bar in them and they did great.
[h5px7eg] (score 1, diepte 0) Nike Pulse
[h5q0ydv] (score 1, diepte 0) Currently, slip-on docs with “work boot” insoles. I like that they keep my feet dry ughh & also i look cool af duh
[h5q6nun] (score 1, diepte 0) Air Force 1’s.  They just don’t die
[h5qbq9k] (score 1, diepte 0) Blundstones
[h5qfux2] (score 1, diepte 0) Some chukka driving moccasins
[h5rqhra] (score 1, diepte 0) Dr. Scholls non slips. On the rare occasion I forget my work shoes and  have to wear my converse I feel like the ground is quicksand. Get insoles for the bounciness. It's like the difference between dribbling a basketball and dribbling a rock. 

I haven't worn Shoes for Crews before but a lot of people say it's the best nonslip bottom attached to the worst possible shoe. 

I like Docs but I need waaaay more ankle/foot flexibility for me.
[h5ru8mf] (score 1, diepte 0) Depends on the establishment:  

If it’s a restaurant bar and their slippy-ass floors - non slips from S4C and preferably not one of their horrendous looking designs. (I used to love S4C up now their shoes fall apart too quickly and are uglier than sin)

If it’s at a dive bar with floor mats - Chuck Taylors, Jump Boots, DC Skate shoes… whatever’s comfy.

Just nothing open toed… ever. Not just for practicality reasons but, I admit that my yams weren’t made for sandals. Plus, I think they look ridiculous. Just my opinion - not out to trash talk the Sandals and Socks Heathens out there.
[h5ru9w1] (score 1, diepte 1) > slippy ass-floors

***

^(Bleep-bloop, I'm a bot. This comment was inspired by )^[xkcd#37](https://xkcd.com/37)

