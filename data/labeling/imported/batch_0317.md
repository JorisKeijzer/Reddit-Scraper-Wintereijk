# Label-batch batch_0317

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
Schrijf het resultaat naar `batch_0317.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 42bavx, yzpx39, q81vw4, nns0k9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 42bavx ===
SUBREDDIT: r/weddingplanning
DATUM: 2016-01-23  SCORE: 55  REACTIES: 39
TITEL: Found the perfect dress. Possibly these earrings. Looking for necklace and shoe advice.
POST (source_id=post):
Dress and earrings here: http://imgur.com/a/N8hd3

For shoes I am thinking flats cuz I am 6'0" and the dress would be too short. Where do ladies with 11+ feet go to find wedding shoes?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cz915lb] (score 15, diepte 0) [Clarks had these <1" flats](http://www.clarksusa.com/us/womens/womens-view-all/womens-flats/Alitay-Susan-White-Leather/p/26115023) that are quite pretty and very re-wearable after a wedding.  They have up to a size twelve and carry different widths.
[cz933y5] (score 9, diepte 0) You look great! If you go with those earrings, I don't think you would need a necklace.
[cz916ee] (score 8, diepte 1 OP) Thanks. FH actually picked out the earrings. He's got great taste in shiny things :]
[cz8zo5w] (score 7, diepte 0) I am wearing Bloch patent leather ballet flats. They run big. They are narrow though, so peobably will mot work for wide feet. I ended up with 9.5, and I usually wear 10 for heels and 10.5 or 11 AA for running shoes. I think they came in 11 or even 11.5.
[cz94txk] (score 6, diepte 1 OP) oooooo. I'm a sucker for comfy cute shoes (clarks/born etc).
[cz915um] (score 5, diepte 1 OP) I would have never even THOUGHT of target. Thanks!!
[cz93nws] (score 4, diepte 0) Have you checked out 6pm for shoes? You can filter for flats and shoes around your size.

If you don't like anything on the site, at least you can see some brands that have your size in range (just quickly, I see Born, Nine West, Clarks, Anne Klein, Kate Spade, etc.), granted, some of those only seem to go up to 11 (example: http://www.6pm.com/coach-florabelle-chalk-washed-tumbled-leather)
[cz8zom1] (score 3, diepte 0) I am super short but wear heels because they help my posture- but you look GREAT! My friend has a size eleven shoes and I *think* she ordered some flats off Target.
[cz904p9] (score 3, diepte 0) You look amazing! I love that dress and earrings combination. I'm sorry I don't know anything about shoes, but just had to tell you that.
[cz91l4r] (score 3, diepte 1) I second the recommendation on these shoes!  They are super comfortable and I am about 98% sure that they will be the shoes I wear on my wedding day.
[cz92tp8] (score 3, diepte 0) Those earrings are awesome! They fit perfectly with your dress!
[cz93uu0] (score 3, diepte 0) You could also consider Zappos. I LOVE them. So many options (you can filter by size too) and FREE shipping paired with a *fantastic* return policy (365 days, what?!). So you could buy a few pairs and return the ones you don't like.
[cz94r5b] (score 3, diepte 0) You look gorgeous! I'm six foot too and having a hard time finding shoes I like in big sizes that would go with my dress. I love what you picked. Those earrings are awesome. 

Dang girl, you're going to take everyone's breath away on your big day.
[cz915b4] (score 2, diepte 1 OP) I'll have to check em out. I surprisingly don't have wide feet. Just long. Thanks!
[cz90p9w] (score 2, diepte 0) Oka-b.com has really cute flats that go up to 11.  As a woman with similarly large feet,  I understand your pain.
[cz916uw] (score 2, diepte 1 OP) Girrrrl, the struggle is real.  Very, very real.
[cz99w9a] (score 2, diepte 2) And if you wanted a little sparkle, you could add some rhinestone shoe clips.
[cz92qpm] (score 2, diepte 0) Offbeat Bride could help!
http://offbeatbride.com/tag/larger-size-shoes
[cz94ynp] (score 2, diepte 1 OP) This is a phenomenal idea. I like me some zazz.
[cz9571r] (score 2, diepte 2) It's a helluva lot easier to find a comfy ugly shoe, lol.
[cz94nah] (score 2, diepte 0) I just came here to say how absolutely stunning you look!
[cz94wh8] (score 2, diepte 1 OP) Tall girl problems. Thanks.  Hopefully with all these suggestions we will both find something awesome for our big days :D
[cz974wl] (score 2, diepte 0) I'm a size 12 and I shoe shop at Nordstrom Rack. Lots of cute stuff!
[czb7qwz] (score 2, diepte 1 OP) Oh wow. Thanks. You're the second to suggest just rocking the earrings. Guy at the jewelry counter at Saks said the same thing when he saw the pic, which blew my mind because you'd think he'd at least be trying to sell me something.
[cz99yrp] (score 2, diepte 0) You look amazing! I just adore that dress! 
I think with that stunning neckline and large earrings I was picturing a simple drop necklace like [this](https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcQ21MAtHRBc_BGOP4ZbVDPtSIun99vrVQNZ7XayU_W32xiVKoQa3g).  
Or something that will compliment the earrings, but also draw attention to the cut of the neckline.   

As for shoes, I personally got my shoes at a store where I normally shop, they were very comfortable gold flats that I rewear now
[cz9bhwc] (score 2, diepte 0) +1 for Nordstrom rack. I personally just ordered my wedding shoes from Long Tall Sally (Barefoot Tess.) they always have comfy ballet flats and right now quite a few colors are on sale.
[cz9hghs] (score 2, diepte 0) LOVE your dress and earrings!! With your hair up like that they looks amazing.
[cz9m3vn] (score 2, diepte 0) Where did you get your dress??? It is so stunning and exactly the style I'm looking for!!
[cz9n8kf] (score 2, diepte 0) I'm planning on Kate Spade Glitter Keds. They are amazing!
[cz99xxc] (score 1, diepte 2) Srsly, this has been my latest wedding dilemma.
[cz90qkm] (score 1, diepte 0) I bought Tieks which come in a lot of fun colors and are very comfortable flats. 
I had also looked at Shoes of Prey, which is a site that you design your own shoes and they make them for you.
[czb7lv8] (score 1, diepte 3 OP) TIL... what shoeclips are.
[cz91qtd] (score 1, diepte 0) I'm wearing [these.](http://www.davidsbridal.com/Product_pink-paradox-london-peep-toe-flat-waterlilly) I got them at Nordstrom's, but I can only find them at David's Bridal now. I've also had surprisingly good luck at Payless.
[cz93yp3] (score 1, diepte 0) I had something very similar to these
https://www.etsy.com/listing/245010124/pearl-flats-shoes-ivory-ballet-flats?ga_order=most_relevant&ga_search_type=all&ga_view_type=gallery&ga_search_query=pearl%20flats&ref=sr_gallery_8
[cz943xa] (score 1, diepte 0) I had such issues finding a good fit in flats for wedding shoes. What I ended up doing was finding a neutral colored pump (it's less than an inch heel) that was SO comfy and easy to walk in (as someone who literally has never worn heels in her life!) and paying someone on etsy to transform them for me.
[cz94trj] (score 1, diepte 0) Love those earrings with the dress!
[cz97tu0] (score 1, diepte 0) I'm still looking for low wedding shoes so I feel ya there, as far as a necklace goes though, if I were you, I wouldn't wear one. You have the  most stunning neck and collar bones, so graceful looking, I feel the neckline of your dress and the drop earrings perfectly show that off. I think a necklace would detract, but that is just me.
[cz99rvw] (score 1, diepte 0) That is a gorgeous dress! It is so perfect on you! 
I would recommend simple jewelry, you don't want to subtract from the dress. Maybe a simple pendant necklace.
[cza8n5q] (score 1, diepte 1 OP) Thanks! Got it at wendy's bridal. Designer is Mori Lee http://www.morilee.com/bridals/julietta/3177

=== THREAD yzpx39 ===
SUBREDDIT: r/weddingplanning
DATUM: 2022-11-20  SCORE: 25  REACTIES: 39
TITEL: Finding wedding shoes with plantar fasciitis sucks
POST (source_id=post):
I’ve got the floor-length gown of my dreams! It’s white lace over champagne fabric, trumpet cut, with the most gorgeous train I’ve ever seen. I love the dress and everything about it, but I’m having a really hard time finding the right shoes to go with it because I can’t stand in most dress shoes for more than an hour, and all the orthopedic ones that I’m finding look like shoes that my great grandmother would wear. The only cute, orthopedic pumps I am able to find are in black. Nothing in my wedding is black- it’s a spring wedding with soft pinks and terracotta colors! I also found some cute grey booties, but once again, does not match. 

Also, don’t get me wrong, I wear the grandma shoes most days without complaint, but I don’t want people staring at my feet for how out of place they look when I just spent so much money on this gorgeous dress. 

So far, the only shoes that I’ve found that I like don’t come in a color that works with our wedding colors. Any ideas on what to try next? I’ll also gladly take reassurance that people won’t be looking at my feet.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ix1e1iv] (score 36, diepte 0) I understand foot problems for sure!!! By 18, I had horrible arthritis in my toes and have had 3 foot surgeries. Heels and flip flops are a thing in the past for me!

In the nicest way possible, you're overthinking how much people are going to see your feet and/or care about the shoes you're wearing. I personally LOVE Vans and that's the shoe theme we are going with for ourselves and the wedding party. If you're into shoes like that, which can be customized and be both fancy and fashionable, I'm sure you can find some great inserts as well. The Birkenstock ones are like $20 on Amazon and have done me well!
[ix1i083] (score 18, diepte 0) My mom has plantar fasciitis and she likes this brand [https://www.vionicshoes.com/women.html?colorfamily=480](https://www.vionicshoes.com/women.html?colorfamily=480)

Nothing super wedding-y but a place to start!
[ix1hwq0] (score 16, diepte 0) With a floor length gowns people won’t see your shoes at all! Wear your orthopaedic shoes if you want :)

A good option I’ve found is Naturalizer if you’d still like something a bit more special
[ix1jf70] (score 7, diepte 0) I have plantar facsiitis as well and my wedding shoes were burgundy satin flats from Naturalizer. I still wear them when I dress up. Very cute, comfortable, and I wasn't crying from foot pain at the end of the night. Rockport has some lovely dress flats, too.
[ix1et0m] (score 6, diepte 1 OP) This is really nice to hear! I am totally overthinking it, and you’re right that people probably aren’t going to be looking at my feet. 

Thank you!

Edit to add: sorry to hear about the arthritis and surgeries, that sounds very unfun.
[ix1imwc] (score 6, diepte 0) I bought the comfiest wedge pumps I can find, and  I’m going to cover them with satin/chiffon/appliqués. 

I feel like it would be possible to get a pair of black pumps, paint them and add a pretty bridal shoe clip from Etsy.
[ix1lc2p] (score 4, diepte 0) I have PF too! My mom has begged me to wear heels for months but I would literally be limping within an hour. Some shoes I have found and loved though (maybe paired with extra support from an insert?) 

Badgley Mischka jewel flats - these are flats that are still really wedding like, and what I ended up going with

Betsey Johnson Grant Sandals - I have only seen these in green or a light pink (which I own) and they are very comfortable, and have a low heel. I wore them for a wedding and wasn’t in any extra pain the next day. The Mari sandals come in ivory or silver and they are a little higher but I haven’t tried those.
[ix1yxbf] (score 3, diepte 1) I was about to write this same comment lol - my mom is obsessed with her Vionic shoes! I feel like the sandals would work in a pinch for a spring wedding.
[ix1z6xo] (score 3, diepte 1) Ok yes!! I commented before seeing this one. Vionics are my hero.
[ix1z4al] (score 3, diepte 0) Vionic!!! I wear viconics for sneakers, heels, boots, slippers! 

The extra support requires some practice (wear a pair a few hours a day), but good gracious these shoes changed my life.
[ix21uut] (score 3, diepte 0) Angelus leather paint!  I've painted pumps and Birkenstocks it's very durable and long lasting.  (Follow manufacturer's instructions.)
[ix2f5r4] (score 3, diepte 0) Ballroom shoes! That’s what I’m planning on wearing. 

https://www.angelanuran.com

I got two pairs a few years ago to wear to weddings and I’m going in for another pair for my own wedding! They can be dyed, accessorized, and the designer was a ballroom dancer for years. They’re padded comfy, and I last in the all night with heavy dancing.
[ix2iu38] (score 3, diepte 0) Hi friend, disabled bride with EDS here. I’m wearing hiking boots ☺️
[ix1heh6] (score 2, diepte 0) I have the same issue! I bought low heels for the ceremony/photos, and found beautiful flats for the reception (my feet were done by the time I changed). I was very comfortable all night!
[ix2dq1n] (score 2, diepte 1) I wore Clarks wedges for my wedding! They’re super comfy and are my go to dressy shoe now. The link I have is old and broken but they’re called “CLARKS Women's Maritsa Janna Wedge Sandal, Blush Leather”
[ix2yacw] (score 2, diepte 1) Was also thinking this! Agreed no super wedding-y but they do have nude shoes with a heel :)
[ix2kbln] (score 2, diepte 1) This!  There are also tons of artists on Etsy who customize shoes with paint, sequins, glitter, embroidery, beads, appliques, etc.  The most common ones are Vans and Converse, but I imagine someone somewhere would be able to customize some comfy flats or sandals for you, or maybe some kitten heels if you feel like getting crazy.  (Not making fun, I have plantar fasciitis, too, along with gout.  My husband and I eloped and I wore glitter sneakers on our adventure hike and sandals for the ceremony.)
[ix1kelp] (score 2, diepte 0) I wore lace high-tops for my entire wedding. The only time people saw them is when I showed them off and when I had my dress in my arms as I was hiking up a mountain for portraits. 
It’s not worth the discomfort. Happy feet make the day.
[ix1qcbn] (score 2, diepte 0) People really won’t see your shoes very much because of the floor length gown. 

What about some jazzy sneakers? Maybe like these? https://birdies.com/products/cardinal-lace-up-sneakers-gold-leather?variant=39661026771024

Or if not sneakers - Birdies makes a lot of comfortable flats as well. I actually bought some for getting ready in. They have a whole bridal section: https://birdies.com/collections/bridal-shoes
[ix6p4hu] (score 1, diepte 2) I've had to have my fair share of wake up calls while planning as well! It's easy to get so caught up that one tiny thing becomes one huge thing. Enjoy the process and have fun with it! You're planning a party and that should be fun!
[ix1lesl] (score 1, diepte 1) They do have very cute shoes!
[ix1lcfg] (score 1, diepte 0) If the dress is floor length are people even going to be able to see them? I have never once looked at a bride’s shoes and am personally wearing docs because I want to be comfy. Do what’s going to feel good!
[ix1rzeh] (score 1, diepte 0) I’m so picky about shoes and I love Clarks!
[ix220l1] (score 1, diepte 0) I can assure you, that unless you are doing a garter toss, there is little to no chance that anyone other than you, your bridesmaids and your husband will see your shoes (unless you have a short dress).  Like the only time my shoes were exposed at my wedding were when I was getting dressed and the photographer was taking pictures of me putting my shoes on, and at the end of the wedding while I was running around trying to clean stuff up and had to hike up my dress to move easier. (it was thoroughly undignified but the only way to keep my dress out of mud since there was a puddle between the bridal suite and reception area.)  Same for my friend, she just got married, the only time anyone saw her shoes were when we were getting dressed and during the garter toss.


If you are doing a garter toss and really do want something that matches your color scheme, get an inexpensive, but cute pair of shoes that you can switch to for it (and maybe your photos if you want those pictures), then switch out after and just wear the black ones the rest of the time.  Also, I don't think you'd even need to change out necessarily.  No one is going to be looking at the shoes going "They really should have been in terracotta".  I promise you, people will just be looking at you as a whole and your lovely dress.
[ix246sj] (score 1, diepte 0) Girl, same. We’ll be in a national forest, so I get the pleasure of trying to find supportive, waterproof, and wide shoes to go under my dress 🤦🏻‍♀️
[ix2ayly] (score 1, diepte 0) not knowing exactly what triggers your PF these might not work but, what about something like this:

[https://www.6pm.com/p/vionic-emmy-cream/product/9662655/color/1892](https://www.6pm.com/p/vionic-emmy-cream/product/9662655/color/1892)

[https://www.6pm.com/p/vionic-alondra-cream/product/9620770/color/1892](https://www.6pm.com/p/vionic-alondra-cream/product/9620770/color/1892)

or

[https://www.orthoticshop.com/ros-hommerson-lacey-womens-dress-heel.html?color=White+Print&varid=272990](https://www.orthoticshop.com/ros-hommerson-lacey-womens-dress-heel.html?color=White+Print&varid=272990)

[https://www.orthoticshop.com/ros-hommerson-sasha-womens-pump.html?color=Nude+Chmpgne&varid=150789](https://www.orthoticshop.com/ros-hommerson-sasha-womens-pump.html?color=Nude+Chmpgne&varid=150789)

&#x200B;

fwiw I’m wearing sparkly sneakers (Sidny by Betsey Johnson) to avoid killing my feet, so if you’re okay with that it’s an option too! I have a big floor length gown so I’m not worried about anyone seeing my feet Tbh.
[ix38q5j] (score 1, diepte 0) Check out the Aussie brand Bared. They’re designed by a podiatrist.
[ix3iqa5] (score 1, diepte 1) Second vote for Bared footwear! And Frankie4 Footwear are another great Aussie brand to have a peek at too. I own shoes from both.
Bared in particular have quite a few white/gold/silver flats and low heels that might work.

*Edit: I'm wearing some light tan Bared heels for my ceremony (their Hoopoe style is legitimately the only pair of heels I've been able to adjust enough for my super narrow feet) and I've bought some gold metallic patterned Rollies (lace up brogues) for the reception. Rollies could be worth a look too!
[ix39857] (score 1, diepte 0) Key thing you said about your dress: floor length. No one will be able to see your feet, so wear comfy shoes! 

I plan to wear Chacos, Converse, or something equally comfortable because I don’t see the point of being miserable wearing heels when no one will see my feet. (Even if I ended up in a short dress, I’d wear Converse or something similar.)
[ix3ejxt] (score 1, diepte 0) I have plantar fasciitis too, it suuucckss. Have you looked at Dr Scholl’s shoe line? I just bought a super cute black leather pair of boots on clearance at DSW. I was confused why they were so comfortable until I looked at the sole and saw the name. They may have something! Otherwise someone else mentioned Vans and they always have cute sneaker options (just got l light beige suede high tops not too long ago) if you can’t wear heels then don’t! Or just wear them for the ceremony & change into sneakers
[ix3i8j6] (score 1, diepte 0) Couple of thoughts: First of all, nobody does really notice your footwear much with a long dress unless you make a point to have folks look at it. One thing you can do is wear a more stylish pair for photos and/or the ceremony and then switch into your orthos afterward if you still want to have a stylish shoe moment. By the reception especially nobody is going to think twice about your shoes. I would try to avoid the black and opt for something white to help camouflage the shoes a little so they don’t stick out by contrasting the dress. I’ve looked through the links people have shared here and I’ve found a few pairs I think would be cute! Or as others have suggested, embrace sneakers and do a cute pair of vans or something like that. And lastly I know you didn’t post looking for input on the plantar fasc but I suffered for years and then was able to finally kick it by looking up stretches and using [this brace](https://www.amazon.com/ACE-Fasciitis-Americas-Satisfaction-Guarantee/dp/B005YU8XLO/ref=asc_df_B005YU8XLO/?tag=hyprod-20&linkCode=df0&hvadid=309722106657&hvpos=&hvnetw=g&hvrand=10827086273663980546&hvpone=&hvptwo=&hvqmt=&hvdev=m&hvdvcmdl=&hvlocint=&hvlocphy=9002004&hvtargid=pla-425664172061&psc=1&tag=&ref=&adgrpid=60862488719&hvpone=&hvptwo=&hvadid=309722106657&hvpos=&hvnetw=g&hvrand=10827086273663980546&hvqmt=&hvdev=m&hvdvcmdl=&hvlocint=&hvlocphy=9002004&hvtargid=pla-425664172061) at night every night for at least a month, then again I break it out whenever I feel plantar fasciitis starting to creep back in. Hope this helps!
[ix3z4xg] (score 1, diepte 0) I also have bad PF and just got married last week!

I wore the Naturalizer Vera Dress Sandals in gold. Here is the link to the white ones: https://www.naturalizer.com/product/womens-vera-dress-sandal-3019511/white-leather-ec0235773?currency=USD&partnerid=PPC&utm_source=Google&utm_medium=CPC&utm_campaign=Performance+Max+-+All&utm_term=&utm_content=p_max&utm_name=3019511-EC0235773-9.0W&gclid=Cj0KCQiAveebBhD_ARIsAFaAvrEd_bGAafeKHArKhEIgCBx405qqR-LKbg1til3wR1hH4tkKThngfEgaAp7IEALw_wcB&gclsrc=aw.ds

Later I changed into the Vionic Jodie Sandals in Champagne.

I also brought lidocaine foot numbing spray but didn't even use it!
[ix41yv2] (score 1, diepte 0) Same problem here, I just found a cute pair of badgley Mischa’s for like 30 bucks I will wear for ceremony and then probably will be switching into naturalized or sketcher wedges, depending on how bad your PF is the sketchers have a memory foam that keeps my PF from flaring and still allows some limited cute footwear options.
[ix44rzk] (score 1, diepte 0) My wife got some adorable Kate spade sneakers. She’s not a heel type of gal for similar reasons
[ix4c0vm] (score 1, diepte 0) I’ve said this on another post. Check out laser treatment from a chiropractor. 6x over 3 weeks treatment and absolutely painless. Laser breaks up old blood and new blood comes in. Rinse and Repeat. I did this over 10 years ago and NO pain ever again!
[ix4syz1] (score 1, diepte 0) Are you able to wear platforms at all? I'm not super familiar with plantar fasciitis, but when my bunion pains were really bad pre-surgery and I wanted to wear a heel, I would look for thicker platforms with a mostly-flat footbed and good arch support. It got me the height I needed without putting pressure on the balls of my feet like an actual heel would.
[ix4upe1] (score 1, diepte 0) No one looks at your feet, I promise! 

I wore these shoes with my super elegant lace wedding gown. 

Hey Dude Women's Wendy Lace-Up Loafers Comfortable & Lightweight Ladies Shoes Multiple Sizes & Colors https://a.co/d/2GIDnTa
[ix5ixdp] (score 1, diepte 0) I have the same issue. I highly recommend you look into getting orthopedic insoles! Not the Scholl's kind from Walgreens, I'm talking from an orthopedic doctor. I've had mine almost 10 years and they've saved my feet so much. They slip into almost any shoe; I've worn them with flats, hiking boots, converse, running sneakers, the list goes on.
[ix5sq8f] (score 1, diepte 0) White combat boots with orthopedic inserts, maybe? They often have a bit of a heel if you need it and broken in boots are very comfy and roomy, especially with a good insert. I’m wearing them under my dress as I’m going to have an outdoor wedding in the woods.

=== THREAD q81vw4 ===
SUBREDDIT: r/Mommit
DATUM: 2021-10-14  SCORE: 8  REACTIES: 39
TITEL: 18 months suddenly walking on toes
POST (source_id=post):
My little girl started walking at 10 months. She is very steady on her feet and always walked on flat feet. Only since a week or 2 she started walking in her tipy toes. She will walk flat as well. But it shows she walks more on the tip of her toes? Is this normal or should I be worried?
Google isn't a great help because it goes straight into autism.

Edit she is 15 months not 18 months

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hgmeoy8] (score 19, diepte 0) Google always leads to autism for kids and cancer for adults. 

I wouldn’t worry about it at this point, especially if she also walks on flat feet. Maybe she just learned about tippy toes and is working on her new skill.
[hgmedv3] (score 7, diepte 0) My 18 month old sometimes tippy toes. I tend to think he’s just experimenting with his abilities. He also walks backwards.
[hgmeysq] (score 4, diepte 1 OP) Yes that's very true, I really don't like to Google to much stuff because it's always does leave to it. Thank you I will not be worried about it and just let her explore her new abilities.
[hgmeo6w] (score 3, diepte 1 OP) Thank you, that would probably be it. She does walk backwards as well and starts dancing, like Irish dancing, it's funny because she is half Irish.
[hgmfcfi] (score 2, diepte 2) Sounds like she’s exploring just walking on her tippy toes. Don’t worry!
[hgmikmb] (score 2, diepte 0) My daughter is similar age (17mo) and does this for fun periodically. My cousin was a tippy toe walker til she was like 8 and doesn’t have autism, if that’s at all reassuring (she’s in her 30’s now). 

My daughter also loves to spin in circles which is another thing that sometimes comes up as a potential sign of neurodivergance. In most cases, kids just discover new things and they’re super fun for a while and then they move on. My son also went through a spinning phase and at 3yr he seems pretty typical 3yo to me.
[hgmqa0o] (score 2, diepte 0) Mention it to her pediatrician. Mine did that too and the pediatrician was concerned that her Achilles’ tendons could get tight if she did it too much, so had us encourage her to climb up slides and stairs to help stretch the tendons.
[hgna2dn] (score 2, diepte 1 OP) She does always pick out my high heels out of the closest and try to walk in them. Maybe she is practicing haha. Thank you I should just stop worrying and let her explore away.
[hgnan3t] (score 2, diepte 3 OP) That's for sure as a first time mom or I'm to relaxed or I'm over amylasing stuff. Feel you can't really win. But she is very good and hit her milestones this is just sudden but it seems just a normal thing for kids to do. I forget everything is new for them so they probably just want to explore
[hgndu9u] (score 2, diepte 5 OP) You would be a great momma. Best of luck hope you can hold your beautiful baby soon. And always trust your own gut. You will be amazing
[hgnays2] (score 2, diepte 0) I'm a neurotypical adult and I still walk on my toes occasionally. I've done it since I was a toddler as well. Don't know why or how I started doing it. I'm guessing it's no big deal. 

Send her to baby ballet lessons! Put that habit to work! 🩰
[hgni2h2] (score 2, diepte 1) Same here. I still enjoy toe walking. My pediatrician said that plenty of kids do this and not be concerned. My mom thought it was super cute.
[hgnjmdm] (score 1, diepte 2) My kid loves to “River dance” as well! And spin in circles.
[hgno2r5] (score 1, diepte 1) Yes! My son did both of those. He is 25 months now and doesn’t do much of either anymore
[hgmhmvf] (score 1, diepte 1) I agree with this! As long as she still walks flat footed as well, she’s probably just experimenting. My son has been doing the same. He also “jumps” which is just a lift to his toes. It feels different, so they’re just testing it out. 

If she starts only walking on her toes, it’s worth mentioning to your pediatrician only because it could be indicative of troubles in her calf muscles. If that is the case, it’s nothing a little PT can’t help!
[hgnee9i] (score 1, diepte 1) Ain’t that the truth! My little dude is speech delayed but is talking some and understands everything, but I still sometimes worry that such and such IS a sign of autism. For example, he runs funny sometimes. It took me WEEKS to realize he’s running like Lightning McQueen races! The funny looking part is him “braking” and taking corners. I feel like the worry robs me of some of the joy sometimes, and I have to actively reign it in by asking myself how likely the worry truly is. They are always there but I can push them back.
[hgmf3fp] (score 1, diepte 0) Did she crawl?
[hgmf65y] (score 1, diepte 1 OP) She did at 6 months then started walking at 10.
[hgmjysx] (score 1, diepte 1 OP) Thank you that is reassuring. She probably is trying out new skills and I just should not be worried about it. She loves dancing and all. She spins around and seems really enjoy the fact she goes wobbly after she stops.
[hgmna0d] (score 1, diepte 1) My cousin also walked on her tiptoes pretty much exclusively until 5 or 6. She's in her 30's now, no autism. Loved ballet as a child.
[hgneygp] (score 1, diepte 1) Omg lol. I had no idea about the circles. Kids just love making themselves dizzy. I read somewhere it has something to do with their inner ear and calibrating their balance. I don’t know if this is what I initially read, but it came up in a quick google. https://lovevery.com/community/blog/child-development/why-does-my-child-love-feeling-dizzy/
[hgmrjoj] (score 1, diepte 0) If it helps, my son is 8 years old (and two grades ahead!) and does this almost constantly. He’s been evaluated and had some sensory issues between ages 2-4 but is pretty much a completely normal kid. I used to worry too, but I think if you need to be concerned, more symptoms will gradually arise. He disliked loud sounds and certain food textures, to give a couple examples. He still is that way with food. Anyhoo-hopefully it’s nothing!
[hgmwevc] (score 1, diepte 0) Only worry if it doesn't stop at all by 3. I realized my son thinks he's going faster on his toes but he finally went flat foot by 2.5
[hgn26j0] (score 1, diepte 0) Sounds like yours is similar to mine, she was walking at 10 months and yes started tip toeing at probably around 15 months, maybe a bit later. It was just a phase, she was trying it out and practising (learning how to make herself taller to reach stuff too - grrrr!)

She also tried out walking on tip toe with her toes under her feet, made me wince every time. It was very short lived though!
[hgt8lna] (score 1, diepte 1) 1) Many kids with Autism have shortened Achilles, in fact that is a prevalent symptom and 2) just because you’re Autistic doesn’t mean you wouldn’t be able to do those other things such as college level sports. It seemed like you said that as if it was proof of the opposite. Not trying to argue, but js!
[hguza0e] (score 1, diepte 2) ok well what i meant was, my bf is not autistic. nothing against autism obviously. but what i meant by him playing sports was that the shortened tendon did not stop him physically; not related to the autism part
[hgn9j9d] (score 1, diepte 0) has she possibly seen a family member or someone on TV walk in heels? i would switch from walking normally to on my toes for years because i wanted to be like the women i saw walking in heels lol. it sounds silly but it’s just like every other behavior children can pick up. now all these years later i was a star in my dance classes because my feet were so flexible without “professional” training 🤣
[hgnab5h] (score 1, diepte 2) no problem! i totally get it with all the “early signs” info flying around these days. i too let google get the best of me sometimes. glad i was able to help you figure it out haha.
[hgnaty3] (score 1, diepte 4) i’m a FTM too , but haven’t given birth yet. i’m sure once my baby starts doing all these same things i give others advice about it will all go out the window in my brain 🤣
[hgndwyz] (score 1, diepte 6) thank you! you as well ❤️
[hgndyjv] (score 1, diepte 0) Sounds silly, but is she using one of those activity chairs that has wheels and she scoots herself around? Years ago when I was a lifeguard there were a few regular families at my YMCA and they had kids who were tip toe walkers. The mom's swore it was because the kids were using their tip toes to scoot around (and not a heel toe rolling motion). And wheelchair bound folks at my grandparents nursing home often scooted on their toes (instead of pushing with the wheel hand grips). Just a thought. Or she may just need some PT to help loosen up her calves, ankles, and feet and develop a rolling motion to her gait. Good luck!
[hgneu39] (score 1, diepte 0) I’m not a pediatrician (or anything close) but in my expert mom-of-two opinion, kids do weird things lol. My 23mo old sometimes runs on his toes. Maybe he gets a little extra bouncey bounce that way? 🤷🏼‍♀️ Who knows. I would bring it up at your next well-visit, but if that’s all you’re seeing, (no other concerning behaviors) then try not to worry.
[hgnipie] (score 1, diepte 0) I wouldn't worry about it yet. Just playing around with a new sensory experience is what I figured when my daughter did this.
[hgnnyqz] (score 1, diepte 0) My son does tippy toe walking sometimes too. Prob started around that age, maybe a bit earlier. It has faded out mostly now. I never knew what caused it other than just trying something new I guess?
[hgpflet] (score 1, diepte 0) I’ve always walked on my toes since I was a baby. It’s a habit I can’t shake and default to it when I don’t pay attention. I’m almost 30 now. I don’t have autism.
[hgpn0l4] (score 1, diepte 0) Not an issue unless child is over 2 years old, it’s been their preferred way (over 80%) of walking for over 4 weeks consecutively.
[i157fvv] (score 1, diepte 0) what ended up happening? my daughter has been doing this for about a month
[i15jb2e] (score 1, diepte 1 OP) She went back to walking normal, it was just something new she discovered. I was worried about nothing she did it for a good few weeks and then she just walked normal again
[hgn58lb] (score 0, diepte 0) Good lord. That does NOT mean your kid has Autism. lol. Both my toddlers tiptoe walk. Their dad does as well. Pediatrician says its most likely due to shortened Achilles vs most people’s but it isnt anything to worry about. Boyfriend is 26 yo and played college level sports; both kids are healthy happy and active. Its a weird thing, sure, especially when my 3yo plays soccer and is running around slightly tiptoed lol but definitely nothing to worry yourself about as long as they’re otherwise healthy🙂

=== THREAD nns0k9 ===
SUBREDDIT: r/diabetes_t2
DATUM: 2021-05-29  SCORE: 15  REACTIES: 39
TITEL: Anyone here have diabetic neuropathy in their feet and also plantar fasciitis? How do you tell?
POST (source_id=post):
How do you discern the difference between diabetic neuropathy in your feet and plantar fasciitis? I get a lot of swelling and sometimes it is related to having a carby meal, especially if it's enough to make me pass out. I wake up and my feet are very tender, red, swollen and they ache. 

Sometimes the swelling is definitely related to the plantar fasciitis though, if I spend a few hours on my feet. Compression socks help sometimes an ice might help too for either issue.

I wonder if anybody can offer some information or suggestions. How do you get diabetic neuropathy in your feet diagnosed?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gzw89pg] (score 14, diepte 0) All I Gotta say is that if it gets worse after a carb heavy meal it’s diabetic related as well. Second... carby enough to make you pass out? That sounds like some badly controlled Type 2, I’m Type 1 and I don’t pass out till I’m well into the 600-700’s. What is you’re A1C? Is ur diabetes controlled? If blood sugar is knocking you out with TYPE 2 diabetes YOU NEED TO SEE A DOCTOR BEFORE YOU DECAY. However if you have a well-controlled A1C... you probably have some other medical issue happening that may or may not be diabetic related
[gzw73ei] (score 5, diepte 0) I was diagnosed with neuropathy when I went to my dr complaining about tingling/burning/pins and needles/sharp stabbing pains in my feet at night and first thing in the morning. My feet are also incredibly sensitive. 

I don’t know what planter fasciitis symptoms are, but I have never had swelling with my neuropathy. 

My diabetes has also never been out of control since my diagnosis, my A1C was 8.7 when diagnosed and I lowered it to under 7 pretty fast after starting meds, but I believe since I was a healthy weight and had no other system, I was most likely diabetic for much longer than I’ve actually been diagnosed, which probably contributed to me developing neuropathy.

I hope you don’t have neuropathy, it’s a bitch.
[gzwdchs] (score 5, diepte 0) I have had plantar fasciitis. It’s long term. I had it for months. Got rid of it by stretching the tenons. I do this by facing the wall and leading forward. I also took Advil. Don’t walk barefoot. Whatever footwear you wear must have an heel.
[gzw5xxb] (score 2, diepte 0) Go to the doctor.  Mine test my feet each visit.
[gzw9kbt] (score 2, diepte 2) She literally just scrapes my feet in different spots and asks questions about my feet.  I'm a relatively newly diagnosed diabetic.  My feet are pretty good other than my varicose vein issues, so I definitely have some swelling if I don't wear my compression stockings if I'm on my feet for the day.
[gzx9lbt] (score 2, diepte 2) They use a doppler to check blood flow and a filament to test the sensitivity/feeling of your feet. This is just a test you should be getting regularly as a diabetic. I get one every few months.
[gzw93o9] (score 2, diepte 2) I haven’t been able to make any correlation between high carb meals and any increase in my foot pain.
[gzw7gzv] (score 2, diepte 0) Yes. I had plantar fasciitis before I developed neuropathy. It is hard to figure out what problem is the source of the pain. After awhile for me it ceased to matter. I just needed relief. The plantar fasciitis was diagnosed by a podiatrist and the neuropathy by a neurologist who did a nerve conduction velocity test and an electromyography test. I'm on a handful of drugs and regular injections now for the neuropathy, diabetes and inflammatory arthritis.

If you have a Carby meal I suggest you walk afterward to help keep your blood sugar from skyrocketing.
[gzwd1ye] (score 2, diepte 0) I have diabetic neuropathy, and its what led me to go to the doctor where I first got diagnosed as diabetic. It started with my feet being very overly sensitive to touch, like walking on certain surfaces like textured concrete or even just touching my feet with my hands was like unbearable.  Then came constant pins and needles, and tingling, and sharp pains. 

For some it's mainly at night but for me it's all the time. Even with medication there is never a time I don't feel it. I really hope that you don't have it. I honestly consider it to be the worst thing to ever happen to me medically. Even worse than having diabetes. I was told it could go away if I lowered my a1c and kept my blood sugar in check but I have done that, and it's never gotten better so far. I'm afraid I'll have it forever, or it'll get worse and man, it really sucks. 

As far as plantar fasciitis, I don't even know what that is, but if you're not having painful pins and needles it's probably not neuropathy.
[gzyvcx9] (score 2, diepte 7) Pretty much anywhere. It's a dietary supplement. You should try it. I would start a bit higher for the first week to 10 days. 1200mg, then taper back down to 600mg per day. It will take a little while to kick in. Take with meals for max absorption. This is what I take although you can find it everywhere, Amazon or even Walmart.
https://m.pipingrock.com/alpha-lipoic-acid/alpha-lipoic-acid-plus-biotin-optimizer-600-mg-90-quick-release-capsules-291
[gzx94t9] (score 2, diepte 1) I remember the first time I realized stretching my calves relieved the pain for a little while.
[gzwqxnm] (score 2, diepte 0) Sometimes red, swollen and tender feet can be a sign of vascular or heart problems (which can also stem from diabetes-related complications). Your feet typically don’t swell from neuropathy.
[gzw7yec] (score 1, diepte 1 OP) How do they test your feet? You have continuous pain or is it only periodic? Does it have an identifiable trigger?
[gzw86ba] (score 1, diepte 1 OP) That does sound different than what I have... But I'm concerned since high carb meals seem to trigger it really badly, and it is independent of triggering the plantar fasciitis.
[gzwemwr] (score 1, diepte 2) My son is a carb lover also. He is only 11.5 yr old. He got diagnosed with type1diabetic almost 2 years ago. I was thinking if he eats carb and does the right amount of insulin and stays in range 90% of time we can avoid complications!!!! Pls tell me if I am wrong. He did also had some muscle spasm and pain in his leg even before his diagnosis... and now its on and off much less compare to before. But sometimes I feel his having a hard time with walking but not all the time. Do u think is it from carbs that he is eating even he is covering for the carbs all the time!!!Also I am giving him the best carbs out there not the junky ones.. We did keto and low carb in the beginning but it did not last long. Any thoughts would greatly appreciate it.  Thank you 😊
[gzwgb79] (score 1, diepte 2) Why are you even eating high carb meals…?
[gzw8hgq] (score 1, diepte 1 OP) Walking only brings my blood sugar down about 13 points for a 30-minute walk. I take Berberine 30 minutes before meals that makes a massive difference in my numbers. I'm talking like 110 instead of 180. So for now I try to always remember to do that. 

I do have an appointment coming up with a neurologist for my back and neck issues so I will ask about nerve conduction studies and electromyography. I already spoke to her about those tests for my back and neck pain and she said that 30% of the time the test is wrong and indicates the person has no problem when they do. So she didn't want to do it. I didn't really understand that.
[gzwbfwu] (score 1, diepte 2) Sounds like you're taking all the right steps to try to diagnose and control. Honestly I went through 3 neurologists before I found one that really communicated and was interested in helping with my problems. Two just identified the small fiber neuropathy and shrugged. The third offered  medication and went through several before we found something effective for me, pregabalin. Good luck.
[h004810] (score 1, diepte 2) It's interesting to me that your doc said the nerve conduction test are often wrong. I've had them twice. By the way, they really hurt....
[n5ait9b] (score 1, diepte 1) Hi I know I’m super late to this convo but, my mum is in agony she’s gone from so lively and happy to again 10 years and so drugged up on pain meds and you can still see the pain she tries to hide . Diabetic feet - purple have been for ages - are you still in pain and on a heap of drugs ? Does this ever get better or is this the beginning of the end ?
[gzwa5dz] (score 1, diepte 1 OP) Well I have bad insulin resistance because of PCOS and prediabetes. But I kept a low-carb diet for almost 20 years so my numbers were always pretty good. I have yet to get a single lab to do a glucose tolerance test correctly. I think I'm just going to do one of my own with juice and my glucose meter. I will pass out with glucose as little as 165. But a few times I have gone into the 230 range. And of course my insulin is a totally fine number. So all in all I just am having a different experience in part because of the PCOS. 

I agree with you about blood sugar spikes causing horrible foot pain probably being diabetes related. Even the plantar fasciitis is somewhat related to diabetes and also PCOS. 

Recently I got a steroid injection into the plantar fascia and it reduced my pain. But not the swelling with pain and burning that comes after I'm active on my feet or eat carbs. It's difficult when you have so many confounding factors.

Tha k you for your input!
[h0lv10w] (score 1, diepte 2) A blood sugar of 230 isn’t going to knock you out, see a doctor that’s EXTREMELY alarming. 230 wont even cause an uncontrollable urge to urinate. See a doctor now, I understand you have other health issues that need to be addressed but focus mainly on diabetes until a doctor can help you. Diabetes will make the other issues much worse. I’d like to add I also have extreme insulin resistance, I am only 170 pounds and look like a skeleton but I use about 200 units of insulin a day. Your insulin resistance is not bad due to the PCOS, it’s bad because you have type 2 diabetes which unfortunately is much stronger than society likes to think it is.
[gzwfjfe] (score 1, diepte 1) Just curious, what do you take if anything for the neuropathy?
[gzwfwno] (score 1, diepte 2) Gabapentin
[gzx51jv] (score 1, diepte 3) Does it work?
[gzxfjxx] (score 1, diepte 4) Not entirely no. I think it does a little bit, but not well enough. Like without it it would be worse. But, like I said in my original comment, there is never a time I don't feel it. Just painful pins and needles, and random sharp pains all day, every day of my waking life. I try to block it out for the most part, but it's hard to ignore.
[gzy76y8] (score 1, diepte 5) I take Alpha Lipoic Acid, 600mg per day and have for years. I highly recommend. It has been a life saver for me.
[gzy7gzp] (score 1, diepte 6) And, where do you get that?
[gzywi00] (score 1, diepte 8) If you get it, make sure you get it with Biotin. It helps a lot and seems to make a difference.
[h01uvzt] (score 1, diepte 9) Thanks for the info. I'll probably try it because I've gotta try something to get some more relief. I hope it works.
[h031xeg] (score 1, diepte 10) Nothing will provide 100% relief but for me, it allows a somewhat normal life without the constant discomfort. Make sure to get a quality product.
[h032gsh] (score 1, diepte 11) I will. Thanks again
[h07fhke] (score 1, diepte 12) FYI: This came up on my Youtube feed. 

[https://www.youtube.com/watch?v=KGnzlkx1rcs](https://www.youtube.com/watch?v=KGnzlkx1rcs)

It states to take it on empty stomach which is how I take it. Try it both ways is what I would do to see what works best. I sometimes but rarely get a bit of heartburn when I take it on an empty stomach, it is an acid after all. A small snack, piece of cheese or nuts should remedy that if it happens to you,.
[gzwfd2f] (score 1, diepte 0) As far as neuropathy, the symptoms are pretty obvious. Numbness, burning and lack of sensitivity are the main ones and it's somewhat common with T2s. When I was diagnosed, I had already been feeling it for a while. It's dead or damaged nerves in the feet especially the soles. I can actually stub my toe and barely feel it. Been living with it since about 2005.
[gzwmnxt] (score 1, diepte 0) I never had diabetic neuropathy but I did have plantar fasciitis years ago when I was athletic. It mostly hits first thing in the morning and is more of a muscular pain rather than a neurological one.
[gzwn0le] (score 1, diepte 0) I've had both plantar fasciitis and diabetic neuropathy symptoms, but thankfully never at the same time. Plantar fasciitis will feel like sharp stabbing pains in your heels, particularly after waking up. With diabetic neuropathy, it feels like someone is roasting my feet in a barbeque pit, and instead of being stabbed with knives in my heels, it's pins in various spots. 

The neuropathy usually hits me when I'm trying to fall asleep, vs. the fasciitis when I'm trying to get out of bed and into the bathroom in the morning. You can do some stretches before getting up that might help with the plantar fasciitis. Straighten your legs and stretch your toes upward. Use a frozen water bottle on the arch of your socked foot when you're up and sitting. I had to go to a podiatrist and she jammed a needle in my heel that hurt like a mother, but it did get rid of the pain after.
[gzwriu5] (score 1, diepte 0) i’ve had plantar fasciitis but there was never swelling
[gzws1pe] (score 1, diepte 0) See a podiatrist among other things. In the meantime, get new insoles. My podiatrist recommended Superfeet or Powerstep.  You can get them from the company sites or Amazon.  See your doc too.  A carby meal shouldn't be making you pass out.  That's very concerning.
[gzxtlta] (score 1, diepte 0) I have PF and if you are in need of relief from pain I would suggest trying a strasbourg sock, it's a brace you wear at night. Within a few days I noticed a HUGE difference in my pain and within a few weeks no more aches In my feet
[gzzljzf] (score 1, diepte 0) I have had plantar fasciitis for the better park of 10 years. It’s on and off, but I just live always in a preventative state. Here is what I have found works. If it’s really bad, use ibuprofen, roll your feet on frozen water bottles, and use a muscle roller on your calves. Yes, right calves can be the source. Be consistent- do this every day. 

Wear only orthotic shoes. I wear shoes made by chacos or vionic. Usually I wear vionics. When I bought my first pair it felt uncomfortable to be the first day but I couldn’t believe how much better my feet felt after a day or two.  They are expensive on the vionics website (but come with a guarantee- check and see if that is still in effect) but now I can  find cheaper vionics on Amazon. Check the reviews make sure they are good ones. If I buy sneakers that are not vionics then I add in a hard orthotic insert - power step brand. 

Orthotic shoes and calf stretching/rolling have been the most helpful. 

I have never had swelling from it. Good luck!

