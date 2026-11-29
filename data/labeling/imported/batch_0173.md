# Label-batch batch_0173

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
Schrijf het resultaat naar `batch_0173.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 9re2ah, uzyn0d, 17qfylc).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 9re2ah ===
SUBREDDIT: r/weddingplanning
DATUM: 2018-10-25  SCORE: 72  REACTIES: 18
TITEL: 10.13.18 Wedding Recap + Budget Breakdown for WI Wedding
POST (source_id=post):
My husband I got married just 12 days ago on October 13 in Fort Atkinson, Wisconsin. Our engagement was about 14 months, which felt like the perfect amount of time to plan and not feel overwhelmed, but also not get too much of the "WHEN WILL IT GET HERE YET" feels. We chose October because Wisconsin weather can be all over the place and October's a pretty sure bet that there will be little humidity, we love the fall and the trees changing leaves, and because my husband is a kindergarten teacher and didn't feel he could be absent during September. My birthday's the 3rd, my best friend got married the year before on the 7th, so the 13th it was! While we live in Madison - a 45 minute drive away - we fell in love with the venue (and the price) and decided the scenic drive would be worth it.

It was the absolute perfect day. The weather was beautiful, if a touch chilly, the vendors were phenomenal, everything went according to plan and on schedule, and I only look back on it with happiness and joy. I haven't yet gotten the post-wedding blues, and I think I can mainly attribute that to 1) knowing in my heart that it was the perfect day, 2) our honeymoon is next month, so things don't fully feel over, and 3) the planning process was definitely stressful at times, so I'm ready to not be doing the family politics thing for awhile.

Anywho, [HERE ARE OUR PREVIEW PHOTOS.](https://imgur.com/a/SlcsGLk)

Now to the breakdown!

&#x200B;

**GUESTS**

* Invited: 260 (this included \~45 of my mom's side of the family that lives across the country that we knew wouldn't come, but it made my mom feel good to invite them, and a boatload of children from both sides.)
* Attended: 177 (including 19 kids, excluding vendors)
* No Shows: 5 (3 of which told me the week of the wedding, but they were paid for so I count it as a No Show).

**VENUE (priority)**

Total spent: $6,312

* $3,112: Use of facility for 150-200 guests for ceremony, reception, and rehearsal, including tables, chairs, table cloths, and staff for flipping the ceremony space into the reception space.
* $500: Venue provided and hung the market lights throughout the entire space (a must for the type of venue). We initially bought our own lights before they started providing this service, but felt like $500 was more than reasonable so we wouldn't have to climb ladders at the end of the night to take down 1,000 feet of lights.
* $300: 4 bartenders for the cocktail hour and reception
* $100: 5 covered pub tables so our guests would have spots to stand around/place their drinks during the cocktail hour
* $2,300: Alcohol. We provided 3 different types of beer (an Amber, an IPA, and a light beer) the entire night, during our cocktail hour also provided our signature drinks (named after and inspired by our two dogs), and during dinner we provided wine. A full cash bar was available the entire night. This set up is pretty typical for most Wisconsin weddings I've been to (beer all night, maybe a signature cocktail or wine for all or part of the night).

[Our venue](http://www.creamery201.com/), as mentioned above, was amazing. We booked it before it had even had its first wedding, so we think the prices we got were a steal. I know they've already upped their prices a couple of times because of the high demand of this type of venue (we're seeing a general shift from barn weddings to more industrial-looking). The owner was also the event coordinator, and she was incredibly responsive. When we first booked, we were allowed to bring in our own alcohol, but since then they had gotten their liquor license and we needed to go through them. Although it was more expensive, I didn't feel we were gouged on pricing, and it was way less stress on our end to not have to figure out bartenders or how much alcohol (or which types) to get.

**FOOD**

Total Spent: $5,219

* $2,471.50 ($14.50/per adult): 2 entree/3 sides dinner w/ coffee, milk, bread, butter & the additional separate pan for our vegan/GF guests. We got a discount for kids 6-12 ($7.25/person), and kids under 6 were free.
* $645: Appetizers, staff for them, and disposable plates & napkins for them.
* $285: Our cutting cake (a 9" and 6" tiered cake), sheet cakes for guests, and the cutting/plating fee.
* $720: Place setting rentals (plate, silverware, charger, napkins, etc.)
* $210: 3 staff at $70 each
* $649.73: 15% gratuity
* $238.23: 5.5% tax

[Our caterer](http://carlascatering.com/) was another new-to-the-wedding-industry vendor, but had catered other large events before and had worked with our venue a few times by the time we booked her. So again, we got a great price for all that we got. Our tasting went well, and her desserts were to die for. We had come to terms with the fact that our food was going to be fine, but nothing to write home about - it wasn't a top priority for us to have the best of the best food, and a good tasting for 2 people would probably transfer to OK food for 180 people. We were blown away. The food at the wedding was even better than our tasting, somehow, and almost every single person we've talked to about the wedding has mentioned how great the food was. It was a pleasant surprise. Our cake was also unbelievably amazing - our cutting cake was a two layer of cheesecake and carrot cake, with salted caramel buttercream and pecans lining the outside. It literally tasted like taking a bite of fall. Can't say enough great things about our caterer!

**FLOWERS & DECORATIONS**

Total Spent: $1,460

* $395: Bridal bouquet & 5 bridesmaid bouquets from florist
* $50: Flower crown for our flower girl from florist
* $20: Flowers for the cake from florist
* $300: Bulk greenery for the tables from florist
* $130: Bulk baby's breath for the aisles and then tables from the florist
* $130: 11 boutonnieres & 2 corsages from Something Borrowed Blooms
* $10: Reserved Seating signs for seats (designed in Canva & printed through Fedex/Kinkos)
* $15: Ceremony Programs (designed in Canva & printed through Fedex/Kinkos)
* $8: Hoops for ushers/personal attendant's floral hoops
* $50: Copper piping for floral frames
* $15: Copper spray paint (for a bunch of things)
* $100: Silk flowers (I'm not fully sure how much I spent, but it definitely wasn't any more than $150, and we had a bunch of extras after using them on the frames, seating chart display, and floral hoops).
* $3: Floral wire (for frames)
* $7: Fishing line (to hang the frames)
* $8: Fake flower petals for flower girl to toss
* $50: Ikea vases ($1 each) for the baby's breath
* $10: lighters for tea lights
* $0: Oui jars (we ate and had our families also eat a bunch of the Oui yogurts. They come in glass jars that are perfect for tea lights)
* $20: Additional tea light holders from Party City. I bought 80 when they had a mistake on their site and were selling them for 50 cents instead of $5. Just sheer dumb luck on my part.
* $8: Tea lights from Ikea - they burned \~5 hours, which was great for our purposes.
* $30: Frames from Ikea to use for table numbers
* $15: Mini clothespins for seating card display
* $0: Paint swatches for seating card display
* $5: Twine for seating card display
* $15: Wood for seating card display
* $18: Easels (we only ended up needing 1, but this bought 2)
* $32: Frames from Target for drink signs, social media signs, guestbook sign
* $15: Prints (used [Shortrunposters.com](https://Shortrunposters.com) for 8x10 prints and Walgreens for our smaller prints)
* $0: Large chalkboard we already had

Flowers are very expensive, so I wanted to keep the fresh ones to a minimum. I knew I wanted a fresh bouquet of my own so I could press the flowers after. [Our florist](https://www.theknot.com/marketplace/momentum-floral-middleton-wi-985395) was a dream and worked within my budget to give the look I wanted at a very reasonable price. She even was cheaper than Costco on greenery and baby's breath! We didn't really care about boutonnieres and corsages, but felt like they'd be nice, so when we found [Something Borrowed Blooms](https://www.somethingborrowedblooms.com/) we figured we'd give it a try. They turned out great, and I think looked really nice. Their whole process was super streamlined and easy!

For other decorations, the focal point was the floral frames, that I've posted a couple of times about. They turned out beautifully, and weren't too crazy expensive to make. The venue itself is beautiful, so we didn't want to overpower it, so we focused on minimal flowers (Baby's Breath & Greenery) and just filling the place with candles. The other larger DIY project was our seating card display, which I don't yet have pictures of. Essentially it was 3 large wooden frames, with twine going across, and paint swatches clipped on to make an ombre effect of our wedding colors throughout. It turned out really great - will post photos once we get some!

**CLOTHING & FASHION (priority)**

Total Spent: $3.197

* $2,237: My dress (\~$1,800), Veil (\~$250), and Preservation ($150). Dress is [Mikaella Style 2016](https://www.mikaellabridal.com/collections/gowns-collection/style-2016)
* $400: His suit (not including alterations or shoes)
* $480: His ring (he bought my wedding band when he bought my engagement ring, so we were clear on that).
* $80: My shoes (a pair of heels, and a pair of glitter Kate Spades - both bought on extreme sale!)

As I mentioned, our clothes and his ring were a priority for us. We were willing to really tighten our belts in other areas to make sure that we felt like our best selves on our wedding day. We didn't have to do too much tightening, but this was definitely a splurge area. We set reasonable budgets for these, and as long as the thing fell within the budget (or near), we didn't think about price. Not included (but will be included in the 'extras' section) is my jewelry. I didn't budget for it, and ended up spending \~$300 on nice jewelry to wear. No regrets, they're beautiful, re-wearable, and I'll be very glad to pass them on to a daughter or niece some day.

**TRANSPORTATION**

Total Spent: $300

We just needed something to take the wedding party around to take photos after the ceremony, as the ceremony and reception were in the same place and all hotels were \~3 minutes drive away. This was something we flip-flopped on whether or not we needed, but in the end we were glad no one had to worry about driving, taking separate cars, etc.

**PAPER & POSTAGE**

Total Spent: $325

* $45: \~140 save the date postcards, made & printed through Canva. I believe I had a coupon code with this.
* $40: Postage for Save the dates
* $140: Invitations made through Zazzle (I made some edits to an existing template), and waited on a big sale (I believe 50% off).
* $65: Stamps for 130 invitations
* $35: Envelopes for invitations (you can see my envelopes & calligraphy [here](https://www.reddit.com/r/weddingplanning/comments/928pd1/i_am_a_very_amateur_calligrapher_but_really_happy/))

These things weren't a huge priority for us. We wanted something that looked nice, but were not willing to spend a bunch of money on paper that people would look at and then throw away. We did RSVP's through The Knot and only had my grandparents who had any trouble figuring that out.

**HAIR & BEAUTY**

Total Spent: $267

* $90: Bridal Hair
* $85: Bridal Makeup + Lashes
* $25: Haircut for groom the week of the wedding
* $67: Mani & Pedi

We got our hair and makeup done at [Alan Koa Salon](http://www.alankoa.com/), which is where I already go for my haircuts. It's a beautiful salon, with prices that seemed on par for bridal services, so I was happy. Everyone loved their hair and makeup, including me.

**DOCUMENTING** **(priority)**

Total Spent: $4,681

* $3,150: Photographer, incl. engagement photos, 12 hours on day-of, 2nd shooter. I personally know the photographer, he would've been a guest at the wedding if we didn't ask him to shoot it, so we got \~$700 discount.
* $1,531: Videographer.

[Our photographer](http://www.jondercin.com/) is incredibly talented and does many weddings, so it wasn't a "oh our friend can do it so we can save money" situation. We would've paid full price for him (which is about the average for a high-quality photographer in Madison) because we knew he and his work would mesh well with us. We didn't budget for a videographer. But after seeing others', and just reading about regrets, we felt that if we could find one that we liked the work for under $2,000, we'd be up for it given that our venue and other things had been coming in under budget. For the price,[we found a vendor](https://completeweddingmilwaukee.com/) that would give us 2 video shooters for up to 12 hours (so, for instance 8 hours + 4 hours, or 6+6, however we wanted to split up their time), an 8-12 minute highlight video, all raw footage, and a complete edit of the ceremony, toasts, and dances. We wrote our own vows (and the entire ceremony), so we really wanted to make sure the ceremony was on film, the rest was just a bonus.

**DJ**

Total Spent: $900

[Our DJ](https://www.thumbtack.com/-Winneconne-WI/service/2698245) provided music from our ceremony through the end of the night, and included uplighting, dance floor light show, and monitors that played the music videos of the songs (which we could've done without, honestly). We were having a hard time finding DJs within our budget, and ended up finding him on Thumbtack, which made me a bit nervous. But, he had great reviews there, and ended up doing a wonderful job throughout the entire day. Our dance floor was full the entire night, so we couldn't ask for much more!

**ACCOMMODATIONS**

Total Spent: $0

It's a very long story, but the short version is the hotel we stayed at was brand new (as in opened a few weeks before our wedding) - which caused a lot of communication issues and stress on our end. They ended up comping us both Friday and Saturday night in their bridal suite, saving us \~$300.

**GIFTS**

Total Spent: $1,168

* $500: Bridal Party gifts for 5 bridesmaids, 2 ushers, and 1 personal attendant. This was sightly over budget (had budgeted $60/person, so $480 total). Got them: AE soft flannel, personalized glass water bottle (name, not 'bridesmaid' or anything), personalized fuzzy socks, makeup bag (picked different ones for each girl based on their style), a personalized bracelet with the coordinates of a place special to us/our friendship, and a pair of earrings. Each girl got a pretty lengthy thank you card and explanation of the coordinates bracelet - every single one of them cried at the rehearsal dinner when they read them, so I'm counting that as a win :). Even though it was slightly over budget, they bent over backwards for me, did a destination bachelorette (only one bridesmaid lives here), and were just the best. So I wanted to spoil them as much as I could.
* $398: Groom's Party gifts for 5 groomsmen, 2 ushers, 1 reader, and our officiant (a family member). They got a carved wooden box with their names on it, with a tie bar, money clip, and cuff links with their name or initials engraved on each inside, along with a pair of nice socks to wear for the wedding.
* $250: Parents' gifts (2 moms, 2 dads, 1 stepdad). Each parent got a personalized handkerchief. For my parents, I had them custom-made to say something, then end with , "love, for the last time as," and then include my signature with my maiden name embroidered onto it. My parents all loved them. Then my mom got a necklace, his mom some earrings, and the dads the same box as the groomsmen got.

We spent what I think some people would consider a lot on gifts. My husband LOVES giving gifts, as do I. And really, we have an incredible group of friends, many of whom needed to travel to make it to the wedding that we wanted to show our appreciation for. Additionally, our parents all chipped in to pay for part of the wedding, so we wanted to honor them with gifts they would love.

**TIPS**

Total Spent: $915

* $60: DJ (owns his own business, but stayed later than contractually obligated)
* $600: Venue (alcohol & staff)
* $60: Transportation
* $60: Hair/Makeup/Nails
* $140: Videographer

We went by the rule of 'if they own their own business, you don't need to tip' for the most part. But we did try to tip the extra staff (the venue, for example).

**EXTRAS WE DIDN'T ANTICIPATE RIGHT OFF THE BAT**

Total Spent: $1,832

* $400: I ended up doing boudoir photos and surprising my husband with a leather-bound book of them. 10/10 highly recommend. It was about $300 for the session, $70 for the photo book, and then I bought some lingerie (that I probably would've bought anyways) so I rounded it to $400.
* $300: Gifts for each other. We forgot to budget for this, but we both love giving gifts, so we set a $150 limit each. I obviously went over that with my boudoir photos, but then I also got him a MVMT watch. He got me an opal bracelet (my birthstone/favorite stone, and our wedding was in October so good choice) with our wedding date inscribed as well as a print of our first dance song
* $450: Our guestbook. We ended up getting a beautiful, large watercolor print of the Madison skyline for people to sign, which was \~$80. We plan on displaying this prominently, so we decided to get it custom framed. We went when they had a huge sale, but it was still about $370 for the custom framing since it was such a large print. We got SO MANY compliments on it, and we are so excited to hang it in our house. It turned out beautifully.
* $300: Jewelry for me, as previously mentioned. I ended up buying some quality jewelry because, well, we had the money and I loved the look and wanted special pieces to pass down.
* $32: Confetti cannons. I surprised my husband with confetti cannons going off after our kiss during the ceremony. It was a freaking HIT and the photo we got of it is one of my favorites (my MOH's face is priceless - just pure joy at the existence of confetti). HIGHLY recommend.
* $100: We bought umbrellas the week of the wedding because it was looking like rain.
* \-$100: We then returned all of the umbrellas after we didn't need to use them, so I'm not counting those!
* $150: His shoes & alterations on his suit.
* $200: Food & drinks for the wedding party for day-of, and soda/water for the wedding (we provided non-alcoholic, venue provided any mixers for alcoholic drinks). We ordered Jimmy John's mini Jimmies for lunch for everyone, and then had snacks and whatnot.

**ORIGINAL BUDGET: $23,000**

**GRAND TOTAL SPENT: $26,576**

All in all, it would've been pretty easy to stick within our original budget if needed. Given that almost none of our unbudgeted items were last minute, we were able to talk about their worth and decide as a couple (besides the boudoir photos, which I'm pretty sure the hubs would've paid double for).

Given that this is an already incredibly long/detailed post, I'll just do some quick highlights/advice and call it a day!

**HIGHLIGHTS**

* The ceremony as a whole, and especially our vows and the confetti cannons. I can't wait to get the video back, because I can barely remember half of it. But i do very clearly remember the crowd laughing at my opener about a dentist's favorite time, looking at my soon-to-be-husband as we walked down the aisle and him mouthing "wow," and just being so excited to finally be 'man and wife.' Then seeing the reaction everyone had to the confetti cannons was priceless, so so glad I spent the \~$30 to make that happen.
* Our wedding party. We have the greatest friends, and I am very fortunate to have such a close-knit group that all get along together. They made my bachelorette in Denver (where two live) an absolutely amazing experience, were always supportive and eager to walk me through anything or just be a sounding board. I had 0 bridal party drama, 0 issues, everyone was just so happy to be a part of everything.
* My husband would call this a lowlight, but, he ripped his pants. He can do the splits, and a year ago at my best firend's wedding, he really hurt his knee while doing them (drunkenly). Since then, he's been banned. Around 930PM, his coworkers were egging him on to do it. He asked me if he could, I said, "you can do the splits, but you will rip your pants." He came back 2 minutes later, "yep, ripped my pants." He did it again, they ripped more. Picking up at the end of the night, he squatted down and they ripped all the way up to his belt. For him, not so great. But my thought is, not every wife has the opportunity *so early* in their marriage to be so unequivocally right about something. So, highlight! And it'll be a fun story to tell.
* Literally everything. It was the absolute perfect day in every single sense of the word. If I could do it all over, I wouldn't change a thing.

**ADVICE**

* The tried and true 'it goes by fast' thing. Everyone says it, it's true. I pulled my husband aside around 830 when everyone was dancing for us to just watch the crowd and take in all of our favorite people having fun. He has thanked me multiple times for doing this.
* Stay organized. I had a pretty painless process with everything (so much so that I kept feeling like I was forgetting things - I wasn't) because I had a VERY intense spreadsheet, which my husband refused to look at for a majority of our engagement because it 'stressed him out.' But if you stay organized, everything else just really falls into place. This is coming from an incredibly Type A personality, though, so ya know, to each their own.
* Prioritize, and let the rest go. We talked in the beginning of our engagement about what really mattered to us. Those things, we weren't wiling to budge on for anyone or anything. After that, be flexible. Your centerpieces or flowers or any other detail that isn't your priority is not something to cause lasting family or friend issues over. I come from a divorced family, and navigating that was hard. But being flexible with things like invites and seating arrangements made it significantly more bearable.

I think that's about it! Feel free to ask any questions if needed, and happy planning!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
(26 reacties met lagere score weggelaten)

=== THREAD uzyn0d ===
SUBREDDIT: r/weddingplanning
DATUM: 2022-05-28  SCORE: 103  REACTIES: 18
TITEL: Budget Breakdown: 58k Wedding in Toronto | 90 guests
POST (source_id=post):
Our wedding was on May 20, 2022 at Berkeley Fieldhouse in Toronto. It was the most perfect, beautiful day and I can't believe it's finally my turn to write a budget breakdown. Looking at these posts helped me understand what to expect, so I'm happy to give back to Reddit to help someone else plan their day. Our original budget was 35k LOL, then we realized everything costs more in a HCOL city. So in the end it was 58k. Also to note: we paid for our wedding by ourselves, after we JUST bought a house so it has been a difficult time saving. However, we got a lot in cash gifts and red pocket money (almost half the total wedding cost)! Yay for not being in debt anymore! I might be biased, but I truly think we picked out the dream team of all wedding vendors. Everyone was professional and brought our vision to life and even exceeded our expectations! See our breakdown below:

**Venue: Berkeley Fieldhouse - $25k**

A lot of our guests complimented on the venue. It's like a little garden tucked away in the heart of the city, you forget you're downtown, except when a firetruck went by during our ceremony lol. There was a treehouse and other different outdoor spots to hang out if you were tired of the reception or dancing. Our ceremony was outdoors, on a deck, under a tent. Reception and tea ceremony was held inside. This venue has a 20k minimum spend. Our package included sound system, tables, harvest cross back chairs, hanging outdoor lights under the tent, cocktail hour hors d'oeuvres, 3 course meal, dessert, late night snack (poutine!), linens and cutlery, servers and bartenders, security.

**Photographer: Alix Gould - $5400**

8 hours coverage plus a mini wedding album book. 10/10 recommend Alix if you're local! She is amazing to work with and everyone complimented on our engagement photos. Her style is light, airy, timeless, AND she uses digital and film. We are not good at posing at all and she made us feel so at ease. She's also just a good human being and just a delight to have around on your day!

We did not choose to go the videographer route because it was low on the priority list, but if we had the money I would've. My stepmom took some videos of the ceremony and it was nice to have that memory replayed again.

**Band: Southbound Soul - $6200**

We had the Steel River Duo (guitarist and vocalist) play the ceremony and cocktail hour. A 3 piece band played during dinner - instrumental jazz music. Then the full five piece band for dancing after the reception. Lauren's voice is a literal angel and they really know how to make the crowd have fun.

**Month of Wedding Coordinator: Pretty Plans - $2000**

Charlie at Pretty Plans was phenomenal to work with. She took care of all details and seriously made the day a breeze. She solved a few major problems quickly and gracefully - we were missing all the cases of one of our beers and our bridal party lunch was stolen by the Uber Eats guy. We were not stressed out at all! Also, in general I think having a Month of Coordinator was perfect for us cause I knew what I wanted, I just needed someone to take care of everything the month before so I could relax and to execute our vision to plan and help us stay on schedule. She did all that and more! We would've been so stressed out without her!

**Hair and Make Up: Windy Chiu - $775**

It was important for me that my make up was done by someone who had a lot of experience with Asian brides because our eyes are so different than others. Windy did such an amazing job and was a great girl to chat with in the morning of. This price includes a trial that I used for our engagement shoot. My bridesmaids paid for their own hair and make up at $260 each.

**Dress: Sash & Bustle - $2300 | Shoes: $600 | Alterations: Tanis Emmett Wedding Style - $650**

I love my dress, it's White One by Pronovias in the style AMA. It was actually the first dress I tried on! My shoes were the Stuart Weitzman Nunakedstraight Strap Sandal in a suede light mauve/neutral colour. They were the perfect height and didn't hurt all day! I did take them off just to dance more freely and wore my flip flops near the end of the night.

**Suit: Surmesur - $1800**

Custom suit that my husband picked out on his own. He enjoyed his experience there.

**Cake: Devuyst Desserts - $360**

We went with a small, two-tier cake that served 35 people and we also had a dessert table with macarons and petit fours. Sad to say I never got to try the petit fours, but the macarons were great and a lot of people didn't eat the cake, as we expected!! There was just too much food lol.

**Rings: Barthau Jewellers - $1400**

We were able to save some money by using my mom's engagement ring diamonds to make my custom wedding band (she died when I was 3 years old so it was extra special for me) and my husband happened to want a tungsten ring which was maybe like $200 or something?

**Officiant: The Marrying Lady - $550 | Marriage License: $200**

Our ceremony was so beautiful and had some funny moments too. Our bridal party came in with a kind of choreographed dance to Stand By Me by Ben E King, it was so cute. I walked in on L-O-V-E by Nat King Cole, and we left the ceremony to HOME (fast version) by Edward Sharpe and the Magnetic Zeros!

**Flowers: Nymph Foral - $3000**

Our colour palette was green, white, champagne, and touch of pinks. I think she did a great job and I realized that flowers really do make a difference in the overall decor.

**Decor/Signage: - $350 | Invitations: Dazzle - $280 | Misc: $650**

I bought an Etsy signage package and printed our own welcome sign, photo guestbook, signature drinks, love is sweet, and in loving memory sign. It turned out perfect! I put the signs in floating gold frames, some from Home Sense and some from Dollarama. We bought a pack of 24 pillar candles and holders. We borrowed a set of 12 pillar candles and votives from our friends. Invitations from Zazzle were perfect. Misc includes things like guestbook, pens, card box, and other little things we bought the month of.

**Alcohol: $3600 | Special Occasion Permit: $50 | Alcohol Liability Insurance: $200**

We were able to bring in our own alcohol which saved money. We had an open bar for cocktail hour and after the reception. In hindsight, we could've just had open bar for the whole night, but we didn't want guests too hammered lol. We had left over alcohol which we returned and got back $1200!

**Bridesmaids Gifts: $350 | Groomsmen Gifts: $240**

I got my girls an individual gift from Lululemon, face masks, nail polish, a robe, and champagne flute. My husband got his guys individual gifts - an engraved Fossil watch and a nice whiskey decanter.

**Transportation: $220**

Husband got ready at our house, an hour away from the venue and I got ready at our hotel which was just 10 minutes away. We both took Uber XL/Blacks.

**Hotel: Fairmont Royal York - $2000**

We also used a $500 gift certificate. We booked the hotel for the night before, night of, and an extra night after, which we both loved having that extra night to spend together. I highly recommend the Gold Suites at the Fairmont. It's like a hotel within a hotel and the service is amazing. It's an experience in itself. Highly recommend to pamper and treat yourself!

Phew, that took so long to write. I appreciate these posts even more now lol. Happy reading and let me know if you have any questions! Will edit to add some sneak peek photos!

TDLR; Initial budget of 35k ended up at 58k...but I wouldn't change a thing because we had the dream team of vendors and it was the best day ever!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iada157] (score 27, diepte 0) I also love these posts, it helps you keep realistic expectations ! 
Congratulations and looking forward to seeing the pictures ! :)
[iadd8o5] (score 17, diepte 1 OP) Not sure why it’s not letting me add the link but here it is! [https://imgur.com/a/8kaiLfS](https://imgur.com/a/8kaiLfS)
[iadeziq] (score 8, diepte 2) You are gorgeous! What an amazing day, it sounds like everything came together really well for you both 💕 congratulations!
[iadjspz] (score 7, diepte 3 OP) Thank you 🥰 it truly was the best day of our lives! Happy planning for yours!
[iadxj4l] (score 7, diepte 0) Getting married in Toronto in a July! We loved this place but ultimately went with another venue because they didn’t have a good date available. Your wedding looked so perfect and gorgeous! Making me feel a bit excited about mine!
[iaduot5] (score 4, diepte 0) Thanks for the breakdown! We are in Ontario too and are getting an SPO and bringing our own alcohol. We asked our venue about insurance and they said that they take out a policy in our name so we don’t need one. Could you tell me a bit more about your alcohol liability insurance? Where did you purchase it from?
[iae9ofi] (score 4, diepte 0) Thank you for the budget breakdown. My fiancé and I just bought a home 4 months ago and I have been putting off planning our wedding as I was daunted by the finances of it all! Seeing the budget breakdown helped open my eyes and gave me a better idea of what a wedding can cost in Toronto! We also have similar guest count, probably closer to 75. But I hear that if you have less than 100 it becomes difficult with the minimum spend), so I’m glad to know it’s possible as I was interested in the Berkeley Fieldhouse as well. Guess my fiancé and I should start ramping up our savings!
[iadvqy0] (score 3, diepte 1 OP) Thanks! Try Instagram! That’s where I found most of my vendors honestly :) I also asked my coordinator if she knew of any who has more experience with Asian faces.
[iaf1uy5] (score 3, diepte 1 OP) So exciting!! Congratulations, it flies by!!
[iae7sjl] (score 3, diepte 0) Thank you so much for sharing your budget breakdown! So helpful and your wedding pictures look so beautiful!
[iafbvc3] (score 3, diepte 1 OP) Congrats on the house! Huge milestone especially in this market!! Our original guest count was also 75 😂 but family obligations… You can add stuff like the late night food or we opted for duck for one of our courses which was extra, to make it over the min spend. Also I would budget some extra at the end because random stuff ends up costing you more! We didn’t account for that hence using our LOC…but luckily paid it off with our gift money 😊 happy planning!!!
[iaeb025] (score 3, diepte 0) Thank you for sharing all of this info!!! My fiancé and I are deep into wedding planning and this was super helpful. We also wanted to be within 30-35k of our budget but have found out that’s basically just the venue!  

I would love to PM you to inquire about more details on what you guys chose to do (florals, Etsy wedding bundle) if you don’t mind!
[iaf1y5v] (score 3, diepte 1 OP) Sure, DM me! I know, how silly of us to think 35k was realistic 🙄
[ibm09t8] (score 2, diepte 5 OP) We didn’t just have the money…we both took part time jobs on top of our full time jobs to save 😂 We also bought a house last year so it’s been penny pinching for sure. I can’t wait till the honeymoon is over too and we can just spend like normal.
[iggvfju] (score 2, diepte 2) You look stunning! And you both look so happy, lovely to see 😄
[iadt6ac] (score 2, diepte 0) Congrats and thanks for this breakdown! I feel ya on the makeup part—been having trouble finding someone who has experience with Asian brides. Glad you were able to find someone!
[iadvu80] (score 2, diepte 1 OP) I think you’re covered! Our venue required us to get alcohol liability so we used PAL. I would think if your venue does it for you, you don’t need to do that. Happy planning!
[iaf95gu] (score 2, diepte 2) Perfect, thank you! And congratulations of your wedding. Truly beautiful!
[j5jmps3] (score 2, diepte 1 OP) Np! Congratulations, happy planning and good luck! 🥳❤️
[ib0imsi] (score 1, diepte 4) I hope everything went well and I am glad you have to the money to support your dreams
[iagikb9] (score 1, diepte 0) From a future Toronto bride, thank you for the detailed breakdown!!
[ibbmmxn] (score 1, diepte 0) Thx for the recap. I’m also in Toronto. 

I was also thinking of Alix for photos. When you say she uses Digital film, what does that mean and how is it better than What other photographers use/what’s the advantage or benefits? 

Thx!
[ibbqjg1] (score 1, diepte 1 OP) I believe most photographers use digital nowadays and only some use film as well. So that's the difference. Film is like the OG photography stuff where it's developed in a dark room, so it typically has a grainy like effect but also captures light differently. It's just personal preference. I love the way film looks, so that's the advantage imo :)
[j5gcif8] (score 1, diepte 0) Tysm for sharing this! Our budget is probably in the same area as yours ($50k) and it's great reading about this considering lots of venues are $25-30k alone 😓 also feel you on the need for Asian representation for hair and makeup!
[j5jnir2] (score 1, diepte 0 OP) [https://imgur.com/a/shfBTKV](https://imgur.com/a/shfBTKV) Finally some more detailed photos!
[jrr1gyr] (score 1, diepte 0) thank you so much for sharing! I am seriously considering my wedding there but my guest would be closer to 140-150, which I know is their max. The floorplans make it seem totally doable but curious your perspective as someone who had a wedding there.
[jrtidkp] (score 1, diepte 1 OP) I think it might be a bit tight at those numbers. That said, there are different little areas that people can use to spread out a bit so it could work! Something to consider is, will everyone be staying for dancing or do some older folks tend to leave? That would give way for more space too. I would do an in person tour to really get a sense! Good luck on your search!
[khdtjv2] (score 1, diepte 0) Thankkk you !!!
[l19gbmo] (score 1, diepte 0) Hey!! Thank you so much for giving this breakdown 😊
I was wondering - where did you get Liability Insurance from? There's so many options and the cheapest one I found was $400.. I've also never heard of these insurance companies before so I'm scared to go ahead and book it 😅

=== THREAD 17qfylc ===
SUBREDDIT: r/belgium
DATUM: 2023-11-08  SCORE: 40  REACTIES: 183
TITEL: Belg veegt z’n voeten aan parkeerregels: “Dit is schrijnend”
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k8c42js] (score 92, diepte 0) Asociaal/onveilig/illegaal gedrag dat dagelijks te zien is op de baan:

- op een busstrook rijden
- stopborden/stopstrepen/voorrangsborden negeren (fietsers doen dit eveneens)
- voorrang van rechts niet afgeven
- middenvakplakkers aan 100km/u op autostrade
- niet pinken bij het afrijden van ronde punten
- niet pinken in het algemeen
- dubbel parkeren (overal in grote steden, minder in dorpen tenzij enkele kernstraten)
- geen reddingsstrook creëeren bij file/vertraagd verkeer op autostrades
- parkeren met 4 pinkers (park-anywhere-button)
- op fietspaden parkeren
- op/te dicht bij zebrapaden parkeren
- op voetpaden parkeren
- niet kunnen ritsen
- invoegen op een autostrade aan 70km/u
- niet kunnen rijden op een rondpunt met 2 rijvakken
- verkeerd baanvak innemen na het afslaan naar links op een baan met 2 of meer rijvakken
- rijvak niet kunnen aanhouden TIJDENS het afslaan
- ...

Welke vergeet ik nog?
[k8bwmp4] (score 43, diepte 0) Het egoïsme van heel wat chauffeurs is stuitend. Maar echt verbazend zijn de resultaten niet, gezien het algemene gedoogbeleid. Wie in de auto rijdt denkt nog altijd dat de wegen aan hen toebehoren, quod non: iedereen heeft het recht zich veilig te verplaatsen. En als je auto te groot is voor publieke parkeerplaatsen, moet je dat probleem zelf oplossen. Daarvoor hoeft de maatschappij niet in de bres te springen. Kut auto's.
[k8byhe2] (score 37, diepte 1) >Wie in de auto rijdt denkt nog altijd dat de wegen aan hen toebehoren.  

Perfect voorbeeld hiervan is Destructor523 die in deze thread doodleuk toegeeft dat hij regelmatig illegaal parkeert omdat hij het niet eerlijk vindt dat hij te ver zou moeten wandelen.   

En daarvoor nog eens upvotes krijgt ook. Automobilisten denken echt dat ze boven de wet staan
[k8by437] (score 34, diepte 0) Ik bel de flikken als er ene op het voetpad/fietspad staat. Fuck em. Top asociaal gedachtegoed van die foutparkeerders.
[k8bvlc9] (score 31, diepte 1) Ik heb geen auto dus zeg ik met overtuiging: "Ik niet".
[k8bz2uj] (score 28, diepte 1) Als je in de stad woont, ben jij degene die geen Jeep moet kopen he. Doe dat enkel als je er ook de plaats voor hebt of huurt.


Een standaard parkeerplaats is al jaar en dag 5m lang, 6m voor een gehandicapte plaats. 

Als jij dan een auto koopt van 5.5m kan je dat enkel aan jezelf danken
[k8c4cjx] (score 27, diepte 0) Er wordt ook weinig aan gedaan. Als ik terugkom van m'n werk is er een stuk bebouwde kom waar letterlijk altijd auto's op het fietspad staan. Meestal gewoon dezelfde auto, dus duidelijk wordt er niks aan gedaan. 

Het is ook pure luiheid, want 20m verder zijn parkeerplaatsen waar meestal vrije plekken zijn, en 100m verder is een plein waar altijd vrije plekken zijn. Maar als fietser moet je maar eens de baan oprijden, dan ben jij plots de hindernis.
[k8bz857] (score 25, diepte 1) Er is een goeie reden waarom men geen parkeerplaatsen voor de grootte van jeeps voorziet: omdat die gewoon niet in stad horen.
[k8c5elc] (score 25, diepte 1) Iets met lichten bij slecht weer
Accordeonrijden aan verkeerslichten

Je "park anywhere-button" was hilarisch by the way!
[k8cek61] (score 23, diepte 2) Wij hebben hier dubbele ronde punten met een enkele afslag. Wie dat dat verzonnen heeft was waarschijnlijk zat. Elke keer miserie.
[k8c34vu] (score 22, diepte 0) 1/4e op het fietspad gaat er echt over. Hoe vaak ik mensen zie die op een fietspad gaan staan om de auto's wat minder te hinderen ipv gewoon op de rijbaan (vaak mag dat op die plaats wel). Fietsers moeten dan af en op een hoge borduur om de auto te ontwijken. 

Ooit als fietser iets van gezegd om de volle laag te krijgen dat er toch nog plaats was een ik kalm aan moet doen. De vrouw stond daar gewoon met het raam open te lammeren met een voetganger die net niet op het fietspad stond.
[k8c3rzg] (score 22, diepte 0) > Daarmee zijn we de slechtste leerling van Europa.

Sorry, maar dit is bullshit. Ik woon in het zuiden van Frankrijk en ik kan je vertellen, Belgen parkeren zeer beschaafd als je dat vergelijkt met de toestanden die ik hier soms zie.

Gearceerde lijnen in het midden van de weg? Daar rijdt toch nooit iemand over -> parkeerplaats.

Volledig lege parkeerstrook rechts van een fietsstrook? Welke mongool gebruikt er nu een fiets? -> parkeerplaats

Er rijdt toch nooit iemand over het midden van een rond punt -> parkeerplaats

Een borduur die twee rijvakken van elkaar scheidt, daar rijdt nooit iemand over -> parkeerplaats

Zo lang we allemaal aan een kant van een straat parkeren kan er toch nog altijd volk doorrijden -> parkeerplaats

Ik zie die toestanden elke dag. En dan bedoel ik niet een van die voorbeelden, neen, verschillende voorbeelden. Elke dag. Die laatste zeker, de straten rondom ons appartement zijn een wirwar van mensen die zich maar eendert waar parkeren.

Misschien zijn we officieel de slechtste van de klas in Europa, omdat Belgen toegeven dat ze soms de regels aan hun laars lappen. De mensen hier denken dat ze niet eens iets verkeerd doen.
[k8c754b] (score 22, diepte 1) Het verkeer/rijden is ook gewoon te complex geworden voor de gemiddelde mens. Die reddingsstrook is daar een goed voorbeeld van. 

Een nieuwe regel, men zet voor een paar maand sensibiliseringsborden en dan is't hopen dat iedereen (buitenlanders incl.) het blijft toepassen. Ze zetten mss beter permanente borden:

* De reddingstrook
* Niet in't midden plakken, zot
* Wees geen stinker, gebruik je pinker

De burger heeft een plicht om zichzelf te informeren, maar men moet ook realistisch zijn over de haalbaarheid daarvan in een samenleving die leidt onder overinformatie.

Hetzelfde met het wegnemen van 70 km/u borden in een land dat gesplitst is in verschillende verkeersregelregio's.
Ik vind mezelf een goede chauffeur, maar ik moet ook soms denken "Fuck, is dat hier nu 70 of heb ik een bord van 50 gemist? Afremmen voor die flitspaal dan maar."
[k8c16pz] (score 21, diepte 3) Ik geil niet op het frustreren van anderen
[k8c6e7c] (score 19, diepte 1) Omg inderdaad, ronde punten met twee rijvakken. Niemand gebruikt deze zoals het hoort. Associale schrikschijters allemaal
[k8bznk9] (score 17, diepte 2) Precies. Ik gruw ervan. Als ik een paard koop, verwacht ik toch ook niet van de maatschappij dat zij moeten opdraaien voor de stalling? Als er niet genoeg parkeerplaats is, huur/koop je een garage. Dat is toch zo logisch als iets??
[k8bz67e] (score 17, diepte 1) Middenvakplakken en de gevaarlijke toestanden van vrachtwagens die elkaar inhalen bij regenweer moeten aangepakt worden.

Parkeerregels ook als ze fietspaden blokkeren. Dat is immens gevaarlijk
[k8c9lqf] (score 17, diepte 1) - Voor een garagepoort parkeren om vlug efkes binnen en buiten te gaan in de winkel.

- Aan de luchtkraan/pomp van tankstation parkeren om vlug efkes de bloemenwinkel binnen te gaan. Ik spreek over een tankstation hier in de binnenstad. In worst case blokkeren ze zelfs de volledige uitgang omdat het echt een piepklein tankstationnetje met 2 pompen is. 


Het zijn bijna *ALTIJD* "oude blanke venten"
[k8c2hvh] (score 16, diepte 0) Deel van het probleem is toch het gedoogbeleid. Vergeet je een parkeerticket te nemen, dan volgt vaak een boete. Dat brengt geld op voor de gemeente, die er dan ook privebedrijven voor inschakelt. Maar foutparkeerders worden zelden aangepakt, hun gedrag blijft zonder gevolg.
[k8byypu] (score 15, diepte 5) Profficiat, je het nu een plaats gevonden om te parkeren die niet op het voetpad is.  Heb je nog een ander uitvlucht?
[k8c6z4c] (score 15, diepte 3 OP) Dus jij koopt een auto die te groot is om ergens te kunnen staan en je noemt hem dom?
[k8c5gox] (score 15, diepte 3) Ik heb een huis verbouwd in centrum Leuven. Ik heb daar elke keer dat het nodig was voor mijn aannemer 4 parkeerplaatsen voor aangevraagd en met verbodsborden afgezet. Dat moet op voorhand en kost geld, maar het is wel de correcte manier om sociaal met mijn buren om te gaan. 

U gewoon parkeren en dan wat kegeltjes zetten is belachelijk, mogelijk gevaarlijk en enorm asociaal. Ge moest u schamen, kleuter.
[k8c2wfb] (score 14, diepte 1) mijn redenering voor die mannen is: Als je het als foutparkeerder veilig genoeg vind om mensen via de rijweg rond te laten lopen is het ook veilig genoeg om je auto gewoon op de rijweg te parkeren.
[k8c3xua] (score 14, diepte 0) Heb onlangs voor de eerste keer aggressief getoeterd in mijn leven. Ik reed met de speed pedelec op een tweerichtingsfietspad en na een bocht stond er een cammionette doodleuk volledig op het fietspad. Die kerel zat wat te chillen achter zijn stuur.
[k8bu678] (score 13, diepte 0) Voor dat iemand zegt: "[ik niet](https://consumentenpsycholoog.nl/95-van-de-mensen-rijdt-beter-dan-gemiddeld-zelfoverschatting-in-optima-forma/)".
[k8c5zq8] (score 13, diepte 2) In het Leuvense wel. Heb gelijkaardige situatie gehad, persoon eerst aangesproken maar die zei me vlakaf geen goesting te hebben om te verplaatsen. Halfuur later lekkere boete dan maar.

Heb ook benadrukt bij politie dat ik met de buggy over de weg moet, en dat dit niet aanvaardbaar is. Die vroegen mij trouwens niet mijn naam. Gewoon nummerplaat en adres van overtreder.

Sindsdien is voetpad altijd vrij.
[k8ck2ur] (score 13, diepte 3) Ideal zou zijn als ze de lijnen zouden schilderen zoals bij de [turborotondes](https://wikipedia.org/wiki/turborotonde).

In een ideale wereld zou iedereen ook rijden alsof ze op zo een turbo rotonde rijden, maar dat vereist natuurlijk wel dat iedereen beetje rustig en hoffelijk rijdt. Verbieden van rechts in te halen op een rotonde zou al veel doen denk ik, zodat je tenminste van het binnen vak geen stunten moet uithalen om niet vast te zitten of uit schrik dat anderen je in je zij rijden.
[k8c6rka] (score 12, diepte 3 OP) Haha dat zou ik moeten afprinten "Sorry voor de schade, u stond nu eenmaal fout geparkeerd". Dan zitten ze 10 minuten rond hun auto te loeren.
[k8copnm] (score 12, diepte 1) Ik ben vandaag langs 8 politieagenten gelopen die op het gemakske aan het kletsen waren terwijl er 20m verder een auto op het fietspad stond. De bestuurder was daar natuurlijk in fout, maar als de politie die man daar niet eens op aanspreekt...
[k8ch188] (score 12, diepte 1 OP) https://www.demorgen.be/nieuws/voornaamste-oorzaak-vlaamse-fietsdoden-autobestuurders-die-geen-voorrang-verlenen~bec16904/
[k8c39ql] (score 11, diepte 1) Als je het artikel leest gaat het op het (onterecht) stilstaan/ parkeren op fietspaden en gehandicapte plaatsen. Daar kan ik zonder te pinken echt wel volmondig op zeggen dat ik dat niet doe.
[k8byh0p] (score 11, diepte 3) Waar staan bussen, vrachtwagens of mobil homes dan?
[k8bx7r8] (score 10, diepte 2) 'T is niet dat ik denk dat ik goed rij, ik denk vooral dat er zo veel zijn die slechter rijden.
[k8c94v4] (score 10, diepte 4) "neeeeee iedereen moet bijdragen aan de keuzes die ik maak, waarom moet ik instaan voor de gevolgen van mijn acties?"

Zo frustrerend, zo'n mensen. Zie ook vaak van die mensen die een Dodge RAM kopen en dan precies pas achteraf beseffen dat hun oprit te klein is. De oplossing is voor hen dan natuurlijk: half op't fietspad gaan staan, waarom niet hé.
[k8bwg9i] (score 10, diepte 0) There aren't real consequences anyway.
[k8ceqhs] (score 10, diepte 2) Als op vakantie gaan in bv Duitsland, kunnen Belgen toch een reddingsstrook vormen. Waarom lukt dat dan hier niet?
[k8bup47] (score 9, diepte 1) Ik nog niet
[k8c8n1c] (score 9, diepte 3) >De politie stond erbij en keek ernaar

 Ze moeten je niet aanspreken. Ze kunnen je gewoon opschrijven en verder gaan.
[k8c718l] (score 9, diepte 1) >bestelwagen kan ik niet anders

Om te laden en lossen moet je ook niet parkeren. Dan mag je stilstaan.
[k8c7ygv] (score 9, diepte 4) Yes gewoon lokaal nummer, dit is geen noodgeval
[k8d14dg] (score 9, diepte 3) > Hoe moeten die ronde punten dan gebruikt worden?

bij het opgaan/oprijden, de buitenbaan is voor 1e afslag. Alle andere afslagen = ga naar de binnenbaan. Als de aanvoer uit twee rijstroken bestaat, de linkse is voor de binnenbaan en de rechtse voor de buitenbaan. Je kan van binnenbaan naar de buitenbaan gaan als je de afslag wilt nemen. In theorie zou jouw weg vrij moeten zijn en hoef je niet echt op te letten. 

Het verkeer op de rond punt heeft uiteraard voorrang, ongeacht de auto op de binnen- en buitenbaan. 

Maar ja, ik ga akkoord met /u/frietchinees69 , het wordt heel erg verkeerd gebruikt waardoor men op zulke rotondes heel erg goed moeten uitkijken. Ik heb weet van zo'n rotonde dat regelmatig aanrijdingen gekend heeft.
[k8cfhvi] (score 9, diepte 2) >Om bij tankstations te blijven: mongolen die stoppen aan de eerste pomp ipv door te rijden tot de laatste pomp zodat iedereen op hen mag wachten.

Or the really considerate people that finish filling up and then instead of driving to the parking, keep their car at the pump while they run inside for some snacks.
[k8bzeex] (score 8, diepte 3) Ik vind het altijd grappig dat we iemand iets dom zien doen op de weg en onmiddelijk denken dat de "gemiddelde" bestuurder niet kan rijden..... terwijl we wel ondertussen 50 andere auto's gepasseerd zijn die gewoon netjes aan het rijden waren.
[k8bvhon] (score 8, diepte 1) Dan zoek je een plaats verder op of plaats het in een garage.  Wat een dom uitvlucht.
[k8bvyf1] (score 8, diepte 1) Wij werken niet meer in stadskernen (aannemer) tenzij tegen een serieuze meerprijs, behalve voor men eigen vastgoed waar ik id garage kan parkeren.

Blijft verbazend om te zien hoeveel meer sommige stadsbewoners betalen zonder verpinken.
[k8c66n7] (score 8, diepte 3) Over paarden gesproken: er zijn hondenpoepzakjes, maar dat geldt niet voor paardenstront op trotoirs/fiestpaden/straten (vooral in landelijkere gemeentes), nochtans probeer zoiets te ontwijken.
[k8bz362] (score 8, diepte 1) Verkeerd parkeren (half op de stoep etc.) kan juist voor gevaarlijke situaties zorgen wanneer een fietser uit moet wijken naar het midden van de rijbaan, of een kind dat rond de auto moet stappen door op de weg te stappen.

Natuurlijk zijn de andere zaken even belangrijk om voor te beboeten. Ik ben nog steeds van mening dat er standaard een blaastestmachine in iedere auto moet zitten + blackbox die alles registreerd en doorcommuniceerd bij opvallend gedrag.
[k8c44vp] (score 8, diepte 1) Wat maakt het überhaupt uit of we de slechtste leerling zijn van europa? Dit is iets wat we onszelf aandoen en we moeten zelf verbeteren. Hoe andere landen dit doen is hun zaak.
[k8c6moz] (score 8, diepte 2) Ja. Alle speed pedelecs hebben dat standaard denk ik. 

Op de mijne stond die allesinds standaard erop. Kheb er zelf nog een gewone bel laten opzetten omdat een toeter vaak overkill is, zeker in dorspcentra
[k8clpv0] (score 8, diepte 3) Omdat de kudde hier niet leidt.
[k8bz0dd] (score 7, diepte 3) >Zeker? Ik woon er ondertussen al 15 jaar en er is niets gedaan aan het verbeteren van de situatie, slechter nog, ze nemen steeds meer parkeerplaatsen weg, waardoor het onhaalbaarder wordt.  
>  
>Ik weet dat ik geen alleenrecht heb op openbaar domein, maar wat moet ik anders.

een parkeerplaats huren of verhuizen? Allez, ik weet het niet, maar als ik morgen een mobilhome koop, dan zorg ik ook dat ik parkeerplaats heb, of dat ik ga wonen waar ik parkeerplaats kan voorzien. En dan eis ik niet het openbaar domein op.   


Ik woon bewust niet in een grootstad, zodat ik dat parkeerprobleem niet heb. Maar ik werk wel in Brussel. En in het centrum van mijn stad (Ieper) heb ik altijd een parkeerplaats nét voor mijn deur. Dankzij de garage en de ligging van mijn woning waarvoor ik extra betaald heb :).
[k8c6t2a] (score 7, diepte 3) Mooi, maar in de praktijk is nog steeds alles voor en rond de auto gebouwd. We zijn aan het verbeteren maar we hebben nog een LANGE weg te gaan voor we auto niet meer koning kunnen noemen. 

Historische centrums in grote steden zijn meestal uitzonderingen.
[k8csxo7] (score 7, diepte 5) Deze dicsussie hebben we al gehad.
[k8c9aie] (score 7, diepte 4) >Ik heb ook een bel op de mijne gezet, maar dan vooral omdat ik merkte dat andere fietsers (en voetgangers op het fietspad\[1\]) beter op de bel reageren dan op een toeter.

Klopt. Mensen kijken niet om als je belt. Het geeft een duidelijke boodschap: "ik steek u van links voorbij, blijf recht rijden". 

Bij een toeter kijken mensen verbaasd om. Is eigenlijk enkel nuttig als je van heel ver wil waarschuwen.
[k8cxtih] (score 7, diepte 1) Niet remmen als er een voetganger oversteekt/wilt oversteken en half omver rijden, net voorgehad. Schrijnend  


Wat ik niet begrijp is dat het erger wordt als er file in de straat is. Niet willen stoppen voor voetgangers om dan een meter verder stil te staan. Waanzin hoe slecht Belgen rijden
[k8c598j] (score 7, diepte 0) De stad waar ik woon heeft net de heraanleg van een straat afgewerkt. Er zijn wat minder parkeerplaatsen, maar wat meer groen. Een paar dagen na de opening zag ik een auto geparkeerd over het groen. Ik was er niet eens verbaasd over.
[k8cezzc] (score 7, diepte 1) Ja echt, stel u eens voor dat een fietser onder uw auto zou rijden, dat kan nog eens schade aan uw chassis opleveren!
[k8bww25] (score 6, diepte 1) Dat klinkt niet leuk maar je hebt geen alleenrecht op het openbaar domein. Er zijn best andere mogelijkheden.
[k8bzokb] (score 6, diepte 7) Jouw manier van werken is de reden waarom veel aannemers al niet meer in een stad willen komen, zélfs al zorg je als verbouwer voor een tijdelijk parkeerverbod. Die willen niet elke keer als ze toekomen 10 minuten moeten wachten en bellen (zeker niet omdat de beller niet altijd Nederlands kan)

Dus ja, het is wél een moeite én een extra kost als je dan toch iemand vindt die dat wél nog wil doen.
[k8ccup4] (score 6, diepte 4) “Ja maar paardenstront is niet vies want die eten gras en dat spoelt weg als het regent… “ of zoiets 
Fuckers vinden zich gewoon beter als een ander vanop hun paard. 
Een fietspad volgescheten met paardenstront gaat toch geen enkele fietser appreciëren.
[k8c3r2t] (score 6, diepte 2) Tot ze een briefje vinden met "sorry voor de schade" 😁
[k8c0clp] (score 6, diepte 1) Whataboutisme... We kunnen ook gewoon alle overtredingen strenger gaan aanpakken.

Wat ik me soms afvraag is of het niet financiëel interessant dat elke politiezone een aantal mensen aanneemt die enkel verantwoordelijk zijn voor verkeersovertredingen: foutparkeerders waar parkeerwachters niks aan kunnen doen, gsm achter het stuur, fietsers met hoofdtelefoons of gsm, richtingsaanwijzers niet gebruiken,... Laat die mensen elke dag gewoon rondrijden en iedereen die ze betrappen verbaliseren. Die betalen zichzelf toch gewoon terug met de opbrengsten van boetes?
[k8bz1i1] (score 6, diepte 0) België: ordent infrastructuur overal om auto minder aantrekkelijk te maken als vervoermiddel, minder parking voorzien, smallere banen, aparte busstrook
Also België: bedrijfswagens voor iedereen, minder geld voor openbaar vervoer

Also also België: allez mannekes leert is parkeren of pakt de bus eh
[k8c42eb] (score 6, diepte 1) 1/4, amai dat is nog vriendelijk. In mijn ervaring laten ze 1/8tste over.
[k8c4e0j] (score 6, diepte 2) Ik wou enkel commentaar geven op die zin. Of Belgen het al dan niet beter kunnen doen dat is een andere discussie. Ik vond het gewoon lachwekkend dat iemand impliceerde dat Belgen de ergste parkeergewoonten uit Europa hebben.
[k8cigof] (score 6, diepte 2) Hoe moeten die ronde punten dan gebruikt worden? Mijn inziens kunnen ze niet op een veilige manier gebruikt worden.
(131 reacties met lagere score weggelaten)

