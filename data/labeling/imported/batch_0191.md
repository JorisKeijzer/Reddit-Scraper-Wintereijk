# Label-batch batch_0191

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
Schrijf het resultaat naar `batch_0191.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 179977l, 1d9pict, 1uhfncl, qkkbin, 1tz1fog).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 179977l ===
SUBREDDIT: r/cna
DATUM: 2023-10-16  SCORE: 7  REACTIES: 54
TITEL: Good shoes for a CNA
POST (source_id=post):
Ok so my sister is a CNA and i heard her say recently that she needs new shoes. She’s basically run the ones she has into the ground and its actually affecting her feet. 

I want to get her a new pair of decent shoes. What are some good ideas. From google i saw vapormax and ultraboost. But that could just be nike and adidas paying for sponsor slots on web search or something.  

So I’m asking what shoes can i get her from $100-230. That are comfortable, not ugly, and a CNA can wear.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k54xkf5] (score 22, diepte 0) I love my Hokas.
[k55rumr] (score 7, diepte 0) I have Cloves and love them. Have been using them for 3 years and they’re still solid. They’re made out of material where if you spill something on them you just had to wipe it off with a bleach wipe so it was super great for phlebotomy and CNA work for me. Also super comfortable
[k564a68] (score 6, diepte 0) On cloud change my life
[k554x44] (score 4, diepte 1) I also vote for hokas!! I use them and really love them!! But get the non slip and work hokas not the running ones. I prefer the working ones better since they are waterproof as well.
[k557liq] (score 3, diepte 0) i have the hoka bondi sr and they're great, but really it's the compression socks that saved my feet lol I forgot to wear them once and it felt horrible after my shift. I'd recommend taking her to a store to get her fitted though if that's an option, everyone's feet is different so if you're gonna spend $100+ you want to be sure you get one that's perfect for her feet! :)
[k55u94t] (score 3, diepte 0) I wear Danskos. But really, shoes are very personal. She should go and try on a few pairs. Personally, I can't wear anything with a soft footbed so that rules a lot of things right out.
[k56635g] (score 3, diepte 1) I also west Danskos. But what really made a difference for me were compression socks. I wear them every time I’m working on my feet and they don’t get as sore.
[k57hz5b] (score 3, diepte 0) I like crocs
[k57rtk7] (score 3, diepte 0) I love my cloves and wear them every shift
[k581x5c] (score 2, diepte 1) Agreed, I think any good shoe works fine, it’s the compression socks that make a HUGE difference for me
[k5i4zi4] (score 2, diepte 1 OP) I’m thinking ons cloud monster along with some compression socks like you say. Would those be good?
[k56qnll] (score 2, diepte 3) These are the ones I have. [https://www.zappos.com/p/hoka-bondi-sr-black-black/product/9396365/color/183092](https://www.zappos.com/p/hoka-bondi-sr-black-black/product/9396365/color/183092)

(I'm a woman, but I have big feet, so I buy the men's shoes for the wider toe box.)
[k56qpl1] (score 2, diepte 2) Yes! Definitely waterproof!
[k56a53w] (score 2, diepte 1) So they had this pair similar to Vans, the guy at the shoe store talked me into. I HATED them. They killed my feet after an hour. Perhaps the tennis shoe style is better, but if those were indicative of comfort… I’d steer clear. They felt great at first, too, so it was pretty upsetting. 

Now, idk their return policy, but if they have a decent one, might be worth trying out just to see.
[k5aqi48] (score 2, diepte 3) Jesus I’m glad you said this because that’s also the brand I was talking about. I was even confused as to why I didn’t see the shoes I was talking about!

[Here](https://myrivalshoes.com/collections/mens-lifestyle/products/deuces-twin-gore-canvas-slip-on-mens-ashwht?variant=42997839626483) they are. I hated them. I threw them out. They were awful. 

But I stand by trying out different types for different people. Everyone’s feet are different!
[k55fu8s] (score 2, diepte 0) I wear the brooks ghost and they work great! Also there not to horribly expensive I got them at sports store for $90
[k56h3l4] (score 2, diepte 1) I love my Brooks.
[k55qirg] (score 2, diepte 0) Hokas are probably going to the best shoes for her. Find out if she has an arch on her foot or if she has no arch. The right shoe makes a difference.

But one thing for sure would be to get compression socks. They help a lot if she's going to be on her feet a lot.
[k57ruv6] (score 2, diepte 1) I second the vote for cloves
[k56agr1] (score 2, diepte 2) I've used those and felt no improvement. But it was always my feet that hurt, never my legs.
[k57lnrt] (score 2, diepte 1) Agree so much! I love my on clouds and they are cute mine are pink. I think the Hokas are ugly as sin
[k56nx4q] (score 2, diepte 0) Hoka's
[k575txh] (score 2, diepte 0) I have Clove with additional support insoles. They have been holding up well for nearly two years now and are water proof. Has been very useful for keeping myself dry/cleaner and is easy to wipe down with bleach.
[k54pg82] (score 1, diepte 0) i like ons and o hear good things about hokas. i wear my ons daily with compression socks and my back pain is lessened and my feet don't hurt as much. they also come in waterproof!!
[k5i6gia] (score 1, diepte 2) yeah!! i have the waterproof clouds and i love them sm
[k56maha] (score 1, diepte 2) could you send the link for the ones you have? I want some for my cna job/nursing school
[k5d0y6t] (score 1, diepte 4) Exactly this ones!!
[k5n3x02] (score 1, diepte 2) Get waterproof. Hokas are not cheap and a client peed on my Cliftons within 48 hours of wearing them. Washed them numerous times but smell never came out. $135 flushed down the shoe toilet.
[k581uey] (score 1, diepte 1) My sister bought hokas locally and my brother in law bought “hokas” from dhgate for probably half the price, and they are quite literally the exact same thing, same logo, some comfort, same materials.. just a thought
[k55aspv] (score 1, diepte 0) Rebel is a new brand that is fantastic.
[k5aq5qq] (score 1, diepte 2) I got really confused by your comment and had to check my shoes when I got into work and the brand is Rival, not Rebel. They did kill my feet for my first shift but that's just breaking in the shoes. They've been the best shoes I've found so far.
[k5bkj6i] (score 1, diepte 4) These are the ones I'm wearing currently. Maybe the different styles make a difference? You're right about how everyone's feet are different though!

[https://myrivalshoes.com/collections/womens-lifestyle/products/the-ace-rise-court-shoe-womens-whtwht?variant=43607957700851](Here)
[k58as0c] (score 1, diepte 1) I also love my cloves!
[k58fyfe] (score 1, diepte 1) I've wanted to try Cloves but they don't have wide width 😭
[k56ai41] (score 1, diepte 2) I've used those and felt no improvement. But it was always my feet that hurt, never my legs.
[k57rg5m] (score 1, diepte 2) Hahaha mine are cute too, I love the color. I never even tried hokas
[k5ivsg2] (score 1, diepte 3) I’ve had a couple people tell me they hurt their feet
[k5ayfoi] (score 1, diepte 1) They're so cute, my friend got the waterproof ones and they're my next pair once my brooks wear out
[k564xw2] (score 1, diepte 0) I have almost no arch and circulation issues, and Danskos + compression stocking have been a lifesaver. $150 or so a pair, my last pair lasted 6 years and I'm currently in year 3 of current pair.
[k5674c4] (score 1, diepte 0) I used Dansko Professional clogs, loved them
[k56tdly] (score 1, diepte 0) You can get her skechers I think those one are perfect and that's what I used in daily bases at work... spacial if she pretty much on her feet majority of the shift.
[k5749l1] (score 1, diepte 0) Avia non slip. Got them off Amazon but they’re also available at Walmart. Built in cushion.
[k5axbr8] (score 1, diepte 1) crocs are great if you have flatter feet, but i have very high arches and am in immense pain if i wear crocs for a 12 hour shift
[k5axt9s] (score 1, diepte 2) Weird I’m the other way around so I must have the opposite problem. I would cry after every shift until I started wearing crocs.
[k5ay73t] (score 1, diepte 3) there’s a lot of techs and nurses that wear crocs but they don’t work for me. i love my brooks tho, they’re the highest arch support possible and i adore them
[k5n4img] (score 1, diepte 2) High arches and narrow feet here. I curse manufacturers  for ignoring this segment.
[k57p4ef] (score 1, diepte 0) Brooks
[k58lj6k] (score 1, diepte 0) Brooks
[k58tsxz] (score 1, diepte 0) I have a pair of Hoka's and absolutely hate them. They're not as comfortable as I thought they would be and they wear out really quick. I like On Cloud and Brooks.
[k5ahlxe] (score 1, diepte 0) i have some sketchers that cost me $80 and some grey walmart slip ons that cost me $20. the latter were far more comfortable and the burning pain in my lower back went away
[k5bfy2o] (score 1, diepte 0) Brooks.
[k8bnz9q] (score 1, diepte 0) I like my K-Swiss tubes. They have very good arch support and definitely make my feet pain free by the end of the shift.

=== THREAD 1d9pict ===
SUBREDDIT: r/cna
DATUM: 2024-06-06  SCORE: 30  REACTIES: 54
TITEL: Best shoes?
POST (source_id=post):
Since I’m going to be on my feet a lot more, wondering what brand/type of shoes you’ve found to be functional and comfortable. For school, my shoes have to be solid black or white, water resistant leather with slip resistant tread.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l7exmsl] (score 17, diepte 0) hokas are pretty popular, a lot of my coworkers like them too. no pain or anything when i wear them for my 8s, just annoying because they squeak lol whenever i walk through the dining room, and when i work 16s i pair them with compression socks.
[l7ev7tt] (score 9, diepte 0) Clove
[l7fipw3] (score 8, diepte 0) I like on clouds but they’re not in the requirements. There’s some crocs that fit the bill and I wear them to work often also, great for giving showers bc they are totally waterproof. I think they’re called Work Crocs or smth
[l7f3do2] (score 6, diepte 1) im kitchen staff and i feel like all my shoes squeak in the dining room lol
[l7fabcl] (score 6, diepte 0) Running shoes or walking shoes. Dress for comfort first and foremost.
[l7fj7nn] (score 5, diepte 0) Aisics!
[l7fvbil] (score 5, diepte 0) I really like Cloves. Easy to clean. I use the purple wipes to clean them end of shift
[l7gfflt] (score 5, diepte 0) I wear brooks adrenaline and ghost. You can sign up for the Brooks Pro program and you'll get 40% off regular priced shoes purchased through the website. You just have to send them proof that youre a licensed medical professional (I think I sent my lisense number?) I think the shoes are regularly $140 and I end up paying $84 after the discount.


The website is brooksrunning.com
[l7fc7nm] (score 4, diepte 1) Second this I’ve been wearing them for 3 years very comfortable
[l7f1wjy] (score 3, diepte 0) I’ve had several pairs of cloves now and really enjoyed them. Rn I have the new cupercush Alto ones and they are cute and comfy! 
I personally can’t get past the look of Hokas but have always heard they are amazing
[l7fc661] (score 3, diepte 0) Cloves been wearing them for 3 years every comfortable
[l7gsy1d] (score 3, diepte 1) Damn it looks like it’s been [changed.](https://support.brooksrunning.com/hc/en-us/articles/6229829865627-Where-is-my-Pro-Program-membership)
[l7gzroy] (score 3, diepte 0) Tbh I spent $22 at Walmart on a pair of ASICS with extra memory foam and arch support and my legs have stopped swelling and my feet no longer hurt!
[l7i017f] (score 3, diepte 0) Hokas if you have flat feet, on clouds if you have high arches. Asics novablasts if you don't want to spend the $$ on either
[l7f4xgi] (score 2, diepte 2) aghh really i'm tempted to wear other shoes just to see if i'll be squeakless for a day lol but i like to keep my work clothes & shoes separate so i haven't yet. i noticed some of the other girls wear crocs and those are silent, but technically we're not allowed to wear them so i haven't bought any yet 🤷‍♀️
[l7exp03] (score 2, diepte 0) Probably unpopular choice but I wear [these](https://imgur.com/a/jSkAjDe) just about every day
[l7fixcn] (score 2, diepte 1) [black version of work crocs](https://www.crocs.com/p/crocs-on-the-clock-work-slip-on/205073.html?cid=001&adid=Shopping_Google_NonPromo_unisex_NULL_205073&CAWELAID=330004870001125113&CAGPSPN=pla&CAAGID=&CATCI=&adid=PerformanceMax_Google_us_Work_x_x_x&ef_id=CjwKCAjwvIWzBhAlEiwAHHWgvQBsphE_sZ3ovIxjAjM2Nw_7vXTLt9jQUonb0Lq0f7h7Co4cMXW7XRoCN-EQAvD_BwE:G:s&s_kwcid=AL!4035!3!!!!x!!&gad_source=1&gbraid=0AAAAAD-5W7qvknTnhW7wpHalGM8nkVXlv)
[l7gj70o] (score 2, diepte 0) Kirkland day walkers. Triple black
[l7gwblw] (score 2, diepte 0) Always go for quality shoes. Nurse Mates, Newtons, Adidas Ultra Boost, Merrill, Brooks Ghost are all good quality, long lasting but pricey. You truly get what you pay for and your feet will thank you.
[l7lohj1] (score 2, diepte 1) Finally, took way too long to see ultraboosts. 
That’s all I’ll ever wear.
[l7hm1q3] (score 2, diepte 0) I love my cloves, I use them for both my jobs. They're a little pricey but they last awhile and they're super easy to clean. I use lace up ones for my CNA job and slip ons for my barista job, honestly might get some slip ons for my CNA job though. They're super comfy, my back pain lessened a lot once I started using them, and they come in all sorts of fun colors and designs, and every pair comes with two pens that match the shoes. Idk if they still do this but I also got free compression socks with both pairs.
[l7hrhrh] (score 2, diepte 0) The brand I use is Alegria they make mostly clog-like shoes I think. I personally find them comfy but also you gotta do whatever is best for you, but whatever you do I Strongly Recommend that your shoes are as light as possible. If you wear heavy shoes you are going to become so much more tired so much faster. Good luck!
[l7j5wvc] (score 2, diepte 0) I wear Crocs now but I used to wear ASICS. I got tired of ruining expensive shoes doing showers and my feet are wide and almost completely flat so Crocs are the most comfortable for me.
[l7jg5nt] (score 2, diepte 0) I feel out of place now , I wear vans
[l7f1p6k] (score 1, diepte 0) Sketchers.
[l7f8bqs] (score 1, diepte 0) Really whatever is best for your feet. I have a pair of Nike Pegasus trail runners that I’ve worn every shift for 6mo and have no complaints.  I see a lot of Hokas, some people have water resistant shoes. Couple people wear crocs or like clogs that are waterproof. In the hospital I don’t have many shower assists so I worry less about wet/dry from that. From hiking experience, waterproof/water resistant shoes take longer to dry once they do get wet which is a pain if you have a couple shifts back to back
[l7f8w1j] (score 1, diepte 0) my coworkers who worked 8hr used to wear crocs lol. they were comfortable, easy to clean, and great for giving showers
[l7f9kky] (score 1, diepte 0) For work I use Altras, but have some cheap Skechers I got at Costco as a back up. I work PM so we don’t really do showers but I have crocs in my car in case I need em. I used to work at a feed retail store and wore Ariat’s, really like their cowboy boots im sure you can find something to match what you’re looking for
[l7f9l6g] (score 1, diepte 0) I get between 20 - 25k steps a day as a cna. I personally like nike runners. Whatever brand or type of shoe it is, be prepared to replace them often. I'm buying a new pair every 4-6 months.
[l7fncri] (score 1, diepte 0) I wear new balance and Hoka, also invest in compression socks, they help tremendously and they are just for the elderly.  Your future self will thank you.
[l7fokqw] (score 1, diepte 0) Hoka Bondi SRs. They are water resistant so super easy to wipe with bleach and keep it moving if you get piss or C-Diff poo, etc. on them and won't leave your feet all gross and trenchfoot-y inside if you need to shower a patient. They are the only shoe I've stuck to long-term after dealing with chronic knee injuries (unrelated to work) while being on my feet all day. Kind of pricey but they last a while and are worth it IMO.
[l7gdqbr] (score 1, diepte 0) The real answer is crocs.


Lmao sorry but I had to 🤣 so many of us wear crocs, don't lie.


Probably won't work for school but I needed to rep reality.
[l7ggod6] (score 1, diepte 0) Air Jordans
[l7gmpb7] (score 1, diepte 1) My 4s are most comfy for 12s. My 1s not soooo much lol
[l7h2nc7] (score 1, diepte 2) Yes I have a pair of white and then black trim they called the taxi cab the 12 if I'm correct also have the original band black and red the number two flight twos and then another pair of lights forget which those ones are their newer much much newer
[l7gqgfg] (score 1, diepte 0) Crocs. I have wide feet and I work 12 hr shifts 4 days in a row. It makes them painless for me
[l7gx6am] (score 1, diepte 0) On cloud monsters. 1000%.
[l7h4htr] (score 1, diepte 0) VIONIC!! Designed for womens gait by Female Podiatrists
[l7hb7o7] (score 1, diepte 0) ON! They look better and feel better than my last fav, Clove.
[l7hsia7] (score 1, diepte 0) When I was in school I got the crocs "on the clock" clogs. They're a solid color and completely waterproof and as a bonus they're not super expensive. I knew I would be getting better shoes when I had a better paycheck and school isn't as physically demanding as the job will be so they worked great for me
[l7igr79] (score 1, diepte 0) I like Hoka and Brooks a lot.
[l7ip4fc] (score 1, diepte 0) Alot of people including myself wear Brooks brand. They have a lil at home quiz to see which type of shoe would fit your needs best.
[l7jkz2h] (score 1, diepte 0) Advice given to my CNA class by the instructor: don't dish out for high-end shoes just to get through the CNA program especially because there are strict requirements. After my CNA classes though, I bought a pair of Hokas and they have been doing wonderfully!
[l7jyfqh] (score 1, diepte 0) They’re a bit pricey, but my Birkenstock Tokio Super Grips have been amazing! They’re leather, water resistant, and slip resistant. I work 10 hr shifts at a super busy urgent care & my feet never hurt
[l7k51n8] (score 1, diepte 0) I’ve found that the Nike Air Max series works for me
[l7km4xq] (score 1, diepte 0) I like Brooks!
[l7ko9yp] (score 1, diepte 0) New Balance!!
[l7lowtj] (score 1, diepte 0) Adidas, only, ever. 
I own hokas, cloves, brooks… nothing works for me like ultraboosts. 
- I have Not tried on clouds, that’s my next one to throw in rotation - but you’re going to replace shoes frequently (or should anyway) so try to stay around $100 for a pair that feel good… and remember your feet will swell and spread, so don’t go too narrow.
[l7lq3uh] (score 1, diepte 0) I have the work style crocs (close toed, look like danskos but aren’t) and I love them! they’re cleanable with wipes 👍🏼 invest in compression socks too, I was a nonbeliever when I started as a nurse but BOY HOWDY do they make a massive difference. i’d say try out different shoes though, everyone’s a little bit different in what they need to be on their feet all day. welcome to the life 😛
[l7mf0if] (score 1, diepte 0) Honestly sketchers with the memory foam, dental assistant and never have any pain and I stand from 730-5
[l7huhec] (score 0, diepte 0) CLOVES 👏

=== THREAD 1uhfncl ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-06-27  SCORE: 98  REACTIES: 54
TITEL: thanks, my feet are about to fall off.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ou7k6h7] (score 75, diepte 0) Plot Twist: Everyone in the region “placed first”.
[ou7iq54] (score 21, diepte 0) Just return the scanners. Not that hard. LAZY
[ou7pl43] (score 17, diepte 1 OP) kinda what i was wondering if anyone else received this message
[ou85wih] (score 15, diepte 1) If you pick any specific data point you wanted, every building can be first in something. Just need to look hard enough. Lol
[ou7m8sg] (score 10, diepte 1) Imagine seeing your name + your coworkers in a Reddit thread lmao
[ou82e3a] (score 10, diepte 0) Funny how my manager said the exact same thing in start up,  
Lmao.
[ou7k9a4] (score 9, diepte 1) ![gif](giphy|uXaJ4Jv2htFy7wfQbm)
[ou7s6mg] (score 9, diepte 0) The "couldn't have done it without you" line feels hollow when three days at #1 usually means half the building skipped breaks to get there. Congrats on the metrics, that's worth wrecked feet, aching backs, and a scanner message you'll barely have the energy to read at 5 PM.
[ou7xqva] (score 8, diepte 0) huh, that’s weird, my building is the number one building in all of america for all departments, even though we’re a skeleton crew never making the “ask” and apparently never hiring

so was my first building in a completely different state

is every building the number one building
[ou7wcsc] (score 6, diepte 1) But which one placed first in the region first? Who is the firstest of them all?
[ou83tmd] (score 6, diepte 0) I do as the scanner commands...

https://preview.redd.it/z2s9jiis2x9h1.jpeg?width=720&format=pjpg&auto=webp&s=0189b6b6a4cd8552c964f815f14f20344654c876
[ou8brqg] (score 5, diepte 1) It must be. Why my site makes everyone sign out equipment.  All scanners, tablets and walkie talkies have to be scanned out to you. And not just associates. All PGs, PAs, AMs have to do so.
[oue93im] (score 5, diepte 1) First place TNS facility.

...they're the only TNS facility in the region.
[ou7v0r5] (score 5, diepte 1 OP) hey!!:)
[ou8681v] (score 5, diepte 0) I heard this 4 4 straight years had too VCP then they were like hey their only 1 building in the world that matches our productivity and we couldn't have done it without YOU!!!! ....UNFORTUNATLEY.....we're taking away VCP and earned stocks....and giving you a dollar more an hour....remember only YOU....can help us replace you with machines quicker .....thanks again.

Sincerely,

Gitt Bent
[ou89o3h] (score 5, diepte 0) Actual jumpscare reading this message. Halfway through I was like "this is the exact same message G sent" sure enough, it's the same site I work at lol

Howdy longhorn 😂!
[ou7iwk1] (score 4, diepte 1 OP) this post isn't even about that, but people leave them all around our FC for ICQA to steal and lock up for themselves. 😭
[ou7pjqc] (score 4, diepte 1) Why stop there .. tell him to ask Spencer if he’s still nailing that stripper chick from Vegas and Dhiraj if he ever got ointment for that rash
[ou7utge] (score 4, diepte 0) IB FHD. checkin in.
[ou7tdcb] (score 3, diepte 2) And then IT has to hunt them down when the department they're assigned to asks for more because they are severely short. 

Also, if everyone could please NOT leave your scanners in totes or trailers when you go to break, that would be lovely. Both of those are how so many scanners are lost to other buildings. Virtually transferring them to the buildings they end up in is a PITA, the scanners themselves are expensive AF, and IT does not have an unlimited supply.
[ou7uca3] (score 3, diepte 3) From zebras website the mfs are 2200. But I’m sure Amazon gets a healthy bulk discount. I wish they would have a way to track the serial numbers to the aliases to chew associates asses individually but, I mean…come on it’s Amazon. lol. That whole FC doesn’t have 2 brain cells amongst us all.
[ou7tosu] (score 3, diepte 2) They do. I pick them up from UTR daily just because I can. Lol.
[ou7pyjs] (score 3, diepte 2 OP) ayo??😭
[ou7wlbl] (score 3, diepte 2) That's the part that gets me, it's not even genuine human insincerity anymore, just a template with a name dropped in.
[ou8475w] (score 3, diepte 3) You have to think of they have a lot to do or a lot of other work BS to get done it’s rough plus all the higher ups BS coming down and the t1s shit show stuff getting tossed up and then having to repeat the coaching w the same ppl or same groups it’s all a huge mental drain. Then they have their personal lives
[ou861qa] (score 3, diepte 4) They track our AI usage. It's not chat gpt, but we are supposed to use AI. It's tracked at a regional level.
[ou7vygr] (score 3, diepte 2) Hey. 🙌. I’m curious about how many of the users are from FTW5.
[ou89rg0] (score 3, diepte 3) Howdy!! 🤠
[ou8bmyv] (score 3, diepte 4) That’s 3. I’ve seen a few others so I think it’s 5 so far. lol.
[ou8hyt9] (score 3, diepte 0) I know ftw5 when i see it👀. IB, fhd stow
[ou8i6yi] (score 3, diepte 1 OP) whats up!! bhd pick :3
[ou985g2] (score 3, diepte 3 OP) i did, rest his soul. he used to talk to me and my husband frequently when we used to work nights.
[ou7pf57] (score 2, diepte 1 OP) Dhiraj and Sam aren't here anymore. Spencer on nights. Grason is BHD Micheal is FHD. also hello!
[ouav55g] (score 2, diepte 2) Spencer here.. Sam is still on BHN at Trans Out. And I am BHN Ship Dock.
[oub29h0] (score 2, diepte 2) Please if I wanna hear about people wilding out I gotta look for the dock employees.
[oudd8n0] (score 2, diepte 3 OP) this is why i don't work dock.
[oua9co1] (score 2, diepte 1) Bigger plot twist: "Record numbers"
[ou86r0f] (score 2, diepte 5) Oh that ms right I think it’s a different system  that’s so dumb. So I guess it’s forced AI usage or what.
[ou8al95] (score 2, diepte 4) I get the mental drain is real, but that doesn't make the pre-fab praise land any better when you're limping to your car.
[ou8e4aj] (score 2, diepte 3) Just transferred out of there a few weeks ago!
[ou8eaef] (score 2, diepte 4) I’m sorry. Lmao. Jk. IB or OB?
[ou9b8dq] (score 2, diepte 5) I was in outbound. Not bad just needed day shift. Couldn’t get it there.
[ou8d4kq] (score 2, diepte 1 OP) 😂 hello! and nah, but i love them all, i have pictures of them even. they're too expensive to waste on our site.
[ou97ibm] (score 2, diepte 2) Did you hear about domingo’s passing?
[ou9nc4q] (score 2, diepte 0) Im still leaving mine in the break room.
[ou7i69d] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[ou7rvzw] (score 1, diepte 2) It is.
[ou7jy18] (score 1, diepte 0) Ah FTW5, is Dhiraj still back half pick manager? Sam still PA? Spencer still back half pack PA?
[ou7um78] (score 1, diepte 1) Anything any manager says is honestly hollow. You know they use chatGTP for shit and the shoutouts are cringe
[ou9u21p] (score 1, diepte 5) Sorry I misread it I thought you said you transferred out here not out of here. Oops. Where’d you go?
[ouc49zj] (score 1, diepte 0) Curious anyone know how to text scanner to scanner, an not just a group chat text from the oops ?😂
[oucd8qz] (score 1, diepte 0) Plot twist:  #1 in the region with the most Errors
[oucov2l] (score 1, diepte 0) couldn’t have done it without YOU!!!

![gif](giphy|heMcoGuY0lH44|downsized)
[oumpk4s] (score 1, diepte 0) Well at least they seen you guys a email. 
At my AFC they don't even have a local phone number standing at stand up it's like people have hard accents you can't understand what they're saying yet they have seven TV screens behind them just post it up there and I'll read it on my break. 

Like half the time these messages are irrelevant can't you guys figure out how to send a message to us on the A to z app or text us.
[ovac2j8] (score 1, diepte 0) My building doesn’t use these devices AT ALL but There’s 5 of these scanners on my desk that I find in go carts coming from FCs.

=== THREAD qkkbin ===
SUBREDDIT: r/AmazonFC
DATUM: 2021-11-01  SCORE: 35  REACTIES: 54
TITEL: These zappos shoes SUCK!!(and ugly)
POST (source_id=post):
These shoes are so effing uncomfortable not even joking, gonna leave early because my feet are in pain🤬, never again.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hixephq] (score 16, diepte 0) I got a pair of the Reebok ones, they were cinder blocks the first two weeks but honestly once they broke in they’re not too bad
[hix40vf] (score 15, diepte 0) Literally cracking up at people downvoting my comments about…shoes. 😆😆 I’m sorry that some of you don’t know what quality footwear is. You don’t have to wear what I wear, but I definitely encourage everyone to think twice about what you’re doing to your feet and consider buying ACTUAL proper shoes, (and not the junk Amazon is trying to offload under the pretense that they actually care about you…they’re just doing it so they can more easily deny injury claims). I didn’t when I was younger, and I now have damage to my knees because of it. What you put on your feet affects your whole body, especially your knees and your back.
[hixhh22] (score 10, diepte 0) Everyone hates zappos, it's free shoes so too good to be true rings true here as well.
[hiyj2uo] (score 7, diepte 2) I don't know if that makes sense.  Zappos is just a store.  It's not like the shoe options we get are Zappos/Amazon brand.

Presumably other people just outright buy the same thing since it's literally just a dollar amount discount.  Maybe you've just had bad luck with what you ended up choosing?
[hiz7tlg] (score 7, diepte 0) i sold mine on mercari for $50 lmao
[hiy5i6k] (score 6, diepte 2) My husband and I both wear Hokas, the Bondi model specifically. Not cheap, but well worth the money. I’ve also heard good things about Merrell and Brooks shoes from others, though I have no personal experience with either. For after work, we wear OOFOS recovery sandals. Also pricey but so worth it (I’d never spent $75 on a pair of flip flops before, but I swear they are life changing).
[hiybxjp] (score 5, diepte 1) I understand quality footwear. I also have seen some broken or destroyed toes of Amazon associates. I do hope you never get one of those go carts fall on your toes, because with those Hokas, you’ll have fun with the pain.

With this said, those safety shoes from Amazon are the same ones you can buy from other places (if they are same brand and type). They are just marked up.

I also think shoe makers need to invent better safety shoes because I have yet to find one that are comfortable for walking long hours but still have the toes protection.

Also, a lot of Amazon sites are now requiring safety shoes (because of OSHA crackdown so don’t blame them) and when it’s implemented you will either have to leave Amazon or wear those safety shoes.
[hiwymwh] (score 4, diepte 1 OP) i got the new balance as well, we’re ok when i first tried on my actual size too. but holy f**k the more i wear them the more they hurt. bout to boil these shoes see if they soften up.
[hiwx1t7] (score 4, diepte 0) I bought Timberlands off there and they were decent but I agree with you on the ugly part. At least they are comfortable.
[hiyp5vf] (score 4, diepte 2) Get that cushion tape and put it on the shoe, not your skin. Life changing
[hix9rie] (score 4, diepte 0) I like mine 🤷🏻‍♀️
[hiwyrr3] (score 3, diepte 3) The types of safety shoes they’re promoting are really just composite toe. Nothing much else at all special about them. I had no more cushion in mine than my previous ASICS or Filas that I had before I got serious about my footwear and switched to Hokas. And they’re definitely not built with Amazon warehouses in mind, lmao. In fact, what they’re offering to us are some pretty low grade safety shoes. There are good ones out there, but I assure you they can’t be found on the Zappos Amazon approved list. The whole thing is a joke. My husband used to wear high quality safety shoes for his previous occupation (which involved much less standing on concrete than Amazon), as did my dad. Trust me, I know the difference. As far as Hokas…they come recommended by every podiatrist I’ve known.
[hixpxte] (score 3, diepte 3) They aren’t built with Amazon warehouses in mind, they’re just safety shoes. The point of a safety shoe is to protect your toes from anything falling on them. These shoes are just the cheapest ones that they have on Zappos. Safety shoes are definitely not built for walking, unless you spend hundreds of dollars on a pair. Even then, it is strongly recommended to buy a quality insole.
[hiykbrz] (score 3, diepte 5) well you only gave them one day of wearing, which isn’t enough time to break them in so you didn’t really give them a full chance. 

no doubt Hokas are more comfortable, i run in a pair of clifton 7s. they’re also not made with a composite toe and aren’t as durable especially in a warehouse environment. 

when i was with amazon i got a pair of danners and keens which were both over the $110 limit so they’re probably nicer than the cheaper ones, but once they got broken in they were plenty comfy for me. 

that said, depending on your job in the warehouse, chances are safety shoes are unnecessary
[hixthjq] (score 3, diepte 1) it's free but they fall apart after the warrantee is over.
[hiz5ulo] (score 3, diepte 1) Mine are good. It's a hit or miss.
[hiww84v] (score 2, diepte 0) I bought them a size too big and wear double socks. The black new balances . It isn’t clouds but way better than the new Nikes I had bought. We are working on some hard concrete so the safety shoes might be better than some ultra boost
[hixyucb] (score 2, diepte 1) This. 

I was wearing my Ultraboosts to work and came home with my feet hurting after only working 6 hours on flex. 

Boost is comfortable. But it's not designed for work or long term walking / standing. Even sneaker channels recommend against wearing them for long periods of walking or standing since the sole flattens out
[hiwyn6e] (score 2, diepte 1) What model name or style do you recommend? Thanks.
[hixurzi] (score 2, diepte 3) i get what you’re saying but most safety boots require a break in period. of course they’re gonna hurt the first day. you’re not supposed to wear them for a full shift right away
[hiwyynj] (score 2, diepte 1) I got the timberlands too and they’re like night and day how much better they are compared to the last pair of shoes I got off of Zappos. My only complaint is that no matter how nice or thick socks I wear, it always wears the skin away on the back of my right heal right under my Achilles’ tendon. It leaves a nasty blister. Other than that, they’re comfortable.
[hixl4tg] (score 2, diepte 2) I got the timbs shoes, even tho comfortable. They didn’t last more than 2 months,Full of holes like wtf?
[hiyjueo] (score 2, diepte 2) Also, if I were required to wear safety shoes, I would NOT wear any of the selections they’re offering, because they suck. I’d pay out of pocket and get *quality* shoes. Yes, you can buy the shoes on the list elsewhere, I never said you couldn’t, but what they have to choose from are the low end of the scale. Because that’s how much they actually care about our safety…the bare minimum, lol. There is an enormous difference between the Keens my husband ordered through this program and the Keens he had years ago with a different employer. Those were quality shoes, with a hefty price tag. You get what you pay for.
[hixvr0g] (score 2, diepte 0) You can get the most comfortable shoes ever, but if you don't have a good insole - they won't last even a year.  I bought the Z-Liner insoles & have made the difference like night & day, being able to work a full week without my feet hurting like hell.  I got the Skecher work shoes (a half size bigger) and I wear them @ work all the time.
[hixxexj] (score 2, diepte 0) I found a store that had the shoes I was looking at on Zappos and tried them on, the first few pairs didn't fit my feet well, but the timberland work boots did so I ordered them. I also wore them a few times doing stuff outside work to break them in before I used them at work. The second year I just got insoles, but with those I went to a shoe store and made sure that the ones I got worked with my posture and how my feet are shaped/where I have pressure points.
[hixzyky] (score 2, diepte 0) I dropped a heavy TV mount when I was placing it on the belt in singles and it fell vertically on top of my foot. The shoes didn't protect my feet because it only protects the toe area.
[hiy2j08] (score 2, diepte 0) I got the "sketchers tacticool" boots. As stupid as they sound, they work great for me. Good ankle support, slippery floor areas are completely unnoticeable, the toes can be used as a goddamn hammer, I can't count how many times they've been run over by heavy carts with no damage to me and minor scratches to the boots.

They are heavy though. Your legs will be a lttle more sore, but just muscle soreness, nothing bad in the long term.
[hiy8hio] (score 2, diepte 0) Yeah they suck. I ended up just getting a pair of boots to wear in the winter lol. Been rotating between asics, vapormax and ultraboosts.
[hiygl2q] (score 2, diepte 0) Everyone needs to invest in some good insoles’ worth it my feet do not hurt anymore get some custom ones for your feet even cheap ones help a whole ton
[hiyzprq] (score 2, diepte 0) Merrels.
[hixs6yw] (score 1, diepte 4) Yes, exactly. 👍🏻
[hiwwelq] (score 1, diepte 0) I wore mine literally once. Never again. Went back to my Hokas. I may not win any fashion contests with the Hokas, but at least my feet don’t hurt.
[hiwze16] (score 1, diepte 2) For Hokas? The Bondi model (I believe Bondi 7 is the newest model). For safety shoes on our approved list? NONE of them. They’re all crap. I got the Timberlands and my husband got the Keens. We both wore them once, then promptly put our Hokas back on for our next shift.
[hixvjuv] (score 1, diepte 4) Sorry, but the pain that came from these was beyond anything that could be broken in. If you are familiar at all with Hokas, then you should know where I’m coming from. The amount of cushion is nowhere near comparison and the arch support was not as good. My knees and back were thrown all out of whack in those cheap excuses for shoes. I went home with pain in areas where there should be no pain if my feet were being correctly supported.
[hww2gzx] (score 1, diepte 2) I got timberland pro good boots but I got a crazy blister too🤣
[hiy4gu3] (score 1, diepte 1) What do you recommend
[hiyr635] (score 1, diepte 1) Not to mention the tax write off they get
[hixbxzw] (score 1, diepte 0) Don’t you buy it yourself
[hiz7qsd] (score 1, diepte 1) Same mine are good now first days with any shoes hurts because they have to be broken into
[hiyozv8] (score 1, diepte 0) I got the womens timberland pros, honestly, they are pretty comfortable and since it didn't max out my allowance, I got the timbs inserts which I haven't used because the shoes are comfortable on their own. And they are cute. 

The reeboks are ugly and uncomfortable as fuck.
[hiyqdp1] (score 1, diepte 0) Got some Irish setters, durable and tough. Available in wide to fit my far feet. No complaints from me
[hiyzhm0] (score 1, diepte 0) I learned it’s because the shoes are smaller than expected, primarily due to them being steel toes (at least the ones I ordered).
[hizj8t9] (score 1, diepte 0) I got the Timberland work shoe. By the end of my shift a blister had formed and I was bleeding. I called out the next two days.
[hizupv0] (score 1, diepte 0) Nothing beats the $20 Walmart ones I got years ago, still going strong.
[hj0cj13] (score 1, diepte 0) I got some new balance ones they sucked day one but now that they’re broken in it’s not bad
[hj1gbnb] (score 1, diepte 0) The Zappos shoes ugly? Well yea, but uncomfortable?? Also yes
[hiwwuv5] (score 0, diepte 1) Safety shoes ain’t gonna do anything to help you with the concrete. I won’t wear anything but Hokas.
[hiyn6zm] (score 0, diepte 6) One day is more than enough when you have instant back and knee pain. I have pre-existing conditions and I’m pretty sure I know my body better than anyone commenting here, lol. I’m not talking about just foot pain. My husband also ordered Keens above the limit, paid extra, and couldn’t stand them. And he used to have to wear safety shoes all the time, so he’s plenty used to them. What is offered on the list are low end. Don’t be surprised when they cause problems later that will send you to a podiatrist is all I’m saying. Will they save your toes if you work in a higher risk area and drop something on your foot? Possibly. Will they cause foot, knee, and/or back problems later because they’re not great shoes for standing and walking on concrete for long hours? There’s a good chance, especially if you do this kind of work for a number of years. 

As far as durability of Hokas, that’s going to depend on what area you work in and what you’re comparing them to. My last pair I wore for a year and a half. I only needed a new pair because I had worked a hole in the toe, which I do with all of my shoes, none of which have ever lasted more than a year. They work for me, the others do not, and the shoes they’re offering are of subpar quality in my opinion. 🤷‍♀️
[hixtdsd] (score 0, diepte 0) I use that stupid $100 Amazon gives on Zappos to new workers, got a crappy $70 shoes, it fell apart after 2 months, amazon and zappos don't do replacements on those discount shoes, then I search around and I bought Kurufootware shoes for Plantar Fasciitis, cost $185 it was worth the money because it causes me no pain at all walking for 8 hours at work.
[hiwxb92] (score -1, diepte 2) How doesn’t safety shoes help with concrete? Have you ever played a sport? Some shoes are meant for things while others aren’t. If your shoes work for you, nice but to say safety shoes built with Amazon warehouses in mind doesn’t do anything is dumb
[hixxpuz] (score -1, diepte 0) People giving their own money back to Amazon are suckers lol. Won’t catch me giving them one penny.
[hiz6kvg] (score -1, diepte 0) I bought Red Wings because there weren't any in my size on Zappos. I paid over $200 and you're crying about free shoes that you could throw some inserts in.
[hiyifrt] (score -3, diepte 2) I don’t even work in an area where I am doing anything to be hurting myself like that. I work in an AR sortable building, in AFE pack and am also in problem solve.

=== THREAD 1tz1fog ===
SUBREDDIT: r/Construction
DATUM: 2026-06-07  SCORE: 326  REACTIES: 54
TITEL: Polishing the Gateway Arch 630 feet above the ground, Saint Louis, MO 1965.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oq7j6li] (score 285, diepte 0) That was my biggest complaint while commercial roofing "I am the overhead danger!" It cracks me up these guys have hardhats and no fall protection.
[oq7hquo] (score 100, diepte 0) I can just imagining that conversation if they had a safety guy back then: “Whaddya mean I gotta wear a hard hat? What’s gonna fall on me, the sky? Git outta here with that Chicken Little Shit!”
[oq7oa2f] (score 72, diepte 1) I like to think that they probs only put the hard hats on for the pic
[oq7qr97] (score 61, diepte 0) Who tf they polishing it for? The birds? Nobody seeing that shit.
[oq7ph2w] (score 47, diepte 1) It's more for the climb up to get there. Those maintainance hatches have some pretty low clearances.
[oq829fq] (score 35, diepte 0) According to Wikipedia, insurance underwriters estimated that thirteen people would die on the project, but no one died during construction.

It also says that they only allowed one photographer on site, Art Witman from the St. Louis Post-Dispatch. He worked on the project for four years, documenting the entire process.
[oq968ym] (score 28, diepte 2) Legitimately: no. 

The OSHAct was passed in 1970.
[oq9oota] (score 25, diepte 2) I hit my head MORE with a hard hat on
[oq7riwv] (score 25, diepte 1) if you look on the right side of the image there's some scaffolding i assume they took the picture from scaffolding
[oq8tj3k] (score 19, diepte 1) Safety guy in 1965? Did those exist honest question. I highly doubt it.
[oq7pwg1] (score 18, diepte 0) Where are they taking the picture from?
[oq8xcux] (score 15, diepte 1) Back when gravity was undefeated
[oqaqcoo] (score 15, diepte 1) It’s a fairly noticeable landmark from the sky (ie airplanes) but polishing it also protects against corrosion… which is important for a building you’d like to keep around for a long time.
[oq9tzwe] (score 14, diepte 3) Is this supposed to be a reason to not wear one?
[oq7s6yv] (score 11, diepte 1) OSHA wouldnt exist for another 6 years (assuming the date in the title is correct)
[oq9421j] (score 9, diepte 1) I've had someone say that to me on site just 5 years ago.
[oq9vtwg] (score 9, diepte 4) Yes and no, more of a gripe.
[oq9u562] (score 8, diepte 2) It’s going to be important on the way up and down. So where is it going to go while you’re at the top?
[oq9enlp] (score 7, diepte 2) I said that to the safety guy last year, end of the project and just doing deficiencies like sanding down a little spot that the tapers missed. Office dudes were walking past me in casual business clothing no hard hat, but I had to wear mine, in an already finished building in use. I asked what the dangers were, the safety guy couldn’t make anything up so just divulged into repeating “doesn’t matter, rules are rules”. Made me realize why that safety dude had so many near misses on that job and no other safety person even had one. Almost like they weren’t accidents, later confirmed by a few people.
[oqb4zw4] (score 7, diepte 3) Scaffolding is a new word for you?  I assume you're not in construction.  No judgment its just a very ubiquitous word in the industry.
[oqaze6w] (score 6, diepte 5) I fucked my neck for a month because I went through a low clearance door that was exactly my height. You just forget you have a hard hat that adds 2-4 inches of height that’s pretty well secured to your head. Without hat, I would have been fine.
[oq7or21] (score 5, diepte 0) Hard hats. Safety first, am I right?
[oq7p5oh] (score 5, diepte 0) I could swear I saw it’s gleam from a plane flying from Nashville to Las Vegas… very far North of us as we flew over the Mississippi
[oq9jejr] (score 5, diepte 1) It’s definitely visible from the air
[oqbjdye] (score 5, diepte 5) Ahh gotcha.  Thats cool.  Scaffolding is pretty facinating imo.  Check out [Bamboo scaffolding ](https://en.wikipedia.org/wiki/Bamboo_scaffolding) that is still in use today in Asia.
[oq7q3i0] (score 5, diepte 0) Nope
[oq7rd64] (score 5, diepte 0) I guess osha didn’t exist then
[oqcasbd] (score 4, diepte 1) People always seem to forget that hardhats are not just for overhead items falling on you. They also protect you when bumping your head on shit
[oq9nd55] (score 4, diepte 1) Never know what may hit you in the head while being at the highest point for miles around. 

I'm more concerned at the perceived lack of a safety line.
[oq7s9if] (score 4, diepte 2) Maybe this photos is what got the wheels in motion
[oq8xrvv] (score 3, diepte 1) Yeah what’s above them that’s gonna make those hard hats relevant??
[oq8rcnd] (score 3, diepte 0) That job’s gotta be like mowing the lawn around a minimum security federal prison. By the time you’re finished it’s time to start again.
[oq97jm8] (score 3, diepte 0) Omg one gust and its over
[oqajx8t] (score 3, diepte 0) "Don't stand over there I just polished it." 

"Wher....oooop!"
[oqb0ywz] (score 2, diepte 3) A lot of construction company policy is hard hat and steel toes no matter what. It’s just simpler to enforce when everyone does it. The safety guy should be doing more complicated analysis than going around making individual rulings on overhead hazards.
[oqa1gts] (score 2, diepte 2) Thats why I said that..lol it was more a joke then seriousness
[oq7up43] (score 2, diepte 2) I just learned a new word: scaffolding.

Also, this picture made my hands sweat.😭  
(I don’t like heights.)
[oq8825x] (score 2, diepte 3) Hate watch some "base jumping".
[oq93en5] (score 2, diepte 2) The national form. Some states had their own
[oq8tmrq] (score 2, diepte 0) I'm laying flat on the floor and still getting vertigo from looking at this photo 😵‍💫
[oqckeai] (score 2, diepte 0) I was just here lol. St louis is such a shithole
[oq7kjr4] (score 1, diepte 0) [https://youtu.be/8QxIIz1yEsA](https://youtu.be/8QxIIz1yEsA)
[oqcj7mz] (score 1, diepte 2) The photographer sure didn't want to go stand on the slippery sloped surface.
[oqck7me] (score 1, diepte 3) you ever try and set a tripod up on a slope? madness
[oq9zcy7] (score 1, diepte 0) SMWIA L.36, in JATC we watched a documentary on how it was made, good stuff.
[oqao9d0] (score 1, diepte 0) OSHIT no...
[oqbet38] (score 1, diepte 0) This shit makes my feet tickle
[oqcjkr9] (score 1, diepte 0) Yeah that's easy here where the slope is relatively mild. I want to know how they did the rest.
[oqcxl6a] (score 1, diepte 0) Nope.
[oqdmb5x] (score 1, diepte 0) I just want to know how they got down
[oqf0un3] (score 1, diepte 1) Pretty quickly.... wheeee
[oqfk8if] (score 1, diepte 0) Very helpful
[oql2uwu] (score 1, diepte 0) Great Work
[oq8sn50] (score 0, diepte 1) Helicopter lol
[oqb6fzm] (score -1, diepte 4) Correct. I have zero experience in the field but I’m learning.

