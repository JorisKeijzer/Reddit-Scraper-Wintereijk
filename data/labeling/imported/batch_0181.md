# Label-batch batch_0181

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
Schrijf het resultaat naar `batch_0181.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1uv15gf, zr0yfg, n38e79).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1uv15gf ===
SUBREDDIT: r/rheumatoid
DATUM: 2026-07-13  SCORE: 24  REACTIES: 17
TITEL: What I learned after months of researching compression gloves for arthritis (and what most brands won’t tell you)
POST (source_id=post):
Hey everyone — I’ve spent a lot of time researching compression gloves for hand arthritis and wanted to share what I learned since I see this question come up a lot here.

**What compression gloves actually do:**  
They apply gentle, consistent pressure to your hands and joints which can help reduce swelling and stiffness — especially in the morning when symptoms are often worst. They won’t cure anything, but for daily management during tasks like typing, cooking, or crocheting, many people find real relief.

**Fingerless vs full finger — which is better?**  
This depends on what you need them for. Fingerless designs give you full dexterity for daily tasks (typing, cooking, phone use) while still providing wrist and palm compression. Full finger gloves offer more coverage but limit what you can do while wearing them. Most people with mild-moderate symptoms prefer fingerless for everyday use.

**What to actually look for when buying:**

	**•**	Material: Look for spandex/nylon blend (around 20% spandex, 80% nylon is ideal) — breathable, stretchy, holds compression without feeling restrictive  
	**•**	Fit: Should feel snug but not cut off circulation. If your fingertips go numb, it’s too tight  
	**•**	Seams: Flat seams matter — raised seams cause irritation during long wear  
	**•**	Washing: Machine washable is important since you’ll wear these daily

**What most brands won’t tell you:**

	**•**	Sizing varies wildly between brands — always measure your hand circumference before buying, not just S/M/L  
	**•**	“Copper infused” claims are largely marketing — the compression itself is what helps, not copper content  
	**•**	Price doesn’t always equal quality — some $25-30 options perform identically to $60+ medical brands

**When they actually help most:**  
Morning stiffness, typing for long periods, cooking/kitchen tasks, crocheting or knitting, gardening. Less helpful for severe flare-ups — rest is better then.

Hope this helps someone. Happy to answer questions from what I’ve researched.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ox7oqq1] (score 3, diepte 0) Did you find they actually helped?  What brand would you recommend?
[ox7yc0k] (score 3, diepte 1) I recommend [these gloves.](https://www.veturotherapy.com/shop-infrared-therapy/infrared-seamless-pain-relief-open-finger-gloves-3d-knit/) They’re knit fully— like a sock would be. So no seams at all. They’re durable and last a very long time. Any of the cheap ones from Amazon I’ve had wear out pretty quickly. I have a pair from this brand that’s 3 years old and still works well for me.
[ox82g19] (score 2, diepte 3) IMAK’s gloves are cut and sew. They’re far cheaper to produce that way, but there are downsides to that construction. Happy they work for you though, especially if you have the tendency to lose your gloves. 

These are fully-fashioned knit. They are high quality and well made. I worked in fashion product development, so I feel especially passionate about good quality products.
[ox7ov4h] (score 2, diepte 0) IMAK compression gloves are great. Amazon carries them
[ox7zcck] (score 2, diepte 0) I bought a pair from Amazon that are a perfect fit. I love them and hate them. 

Do they help? Absolutely.

Why i hate them? Sensory issues from adhd and fibromyalgia mean having them on has my brain constantly feeling them and eventually I have to take em off before I get overwhelmed. I can do some gaming with them on but nothing high paced or requiring fast action because they do hinder the dexterity enough that i cant play those types of games well. Crocheting and cross stitch are a hard no with them on for the same reason. Having to take them off every time I use the washroom or make/eat food with them on because the idea of something getting on them makes me beyond unsettled. 

But legit even with the cons, the singular pro of them making my hands hurt less is absolutely-tootly worth the annoyances of them. I never even noticed the constant throbbing aches in my hands until I got these gloves and that went away when I put them on. And taking them off after wearing them for a good while feels like heaven. 

Overall would recommend getting a pair that fit perfectly and offer just the right amount of compression. I extra love them after having my hands reconstructed. Helps my tendons around the MCPs a lot. Like it keeps things in place a bit so my hands arent doing 100% of the work all the time.
[ox7zr3j] (score 1, diepte 2) Wow those are pricey. I have had IMAKs for years. When I replace them is because I lost one not because they wear out and are half price of these
[oxeb0p5] (score 1, diepte 2) Should have known this was an ad haha
[ox7vvzm] (score 1, diepte 0) Tractor supply online and any department store could have those so you can feel the best size. 

The ones from tractor supply were perfect because they last longer.  The sports ones cost me $30 and did not last. 

I bought some from Amazon that only lasted 3-6 months. I use them for driving, cutting anything, gardening, painting, etc.
[ox87pzw] (score 1, diepte 1 OP) This is such an honest and detailed review. thank you for sharing this.

The sensory sensitivity point is really important and something most brands don’t address at all. The fabric weight and texture matters so much for people with ADHD/fibromyalgia overlap.

Out of curiosity what brand did you buy? And do you know the fabric composition? I ask because I actually make my own compression gloves (Warfaa, on Amazon) and I’m always learning from real experiences like yours to make them better.
[oxapmml] (score 1, diepte 2) I wish I could tell you the brand and material composition but I bought these like 8 years ago or something and dont have that info anymore.

I will say while I dont mind the fabric overall, having compression gloves made out of wick away fabric, or something really light and super breathable, would be great. The fabric used in these fingerless ones have a hem at the finger holes and due to the nature of the glove, the hem sometimes curls outwards causing more sensory issues. So a hemless fingerless glove would be better. Something that lays flat to the skin but won't compromise the efficacy of the compression
[oxeczq4] (score 1, diepte 3 OP) That’s really useful to know. breathable fabric and no curling hems would make such a difference for sensory issues. Hopefully brands start actually listening to feedback like this.
[ox9v6j6] (score 1, diepte 0) Thanks for the research and info. I'm glad they help so many people, but I've never liked compression gloves. I've tried many different ones, but I just hate them. Someone I know who also has RA recommended self adherent wrap tape, and I've been using that for a decade now. It only sticks to itself, so you can choose how tightly to wrap it and what areas need the most support. 

I work in the trades where hand dexterity is important. The tape has a grippy texture that helps me hold tools. I highly recommend it to anyone who doesn't like compression gloves.
[oxapaul] (score 1, diepte 1) Yes, I order lots of colors on Amazon! The tape works really well ...the compression gloves are slippery, but ok for computer work, etc
[oxacax1] (score 1, diepte 0) I use [Dr. Arthritis Fingerless Gloves](https://www.amazon.com/Doctor-Developed-Compression-Arthritis-Gloves/dp/B06XWWN4D3?ref_=ast_bl_cpl_dp&th=1&psc=1) and I love them.
[oxaossk] (score 1, diepte 0) My hand OT recommended the fingerless compression gloves from Isotoner..they sell them on Amazon, inexpensive. It seems odd at first, but the seams are on the outside. They do help. Luckily, since remission I don't need them much. Personally I wouldn't cook with them- I have a gas stove and the fabric is a rayon blend.
[ox86u7y] (score 0, diepte 1 OP) Yes they really helped me — especially with morning stiffness.  
I’ll be honest, I actually make my own brand called [Warfaa](https://a.co/d/074hDChl) fingerless compression gloves, breathable and comfortable enough for all-day wear. You can find them on Amazon.

=== THREAD zr0yfg ===
SUBREDDIT: r/weddingplanning
DATUM: 2022-12-20  SCORE: 58  REACTIES: 17
TITEL: BUDGET BREAKDOWN ~$89K Downtown Toronto, 108 Guests
POST (source_id=post):
**The details:**: We had our wedding Sunday October 9 at an all-inclusive venue in Downtown Toronto called Second Floor Events. Monday was Canadian Thanksgiving holiday so majority of our guests had the day off the following day. We only had 2 drop out the week of our wedding, luckily I was able to find last minute sub in. Everything went as planned and we had no stress. Both my husband and I are Chinese-Canadian. We went with the theme "Chinoiserie" to really encapsulate our eastern-western upbringing and values. I tried to incorporate it into a lot of my decor details and even menu choice. I did quite a lot of DIY, but hired trusted vendors for the rest. I am fortunate to have a few friends who cater to weddings, so I've saved money here and there. I've put in the services that I used for any GTA Toronto Brides out there just as an FYI. We initially had a $65K budget in our mind. But once our parents (especially my mom) started making demands for the sake of culture and tradition, both my husband and I went with it and our budget kind of went out the window. We are fortunate to have our families financial support if needed. Both sets of parents were extremely generous with their gift. 

Here are some photos of our day: [HERE](https://imgur.com/gallery/y6WnXo3)

**TOTAL COST: ~ $90,258.19** 
*Added a few more forgotten but wedding related expenses after I hit post. Edits below*

Guest Total: 108 (34 Out of Town Guests). We had originally planned for 120, but the final guest count worked out perfectly.
Vendor: 5

**TOTAL Apparel: ~$10,885.08**

* Willowby by Watters Wedding Dress (Sash & Bustle)- $3,439 (Removal 3rd Tier to become a shorter dress, so I could dance the night away. So I essentially wore my wedding dress all day and night)

* Dress Press & Steaming (Sash & Bustle) - $220

* Jimmy Choo Shoes (Saks) - ~$220 (Sale on Sale!)

* Bridal Headband (Olivia the Wolf - online) - ~$330

* Bridal Cape (East Meets Dress - online) - $372

* Alterations (Hoax Couture) - $550 (No Tax/Cash Discount) 

* 4 Bridesmaid Dress (Azazie - online) - $698.28

* Bridal PJ, Bridal Robe, Bridemaids Robe (Le Rose - online) - $306.40

* 5 pairs Fuzzy Slipper (Amazon - online) - $140

* 5 Purse (Shein - online) - $150 (I wanted something cheap so my bridesmaid had something to carry their phone and touch up in. I personalized it with a removable vinyl so they can take it off after and reuse it or give it away)

* Chinese Qwa + Men's Jacket (ImAllure - online) - ~$371.80

* 4 Bridesmaid Cheongsam (ImAllure - online) - ~$500

* 5 Custom Suits (Sootz) - ~$3000 (Rough Estimate because my husband didn't keep track. Free suit for Groom with purchase. 2 were well made, 3 were way off and needed multiple adjustments.)

* Bridal Dress/Cape Cleaning and Preservation (Loveyourdress.ca): $587.60 (Include free pick-up and drop off)

**Total Ceremony & Reception: $32,128.53**

Our main goal is to have our wedding at a central location where it was easy to uber, transit, or even walk to. We had our Chinese tea ceremony, wedding ceremony, and reception all at the Second Floor Events, right in the heart of the Entertainment district. The food and drinks were phenomenal. The venue is all inclusive and provide round table, chair, cutlery etc. But we had to rent some larger round tables and chairs that fit our aesthetics. It also included an in-house coordinator that worked along side our planner. Everything ran very smoothly.

* Open Premium Bar ($64 pp) - $6912 (I'm really happy with this upgrade. There were so many cocktail options available)

* Non-Alcoholic for Vendors ($8.50 pp) - $42.50

* Food - $9121 (Passed Canapes, 4 per Guests - Mexican Street Corn, Kung Pao Cauliflower, Salmon Tartare, Surf+Turf Skewer, Pork Belly Bao. Appetizer was Duck Waldorf Salad, Main was choice of Jerk Seitan, Miso Glazed Cod, or Beef Short Rib. Dessert was Arroz con Coco or Sorbet. The food was absolutely delicious and we got a lot of compliments)

* Room Rental - $3500

* Sound System - $95

* String Light (Add-on) - $650

* Staffing - $5700 (Venue Manager, Coat Check, Bartender, Busser/Bar Back, Food Server from 2:30pm - 3 am)

* Service Charge - $2411.33 

**TOTAL Outside Furniture Rentals  - $5,932.18**

* Rental (Chairman Mills) - $5712.20 (This included White Charge Plates, 10" and 8" Plates, Tumblers, Napkins, Linen, Crossback chairs, Runners, Harvest Table and Round Table) 

* Rental (Glam Affairs) - $219.98 (Unfortunately, Glam Affairs has a poor reputation but they provide the most variety. The CSR doesn't know how to use the "copy button" when replying to planner/myself after many reminders. They gave me the wrong chairs day of my wedding. Luckily it was still on theme so I didn't make it an issue and they provided me a refund after many reminders) 

**TOTAL Snacks, Late Night, Cake & Dessert: ~$1,706**

* McDonald's Late Night - ~$700 (From UberEats, we ordered mostly Fries, Hamburger, Junior Chicken. It was Monopoly Time, so we got a few free drinks and food back lol)

* Venue Landmark Fee - $108 (15% Charge on our Total)

* Asian Snacks - ~$60 (PAT in Koreatown, snacks from my childhood, it was total crowd pleaser!) 

* 3-Tier Cake - $838 (Milk Tea Flavored by Daango Cake Lab. Opened by MasterChef Contestant and All-Star Winner, Christopher Siu. His bakery has really grown. I remember when I ordered a birthday cake from him when he was selling it out of his home in Richmond Hill. I really love his desserts. This included delivery) 

**TOTAL Entertainment, Music & Specialty: $5525**

* Photobooth (MirMir) - $2265 (We hired for 4hr service from 8pm-12am. Unfortunately our venue didn't have an elevator and we paid an extra $250 for load in/load out. It was still worth it. This photobooth service is known for their beauty filter, so everyone look SO GOOD. We wanted photos our guest would be happy to frame)

* Live Artist (OCAD Grad Student) - $850 (I wanted a Live Artist, but the going rate was well over $1500. I was considering Stephanie Anne, but she was unavailable and I didn't love her style. I looked at Ontario College of Art and Design Instagram and see who was tagged as their painter and drawing student. I ended up connecting with a graduate and we agreed on $750 for 5 hours of her time + 1 hr Break. We developed a really good friendship and I think she ended up working straight through non-stop until 12:30 am. She was able to complete about 40 guest + 3 additional portraits of my husband and I. Guests definitely love this and she was overwhelmed by request. My husband didn't realize I already tipped her, so I think between both of us we gave her an extra $100. I've been telling her she should make this her bread and butter. She did amazing.

* DJ (DJ ZASZ) - $550 (Him and his girlfriend are newly adopted friends in our group. When I asked for his service, he gave me a very special rate. I tipped him an additional $50 and included his girlfriend as our guest and provided him a meal as well. He was pretty much part guest and part vendor. He did an amazing job and basically allowed our dance party to eventually become Karaoke station.)

* Acoustic Duo (White Rose Entertainment) - $1600 - (A talented and young husband and wife duo. We hired them for cocktail hour and wedding ceremony. They learned "Concerning Hobbits" and "What Dreams are made of" for us. Both songs from movies that shaped us when we were tweens. 

* Custom Song (Song Finch) - $260 - We decided against a choreographed dance and went with a funny custom song about our love story. This is what we used as our first dance song. The reaction of our guests was great, I could hear them laughing to parts of the song (example, how I got food poisoning the night before my proposal but my husband said he book us a tour that's non-refundable). 

 
**TOTAL Gifts: ~$2641.60**

* Favors (Magnetic Picture Frame Amazon - online) - ~$220 (In hindsight, I should have added a limit on how many a guest should take. We had a huge stack by the photobooth as a party favor, but some people took more than they should and some didn't get any at all. Luckily it's pretty cheap on Amazon.)

* Bridal Party Gifts - $778.94 (Diamond Earrings from Paris Jeweller - online) + $200 (Bridemaid Preposal with Stojo Collapsible Tumbler, Peter Thomas Roth Face Mask, Cocktail Mix, Martini Glass, "Diamond" Cocktail Stick, and a watercolour of myself and Bridemaid + Letter) 

* Family Gift (Wedding Album from MixBook - online)- $554.66 (Mixbook had a Boxing Day deal and this was the perfect for both sets of parents. Both set of parents requested wedding photo albums as gifts. We picked all the premium options (lay flat, enclosed box, hard cover, etc) and went with the largest size 12x12". 

* Bachelor Party Gift - ~$800 (Again, husband didn't keep track. He mentioned $50 gift card to our local 24hour spa called Go Place. He only had one out of town guest, and he got him a box of fancy chocolates for the same value. I think he also gave away Persian Rug Mouse Pads to his group of friends.)

* Cash for "Chinese Door Game" - $500 (I didn't care for door games and my husband really didn't want to do it. So we didn't play any, but my mom insisted that my husband gave my bridesmaids red envelopes because getting to me shouldn't be that easy. Initially he planned for $300, but he got hustled and took out from his "reserve fund")  

* Miscellaneous Gratuity - ~$500**

**TOTAL Hair & Make-up, Beauty Services - ~$3586.62**

* Facials (Habibi Day Spa) - ~$1200 for 6 pack. 

* Nails (M N Nail Spa) - ~$170 for 2 session. One for Engagement and One for Wedding. Also provides no tax cash discount. 

* Hair & Makeup (Ford Beauty) - $1600. Paid for myself and bridesmaid. This include 20% gratuity.

* Hair Extension (Ford Beauty) - $256.62

* Hair & Makeup (Maggie Ng) - $360. Paid for both mom and mother in law. This include 20% gratuity

**TOTAL Floral & Décor - $9045 (Delight Florals)**

This included Bridal Bouquet ($295), Bridesmaid Bouquet ($120 pp), Boutonnière ($640) (Groom, Groomsmen, and by my mom's request for Cousins, Aunts, Uncles, Parents, anyone related to us). We also rented a triangle arch for wedding ceremony, gold arch for Tea Ceremony to hang out Double Happiness Sign, bud vases, and stem floating candles. All aisle flowers worked double duty to become centrepieces. The set up was stunning. We also paid in cash so we weren't charged the 13% tax. 

**TOTAL Photography - $7636.18**

We did not go with a videographer. I gave my friend and bridesmaids my DJ Pocket Gimbal and they helped me take video. The quality and sound are quite good. Both my husband and I didn't really want any staged moments, so all our videos were very candid and natural. Although it's not the finest angle, but we didn't really care for that. We put most of our investment in photography. 

* Photographer (Eric Cheng Photography) - $7000. We got his package where it included 2 hr Engagement Session, 11 hour coverage (we paid $400 for the extra hour because I wanted photos of our guest dancing), 2nd 
photographer, 10"x10" Fine Art Album, USB with all photos.

* Studio Rental (Archive Studio)- $565 for 2 hours- Husband was against any Toronto skyline photos and it was also a little cold. We decided on a natural light studio about 10 minutes from our Venue

* Wedbox App (Shared Photo Album - online) - $71.18. It's a free app, but I paid for the premium service because I wanted a shared online album for guests and myself to upload/download high quality videos (6 minute limit) and photos. I decided against Google Album in case guests don't have the storage space or gmail. I also posted our professionally taken photos and photobooth pictures in the app, so its an accessible place for every one to see. I was able to create my own highlight video from the videos everyone shared with us. We loved seeing videos of all our friends from different groups huddling up and singing together, it made my heart melt. I'm going to include an insert with a QR code on my Thank You cards to remind friends. There's over 2000 pictures/videos in our album, these moments are so precious to us. 

**TOTAL Rings & Licenses: ~$3238**

* Bride Ring (Loom Diamonds) - $2300 for Emerald East-West Half Eternity. I met this girl through Spin Classes and she started her own company. She had a few couples under her belt and so I felt comfortable going with her to make my wedding band. I gave the exact same spec to a few stores and they all came back in the $4k-ish range. So having her make my band was a no brainer. 

* Groom Ring (People's) - $250 for Tungsten Ring. He also wears the $30 Lord of the Rings ring I got him from Amazon. He doesn't care for flashiness. 

* Marriage Licence - $166

* Officiant (Olivia Q from My Wedding Officiant) - $522 - We did the personalized "Dream Ceremony". We picked her specifically because she's young and her voice was so soulful and full of love. We loved her sense of humour and we really appreciated how she retold our love story. She definitely made it special for us.

**TOTAL Stationery: ~$1,1434**

I designed my own invitation suites. All my email communication used the same background, fonts, colours as my invitations, menues, etc. I tried to make everything related to our wedding really cohesive. I was also gifted a Cricut for my birthday so it really help with customizing everything. I printed all my menus at Staples and used their guillotine cutter, so it made things a little faster

* Invitation - ~$500 (This include stamps (~$200 - $0.92 domestic, $1.30 US, $2.70 International), materials to create my invitation suite (~$300) including envelopes, envelopes liner, wax seal kit, ribbon, RSVP insert, vellum belly band) 

* Menu/Place Cards- ~$150

* Seating Chart / Escort Cart - ~$80 (Used a Large Canvas, pins, and "Laisee" Escort Card) 

* Thank You Cards (Vista Print) - ~$420 includes customer thank card and envelopes, about $200 for stamps (haven't sent out yet)

* Double Happiness Sign (Hot Pop Factory) - $284 (This was DIY and had it laser cut. We somehow lost our first sign so we made another. The price difference went up $20)

**TOTAL Transportation: ~$150**

* Uber Black- ~$150 (Hotel to Photo Studio to Venue)



**TOTAL MISCELLANEOUS: ~$6,350**

* Wedding Planner (A Blush Moment) - $5200. Friend of 15 years and she gave me a tax free cash discount as well. This price did not include all the meals we paid for when we set up meetings with her. It was about another $100. 

* Guo Dai Lai / Bethrothal Ceremony - ~$400  (MIL did most of the gift purchase, but my husband had to buy wine, Chinese BBQ, fruits, baskets, and a bunch of other things. I estimate he paid this much. He also gave my mom a large cheque, but that doesn't really count since it got circulated back to us.) 

* Bakery Cards - ~$250 (We had to buy it for my mother to give away to her friends who were not invited to the wedding. This is part of Chinese tradition)

* Rehearsal Lunch- ~$500 (We booked out condo room and just ordered take out)


*Edit: Forgot to add a few other related expenses (Custom Song, Rehearsal Lunch, Double Happiness Sign). Total brings us close to 90K*

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j12gjdu] (score 13, diepte 1 OP) Yeah I know :( But… it was the best time of our lives and I got recruited for a better paying job the same week of my wedding. So it hurts a little less.
[j124u6z] (score 8, diepte 0) Wow! Your photos are gorgeous. Love how the Chinoiserie theme came together; the blues  you chose are so pretty. Also you look so happy and glowy! Thank you so much for sharing such an in-depth break down.
[j12nu1z] (score 8, diepte 0) Beautiful photos! Milk tea cake sounds so good, and “laisee where you’re seated” is super cute. Thank you for sharing such a detailed breakdown!
[j1255oa] (score 7, diepte 0) I am currently in the state of picking invitations, and I love yours! We also have the same colors! How were you able to design them? I know you said you printed them at staples.
[j13xvxa] (score 7, diepte 0) Love to see more Canadian and GTA wedding breakdowns! The OCAD artist is a great idea!
[j14nan5] (score 6, diepte 0) This is gorgeous! Thanks for the detailed breakdown.

Any tips or must-dos (in your opinion) for anyone planning their wedding now?
[j14301u] (score 5, diepte 0) As a fellow Canadian (outside of Toronto, I’m in Burlington) this looks absolutely amazing! I actually also went to a wedding on the Sunday of Canadian thanksgiving…but my friends decided that since we all had a long weekend, they’d get married in Vegas 🤣 

Your wedding looks so beautiful. I’ve never been to this space before but now I want to check it out, or attend a wedding there. I’m so intrigued by it! Wishing you all the best in your new journey together ♥️♥️
[j12gpq6] (score 4, diepte 1 OP) Thank you! I really do hope it helps future brides :) It was a lot of money to spend, but it was the best night of our lives. Being with all our friends for the first time 2.5 years was well worth it.
[j14wxz8] (score 4, diepte 1 OP) Everyone's budget is different. So I'll try to give money-saving or organization tips that I tried to implement, since it's more universal.

* I've asked most of my small business vendors if they offer cash discounts. For handful of them (especially when they own the business), they tell me it's tax free. That's a savings of 13% since I live in Ontario. So florals for example, 13% is almost $1100. Yes, I may lose out on points if I used my credit card, but it's $1100!
* For stationary, find inspiration and try designing yourself. I used [photopea.com](https://photopea.com) that has almost the same functionality as photoshop. Shuttlestock or stock photo offer up to 10 free image download. So if you find a background you like, I would incorporate it in all you stationary (invitation, menus, seating chart etc). I was looking at invitation suite professionally made and it's upwards of $2000!
* I've made multiple trips to our art store Michael's. I'm not sure if you have it in your area. I literally buy one thing at a time to use their 30-40% off coupons.
* I really like the website [planning.wedding](https://planning.wedding) and I used it to create my seating plan so I can visualize it better. They also have a lot of tools like Checklists, RSVP tracker, Meal Tracker etc.
* Also I tried to make it super easy for my planner and coordinator. I had a ziplock bag with everything needed per each table. I stacked the name card in the exact order as they're seated, and I added a diagram with "landmarks" so there's no guess work (For example, On Table 1 - John Jerry Jack Joseph are against the wall, facing Mary, Marie, Mary, Margaret who are close to Table 2). This is a little extra, but the coordinator appreciated my organization.
* For name cards, I actually had 3 different colour blue borders. The darker blue for Meat, regular blue for Fish, and the Lightest Blue for Vegan. I added a subtle dot next to their name if they have any dietary restriction. Obviously for liability, the server still double checked with the people. But again, it takes away guess work.
* MUST DO, Shared Wedding Album (whether it's google album or the Wedbox app I suggested) for guest to drop photos and videos. There are SO many gems in my album that wouldn't have been captured by our photographer. I didn't have my phone with me the whole time,  I'm so beyond grateful that a lot of my guests helped me capture snippets of different moments. It just  helped me relive every moment even if they're blurry photos and videos.

Hopefully this is helpful!
[j16i12u] (score 3, diepte 0) wow thanks for sharing, love all the chinese elements :)
(7 reacties met lagere score weggelaten)

=== THREAD n38e79 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2021-05-02  SCORE: 3  REACTIES: 17
TITEL: Looking for Ideas/Guidance for Right Side Condition - No Diagnosis After 9 Medical Professionals
POST (source_id=post):
I understand that rule 6 of r/Fibromyalgia is "Consult a Real Doctor", which I've done, many times, to no avail. With that being said, I'm hoping that I can hear if any of you have had experiences similar to mine and what you did/are doing to cope/treat it. Quite frankly, with this condition that I'm about to describe, I'm getting desperate because nobody knows what's wrong with me and it seems to be getting worse as time goes on.


Essentially, I have very few ideas of other avenues to explore so I'm hoping you will have some.


# Personal details:
* **Stats:** 21M, 6'5", 147 lbs/66.7 kg, 17.4 BMI, white 
* **Primary Complaint:** Pain on my *entire* right side starting in November 2019 and increasing gradually in intensity since then. Since the beginning, the pain wasn't concentrated on my right side but for the past 4-5 months, it mostly has been. It seems like the pain originates in my right lower back/right hip. I will go into more depth in the "Symptoms" section.
* **Preexisting Medical Conditions:** I was diagnosed with minor scoliosis in 2016. I forget the degrees of the curve but it wasn't (and isn't) major. I've also always had some eczema-like situation going on on the back of my arms but have no idea what it is and it's never been uncomfortable. Other than that, on paper, I'm a healthy kid.
* **Substances:** No medications currently (I have tried various supplements, a steroid, and NSAIDS, however), and no alcohol.


# Symptoms:
* **Pain Description:** I would describe it as muscle pain. It's not a sharp sort of pain but more of an intense muscle ache wherever it occurs.
 * **Locations:** The pain started out being all over my back but in the past 4-5 months, it has moved into nearly all of my right side. It seems to originate in my back (~L2) and is felt distally nearly everywhere on my right side (right side headaches for the past few weeks, neck, jaw, cheek, upper back, lower back, shoulder, arm, hand, fingers, buttock, quad, hamstring, calf, achilles, toes, and foot). I don't feel the pain in all of these places at once but during any given day, I can be pretty sure that I will feel it in all right-side places at some point during that day. Essentially, I'm not in full right side pain at any given moment.
 * **Joints:** I can "click" some of my right joints on command (wrist, hip, ankle, and I used to be able to do the right side of my jaw but not anymore). Very rarely do these joints hurt or feel inflamed.
 * **Triggers:** 
     * Sitting in a chair/car seat without ice/heat causes my right hip and the right side of my back (~L2) to hurt more than normally. Sometimes, seemingly randomly, sitting will also hurt my right foot, right calf, or even right arm/shoulder. 
     * Standing for a while generally causes the area ~L2, my buttock, and sometimes right foot to start. 
     * Laying on my right side hurts my right hip. Laying on my back isn't too bad though.
     * Laying flat on my back, knees to chest hurts my right hip but not left. I think it's the hip flexor but am not sure.
 * **Most Intense Places:** Quite consistently, regardless of posture, the worst places are by far my right hip, right buttock, and right lower back. 
* **Flexibility/mobility:** Nearly perfect. I have very few issues moving and no stiffness. In a lot of cases, moving around actually feels good. The one caveat to this is my right hand which I'll cover in **Physical Asymmetry**.
* **Twitching:** I have a hunch (that could absolutely be wrong) that my muscles (shoulder, arm, back, hip) twitch a little more than the normal person. It happens maybe once or twice a day but I have no idea if this is something noteworthy.
* **Sleep:** Thankfully, most nights I am able to get to sleep without ice. Nearly every morning, like clockwork, I get a few minutes of feeling normal and quite pleasant but as soon as I start moving around or lay in bed awake for a few minutes, the pain comes back. Not sure if this is something noteworthy, either.
* **Physical Asymmetry:** 
  * When I lay on my back, the right side of my lumber spine is noticeably further off of the ground than the left side.
  * Raising only the middle finger in my right hand (think flipping off) is much harder to do than in my left (it's harder to collapse my right pointer than the left). Same with ASL "I love you". In general, hand motions that involve touching fingers with each other and collapsing them are much harder to do (and more painful) in my right hand than left hand. This situation my be due to the fact that I'm left handed, though?
  * When I lay flat on my back, fully relaxed, my right foot lays fully on the ground and my left doesn't lay flat. Not sure if this is normal human being stuff though.

# Imaging/labs:

I've had two MRIs (lumbar spine in November '20 and sacrum/pelvis in April '21). The report for the lumbar spine says I've got "mild bilateral arthropathy" in T12-L3 and moderate in L3-S1. The report from the sacrum/pelvis says nothing useful. These images could be uploaded if that would be helpful. 

[Here](https://imgur.com/a/dp148b7) is one of the X-rays that I had. Doc said that the twisting in my vertebrae could be causing some of the issue and recommended PT which had no effect after ~6 weeks.

[Here](https://imgur.com/a/w11DIAT) is all of the bloodwork that I've had done and from my understanding, there's nothing exciting here. Hopefully that's wrong.

# Timeline:

* **Nov 2019:** Jaw started clicking. In order to open it, I needed to move it to the side a little bit. Not painful or inconvenient, just different and slightly alarming. At this time, lower back started slightly hurting on *both sides* as well.
* **Spring/Summer/Fall 2020:** Pain increased in intensity slightly. I climbed and played tennis a fair amount during this time. Sitting down in a chair to do work started to become painful. Only my back was affected at this point, I hadn't started feeling pain anywhere else in my body. There were a few days where my right foot would hurt slightly but it was very low intensity. 
* **Winter 2020/Spring 2021** This is about when the pain move into being exclusively on mostly my right side, right foot started to hurt much more during this time. Jaw has stopped clicking (but has started to hurt on opening) and hip has started to hurt much more.

I didn't keep the best records during this fiasco so I apologize for the lack of details.

# Attempted solutions (in no particular order):

### Some relief:
* **Ice:** Useful for *temporarily* killing pain in most intense areas.
* **Heat:** Useful for *temporarily* killing pain in most intense areas. I ended up with erythema ab igne (hot water bottle rash) after prolonged use so I know no longer apply heat.
* **Walking:** In Nov '20 - Feb '21, I'd take daily walks (about 2 miles). They are somewhat pleasant. Pain generally subsides while on the walk but comes back afterwards.
* **TENS Unit:** Useful for *temporarily* killing pain in most intense areas.
* **Standing Desk:** Standing is much more bearable than sitting, especially with some comfortable shoes that I purchased but by no means is it comfortable, especially for prolonged periods.

### No relief:
* **Ibuprofen:** Works for the standard headache, muscle strain from sports, etc. but not at all for the pain I'm trying to describe here. I've tried different dose sizes and scheduled doses neither of which have efficacy.
* **Medrol Steroid Pack:** On February 16, 2021, I had my first dose and the following day woke up in the most pain I have had. It was both the most widespread and highest intensity. No change happened after that.
* **Glucosamine Chondroitin:** From what the rheumatologist said, GC is more of a placebo than anything. I gave it multiple multi-month attempts with no positive results.
* **Turmeric/Circumin Supplements:** No positive results from this either.
* **Inversion Table:** 1x/day for a few weeks aggravated my symptoms and actually hurt more than before.
* **Copper Jewelry:** I've been wearing a copper bracelet for a few weeks but to no avail. From what I've seen, copper doesn't have medicinal effects anyways but it's a cheap experiment.
* **Diet Changes:** I tried eating nothing but beef/water/salt for three weeks in December '20 to no avail. For the last few weeks, I've been eating no grains/sugar/processed foods, also to no avail. I suppose the next logical step is to completely remove animals and their byproducts and reintroduce grains?
* **PT:** I've tried multiple programs both on my own and with practitioners, none of which have worked. I have tried Stuart McGill's Big Three (along with most of the other things in *Back Mechanic*), the Egoscue Method, dynamic neuromuscular stabilization (DNS), and miscellaneous exercises with one of my PTs. Nothing has helped.
* **Yoga:** Sometime in Summer '20, I did a session everyday for two weeks with no improvement.
* **Stretching/Rolling:** In Dec/Nov '19 and Jan '20 I tried multiple "stretches for back pain"-type videos from Youtube for a few weeks at a time to no avail. I also tried some foam-rolling.
* **Chiropractic Adjustment:** In Summer '20, I had two sessions with my local chiropractor and received a vague diagnosis of "inflamed facet joints" after him seemingly doing nothing to actually arrive at this diagnosis. I decided to not continue this after feeling no different after each session.
* **New Chairs:** I purchased a Hermann-Miller Aeron in Summer '20 but it actually felt like it made sitting even more painful than normal. I currently have a version of the Steelcase Leap but I can't last longer than 5 minutes in it without ice.
* **Medical Professionals:** I've seen two orthopedic surgeons, two neurosuregons, two PTs, a chiropractor, family doc, and now a rheumatologist all of which has netted no diagnosis. I just got a letter on April 30 from Mayo's neurology department saying that they won't see me. Anybody know if this is a lost cause or if there's still some way to "get in"?
 
### Unattempted solutions:
* **Accupuncture:** This is an expensive service but I will likely explore it soon.
* **Steroid Injection:** I'm not jazzed up about doing one of these with a very vague idea of why we're doing it. Again though, it might be worth exploring as a ~cheap~ experiment.
* **Killing Nerves:** One of the surgeons described this procedure (I forget the jargon he used) but this doesn't seem like a good idea without a clear objective, especially since all of my right side hurts, not just my back. Maybe I'm wrong.
* **Opioids:** Highly addictive, OD possibility, etc. Not touching them under any circumstance.

### Other possibly relevant facts:
* I have seasonal allergies that last from Mid-March - Mid-May (Northern Hemisphere). They're probably due to juniper pollen.
* I live in a very dry climate. We have low precipitation and low humidity. 
* Sometime in 2016, I received a diagnosis for mild scoliosis but I recently saw the diagnosing physician with an updated MRI (that I had in Nov '20) and he didn't think that the scoliosis was related to the pain.
* There hasn't been any particularly traumatic event (physically or psychologically) that has happened that might have caused this ordeal. The closest thing I can recall is a March '20 ski accident but that happened after all of this started (in November '19).
* Seemingly regardless of my diet, for 3+ years, I have had mostly Type 1 stool according to [the Bristol stool scale](https://en.wikipedia.org/wiki/Bristol_stool_scale). No idea if that's related.

Thank you for reading, I'd be very appreciative to hear anything that you might have to say about this. Let me know if there's anything else that might be useful to put in this post.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gwo6wlo] (score 3, diepte 0) As far as the scoliosis, I think that there is a lot that they do not know in regards to pain. I have two curves in my spine with severe scoliosis. I have a lot of unexplained pain as well, but I do also have Fibromyalgia. Because of curvature to the spine it pulls or stretches muscles and tissue and there are so many nerves as well. Scoliosis can affect the whole body in different ways. I wish that I could be of more help to you, I wish you luck with finding help for your pain.
[gwpfway] (score 3, diepte 2) Lots of diverging opinions. Some people say fibromyalgia is what they diagnose you with when all other diagnoses fail. Other people say that fibromyalgia is just the condition itself that deals with a bunch of widespread pain.
[gwoky2j] (score 3, diepte 0) Reads like pinched nerves due to scoliosis.  As far as accupuncture goes, the IMS type specifically can help with this. Just a few treatments can help.undo years of calcifications depending on the person.  Go for it.  Make sure they do IMS.

Your specific diet changes are much much more likely to short you on necessities and do more damage than good.  You're describing malnurishment. Most cities in north america have free diet counselling that's specific for your condition.  They have a guide book that literally describes what the dietician should be watching for.
[gwom8fn] (score 3, diepte 2) You're welcome.  A registered dietician is what you want.  You can usually find them on a municipality's website under health services or community services.  If you can't find one for your municipality, go to a bigger municipality's website.  They may say they require you to be in the city, but if you call down the list of resources, at least one will offer out-of-city support free.
[gwpcuq3] (score 3, diepte 0) Muscles in the lower back and hip are connected to the neck and shoulder via fascia.  When one area is aggravated, the other follows suit. OMT (Osteopathic manipulation therapy) helps with this, both the fascia distortions and the misalignment that is causing the nerves to be pinched. Osteopaths are medical doctors that look at the connections across the whole body and are trained to observe your descriptions and demonstrations of painful areas, and they treat all areas that contribute to that pain. For instance, if a pinched nerve in your shoulder is causing finger pain, there will work to release the nerve in the shoulder.
[gwskana] (score 2, diepte 2) Yes I do seem to have some unexplained pain that does not seem to be related to my fibro pain. For example I have pains in my back that are always there, but when my fibro is acting up the pain is different and in different areas. I was diagnosed with Fibro by seeing a specialist. They can tell by pressing on certain parts of your body called trigger points. That compared to your blood work usually helps them diagnose it. The only things I have found helpful for the pain from both is yoga and reducing stress.
[gwphxsw] (score 2, diepte 0) It’s so great that you’re keeping such good track of your symptoms and health. That will be helpful for you. Keep tracking everything until you find a doctor who can actually diagnose and help you! Good luck!
[gwvigma] (score 2, diepte 2) Searching thru subs like this one or posting and simply ask for doctor recommendations in your area. You can Google, but look at their Yelp reviews and do some research on the doctor before making an appt.
[gwo7xx4] (score 1, diepte 1 OP) Thank you for your response!

Does "unexplained pain" = Fibromyalgia or are they separate things. In other words, does your Fibromyalgia feel different than your unexplained pain? 

What sort of avenues (helpful or not) have you explored with regards to your condition(s)?
[gwpiopg] (score 1, diepte 3 OP) Got it. Thanks.
[gwskkrn] (score 1, diepte 3 OP) Got it. Thank you very much for your input!
[gwolfuj] (score 1, diepte 1 OP) Very much appreciate your these ideas. Will look into them. Thank you!
[gwp5gm0] (score 1, diepte 3 OP) So once I find them, what exactly do I say to them? Just that I need diet counseling for scoliosis? They'll then just give information on how to construct a diet given that condition?
[gwpf200] (score 1, diepte 1 OP) Thank you for the comment! 

Makes total sense to me. I think there's some osteopaths in my town. I'll make an appt with one and ask about OMT. I'm very appreciative for your recommendation.
[gwpiuk2] (score 1, diepte 1 OP) Many thanks. Any tips for how to go about searching for doctors? I imagine there's better ways than just Googling, right?
[gwwo7ci] (score 1, diepte 3 OP) Gotcha, thanks.
[h05c2ho] (score 1, diepte 0) You mentioned that you have almost no loss of flexibility/mobility, but just out of curiosity, do you know if you have any hypermobility?
[h2yfeqc] (score 1, diepte 1 OP) Negative, my range of motion is incredibly average. Thanks for the thought though!
[ilgg5hh] (score 1, diepte 0) Look into the postural restoration institute. Neal halinan has great videos online. Their whole thesis is about right sided muscular dominance stemming from a larger right diaphragm that pulls the lumbar spine rightward slightly as well as left hemisphere (controls right side of body)cortical dominance in motor processing. Might not be what you need but it’s worth a shot

