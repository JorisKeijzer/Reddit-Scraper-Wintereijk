# Label-batch batch_0350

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
Schrijf het resultaat naar `batch_0350.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1xgt860, 1hmsvs3, 13xgu3b, 1ayethd, 1jzuv0t, 1p1ksxa).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1xgt860 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2026-10-27  SCORE: 7  REACTIES: 35
TITEL: Good shoes?
POST (source_id=post):
Hi! Apologies for the intrusion, I cannot cook to save my life and have never stepped foot behind the counter at a restaurant. I just need to ask some real folks!

My boyfriend works at a restaurant and is constantly on his feet all day. I’d like to get him some comfier shoes, but I know he needs non-slip & waterproof shoes. I work in healthcare, and we use hokas, does anyone have any experience with those in the kitchen? He’s concerned because it says slip resistant instead of non-slip, but I’m convinced all websites changed their language since I can’t find any true “non-slip” shoes anymore.

So what do you all use that doesn’t make your feet hurt?  
Thank you all so much in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rqj3l01wt40] (score 10, diepte 0) Hoka bondi sr if he has large feet (size 13-15) and they come in wide. Been working for over 20 years not only did this shoe eliminate the pain of being on my feet for 12hr but it's reversing nerve damage. Pairs well with super feet inserts that can be bought online through Amazon. I currently us the Bondi SR and have had no issues with keeping traction wether it's on ice or oil I do recommend dragging your feet on some concrete a few times there's a waxy coating that can get filed down with a few passes
[19rqj0vufu542] (score 7, diepte 0) Shoesforcrews.com
[19rqjo3i3yc0x] (score 5, diepte 1) Hoka Bondi is the absolute GOAT shoe. I wish I found Hoka sooner. I'm an old head still going strong, and one huge reason is my hokas. At work and out of work. They're expensive, but nothing compares to the comfort they provide.
[19rqkwxu32n35] (score 4, diepte 1) Best non-slip sole, but unfortunately the quality has gone down a lot! 

Could wear mine for a year and a half before seeing any wear and tear. 
Last 4 pairs only lasted half a year
[19rqixvbgnj37] (score 3, diepte 0) Orthofeet Tilos
[19rqj77m1a0yp] (score 3, diepte 0) birkenstocks, blundstones, and danskos are the standard but there are a bunch of newer companies that make kitchen shoes these days i.e. mise but i have no firsthand experience with.
[19rqktly89dgj] (score 3, diepte 0) i love my Snibbs! i hate the look and feel of clogs, so i looked for kitchen sneakers. non slip works great, they have great support, and even look decently cool. i have a coworker who has them as well and she loves them too.
[19rqw826b1mqr] (score 3, diepte 1) I bought sketchers recently and told them I was a manger, the guy gave me a whole book, about 50 coupons for 25% off to give out to staff. Was very nice of them.
[19rqj8blv9084] (score 2, diepte 1) Love my Orthofeet Onyx! On my third pair now! Wearing my Tilos rn.
[19rqo5b1wwsio] (score 2, diepte 2) I bought the onyx originally. Didnt love the noticeably heavier reinforced toe box. Luckily returns are easy. So for anyone debating between the Tilos and Onxy, keep this in mind. Love my Tilos pair!
[19rqy20mlbl2b] (score 2, diepte 3) I wear my Onyx on receiving days bc I'm kind of clumsy at times. They've saved my toes a few times. They can be cumbersome until you get used to them.
[19rqizqrdpkdf] (score 2, diepte 0) I’ve lived on Birkie’s clogs for almost 20 years
[19rqja5i0knl0] (score 2, diepte 0) I like my Keen restaurant clogs. Get some nice insoles to go with them, and knee-high compression stockings if he deals with pain and swelling.
[19rqjhxsaerfm] (score 2, diepte 0) New balance 608. Good shoe with a price point. Add a pair of inserts and you’ve got a great set up for less and 100$
[19rqw6om7kfvm] (score 2, diepte 1) buddy just got snibbs and told me he loved them. Gonna try that out next.
[19rqlzd43baed] (score 2, diepte 0) I keep going back to "sketchers work" shoes.  $45 to $75 around here depending on model.  I usually get 18 months out of a pair, and im a big guy.  Currently wearing their Watab, theyre lightweight and breathable. Sturdier waterproof models ive tried are the Dighton and Nampa-Groton.  Both were great.
[19rqzixsnl6qq] (score 1, diepte 4) Good call! I'm but a wimpy pastry chef, so my only job hazard is oven burns on my arm. Yay for battle scars! Lol
[19rra6285sb4w] (score 1, diepte 2) Damn.  I haven't been in the industry for about 5 years, they were my go to.
[19rqj39aosfab] (score 1, diepte 0) Birkenstock clogs, I wear a630s
[19rqk1jlv0xgl] (score 1, diepte 1) 20 years in the kitchen and i have tried everything, nothing compares to the hoka bondi sr. Theyre a bit pricey tho.
[19rsnxbmiyov9] (score 1, diepte 1) My people with the right answer. Love to see it
[19rqj5gzj67vl] (score 1, diepte 0) Florshine. Waterproof. Steel toe. Get him some Dr. Scholl's inserts.  The laces take some adjustment but they are super comfortable and look dressy enough for meetings.

Crocs will ruin your life.
[19rqj92x9rwwz] (score 1, diepte 0) I've used the hoka you're talking about. The non slip is fine in my opinion, but because the are waterproof they don't breath too much and got really smelly really fast
[19rqj9osr0j8i] (score 1, diepte 0) Look up [SRMax.](http://srmax.com)  They make shoes for people who are on their feet all day, including food service and healthcare.  They have all sorts of styles, and they are all oil and slip resistant, and have good arch support.  I've been buying them for nearly 20 years.
[19rqk16lujt5v] (score 1, diepte 0) I love my hoka bondi sr I’ve had em since January of 2025 and they are still going strong and comfy (I would hope so!)
[19rqk27zsl6jp] (score 1, diepte 0) I used to work in kitchens, but now work in an adjacent field. A good pair of insoles + stretching before, during, and after work go a very long way to making life tolerable in a kitchen. I’ve heard coworkers wax poetic about the Dr. Scholl’s kiosks. 

I love my Bekina StepliteX boots (non-slip, steel toe, light, water and chemical resistant). But I suspect most kitchen staff would viciously mock the person in fishing boat boots. Until you’re accepting a delivery in an ice storm, that is.
[19rqx4ta02kir] (score 1, diepte 2) Ill have to try that next time I go to my local sketchers outlet
[19rqzehsmqa8x] (score 1, diepte 3) I have them hung up at work, I'm going tomorrow, I'll really try to remember but they have a QR code for online as well. I'll take a pic of it and you may be able to use it yourself online. Theres a code on there. I'll DM you.
[19rr4g59h0e3k] (score 1, diepte 4) Awesome thanks
[19rqzxdod20kj] (score 1, diepte 0) I like sketchers go walk slip ons
[19rrrkiy241uq] (score 1, diepte 0) Look for slip-resistant soles, a roomy toe box and real arch support. A good insole helps more than a pricey shoe.

Try them on at the end of the day when your feet are swollen, and rotate two pairs so they dry out. Replace them before they feel flat. What floor are you on?
[19ruuujnreycj] (score 1, diepte 0) I have the same question, but don't need the non-slip so much as needing ankle support. Any good recs for boots?

I work retail on a concrete floor, and at this point my feet stay so swollen the only shoes I can get on are off-brand Doc-type boots I accidentally bought a size too big.
[19rqiys3ext9h] (score 0, diepte 0) [https://www.reddit.com/r/KitchenConfidential/search/?q=shoes&type=posts&sort=new&cId=ed88ecd3-c76c-4f58-be46-d144fe75a9e1&iId=1eabf556-4577-474f-8785-334d6287a2cb](https://www.reddit.com/r/KitchenConfidential/search/?q=shoes&type=posts&sort=new&cId=ed88ecd3-c76c-4f58-be46-d144fe75a9e1&iId=1eabf556-4577-474f-8785-334d6287a2cb)
[19rs9q8jpsb4x] (score 0, diepte 0) I recently purchased a pair of redbacks, they’re so comfortable and didn’t need to break them in. 

I’ve tried many non slip shoes, not a fan of shoes but I wanted to try a boot this time. They are a bit pricey as they are steel toed as well but also lightweight.
[19rqji2qnwqci] (score -1, diepte 0) https://i.redd.it/6u229dx201yh1.jpeg

=== THREAD 1hmsvs3 ===
SUBREDDIT: r/Chefit
DATUM: 2024-12-26  SCORE: 6  REACTIES: 35
TITEL: Best shoes?
POST (source_id=post):
I’m looking for an upgrade on my kitchen shoes and after trying to do some research everyone has different opinions (obviously) but I wanted to know if anyone here has one shoe that they would all agree is pretty awesome. I currently wear crocs I found at Ross which isn’t that bad but when I work a double my feet kill me.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m3wm2yc] (score 24, diepte 0) At this point, this sub just needs a pinned shoe thread.
[m3wholp] (score 5, diepte 0) Hoka Bondi. Best thing I've ever done for my feet. Wish I had found them years ago.
[m3wfmmw] (score 4, diepte 0) Spyderco clogs are the only thing I’ve ever worn
[m3wfj7c] (score 3, diepte 0) Im no professional by any means but I helped out in a friends kitchen this summer and spent 11+ hours a day Thursday-Sunday on my feet and wore a pair of crocs that are made for kitchens and loved em. They have extra padding, better grip, and the toes are closed as well

Crocs Unisex-Adult Bistro Pro... https://www.amazon.com/dp/B07CMZNWDX?ref=ppx_pop_mob_ap_share
[m3wtz8f] (score 2, diepte 1) They are awesome I just wish they had more style. But I choose comfort over style nowadays being in my 30s
[m3zmhnm] (score 2, diepte 1) Caution about the Birkis - if your second toe is longer than your big toe, they bang into the toe box pretty severely. I bought a pair and then traded them in for a size too large, which almost solved the problem, but walking backwards is a nightmare.
[m3whil4] (score 2, diepte 0) Mise are all I’ve used for years but to be honest your feet will tell you what’s right for you
[m3wyklq] (score 2, diepte 1) Same. I went through 2 pairs of danskos in the same amount of time I've had my Hokas. The hokas took 0 time to break in and they've seen me through a lot of 12+hrs days on my feet.
[m3zz38l] (score 2, diepte 2) They're incredible. Immediately too. I don't wear anything else. I even wear Hoka flipflops now. They ain't the coolest looking, but whatever.
[m3xkdfo] (score 2, diepte 0) I'm about to buy 2 new pairs of super birki. Orthotics make a huge difference in any shoe you get.
[m3wx43w] (score 1, diepte 1 OP) Do you know which one? I see them but when I click on the culinary option a bunch of shoes come up. Do I just choose the one that I like the most or is there a certain one?
[m3x2sn3] (score 1, diepte 2) Professional is what you want
[m3wg6s8] (score 1, diepte 0) Shoes for crews slip ons for simple/cheap/low profile. Vans for makers for cool look outside of work. Dansk for high profile, hard sole. Birkis for simple and effective. Birkenstock slip ons for easy in and out, breathe ability, and durability. Rm Williams for my parents are rich and I worked in Scandinavia.
[m3wk9ba] (score 1, diepte 0) They look happy though
[m3ym93h] (score 1, diepte 1) THANK YOU. Seriously, we need a chef shoe sub. Also. KEEN, Merrell...
[m3z2nic] (score 1, diepte 1) Please for the love of my high arches pin one!!
[m3wpg28] (score 1, diepte 0) Crocs suck imo, they shrink/smell at times. Birkenstock are my go too. They have non slip soles and different styles to choose from. I like their clogs for their breathable nature, but there are other styles to choose from.
[m3wsgt6] (score 1, diepte 0) Whatever it is get a nice aftermarket insole. They'll set you back an extra $10-20 but you'll be happy you did
[m3x26g6] (score 1, diepte 0) I've fallen in love with my Timberland Pros.
[m3xp0so] (score 1, diepte 0) full disclosure, i’m not a chef, but please look into some barefoot shoes like xero or vivo barefoot. they have a wide toe box and no drop, so they allow your feet to work as intended and strengthen the whole chain from your connection to the ground. shoes with extra cushioning will only exacerbate the problem because they trick your feet into doing less work. my buddy is a cna and he swears by them now
[m3xr7mn] (score 1, diepte 1 OP) I’ll check it out. I just need something that’s comfy and works well in a kitchen. I also am flat footed so my feet hurt after a long time of just standing 12+ hours.
[m3y2rd7] (score 1, diepte 1) You sound like you might also think seed oils are bad for you…
[m3y3tht] (score 1, diepte 2) ha, i’ll let you be the judge
[m3xvksn] (score 1, diepte 0) I was cooking at home in bare feet an instinctively stuck my foot out to save a dropped knife from hitting the floor at a bad angle. That’s when I realised I should probably get some decent footwear to keep myself safe. I got the Profi Birki. They’ve been going strong for years, fit like a glove and have saved my feet from a few accidents. Hope you find what works for you
[m3xy8vo] (score 1, diepte 0) Sika clogs
[m3y2kg3] (score 1, diepte 0) Went from crocs to Blundstones and am so thrilled
[m3y593y] (score 1, diepte 0) My kitchen Crocs gave me the start of plantar fasciitis. So I went to ASICS. Then I went to Emeril’s kitchen tennis shoes that are knock off chuck’s. Those were the best, non skid, comfy and water proof. I also bought new shoes about every 6 months to keep them from breaking down from constant wear. I think that’s the most important part. I turned my old ones into running around or working in the yard shoes. They were fine for running around just not every day, be on your feet on a hard surface shoe.
[m3zghxx] (score 1, diepte 1) Shame 🔔🔔
[m3ytoon] (score 1, diepte 0) When you find a pair you like, buy a second pair and alternate daily. They will last longer. Good luck.
[m3znoip] (score 1, diepte 0) I've been rolling birkies for years. I hate heavy ass shoes, I can put whatever insert I want in, and I can run them through the dishwasher to clean them.
[m3zo11p] (score 1, diepte 0) Your research would have benefited a lot from searching this sub
[m3zpjkz] (score 1, diepte 0) stop working doubles problem solved.I dont kbow how old you are but im 54 now and regret all those extra hours
[m42ejau] (score 1, diepte 1 OP) I usually work two doubles every week at my job and I don’t complain extra money and I can’t really say no since I’m the only one that’s know all the stations. I am moving up in a week to be a BOH supervisor so I’m forced to work 10+ hours now
[m400elo] (score 1, diepte 0) Solved many times over, Blundstone boots are the GOATS!
[m43jytb] (score 1, diepte 0) Birks
[m4cseim] (score 1, diepte 0) https://www.reddit.com/r/Chefit/s/g2PaXWEbqk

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

=== THREAD 13xgu3b ===
SUBREDDIT: r/Serverlife
DATUM: 2023-06-01  SCORE: 45  REACTIES: 35
TITEL: How to relax sore feet/legs?
POST (source_id=post):
So i got a new job serving and i really like it. i had a good night last night, very polite tables, good tips, etc. at my old place i made almost no money because it was so dead and i’m so glad i have this place now. however, HOLY SHIT MY FEET AND LEGS

i’ve worked these kinds of jobs for 3-4 years, you stand up and walk a lot your legs will be sore. last night was long and busy so i was running around a lot and this morning my legs feel like they’re on fire. does anyone have any random ways to soothe your sore feet after a long shift?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jmh55kb] (score 25, diepte 0) Insoles. Saved my life, my legs, my feet, and my back. I thought I had good shoes but was still aching a bit. Then got insoles. I can work a full 8-10 hour shift, running around 30,000+ steps and still be alright. Insoles, my friend
[jmhgy2d] (score 17, diepte 0) Stretch. Hydrate. Epsom salt baths. Sometimes I’ll ice my feet
[jmh0n4d] (score 15, diepte 0) Shoes. The shoes you’re wearing matter more than any aftercare you can do. Personally I rock some decent insoles, and I buy new shoes every couple months. My feet don’t hurt from work anymore, but before I was getting off my feet. Sitting after a long shift is hard, but it’s a benefit.
[jmhvpko] (score 7, diepte 0) Foot massager. 
Come home, take a shower, heat up ur food, eat it while getting your feet blessed. 
Amazon has some for every price range but really your min should be $150
[jmifwv0] (score 6, diepte 1) What kind of insoles? Did you go get fitted or get some regular ones at a drug store? I’ve tried a couple but they haven’t helped a lot
[jmhfsaj] (score 6, diepte 0) I also notice a night and day difference in pain depending on if I'm dehydrated or not. As long as I've had enough water the pain isn't nearly as bad. I use Liquid Iv to help out on super busy days where I don't have the time to be drinking enough water at work
[jmhn1n6] (score 6, diepte 0) COMPRESSION SOCKS!!!! I also recommend [oofos](https://www.oofos.com/?&&gclid=CjwKCAjwg-GjBhBnEiwAMUvNW73ofoPJpn2oH7i0o0xaRjRPcvi1DVgjWZvzUa1UrT9wg_TcxQ2n9xoCjEIQAvD_BwE&gclsrc=aw.ds) recovery shoes for when you're hanging around at home. They have different styles (love their flip flops) and they've really helped combat my problem areas (arch, heel, ball of foot)
[jml24gi] (score 6, diepte 0) Put your feet up in the air. Be sure a fry cook is securely nestled deep down between them.
[jmhx7c3] (score 4, diepte 0) Compression socks and good walking g shoes like hokas
[jmj1vhm] (score 4, diepte 0 OP) Tip for your feet after work... stick a water bottle in the freezer.  Every night after work put the bottle on the side on the floor and roll your foot back and forth on it massaging it.  It feels so amazing while you are winding down.
[jmk3df1] (score 4, diepte 0) So, not a server, never was a server, but somehow this wound up in my feed.  At the risk of sticking my nose where it doesn't belong, it sounds like you want to RICE your legs - Rest, Ice, Compression, Elevation.  Pretty much the go-to for your typical leg soreness, shin splints, etc.  If you Google it, you'll see some guidance on a variety of mainline medical sites.
[jmiixwv] (score 3, diepte 1) Not a waiter, but a factory worker. Your shoes are like your tires on your car. Get good shoes, and you'll be way better off.
[jmjzt1m] (score 3, diepte 1) SAS shoes are what I use. Been using their shoes over 10 years and very minimal pain for me.
[jmlxar6] (score 3, diepte 2) I use the Dr. Scholl ones you get at WalMart, where you go to the display by the pharmacy and it scans your feet and tells you which ones to get. I got my first set when I first started serving 5/6 years ago, I’m still using them lol. The fabric has come off and I put duct tape on the underside so it’d stop squeaking in my shoe, but by far that was the best $50 I ever ever spent. I can work all day long and my feet and legs never hurt. I got new shoes a few months ago and went one day without my insoles to wear them in, never again. I was in so much pain holy cow.
[jmi1adi] (score 3, diepte 1) Came here to say the same thing.  The socks make such a huge difference!
[jmhrsfo] (score 3, diepte 0) At one point I was working 70ish hours a week for like a month and thought I stressed fractured my feet and could barely walk at the end of the day lol. Definitely get some good shoes or at least in soles. My parents got me a pair of Brooks and they made a pretty noticeable difference. Was still in a decent amount of pain but could at least walk. I’d also soak my feet/legs in hot water every night and ice them which helped with some of the soreness. 

I’ve been in and out of serving/restaurant work for a while and if you’re working a normal amount of hours you’ll probably get used to it within a few weeks :)
[jmiksp6] (score 3, diepte 0) I was gifted a fancy foot bath with massagers and spa jets. It’s AMAZING. Realistically I only get to it once or twice a week but 20-30 min foot bath after a shift is a game changer. Also I put apple cider vinegar in mine and it gets rid of the smelly bar feet.
[jmj3izj] (score 3, diepte 0) Compression socks are so important.  If you aren't too damaged yet, I like the Dr. Motion socks from Amazon. They feel more like regular socks material and less sweaty than the shinier, more typical compression socks.  If you have already developed varicose veins like me, you need the clinical ones. It's also a good idea to have at least 2 pairs of quality shoes that you rotate between instead of wearing the same pair every day.
[jmjujwa] (score 2, diepte 1) Epsom salt baths are king or even if you don't have a full tub just sitting in the shower, the hot water is soo relaxing
[jmhrxii] (score 2, diepte 0) Better shoes. Spend the money on good ones. I, personally, wear cloves. They are the shoes made for nurses and they are WONDERFUL. 

Side note, I used to buy like $60 sketchers every 6 months. I realized my back pain was simply from the shoes. As soon as I changed them the pain was gone. 

I, don’t personally do this but I had a coworker who would wear good shoes, but also had a few pairs so she would rotate them; therefore, allowing the insoles to rest and reset to keep their proper form. I would do this if I felt like spending 100’s but I really don’t lol.
[jmhtznl] (score 2, diepte 0) What everyone is saying; good quality comfortable shoes with insoles & stretch after work (entire legs, booty, hips, move your ankle joints around & around in both directions). During most shifts I wear compression socks and after most shifts I lay on my back with my legs elevated for about 5-10 min (both help with leg blood circulation). On tough days when you really need it, give yourself/have a loved one give you a foot and/or leg massage, then do an epsom salt foot bath or full body epsom tub soak. See what works for you!
[jmhvlu8] (score 2, diepte 0) CBD bath bomb! I can’t even describe how amazing it feels. Absolutely knocks out the soreness.
[jmhxv6o] (score 2, diepte 0) find a guy willing to pay u to rub ur feet
[jmj0uyf] (score 2, diepte 0) After your shift lay on your back with your legs straight up on the wall.
[jmje1id] (score 2, diepte 1) I’m not OP but I’m gonna try this!
[jmrjm2j] (score 1, diepte 3) Thank you! Gonna grab some of these this week. I can only wear Danskos so many shifts in a row..
[jmhl5c7] (score 1, diepte 0) Get good quality shoes, and you should be set. After a couple weeks of working the job, your legs will get used to it and won’t be sore anymore.
[jmjzv0z] (score 1, diepte 1) Hokas are like magic.
[jmi2qnw] (score 1, diepte 0) Custom orthotics
[jmio9q6] (score 1, diepte 0) Massage gun for legs, insoles & foot massager for feet.
[jmj7yt3] (score 1, diepte 1) this is what I do and it really helps reduce swelling. Plus you're getting a hamstring stretch at the same time, and taking load off of your knees.
[jmmbl5v] (score 1, diepte 2) I used to bartend 17 hour days at a resort pool bar and let me tell you, at the end of the day, this icy bottle was a god send.
[jmjbx8g] (score 1, diepte 0) Get some good shoes or some good insoles for your shoes. A massage gun or even a vibrator (lmao) can help loosen the tight muscles in your legs. Stretch!! This is important, stretch everyday! If you like the gym and have a couple hours a week to go, then hit the gym, continuing to strengthen your muscles will have a lot of other benefits aside from helping your muscle soreness
[jml1q8m] (score 1, diepte 0) Soak your feet. Your legs are just getting stronger and the pain will go away. But take care of your feet! Soak them, scrub into between your toes more thoroughly, get a contoured pomous stone to really scrub between the toes. 

You are using muscles you aren't used to using. They need to build themselves up. Make sure you eat enough, drink enough water, and rest well. That is all it takes.
[jmlv2b2] (score 1, diepte 0) Legs up the wall yoga pose after work everyday

=== THREAD 1ayethd ===
SUBREDDIT: r/Serverlife
DATUM: 2024-02-23  SCORE: 17  REACTIES: 35
TITEL: Desperate for any ideas on how to make serving in high heels more comfortable 
POST (source_id=post):
I've been working pretty long hours the last two weeks and I'm getting pretty tired from being in heels all day. I'm hiding it from my BF who owns the restaurant because I don't want to hurt his dreams, but I feel like I can barely walk outside of work. I wanted to get some insoles, but my BF says I should try to get used to it first. Any ideas on how to make it more comfortable?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[krucujc] (score 125, diepte 0) Stop it. You're going to do permanent life long damage to your feet for some guy and some job. Feet are important. You can't walk without them. Wake up...
[krud57j] (score 115, diepte 0) > I wanted to get some insoles, but my BF says I should try to get used to it first. 

make this asshole wear high heels while on his fucking feet all day!
[krubczf] (score 65, diepte 0) What type of restaurant do you work in where you need to wear high heels to serve? Are you in a casino/club/gentleman's club? I'd tell your BF - if he's the owner and made this decision on dress code, he should know how uncomfortable it is.
[krubleh] (score 46, diepte 0) Are you serious? I mean... is this real? No one should serve in heels. If your boyfriend thinks he needs his waitstaff in heels he needs a readjustment.
[kruhbco] (score 43, diepte 1) Tell him to wear heels for a shift. He’ll reconsider the policy immediately.
[krudaey] (score 28, diepte 0) serving without being in heels can cause permanent foot damage. i can’t fathom doing it in heels
[kruexce] (score 19, diepte 0) This is a sure fire way to get bunions, hammer toes, future foot surgeries and a nightmare trying to find any shoes that you can wear without horrible pain.  No one should work in high heels EVER.
[kruc3dy] (score 16, diepte 0) Your boyfriend should work a few shifts in heels so he can come up with some ideas
[krukbz5] (score 14, diepte 2) Or heel like it.

:kink unlocked:
[krusj75] (score 13, diepte 1) So I looked at your post history - you work in a hotel, 7 days a week, as the only server, for breakfast, lunch, and dinner. Your boyfriend is more than twice your age. Honey, he is 1000% taking advantage of you. You're not only wearing high heels, you're wearing them 7 days a week, for 12+ hours a day. Relationship advice aside (as that isn't why you posted here), you're being overworked.  You're on the fast track to complete and utter burnout. Your feet will NEVER recover if you don't have days off. I see zero reason to wear the shoes you're wearing to work in a hotel restaurant and also zero reason why you're the ONLY waitress in an establishment open 7 days a week, for all 3 meals.
[krudahy] (score 13, diepte 0) Shoes for Crews has comfortable heels that are non slip. I had to wear them in the 90s at, of all places, Arby's.
[krukg2w] (score 12, diepte 0) As a guy, my first thought is your bf is an asshole.
[krulbig] (score 6, diepte 0) Lmao what year is it wtf? Unless you're at a strip club I can't understand why.
[krun31k] (score 5, diepte 0) Didn’t you post this same story last week and everyone told you that your boyfriend is taking advantage of you?
[krugwii] (score 4, diepte 0) How high are the heels? I wear Mary Jane dance heels and they’re super comfortable but not that high (I’m a cocktail server)
[kruq179] (score 3, diepte 1) I've seen a steakhouse do this to their staff. It's insane with how much we are on our feet
[krugoft] (score 3, diepte 0) This is probably illegal. I’d also not worry about your bfs feelings over your health. 

Does he wear heels all day? While on his feet? Do make employees have to wear them?
[kruhoqv] (score 3, diepte 0) Please show us the shoes
[kruhyam] (score 3, diepte 0) wtf? tell him to work his shifts in heels. I won’t even wear heels on a night out because of the pain. I can’t imagine serving without insoles….
[krugvk0] (score 2, diepte 0) This sounds like a safety hazard too. So what happens if you’re in heels and you’re walking on wet ground?

Non-slip shoes. Everyone.
[krujxx8] (score 2, diepte 0) I’d have him spend one hour in heels and then he can tell me about wearing them. Also I’d explain how he’s going to get sued when someone falls.
[kruo11y] (score 2, diepte 0) An idea is shutting the business down because he's clearly not ready to manage one.
[krubohm] (score 1, diepte 1) Does he wear heels? How would he know that you need to 'get used to it'?
[krupua2] (score 1, diepte 1) This is sound advice.
[kruln3p] (score 1, diepte 0) You will definitely get bunions and the pain will not go away
[kruq3c1] (score 1, diepte 1) OP’s post history is definitely interesting.
[krunolt] (score 1, diepte 0) It's not worth it. Your body may not struggle now but you can do irreversible damage that you'll end up dealing with the rest of your life, potentially. It may sound like a scary boomerism (I'm a millennial) but if I could go back and listen to all the people who told me we only get one body and it's gotta last I would trade anything I have to do so. Perhaps the only sacrifice I wouldn't make to reverse time would be risking meeting my partner. Find a job where can you wear comfortable shoes, serving is hard enough as it is.
[kruny2w] (score 1, diepte 0) You need non slip shoes, serving in heels in incredibly dangerous. Tell your boyfriend to fuck off
[kruoibg] (score 1, diepte 0) My friend has painful bunions because she walked in heels every day. We are early 40s and she hurts when wearing tennis shoes. I would be careful.
[krupj7b] (score 1, diepte 0) I've been in restaurants for 20 years. I have NEVER met a woman (or anyone), in any capacity, wearing heels. There are long and short term safety issues. Your BF has no idea how to run a restaurant and should probably work in some before opening one.
[krupxk4] (score 1, diepte 0) You are going to mess up both your body and feet! You need a new job and one that doesn't objectify you!!
[kruqwpr] (score 1, diepte 0) Can you define high heels? I don’t think I’ve ever been to a restaurant where servers wore high heels.
[krurlzh] (score 1, diepte 0) You already complained about this or you are a bot
[krus1yn] (score 1, diepte 0) Besides the damage to your feet, heels are completely unsafe in that work environment.  Unless for some reason you never have to walk to the dish pit, kitchen, or in the bar.  Nothing like a good slip and fall.  Can’t work for 6 months because you broke something.
[kruu3qd] (score 1, diepte 0) That's such a liability nightmare. They don't make nonslip heels, do they? Yikes.
[kruvb2h] (score 1, diepte 0) I used to cocktail waitress at a casino and we were required to wear heels with at least 2 inches. A lot of girls quit within the first week because they just couldn’t handle 8 hours serving in heels. It’s fucking brutal. I actually got bunions from my time there and the only fix for that is surgery. 

So if you don’t *have* to wear heels, I really don’t recommend it. But if you must, look up the brand Clarks, they make heels specifically for the service industry that help quite a lot.

=== THREAD 1jzuv0t ===
SUBREDDIT: r/Serverlife
DATUM: 2025-04-15  SCORE: 14  REACTIES: 35
TITEL: What’s your Best Shoe Insoles?
POST (source_id=post):
Hi everyone! 

My wife’s feet are killing her every time she is at work. 4 days out of the week, she is always walking around the restaurant and one day just standing. 

What’s your best shoe insole product or even shoe brand? 

She’s tried two insoles products from Walmart (around $15 each) but I’m looking to get her something great. 

Not sure if there’s anything to get in stores or shop online that’s around $30-$100. I want to make sure she’s gets the best and reduce pain for her feet at work

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mn91c31] (score 19, diepte 0) Podiatry appointment where they take a mold of her feet and make custom orthotics. I just had this done in October and it was a game-changer. Also: the runner's heel stretch, many times a day.
[mn9ae4k] (score 11, diepte 0) I love my Hokas for serving. To put in a little perspective, I can work an 8 hour shift on our concrete floors and have NO PAIN (back, hip, knee, feet) when my shift ends. They are 100% worth the price for me. The only downside is they do take about a week to break in
[mn8zxez] (score 7, diepte 0) Superfeet orange.  They last around 6-9 months and are amazing
[mn90hxf] (score 5, diepte 0) this is so considerate and lovely
[mn967e4] (score 5, diepte 0) Birkenstock insoles are amazing.
[mn9gxtv] (score 2, diepte 1) The support in Birkenstocks is fantastic! I need to get a pair to wear on my days off.
[mn9cq5t] (score 2, diepte 1) How much are they? I firmly believe in not cheaping out in anything between me and the ground. Good shoes are a must in my life. Currently I have 2 pairs of Brookes. But I need new shoes before my Disney trip.
[mn9jiyn] (score 2, diepte 2) Near me they are $175 before tax
[mn9jmbu] (score 2, diepte 1) I’m debating buying some today 😅
[mnc8rv3] (score 2, diepte 1 OP) Ooh I’ll check this out! Should help a lot
[mn8zohs] (score 1, diepte 0) Remind insoles.
[myx0m7b] (score 1, diepte 1) Actual studies on this have shown custom insoles to be no different than off the shelf ones. Save your money.
[myx58ev] (score 1, diepte 2) I have plantar fasciitis & every step was painful for 6 months last year. My insurance covered this.
[mn93fv9] (score 1, diepte 0) Not a server but a retail worker and I use Aetrex, totally worth the price
[mn9h92u] (score 1, diepte 2) I have three pairs of insoles and if I’m wearing shoes other than my Birks on my days off, the insoles get pulled from my work Docs and into whatever I’m wearing (usually my converse or my Rothy’s).
[n7o1i1n] (score 1, diepte 1) Any specific kind?
[n7o67l5] (score 1, diepte 2) I wear the Birkosport insoles
[mn96c42] (score 1, diepte 0) Not an insole but I’m the past I had great luck with avía non slip shoes for waiting tables.  They have a cantilever heel so your heel never actually strikes the ground.  The best shoe I ever used when serving.
[mn99k9z] (score 1, diepte 0) What shoes does she wear?

I recommend Hoka, Saucony, specifically their higher end cloud-like soled shoes.
[mn9jt0x] (score 1, diepte 3) Thanks.
[mn9oj9s] (score 1, diepte 1) Best shoe ever!
[mn9r3ur] (score 1, diepte 1) are they non slip?
[mn9vje2] (score 1, diepte 1) my hokas changed my life!! my feet feel so much better after a long shift. and I added some Superfeet insoles, as others have recommended, and it’s like night and day compared to my sketchers and CVS insoles!!
[mncch0w] (score 1, diepte 1) Hokas are the only shoe I serve in. I wear docs and insoles for bartending. 
Hokas are the best by far. I have to serve two stories by myself and I’ve never had any pain. Thank the lord.
[mn9fwd0] (score 1, diepte 0) New Balance Ultra Cushion Insoles.  They’re expensive, but so, so worth it.
[mn9kk7a] (score 1, diepte 0) Red Wing Shoes has a machine that scans your feet and tells you which insole matches. To say they are more comfortable would be an understatement.
[mn9s8ko] (score 1, diepte 0) I got an affordable pair of work sneakers from sketchers! They’re nonstick and very comfy :)
[mna6iw1] (score 1, diepte 0) Dr Schools hybrid non- slip boot sold at Walmart. Add the pricier foam sole inserts, not the gel. Very comfortable. Do not purchase if there is tons of food on the floor. As the non-slip sole surface has the tread of a snow tire.
[mnaarmq] (score 1, diepte 0) Cadence insoles hands down!  They are both soft and supportive.  My feet are messed up and the combination of Hoka shoes and Cadence insoles is magic.  They aren’t cheap but for over the counter they’re life savers.
[mnabiv0] (score 1, diepte 0) If you have a Good Feet Store nearby try that.. they’re not cheap but their system works. I used my flex spend.. after being miserable for a long time I was willing to try anything..

It worked. My husband said. “I haven’t seen your eyes sparkle like that in a long time..
[mnc8o7t] (score 1, diepte 1 OP) Wow! I’ll look into this!
[mnac85f] (score 1, diepte 0) I like my air max black air max 90’s when I’m serving eh are great and comfortable
[mnacfb4] (score 1, diepte 0) Go to a Walmart or cvs or something that has the Dr scholls foot scanner thing it helps determine which type of insoles you need. 
OR onclouds have saved my feet and knees, never used them while serving/bartending but they have changed my life working in the operating room, I wish I had them earlier.
[mnaq8b6] (score 1, diepte 0) Invest in a good pair of shoes. The cheap shoes gave me shin splints, and I was miserable. Good walking shoes, Dansko, Reiker, or Shoes for Crews.
[mnb3cpd] (score 1, diepte 0) Check online for a brand called forward arch! Completely changed, removed lower back & knee pain.
[mnb614l] (score 1, diepte 0) Spenco 3/4 length Orthotic Arch Supports insoles. I have a pair in both of my work shoes, and wear them on alternate days (more than doubles the life of both pairs).
[mnb97ft] (score 1, diepte 0) I have a leather pair of altras and they are the best shoes I’ve owned.  I can work back to back doubles and while my body is dying my feet feel great.
[mnghse9] (score 1, diepte 0) Compression socks actually helped me a lot
[mpcqghu] (score 1, diepte 0) Well, first try some OTC insoles like superfeet. Only if OTC insoles hardly help, then go for some custom insoles if long-time standing is job requirement. Nevertheless, I totally hear you how it feel when purchasing an insoles of $200 from doctors! Thx to technology nowadays, there are some much more AFFORDABLE online custom insoles solution: sooley, sprinsole, around $70?, which allows you to scan feet via phones. AND it is refundable within 30 days. I have tried several of them and I would say the quality is as good as those from my doctors' since I guess the way manufacturing custom insoles are similar after all. The support is just enough and very smooth to me.
[mrdqacw] (score 1, diepte 0) I work long shifts on my feet and I've been looking for insoles that will help my feet through that time. I found akusoli, and I wouldn’t change them for any others.
[mrebz6r] (score 1, diepte 1) I agree, I'm already on my fourth pair of them. Akusoli insoles are definitely worth your money.
[mvt73hn] (score 1, diepte 0) Slimflex or Interpod if you are based in UK.
[n1g9kql] (score 1, diepte 0) My feet used to kill me after restaurant shifts too, especially on double shifts. What really worked for me was switching to FP Insoles. I used their foot scan tool on fpinsoles.com and got matched with the Kingfoam Orthotics  they’re not heat moldable but have solid built-in arch support and absorb a ton of shock. They’re in your budget and honestly made a big difference in how my legs and back felt after work.
[n9lban6] (score 1, diepte 0) Just got the HYKLE Impact Pro insoles—and wow! Instant relief from foot pain and overpronation. The arch support, breathable fabric, and heel cushioning all work together seamlessly. If you’re struggling with plantar fasciitis or just tired of sore feet, definitely give these a shot!
[nhs5mmp] (score 1, diepte 0) My wife had the same problem from being on her feet all day at work. We switched her to FP Insoles (the Gamechangers) and it made a huge difference. They’re heat moldable so they actually shape to her foot, and the shock absorption is insane compared to anything from Walmart or Dr. Scholl’s. You can grab them online from fpinsoles.com they’re around that price range but way more durable.
[mnadaiw] (score 0, diepte 2) Hoka makes one  non slip style and it costs more. I think they identify it by "sr"

=== THREAD 1p1ksxa ===
SUBREDDIT: r/bartenders
DATUM: 2025-11-19  SCORE: 0  REACTIES: 35
TITEL: Most comfortable pair of shoes?
POST (source_id=post):
Titles says it. Starting a new job with a solid 40+ hour schedule weekly. I'm getting old (33 😔), and I'm really starting to feel it in my feet after those long shifts. Currently wearing an ill-fitting pair of non-slick doc martens with two pairs of socks and my feet hurt so badly. I need a recommendation for the most comfortable pair of bar shoes in existence. 

Also taking general advice on keeping my dogs happy. 

Thanks y'all 🙏

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[npra9a1] (score 13, diepte 1) You can’t just make a great pitch and not even mention what the amazing boots are 😭 what a tease
[npqx3vz] (score 10, diepte 0) Junk the Doc Martens and get a real pair of boots. Your feet hurt bc you are on a squishy base and are lacking proper support. Same with tennis shoes. 

Despite seeming the opposite, a solid, harder base is better for your entire body and slight heels (or at least a wedge sole where the heel is taller than the ball of the feet) will keep your body inline better and reduce overall pains. 

Spend the money up front on something that is well made and will last.
[npqp5tu] (score 5, diepte 0) 33 isn't old, Jesus Christ. 


If your feet are not getting used to standing all day even with a decently fitting pair of shoes, look into orthopedic inserts. You might have an arch thing.
[npqs34d] (score 4, diepte 0) Look into compression socks too! They have REALLY helped my feet and lower legs
[npqpy9y] (score 3, diepte 1 OP) 30 is pretty much considered the point when you start feeling your body a lot more. And i'm pretty much half-way through my life. Thought I'd be dead by 25, so this is all just bonus. 

But anyway, yeah its the shoes. At my last bar i just wore Adidas Sambas and had no issue
[npr5w2o] (score 3, diepte 1) What boots do you wear?
[npresy1] (score 3, diepte 2) I wear two different brands but the one I’d recommend over the other are Red Wing Blacksmith. Built to last and simple enough to have less things go wrong with them. 

For instance, my other pair is glove leather lined, which looks and feels a little nicer, but ended up being hotter and eventually failed at the heel seam, which I had to get repaired. 

[https://imgur.com/a/Es6Bnee](https://imgur.com/a/Es6Bnee)

If someone takes my advice and gets these, keep in mind you’ll also probably need to get a quality insole as well (not the cheap, squishy kind). Like I said, these are basic so they come without pieces that usually fail first. You literally stand on a hard piece of leather unless you add an insole (keep that in mind for sizing).
[nprj6si] (score 2, diepte 1) Custom orthotics is key.
[nprgtby] (score 2, diepte 3) I have a pair of iron rangers but I never thought about getting a pair of insoles for them. Maybe that's what they need to make them a great boot for me. Thanks for taking the time to give a rundown tho I'm curious what your other pair is now
[nprj8sy] (score 2, diepte 4) Allen Edmonds Higgins Mill that I bought on one of their super sales. 

[https://imgur.com/a/kbUDdg3](https://imgur.com/a/kbUDdg3)

As you can see they are no longer original. I had them resoled with a Vibram wedge sole and had the piece of leather added to the heel both to cover where the liner ripped and act as a heel counter since the original one broke into pieces. It also takes away (along with the 3/4 insole) some of the extra room I had back there that caused the heel slippage that damaged the heel liner in the first place.
[nptutir] (score 2, diepte 7) Ok that's pretty dope
[nps4vzi] (score 2, diepte 1) My boots really do leave me feeling less tired at the end of the day
[npqzldu] (score 2, diepte 0) Sketchers my dog
[nprhwgq] (score 2, diepte 0) Hoka.    Helped me a ton and lots of medical people who are their feet wear them too.
[npsbulk] (score 2, diepte 0) I am almost 40 and I wear new balances with hard orthotics and I basically never have foot pain. When I start to have foot pain, then I buy a new pair of sneakers
[npqnttp] (score 1, diepte 0) New balance rebels are my current faves. Recently got some Hokas for events and they’re a bit stiff in comparison.
[npqxzyo] (score 1, diepte 2) What’s the difference between Sambas and Doc Martens? 

Sambas have harder soles. Resist going to softer thinking it will be easier on your feet and read my other reply about getting a good pair of boots.
[npqwbyy] (score 1, diepte 0) OnClouds are my best pairs. I also use running socks. They have arch support. Only socks I wear. I also have multiple pairs of work shoes and rotate them. I treat them the way runners treat their shoes. You're supposed to give the shoes a break to bounce back. Why shouldn't that be true for work shoes? If you have a Nord Rack nearby you can find some OnClouds for a bit cheaper. I just got a new pair form there a few weeks ago, I was pleasantly surprised to find a decent variety.
[nprjvos] (score 1, diepte 5) That's a nice looking pair of boots but yikes at that repair being necessary
[nprn1vc] (score 1, diepte 6) That’s why I now prefer boots without a liner. The seam was smack in the middle of the back of the boot. Eventually it’s always going to be the first thing to fail bc of that. 

The Blacksmiths while not having a liner does have a  seam running vertical down the back but they were smart enough to add an additional thick piece of leather on the interior (and exterior) that covers the seam, sewed in the other direction, where your heel rubs against the boot.
[npsmg14] (score 1, diepte 6) Forgot to mention it only failed after like 2.5 years and they only cost $200 to begin with. I got them resoled at the same time before they really needed it bc I sent them off to have it done and I wasn’t a huge fan of the original soles to begin with.
[npqxap1] (score 1, diepte 0) I like Gales! Made for nurses, non-slip, wipe clean, super comfy!
[npr2o3j] (score 1, diepte 0) The professional hokas
[nprcmvv] (score 1, diepte 0) I’ve worked on my feet for twenty years. I won’t wear anything but Hokas or ASICS Gel nimbus now. Yes, my feet still hurt but I don’t want to cry when I stand up in the morning anymore.
[npriqp0] (score 1, diepte 0) HOKAs if you don’t mind that look. I wear blundstones with thick socks and compression socks and plan to get another insole it has helped my calves a lot and arch pain. 

Invest in a good foot massage pod- it’s worth it 👌🏻
[npsn3gz] (score 1, diepte 1) Hard orthotics are underrated. I have a pair of prescription ones and a few other pairs of specialty store bought ones that are also hard that I also use. 

Now imagine you didn’t have to replace your sneakers every year bc you spent twice or three times as much to buy boots that would last over 5 years and then another 5 years with a resole that cost the same as a pair of sneakers.
[npstm7x] (score 1, diepte 2) Hear ya on the boots thing but it’s doesn’t aesthetically pair well with the jeans I have to wear for work. If my uniform changes drastically, I’ll revisit it for sure! What boots do you have?
[nptc5su] (score 1, diepte 0) I love my birkis. Only shoes I’ll wear at this point. Me and all the guys in the kitchen. I used to weqr Danskos but rolled my ankle one too many times.
[npuyca1] (score 1, diepte 0) Despite starting as an orthopedic work shoe, Dr Martens is more about fashion nowadays. The exception for me is the 8053 casual shoe. My pedometer says I walk over 5 miles a day (2 jobs) and they are comfortable enough that I occasionally wear them on my day off. Slip resistant and easy to clean, too. Unfortunately there isn't one shoe for all, that's just the one that works for me.
[npwo0fl] (score 1, diepte 0) You'll have to pry my Crocs from my cold dead hands, and if the place has cement floors I add some insoles.
[npymnoi] (score 1, diepte 0) Cros!

Wore Doc Martin’s for forever. Pre Croc.
[npzxa6e] (score 1, diepte 0) 42, 15+ years as a bartender. 

I think at 40+ hrs on your feet a week, moving around, lifting stuff, no pair of shoes is going to perform miracles. 
And while there are some shoes that are more comfortable / durable than others, caring for yourself outside of work will be key. 
I elevate my legs after leg shifts, regularly take baths, get massages 2x/month, work out to strengthen and prevent injuries, etc. 

All this being said, I mostly work in Docs and sometimes I’ll wear my running shoes.
[nq5btfx] (score 1, diepte 0) Post removed as it is a frequent submission in the sub. Please use the search feature to find the answer to your question.
[nprnrjj] (score 0, diepte 2) I’ve switched over to Thursday boots. I think the boots I have are called storm chasers and are slip resistant (although the grip isn’t amazing). I used to get pain in my feet and legs and used special insoles to help but I haven’t needed that with these boots. Just gotta get passed the break in period.

