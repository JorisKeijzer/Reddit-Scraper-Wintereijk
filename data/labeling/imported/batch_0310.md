# Label-batch batch_0310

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
Schrijf het resultaat naar `batch_0310.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 18g1vfm, 1fsem2h, 1mdivw4, s3h2ea, ovnuu1, 3xgzwx).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 18g1vfm ===
SUBREDDIT: r/bartenders
DATUM: 2023-12-11  SCORE: 32  REACTIES: 39
TITEL: New gig requires leather, white shoes…
POST (source_id=post):
Not only is the uniform all white, but I can’t wear work boots. So I’m stuck wearing some garbage banana republic shoes and my feet are killing me. This post is half bitching half a cry for help if anyone knows of a good all white work shoe lol.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kcy8bja] (score 78, diepte 0) Look at nursing shoes. They're commonly available in all white and built for long days in your feet. They're available in varying degrees of formality. If you can do white sneakers, my wife wears the Slip Resistant Hokas and loves them.
[kcxpntk] (score 36, diepte 0) That's the worst color for shoes. There are plenty of sneaker-like shoes that are white. But dressier white shoes are much harder to come by, especially for the work environment. People don't generally choose to work in white for many reasons. Your best bet is probably replacing the insoles with ones more appropriate for your feet/body.
[kcxtx3f] (score 32, diepte 0) 😱 Is this a brand new place? There’s no way any business could keep that dress code beyond a few months at best, before realizing how untenable it is. How do they expect you to keep it clean? Finding usable shoes for that would be awful too, and triple the cleaning issues. 

Not sure if [these](https://www.shoesforcrews.com/catalog/men-view-all?filter=(color_uFilter:%22White%22)) are available outside the US, or if that’s relevant. Shoes for crews do the job at least but aren’t built to last, considering the price, but it looks like they’ve got white options.
[kcyeyg2] (score 19, diepte 1) It’s probably a resort/cruise ship or something by the beach.
[kcxtiew] (score 15, diepte 0) Get insoles.
[kcyb915] (score 12, diepte 1) I worked at a landmark resort that required white sneakers on the female FOH staff. Just the women. Uniforms haven't changed in 40 years. It was awful.
[kczxrpt] (score 9, diepte 2 OP) Their whole philosophy is “Italian vacation” lmao
[kczxx4p] (score 9, diepte 1 OP) Great recommendation, thank you so much!
[kd01drc] (score 8, diepte 2) ankles!? for free???
[kcxvy8u] (score 8, diepte 0) Shoes for crews and sketchers and klogz or whatever they are called have version that fit this 

https://www.shoesforcrews.com/product/38960-old-school-low-rider-iv-leather

For example 

Buy insoles and you’ll be alright
[kcxtrxo] (score 7, diepte 0) Crocs. But the leather dress shoe version!
[kcylvo2] (score 7, diepte 2) That does make sense
[kcymmzn] (score 6, diepte 1) This.  Spare no expense.
[kd0bsj7] (score 6, diepte 3 OP) First time my manager told me about it she said “hey you gotta roll up your pants to show those ankles,” and I straight faced said “are you saying I’m not showing enough skin” lol
[kd0bo2s] (score 5, diepte 3 OP) Yeah during pre shift they’re like “wipe your shoes everyone!” While I bitterly stand there thinking about how ridiculous it all is. Money is great and I’m largely left alone but god the uniform. Makes my blood boil
[kcyltah] (score 4, diepte 2) Ugh, that’s so lame
[kczxq1r] (score 4, diepte 1 OP) It’s an upscale Italian restaurant in Chelsea NYC. We’re expected to wipe down our shoes and they have white shoe laces in house for when they get dirty. Absolutely ridiculous lol. Especially because the rest of the uniform is white pants (that must be rolled up to show your ankle), a white shirt, and white no show socks.
[kd0akrj] (score 3, diepte 2) Wow. Ridiculous. And bending over to wipe off your shoes repeatedly on shift sounds so… professional and sanitary-looking, for the guests /s 

I’m sorry man, that sucks. Hopefully it pays well enough for all that wardrobe maintenance.
[kcz205s] (score 3, diepte 0) Vans makes some leather shoes that I’m sure you’d be able to find in white. It’s different for everybody but I always wore vans and didn’t have a problem with my feet
[kd2bvbv] (score 2, diepte 3) If that’s what they want and it works whatever
[kcybk6w] (score 2, diepte 0) Dansko’s all the way. They were my go to when I was a server at Cheesecake Factory before they switched to black
[kcybmrx] (score 2, diepte 1) I needed insoles for sure but they worked and they were leather and non slip
[kd04qa0] (score 2, diepte 2) Black leather boots with ankle holes???
[kcyomb0] (score 2, diepte 0) What do your co-workers wear?
[kcz28fu] (score 2, diepte 0) Birkenstock makes a non-slip clog that comes in either black or white that is crazy comfy during long shifts. They make a version with or without a back strap.
[kcybxhh] (score 1, diepte 0) Black leather boots, plus white emulsion paint, or acrylic or whatever
[kczxue7] (score 1, diepte 1 OP) I’ve thought about that but they have to be white shoes that can show ankle. Don’t get started on how stupid that is lol
[kczxv37] (score 1, diepte 1 OP) All white like me lol
[kd1cydl] (score 1, diepte 2) No --- I mean what shoes.  How do they like them?
[kd1r5qr] (score 1, diepte 3 OP) https://bananarepublicfactory.gapfactory.com/browse/product.do?pid=662548001&vid=1#pdp-page-content

We basically all wear these
[kcyu6w5] (score 1, diepte 0) Gotta be a decent selection of all white sneakers out there.
[kd45ssh] (score 1, diepte 1) second this, yes they're expensive brand/shoe but man are they great! Takes some time to break them in!
[kcz2a9q] (score 1, diepte 0) Get some Jordan’s ! 😂
[kczyeqm] (score 1, diepte 0) Whatever you do, ScotchGard those shoes before your first shift.
[kd03uzr] (score 1, diepte 0) Doc martens!!
[kd09tj4] (score 1, diepte 0) EZ

https://www.drmartens.com/us/en/mens/shoes/c/02020000?colour=white
[kd0f41m] (score 1, diepte 0) Dansko for sure makes white leather nonslip clogs.  Love mine and they hold up for multiple years (for me anyway)
[kd0it87] (score 1, diepte 0) Hoka Bondi SRs are designed specifically for hospitality workers and nurses, are leather, are super padded, come in two widths, and have super grippy soles. They come in black or white. They’re not cheap; but are worth every penny. Since they’re not actually running shoes, one can stand in them for a long time.
[kd1uneg] (score 1, diepte 0) All Bird White Runner Mizzels? Very water resistant and comfortable.
[kdas6g4] (score 1, diepte 0) A wide toe shoe will fix all your problems. Here's one on AliExpress 

Just found this amazing item on AliExpress. Check it out! C$37.43  56%OFF | HOBIBEAR Minimalist Shoes for Men Wide Toe Barefoot Zero Drop Shoes Casual Leather Fashion Sneakers Lightweight Walking Shoes
https://a.aliexpress.com/_mNjG8gY

=== THREAD 1fsem2h ===
SUBREDDIT: r/Costco
DATUM: 2024-09-29  SCORE: 0  REACTIES: 39
TITEL: Can I screw rubber feet into the TeakHaus cutting board?
POST (source_id=post):
I’ve never worked with Teak just want to make sure I’m not going to ruin the wood or anything. Thanks in advance

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lpjyld2] (score 61, diepte 0) Most chefs just recommend using a kitchen towel underneath the cutting board to keep it from slipping. I'd do that, also like someone else said, once you drill and put the feet on, you limit yourself to only using one side of the board.
[lpk5m6b] (score 45, diepte 1) Silicone baking mat (for cookies, etc) works very very well too. 

Picked one up at an ikea for like $2. Best $184 I’ve ever spent
[lpk2ztg] (score 12, diepte 2) It would look ugly, and could potentially be annoying and get it the way.

You COULD do it, but why?
[lpk2h4o] (score 12, diepte 0) I’ve had great results for years with mine just using a large piece of synthetic non-slip mesh drawer liner underneath.
[lpk1oek] (score 10, diepte 0) You can but I’d personally wouldn’t because it’s just one more non food safe material and crevice to harbor bacteria and germs like salmonella. Wood boards can already be hard enough to get clean after poultry use
[lpk4mwo] (score 8, diepte 3) Also nasty contamination could occur under the rubber feet.

Kitchen towel FTW. And you can still use both sides.
[lpk2die] (score 8, diepte 0) I would just use those sticky domed rubber things they use in cabinet doors to stop the slamming. I wouldn't screw into this and potentially create any weaknesses or new places for mold to grow
[lpkeudf] (score 7, diepte 2) You gave a good chuckle on a Sunday evening, thank you. 

Costco and IKEA, both places I lack discipline in when I shop there
[lpkgovi] (score 6, diepte 3) I just got back from Costco.  I went for like 4 items.  I spent $327.  lol
[lpk5c9y] (score 6, diepte 0) They sell rubber feet/bumpers that are self adhesive.
[lpjxody] (score 5, diepte 0) Sure, no problem, just predrill the holes with the right drill bit for the size of wood screw the feet use. Also, pick a side because you won't be able to use the side with the screws, so either grooved side up or smooth side up. I'd use non-marking rubber feet so that you don't end up with black streaks on your countertop. Alternatively, you can get a piece of non-slip mat and use that to keep the board from slipping on the counter, that way you can still use either side of the board.
[lpkeu0b] (score 4, diepte 1) Does the board have juice grooves on both sides?
[lpk50qs] (score 4, diepte 0) how about the little drawer/cabinet sticker bumpers? then you don't have to drill
[lpk5qj7] (score 4, diepte 0 OP) Thanks for the replies everyone 

I’m usually cooking/bbqing outside so i would be bringing the board inside from outside.

I don’t like putting my boards directly on the outside wooden tables then directly on my countertops. Rubber feet just ease my mind but I don’t want to create a rot issue. 

I think I’ll stick with operation placemats
[lpklnhk] (score 3, diepte 2) Thank you. I feel validated.
[lpk3bkc] (score 3, diepte 1) You can also just set it on a silicone baking mat or something so you don’t need to attach anything
[lpk5d7w] (score 2, diepte 1) I do the same on all my cutting boards.
[lpkpmwv] (score 2, diepte 0) I use shelf liner
[lpjw22p] (score 1, diepte 0) Posts that do not follow r/Costco subreddit rules **MAY** be subject to removal. 

**Reminder: No vague or non-descriptive post titles, this includes questions.**

When applicable, please make sure that you're using a descriptive post title with product name(s) and/or exact question mentioned as it yields better subreddit search results. Including item number, price, and approximate location where found is also helpful as availability can vary.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Costco) if you have any questions or concerns.*
[lpjy350] (score 1, diepte 0) Great idea!
[lpjykjq] (score 1, diepte 0) you can do anything you set your mind to.
[lpkadap] (score 1, diepte 2) Silicone baking mat, exactly what I came here to say!
[lpk2tqx] (score 1, diepte 0) Did you buy this in warehouse?
[lpk6kgr] (score 1, diepte 1 OP) Yes
[lpkmu0u] (score 1, diepte 2) How much was this? I’ve been waiting for what feels like years for them to bring a good wood cutting board in
[lpks3yt] (score 1, diepte 3 OP) $55 I think
[lpk6b4v] (score 1, diepte 0) Moist paper towel would be better. No risk of trapping food particles and harboring bacteria and mold.
[lpkfu8k] (score 1, diepte 0) Just wet a paper towel and stick it underneath the board. I use the paper towel to wipe crumbs off the counter after prepping
[lpkkizy] (score 1, diepte 0) Is this a good cutting board? I’ve been looking for a good wooden one
[lplc7g2] (score 1, diepte 0) You can do anything
[lpk4eax] (score 0, diepte 4) I use a silicone baking mat instead of a towel. Even more grippy and doesn’t get the board wet. Never had an issue with drying, I just stand it up against a dish rack
[lpk4x66] (score 0, diepte 2) ….or you could just put a dish towel under it.
[lpjzucp] (score 0, diepte 0) Teak is incredibly dense wood and draws sand into the fibers during growth. You'll need to pre-drill a hole first or 100% chance you'll split the wood. Put a piece of tape on the drill bit and drill to it to ensure the proper depth. Even with four holes, you will seriously dull the bit, the sand in teak destroys them and saw blades. 

That's beautiful, enjoy!
[lpk4yff] (score 0, diepte 0) I don't like feet on my cutting board so I wouldn't personally. But if you do, be sure to predrill and stay away from the area with the juice groove.
[lpk7o71] (score 0, diepte 0) Use a couple of silicone trivets under it
[lpk0zer] (score -1, diepte 0) Adhesive grip would be preferred here
[lpk2agr] (score -1, diepte 0) I hear it's ok as long as you don't give it water after midnight....
[lpk3tp6] (score -7, diepte 3) It's easy to dry the board that way. The towel method is great when you are cutting but it doesn't help you dry the bottom of the board. Having rubber feet on both sides allows you to dry the board horizontally on whichever side.
[lpk22fw] (score -13, diepte 1) Why can't you put rubber feet on both sides and cut on both sides? You don't need the corners for cutting.

=== THREAD 1mdivw4 ===
SUBREDDIT: r/starbucks
DATUM: 2025-07-30  SCORE: 23  REACTIES: 39
TITEL: what shoes are we wearing? signed a very sore footed barista
POST (source_id=post):
hi everyone, does anyone have good shoes recommendations for me? I’ve worn so many different shoes to work and it feels like i’ve never found any pairs that actually make my feet *not hurt*… for example i’ve had sketchers no slips, they were so huge and bulky and made my feet so hot and they HURT by the time i was home. i’ve tried nonslips that look sorta like off brand converse and they were torturous. and lastly i bought the Crocs literide slip on nonslips and although they’re comfortable to wear and fit super easily, they are not good for my 7+ hour shifts. my feet are SCREAMING by the end of the day and after working 8 hours for 6 days at a time.. it HURTS!! do any of you have any recommendations that actually work??? i feel hopeless and like maybe it’s just me!!! i prefer shoes that aren’t so bulky, thank you all in advance.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n62ofwz] (score 14, diepte 0) Sketchers. Get that 30% off
[n61zyt3] (score 4, diepte 0) All I can recommend is getting the squishies for the bottom of your shoes. I'm currently wearing the Crocs and I can't afford to buy a new pair of shoes. Most non-slips suck as you have to sacrifice everything for your job, including the comfort of your feet ultimately making your back and hips ache because you're on them all day. It was great when I could wear my normal walking shoes...
[n6203fc] (score 4, diepte 0) I personally like sneakers from Cole haan. Super lightweight. And Dr Martens works for me too.
[n61zrnt] (score 3, diepte 0) I wear Nike court vision lows and I added some “work” inserts. I don’t have any issues, the only thing is they’re not nonslip. But I’ve never slipped because our floors at work are meant to prevent slipping.
[n62c5ep] (score 3, diepte 0) Non slip docs with Dr scholls insoles
[n62fsd8] (score 3, diepte 0) I buy boots from [Shoes For Crews](https://www.shoesforcrews.com/catalog/foodservice?filter=(searchGender_uFilter:%22Women%22)&filter=(size_uFilter:%2211%22)&filter=(productTags_uFilter:%22Slip%20Resistant%22)) they have a ton of different styles and what not but ive use the same style of boots for the last 3 years and i love them. Thoigh they do suck for the first few days during the break in period lol
[n6206jn] (score 2, diepte 1) To clarify, I didn’t buy these for work. I rotate out my shoes. So for example, when my last work shoes started falling apart, I bought a nice new pair of white sneakers for every day wear, and my Nikes became my work shoes because they are waterproof and work approved, and I already owned them. This is just what works for me
[n6232vk] (score 2, diepte 0) Worth the investment, would recommend changing out the laces though. You have to get the SR non-slips. I used to have small shocks of pain in my feet and knees if I stepped too hard and that went away completely! Clogs of any variety never worked for me.

https://www.hoka.com/en/lu/bondi-9-how-it-compares/
[n62vx4j] (score 2, diepte 0) Whitin barefoot shoes. All about that toe splay baby
[n631261] (score 2, diepte 0) I wear the Skechers no slips and my big toes hurt so bad.  I feel your pain. 😭😭
[n633bu4] (score 2, diepte 0) As someone with flat feet and working for years on my feet with constant pain, a friend of mine recommended Birkinstock Super Birkies. It's not entirely pain free but I can at least feel like I could go out and do stuff after working. Only downside is I got them for about 80 dollars.
[n63f7sn] (score 2, diepte 0) My highschool shoes, been doing me good for 8 years so. They’re beat up as hell but comfy!
[n6242gs] (score 1, diepte 0) Bobs. Have memory foam in them. And def “waterproof”. Was pressure washing the floors and stepping in really deep puddles and not a single wet spot on my socks !
[n629c8l] (score 1, diepte 0) Skechers mariners, pretty good and comfy imo
[n62g0xq] (score 1, diepte 0) sketcher dayton women’s shoes
[n62mrzj] (score 1, diepte 0) Docs with tri-comfort inserts
[n62od40] (score 1, diepte 0) I have the work hey dudes and love them
[n64cgyd] (score 1, diepte 1) To sum up my recommendation, yes to sketchers. I started having joint issues after they got rid of the antifatigue mats and sketchers were the only thing that even sort of helped my arthritis.
[n62ouqm] (score 1, diepte 0) hokas
[n62qn7j] (score 1, diepte 0) Always use inserts
[n62vgey] (score 1, diepte 0) https://www.drmartens.com/us/en/1460-slip-resistant-leather-lace-up-boots-black/p/24382001

These are what I bought a few years ago, and they hold up well, come with a built in air sole for standing all day but you can put insert on top of them. The pair I had before this lasted 9 years! Worth the investment
[n630vwy] (score 1, diepte 0) Red Wing Iron Rangers are the best investment I've ever made for my feet.

I've had them for 15 years. Same pair.

At 14 years old, I got them re-soled. 

They're great for work, hiking, walking around, they are THE shoe I wear when I'm going to be on my feet all day.
[n63ac5l] (score 1, diepte 0) We get a discount with Skechers for the workshoe line. I find them comfy. After years of wearing, the padding does go down but u can always add gel inserts.
[n63dt3o] (score 1, diepte 0) I wear Hey Dudes - the work version that are non slip
[n63jfwn] (score 1, diepte 0) https://stockx.com/adidas-nmd-v3-grey-six?country=US&currencyCode=USD&size=6&size-conversion=us+m&g_acctid=709-098-4271&g_adgroupid=168762683236&g_adid=716598480198&g_adtype=pla&g_campaign=OD+-+Sneakers+-+Mid+CM+-+%28US%29+New+Customer&g_campaignid=21802225654&g_ifcreative=&g_ifproduct=product&g_keyword=&g_keywordid=pla-2353151995663&g_merchantid=111829866&g_network=g&g_partition=2353151995663&g_productchannel=online&g_productid=e0314613-1815-4675-8d8e-543bfdb14b17&gclsrc=aw.ds&&utm_source=google&utm_medium=cpc&utm_campaign=od_sneakers_midcm_(us)newcustomer&utm_campaignid=21802225654&content=716598480198&keyword=&gad_source=1&gad_campaignid=21802225654&gbraid=0AAAAADePu3BX1YHLhfKwZihzzV_D8lQBw&gclid=Cj0KCQjwhafEBhCcARIsAEGZEKLR6WdD-ztI_TT2IPVqtk6tEnCRk54rZFJL8KMl_BJjd_vxiaMKvEMaArj_EALw_wcB

These are the shoes I found at a thrift store that I absolutely love. Tons of cushion and enough support that after an 8hr day I can still get out of the house and go on adventures/ get things done. Not sure if these are still available directly from adidas though. That would be the only barrier to entry. The resale prices on these however are generally less than their original retail price ($180-$220 IIRC)
[n63kbzs] (score 1, diepte 0) Another brand I recommend is MISE kitchen shoes. They’re made to replace the insoles every so often and actually can be bundled with extras upon your initial purchase. They have a few different designs but I believe only the original and the Chelsea boot would be Starbucks approved. Honestly anything kitchen wear and made for line cooks works well for Starbucks in my opinion. The crossover between the amount of time spent on your feet, and the types of surfaces you’re standing on/interacting with, a lot of good kitchen brands have great things to supplement Starbucks as well.
[n63mibm] (score 1, diepte 0) Doc Martens Chelsea boots specifically the Romettys. The most comfortable work shoes I’ve ever owned !
[n63tzs8] (score 1, diepte 0) I've worn Sketchers Work line with the memory foam since.2017. They're the only ones that don't flair up my plantar fasciitis. I've tried several different forms of other brand work shoes, even Doc Martens and everything else absolutely destroys my feet.
[n63ui8c] (score 1, diepte 0) Used to wear jordans now I wear dr martens
[n63unxv] (score 1, diepte 0) If every shoe isnt working, perhaps a combination of memory foam and dr scholls inserts. I know when I used to work construction (dont ask how I ended up there lmao) I got some gel inserts that really took pressure off my knees. I'm considering getting another pair for my time here.
[n63viu5] (score 1, diepte 0) docs, but you need to break em in
[n63y6q1] (score 1, diepte 0) I wear Skechers boots, but I also don't mind clunky and heavy, lol. If that's bothering you, I recommend going to a nursing supply store or checking one out online. They have similar nonslip/waterproofing requirements and you can usually find all black shoes.
[n64kxof] (score 1, diepte 0) I feel ya. I started as an older barista and foot pain has been an incredible challenge since day one. I've been through various shoe brands including Sketchers and at one point needed corticosteroid injections in both feet to deal with the pain and avoid surgery for Morton's neuroma. Those helped for a little while but weren't a permanent solution.

I've discovered arch support and wide width shoes are a must for me after years of being barefoot in my free time as much as possible.

Had a pair of Vionic boots for last winter and they were awesome but not slip resistant. 6 months ago got my first pair of Dansko XP 2.0 closed heel clogs like nurses wear. Game changer. First time I've finished shifts without the balls of my feet feeling like they're on fire with stabbing pains, and they really help keep the plantar fasciitis that has begun to develop in one heel from becoming worse. Plus they're slip resistant.

Cost about $100 but so worth it. Extremely durable, dress code compliant. Highly highly recommend!
[n65xiij] (score 1, diepte 0) Black leather, white soled, Vans ComfyCush Slip-ons. I'm partial to Vans so these give me the flexibility of use for more occasions than just work (pro tip: Mr. Clean Magic Eraser sponges are brilliant in keeping your soles free of coffee stains).
[n6698le] (score 1, diepte 0) Hokas with Pure Stride orthotic insoles, a combination of my PCP and a podiatrist’s advice. Works great for me but everyone’s feet/bodies are different.
[n67apka] (score 1, diepte 0) I have been wearing doc martens lite shoes that I got 10 years ago with added in insoles
[n68sw4b] (score 1, diepte 0) i used to wear vans and unfortunately they were perfect but canvas shoes aren’t allowed anymore so i’m searching as well
[n695qdv] (score 1, diepte 0) Dr Scholls insoles saved my sanity until I could buy good shoes which I ended up buying hokas non slip and hard leather
[n69p20k] (score 1, diepte 0) doc marten chelsea’s 🖤 my life saver

=== THREAD s3h2ea ===
SUBREDDIT: r/Construction
DATUM: 2022-01-14  SCORE: 15  REACTIES: 39
TITEL: Feet pain from boots
POST (source_id=post):
Hello fellow construction friends, I’ve had this issue from my last 2 pairs of boots now. Tried carhartt boots then Georgia boots. They both have the thick wedge heel to them so maybe that’s the problem but it’s like my toes get crushed and blister from wearing them. Anyone have this problem? I wear the thick carhartt socks usually too but I swear on my red wings that had the heel like this I didn’t have these problems. Should I try a wide fit boot or lose the heel?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hslg6n5] (score 14, diepte 0) Everyone's just recommending different brands of boots, which is fine and all, but doesn't really amount to shit if they're the same width. All these manufacturers make narrow boots too.... 

Clearly, you have wider feet than what the boots you are currently wearing are designed for.

(pssst, almost EVERYONE is wearing shoes that are too narrow for them, it's a serious public health problem)

Anyways, the only real solution to your problem is to find out how wide your feet are, and purchase accordingly. Go get your feet measured by someone qualified. That can be a fitter at a reputable shoe store, or a podiatrist. If you have insurance that covers a pair of orthotics, GET THEM MADE. Like, immediately.

Once you find out your foot width, purchase the next width UP.

I would also recommend getting toe separators and wearing them while you sleep. If you're working in these boots every day, for years, and they're narrow to the point that you're blistering in the toes, then you have almost certainly done semi-permanent damage to the alignment of your toes. Using toe separators at night will help to combat this, and can, over years, when coupled with shoes that are wide enough, restore proper toe alignment.
[hskwlcx] (score 5, diepte 0) Military surplus is the source you want for boots. Danner costs a bit more but they last and are comfy
[hskzoz0] (score 4, diepte 0) Thorogood.
[hskt3dy] (score 3, diepte 0) I’ve had issues with work boots as well. Make:Ariat Model:Sierra saddle (wide size “ee” I believe)This is what I’ve run for the past 7-8 years. Extremely comfortable slip on, super durable. Only shoes I wear, besides my crocs.
[hskv9tk] (score 3, diepte 0) Never had this issue until I bought a pair of Georgia’s last year. At least one other person had issues with the same pair of boots
[hskvvvk] (score 3, diepte 0) I bought a pair of georgia boots a few months ago, switched back to my Keens tho. Georgia seemed comfy but did not stay that way
[hsm6klv] (score 3, diepte 1) I’ve had a pair of danners for 12 years, been though deployments and all holding up really well.
[hslacfe] (score 3, diepte 0) Get new feet
[hsl3h2x] (score 2, diepte 0) If you liked the redwings, why change?  If youve found a boot that works well for you, stick with it
[hslfiqm] (score 2, diepte 0) I have had such a hard time with boots. I almost tried to make my own. I was so tired of boots feeling good in the store and then losing support 1-2 months in.
 
I finally found the best pair I have used in 20 years.

Zamberlans, they are the best. They actually support my feet and have a solid sole and arch support and hand made leather. The soles have already lasted twice as long as any work boot I have ever had.
They are around $350 but worth every penny.

They have taken away all my knee pain.

Boots I have had in the past- thorogoods, georgia boots, ariats, red wings, keen
[hslp81p] (score 2, diepte 0) >  but it’s like my toes get crushed and blister from wearing them.

Wrong size, you probably slip inside the boots. 
That explains the blisters and the chrushed toes. 

If you have Problems like this, you need to have an Shop with advisory. 

Buddy of mine is an ortopedic shoemaker, be makes a bank from ppl that have ruiined their feet, women in high heel, man in workboots. 

Shoes that are comfy in the first try, are to loose is his saying, 
remember when the oldtimers tell you taht the shoes need to be walked in.. their shoemakers knew that an boot had to be a tight fit to avoid blisters and stuff.
[hsm9j14] (score 2, diepte 0) I switched to composite toe and gel soles and it helped.
[hsmkm06] (score 2, diepte 0) Checkout Rose Anvil on YouTube look for reviews on boots that tout themselves as ergonomic.

There are some brands that advertise wider tower boxes meant to actually fit your feet.

And then these guys will cut them in half tell you about the construction and give you some opinion on how sturdy they are.
[hsmr5qr] (score 2, diepte 0) Always be sure to get a boot that actually fits you width wise. Currently wearing redwing 877s EE. They are even a bit narrow for me. Next pair of work boots will be from nicks and I’ll get EEE more than likely. An I’ll fitting boot is horrendous.
[hsn9vye] (score 2, diepte 1 OP) The boot I got from redwings was discontinued and the replacement boot was like 2x the price I paid for the first pair, so I went with the most expensive carhartt boots they made because I get 25% off there and couldn’t make it 2-3 months in those, then my dad gave me his pair of Georgia boots he used for a week or two and didn’t like and that’s what I have now. Not as bad as carhartt but wearing more than 8 hours starts to kill the toes. It seems the best advice I’ve gotten was to get wider boots
[hsnyyl5] (score 2, diepte 2) Keen Utility makes great work boots. I wear the San Jose’s every day. I wear the soft toe version but they make composite and aluminum toe boots too. 

I have wide feet and a high instep. I have a difficult time finding boots. Keens boots and shoes have always been great for me. I’d give them a try.
[hsng6v7] (score 2, diepte 0) I'm assuming you're wearing safety toes? Like others have said your boots are to narrow and you likely need EEs or eees. I will also say that safety toes fuck with me too though. Yes they are vital, in my opinion, but if I know im going to be walking on uneven ground all day, side slopes off the side of roads and highways or hiking coulees, I have to wear non hard toe boots. When on uneven surfaces as my foot moves around in my boot a little bit the hard toe starts to dig into my toes causing pain and eventually rubbing them raw. So if that's potentially the case I'd recommend buying a set of hard toe and non hard toe depending on what you're doing that day.
[hsksvax] (score 1, diepte 0) Red wing makes some nice boots that have a wider toe area. I use to have the same issue, but went away after I bought a pair. I think their name is King Toe or something like that
[hslo0lg] (score 1, diepte 1) This 100%. I only buy redwings because they sell double wides. Super spacious and my feet don't get as sweaty.

Edit: also I've had my current pair for 5 years now and they are still going strong.
[hsn0mm5] (score 1, diepte 1) Love keens. Super comfortable. What model do you wear? Most keens just dont have the work boot look.
[hskweo3] (score 1, diepte 0) Had this issue with Georgia boots, took forever to break them in but even then, I still feel like my toes are being smashed
[hsl0vtm] (score 1, diepte 1) The only choice for me. I think I'm on my fifth or sixth pair.
[hsne509] (score 1, diepte 2) Throughgoods or danners are all I use. His problem is he prob has wide feet like me and doesn't know it. My boot size is actually a eee but when my boot guy doesn't have any in-stock and I jeep a new pair depareratley a pair of double es works after he gets a tool in there and stretches em for me.
[hskzzk3] (score 1, diepte 0) I'd second military boots. They're very comfortable once they're broken in but vast majority don't have steel toes.
[hsl8ojm] (score 1, diepte 0) Do your toes bend up at a relaxed position. May seem kinda weird but certain shoes I can’t wear due to my ski ramp of my big toes ⛷
[hspdag2] (score 1, diepte 2) New feet sounds more interesting
[hslaqsu] (score 1, diepte 0) Powerstep insoles
[hslqbi2] (score 1, diepte 0) I wear timbs and they work for me. I gotta use dr schoals semi custom inserts number 440 because I have really flat feet. At the end of the day my legs are nowhere near as bad as if I wore sneakers.
[hslvcxy] (score 1, diepte 0) im a big fan of carolinas
[hsm4503] (score 1, diepte 0) Your foots sliding forward, tighten the lower laces or your foot flattened a little so you need a bigger size. Particularly 12 and up they don’t make half sizes. Big boot companies have failed the big footed workers
[hsm6wm6] (score 1, diepte 0) I used to wear keens then I felt like there was a huge drop in quality, moved to a hiking boot by hoka one one. Then they discontinued the model I loved. 

Now I wear red wings and nicks boots, and I have a pair of wesco boots on the way. All of these look and feel like they might last many years especially because I have a few and can rotate through the week. Giving the leather a chance to dry out from sweat/water. But it’s a very expensive endeavor at first so I understand why many people continue to wear throwaway boots constantly and never have comfortable feet.
[hsmah3b] (score 1, diepte 1) Also my company doesn't require boots, shoes are fine as long as they have a hard toe. On days where I'm not down in the muck I'll wear my shoes and feel a lot better at the end of the day.
[hsmdtc6] (score 1, diepte 0) Red Wings store will measure your feet and give you recommendations
[hsmgrkq] (score 1, diepte 0) I love my Redwings
[hsmissr] (score 1, diepte 0) My best advice would be to spend the extra cash and get boots custom made. I’ve done this since I was in basic and my feet got jacked up by those cheap combat boots. Find a pair you like the look of and have them custom fit to your feet.
[hsn91l3] (score 1, diepte 0) Why not go back to the Red Wings you didn’t have a problem with?!
[hspkpe6] (score 1, diepte 1) I almost wish mine got rubbed raw, instead I have massive calluses on the sides of my big toes from uneven surfaces.
[hsp95zr] (score 1, diepte 0) Composite toe fulfills ASTM safety requirements and tends to be more available in extra widths than steel
[hslnd01] (score 0, diepte 1) Or, go see a podiatrist

=== THREAD ovnuu1 ===
SUBREDDIT: r/Construction
DATUM: 2021-08-01  SCORE: 18  REACTIES: 39
TITEL: Does foot pain ever go away?
POST (source_id=post):
My boots do a good job at keeping my feet safe but that bulkiness comes with a price: comfort.

Does foot pain go away after? 

And for the people who've been working for years or even decades in this field, any shoe tips would be great.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h7ax2ta] (score 28, diepte 0) You need better boots.  One of those things you don’t realize how bad your old boots are until you are wearing some better ones.
[h7as6yl] (score 18, diepte 0) Never skimp on things that seperate you from ground. Tires, shoes and bed. Spend the money and get proper shoes for YOUR feet. I found the best for me and have been wearing same brand and inserts for 10+ years now. And I am coming back from having heel, ankle and 2 other bones broken in right foot and 1.5 years later I can barely feel it after 10 hour day on feet.
[h7ai88q] (score 13, diepte 0) inserts and a change of shoes, sometimes i change shoes throughout the day if im working too much. Talk with a physician as well .
[h7avwo6] (score 12, diepte 0) I ended up going to a podiatrist and got a foot scan for custom soles …best investment ever
[h7b6ork] (score 5, diepte 0) I had foot, ankle and knee pain about a year ago. I started wearing compression sleeves around my ankles and it helped tremendously. I also put new inserts in my old boots and eventually just bought new boots. All of those things will help.
[h7be58u] (score 5, diepte 1) I have pediatric insoles custom made, something like 20 quid a pair
[h7bm0bh] (score 4, diepte 1) Second this. After getting custom orthotics and realizing I was always wearing boots slightly too small my life has changed. I can’t work without the orthotics.
[h7bfd42] (score 4, diepte 1) Redwing is 100% worth their price.  I'd also add take care of the boot. 

It put's the lotion on the book skin or else it buys new shoes again.
[h7bb2qa] (score 4, diepte 0) Assuming your buying decent quality boots of the correct size, .... do you have flat feet?

I have flat feet and found that the arch support insoles that now come in most boots was causing me foot pain.

I just pull out the arched insoles and put in $5 flat insoles and gave no issues anymore.
[h7bg0vc] (score 4, diepte 0) Lose any excess weight if you have it, and your entire body will thank you not just your feet
[h7b7ggq] (score 3, diepte 1) I use half inserts in my redwings and because of the use, I change it at least every 2 months and my feet and back appreciate it.Dr scholl's ftw!
[h7ahy5z] (score 3, diepte 0) Have you talked to your physician?
[h7aj2zp] (score 3, diepte 0) Actually there are work boots available that are safe and comfortable. Aren’t the cheapest btw. Some well respected shoe stores also sell workboots. Better look for those.
[h7axb2y] (score 3, diepte 0) Boots are like tools:

Worth buying decent ones
[h7b2sk7] (score 3, diepte 0) Try buying irish setter made by redwing. Price point is 200-300 but youll never go back to another brand. Going on to make 5th or 6th pair. I stopped wearing tennis shoes cuz the boots feel so great after u break them in. Takes 2-3 months. Good luck and take care of ur feet !
[h7chcoh] (score 3, diepte 0) Foot pain won’t leave on its own, you usually have to shoe it away.

Ba-dum tss
[h7aspfo] (score 2, diepte 0) What type of foot pain are you experiencing?
[h7c56ku] (score 2, diepte 1) Same here, best investment ever. And now, i only use one kind of shoes/boots, as much i can . Inuse Blundstone with steel cap at work, without cap at home. That way, my feets are always in the same position.
[h7b048y] (score 2, diepte 0) You need different boots. And you should change them out every six months or so even if they are still in good condition. Even though they may still look new the support has broken down.
[h7bfk23] (score 2, diepte 0) Make sure you are buying the correct size.  Have your foot measured.  Most people are wearing boots that are too small.
[h7bhfcy] (score 2, diepte 0) High-quality, properly fitting boots are always worth the price. Over-the-counter inserts if you can get away with them, but you may need prescribed orthotics, which are also worth the price.
[h7bwik6] (score 2, diepte 0) Thorogood boots, union made here in the US. Broke them in just a few days and even then they were the most comfortable boots I've had right out of the box. They're not cheap but damn they're worth it.
[kp77oj0] (score 1, diepte 1) Wat sole
[h7bq74w] (score 1, diepte 1) Only 6 months out of nice boots is a joke. Inserts maybe but the boots should last longer.
[h7c8zp4] (score 1, diepte 2) It’s not the boots that don’t last. It’s the support in the sole. Most running shoes will last 5-600 miles. I put that on my boots in 3 months. Besides that his is advice for people with bad feet.
[h7cqc7v] (score 1, diepte 1) This is what I've been wearing the last year and I love them. About time for a new pair just because I have not taken care of these. And they weren't even that expensive. I have keens that are way too stiff. Hard to put back on after the Irish setters
[h7bl1bm] (score 1, diepte 0) I have high arches. Insoles called EasyFeet work great for me, and they are inexpensive.
[h7btfab] (score 1, diepte 0) Superfeet orange for high arches, worth. Lasted me about a year
[h7buo92] (score 1, diepte 0) Look into more comfortable boots or insoles (preferably custom fit). Steel toe boots aren’t going to be comfortable for 8hrs+ but a better pair shouldn’t leave you in long term discomfort.

I wear redwings and they are relatively comfortable.
[h7chxuu] (score 1, diepte 0) Ive worked in a couple different industries, and the one thing I've learned is that not only are your hands your money makers - your feet are as well. Never skimp on footwear, or it'll cause issues sooner than you think. I'm only 23 and I have some level of back pain already because I bought cheap, shitty boots. Also, depending on how bad your feet are, it may be worth it to see a podiatrist, and work out a foot care routine. Really helped me out when I started to get nasty open splits and calluses/bunions.
[h7csaa5] (score 1, diepte 0) Every pair of my climbing boots (apprentice lineman here) cost $300+

True only non safety toe , most comfortable work boots I wear is thorogood
[h7cu7z3] (score 1, diepte 0) Stretch before you go to work. Even touching your toes a few times will help.
[h7d4x78] (score 1, diepte 0) Buy insoles... they are worth it!
[h7dmrwg] (score 1, diepte 0) I went to a shoe store with a pedorthist (shoe expert) due to discomfort, and I was recommended to try Birkenstocks.  They worked great, and I bought insoles to slip into my other shoes/boots.
[h7e0zde] (score 1, diepte 0) If there’s a Redwing store near you go there, they’ll measure your feet correctly and have you stand on a pad that will tell them what’s the right insole for you. Got my first pair of Redwings a few weeks ago and they just get comfier every day.
[h7e9cap] (score 1, diepte 0) Redwings for almost 30 years.  For the last two decades, I run two pairs & alternate so the boots get a rest. 

Been using these insoles for about 20 years, Redwing used to sell them under their name.  

https://amazon.com/dp/B001N2NJLG
[h7l1tsh] (score 1, diepte 0) - always be sure your feet are in good shape for starters. Bunions of any type play hell
[hf0k45a] (score 1, diepte 0) I'm a big fan of fulton insoles - personally prefer them over dr. scholls (find that the dr scholls dont actually provide support). I am on my feet all day on the Fulton ones and they feel amazing. They also mold to your arch like birkenstock and absorb impact from standing all day. Super comfortable  
[walkfulton.com](https://walkfulton.com)
[h7fpc77] (score -1, diepte 3) Nah. 6 months out of boots is a joke. You must be buying cheap boots with shitty soles

=== THREAD 3xgzwx ===
SUBREDDIT: r/army
DATUM: 2015-12-19  SCORE: 17  REACTIES: 39
TITEL: On exodus from BT: My running and ruck marching need work, guidance please
POST (source_id=post):
Hoping someone could give me some pointers on improving my running with both endurance and speed. As the title says Im on Christmas exodus from BT for a little over 2 weeks. My company is about 1 week into white phase so when I get back I will have about 6 weeks until graduation. This is not OSUT.

Im 29, male. My 2 mile run is about 18 minutes and Im usually breathing heavy after the first quarter mile. We did two 2 mile ruck marches a few days ago and the first one in the morning I did okay. But the one that night I started to fall out of formation after about the first mile.

My pushups and situps Im not worried too much about, my main concern is that cardio wise Im really bad. I think I need to train for distance running and also do 30:60s, and go for walks around my neighborhood with weight on me. My question is, how should I approach this? I have very little responsibilities outside of the army zo the sky is the limit really. I need to make sure I graduate on time because basic training SUCKS.

EDIT:

Thank you everyone for all the responses! Im in the Army, Im 170 pounds but Im 5'9" so I dont think Im heavy for my height. Also the way I usually breathe is in a rhythm of inhaling kinda quickly for 2 steps and then exhaling over the course of 4 steps. I dont know if this is correct, nobody told me to do this. But I have been told to keep a rhythm to my breathing and this is what Ive come up with that seems to negate the wheezing a bit. Im definitely open to other suggestions! 

Also I will remember to keep my head up, I do have a tendency to look down at my feet

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cy4j45h] (score 9, diepte 0) Work on form when you run head held high don't look at your feet. It improves breathing. The better your running posture the less energy you burn. As far as ruck marching again posture helps make sure your ruck is tight to your back. Focus on breathing and just keep putting one foot in front of the other. Build up your core muscles running will help build your legs. Just keep your eye on the prize and put one foot in front of the other. I never focused on how far or how long we were marching.
[cy4j4sp] (score 9, diepte 0) One of the best ways to improve your run time(for me anyway) is to do intervals.

Start with a mile. Run that bitch as fast as you can. (without dying)

Rest, run half a mile as fast as you can 

Rest, then run a quarter of a mile as fast as you can. 

Rest, run an eighth of a mile as fast as you can. 

Then do 100 meter sprints back and forth until you hate yourself. 


As for rucking, I'm a skinny fuck and absolutely can't stand rucking. 

I do well if I'm in the front, but if I'm in the middle, all the big boys who can't run like to take the fuck off at 10 minute/mile paces. 

Fuck ruck marches.
[cy4j8pn] (score 7, diepte 0) My running sucks too, hill sprints, long slow runs and 30:60's have helped take my time down from 20min to 17:03. Rucks I would suggest just getting out and doing it, I am on exodus as well and I worked on that before going in. Helped a lot.
[cy4oj3o] (score 5, diepte 1) Weighted running is terrible on the joints. I wouldn't recommend this.
[cy4swa5] (score 5, diepte 3) True, so why make it worse?
[cy4ohpk] (score 5, diepte 4) 2 miles absolutely is an endurance race, it's a fast one, but is considered by almost no one to be a speed race.

I ran competitively for years and consider myself to have been pretty decent, like D1 walkon decent, and guess what training for the 3000/3200m is like? A lot of endurance running (5+ miles) with auxiliary speed work. Not just pure speed work. 60/120s are super helpful because HIIT will help almost everything, but sayin that actual endurance work is useless for the 2 mile is ridiculous for anyone with even a semblance of athletic background.


Go over to letsrun.com and tell them that the best way to do better at the 3200 is to adopt a purely speed work training regimen and you'll get laughed off the site.

FWIW I don't agree with just running 2 miles either. I'm getting on a "miles are important" circlejerk here, but speed work is helpful. The answer is a mix. Which is why Army usually likes to do actual runs combined with 60/120s. One of the few things they get right.
[cy4r723] (score 3, diepte 1) I am one of those big boys you mention. Can only do a 14:30 but when I ruck, I get my revenge on the skinny fucks that run 12:00.
[cy4ja8t] (score 3, diepte 0) 30:60s, 60:120s will help with speed, distance running will help with endurance. Here's a few options that will help.

Go somewhere with a track. Airborne shuffle one lap to warm up. On the second lap sprint as far and as long as you can, when you can't any more slow jog back to the point where you started and do it again. Do this for 2 miles.

They sell weighted vests to wear for running. They actually help quite a bit and when you get to your unit you'll probably end up doing body armor runs, depending on mos and branch. 
Get one of those, or weigh down a backpack and go on a long run. 4+ miles. When you get done with the run with weights, do lunges without being weighted.
[cy4p4f9] (score 3, diepte 2) Being in the military is terrible on the joints.
[cy4t57z] (score 3, diepte 4) Because it's the Army way.
[cy4lfhz] (score 3, diepte 0) Just run 2 miles every other day. That will make your 2 mile time go down significantly.
[cy4mdgk] (score 3, diepte 2) > but it's inefficient for an older person such as OP 

Dude...he's 29.
[cy4o5z4] (score 3, diepte 3) Two miles isn't exactly an endurance race. He's going too slow and sprints will help that more efficiently than anything else.
[cy4oulm] (score 3, diepte 0) Dirty bulk all hbl long
[cy4qx1l] (score 3, diepte 0) Ruck march dont even worry about. You will not be dropped as long as you keep your feet moving and never give up. The running? Just do 60/120s every other day and youll see a marked improvement with what little time you have.
[cy6cy70] (score 2, diepte 3) That's like 40 in infantry years.
[cy4nzkl] (score 2, diepte 2) Sprint work does not build endurance and well as actual endurance work. And the dude is 29, not 50. I know that's old in the Army but it's real not in real life.
[cy7dn68] (score 2, diepte 0) The way I breathe and honestly the best way, is through your nose every 2 steps, and out your mouth every 2 steps. So one step breath in, another step breath in, another step, breath out, another step, breath out. When your feet land, do not land flat on your foot, on your heel, or on your toes, all this can result in shin pain, and landing on your heel slows you down. Its like applying the break everytime you land.

Land on the balls of your feet, and finally lean your body forward and look at the ground 3 to 4 feet ahead of you. DO NOT look directly down, nor directly ahead, look down a couple feet ahead of you. 

Plenty of videos on Redtube err....i mean YouTube that can help...(although I'm sure you will be visiting both websites)
[cy4rctg] (score 1, diepte 1) > Work on form

one thing I didn't realize was how much I twisted my torso while running.  HORRIBLE for breathing.
[cy5i9qy] (score 1, diepte 3) fucking ancient
[cy4opu9] (score 1, diepte 5) I didn't say endurance was useless but training to pass an Army run is relatively easy and much different than competitive races.

Going from 18 mins to under 17 in a few weeks is easily doable with just intervals. 

Adding in some moderate pace runs and longer slower runs, as I recommended in another post, is a bonus
[cy4m2m2] (score 1, diepte 0) I agree with the interval method, especially since you're older than the average recruit.  Doing that twice a week for 20-30 minutes at a time with recovery in between will help tremendously.


Generally doing three types of runs during the week has helped me the most.  Along with intervals have one or two sustained pace runs where you test your two or three mile time and one or two longer distance 4+ mile runs at a slower pace for endurance.  

For a more in depth opinion: 

http://m.military.com/military-fitness/fitness-test-prep/improving-your-pft-run-time
[cy6i9x4] (score 1, diepte 1) I EAT THE BUTTER TO MAKE ME STRONG
[cy4p11a] (score 1, diepte 0) There is lots of good advice from other posters about how to get better. My advice is to not fuck up this opportunity. There isn't a lot of time in basic training to get faster. You have two weeks to get some serious work in, don't let a single day go to waste. And don't stop working on push-ups and sit-ups. Keep reminding yourself how good it's going to feel when you get back to Basic and are a 20% better runner, and how shitty it would feel to show up worse off.
[cy4u6jt] (score 1, diepte 1) 170 at 5'9" is not fat. He might not be able to drop ten pounds.
[cy4y7rl] (score 1, diepte 1) It is the easiest way to get faster for sure. I've gained about 30lbs since August and I'm a data nut so I've logged my calories in, calories out, macros, daily weigh in, body fat percentage, resting heart rate, and 4-mile run times. There's a very clear relationship between gaining weight and getting slower, and I'm gaining 70% muscle & 30% fat. I've lost about 40 seconds per mile, though I am running 3 days a week instead of 6.
[cy524ww] (score 1, diepte 2) Right now I'm 6'2" and right around 182 lbs. I'm much faster when I am in the 170s but that is hard for me now on my 40s.  

I didn't say dude was fat but he wanted advice so that is the best I could give.
[cy4rde5] (score 1, diepte 0) wind sprints
[cy4spwq] (score 1, diepte 0 OP) Running, and rucking, is all about conditioning. It just takes time with consistent training to make improvements. When you start plateauing is when you know things need to be changed up in your regime.

Check out 

http://www.coolrunning.com/engine/2/2_3/181.shtml

coolrunning.com has lots of tips and advice for technique, nutrition, and training regimes.

Just remember: if it doesn't challenge you, then it wont' change you. Embrace the suck.
[cy4uw1a] (score 1, diepte 0) Endurance: Run longer distance 3+

Speed: Sprint intervals

Ruck: Dead lifts, squats,actually go ruck marching.


Now go do the work.
[cy51582] (score 1, diepte 0) You know how you hate 30/60s? Everyone does, they work though. They'll build endurance and speed. For rucking do like 100+ squats a day, whatever muscle hurts the most for rucks, work that muscle group out. Also core (situps and crunches are easiest) exercises will help rucks.
[cy5324a] (score 1, diepte 0) Eat as much food as possible, the energy will be good for when you get back.
[cy5gqgq] (score 1, diepte 0) Run about half a mile out to a place to do 60:120s and then run that same distance back.  Increase the distance out as you get better.  If you have the equipment available, you can try deadlifting, squats, and powercleans.  I just finished up a military athlete program that focused on those and went from a 12:30 to 12:15 with very little additional running.  Also was able to drop 20 minutes off my 12 mile ruck.
[cy634hp] (score 1, diepte 0) The way you pack your ruck can determine if you're gonna suck or stride. 

Heavy shit at the top, keep it tight, keep it high, your hip strap is the best part of the ruck, USE IT, when you toss that bitch on, make sure you alternate the chest and hip strap, distribute the weight evenly, when your hips are tired out, let out the hip strap, and tighten the chest strap, vise versa.

Personally, I like my chest strap and hip strap TIGHT the entire time, but when i first started, i rotated the straps as i went. 


Hell i'd even recommend not using a ruck at all, use an assualt pack for 2-4-6 miles, then once your form and cardio are on par, use a ruck for 4-6-8. 

I don't know what your job is, so I don't know if your gonna get some nasty 12-16 milers. 

But theres my two cents.
[cy639sp] (score 1, diepte 1 OP) 91 Echo, allied trades specialist. Basically welder.

Im just trying to get through basic training at Fort Jackson, which is not as relaxin as the "relaxin Jackson"  moniker suggests.
[cy4l5bf] (score 0, diepte 0) Do you have a breathing technique? That alone will shave an easy 90 seconds off your run
[cy4pdwa] (score 0, diepte 0) I am naturally a really great runner.  So I'll understand if you don't wanna take my BEST advice, but here it is:  Lose weight.    I SAY THIS because I never met a good runner that was heavier, go look at Olympic 1500m athletes this is what the apex runner looks like.  Dropping 10 lbs will make a HUGe difference.  

Drop the needless carbs out of your diet completely.  


Do some very long low intensity cardio work. Think like going for 7-10 mile hikes.  Just go as hard as you can maintain for the whole distance. Are you near mountains?  Do the same at elevation and up and down hilly terrain. 


 Mostly just don't take days off,  don't have workouts shorter than 5k either.    Short sprints or interval training IS NOT what you need.
[cy4m6c1] (score -2, diepte 1) Possibly, but it's inefficient for an older person such as OP I think. 30/60s and 60/120s help train the body to move quickly and builds endurance rapidly.
[cy4n2ju] (score -3, diepte 3) Ya. That's a big difference from 18-20 though.

