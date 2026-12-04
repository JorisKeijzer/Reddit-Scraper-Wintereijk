# Label-batch batch_0213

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
Schrijf het resultaat naar `batch_0213.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 3k3zu3, 1phnrud, 1haun7l).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3k3zu3 ===
SUBREDDIT: r/electricians
DATUM: 2015-09-08  SCORE: 3  REACTIES: 14
TITEL: [USA/TX] Adding 20A drop for server rack, need advice and sanity check
POST (source_id=post):
Hello /r/electricians :

I'm looking at adding a 20A dedicated breaker to my existing service and wanted some advice/sanity checking on what I've come up with.  The breaker box is located in the utility room which shares a common wall with the second bedroom.  I want to place a 20A single gang (two plug) receptacle in the wall for a dedicated drop for my server rack.  Research tells me that this is doable as there is several extra "open" slots in the breaker panel and the fact that it's a very short run (maybe two feet?) so there's no need of cutting holes in beams, etc.
  
From what I've gathered, I'll need a breaker that is the same manufacturer as the breaker box (appears to be a Square D box/breakers), and I'll need 10GA wire (12GA is the minimum on a 20A drop but I want to play it safe.)  I'll also need a [Romex clamp](http://ecx.images-amazon.com/images/I/51VMwtMJi0L._SX300_.jpg)  and a [20 amp wall outlet](http://www.homedepot.com/catalog/productImages/400/52/52a94315-a52e-430a-a8f7-8c4064e585d7_400.jpg).  My only concern is the backbox.  Since I don't want to be cutting large holes in the wall and replacing sheetrock, would I be able to use a plastic backbox [like this one](https://www.cyberselect.co.uk/sites/default/files/cart-images/S1-18W%20\(1\).jpg) to be able to secure the outlet?  This particular style of backbox has fins that come out when the corner screws are tightened, making finding a stud less important. (It's going to have a power cord coming off of it, but that's it.)
  
Assuming the above is correct, I would gather the installation would be pretty simple:  
- Kill power to breaker box via main  
- Cut hole in sheetrock  
- Knock out a hole for Romex clamp  
- Thread Romex through wall and through clamp into breaker box, Leave slack for box work.  
- Thread Romex through backbox, leave slack for plug work.
- Mount backbox  
- Attach plug as designated on plug backing (Black, White, Copper/GND)  
- Tighten clamp on Romex  
- Strip Romex, black to breaker, white to white buss bar, Copper to GND buss bar.  
- Inspect connections on both ends for loose cables, too much visible copper, etc..
- Mount outlet and faceplate  
- Mount breaker box faceplate  
- Apply mains power
- Check again with meter (HOT/Neutral/GND)  
- ???  
  
As a sanity check, is there anything I'm missing?  Something I should have that's not mentioned?  Things I need to watch out for?  I feel this is well within my capability, but it never hurts to get a second opinion as there may be something I've missed. 
  
As always, your suggestions and advice are much appreciated. Thank you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cuulsgj] (score 5, diepte 0) Yup, and just go with the 12ga wire, it's plenty.
[cuun1j5] (score 3, diepte 0) If you are doing all of this, and you feel that 20 amps *might* not be enough power, you can run a multiwire branch circuit to get 110V and 40 amps of power. This would require two changes: a double pole breaker, which would require two adjacent spaces in the service panel, and using 12/3 with ground wire instead of 12/2. Everything else would remain the same.
[cuv3cd5] (score 2, diepte 2) Well, I figured if you are doing the work once, you might as well make sure you never have to do it again. I would still run 12/3 and just tape off the red wire at both ends, just to future proof yourself. It's $30 more, and if you ever need more power in the area, it's already run.
[cuuroa2] (score 2, diepte 0) The old work box you picked is good. I like those better than the blue Carlon boxes with plastic ears, especially for receptacles.

10 awg is a waste. Use 12.

FYI, Square D makes Homeline and QO breakers. They are not interchangeable.

Also, you don't say how the panel is mounted. That romex clamp will work if the panel is in an unfinished space... ie, if you can access the outside of the panel in order to tighten the screws. If your panel is mounted inside a finished wall (flush mount), you will need a different type of connector, like a plastic button.

Edit: If this outlet is going to be 2 feet away from the panel... You may need to drill a stud or two (16" oc if you live in a normal house).
[cuv56mb] (score 2, diepte 2) > The panel is mounted in an already finished out utility room but I believe that there is an overlap in the front panel of the breaker box and the front plate where I might be able to get a screw driver in to close the romex clamp.

That will probably work. If not, look for [buttons](http://www.homedepot.com/p/Arlington-Industries-3-8-in-Plastic-Push-In-Button-Connectors-10-Pack-NM94-10/100186858?MERCH=REC-_-PIPHorizontal1_rr-_-100185507-_-100186858-_-N) or [two piece clamps](http://www.homedepot.com/p/Halex-3-8-in-Non-Metallic-NM-2-Piece-Clamp-Connectors-5-Pack-26510/100169655).

> The panel and the proposed socket are about two feet from each other and the socket is straight down from the panel. Imagine the plate being just about eye level, the socket would be down at your knees (-ish, maybe a foot from the floor?) and pointed to the other side of the common wall.

Should be an easy fish, then.

> I'll keep a sharp eye to the specific breaker type and model. If it doesn't match the other breakers in the box, then I won't install it.

You won't be able to. QO's and Homelines are different physical sizes.
[cuuomrk] (score 1, diepte 1 OP) Awesome, will do.  Thank you.
[cuuomja] (score 1, diepte 1 OP) Thankfully I'm not going insane with the rack, It primarily houses two 1U servers and a miscellany of network gear but nothing with huge power requirements Each server is rated at 5A@120V, so that gives me plenty of "room" on the dedicated circuit.  
  
I've been promising the wife that I'd get a dedicated circuit because we discovered the hard way in a previous place that the same 15A circuit feeding the 2nd bedroom (and the rack) also powered the living room (where the entertainment center was), dining room, and the second bathroom.  Of course, I found out when the season finale of Game of Thrones was on when I sent a Wake-on-LAN packet to turn the server on remotely.  Lots of cursing ensued.
[cuuyjng] (score 1, diepte 1 OP) Thanks for the information.  I will definitely keep it in mind.  For the record, I have no idea why you were downvoted (your post is at 0 as of this writing).  
  
First off, yes, the thing with the screw terminals on it is what I meant by buss bars (for neutral and ground).  The center part of the breaker box I've always been taught is the distribution backplane and wouldn't think about doing anything with it aside from installing breakers there.  
  
I've done the load calculations and I come out to about roughly 12A for all gear in the rack at full load (which it never is, not even in simultaneous power-up testing).  I want the 20A circuit because I want more room in case I expand however I'm not going to be expanding much further than what I've got already.  
  
So far 12GA seems to be the consensus, and that's more than likely the route I will take. When I looked up the electrical codes for Texas, they weren't very specific, citing either 10GA or 12GA but not really stating one over the other.  
  
For testing the receptacle, I have one of those plug-in testers as well but I've always preferred to test it using both methods.  I'm somewhat paranoid in that regard. 
  
In regards to the backbox, I haven't found a metal box that doesn't need a stud yet but I'll keep on looking.  Of course if I do use a metal box, it will be appropriately grounded.
[cuuyrdj] (score 1, diepte 1 OP) The panel is mounted in an already finished out utility room but I believe that there is an overlap in the front panel of the breaker box and the front plate where I might be able to get a screw driver in to close the romex clamp.  If you have any suggestions on an alternate solution, I will definitely take a look as I want to be able to do this quickly but safely as well.   

The panel and the proposed socket are about two feet from each other and the socket is straight down from the panel.  Imagine the plate being just about eye level, the socket would be down at your knees (-ish, maybe a foot from the floor?) and pointed to the other side of the common wall.  Hopefully I won't have to drill studs as this will make it quite challenging.  
  
Yep, going to stick with 12GA, sounds like everyone is unanimous on that one.  I'll keep a sharp eye to the specific breaker type and model.  If it doesn't match the other breakers in the box, then I won't install it. Thanks for the tips.
[cuurrla] (score 1, diepte 0) I wouldn't use a standard flat blade 20 amp plug and receptacle (5-20P/5-20R) on a server rack.

The odds of a 5-20P getting pulled out of the wall by accident is too high.

You can mount NEMA 20A twist lock receptacles in your wall box That's a far safer solution.

[NEMA Twist Lock Receptacles] (https://www.google.com/search?q=20amp+plug&rls=com.microsoft:en-US:IE-Address&source=lnms&tbm=isch&sa=X&ved=0CAgQ_AUoAmoVChMIrYW3u5noxwIVRZGUCh3g4AoT&biw=1215&bih=611&dpr=1.5#tbm=isch&q=NEMA+20A+twist+lock+receptacle)
[cuuz9w1] (score 1, diepte 1 OP) I've thought about using the locking 20A plug, but honestly, that would mean that I would need to re-wire the UPS.  Where the socket is going is not in a traffic area as my desk is currently there.  If it was going to be on an open wall where traffic is expected, then I would consider it. I'm a bit suspicious of the twist-lock connectors though, we have several in the server room at the office, and they have a tendancy to slowly unlock and pull out over time.   Thank you for the suggestion, I'll have to look into it.
[cuv1jpu] (score 1, diepte 2) > I'm a bit suspicious of the twist-lock connectors though, we have several in the server room at the office, and they have a tendancy to slowly unlock and pull out over time.

Interesting. I wonder how common that is. I've never seen it happen. I'd be interested to know how many other people have seen this problem.
[cuv3kga] (score 1, diepte 3 OP) I don't know, maybe it's just the office racks since there are people that are less diligent than I about moving around cables.  It's not a good feeling when you look down and see brass/silver pins barely hanging on and you realize that feeds the PDU to your core switches. Thankfully a careful push back in and twist made sure that it didn't fall out, but a month later and it's in a similar condition again.
[cuuo5f5] (score 0, diepte 0) Idk if my flair mentions it or not, but I live in Canada, so the code rules are not exactly the same, but they are similar. Here's one concern I have. You have to be careful with your wire sizing; in the CEC (Canadian Electrical Code) there is a term called "continuous usage" which refers to devices that draw current continually, or more often than not. According to the Canadian code, unless the load on a branch circuit can be determined to be non-continuous duty, you can only load the circuit to 80% of it's rated capacity. Then you get into complicated calculations where you have to size the breaker, conductors and receptacle. So here's what we do in Canada, somebody who is familiar with the NEC (US electrical code book) can check this against your code book:

All your device ratings are ultimately based on the size of your load, which a server is without question a continuous load. If you are wanting to install a 20A receptacle, i'm assuming that you did your homework and your server rack does not draw more than 15 amps. If it does, you will have to resize everything. So let's say it draws 15A, the first thing you do is size your receptacle. If your server rack will never draw more than 15A, you can have a 15A receptacle, but chances are that if it draws 15 amps the plug coming from the server will be a t-slot or twist-lock type, so check the plug, make sure you get the proper receptacle for it then you need to size the wires. According to table 2 in the CEC, #14AWG, 90°C is rated for 25A, but the footnote refers you to rule 14-104 which states that the rating of the overcurrent device (breaker) that is protecting the conductors can not exceed the rated ampacity of the conductor, which in this case is 25 amps. Of course there's another section to the rule which states that in the cases of #14, #12 and #10AWG wires there are exceptions, for those sizes, maximum breaker sizes are 15A, 20A and 30A respectively. Unless specifically labeled as continuous duty, a  breaker is designed to trip at 80% of it's rated capacity, so a 15A breaker will trip at 12A, 20 will trip at 15 and 30 will trip at 24A, so if your server rack is rated for less than 15A, you will be ok with a 20A breaker and #12 wires, however if your server rack is rated at 15A you would probably want to upsize to 30A to avoid nuisance tripping, in which case, according to this rule, you would need #10 wires. If your breaker is rated for 20A, and your server is steadily drawing 15A, you might be ok for a while, but if your server starts drawing slightly over 15A for a few minutes, the breaker will trip and you do not want that.

So my recommendation would be to use #12AWG wires, and a 20A breaker, unless your server draws close to or more than 15A, in which case i would go with a 30A breaker and #10 wires. Again, this is according to Canadian code, American code will be similar, maybe even the same, but you should still check it out to be sure.

Aside from that, i don't know how much electrical experience you have, but please be careful when working in the panel, make sure you know what you are doing. A little terminology that concerned me was when you mentioned tying the white and ground to the respective bus bars, technically, the bus bars are the copper bars that feed the breakers, if you tie the neutral to that bar, you are going to cause an explosion, which could seriously injure or kill you. I'm assuming you know that and what you were actually referring to was the terminal blocks -the little silver bars filled with holes, that is what you tie the neutral and ground to, not the bus bars.

I would recommend using a metal box if possible instead of a plastic box. They are sturdier, they offer more protection, and they can be grounded. When I am fishing through walls I usually use an [ez box](http://www.lite-scape.com/_product_images/image_path_id94_123.jpg) i find it much easier to use, and if you are careful, you don't need to cut an excessive hole in the wall, and they are more than sturdy enough for your receptacle. They are designed for being mounted in drywall, where there is no stud, just like you said. Just make sure that your receptacle will fit in the box before you install it, some of those boxes are shallow. Also make sure that you ground the box if you use a metal box.

As far as testing your receptacle goes, if it is a regular 15A or 20A T-slot, you can use a [plug tester](http://www.marlerguitars.com/give/outlet_test.jpg) instead of a meter which is handy, because if it's not done right, it will tell you exactly what is wrong. However if your plug is a twist-lock you will have to use a meter. Also, if your plug is a twist-lock you will only get one single receptacle in, not a duplex  

Legally, i believe you need to take out a permit to do work like this and then get it inspected after... do what you want with that information, but if you don't, I doubt anything will come of it. The only time it could possibly be an issue is if something happens to your house like it burns down and insurance somehow finds out that there was electrical work done without a permit. Or if you sell your house and the house inspector asks to see your permit for that work (highly unlikely), you could potentially get stuck there. So I guess, just make that call for yourself.

That's all I can think of, just be safe, and I hope your project turns out well.

=== THREAD 1phnrud ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-12-08  SCORE: 154  REACTIES: 407
TITEL: Slippers for indoor use only?
POST (source_id=post):
I understand slippers are not BIFL. I am looking for high quality, comfortable house shoes. If I should be asking somewhere else let me know. 

That being said, I am moving in with a roomate who prefers a shoes-off household. Doing chores barefoot causes me foot and back pain. 

I’m in the market for indoor shoes that are comfortable for standing around in. They don’t need to be suitable for outside because I won’t wear them outside. I would like something that won’t scuff the floor (like black soles sometimes do). 

So far, I’m looking at hoka recovery slides, glerups (either sole type), and haflingers with the cork soles. 

I would prefer not to have a Sherpa or faux Sherpa lining as it gets warm where I live and I don’t want stinky sweaty slippers.  

Thanks in advance!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nszzttv] (score 124, diepte 0) I like my Birkenstocks. There are many options but I have the wool ones with cork soles and a back. Andermatt.
[nt006jx] (score 120, diepte 0) Like you said, slippers aren't BIFL, but my Glerup clogs with the rubber bottom have been doing well for me for 6+ years now.  We are a mostly shoes-off house, so these primarily live inside but I will run to the mailbox in them from time to time.  I just bought a pair for my dad for xmas cause he gets a new pair of sherpa-lined ones that last for one winter and I figured he might like them.
[nt08frx] (score 69, diepte 0) Honestly? House crocs are great. They wear well and you can wash them if needed
[nt02j8q] (score 41, diepte 0) I’ve had Haflingers for daily wear the last 3 years and I’m only thinking of replacing them now. Super comfy, and they just get better as they mould to your feet. Recommended.
[nt03xgp] (score 41, diepte 0) I've had crocs for inside for a few years and they seem fine
[nt0b9wj] (score 38, diepte 0) Oofos Recovery sandals. Surprised no one mentioned them yet.
[nt03k7l] (score 19, diepte 1) Seconding Birkenstocks. I take a two prong approach though and just keep a pair clean for indoor use for doing chores, and wear cozy but non-supportive suede soled slippers for lounging. The Birkenstock slippers don’t last as long as the regular shoes, as the shearling lining wears off.
[nt02vt3] (score 19, diepte 0) If you’re someone who likes wearing normal shoes indoors, just get a pair of normal shoes that you like to wear that are indoor only.
[nt04nn3] (score 18, diepte 1) I am going on 3 years with my rubber bottom glerups. Used in the house only. Super comfy, quiet, and still look great.
[nszzmfw] (score 17, diepte 0) I've gone through L.L. bean, bear paw and others in search for a long lasting slipper.  Nothing lasted me more than a year (I wear them every single day all day long).  I ended up getting ugg Tasman slippers in September 2022.  They are looking a little rough at this point but they are still going and I'm still holding off on replacing them.  Ugg also makes "koolaburra by ugg".  My understanding is that koolaburra is basically a budget lower quality ugg so I would avoid those unless normal ugg is out of the budget.

By far the most durable and most comfortable slipper out of the 5 or 6 I have tried.  The ugg Tasman is what I'll be buying again once these eventually bite the dust.
[nt0clch] (score 16, diepte 1) I'm a big fan of my Haflingers, They're like Birkenstocks with felted wool uppers and rubber outsoles
[nt062y2] (score 16, diepte 2) I have two pairs of glerups, both with leather bottoms.  One ankle height that I’ve had for years (worn only indoors, no sign of wear) and one clog style I bought more recently because I wanted ones that were easier to slip on and off. Just bought a pair for my wife because she jealous of mine. I do wear them without socks most of the time,  I’ve had the llbean sheepskin lined ones (got stinky and disgusting after one winter) and some random synthetic ones but I’m now a glerups-for-life fanboy. Two caveats: they may be too warm for summer wear, even the low top models. (I wear mine only fall through spring and mostly go barefoot in summer.) And they don’t have any arch support or underfoot structure at all, so they may not help your back pain issue.
[nt0i0mz] (score 15, diepte 1) I got my wife Haflingers for our wool anniversary and she absolutely loves them.
[nt047ji] (score 14, diepte 2) I have an indoor pair of Arizona's and an outdoor pair of Arizona's. When it's extra cold, I have a fuzzy pair of indoor Arizona's.
[nt060xj] (score 13, diepte 3) Btw the plastic vs original footbed have the advantage of being able to be washed & dried in 5 minutes flat in the sink, so that if they do end up outdoors for some reason, they’re transported back to “indoor” super fast.

Sorry for being a dork about these, but I was thinking about them the other day, how something so small and affordable has unexpectedly added so much value to my daily life & clearly I’m enthusiastic about the chance to share my little joy about them!
[nt1ryll] (score 13, diepte 1) Came here to say this. I live in my house Crocs.
[nt02fcj] (score 12, diepte 0) Olukai - Hanohano
https://olukai.com/products/hanohano-mens-slippers-husk?variant=40548058038371
[nt1rpaa] (score 11, diepte 2) On the socks I’ve always run hot, die in the summer, and often wear shorts in the below freezing winter. My wife is opposite, always cold.

Glerups, without socks, work for both of us. Wool is sorta self regulating and I can wear them (and do) year round in the house, as does my wife. Wool is also anti-odor/microbial although I do alternate between pairs I bought years ago. 

So tldr; is go sockless and let wool do its thing.
[nt0rrfg] (score 11, diepte 1) I really like my crocs as my indoor shoes. I just throw them in the washer when they get dirty. Very durable.
[nszzf54] (score 10, diepte 0) I'd been looking for something similar for a while. Soft sole, comfy. I ended up with Crocs luxe and they're perfect https://www.crocs.com/p/classic-cozzzy-luxe-slipper/211826.html
[nt03qe8] (score 10, diepte 0) honestly, i've been a fan of crocs as slippers for coming up on 15 years for one pair. i also have a fuzzy pair of "dawgs" brand for the winter that are almost as old that are about due for replacement
[nt11khv] (score 10, diepte 1) My sister still has my original pair of crocs from when I was like 13 years old. 

They're missing the straps but she still uses them as house slippers. Those things have been through hell and back and they're still going strong. 

Currently wearing my pair of chili pepper themed crocs. 

They look dumb but they're the number one house shoe in my opinion. Also the wide toe box is good for your foot health.
[nt2db3p] (score 10, diepte 1) Chiming in for house crocs as well! With 3 senior pets, indoor container garden, and forever running DIY projects the washability/durability of crocs is unbeatable.
[nt0653u] (score 9, diepte 2) I would not go Ugg if you want support and you don’t want Sherpa.  I have very picky feet and I have some born slippers that are comfortable and supportive or there are Dansko mules that I sometimes just slip on.
[nt06d97] (score 9, diepte 1) I also have a pair of rubber-soled Glerups, and they are great. My wife has the leather soled ones, and they can get a little slippery on certain floors.

I love mine. I even wore them working from home in the summer and the wool kept my feet cool and dry. In the winter they are great. Nice and toasty.   
Mine have been holding up for several years with no sign of wear.  
I only wear them outside for the few steps to my mailbox as well.
[nt1lxi5] (score 9, diepte 1) Oofos are the way. I’ve worn mine daily (indoors only) for at least 5 years straight and they show very little signs of wear. They will last another 10, easy.
[nt0o0am] (score 8, diepte 3) They make that
https://us.haflinger.com/collections/mens-slippers/products/gzh-zigzag
[nt02nhr] (score 8, diepte 1 OP) Thank you! Hope your dad likes his gift. 

Do you wear without socks?
[nt06j4s] (score 8, diepte 1) Seconding haflingers - my favorites.
[nt0kvta] (score 8, diepte 1) Same. They last surprisingly well, like a few years
[nt040pf] (score 7, diepte 2) Mine are the Haflinger Grizzly Torben. Cork insert with flat soles.
[nt040id] (score 7, diepte 1 OP) Good suggestion, thanks. My normal shoes aren’t ideal for standing around in though so I guess I’m also trying to find something better than I already have. 

I wear doc martens with no extra insole and universal Tevas mostly and they aren’t comfy enough for my liking. And a pain to get on and off. Also why I’m looking for slippers.
[nt00r6z] (score 5, diepte 0) Stegmann are good as well
[nt0dxp5] (score 5, diepte 1) Even dollar store crocs are perfect for indoors
[nt040v5] (score 5, diepte 0) My fav slippers won't work for you as they're Minnetonkas with rubber soles and Sherpa lining, but I put sole inserts in them, just like o would in a pair of shoes. My house is on a slab and walking barefoot kills me. The sole inserts are a lifesaver. 

If you find a nice pair you like but they're not as supportive, inserts are an idea to help.
[nt06tzo] (score 5, diepte 0) I have to give a vote to Ugg driver style loafers, minds have been daily were for over 5 years and they show no signs  of breaking down. They have rubber treads that will light outdoor use. I do put them on a shoe dryer every now and then, but they have been amazing. Ainsley is the name of the style
[nt2gfj7] (score 5, diepte 1) Yes I love my house crocs! Helps my arch pain too versus my old slippers
[nt1l5wb] (score 5, diepte 1) Second these. Super cushioned but stable, light, quiet, and good arch support.
[nt12kup] (score 4, diepte 1) I also recommend Glerup. I have the leather soles and they've held up great. My friend has a pair that are a few years older than mine that are still in excellent condition despite his dog chewing a hole in one that he ended up patching by needle felting.
[nt04a1y] (score 4, diepte 2) Halinger no longer has a distributor in the US. I am very pleased with my Stegmanns, although I do think they run a little warm. It appealed to me that they sell replacement foot beds for $12, that should extend lifetime.

Sizing is weird. And they only allow a couple exchanges, so I wound up buying them from Amazon for the return policy. I wasn’t stoked about that. I had to go up half a size from my normal for length. If I did it again I would go up another half a size, these don’t fit socks in them real well.
[nt03lyz] (score 4, diepte 1 OP) With cork soles or the flat ones? Do you know the name of the model?
[nt03glh] (score 4, diepte 0) Original Crocs and wool socks. Quiet *and* supportive.
[nt06jdo] (score 4, diepte 0) My current slippers are Kuru - found them online and they’re great.  Albeit kinda ugly
[nt07ely] (score 4, diepte 0) I’ve had my crocs going on 4 years now. I need arch support and a wide toe box and these things are still so supportive.
[nt2l8jv] (score 4, diepte 1) Are you referring to the clogs style of croc or just the normal ones?
[nt01yi9] (score 3, diepte 1 OP) Thank you! I will look into these.
[nt02ig2] (score 3, diepte 1 OP) Thanks!
[nt06frd] (score 3, diepte 4 OP) Thank you! Thes don’t sound like a bad idea. I usually wear my universal tevas around the house and on walks outside. The plastic Birkenstocks would be easy to slip in and out of and easily washable
[nt07ya7] (score 3, diepte 5) [Here](https://www.birkenstock.com/us/eva-sandals/) are the plastic birks… 

And here are [women’s](https://shopping.yahoo.com/rdlw?merchantId=827d7835-78d6-4491-ae04-c042cab1d6e7&siteId=us-lifestyle&pageId=1p-autolink&featureId=manual-entry&merchantName=Target&custData=eyJzb3VyY2VOYW1lIjoiV2ViLURlc2t0b3AtVmVyaXpvbiIsImxhbmRpbmdVcmwiOiJodHRwczovL3d3dy50YXJnZXQuY29tL3Avd29tZW4tcy1uZWlkYS1ldmEtdHdvLWJhbmQtZm9vdGJlZC1zbGlkZS1zYW5kYWxzLXNoYWRlLXNob3JlLy0vQS04NTI4NTkyNj9wcmVzZWxlY3Q9ODkyNTUyNzYjbG5rPXNhbWV0YWIiLCJjb250ZW50VXVpZCI6IjYxZTk5ZWE5LWE1YTQtNDNmMC1iNmFiLTk3MDNhOGNjZjc5MiJ9&signature=AQAAATGzfnAlgfaTJ1RCIW_KKFyvCv8x5LAdDafCfTvfUC-U&gcReferrer=https%3A%2F%2Fwww.target.com%2Fp%2Fwomen-s-neida-eva-two-band-footbed-slide-sandals-shade-shore%2F-%2FA-85285926%3Fpreselect%3D89255276%23lnk%3Dsametab&itemName=Shade+%26+Store+Neida+Footbed+Slide+Sandals&contentUuid=61e99ea9-a5a4-43f0-b6ab-9703a8ccf792&spaceId=1197812746&uuid=nz4AEQWl7RmzYu234316) and [men’s](https://www.target.com/p/men-39-s-carson-two-band-sandals-goodfellow-38-co-8482-tan-10/-/A-92542334?TCID=OGS&AFID=google&CPNG=Shoes&adgroup=98-0&srsltid=AfmBOoqcUlrQeU4b6L6WLBKqtxySTM9aOLiF5dezjkP5Ji66KqUwe9qTg0s) versions from target
[nt06hbp] (score 3, diepte 4 OP) Thank you! Thes don’t sound like a bad idea. I usually wear my universal tevas around the house and on walks outside. The plastic Birkenstocks would be easy to slip in and out of and easily washable
[nt0bywr] (score 3, diepte 5) My wife and I both do the plastic birks as house shoes. When it's really cold and I need more, I have some north face slippers, but they're not really supportive. Ive been hunting for something for the winter, so following along.
[nt0n9nb] (score 3, diepte 7) I have the plastic birks and I find them to be not quite as supportive as the cork, but perfectly good for in the house purposes. TBH I do sometimes wear them to the beach or something too, and then just rinse them off.

My pro tip is that if you get a style like the Arizonas, you can wear them with wool socks if it is chilly. Fluffy slippers always make my feet sweat even when it's cold, but plastic berks + wool socks is warm but breathable.
[nt1wlz8] (score 3, diepte 7) I have plantar fasciitis and for house shoes they’re perfect. I feel supported and find them comfortable, more than I would have thought. We’re both on our second pair. They lasted about 4-5 years and that was daily wear. Sometimes we take them on vacation for the hotel rooms.
[nt06zfg] (score 3, diepte 3 OP) Thanks for the input. I think I’ll keep the glerups rec in my back pocket for after I’ve found some good supportive house shoes. Then the glerups can be a nice luxury but not my only option.
[nt06clq] (score 3, diepte 1) I also recommend Glerup. You wear with or without socks
[nt0898u] (score 3, diepte 4) If you’re not in a hurry you might wait til after Christmas for stegmann I think they go on sale. I’ve found them tts
[nt0hzyh] (score 3, diepte 1) I’m really digging my Olukai Moloa Hulu slippers although I haven’t had them very long. They feel well made and are super comfy around the house.
[nt3kyf5] (score 3, diepte 1) I second these. I've had three pairs in twenty five years.
[nt19otf] (score 3, diepte 1) I've been thinking of trying this. The Sketcher slip ons or something like boat shoes.
[nt0413k] (score 3, diepte 0) I have been incredibly happy with my Rothy’s (slippers and sneakers) it’s the only slippers I’ve ever had last multiple years and I’m wrapping on year 3
[nt04esq] (score 3, diepte 0) I love the lil bean shearling ones, they last a long time
[nt052ab] (score 3, diepte 0) I like my LL moccasins, they are full leather and no fur.

Eventually I might splurge and get the Russell Moccasin’s Oneida, that one is truly BIFL but $450.
[nt0c1fo] (score 3, diepte 1) Seconding Kuru. I have plantar fasciitis and these are a godsend! I have outdoor Kuru shoes, indoor Kuru shoes (only worn in the house) and two different types of Kuru slippers. I alternate between the shoes and slippers when I WFH. Highly recommend.
[nt06nr8] (score 3, diepte 0) I really like my glerups with the leather soles. I WFH and wear them 12+ hours a day, every day, usually with socks but not always. Had them for about 2 years now.

I head read some reviews of them shedding a lot before I bought, but I never experienced this. I've also found the soles very durable and they formed a nice patina, but no signs of wearing out.

Because they are just felt, not a ton of support.  You could layer in with cushioned socks or an insole if you need, though if you need serious support I'd probably suggest a more structured option like Birks
[nt3z7cb] (score 3, diepte 2) Honestly I get whatever is on sale.
[nt0a0ro] (score 3, diepte 0) Really like Vionic brand
[nt0bjow] (score 3, diepte 0) In the winter I wear Haflingers, and in the warmer months, I wear a pair of Vionic flip flops that have good arch support. As long as your shoes work for you and don't leave the house, I would hope your roommate was comfortable with that. I have just declared some house shoes.
[nt0f3v5] (score 3, diepte 0) Crocs. They are BIFL and comfy as hell. Pair with wool socks of cold temps. I have worn mine basically 24/7 for the last five years and they’re still like the day I first got them (though if you get the patterned ones, that does scuff up - happened to my kids)
[nt0g2zp] (score 3, diepte 0) get slides or slippers made for plantar fasciitis. we are a shoes off household with concrete floors and when I start to get foot pain these help tremendously.
[nt0pc6m] (score 3, diepte 0) Oofos (slippers or slides) 


Not BIFL, but your feet will get happy.
[nt0t2p0] (score 3, diepte 1) Agreed. I wear Birkenstocks to work almost daily, but Oofos are absolutely wonderful at home!
[nt0zk2y] (score 2, diepte 2) Yeah I work from home every day so they pretty much live on my feet.  The only issue I have is that my dog loves chewing on them and he has eaten some of the fibers inside the slipper but that's not uggs fault.  Saying I've had slippers for 3 years doesn't sound super impressive but I've probably put 12 years of normal person wear into them.
[nt05b84] (score 2, diepte 2) I keep faux plastic Birks that I buy at Target for $10 or less (depending on sales, season) in various places in the house, because I can’t stand the feel of my bare feet on wood floors (no matter how clean). I bought my first pair in the kids section for $6 three years ago and they still look and feel brand new! I’ve since bought multiple pairs to keep for guests who want to take shoes off. I can’t believe how much I love them
[nt1bxum] (score 2, diepte 5) Yup, I have plastic Birks for the washability. I also recommend Croc slides, similar to the Hoka slides -- they were a godsend while I recovered from a torn ligament in my foot, and they're not as hideous as regular Crocs.
[nt06f9n] (score 2, diepte 1) [These are fantastic and last quite awhile](https://www.birkenstock.com/us/zermatt-shearling-felt/zermatt-cozyhomeshearling-woolfelt-0-latex-u_3732.html?dwvar_zermatt-cozyhomeshearling-woolfelt-0-latex-u__3732_size=280&region=US)
[nt0n0ov] (score 2, diepte 3) I find the cork footed on Birks to be superior.
[nt5ydbq] (score 2, diepte 3) They still have the Birkenstock support but a layer of wool on them. I find them way more supportive than uggs.
[nt0melr] (score 2, diepte 2) Can't stand a clog or slide style. I need full heel engagement
[nt0kkc0] (score 2, diepte 1) [Birkenstock's](https://www.birkenstock.com/us/naples-wrapped-suede-leather/napleswrapped-suede-suedeleather-272912-evarubber-u_27.html) are what I wear around the house as well.
[nt052yz] (score 2, diepte 2) In the warmer periods of the year, yes, but I don't mind being barefoot either, so if I put them on, its similar to your use case - standing in the kitchen cooking for a while or whatever.  At the moment I have them on with a pair of wool socks though.
(348 reacties met lagere score weggelaten)

=== THREAD 1haun7l ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-12-10  SCORE: 221  REACTIES: 256
TITEL: Best shoes for standing all day
POST (source_id=post):
My (F) job just announced a new policy where we have to be on our feet all day. We are a higher end store and I have plantar fasciitis. Any recommendations for loafers or clogs that will last a longtime while still being fashionable but won’t have me in pain by the end of the day? Any price point

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m1bl04u] (score 410, diepte 0) RN here. I had plantar fasciitis from my previous life in the service industry. 

Run from that place as fast as you can. But be very clear about you are doing this and why with the highest level of management. Some dumbass is on a power trip. 

That being said, two pairs of shoes is my only solution. Cork Birkenstocks, and blundstones with Dr schools insoles. Offer just the right support and hit different pressure points. 

Channing shoes throughout my shift, halfway through- saved my life. 

Good luck. That place is bullshit.
[m1bhedl] (score 277, diepte 0) My recommendation is to get a note from your doctor and provide it to your work place.
[m1bl8ly] (score 249, diepte 2) Get the note. Make them fire you. Sue for discrimination. There is no law against making you stand for 8 hours *if your job requires it*. If you can currently perform your job while sitting, and have been doing so for some time, there is no way for them to prove the job requires standing other than their petty desire to make you do so. An ambulance chaser lawyer will probably take your case. If you're looking for another job anyway it's not a big deal if they fire you.
[m1blna6] (score 88, diepte 1 OP) Trust me I am trying to run😅 switching shoes is a great idea tho thanks!
[m1bhjiv] (score 87, diepte 1 OP) Unfortunately not an option. I am in the process of looking for another job but in the meantime I will do anything to ease the pain.
[m1bmnrj] (score 83, diepte 3 OP) I’m not American:/
[m1bmk7r] (score 69, diepte 2) The ADA says otherwise.  

You're entitled to an accommodation.  They're gonna have a hard time proving that standing is an ESSENTIAL function of your job.  

Go to HR.  Ask for an ada accommodation as ypu are entitled to it.  Go thru the interactive process.  Document your steps. If they don't accommodate ypu somehow, file a claim woth the eeoc for disability discrimination.


Source; I'm HR that handles accommodations for our employees.
[m1bs9kn] (score 69, diepte 2) You can significantly extend the life of your shoes by swapping them out.

If you wear the same pair all day, every day, doing a job that has you on your feet. They can wear out fast from an accumulation of sweat and not being "rested" or properly aired out.

Rotating through 2 pairs of shoes and letting them rest and air out, can make the two pairs last 3-4 times as long as just wearing 1 pair to death. So it can save you money in the long run, and your feet will be more comfortable for longer.
[m1cd3vi] (score 65, diepte 3) You should know that most people don’t have access to affordable medical care. Even with insurance specialist are $50+ a visit in copays.
[m1f6co1] (score 59, diepte 1) PF is a disability and your employer should make accommodation for this.
[m1bl5qv] (score 58, diepte 0) Very very much recommend getting shoes with a wide toe box. My plantar fasciitis was so bad I could barely walk, I had it for about 7 years and it only got worse. A few weeks in foot shaped shoes and I never had foot pain since. I never believed in “magical cures” but this was for me, after years of failed physio and endless inserts and new pairs of shoes. I got Topo shoes at the recommendation of my latest physiotherapist, but any shoe with a wide toe box will help. If other interventions have failed give it a shot! Your feet will be sore for 2 weeks and then they’ll never hurt again.
[m1bsa0a] (score 45, diepte 4) Good point!  Funny/not funny how much Reddit assumes most posters are....

Wishing you the best with this situation and I hope your feet heal but I know it takes a long time.  

I have found Dansko shoes to be GREAT for looking good and standing in when I had PF.  Plus they last forever.  I did have to put a little softer, thin insole inside but the arch support was perfect.  Feet vary, so YMMV too....
[m1bhsay] (score 39, diepte 0) Clove. HOKA. Altra.
[m1dnrj0] (score 39, diepte 2) Stay away from Dr Scholl's insoles. They are cheap for a reason. For planter fasciitis you want to look into Walk-Hero's, Powerstep, or Superfeet (green) brands. A good insole in a supportive shoe can go a long way. 

I work for a foot doctor and she hates Dr Scholl's.
[m1csdsc] (score 31, diepte 4) I looked at your profile and if you’re in Quebec then you have the right to reasonable accommodation under the Quebec charter of rights and freedoms. 



The point still stands. Go to a walk in clinic, get the note, talk to your employer IN WRITING about accommodations.
[m1bhv45] (score 27, diepte 0) Im a nurse on my feet all day. Other nurses ask this all the time but everyones feet are different. If you work on your feet you really need to try on a bunch of shoes to figure out what works best for YOU and then buy new ones every 3-5 months. It sucks but they wont last and your feet will be happy in 10-15 years if you take care of them.
[m1cm1ej] (score 25, diepte 1) Hokas for sure! I had PF for years. The cushioning they provide allow your PF to heal. PF is an overuse and over-tight chronic injury. You can also get good quality insoles from a running shop. 

If you actually want to heal your plantar fasciitis, I would do 15 minutes of stretching a day focused on calf and hamstrings. When these muscles are tight they make your arch tight. When your artist is tight and then you walk on it all day, your plantar fascia basically gets ripped from your muscle. Then you get inflammation which does it even more. This is the nature of PF. My PF never healed long term till I fixed this overtightness in my calves and hamstring and being on your feet all day will make these muscles tight.  Do 2 minutes per stretch per side. This will give you more than 11 minutes of each stretch per week and you need around 11 minutes or more of stretching per week to actually affect tendons and fascia which is where chronic tightness lies. Stretches to do: stand and bend to touch your toes, place your toes on the edge of a stair and press your heel down, sit with legs spread and reach for one leg legs, use a foam roller to roll your calves or get someone to do this to you with a rolling pin. 

Also get yourself a lacrosse ball or some other tennis ball sized hard rubber ball and roll your feet everyday while you brush your teeth. They make spiky (not sharp, dull spiky) versions of plastic balls too. You can graduate to using one of those once you’ve been rolling with the other ball for a few weeks. Roll firmly but not so much that it’s painful. Start gentle if needed. This rolling helps loosen the fascia and stretch it so your muscle can heal with your fascia and your PF can actually subside. 

I say all this bc I suffered for years all while working at Starbucks on my feet all day. Supportive and cushioning shoes will help your pain but your PF won’t go away if you don’t solve the root problem and most people don’t know the solutions for it are pretty accessible and doable. Good luck out there!
[m1bjfq0] (score 24, diepte 0) If you’re getting sneakers, don’t underestimate the impact of good quality socks on the comfort for hours. I can definitely tell after a day of walking if I have a good pair of socks on or not. I’d recommend looking at what nurses use. I’ve personally heard great things about clove and hoka. Best of luck on the search!
[m1cyevb] (score 17, diepte 3) This is bad advice. Feels vindicating to say, hell on earth to live through.
[m1bvrzc] (score 15, diepte 5) This is an insane take and totally incorrect. By most, you must mean EU and maybe South Africa and then hardstop.
[m1blhmm] (score 14, diepte 2) Thicker socks that are a wool blend like darn tough or smart wool or omni-wool.
[m1d4myk] (score 14, diepte 1) Blundstones with fancy insoles, Birkenstocks, and crocs are what keep me going as well.
[m1drv0c] (score 13, diepte 3 OP) Lol I have tried them and can confirm they do not help 😂
[m1c460z] (score 12, diepte 7) From your link I learned that the vast majority of humans on this planet have less worker protections than the US.
[m1bi43g] (score 12, diepte 0) I’ve had good luck with Sanitas and Danskos. They both have clog and clog-in-disguise-as-nice-shoes options. Good luck!
[m1gzno1] (score 12, diepte 2) This is the correct answer
[m1bq2d8] (score 11, diepte 2) Right, YOU love Hoka Bondi. I hate HOKA but i love Asics. Everyones feet is different so the best thing for that person to do is to go try on a bunch of shoes and figure out what works best for them.
[m1cp484] (score 11, diepte 1) This would be my go to as well. Altras in wide are the most comfortable cushioned shoe I own, personally I prefer them over my topos. I think transitioning to a true barefoot shoe over time from alrad would help even a basic cheap one from Amazon as a starter.
[m1dg89d] (score 9, diepte 1) For most teachers it's the alcohol
[m1brfec] (score 9, diepte 1) Seconded; am nurse. Compression socks are your bestest friends, second only to your shoes. They’ll make being on your feet all day well-nigh tolerable.
[m1cwqsl] (score 8, diepte 3) They will just fire you for another reason.
[m1cd4de] (score 8, diepte 1) Hoka. I’m a PT and only wear hokas as does everyone in my office
[m1cs7dw] (score 8, diepte 2) OP listen to the above.

Shoe choice might help mask the pain / get you through the day. Addressing the problem will pay dividends everyday henceforth. 

Only addition I'd add: get WIDER shoes. Let your toes spread out.
[m1bi015] (score 7, diepte 0) Birkenstocks got me through 30 years of teaching
[m1bk6rd] (score 7, diepte 2) Bombas and darn tough would be good ones to try
[m1hfyx7] (score 7, diepte 3) Superfeet Copper are specifically for PF and were a godsend for me personally
[m1fb2sr] (score 7, diepte 1) Changing shoes mid shift feels so good. Highly recommend doing it
[m1bonuv] (score 6, diepte 3) I mean I’m not familiar with other countries laws enough to state that but maybe they can?
[m1dbibk] (score 6, diepte 4) most people? you are assuming the poster is american
[m1eljod] (score 6, diepte 5) OK, to your point, people with access to socialized healthcare usually have to wait a long time to get referred for a specialist and then they have to wait to see the specialist after they’ve been referred. “ Just get the letter.” isn’t immediately actionable advice for
Someone who is in pain.
.
[m1dh8du] (score 6, diepte 4) If you provided a note - dated, and they fire you; they can lie about the reason, and you can still sue with evidence of the date of the policy change, date on the note, and date of termination.
[m1bhkjl] (score 6, diepte 0) The most comfortable shoe I’ve ever had was by SAS, Twin Slip On Loafer. They aren’t cheap ($175) but they wear well. They the only shoe that my feet didn’t hurt at the end of the day. I also had plantar fasciitis. Another style might be more comfortable for your particular situation but I swear by SAS.
[m1bjj6j] (score 6, diepte 1 OP) Any tips on how to find the right socks?
[m1c3m5n] (score 5, diepte 7) My lord, you absolute (sorry) moron! 25 above. Over one hundred below. The over one hundred is a majority. The 25 is a minority. It is a minor percentage RELATIVE to the amount of countries that are worse. ‘Minor’ is a relative term.

Makes sense?
[m1czybm] (score 5, diepte 4) Put that in your post to provide a full and accurate picture of your situation.  


Canada has workplace accommodations as well.   Research your rights before moping here that you can't do AnYtHiNg other than quit or get a solution that likely won't address your actual needs of needing to not be on your feet for your entire shift.   

Literally 10 seconds of googling brings me to a 2024 publication by the Canadian Human Rights Council that addresses accommodations at work due to physical or mental disability. It's practically a cut and paste of the ADA here in the states.
[m1bldou] (score 5, diepte 1) I love my HOKA Bondi shoes. Like standing/walking on a cloud.
[m1bhz9f] (score 5, diepte 0) Also, I highly recommend getting toe separators and wearing them at home
[m1bmj71] (score 5, diepte 2) I agree. I’ve been wearing them since the 90’s when Danskos were rebranded Sanitas. Since Dankso became their own shoes I’ve had both and prefer Sanitas.
[m1biwo7] (score 5, diepte 0) I’m a big fan of Oofos
[m1cd2wt] (score 5, diepte 0) Hokas!!!
[m1cqok2] (score 5, diepte 0) This is not about standing or about shoes,  this is about Plantar Fasciitis (PF).  I suffered PF for over 20 years,  tried all the different inserts I could find at stores,  none worked as I had hoped.  Eventually I went to a Podiatrist,  the took plaster casts of the bottom of my feet.  Then,  a week or so later I went to pick up the orthotics.  They are hard smooth plastic inserts that fit in my shoes.  They look like they would be uncomfortable but they are the "cure".  An absolute life changer for people with PF,  as in no more pain ever. 

Just wanted to pass this along to let people know you don't have to live with the pain.  And as I can attest,  painful feet can ruin your day and your outlook on life.  The only drawback is they cost about $400. and my insurance wouldn't cover them,  still if I lost them I would rush to buy new ones.  The other thing I want to mention is when I wear sandals I wear the brand Vionic without any pain.  They are a bit expensive but again worth every penny.
[m1cmi5y] (score 4, diepte 6) Danksos are the worse for me 🤣
[m1bxzrl] (score 4, diepte 5) This guy thinks Europe and US is the entire world lmfao 

A minor percentage of the world has better workers rights than America. Not ‘pretty much everywhere else’ dumbass lmao
[m1cnq0w] (score 4, diepte 2) If you have a note from your doctor saying that you are medically not capable of doing that, I'm pretty sure it would be *highly* illegal for them not to follow it. And if they fired you, you could very easily go after them for discrimination.

But, as someone who has also dealt with planter fasciitis in the past, I'd recommend getting insoles! You will need to replace them every few months (when things start hurting again), but it helps soo much! 2 I've used and had success with are the Dr Scholls Planter Fascitis ones, and (my personal favourite) are Mega Comfort Personal Anti-Fatigue Mat ones. 

Shoes were never the solution for me. It doesn't seem to matter much beyond better quality shoes feeling a bit better. For me, it was all about the insoles. Flat feet is the main reason I have it flare up from time to time. But with the right insoles I honestly rarely have an issue with it anymore.
[m1bl0no] (score 4, diepte 1) Yup.  The same answer from us in hospitality.
[m1biypg] (score 4, diepte 0) Birkenstock clogs: Boston, Tokio (has heel strap), Kay (has heel strap that flips over if you don’t want wear it)

Red Wing: Iron Ranger, Classic Moc Toe

I own all these except the Kay, and I am a teacher who has had plantar fasciitis and metatarsalgia before.   My feet are extremely picky.
[m1ewljg] (score 4, diepte 2) 20-30mmHg. Anything lower than that will feel kind of nice but won’t really be very effective, anything higher than that isn’t necessary or recommended unless you have serious lymphatic or venous return issues.
[m1blc27] (score 4, diepte 0) Get a golf ball (and w backup) to discreetly roll your feet on during down time.
[m1bsn2l] (score 4, diepte 0) Prescription orthotics.  And shoes with laces.  Service Oxfords can be a good choice if that's what you need to have a structured shoe with laces that meets your dress code.  Running shoes are great.  Work boots are alright.  I bet a hiking boot would be great but I tend to skip from running shoes to work boots.
[m1cmle2] (score 4, diepte 0) Good luck finding another job. That’s your best course of action. Employment laws vary all over and no matter what others say, the laws are what they are. At best, you’re entitled to “reasonable accommodations” but that doesn’t mean they have to keep you either. I’d still stick it out until you find another job or get terminated. You should still be able to collect some sort of unemployment compensation. Don’t get hyped on everyone saying you can sue them for everything they got. That’s just simple not true. 99% of all cases like this only go before arbitration and not court. Since you said you are already looking for another job, it doesn’t sound like you want to be there anyway.
[m1ez0g5] (score 4, diepte 0) If you’re able to, consider getting custom made orthotic insoles. They’re often very pricey depending on your health insurance situation, which is why I say “if you’re able to”, but in my experience, they make more of a difference than the shoe. Yes, the shoes matter a lot, but a custom orthotic insole will change your life. 

I once had a job that required me to be on my feet for 9 hours a day, actively moving around most of that time, not allowed to sit or lean during the rare down time. I had plantar fasciitis, and I was extremely overweight at the time. I cried just about every night when I came home from work due to the pain, and could barely walk at the end of the day. I got the best, most expensive sneakers money could buy and I was still in pain. Finally got some custom insoles to go with the shoes and within a week or two my pain had improved by probably 80% or more.
[m1dp8uk] (score 3, diepte 3) > If you can currently perform your job while sitting, and have been doing so for some time, there is no way for them to prove the job requires standing other than their petty desire to make you do so. 

If the store fundamentally changes the role for all employees who are in the same position, there's not much of a case for discrimination to be had here.  We don't have much to go on here, but like, for example - maybe it's a store where previously you sat down at a table with a customer to discuss what they wanted using a computer, but they remodeled all their stores so that they're now standing counters only.

> An ambulance chaser lawyer will probably take your case. 

If you need an ambulance chaser lawyer, you probably don't have much of a case to begin with.
[m1c7f2q] (score 3, diepte 5) As the above poster said, feet vary. My feet HATE Dansko's but I love Birkenstocks *after* I break them in (it takes a few weeks). I also like Alta running/tennis shoes- not sure what industry you're in or if they are available in your country. OP, I hope you find something. I know the pain is awful until you get relief.
[m1inq5u] (score 3, diepte 6) Most subs that are not country related are mostly American….   After all most of the site is in fact American.
[m1c5f4v] (score 3, diepte 4) Great! 

That's a good start. Where are you from?
[m1czyd1] (score 3, diepte 2) Physio is the best way to fix the pain.  They will give you exercises and stretches so the plantar fasciitis doesn't come back.
[m1cshlo] (score 3, diepte 1) I have two pairs of SAS and they are great and have held up really well (a few years now, but I don't wear them daily).
[m1bhoih] (score 3, diepte 0) Shoely custom insoles - remove shoe’s original insole and replace with Shoely. Buy shoes bigger than your foot, half a size is usually good. Lock Laces.
[m1bzpd8] (score 3, diepte 1) +1 Hoka. Recently converted from brooks ghost and kayanos
[m1gw4q1] (score 3, diepte 3) Altras give all the cushioning of Hokas while having the wider toe box. They're awesome
[m1bi8vu] (score 3, diepte 1 OP) Are Danskos worth the hype in your opinion?
(217 reacties met lagere score weggelaten)

