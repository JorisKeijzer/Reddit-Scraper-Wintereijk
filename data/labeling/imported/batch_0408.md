# Label-batch batch_0408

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
Schrijf het resultaat naar `batch_0408.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(8 threads: 1h8bg07, 1d9qn4p, 18tkwac, 4e4zxh, 15msabg, 86vyod, m5rfr2, wo5x3l).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1h8bg07 ===
SUBREDDIT: r/Chefit
DATUM: 2024-12-06  SCORE: 2  REACTIES: 30
TITEL: Best footwear recs for cook on his feet all day
POST (source_id=post):
My (36F) partner (39M) recently got a job cooking for a meals on wheels program. He is on his feet 8 hours a day, in a residential kitchen. I'd like to get him some decent footwear for Xmas to support him, as he's been complaining about his feet, knees, back. He usually wears a pair of Nike dunks. I've been considering the HOKA Bondi 8 (I've heard good things and they are within my budget), any experienced Chefs worn these? I was also contemplating a pair of Birkenstock Tokio Pro...but it's just above my budget so wonderingif its worth it (or am i just being influenced by the bear?). We are located in Montreal, Canada so shopping in CAD!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m0rtb0v] (score 9, diepte 0) https://www.reddit.com/r/Chefit/s/g2PaXWEbqk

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
[m0rrufu] (score 7, diepte 0) Do you guys use compression socks?
Do they help?
[m0rnm7e] (score 5, diepte 0) The Hoka Bondi is the best kitchen shoe I’ve ever had. I generally leave them on when I get home because they are so comfortable. 

Also, just no way around it. Your feet are going to hurt when you first start. You get through it and eventually they don’t hurt. That’s my super power now. I can just stand for 10 hours.
[m0sdgu2] (score 4, diepte 1) lol
[m0rnfp2] (score 3, diepte 0) Lots of options and styles on:
www.shoesforcrews.com

You can filter to include non-slip, or other preferences. I typically purchase a quality insole for mine as well.
[m0sauv4] (score 3, diepte 1) They're a must!
[m0scbon] (score 3, diepte 1) lol fuuuuuck.
[m0v5gos] (score 3, diepte 2) I say the same thing every time
[m0rqw7a] (score 2, diepte 0) I loved those orange crocs
[m0rxpvu] (score 2, diepte 1) I got plantar fasciitis from kitchen crocs so I gave them to my sous who I couldn’t stand.
[m0rxzla] (score 2, diepte 2) LOL
[m0rrfz2] (score 2, diepte 0) Hoka chef shoes. Non slip grease proof waterproof and comfortable.  Very durable.  Come in black and white.
[m0uryw9] (score 2, diepte 1) Every day! I wear the ones that go up to just below my knees, it really helps, I have less foot cramping, my legs don’t get as sore. I bulk order off Amazon every 6 months or so
[m0rncfv] (score 1, diepte 0) I know there are countless threads on this subject but I could use the advice on it finally. I trusted my feet to sanitas clogs for years. I’ve been lucky enough to not have back or feet problems as a 42m in this industry my whole life. I now have an annoying case of plantar fasciitis that just won’t go away. Interested in the responses!
[m0rxljd] (score 1, diepte 1) I got plantar from wearing kitchen crocs. Thank god we have a great masseuse who did physical therapy massages for the Rockets. He got rid of mine and I gave the crocs to my sous who I couldn’t stand🤣🤣🤣 I went to ASICS for a long time then switched to the Emeril brand that look like chucks. Waterproof, slip resistant, comfy insoles and not a bad price. I bought new shoes every 6 months and then rotated my work shoes to run around shoes or donated them
[m0shogx] (score 1, diepte 2) My chiro suggested this rotation in a way. Buying those ortho insoles and switching them to my Nikes once they wear out a bit. It’s been two months and it’s gotten slightly better but as you know with all the standing and stairs and carrying shit it’s tough to let it heal. Appreciate the advice.
[m0s014n] (score 1, diepte 0) Link to birks bruther: https://www.birkenstock.com/us/professional/professions/hospitality/
[m0s1dp8] (score 1, diepte 0) I always recommend Shoes for Crews, they have non-slip models of many popular brands, and worth the investment. Now, it depends on style; I'm now an "executive loafer" wearer, but started with a 16-hole black boot for security. Also, I often recommend getting additional padding with arch support to add into them. As a sous at the start of my career told me, it all starts with the feet and works its way up, and 30+ years later, I have found that to be true.
[m0s37gq] (score 1, diepte 0) I go with Georgia boots Romeo’s
[m0sbn00] (score 1, diepte 0) Mise Footwear and Snibbs are the best I’ve had. Mise is great you can take them apart and hose them down to wash them which is nice. My only gripe was they didn’t breath too well and my feet are on the sweatier side.

Snibbs are what I wear currently and are my favorite. The most comfortable and the most non slip shoes in my opinion. The premium all leather(vegan leather if that matters to you) are a luxurious work shoe
[m0scw56] (score 1, diepte 0) Snibbs
[m0snbnq] (score 1, diepte 0) Berkinstock professional, I’ve been wearing them all my life
[m0t5gds] (score 1, diepte 0) I have the Dakota brand shoes from Mark's Men's Warehouse. They have many models to chose from. I still put insoles in mine. They're great for $100
[m0tq8lo] (score 1, diepte 0) Keen kitchen shoes are expensive, but very comfortable
[m0u1xks] (score 1, diepte 0) Get Sika footwear
[m0usn1h] (score 1, diepte 0) I only use HOKA bondi, been a chef for 12 years and I’ve tried a bunch of shoes. By far the best. 
I had a slipped disc when i started to use them and the pain was so much more bearable when i switched to them. Today my discs are fine. (Unrelated to the bondi tho) I put on a pair of slippers on my last shift and I had to change to the bondi’s within an hour since i started getting aches in my leg
[m0vo9zq] (score 1, diepte 0) i like Snibbs they about about $150 but they tremendously changed the pain i endure at work
[m0wate9] (score 1, diepte 0) Birkenstock Boston or Tokyo. They fucking saved me. No joke. I was losing feeling in my big toe, the poof. Fuckin foot heaven. I would their commercials for free.
[m0xpniz] (score 1, diepte 0) Skechers are great. Non slip and it has gel inserts great for the feet let alone the back.
[m17o2om] (score 1, diepte 0) Dansko Clogs. Hands down best investment I’ve ever made
[m0rvqm3] (score 0, diepte 0) Crocs Bistro Pro

=== THREAD 1d9qn4p ===
SUBREDDIT: r/Chefit
DATUM: 2024-06-06  SCORE: 5  REACTIES: 30
TITEL: Trail Runner-esque, Slip Resistant Shoes for the Kitchen?
POST (source_id=post):
I really love my Saucony Perigrine 12s for the kitchen - They're lightweight, they breathe so my feet don't get sweaty and they're super comfortable. The only thing about them is that they are quite "slick" for being "slip resistant."

I'm looking for a similar "Trail runner" style shoe that is comfortable and breatheable like this one but has some more slip resistance. The Sauconys are quite hazardous in the kitchen. Or, if there is some substance I could put on the bottom of my sauconys to make them less slippy?? Just brainstorming here. 

I'm a 12 Wide, so that makes shows for crews and other options a no-go for me. I've tried many of the "restaurant worker" shoes over the years and in my opinion, they are all atrocious - uncomfortable, sweat-city, terribly made, you guys know...

Thanks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l7g754z] (score 5, diepte 0) Shoes for crews has many options in a 12w, both lightweight and stylish.  They’re easily the best for shoes that aren’t just clogs.
[l7fe66r] (score 2, diepte 0) Shoes for crews
[l7g79l8] (score 2, diepte 1) This is literally the best option
[l7gwn8j] (score 2, diepte 1 OP) Dude, thank you so much for this!

Stoked!

Thanks.
[ntkgh7f] (score 2, diepte 1 OP) Shoes for crews terrible in my experience. 

I recommend going on Amazon and ordering whatever $30 pair of "non slip restaurant shoes" they have. If you've got prime you can get free delivery and free returns. If you can't do that, Walmart has 20 non slip shoes that a bunch of my CO workers used to wear. One guy I knew always switched between two pairs - said it saves the knees in the long run. 

Get some nice, squishy insoles, too 

Good luck, my friend!
[l7f4lg5] (score 1, diepte 0) Lightly coat the bottom of the shoes in simple syrup. Let dry. Apply a few coats. Won’t be slipping anywhere.
[l7f4s11] (score 1, diepte 1 OP) Are you kidding me, bro?? I'm literally about to do this.
[l7f7wjg] (score 1, diepte 2) Hahahaha. Yes.
[l7f660f] (score 1, diepte 0) I wear On Running Cloudventure waterproof. They're about $170 but just now need replacing after about 4 years.
[l7gw5pt] (score 1, diepte 1 OP) Very worthwhile investment, I'm sure!

WIll look into it.

Thanks
[l7i45sn] (score 1, diepte 1 OP) Have you found them to be pretty slip resistant? That's the main thing with me...
[l7i789b] (score 1, diepte 2) Yes, they are very grippy. That's the reason they need replaced at this point, I've worn the tread down. Otherwise still very comfortable.
[l7i82qs] (score 1, diepte 3 OP) They look absolutely awesome - Kind of like what my Sauconys want to be....
[l7fcj6q] (score 1, diepte 0) For shoe fit it’s important to try them on. Each brand has a different fit style. For actual running this is the most important thing. Each brand will make shoes with similar other properties.
[l7gw8hk] (score 1, diepte 1 OP) Agreed.

Thank you.
[l7gb0jh] (score 1, diepte 2) Got some NB's...got a red bottom like I'm fancy AND I'm slip resistant
[l7gqmhq] (score 1, diepte 1) The Holden is the only shoes for crews shoe I can vouch for. All others fall apart after a few months
[l7fwsdp] (score 1, diepte 0) Hoka Bondi is probably the closest you'll get to a trail shoe.

In my off time I am a die hard Altra fan and have a stockpile of Lone Peak 6s for both casual and trail use.

The Hoka feels absolutely awful to me and I couldn't even wear it around in the store - but maybe you'll like it?

In the kitchen I wear Keep The Shaheen Gourmand
[l7g5bdf] (score 1, diepte 1) Check out the altra Torin. Basically a kitchen lone peak.
[l7gatkg] (score 1, diepte 2) Have they fixed the issue with the tongue being really stiff and cutting in to your foot? I live in rural Utah these days, and aside from along the highway, I'm fresh out of pavement to run on
[l7gwhuc] (score 1, diepte 1 OP) Have got a pair of Bondis for running! Can't stand em!

lol

Will check out the other stuff you mentioned.
[l7g52oi] (score 1, diepte 0) Pretty sure Altra makes something nonslip that’s similar to the lone peaks. Probably not cheap, but hey, it’s the only work shoe with a toe box like that besides crocs.
[l7gwkrn] (score 1, diepte 1 OP) Will check it out!

Thanks.
[l7ievi8] (score 1, diepte 2) I avoided them for a long time for some reason, not sure why.  We get 2 pairs a year at no cost from work, and I’ve changed my tune quickly.  I got fancy dress shoes, clogs, tennis shoes, and light mesh top runners, and also a pair of water shoes for the beach.  I was honestly shocked when I went through the catalog and realized just how many varieties they had.  They were not nearly as great back when I was coming up years ago and I think that just stuck with me… till they gave me a pair for free.
[l7jahc0] (score 1, diepte 3 OP) I'll give em a try!

This one is sticking out to me. Seems nice and breatheable: [EVERLIGHT™ Men's Black Slip-Resistant Shoes | Shoes For Crews](https://www.shoesforcrews.com/product/22149-everlight)
[l7jb3xg] (score 1, diepte 4) I’m literally wearing those exact shoes right now, and would definitely recommend.  Super light and airy, I actually got one of the black and one of the white and blue ones
[l7jguis] (score 1, diepte 5 OP) Oh, snap! Haha! meant to be!

Thank you so much.

Think I'll go ahead and order a pair.

Cheers.
[l7h7pxl] (score 1, diepte 0) Asics Trabuco. Though they do need a bit of roughing in (the sole) when you first get them.
[l7h8fpn] (score 1, diepte 1 OP) Appreciate it!
[l7hmxv1] (score 1, diepte 0) Keens
[l7i2wfv] (score 1, diepte 1 OP) Thank you.
[mdfsyy8] (score 1, diepte 0) I’m a little late, but my sauconys were so good to me when I worked in the restaurant industry!
[mdgfts4] (score 1, diepte 1 OP) What models specifically??

I bought some Saucony Trail runners and they are the WORST!!! They're really bad for non-slip in general, actually.
[ntk7vag] (score 1, diepte 0) I have the same problem , only shoe I was happy with the least pain in general was Birkenstocks with the double sole , but now the price is like 200$ and last pair I bout was less than 130$ so I’m not gonna pay that much just everybody decided to get in fashion now . I mean come on . So any recommendations ?
I’m getting a new job and I threw my old pairs away cause I couldn’t stand the look of them. Terrible mistake.
By the way I totally agree , 90% of shoes out there are simply terrible. I don’t know how it’s so hard to copy all the running shoes of millions of brands and pairs and just make it slip resistant and breathable honestly. Shoes for crews are terrible shoes , it’s just that they have endless pairs and they market or sponsor them in all industries in hospitality

=== THREAD 18tkwac ===
SUBREDDIT: r/Serverlife
DATUM: 2023-12-29  SCORE: 1  REACTIES: 30
TITEL: Feet hurt while serving
POST (source_id=post):
I’m new to the restaurant industry and I could really use some help from fellow servers. How do you guys handle the feet pain??? I don’t know what to do. I tried flats.. and it felt like I was walking barefoot. I wore boots with a little bit of a heel, and it hurt even more. With the boots , my toes hurt the most. I don’t know what to do and I feel like I’m the only one in the restaurant who is having this experience. I just bought insoles but I’m skeptical cause the cushioning is on the heel, but my toes hurt the worst. Does anyone know how to solve this excruciating feet pain?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kfehpvr] (score 10, diepte 0) If ya toes hurt get bigger shoes.
[kfeiosx] (score 9, diepte 0) try a half size larger or a wider shoe. Don't skimp on the insole either. I have no problem spending $50 a year on new fancy insoles if it means my feet are happy
[kff0kj8] (score 5, diepte 0) Your feet get used to it after a while. I have worked in retail and food service for about 20 years. Your feet hurt for a few months and then the pain basically goes away. You build up the muscles and they are fine. 

Beyond that, I'd say get one of the water foot baths and use that when you are relaxing at home. Or, if your fancy, get a CBD ointment and rub it on your feet. That has helped as well.
[kfete4a] (score 3, diepte 1) Go have your feet scanned and get insoles specifically for your feet . I went to a place called comfort feet here. I bought 100.00 pair of insoles, but they are still awesome after 2 years.
[kfewutt] (score 3, diepte 0) I've been serving for quite awhile.  Doing it 9months pregnant in a multi level building has definitely given me an opinion on shoes.  If I'm looking for other people opinions, nurses are good folks to ask but I think a good running shoe does wonders.  Nike, hoka or for a bit less, sketchers
[kfes17f] (score 2, diepte 0) Boots with a little bit of heel? That would end my feet, you’re a champ for making it through your shifts.
Most resturants that I’ve worked in have a concrete subfloor under the carpet/whatever they finished it with. It’s great for a lot but it doesn’t soften the shock created when you step. 
If you have to wear cute shoes look into something like Clark’s brand with a lot of cushion
If your open to wear less cute shoes and maximizing comfort look into non slip chef or nursing shoes. They are made for hours of standing on hard floors in an environment with frequent spills and sweaty feet. The day I bought the chef croc non slips my life changed lol

Socks are also really important, I notice a big difference when I wear regular socks verse sport socks. The sport socks are made to help blood flow when your feet swell.

Also post shift pressure is your best friend. I have a foot roller (small stand with wood knobs, you set it on the ground and while seated you roll your foot over the knobs) it hurts like hell to use it when your feet are fine but when they are sore it feels so good to use it.

Also when I haven’t served for a few months I’ll take an ibuprofen pre shift for the first week to help me out
[kfeujvn] (score 2, diepte 0) Yoga. 

I did service industry for about ten years before I started. Moved on to massage, and learned about the body. 

The feet hurt from walking obviously. Undo all the tension. 
It takes time but touch your toes every day. Eventually, unlocking the calves and the shins (I can give more details and specific stretches if you like). 

You are repeatedly engaging the lowered half of your body. If you take care of it in return and love on it and focus on receiving that tension, I promise it helps. 

After a ten year gap I returned to the service industry. Feet hurt first few days, then focused on releasing calves and shin, Hama and quads and glutes all the way up. 

Few days of intentional focus and the routine now loosens the legs and feet and toes and have no foot pain.
[kffc4qo] (score 2, diepte 1) Skechers makes nonslip server shoes, they are my go-to.
[kffwody] (score 2, diepte 1 OP) They have to be dress shoes for FOH workers !
[kffwjdd] (score 1, diepte 1 OP) Thank you!! Yeah the shoes the female servers have to wear have to be dress shoes, hence the heeled boots. When you say sport socks do you mean compression socks(
[kfjulyq] (score 1, diepte 2) Yeah compression socks can really make a difference. 
Some non slip brands also make shoes for hosts/managers  which have heels. I wish Payless shoes was still around because they used to make some very cute non slip boots for hosts
[kffwlj5] (score 1, diepte 1 OP) Thank you so MUCHHH
[kffw4h4] (score 1, diepte 1 OP) I can’t wear running shoes :( it has to be a dress shoe
[kfeypdk] (score 1, diepte 0) So besides footwear. Get pedicures regularly as every month and if you can splurge buy a foot massager they run for 150$ to 250$ depending on features.
[kffwea1] (score 1, diepte 1 OP) That’s what everyone says so maybe I need to wait it out
[kff1xal] (score 1, diepte 0) My go to for restaurant work has always been uber cheap walmart shoes (they're gonna be ruined anyway) and the nicest insoles I can find.
[kffwmok] (score 1, diepte 1 OP) They have to be dress shoes sadly
[kff59sg] (score 1, diepte 0) Buy good shoes. Switched to all black Jordans and Nikes and it’s made a world of difference.
[kffd88h] (score 1, diepte 0) Orthotics
[kffkaas] (score 1, diepte 0) Shoesforcrews.com
[kffma0p] (score 1, diepte 0) flats and boots?? Why does your restaurant allow that? I wear regular sneakers and its fine. Your body might just need to get used to the exercise since It can be a very physically demanding job. I burn more calories at my shift than my workouts sometimes. Stay hydrated and eat healthy. Get some foam shoe inserts or the gel ones. Its like $3 at walmart.
[kfg3wb9] (score 1, diepte 2) I would think anything other than non slip sneakers would get your work place in trouble! Im FOH and I wear my worn down pink high tops from 2 years ago. Is your work place fancier than regular chain restaurants? Epsom salt bath after work always eases the pain on my body after a rough shift, give that a try while your body gets used to the lovely manual labor that serving is!
[kffqp3d] (score 1, diepte 0) I think I just lost feeling in my feet
[kfgig7d] (score 1, diepte 0) Get slightly bigger shoes, that'll help with the the toe pain. And orthopedic inserts.
[kfgl8by] (score 1, diepte 0) The shoes for crew high top teagens, been wearing that model for 8 years. Also spent $500 on insoles that last forever. Game changer
[kfgu1qz] (score 1, diepte 0) Doc martens. Breaking them in sucks but they’re the only shoe I wear to work and even after a double my feet don’t hurt.
[kfii1ah] (score 1, diepte 0) Wide fit, but in general a new pair from a
Reputable brand is best
[kfjnez9] (score 1, diepte 0) I get alegria shoes. 

My feet used to kill by the end of my shift. Now I do a 8 hour shift or more easily. Now if I had something to fix the rest of my body.

=== THREAD 4e4zxh ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2016-04-10  SCORE: 17  REACTIES: 30
TITEL: Advice for server shoes that fit with "hip" dress code?
POST (source_id=post):
Hey, y'all! I know this has been asked a fair bit and I combed the old posts, but didn't find anything helpful that was up to date. About a month ago, I took a new job serving at a trendy, hip tequila bar/upscale taco shop. Server attire is to be casual, yet professional, practical, yet aesthetically pleasing. Hip, matching the trendy decor. Hipster casual, basically. I'm having a hard time finding shoes that don't kill my feet. Athletic shoes are forbidden. I have some cool black boots I wear sometimes, but it's getting hot so I don't want to wear them all the time. Right now I'm wearing black Vans sneakers, but I'd like something with more arch support. Shoes for Crews and all the usual server brands like Dansko don't have much that will fit my dress code. Black isn't required, just preferred. I'm also a lady.

EDIT: I get that worrying about how my shoes look is silly. I agree. It is literally a requirement of my work uniform that my shoes be tasteful and cute. Telling me to stop worrying about how they look is unhelpful because that's not the question I'm asking. Some servers do actually have to look nice for their jobs, and I have one of those jobs, for better or for worse.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d1x2sai] (score 15, diepte 0) You know what's hip?  Not breaking your hip in a slip and fall.   Get some no-slip shoes and let the rest of your attire handle the trendy part.

Edit: no slip
[d1x88h2] (score 9, diepte 3) I'm no expert but that sounds like decent grounds for legal action.
[d1x9urv] (score 5, diepte 0) I can't speak with any first-hand experience about the women's shoes, but my men's Mozo shoes are great. I wear the "Maverick", which is more casual athletic in style, but they also make dressier options in their women's line. [mozoshoes.com](http://mozoshoes.com/)

The slip resistance is very good, they're lightweight, water resistant, and comfortable. I got mine on Amazon.
[d1xafuq] (score 3, diepte 3) I wear a pair of mary janes that have a medium wedge heel. They're actually Crocs brand nursing shoes in black. They're comfy and I feel like I look way better in them than flats.

Edited for link: http://www.crocs.com/p/crocs-ginger/10205.html?cid=060&adid=google_shopping_US_10205&CAWELAID=330004870000143735&CAGPSPN=pla&catargetid=330004870000062702&cadevice=m&gclid=CjwKEAjw86e4BRCnzuWGlpjLoUcSJACaHG55RfIof89TEj52WYci-eWCCqycW9YFp2Ix8ZCoqwH8VBoCuMvw_wcB
[d1xbe8w] (score 3, diepte 4) Why don't they come in bigfoot sizes whyyyyyy.  (EU size 42 here.  The ranges that end at size 10 are the bane of my existence.)
[d1x7s7q] (score 3, diepte 0) Try to find some good inserts for your vans, not the $5 gel inserts, but ones that are solid. Your feet will thank you!
[d1x4m3o] (score 2, diepte 1) Nothing says 'cool and trendy' like human suffering for the sake of the aesthetic!
[d1x70pq] (score 2, diepte 2 OP) I mean I definitely agree, but my manager really doesn't see it that way. The uniform is way more strict for female servers, too. The guys get away with athletic shoes but we were explicitly told we can't wear anything ugly.
[d1y04b2] (score 2, diepte 3) Post on r/legaladvice. If a policy is gender-based it's usually illegal.
[d1x72tj] (score 2, diepte 1 OP) Those look so comfy! Not sure if I can get away with those, unfortunately. Makes me wonder if I can get away with Doc Martens, though.
[d1x4hye] (score 2, diepte 0) I've always been a fan of the Skechers line, although they're a little on the pricey side. Some of these flats aren't too bad...

https://www.skechers.com/en-us/women/styles/shoes/work-shoes/non-slip-shoes
[d1xcwsc] (score 2, diepte 2) As a certified klutz who wears the sketches work shoes-- I love their nonslip  and so does my tailbone.
[d1xehqv] (score 2, diepte 1) I don't know how, but my dad found me non-slip shoes WITH memory foam from Sketcher's. No matter how tired I am after a 12+ hour shift, I can still casually kick off my shoes like no problem.
[d1x9hir] (score 2, diepte 0) Doc Martens makes a variety of shoes. Get ones with removable insoles and replace with something good. I'm currently wearing Vivesole plantar fasciitis insoles in a pair of Docs Shoreditch shoes.
[d1xrycj] (score 2, diepte 1 OP) Those are really really cute. Thank you!
[d1xs0w4] (score 2, diepte 1 OP) Normally I wouldn't care because for my previous jobs I've always worn comfortable crew shoes, but it is straight up a requirement of my uniform that I care about how they look.
[d1x2tnd] (score 1, diepte 0) I always go with [Bates boots](http://www.batesfootwear.com/US/en/home)

Not pretty, not too stylish.  But nonslip, comfortable, they make lightweight and steel/composite toed (drop a keg on your foot once and you'll know why I do reinforced toe) options to fit you needs
[d1x6xy0] (score 1, diepte 1) Ooh I like the look of those
[d1xpkwy] (score 1, diepte 2) There are a lot of super cute DM patterns out there.
[d1x717n] (score 1, diepte 1 OP) The flats are pretty cute. Thank you!
[d1xcgks] (score 1, diepte 1) I agree! Docs were my go to for a long time and in the summer I either wear classic high top vans or sketchers walking shoes.
[d1xbcw9] (score 1, diepte 1) Ooh, those are cute. I'm addicted to heels because despite being 5'7", I'm still too short to reach stuff on high shelves in my restaurant, so I'd have to go with the one heeled option, but yeah.  Nice.
[d1xbhpe] (score 1, diepte 0) Somebody here suggested Hush Puppies a few weeks ago, these "Burlesque" ones have a non-slip sole. http://www.onlineshoes.com/womens-hush-puppies-burlesque-black-leather-p_id163450

(I wear Danskos but they are not cute.)
[d1xrzb9] (score 1, diepte 1 OP) Those Burlesque flats are pretty adorable. That may be what I go for. Thank you!
[d1xwpyk] (score 1, diepte 2) If you think of it, let me know how you like them. Supposedly it's bad for your feet to wear exactly the same model of shoe all the time, so maybe I'll try them out too.
[d1xqfpb] (score 1, diepte 0) Just get some danskos. I switch between my danskos and Doc Martens. (They've got the old English bouncing soles sole so they're really comfortable.) Who cares what's on your feet as long as you're not gonna slip and fall.
[d1y7gvl] (score 1, diepte 0) Buy some noslip shoes, tear off the bottom, hot glue that to your cute shoes and I think you should be good.
[d1z05vk] (score 1, diepte 0) I got a pair of ballerina style flats from Payless shoes. They are super cute and comfy. I've had them a couple years now. I use inserts for arch support.
[d1zea64] (score 1, diepte 0) I got some Shoes for Crews "Cabbie" style and they're really cute and comfortable. People think they're just Vans.
[d1xvofq] (score 0, diepte 3) Sounds like it's time to get a new job.

=== THREAD 15msabg ===
SUBREDDIT: r/retailhell
DATUM: 2023-08-09  SCORE: 125  REACTIES: 30
TITEL: Lady got mad at me bc I told her we actually had a wide section in our store (shoes store) just in case she didn’t want to keep bringing up regular shoes asking if they could be ordered in wide…for once I was genuinely so caught off guard by how quickly she got angry
POST (source_id=post):
Sometimes I just genuinely don’t understand people. You guys want help finding/info on stuff we don’t have in the store, but if I offer info on alternatives we DO have that makes me nasty? 

Lady comes up asking if a shoe came in wide. I assumed she was asking if we had it so I told her we didn’t. She asked if they could at least be ordered so I checked for her. Didn’t come in wide and couldn’t be ordered. She comes up later with another shoes asking the same question for another shoe. To which I respond with “just letting you know we do actually have a wide section…” and before I could even finish I get hit with “okay ma’am could you just check for me no need to be nasty…you were very nasty early blah blah” (something along those lines idr) 

At that point I’m just staring at her and looking to my other employees and I even questioned(idk if I should’ve) “me telling you we have a wide section is me being nasty?” 

She claimed I told her earlier that we didn’t have a wide section at all and when I clarified that we didn’t have that specific shoe in wide she still chose to ignore me…

At this point she’s asking for my name, obviously not going to give it, and then she turns to my coworkers and asks them…they I think are also shocked so neither say anything 

“Okay well I apologize if telling you we have a wide section hurt your feelings….do you still want me to check this shoe” 

“Yes please” 

Her husband (assuming) tells her not to worry about it and before I can even give her info on the shoe they’re out the door. Ofc ranting on the way out while she types her review for the store.

If you lash out bc I’m being rude then so be it that makes sense. But I still have people lashing out at me for being helpful too? I am just so confused what people want lmao

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jvi4gs1] (score 71, diepte 0) Some people just want to fight I’m afraid
[jvi572p] (score 30, diepte 1 OP) Just sucks when they leave reviews lying about what happened
[jvi5y70] (score 27, diepte 0) Owner of the store can reply to their review and state details and people will look at the responses as well
[jvjjvt2] (score 14, diepte 2) Should answer their comment with  "this story has been fact checked, found to be a total fabrication and video of the incident can be viewed at the shop to see what actually took place"
[jvi63h3] (score 13, diepte 1 OP) Yeah I doubt my store manager would ever do that lol. Luckily tho my managers are extremely understanding and usually don’t take reviews to heart
[jvi6sx9] (score 12, diepte 0) OP, Thank you for point out the store has a wide shoe section. If I were in her place I would have thanked you profusely.
[jviqs6r] (score 12, diepte 0) How dare you offer options!
[jvi7136] (score 10, diepte 1 OP) I’m starting to wonder tho if that was even the right call 💀💀 considering how angry it made it/how nasty it made me seem in her eyes….ugh people
[jvirfxj] (score 9, diepte 2) It's the right call.

If you were based on commission you would get more sales with that helpful attitude.

Don't let a few bad apples spoil the bunch.
[jvjkicd] (score 7, diepte 3 OP) If only :/
[jvj2lxq] (score 7, diepte 0) When you work with the public after a while you realise that a lot of people are unhinged and irrational
[jvit7uw] (score 5, diepte 0) Maybe she got angry because she was actually embarrassed that she was wasting your time or didn't realise? I don't know, some people seem to react badly if they feel stupid about something they have done and someone had noticed. 

Try not to let it get to you. I used to be a manager in a pizza store and had to handle some bizarre complaints. We used to just laugh about them after hours while eating screwed up pizzas and debate whether they were legit or just trying to get free stuff.
[jvjaw26] (score 5, diepte 0) As someone who wears wide, that would be so helpful to have them altogether. But I also wouldn’t take a regular width shoe and ask if you have it in side, though. I know if it’s not there, it’s not there. Lol. She probably was mad that you didn’t want to hold her hand while she picked out whatever she was looking for. Probably wanted your undivided attention lol
[jvk9njj] (score 5, diepte 0) I would be happy if my local shoe stores have wide sections. Being of the EEE width, it is not easy to find shoes with the required specifications.
[jviung4] (score 4, diepte 1 OP) Who even knows, idk what was up with her, even the people she was with were silent so maybe this is a common thing. 

Ik my managers know who I am and Ik they like me as a worker but eh, ig no one likes seeing bad things written about them
[jvm2g50] (score 4, diepte 0) People are such snowflakes now that just being told it’s not available is rude to them, And by snowflake I mean these people were never told no and learned how to regulate their emotions. Their entire life they’ve acted like a petulant child and throwing a hissy fit and got what they wanted. So they lash out calling you rude, etc. when you’re just giving them information they don’t want to hear. Telling her that there’s an entire section of wide shoes is not rude. It’s actually helpful so she could go to that section and see what she likes. If she has different taste and wants to know if other shoes come in wide she’s got a cell phone in her goddamn hand and Google at her access. Figure it out for yourself people it’s not hard.
[jvptde1] (score 4, diepte 0) People just wanna fight, you can do everything right and it’s never enough.
[jvi7l7s] (score 3, diepte 2) That's good lol most bad reviews are some Karen type individual  anyway lol
[jvm2pbe] (score 3, diepte 2) She’s just used to getting her way by throwing a fit and calling people rude. Hardly anyone likes confrontation and God forbid they get a negative review
[jvir3gm] (score 3, diepte 1 OP) Right Lmao
[jvjbyyu] (score 3, diepte 0) My mother would totally change personality when in a shoe shop and would get all entitled, overly picky and aggressive. She'd have assistants going very red in the face and on the verge of tears. I'd feel deep shame and would smile pathetically at the assistants. I doubt it helped much.
[jvjgwqh] (score 3, diepte 1 OP) It helps lol trust me we notice. 

Well I always notice at least
[jvlxmt3] (score 3, diepte 0) If that happened where I work, we would never, ever stop joking about that interaction. Anytime you were especially helpful to anyone, after the customer left we'd be like "jeez OP why were you so nasty to that poor customer" 😂
[jvi7ryw] (score 2, diepte 3 OP) Yeah lol oh well
[jvnvaj7] (score 2, diepte 3) Ok that makes sense.  The way it came across was that your mom was older (at least to me) and you took her shopping.
[jw1jtko] (score 2, diepte 1) Same, I'm a women's size 7.5 (US) EE with high arches and edema.  Trying to find shoes that fit feels like searching for a golden needle in a field full of haystacks.
[jvlhfun] (score 2, diepte 0) My grandmother used to work in a ladies dress shop doing alterations. Ladies with money would pick out a dress or other clothing, and my Gram and her coworker would make it fit them. Much of her job was sewing smaller size labels onto larger dresses so these ladies could say they wear a size 3 after my Gram had altered and re-tagged a size 12 to fit them. 😉
[jvlyjyx] (score 2, diepte 1 OP) Lmaoo we joked about for a while but we were all pretty confused for a bit
[jvobkx2] (score 2, diepte 0) Damn wide feet people, it’s all about them.  😝 

You didn’t do anything wrong.  Unless of course you were screaming at the top your lungs “the abnormal shoes we have are over there!!! And make sure to use a footy sock on those nasty things!!”

Personally I wear 10D.  Everything sold seems to be wide to me.
[jvodwtu] (score 2, diepte 1 OP) Lmao she wrote in her review that I like harshly told her wides were “over there” or whatever it said 

Even tho in the store she claimed that I told her we didn’t even have a wide section….🤦‍♀️
[jvnrlg3] (score 1, diepte 2) My excuse is I was very young (under 10) at the time. And also aware that the assistants wouldn't have to sit in the car with her on the way home.
[jvnny77] (score 0, diepte 1) Or you could’ve stuck up for the associates and told your mom to chill?

=== THREAD 86vyod ===
SUBREDDIT: r/Target
DATUM: 2018-03-24  SCORE: 23  REACTIES: 30
TITEL: Staying on feet. Tips?
POST (source_id=post):
I was reprimanded for kneeling when trying to zone/push lower shelves. I cannot squat down that low for that long safely, and I can’t imagine bending over while standing is good for my back. I thought kneeling would be the safest way for me to do the job.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dw89f6l] (score 52, diepte 0) I couldn’t imagine anyone who’s been with target long would tell someone they can’t kneel while zoning. Half my shifts sometimes are on my knees doing POGs, whoever told you that has no idea what they’re talking about.
[dw89k0u] (score 43, diepte 2) Tell them to deep zone a base deck on their feet.
[dw8c380] (score 29, diepte 0) I've never been told that in three years... doing POG, pushing, zoning: if I'm near the floor for a long time, I'm either kneeling, or actually sitting cross-legged on the floor...
[dw8bg9h] (score 27, diepte 0) I'd ask them to point out where in the team member handbook it states that, otherwise I'm going to continue zoning bottom shelves like this for hours on end. I'm also 6'3 and an electronics TM, so zoning toys, stationary, SG, and electronics on closing nights and have to kneel for a good bit of it accordingly, although I would be more than happy to bill them for the doctors visit I would need to get the note saying I should be allowed to kneel, so as to not further aggravate any back and/or leg injuries.
[dw8ftif] (score 21, diepte 2) They must either be really short or never zoned before if they don't see the problem here.
[dw89hqa] (score 11, diepte 1 OP) It was the LOD and STL who told me that I need to be on my feet the entire time.
[dw8h6lk] (score 9, diepte 1 OP) You can have perfect or fast. I can’t do both.
[dw88um1] (score 8, diepte 0) I feel like that’s some bs to be repremanded for kneeling to zone, especially the first shelf. I’m 6’3”, so I constantly have to kneel to zone up the bottom 2-3 shelves.
[dw8pfk9] (score 8, diepte 1) I was about to say the same thing, especially if i'm folding tables in softlines I'm sitting on the floor and no one has ever said a word to me lol
[dw8wp5o] (score 7, diepte 2) Tell them no, and then ask for free knee pads because you don’t deserve to work in pain. They can order them for you. We have a TL that used to use them all the time in market.
[dwa65my] (score 7, diepte 1) You need to kneel? Shit when I do pogs, my ass is planted firmly on the ground and I sit cross legged if need be.
[dw8jsao] (score 7, diepte 0) Depending on how long I need to be down in one place I kneel or sit on the ground.  I have never had anyone say anything big about it.
[dw8lwev] (score 6, diepte 0) Is it gonna be like spongebob where they're gonna charge you to breathe as well? There's literally nothing that says you can't kneel and if they truly have a problem, maybe try speaking to a different manager about it.
[dw8gdft] (score 5, diepte 0) My leaders are fine with kneeling, but not sitting cross-legged. Something about taking too long.
[dw8w5nm] (score 5, diepte 1) That makes me wish we had those scooters from elementary PE
[dw8twzz] (score 4, diepte 1) Agree with the other people. My bosses literally don’t give a f if I’m standing or not as long as shit is getting done.

EDIT: messed it up. Fixed it
[dw8rz8s] (score 3, diepte 0) I've been told TO kneel so idk what dumbass told you that
[dw8v5tf] (score 2, diepte 1) Same here, bottom two shelves are a mess? I sit my ass down and lay everything out on the floor. I make and even bigger mess but by the end it looks great. Never been reprimanded for it.
[dw8foyq] (score 2, diepte 0) That's some bs for sure, today i walked passed one of the girls in beauty who was sitting cross legged pushing make up
[dw8ht1k] (score 2, diepte 0) My left knee is kinda messed up so I sit my butt on the ground to zone the bottom shelf.
[dw8vjem] (score 2, diepte 2) Probably something like [these](https://www.conney.com/category/ergonomics-knee-pads-kneeling-pads)
[dw8sad3] (score 2, diepte 0) That sounds like some real bullshit. Maybe if you were sitting they could possibly get away with calling you lazy, but even that's a strech. I kneel, sit, do whatever the situation requires to stock/zone safely and I've never heard of this petty-ass BS. Definitely a quirk of the individual leader and not any kind of real policy.
[dw8b7ez] (score 1, diepte 0) What? You’re not allowed to kneel? Some of these rules man
[dw8k6ku] (score 1, diepte 0) You have those stools? We have little white sitting stools.
[dw8npwe] (score 1, diepte 0) I wear a knee pads at night when i close im 6 foot 5 id punch my lod or stl if he told i coudnt be on my knees while zoning grocery
[dw8rksg] (score 1, diepte 1) Like bike knee pads? Do they get unconfortable wearing them so long?

Do you wear them under your pants?

Asking as someone whos knees hurt when I have to zone and whatnot
[dw8yr90] (score 1, diepte 3) Yup, quite a few people at my store bought their own construction work kneepads, especially a lot of the overnight and remodeling crew.
[dw93kaz] (score 1, diepte 2) I actually wear a single knee pad that is made of foam and fabirc i go down on one knee and slide across the tile as i zone the bottom shelfs its super fast
[dw8yvr7] (score 1, diepte 0) Kinda late, but if you want to try and actually squat/get used to squatting I'd recommend taking a wider stance while holding on to something. While zoning/pushing should be able to hold on to the shelves anyways.

[Squat Rx 1](https://www.youtube.com/watch?v=Rq8CWv8UPAI&feature=c4-overview-vl&list=PLC03D688F10C4DE1F) - around ~1minute he talks about how he trains newbies and holding on to something. I know you didn't ask about fitness, but this pretty much lines up to how one should be squatting and can help you if you do.  

- low bar squat  
- wide stance   
- knees following path of toes  
- toes pointed outwards around a 45 degree/whatever is most comfortable to you.  
- holding on to something at the start    
- you can also kinda 'cheat' by placing any trash like cardboard underneath your heels to give you a raise. weightlifting shoes have a bit of a raise and help people get that deep squat.
[dwahfey] (score 1, diepte 0) My LOD once just sat on the floor while helping a guest. She was looking something up on her device. I don't think my store really cares, just get your work done.
[dwimc5n] (score 1, diepte 0) Seriously? We all kneel or sit on the floor zoning the lower shelves. 

Not one damn thing in the handbook says you can't kneel or even sit when zoning lower shelves. Sit on the floor. We do it, and we zone hella fast too. It's safer, and I'm not going to permanently fuck my back for a shit retail job either.

If you actually get written up about it, I'd call Target Corporate.

=== THREAD m5rfr2 ===
SUBREDDIT: r/Target
DATUM: 2021-03-15  SCORE: 214  REACTIES: 30
TITEL: Total of 10 TMs and TLs combined showed up today. No SD or ETL. The least I can do to thank my team for braving 5+ feet of snow to be here!
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gr1icei] (score 83, diepte 0) That’s about the amount of people running the store on any given day lately.
[gr1tvtj] (score 29, diepte 0) That was nice of you.  A little recognition can go a long way.
[gr1xj0b] (score 26, diepte 0) They did that at my store with the snow in Texas, they bought food for a whole week, and put a coffee and tea station.
[gr1y4ws] (score 18, diepte 1 OP) I hope so! I know how hard it was for me to get here today I just want everybody to know I appreciate them lots
[gr1y83b] (score 13, diepte 1 OP) Looks like we're gonna be dealing with this all week. Thankfully up north we're a lotttt more prepared. Got the plows up and running again finally so hopefully tomorrow looks better!
[gr35a4y] (score 7, diepte 0) Not one etl fuck target thanks for doing this
[gr2ijbe] (score 5, diepte 0) That most be so interesting to be at a Target where it snows heavily. We get no snow in my area. I know snow is a pain in the ass but I'm painfully curious as to how people get in and out and how drive ups work ahaha
[gr5clna] (score 5, diepte 5 OP) There's a total of 2!
[gr3dejj] (score 5, diepte 0) Sounds like someone is getting a you make target award
[gr2rzpy] (score 4, diepte 1) back during the snowstorm in Texas, corporate turned off order pickup and driveups so guests would have to come into the store to pick up previously ordered pickups or buy whatever they needed. some complained, but most understood, given the crazy circumstances!!
[gr2xuk8] (score 2, diepte 2) Oh that's really cool! Sounds smart on corporate's behalf
[gr4iwnh] (score 2, diepte 1 OP) Drive Ups are the same here we just tell our team to be extra careful not to slip and fall. Rather take a hit on the time goal then have somebody hurt themselves because the parking lot is pure ice basically
[gr4ipfb] (score 2, diepte 1 OP) Well in their defense we only have one ETL at my store
[gr4nm25] (score 2, diepte 2) Are you a small format store?
[gr50cmk] (score 2, diepte 3 OP) Nope just suuuper low volume
[gr58csh] (score 2, diepte 4) I’m guessing there aren’t many targets in Wyoming
[gr50ejh] (score 2, diepte 1 OP) Our tarbucks has been closed because we have nobody to run it so unfortunately not an option
[gr323yj] (score 1, diepte 2) What state are you in, if you don'tmind me asking?
[gr4j023] (score 1, diepte 3 OP) Wyoming!
[gr4y8wl] (score 1, diepte 2) Oh shit that's crazy. Do you guys have special Target drive up jackets for this?
[gr50nvy] (score 1, diepte 3 OP) Yeah tons of them actually! And drive up winter hats and drive up umbrellas and windbreakers
[gr30mtn] (score 1, diepte 0) Is that your break room?
[gr4io5e] (score 1, diepte 1 OP) Yes haha it is seriously the smallest ugliest breakroom is all of existence
[gr4o5bj] (score 1, diepte 2) Reason I asked is the camera... uh... I don’t think they’re allowed to install a camera in the break room.
[gr50k5d] (score 1, diepte 3 OP) I don't think they'd put it in there if they weren't allowed to? There's a good chance yours has one too it could just be concealed
[gr7epm0] (score 1, diepte 4) Suppose it matters what state you live in.
[gr4iqq2] (score 1, diepte 1 OP) Just doin my job ma'am
[gr4nkxd] (score 1, diepte 0) During the blizzard this weekend everyone who showed up got free tarbucks
[gr52qw5] (score 1, diepte 2) That is not good. My store only had one person show up before we closed at 2pm. Also you did a great job.

=== THREAD wo5x3l ===
SUBREDDIT: r/Costco
DATUM: 2022-08-14  SCORE: 13  REACTIES: 30
TITEL: Comfy footwear recommendations for Costco employees?
POST (source_id=post):
I started working at my local warehouse about two weeks ago and just started experiencing significant foot aches the last two days. I work front end and am on my feet constantly and I'd like to know if anyone has any advice or any recommendations of shoes that have worked for them in this case. I currently wear Brooks which have been amazing for working out. Unfortunately it seems that they are not currently "working out" for me at my job.

I'm no stranger to working hard and standing for many hours but it seems like it's gotten a lot worse just over the last two days. I'd super appreciate if you have any tips and/or footwear recs for me. Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ik9u0zd] (score 16, diepte 0) Hokas or Keens with a QUALITY insole
[ik9raw1] (score 7, diepte 0) Hoka One One Bondi 7’s and Gaviota 4’s have helped me tremendously
[ik9y0no] (score 6, diepte 0) I bought the Hoka Clifton 8 as recommended by the Costco PT and they are amazing, didn't even need different insoles and I have had a lot of issues with my feet in the past (plantar fasciitis).  No breaking in period, they were great from the second I put them on and my feet have never hurt wearing them.
[ik9z6fy] (score 6, diepte 0) New balance rebel v2. Adidas ultraboosts. Nike invincible. I understand these are running shoes, but they are the most plush shoes I’ve ever worn.
[ik9vw5v] (score 5, diepte 1) Have to vote for Keens too. My RN daughter introduced them to me as I, too, was on my feat most of the day. "Dad, you gotta get Keens, we all wear them!"
[ikamb73] (score 5, diepte 2) They’re bomb, I get about 1,000 miles of walking distance out of them.
[ikbgv0i] (score 4, diepte 2) I use superfeet insoles, and yes you will burn through insoles, I think they’re good for like 300 miles?
[ik9vkgn] (score 4, diepte 0) I wear Keen and Kodiak, they tend to last longer, and are very comfortable. When my husband worked for Adidas that what I would wear but honestly, I would replace them every three months, otherwise my feet would start hurting.
[ik9kbpw] (score 3, diepte 0) One thing have noticed about my shoes (and in particular athletic/running type shoes) is that the inside will wear out before the outside starts showing a lot of wear. When my feet start hurting I get a new pair of shoes and that helps considerably. For me this is every 6-8 months (walking about 3 miles per day). Also inserts like Superfeet can help too.
[ik9rhp9] (score 3, diepte 0) I walk a lot for workout and I love Merrel (Merrel Moab) non waterproof, go with a vibram sole. I also have multiple pairs to swap around each day.  
Actually I only wear those shoes, workout or not. Take care of your feet.
[ikahlzt] (score 3, diepte 0) I've had a few Keens and the best one so far was the Braddock style, Lasting the longest so far. Though I work deli so I need more waterproof and slip resistance. I've seen many people wearing good quality lightweight sneakers for mid-shift front-end.  If your doing stocking at all you might want toe protection. Some people swear by crocks but YMMV.
[ikai3hv] (score 3, diepte 0) On-the-clock Crocs with the lite ride insert. Or if you don’t like the clog shape/poor breathability, then the croc lite ride pacers, which looks more like a regular shoe.
[ikapv9h] (score 3, diepte 0) Which Brooks are you wearing? All of their shoes are good, but some provide much better support than others. [Here’s a list from a clinic.](https://www.hruska-clinic.com/wp-content/uploads/2022/06/2022-SHOE-LIST-V1.3-PATIENT-HAND-OUT.pdf)
[ikatnrk] (score 3, diepte 0) Hoka One Bondi 7 without question.  Also, take a look at what Costco employees are actually wearing.  You'll see a lot of Hoka.
[ikatu61] (score 3, diepte 0 OP) Thank you all for the amazing input! I'm going to look into all of these and do some research on what may be the best option for me on my day off tomorrow :)
[ikbzizr] (score 3, diepte 0) Almost all of the ladies in my store wear Hey Dudes. I was skeptical because they look so flimsy, but they are even more comfortable than my Crocs nurse shoes.
[ik9li3i] (score 2, diepte 0) I feel good in ultra boosts and ASICS gel lyte 3’s. Google says good things about Nike ZoomX Invincible, but haven’t tried those first hand (foot?). Maybe some foot inserts could help as well. 

A lot has to do with foot shape/size, so please try em out before committing long term!
[ikb69ql] (score 2, diepte 1) Any recommendations on a good insole?  I burn through most of them.
[ikb4qhs] (score 2, diepte 2) The right shoes shouldn’t take any time to break in - that’s a sign they may not be the right shoes for you.
[ikava9e] (score 2, diepte 1 OP) Launch 8. Thanks for the resource
[ikbqh2s] (score 2, diepte 1) Also make sure you’re using a quality cushioned sock as well.  I will add in my vote for Hoka Bondi 7 (the new 8s didn’t feel as good to me personally)
[ikaz9c6] (score 2, diepte 0) I wear Brooks Ghosts and I also work in a warehouse and am on my feet all day. They are the only shoes I buy for work now.
[ikbznzn] (score 2, diepte 0) If you have a foot arch, look into Nike Air Zoom Pegasus or Asics. Academy Sports have great discounts on these shoes.
[ikc1lze] (score 2, diepte 0) I have very flat feet and have had good results wearing Birkenstock sneakers. I used to work on my feet all day and they were great. I also had some custom orthotics for a different pair of shoes and that worked too. They won’t be as light but if you need the support they’re worth it.
[ikc3jul] (score 2, diepte 0) Dansko clogs if you are standing a lot. It does take some time to break in though
[ikavgt2] (score 1, diepte 1 OP) I was wondering about that when I was working yesterday. My shoes are still doing pretty good on the bottom but it did feel like my soles were more squished down than I remember them being before
[ikau2lj] (score 1, diepte 1) Also, are they new Brooks because it usually takes me a few weeks for my Brooks to break in.
[ikda5gp] (score 1, diepte 2) I started buying shoes on that list in 2018 and it’s been a life changer/saver.  While I do read online reviews, there are times when it’s better to have the opinions of professionals. That clinic has specific reasons for including and excluding shoes, and they provide a video explaining their picks. 

If you don’t know what kind of arch you have (high, mid, low), I recommend going to a store like Dick’s Sporting Goods and standing on their special sensor thingy.
[ikna1g7] (score 1, diepte 0) 350s

