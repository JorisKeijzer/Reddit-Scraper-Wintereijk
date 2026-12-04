# Label-batch batch_0218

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
Schrijf het resultaat naar `batch_0218.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 8onmji, s0w362, 8hvpv4, 1ja2zto).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 8onmji ===
SUBREDDIT: r/Chefit
DATUM: 2018-06-05  SCORE: 14  REACTIES: 49
TITEL: Advice needed for painful feet
POST (source_id=post):
Hi everyone. I’ll keep this short. My boyfriend just started his first BOH job as a line cook. The job is obviously physically demanding. Besides manageable back pain, the worst is his feet. They always seem incredibly painful after service and morning after. I’m trying to look into ways that could help prevent or alleviate this. Also, he’s wearing the [Crocs Bistro Clogs](https://www.crocs.com/p/crocs-bistro/10075.html?cgid=wide-work-shoes&cid=001#q=bistro&start=1) which I believe is highly recommended. 

I would really appreciate any advice. Thanks!!

Edit: I’m thinking foot baths/soaks or maybe comfy slippers but I’m not sure. Yoga and stretches are helpful for his back but foot massages haven’t helped much.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e04r355] (score 15, diepte 0) I love dansko’s or mozo nonslip clogs and I replace them every year. I also soak my feet in very hot water with tons of epsom salt, I usually buy 20 pound bags at a time from Amazon. You can then add whatever essential oils you want, I’m also a fan of using inexpensive bulk green tea in my soaks. Follow up with a cream that has arnica and maybe even calendula.
[e04t0ev] (score 12, diepte 0) Switch to birkenstocks, they make non slip kitchen clogs and have cork soles that form to your arch.  The soles will wear out before the shoe does but after about two weeks in them he won't want to wear anything else.  All day on my feet and that's the only thing that doesn't hurt.
[e04sna8] (score 11, diepte 0) I know kitchens are hot, but consider compression socks. Yes they're expensive but if you're on your feet all day, they make life livable. They usually go up to the knees, and will be hot as hell, but end of the day you will thank morning you.
[e04rvuq] (score 7, diepte 0) Shoes are the best long term fix. I am under the belief you have to find shoes or insoles that match the arch in your feet. It helps wonders. Instant relief. I also only wear my shoes at work. I’ll wear my normal shoes on the way to work and put them back on when I’m clocked out.
[e04snwi] (score 6, diepte 0) Some good advice here already. Ditch the Crocs, especially if your boyfriend has flat feet. Zero arch support. Solving the foot pain will probably help with the back pain - particularly if it is lower back. Upper back/shoulders is probably posture & general lifting/reaching/poor ergonomics.

Also, once the shoes are figured out force him to go get a pedicure (I basically told my family that if they don't want to get me scotch for my birthday, gift certificates for pedicures are a good alternative). Really helps keep the feet happy, and during my first one it was discovered that I had a callous which pressed against a nerve when I stood - and that was why my foot alternated between numb and painful.
[e04tx2m] (score 6, diepte 0) Tough to hear but after you have him do everything these guys said (all good advice) they’re still gonna hurt after those long days. Honestly, you just gotta get use to it. I been cooking for ten years and my feet never hurt any more no matter what shoes I wear. It might take a few months but he won’t notice it any more, promise.
[e04r6h8] (score 5, diepte 1) They also sell pretty cheap foot bath massages on amazon.
[e04v50n] (score 5, diepte 0) I would recommend that he makes sure he is wearing the correct size of shoe. As one gets older and works on concrete for longer, your feet can spread out a bit. If his foot is being measured for shoes before he works a shift, spreading and swelling could cause his shoes to fit too tightly.
[e04ypiw] (score 5, diepte 0) [Crocs Bistro Clogs](https://www.crocs.com/p/crocs-bistro/10075.html?cgid=wide-work-shoes&cid=001#q=bistro&start=1)

Just no.
[e04vymx] (score 4, diepte 1) It won't be a problem with your health inspector but more so an issue with your employers liability insurance. If you slip or fall and don't have non-slips on they won't have to pay out anything if they don't want to, especially in a larger corporate environment.
[e04r99r] (score 3, diepte 2) Oooh. Definitely going on my wishlist.
[e04tyfn] (score 3, diepte 1) I've been wearing them for years. I absolutely love mine. They also have a synthetic sole option as well. The cork is nice because it molds to your foot like you traditionally think of a birk to do, but the synthetic i switched to because at the time I was working in a rather grease filled environment. Felt a little "cleaner" after 3 or so years of use, and almost as comfortable. Now that i'm at a new spot, my next replacement will probably back to the cork.

tldr

10+ years wearing them, A+
[e05szc1] (score 3, diepte 2) good point but I’m not the lawsuit type and I have never fallen 


my feet sure are comfy even after 14 hour days
[e060qij] (score 3, diepte 3) I thought the same until I was elbow deep in a hot fryer one evening and that was with slick resist shoes
[e05ggfc] (score 3, diepte 1) This is what I wear. The insole is replaceable, and you can run the shoe through the dishwasher to clean it (minus the inserts). Most of my co-workers wear the leather version.

If you are looking at a shoe with laces, I got some Sketchers with memory foam supports that I wear to and from work. They feel like heaven for my sore feet.
[e04w8ai] (score 3, diepte 0) Buy the right shoes for his feet, not the most popular ones. I would go through cheap non-slips in 2-3 months because of cost and I finally spend more than $40  on some Dr. Scholl's and it's been a world of difference.  Im not necessarily recommending them but just saying I shopped around for about 2 years to find them at Famous Footwear. Once I wore them, they actually forced me to get new  regular shoes cuz my daily shoes were so worn that when I wore them after my new work shoes I was getting back pain. Also I tried boots once and after the insoles wore out I had to get sent home one day because I was in so much back  pain. I went and bought new shoes that evening and everything was better the next day.
[e053y29] (score 3, diepte 1) I've worn every different type of shoe from cheap to insanely expensive... Dr Scholls for the fucking win. $60 at famous and they have lasted me 10x longer than any other shoe.. I finally bought a second pair exactly like my initial one when the front finally got a small hole. You can swap the insoles out extremely easy which helps alot. I was starting to suffer from plantar fasciitis and while I still get achy feet sometimes ... cause its just gonna happen after 12+ hour days on your feet.. my fasciitis hasn't flared up since I got the Dr scholls.
[e05ekrx] (score 3, diepte 0) Danskos are way better than crocs for both arch and ankle support as well as back support.  Also, foot stretches and back stretches before and after shifts was a life changer for me.  Also, doing core and leg strength training is supposed to be a huge help, but I was always too lazy to do that lol.
[e04r5qd] (score 2, diepte 1 OP) thanks so much!
[e04r7jz] (score 2, diepte 2) No problem! :)
[e0541u8] (score 2, diepte 1) I agree with everything here but the laces.
[e05ubqw] (score 2, diepte 2) To be fair, these days I spend a lot of time FOH.  Wore crocs when I was really grinding it out on the line, I regret it.
[e04uuah] (score 2, diepte 0) [I’ll just leave this here ](https://www.amazon.com/gp/aw/d/B000XDMHKK/)
[e04v9tx] (score 2, diepte 0) I started out wearing running shoes but found after a week that... well.. they arent watertight, no actual protection from stuff falling and my feet still hurt after service. Switched to these actual safety shoes.
https://www.amazon.co.uk/Ejendals-9548-42-Exalter-Easyroll-Safety/dp/B01GJKFTQO/ref=sr_1_17?s=diy&ie=UTF8&qid=1528175030&sr=1-17&keywords=jalas+exalter Sure they are on the pricier side but god damn are they the most comfortable shoes I´ve ever owned.. 

May I ask what he did before he started working in a kitchen? Personally my feet got kind of used to being stood on all day.
[e05q1ng] (score 2, diepte 1) I don't really get how someone could try on a pair of those more than once and think "hey this might be good for my feet"
[e04zt5t] (score 2, diepte 0) To be honest the foot ache goes away after a few weeks for me.
[e050g2n] (score 2, diepte 0) I'm a lurker and not a chef. I'm a server. I have really bad plantar fasciitis. I love Johnson's foot soap after a rough shift. I also have these neoprene things that go over my socks/heel area and really help absorb the shock. Get some good insoles (don't cheap out), and good shoes. 

I stretch before getting out of bed. If I don't, my feet seize up and I fall. You can get a spiky ball for him to use to help massage his feet. I got mine on amazon. Compression socks are a lifesaver also.
[e05171z] (score 2, diepte 0) Get decent inner soles for his crocs, maybe even get some better chef shoes. Theres better brands that cost  a bit more. Fixed my back pain in like a week but nothing stops sore feet. They hurt like fuck at the end of every day forever Im finding. 
Edit: Birkenstocks!!!!
[e0530r5] (score 2, diepte 0) Need to learn to distribute weight while standing... A wider stance to help even out the weight will help feet and back problems... Was the first thing my chef told me when I started cooking "your back won't last a few years if you keep standing like that" and the pain goes away after awhile... I work 65+ a week and it's just normal to me now. Custom soles help too. I went to a place that has you stand on a sensitivity pad to see your hot spots.
[e053s96] (score 2, diepte 0) superfeet.com
[e053vrz] (score 2, diepte 1) more specifically https://www.superfeet.com/en-ca/insoles-and-sandals/copper

crocs are good but you need stable support on your heel, crocs don't provide that which messes with your spine which leads to back pain
[e054dzf] (score 2, diepte 2) or [Birkenstock](https://www.birkenstock.com/us/the-blue-footbed-tradition-/fussbetttradition-insole-0-0-00-u.html?dwvar_fussbetttradition-insole-0-0-00-u_color=1105#start=1) makes a sole for off brand shoes their cork footbed molds to your foot overtime and provides great support
[e054l7w] (score 2, diepte 3) it's not about how soft or squishy a shoe is that makes it comfortable it's all about support and fit, my sous chef wears these https://www.sikafootwear.ca/product/sika-birchwood-comfort-clog-open-back/ they're basically wooden clogs
[e056k9y] (score 2, diepte 0) Birkenstocks the cork and leather ones are so are unbelievably good. If the hose down at the end of each service keep his plastic shoes to change into... they are waterproof but just save them where you can.
[e058xm9] (score 2, diepte 0) It takes time to get used to it my first month sucked balls.
[e05bje5] (score 2, diepte 0) Retired chef here.  You’ll never completely get rid of foot and back pain.  It’s part of the grind. I’ve been out of the game since 2015 and I still have back problems. What helps with feet soreness is to sleep on your back with a pillow under your knees and feet slightly elevated. When I started doing that my feet pain gradually went away. Also, arch support is key. Get light shoes and arch support insoles.
[e05meev] (score 2, diepte 0) I wear skate shoes or Birkenstocks. Clogs like that are a feet killer. Get him out of them ASAP.
[e06y4d2] (score 2, diepte 0) Ditch the crocs. They're poorly made and have no support. 

That being said there is no one brand that makes the best kitchen clog. Shoes are made around something called a last which is supposed to mimic the shape of a foot. Every company uses a different shape last, which is why most people go up or down about half a size depending on brand. 

The best advice for someone with foot pain in the kitchen is to spend a day or to going to stores and trying on all of the commonly recommended brands to see what actually fits best, then getting a good insole for cushion where you need it.

The second best piece of advice I've received about kitchen shoes is get two pairs and alternate wearing them. Even if they're the exact same shoe they will develop slightly different hotspots which will cause a lot less soreness than standing in the same pair of shoes with the same hotspots for 45-50 hours a week. What I do is get one pair every year which becomes my weekend shoe since it's got more cushion than the ones I've been wearing the past year, and my ones from the previous year get worn on the weekends(I also keep a retired pair in my trunk for the inevitable day I show up to work and forget my shoes). 

As for recommended brands there's already a ton in the other replies, but I personally love Merrell. They're actually a hiking footwear company and they're the only hiking boots I buy anymore, but they make a nonslip clog called the Jungle Moc Pro that I've been wearing the past 3 years.
[e06yyqr] (score 2, diepte 0) Birkenstocks. Hands down
[e0czuoy] (score 2, diepte 0) okay so i fucking love my PF Flyers. i bought them off direct off their website but [Shoes For Crews](https://www.shoesforcrews.com/sfc3/index.cfm?changeWebsite=US_en&route=c_store.viewDetailsOfProduct&partnumber=44520) seems to carry them. they’re like Converse but made by New Balance and they’re the shit. Instantly helped my foot pain, especially their hi tops because they did a good job of supporting my ankles.
[e0ilmq3] (score 2, diepte 0) I highly recommend Superfeet insoles. They've saved me!
[e04rbst] (score 1, diepte 0) So they are ugly as hell and harder to clean, but [These](https://www.academy.com/webapp/wcs/stores/servlet/Product_10151_10051_863282_-1?campID=1331720815&groupID=52067955263&device=c&productID=025102799&gclid=Cj0KCQjwxtPYBRD6ARIsAKs1XJ6OCpSIiQqx0M-Z-yEgka0B7jQ-EpNw1nKj141cvVIpqpkUSn9Z8PQaAu9tEALw_wcB) are super comfy. Also, my wife got me custom orthotics for my birthday which are amazing.  You step into a box of styrofoam and mail it in to have them made.  Crocs are garbage as far as support goes.
[e04rqep] (score 1, diepte 1 OP) thank you!
[e04u8it] (score 1, diepte 0) honestly i have never once had a problem with the health inspector wearing running shoes so why not wear them?   


  
i buy a pair of Asics GT series \(what i've run on since highschool\) once a year and my feet always feel great
[e064uwj] (score 1, diepte 4) I definitely get this 


but life is an inherently unsafe endeavour and you die at the end so I just prefer to be comfy and have a great controlled slide game.
[e05bt96] (score 1, diepte 1 OP) He used to work as a server but before this he wasn’t working for a while. This is just the first week so I’m hoping that he’ll get used to it too.
[e04w2df] (score 1, diepte 0) Double up on socks. One pair ankle, other pair crew size or higher. Yes it may be hotter but more support for me at least. I also wear KLOGS BISTRO non-slip.
[e053y6c] (score 1, diepte 2) Hey, Zimbadu, just a quick heads-up:  
**alot** is actually spelled **a lot**. You can remember it by **it is one lot, 'a lot'**.  
Have a nice day!

^^^^The ^^^^parent ^^^^commenter ^^^^can ^^^^reply ^^^^with ^^^^'delete' ^^^^to ^^^^delete ^^^^this ^^^^comment.
[e06yxbi] (score 1, diepte 1 OP) Thanks!

=== THREAD s0w362 ===
SUBREDDIT: r/bartenders
DATUM: 2022-01-10  SCORE: 37  REACTIES: 49
TITEL: No bar mats! My back and feet are killing me.
POST (source_id=post):
There’s no bar mats and I am trying to find a pair of shoes that I can wear behind the bar. Almost every article I read, recommends Doc Marten boots. I just can’t imagine working in boots all day. Does anyone have any shoes/sneakers that has worked for them? If anyone suggests Doc Martins then maybe there is something to them??…

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hs4l3l6] (score 55, diepte 0) I wore docs for a decade. The soles are bulletproof, alcohol eats away at most footwear, docs arent phased at all. If you keep them properly maintained by cleaning and oiling they should last you years.

Two things to note. They have tl be broken in. The besy way ive found is the freezer method. Fill a gallon ziploc w water about halfway. Put it in the boot so the water is filling the toe then put in the freezer. The expansion will loosen them. When defrosting stand the boot up on the toe. (Id just lean them in a corner.) Repeat 3-4 times and they should be good to go. And insoles are necessary.
[hs4ko43] (score 22, diepte 0) I used to bartend in boots, but when my last pair gave up I couldn't face breaking in a new pair and having blisters whilst on shift. Since then I have worn skate shoes and have never looked back. Decent skate shoes are designed with grip, support and durability in mind, so for me they fit the bill. Over the past 5 years I have bought 5 pairs of shoes for work, and have only had to replace them as they began to look worn out.
[hs4iiao] (score 15, diepte 0) Personally I like boots in general. More ankle support, tougher top from falling objects, less likely to absorb water and more floor grip to name a few reasons. Shoes for summer boots the rest of the year for me
[hs4r0ja] (score 13, diepte 0) I wore boots but also found some nice shoes on Shoes for Crews. They sell nonslip versions of New Balances and few other brands including docs as well as their own brands. Bought a pair of boots from them I wore almost everyday for a year and half between working the bar and doing my EMS/Paramedic shifts
[hs4lb3d] (score 11, diepte 1 OP) Wow thank you!
[hs52a4z] (score 10, diepte 0) I also always suggest Docs BUT never without also suggesting some sweet sweet Dr. Scholls inserts.
[hs55kkk] (score 9, diepte 0) I’ve worn shoes for crews for years. Light weight, most are water resistant, and they have a lot of styles that don’t look like “bar/restaurant shoes”. I hate bar mats, and my feet and legs feel fine after shift
[hs7px2q] (score 4, diepte 2) Don't miss the part about insoles. Buy big, get cushiony insoles.
[hs5eigc] (score 4, diepte 0) I work at a bar that has no bar mats on concrete flooring. The refrigerators won’t open if we put down mats cause a sadist built the bar. Anyways, I wear vans for makers old skool shoes. They are non slip, have comfortable in soles, and didn’t take too long to break in. Four months in and they can rock a four day week and I don’t feel it in my back or knees as much as I should. Also anything with cloudfoam by adidas worked well for me in the past.
[hs589s7] (score 3, diepte 0) I wear boots then better insoles I just buy on Amazon. My current pair of boots have done me for about 4 years, not including lockdown.
[hs58f7h] (score 3, diepte 0) Put a pair of super feet insoles in whatever you find the most comfortable. They’re very supportive and take some time to get used to, but well worth the 50ish bucks. Green ones always worked for me
[hs70g5z] (score 3, diepte 1) Buy bar mats then cut out where the fridge door swings
[hs5kbt6] (score 3, diepte 0) Do you have your own station/well or do you shift up and down the bar? A few bars here in Houston have gotten rid of bar mats for cleanliness sake but each bartender has their own individual mat at their station for comfort.
[hs5o72r] (score 3, diepte 0) You have to take care of whatever you wear. Many swear by Docs. The uppers take a beating all the time. Wipe them down after every shift with a warm, damp sponge. Keep them oiled. I've always liked the mink oil/silicone blends. The real trick to every shoe is making sure the insoles ***work for you***! If not, replace them with ones that do. The insoles should be replaced after about 6 months of full-time use. Prescription orthotics will last much longer.
[hs6qj0h] (score 2, diepte 1) Interesting method - I’ll have to try it!
[hs4olxz] (score 2, diepte 0) I've been working in steel toe boots for years and will not be going back as long as I can help it
[hs6mbbx] (score 2, diepte 1) Second this. 

Waterproof, oil resistant, non-slip bottoms. Mine even have an anti-fatigue gel layer in them.
[hs8kx5z] (score 2, diepte 1) Been wearing a canvas skate shoe version of shoes for crews. For year and a half.  Just bought new pair because the old pair is looking dingy. Definitely recommend.
[hscm7pu] (score 2, diepte 1) I too, despise bar mats. People always say it saves their knees. For me it makes my knees over extend and I’m tripping on the corners of them all night.
[hsdxyyd] (score 2, diepte 5) I have hard soled red wings that are non-slip. They arent mutually exclusive
[hs5g0gv] (score 2, diepte 0) Recently made the switch from docs to timbs. The price is similar and the quality on docs has dropped in the last couple of years, my last two pairs made it a year before the glue holding the sole to the leather just dissolved.

Currently 2 years into this pair of timberlands and other than some serious discoloration from bar grime, they're doing grand.
[hs5qeh0] (score 2, diepte 0) I wear Fila slip resistant sneakers, I've also learned to invest and buy insoles too, works wonders
[hs5r9x9] (score 2, diepte 0) Copper compression socks!! I wear ones that come up to just below my knees and they have saved my feet, calves, and lower back. Notable difference between these and regular socks. Everyone’s told me to invest in some Doc martens. One day, one day. But the compression socks are affordable and they do work!
[hs5s6h4] (score 2, diepte 0) I loooooooove my docs. They're so comfy and they have the added benefit of making you feel/look tough if you need to assert yourself.
[hs61ahz] (score 2, diepte 0) Another voice for boots. I go with lightweight, composite toed, slip resistant, military style myself. You can put a mirror shine on them if it's appropriate to your venue.

Lighter than the traditional docs.

I also buy them two sets at a time. I rotate them every shift. My feet sweat and I prefer that they get all the way dry before putting them on again. Swamp foot is eww.
[hs64t4s] (score 2, diepte 0) Get your manager to get you fatigue mats. Pester them. They work.
[hs68793] (score 2, diepte 0) I personally use hiking boots, get a nice pair (~£100-200) and they'll last too. Most of em are water resistant which is also a bonus. Plus I don't get sore feet on the walk to a from work!
[hs52x1u] (score 1, diepte 0) Birkis
[hscr1j5] (score 1, diepte 2) That, and if the don’t cover every inch of floor, that little step down all day/night is terrible. And if they get too much water under them? Forget about it. Just wear good shoes. Problem solved
[hsdq6i7] (score 1, diepte 3) Im saying. Hard soled shoes worth the break in period
[hsdqgsx] (score 1, diepte 4) Not for me. Refuse to wear anything that isn’t nonslip. Bruised my coccyx once. Never again. That shit was terrible
[hse5nak] (score 1, diepte 6) Never seen such a thing. I do have some keen boots that are allegedly non slip, but they don’t hold up to a dish pit
[hs8epqb] (score 1, diepte 2) The low boy fridge has millimeters of clearance and the walk way is big enough to open the door so we can’t cut them. If we did it would be like a foot wide strip running the length of our rail just for our toes
[hs5fub0] (score 1, diepte 0) Birkenstock service clogs with replaceable cork inserts.
[hs5g3bi] (score 1, diepte 1) Will say that docs had better grip while they lasted though.
[hs60m6u] (score 1, diepte 1) I suggest every 3 months for insoles when you work venues with no floor mats. Relatively cheap "fix" when it's taking a toll on your back, knees and feet.
[hs68jnr] (score 1, diepte 2) As it's been over 20 years since I've worked without decent mats, you'll get no argument from me. Even at $20/pair, 4x a year, a new set of insoles is cheaper than PT or a chiropractor.
[hs5tuok] (score 1, diepte 0) I wear Timberland's with Dr. sol inserts.  Boots are waterproof.  A million times better than tennis shoes
[hs5tzdc] (score 1, diepte 0) Compression socks, and any shoe that doesn't have a lot of twist to it (grab it from the heel and toe and wring it out, it shouldn't twist).  


Spend 30 bucks on some inserts that aren't dr scholls, and you'll be good to go.
[hs5vjrj] (score 1, diepte 0) I got a pair of expensive (~$45) shoe inserts when I worked standing all day behind a deli counter, and it changed my life. My back and feet felt so much better.

I just put them in my Reebok classics
[hs5ywly] (score 1, diepte 0) I wore Nike air Monarchs for years. They weren’t officially non-ship but they worked. A pair would last about a year and I’d get a new pair every Christmas
[hs5zasc] (score 1, diepte 0) I used to rock AF1s and resigned myself to spending $130+ on shoes every 6-8 months. Got into blundtstones about a year ago and I truly think you could set these bastards on fire and they’d somehow be more comfortable (though I will say they took about a week to break in)
[hs6co9h] (score 1, diepte 0) Doc Martens in Pascal leather, orthotics, and 15-20 mmHg compression socks. I like to throw on an extra pair of cotton socks for cushioning. 

With this setup, I can get through a 12-hour shift without any of the foot, leg, or back pain that used to plague me when I wore sketches and socks.
[hs6icic] (score 1, diepte 0) Danskos for life! Invest in your feet.
[hs6ixql] (score 1, diepte 0) Docs for life! Ive seen people giving advice on how to break them in without having blisters and the method ive used is to fill a bathtub or bucket with lukewarm water, put the shoes in the water and then on your feet as tight as you can. Sit there in the water for a few hours then wear the wet shoes for the rest of the day. Works wonders
[hs6m189] (score 1, diepte 0) De Walt steel toed boots.

My pair has an anti-fatigue gel layer in them, are waterproof, oil-resistant, and have a non-slip bottom. 

Yes they’re heavy, but they’re solid and resilient and required hardly any wearing in.
[hs6n6en] (score 1, diepte 0) I’ve had a pair of Van’s Made for the Makers for about 6 months now and I love them. Comfortable, slip resistant and stain resistant. They’re also easy to clean
[hs6o1my] (score 1, diepte 0) I highly highly recommend some army surplus boots. Cheap, great ankle support and comfortable for long sessions on your feet also I love the look of my jungle boots. They're literally designed for long hard, on your feet work. Either way, arch supporting insoles are an absolute must!
[hs6qjg5] (score 1, diepte 0) ugg harkley "grizzly"  nice hard leather.  very light. hella soft.  waterproof. they don't advertise it, but slip resistant.  ugg replacement insoles are $20 and bring em back to life.  been out for a few years so sometimes you can scoop em up new for under $100 on ebay
[hsexk95] (score 1, diepte 0) Redbacks all day! 

https://www.redbackboots.com/

=== THREAD 8hvpv4 ===
SUBREDDIT: r/bartenders
DATUM: 2018-05-08  SCORE: 10  REACTIES: 49
TITEL: Good work shoes?
POST (source_id=post):
I'm not sure if this is the right place to post this but I work 10+ hour shifts standing up the entire time and my feet really hurt at the end of the night. Does anyone have a good recommendation for shoes to wear while bartending? My shoes suck...

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dymxxe9] (score 8, diepte 0) I wear Nike running shoes. They're super comfortable for me and my feet don't hurt at the end of the night. My back though...my back has me nearly crying.
[dymye9v] (score 8, diepte 1 OP) yeah people aren't meant to stand or sit for such long periods of time...I feel like I'm way too young to hurt so bad at the end of a night or maybe I'm just getting older lol
[dyn9r4p] (score 8, diepte 0) To all the people replying with skate or running shoes, do you never have to go into a kitchen or have a wet floor?  I’d skip and bust my ass or end up with shoes covered in dish washer run off.
[dymvver] (score 7, diepte 0) I bought a pair of dansko slip ons they are kinda expensive and they suck to break in but have been great only had em 2 months though.
[dynpwi1] (score 5, diepte 2) I would be really wary of running shoes. Do whatever works for you, always, but if you aren't already doing running shoes, their geometry is designed for, well, running - not standing, side stepping, walking, etc. I believe the slopes and toe narrowing have been shown to be less than great for your feet if you aren't using them for their intended purpose.
[dyn86ze] (score 5, diepte 1) I'm going to second this.  I got tendonitis in my feet a few years back from wearing cheap work shoes. Staying off my feet as much as I could outside of work only marginally helped. One day I forgot my work shoes and had to wear my docs. By the end of the shift my feet still weren't hurting. I started wearing them regularly and in just over a month my tendonitis was gone.
[dyn8ow6] (score 5, diepte 0) Honestly the insoles are what do it for me. I could be wearing 10 dollar non-slip shoes, but I just trade out the insoles for insoles I get online. 

I've been using one pair of construction work boot insoles for 2 years and they're still going strong. I think they were Timberland (the logo has since work off)
[dymvqux] (score 4, diepte 0) I have always sworn by skate shoes. Designed to take a beating and be comfortable. There’s plenty of good options available
[dymxiuk] (score 4, diepte 0) I fucked up my feet in the Army and SWAT boots are the only thing that keep me from crying at work. No pain.
[dyn7kpn] (score 4, diepte 0) Doc Martens. I used to wear some skecher nonslip athletic shoe and was constantly replacing insoles and the shoes only lasted me 6 months or so. I got my doc martens in January and I refuse to wear anything else behind the bar. Comfortable, slip resistant, durable, my feet never hurt, even at the end of a 12 hour shift.
[dynblz4] (score 4, diepte 1) You probably shouldn't be skipping on a wet floor at work
[dynaol4] (score 4, diepte 0) [shoes for crews](www.shoesforcrews.com) has a bunch that are made for restaurant/bar work (comfy,supportive, non-slip) but they’re also pretty attractive.
[dynd233] (score 3, diepte 1) This is the correct answer. I’ve been in the industry for 20+ years. Danskos are by FAR the best shoes for foot comfort and support. They are ugly as sin but, being behind a bar, that shouldn’t be a deal breaker. Definitely worth the extra $$$.
[dymy4tn] (score 3, diepte 2) I was checking these out a couple weeks ago, but instead settled on some Blundstone boots. My manager wore his during service for four years, pricey, but if they last four years, hell two years, I'll be satisfied.
[dymyujy] (score 3, diepte 2) I've been in bars and restaurants for 10 years. My back has hurt for approximately 8 of those years lol.
[dymyz7s] (score 3, diepte 3 OP) I'm 10 years in food/bev and 25 not sure if im too young or too old for this shit...lol
[dymz1eu] (score 3, diepte 4) I'm 26. All my food/bev friends, my boyfriend, and definitely the other bartenders I know all complain about the same thing. It's not the feet or the legs at the end of the night, it's the damn lower back.
[dynrc7p] (score 3, diepte 1) I've burned through a few pairs of shoes for crews. They have a couple of models that last, but most of them fall apart quickly under the abuse of bar work, and their insoles are crap. The durable ones (there are some leather high tops that come to mind) are good if you replace the insoles.
[dynn9k4] (score 3, diepte 0) I used to be a door girl for a fancy cocktail bar and my manager was a massive dick and his wife was an ex best friend of mine. He would make me wear high heels while I was on door and then would make me work bartending sporadically while still wearing heels. Fuck that guy.
[dynqybh] (score 3, diepte 0) This article from Tales of the Cocktail summarizes some of the most common shoes used and abused by bartenders, with reviews, pricing, and information. It helped me pick what I now wear day to day. 

https://talesofthecocktail.com/products/bartenders-guide-taking-care-your-feet-part-two-shoes

That said, I've worn a lot of different shoes behind the bar - vans, converse, shoes for crews, athletic shoes, heeled boots, dress shoes, doc martens, and more. Whatever you wear, get a quality insole - not some Dr. Scholls crap, but something sturdy and conforming. I use Sole inserts. They run about $50 and the last pair I wore out lasted me almost 3 years. No matter what I wear, the inserts make it comfortable and eliminate back and foot pain.

Beyond that, I can't speak highly enough of Dr. Martens. I resisted them for a while because I don't like how huge and clunky they are, but my whole bar team, many of the servers I work with, and bartender friends I have at other bars all swear by them. I wear the Newtons, which are a slimmed down version of the tried and true 1460 classic Dr. Martens boot, and they've held up quite well. Comfortable, water resistant, ankle support, slip resistant, and you can easily replace the insoles with something better. They run about $100, but they'll last years, and you only have one back and one pair of feet. Invest in some.good footwear - you're worth it.
[dymvyui] (score 2, diepte 1 OP) I've skated my whole life and that's what I always wear but they haven't been cutting it lately.
[dymy233] (score 2, diepte 2) Same here. Skate shoes only work for me with a skateboard under my feet.
[dymxu72] (score 2, diepte 1 OP) I'll give them a look thanks!
[dymz6yl] (score 2, diepte 5 OP) well shit it sounds like ill feel youre pain in about 3 months literately...=/
[dymzjkf] (score 2, diepte 6) I've found that if I just keep moving I can usually keep it to a minimum. Whenever there's down time I walk laps around the bar. Plus I have to stand over the well funny to make drinks because I'm short which doesn't make it a lot better.
[dymypec] (score 2, diepte 0) Asics Gel Lyte III
[dyo0rrk] (score 2, diepte 3) The 1460 boots. They also make a shoes version that might be a little more work appropriate depending on the dress code where you work.
[dynr7t2] (score 2, diepte 1) I wish I could up vote this twice. Good inserts can make almost any shoe comfortable.
[dyn8pdy] (score 2, diepte 0) I tried Dansko Wayne and I'll never go back. I used to get home with aching feet so bad I'd have to take off my shoes to drive home. Now, I literally don't even feel any discomfort in my feet at the end of a double. The shoes are a little on the heavier side, so your calf might get weird DOMS during the first couple of weeks (especially if you're used to lighter shoes), and they take a couple of shifts to fully break in, but once they're ready, you're gold.
[dynbqvq] (score 2, diepte 0) I wear a pair of Pumas with the $15 Dr. Scholl's inserts. Keeps me working for hours and hours and they don't look hideous.
[dyng2mb] (score 2, diepte 0) Get good bar mate, comfortable light shoes and get good inserts. The ones with hard plastic arches are best.
[dz8dw48] (score 2, diepte 2) Potentially, yes! For the perfect storm of comfortable, water resistant non-slip shoes that I can really move in during a shift, that also look crisp and are extremely durable, I would absolutely pay more. The Paul Hardts look great and they sound comfortable. Looks like they're non-slip and water resistant as well.

The question I'm left with is durability. I switched from buying 50 dollar bars shoes that wore out every 6 months to 100 dollar ones that last a couple of years. At 200+ for a pair of boots, I would hope for a minimum lifespan guarantee of some sort. 

I have a pair of Thursdays that I paid about as much for that I wear almost anytime I'm not working, and they're guaranteed for 10 years, which is excessive, but when you're paying 200+ for a pair of quality boots, durability/lifespan is the other big factor. I could work every day in those Thursdays, and while they would hold up and I would never slip, it would be uncomfortable, I can't move in them the way I can in a more flexible pair of shoes, and they'd get scratched and beaten to hell.

The Paul Hardts look fantastic, they appear to be flexible and comfortable and practical for bartending, but the Kickstarter didn't seem to address longevity. If they can be expected and guaranteed to last at least 3-4 years under regular use, I'd gladly pay 200+ dollars for them.
[dynr50f] (score 1, diepte 2) I spent my entire barista career and my first two years of bartending in either DVS or Vans. The only thing that made them work for me was good inserts.
[dymvzp3] (score 1, diepte 1 OP) Thanks Ill look into them!
[dymzvet] (score 1, diepte 7 OP) yeah if I'm busy I'm always moving around and its not bad but if im slow(rarley) I do have chair I can sit down in. its the end of the nights that are killing me. I usually have to sit down for about 10 minutes and have a smoke before I can take care of my drawer and paperwork.
[dynpzjv] (score 1, diepte 4) delete
[dynd6b3] (score 1, diepte 2) What pair?
[dyn9dj6] (score 1, diepte 0) My Emeril Lagasse kitchen shoes were $50 on Amazon and I swear by them, just make sure you get the right size.
[dynhmcj] (score 1, diepte 0) I went to Athletic Footwear and got a pair of Dr. Scholl's work shoes (black slip on's that look dressy but have a cushy insole). Then I got another pair of Dr. Scholl's inserts to go inside. Those shoes have lasted me 3 and half years and still going.
[dynkxdy] (score 1, diepte 0) I used to wear crocs trainers I don't know if they still make them but they were like walking on clouds, non slip and hard wearing
[dynn9mv] (score 1, diepte 0) I really like Mozo's. They're skater-style but nonslip. They're actually designed for restaurant people.
[dynos7k] (score 1, diepte 0) Blundstones.

The first truly non slip good looking not smelly work shoes I've owned in ten years front and back of house.  Get some water repellant and keep em clean and you're gold.  

Edit: oh and my back and my legs don't hurt as much anymore
[dz89ma1] (score 1, diepte 1) @wretchedkat Would you pay more for better looking shoes like this new brand: [paulhardt](https://paulhardt.com)
[dz8vf6u] (score 1, diepte 3) Durability is key. Hardest thing to get behind the bar, shoes get torn apart. Great point. 

Would 1 year guaranteed be of interest?
[dyoquao] (score 1, diepte 0) The best advice I can give you is to buy two good pairs of comfortable shoes and then wear them on alternate shifts. If you are smashing the life out of one pair of shoes all the time then they will wear out pretty quickly. If you have two pairs that you switch between then they will last you a lot longer. 
I used to run a restaurant which involved a lot of leg work. I bought a pair of Rockport shoes (easily the most comfortable shoes I have ever had) and a pair of shoes from Clarks (excellent shoes. They have a sale every January where you can get two pairs for $100. Well worth it) and they lasted me almost two years. 
For bar/restaurant work it is always worth investing in good shoes.
[dyrfk17] (score 1, diepte 0) I've found that everyone's feet are vastly different and a shoe that works great for me doesn't work for others. I went through at least 6 or 7 pairs of recommended shoes before landing on my Klog slip ons. Cost me about $130 but I wore it nearly every single day for the past 3 years before my wife bought me new ones for my birthday. Though I'd recommend buying it somewhere you can try it on first.
[dz88ion] (score 1, diepte 0) Talking with Bartenders at PCH, they've been raving about Paul Hardt
[dynpwq9] (score -2, diepte 3) Hey, WretchedKat, just a quick heads-up:  
**belive** is actually spelled **believe**. You can remember it by **i before e**.  
Have a nice day!

^^^^The ^^^^parent ^^^^commenter ^^^^can ^^^^reply ^^^^with ^^^^'delete' ^^^^to ^^^^delete ^^^^this ^^^^comment.

=== THREAD 1ja2zto ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-03-13  SCORE: 20  REACTIES: 49
TITEL: Feet hurting
POST (source_id=post):
Are your feet not hurting in those required shoes and standing for 10 to 12 hours? Has anyone found a comfortable shoe with a nice insole? I wouldn't mind working extra hours but my feet are crying!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mhifywd] (score 21, diepte 0) After 20 yrs you stop feeling your feet all together.
[mhibtdj] (score 9, diepte 0) Idk about which shoes are the best, I usually go for the sketchers with the steel toe and make sure I get insoles for them with the massaging gel and those insoles have been a life saver
[mhil1v7] (score 8, diepte 0) Some shoes are just awful, but it’s mostly about you. Your foot shape, height, weight, what you actually do. I got lucky first try and got a good pair with good insoles that actually are comfortable. I think it also came with time for me to get used to doing stuff for 10 hours. When I started I used to get tired at the 3-4 hour mark. Now I’m good until I sit down at home
[mhibqt3] (score 6, diepte 0) Get volcom brand ever one in my fc wears them there the best
[mhixah0] (score 6, diepte 1) swap the insoles with skateboarding insoles like vans popcush or FP insoles and they’re even more comfortable
[mhihjji] (score 6, diepte 1) I really hope you're joking
[mhilp4f] (score 6, diepte 1) PECCY WOULDN'T CRY.  BE LIKE PECCY
[mhimp7y] (score 6, diepte 0) I developed neuropathy in my feet from those safety shoes
[mhj6pwh] (score 5, diepte 1) Yeah thanks you can leave your toxic patriarchy at the door
[mhimkxd] (score 5, diepte 0) Honestly other than making sure your shoes actually fit (not too big or too small for your feet) and having insoles I really don't know what to tell you. It's gonna suck and take a while but eventually you'll start getting used to the standing and the shoes.
[mhis0rx] (score 5, diepte 0) Skechers
[mhitt04] (score 5, diepte 0) Both times I've gotten Avenger brand shoes (a pair of combat boots the first time, and a pair that look like Converse most recently; I never left my middle school emo phase) and my feet are fine, surprisingly, and I usually grab an extra shift - I try for around 50 hours a week, so those seem decent!
[mhixi36] (score 5, diepte 0) Timberland Pro Low with the free insoles. Over a year and they're still comfortable. Just ordered the same pair again😊
[mhicoke] (score 4, diepte 1 OP) Will have to research these. Thanks!
[mhji9e5] (score 4, diepte 0) You get used to it

When it comes to shoes I'm more concerned with my ankles than my soles, bad shoes can literally lead to injury 

If you're worried about your soles just purchase insoles, which you could get for free with your Zappos credits provided by Amazon
[mhk3gba] (score 3, diepte 1) Thanks neuropathy!
[mhjaqjx] (score 3, diepte 1) Timberland pro hurt my feet
[mhiwmcv] (score 2, diepte 0) None have good insoles. Even the Protalus free insoles suck. I suggest you get whatever safety shoes you want in wide width and put in some memory foam insoles like [these](https://a.co/d/3pfXcyh) $10 ones. It’s like walking on clouds.
[mhjdj88] (score 2, diepte 0) I'll share my secret weapon:  liberally spray your feet with Lidocaine spray and put your socks/shoes on while they are still damp from the spray.  It lasts for a good five hours.  :)
[mhjdmqu] (score 2, diepte 0) I personally love the Keen Utility Energy this is my second pair! And to be honest I don’t think any of the shoes have good insoles I bought my own insoles from dr scholl’s the custom fit orthotics ones and I have never had issues. Though I recommend whichever safety shoes you pick get them wide so if your feet swell they have room to breathe
[mhjsxdq] (score 2, diepte 0) Let the waterspider rub them
[mhjvj1p] (score 2, diepte 0) Key is adding memory foam insoles. About 8 bucks
[mn9wc2w] (score 2, diepte 1) The freestyle hi?? With the Velcro straps at the top??
[mhiauiz] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[mhnhorv] (score 1, diepte 1) I agree! Volcom brand has been the best brand of shoe for me. The shoes are stylish, comfortable and my feet don’t hurt after my 10 hr shift!
[mhifiql] (score 1, diepte 0) I wear the reebok hi tops with extra socks
[mhikldw] (score 1, diepte 0) Those shoes are hot garbage, and most of the time  used due to their lenient return policy, hence why I just get shoes elsewhere.  Recomend Orthopod, or Redwing.  But go direct.  Any shoes you get from Amazon are used and just a tax right off for the company, considering they own them.
[mhillb4] (score 1, diepte 0) No I picked mine well.
[mhitbfb] (score 1, diepte 0) Sketchers composite toe Chelsea boots 👌🏾 their stylish too
[mhiw8ht] (score 1, diepte 0) Air walks 1/2 size bigger, wide w/all gel insoles ❣️✨
[mhj3t7r] (score 1, diepte 0) Always replace the insoles! The protalus ones are ok, but I second whoever said Timberland Pro insoles.
[mhj6sie] (score 1, diepte 1) The timberlands are a dream
[mhj62uq] (score 1, diepte 0) Brooks new balance dr Dr. Schultz air pillow insoles Walmart
[mhjb3rv] (score 1, diepte 0) I had to get extra wide shoes because the sides of my feet would hurt.  I also replaced the inner soles with z-liner insoles and some thin foam ones I bought at Walmart.  Weight training also helps *a lot*.
[mhjcyf9] (score 1, diepte 0) Get a half size bigger than you would normally wear.
[mhjd3jf] (score 1, diepte 0) None of them for me to be honest. Going to try keens next. So tired of dealing with foot pain and getting injections.
[mhjtrbp] (score 1, diepte 0) Use two insoles in one shoe, don’t tighten your laces so much and make sure you have work socks on.
[mhjzbyw] (score 1, diepte 0) I been using timberland pros for the past year. I'm on my second pair.
[mhkaq74] (score 1, diepte 0) carhartt boots. they're amazingly comfy.
[mhkdadz] (score 1, diepte 0) I have the Ariat cowboy boots and they are the best but they are pricy and not completely covered by the Amazon allowance to purchase shoes. Everyone at my job says I’m bougie for having them but I don’t care and they pair nicely with my cowboy hardhat. I could sleep in them, they’re that comfortable
[mhkf4n0] (score 1, diepte 0) Thorough good boots and hiking socks
[mhkhmxe] (score 1, diepte 0) I found some high top reeboks on Zappos that are super comfortable, especially with the insole.
[mnfp9fw] (score 1, diepte 2) Yeah i take the straps off. But they're pretty comfortable
[mommz5k] (score 1, diepte 3) I sent you a message!
[mhkmzw0] (score 1, diepte 0) https://a.co/d/9JuH2oj

This hard, non-flexible insole changed everything for me. My feet used to kill after standing for hours but these made the pain so much more manageable. Sure your feet are gonna hurt from standing regardless but these dialed down the pain soooo much. They cup your foot so well eventually you don't even feel it. Soft insoles don't offer support like that. I recommend them to everyone!
[mhkukhe] (score 1, diepte 0) Puma Composite Toes. Shoes for Crews makes some good safety shoes, my current pair is bizarre as it's designed to be a little unstable to prevent fatigue.
[mhkzj5d] (score 1, diepte 0) I have Volcom shoes and they are very comfortable. I got them the widest they come and I love them
[mhkznn0] (score 1, diepte 0) You gotta get either Vans Pop-Cush or AirPlus Ultra Work insoles. Trust me.
[mhleyaf] (score 1, diepte 0) I’ve found that not having my laces as tight has helped my legs and feet not hurt as bad, plus it also depends on the shoes/how you’re standing and what you do during your shift
[mhltt01] (score 1, diepte 0) I get the rockport wide shoes and the Dr. Scholl’s insert at Walmart , also wear thick socks. Before these, I had the Reebok flex a lot of people swear by those, but they killed my feet.
[mhnnvsb] (score 1, diepte 0) Volcom brand has been the best brand of shoe for me. The shoes are stylish, comfortable and my feet don’t hurt after my 10 hr shift!
[mholhs0] (score 1, diepte 0) I purchased my boots from the metal working company I worked for before this. People look at me mad funny because I get the free ones they offer but I never take off these boots because it’s like walking on a cloud ALL DAY. They looked burned and decrepit but the inside is stank free and soft as fuuuuucccckkk. I can no longer see the label with the brand, I’m so sorry T^T
[mir4ho4] (score 1, diepte 0) New balance and I have diabetic neuropathy  and I tote run a whole floor by myself  hope this helps
[mir4lvd] (score 1, diepte 0) Or get a Dr excuse so you can wear regular shoes accommodation
[mhihuyn] (score 0, diepte 0) None of those shoes are any good, shit quality. The free insole they give you tho that’s a pretty fantastic one. I prefer using it for my normal shoes, my site is lenient on certain days lol. I still wear my sb dunks
[mhie4b9] (score -20, diepte 0) If you’re a man, just man up and don’t worry about it

