# Label-batch batch_0361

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
Schrijf het resultaat naar `batch_0361.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 18duj0n, 160qstz, kbwaec, zzxpfr, 1gxovlj, 6idsq7).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 18duj0n ===
SUBREDDIT: r/Costco
DATUM: 2023-12-08  SCORE: 4  REACTIES: 34
TITEL: Costco employees. What’s the best shoe to wear? I’m FE, freezer cooler, and carts more in body text
POST (source_id=post):
Seasonal worker and I’m busting my ass to get hired on, I have tried vans MTE (hiking shoes that are crazy comfy) Nikes, adidas, boots, different Nikes, i get horrible blisters that I’ve never had before with my shoes, and my feet are literally killing me after a shift. I ice my feet everyday. I know it has to be the concrete because damn my feet hurt.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kcjhz7e] (score 18, diepte 0) Hoka Bondi 8’s were a game changer for me. Yes they are expensive, but absolutely worth it.
[kcjhhu6] (score 8, diepte 0) Might look into good arch supports. If the arch is supported well, there's less pressure on the ball and the heel of the foot.  Any place they fit you for running shoes can suggest the right support.
[kcjg7mg] (score 4, diepte 0) Have you tried On Clouds?
[kcjmu0a] (score 4, diepte 0) Look, all of these are good suggestions but I’ve found above all else bring shoes to change into after merch and switching your shoe choice out several times a week is the best of all worlds.
[kcjo6h1] (score 4, diepte 0) The only thing I wear to work are Hokas or really good Brooks. Specifically I like to alternate between the two throughout the week.
[kcjk1lg] (score 3, diepte 0) Our insurance covers custom insoles at a podiatrist.
[kcjkzk2] (score 3, diepte 0) Hokas are super popular, but consider the shape of your foot when choosing. I have a narrow heel but wide fore foot, so a brand called Topos works great for me.
[kcjohii] (score 3, diepte 0) Get yourself some good Brooks or Asics if you want fancy. But Nike Monarchs with some Power Steps insoles and nice socks will help. I'm a mailman and that is what we use. Great quality insoles and socks.
[kcjghqr] (score 2, diepte 0) Hokas or on shoes I hear are probably the most comfortable but they are pricey. Its weird this post came up, I’ve worn the classic Vans low sk8 style for a whole year at Costco and my feet never once hurt. Just made the switch to a moderately pricey boot known for its comfortability for morning merch and holy hell me feet ache.
[kcl93xt] (score 2, diepte 1) Hard to get but is available:

https://www.costco.com/hoka-bondi-8-ladies'-sneaker.product.4000221381.html
[kckm4vx] (score 2, diepte 3) Well that sucks. When I went to get some they told me they didnt cover them. This is aetna and im in California. Unless they decided to start covering again.
[kck9gq9] (score 2, diepte 1 OP) Tried them, I constantly slip with the polished concrete
[kck0cpr] (score 2, diepte 0) Rotate your shoes - do not wear the same ones two days in a row. My physical therapist told me this and I have noticed tremendous improvement in foot pain with no other changes.
[kck1j2r] (score 2, diepte 0) Check your socks while you’re at it
[kcjf379] (score 1, diepte 0) Posts that don't follow r/Costco subreddit rules may be subject to removal. 

When applicable, please make sure that you're using a descriptive post title with product name(s) mentioned as it yields better subreddit search results. Thank you.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Costco) if you have any questions or concerns.*
[kck1kbm] (score 1, diepte 1) My daughter the nurse has settled on OnClouds after cycling through so many brands.
[kclp3r0] (score 1, diepte 1) Costco employee, OnClouds don’t cut it on concrete.
[kckcgim] (score 1, diepte 1) If you are under aetna they no longer do
[kckl4kq] (score 1, diepte 2) Starting in the new year? Because I was just fitted.
[kcknfr2] (score 1, diepte 4) 🤷🏻 who knows maybe when they arrive they will come with a big bill. I would call Aetna if I was you to clarify. And I might be calling for myself just to double check.
[kckngxo] (score 1, diepte 4) I’m also in California
[kcjkkrs] (score 1, diepte 0) I like all birds and have heard great things about on cloud as well.
[kck9g4m] (score 1, diepte 1 OP) Tried them, I constantly slip with the polished concrete
[kck5kkw] (score 1, diepte 0) I wear Keen Utility boots; they’re water resistant, slip resistant, they keep my ankles from getting bitten by run away flatbeds and bread pallets. Highly recommend if you can afford them. They have a wide toe box which I love
[kck807q] (score 1, diepte 0) Dr Martens non slips with arch support insoles. The super cushy walking shoes that everyone always suggests absolutely kill my knees and hips. They aren’t for everyone!
[kcl0zdi] (score 1, diepte 0) Adidas Ultra boosts is what I like. Can get them around 70  if your aren’t picky on color. Very light and very comfortable.
[kcl32gw] (score 1, diepte 0) Arch supports!! The floors are killer man. I've done FE, Merch & tires. When I was foods manager I wore Nike air max 270's (no arch supports) and my feet after my shifts never hurt after I switch.
[kcl692w] (score 1, diepte 0) Our PT recommended Hoka to me and I've never looked back, I recommend them to anyone who asks me about them.
[kcliiwv] (score 1, diepte 0) Will second the "lesser known" comment of: "it could be your socks".

Look for all cotton (maybe even light wool) in the 'hiking socks' section. you'll need to find something reasonable so you can buy at least 8 pairs. and then, like someone mentioned about switching shoes, switch out our socks halfway through the day.
[kclp65m] (score 1, diepte 0) My Hokas fell apart.  I recommend Brooks.
[kcmtri1] (score 1, diepte 0) I follow the guidance from a postural clinic. They test shoes twice a year and update their list accordingly. 

https://www.hruska-clinic.com/shoe-list/

I’m not a Costco employee nor am I affiliated with the clinic. But I’ve been following their recommendations for 4+ years and my back and feet have never felt better - even averaging 20k steps/day.

=== THREAD 160qstz ===
SUBREDDIT: r/AmazonFC
DATUM: 2023-08-25  SCORE: 8  REACTIES: 34
TITEL: Feet are in agony halfway through my shift, please help!
POST (source_id=post):
Hi all, 

I’m a new area manager, and unfortunately quite overweight and unfit. My feet are in absolute agony about 5 hours into my 12 hour shift and I’m really struggling to keep going. 

Any tips on how to help my feet? I don’t think I can do this much longer with how much pain I’m in and I just can’t stand for 12 hours right now. 

Thank you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jxosexd] (score 10, diepte 0) buy your shoes wider. As you go through your shift. your feet will expand. so if you’re buying a normal size shoe that’s D. You might want to try an E or EE size.
[jxntu2e] (score 7, diepte 0) Safety shoes: Don’t buy the Zappos shoes. 

Obviously you’re on RT if you’re working 12hr shifts. 

You need custom orthotics and insoles if you want to survive. 

In all seriousness, you need to go to make use of the health insurance. Tell your GP to send you to a podiatrist before your toenails turn blue and fall off (it happens), and Amazon Aetna pays for custom orthotics and insoles. This is a work necc
[jxo15z4] (score 7, diepte 0) After you get home get a tennis ball and roll each foot on it. Soak your feet in some epsom salt lukewarm water. It takes about a month for your body to get used to it and at the end of the shift your feet will still hurt from being on them for that long but it should be bearable.
[jxqe1mu] (score 7, diepte 1) Missed the opportunity for God have mercy on your sole 🤦
[jxnwk3d] (score 5, diepte 2) Reduced Time. Those of us who work 12 hour shifts Thursday-Friday-Saturday graveyard. 

RT means nothing during Peak. Get used to 14 hours 5 nights a week.
[jxnvv7l] (score 3, diepte 1 OP) Hi, I will look into this! Also what is RT?
[jxo27c6] (score 3, diepte 3 OP) I don’t have that, I work 4 days 12 hours a shift
[jy2euqx] (score 3, diepte 1) I second that. I walk all day and the only shoes that work for me personally are random shoes I’ve found on Amazon or online. Almost always half the price of the Zappos. Free or not they kill my feet. Wish Amazon would just do a voucher… for Amazon where I buy mine.
[jxoszk6] (score 3, diepte 0) May god have mercy on you soul and feet for Amazon will not
[jxog6y8] (score 2, diepte 4) Peak forces everyone to have mandatory overtime and usually to the max. 60 hours a week or 7 days is max.
[jxpfp3b] (score 2, diepte 4) When peak hits that could go up to 6 12 hr days or more. And as an AM and salaried no extra pay.

Having a change of shoes midday can help. I’ve personally found that gel inserts feel better for longer then memory foam ones.  If you are standing in one place make sure you have a pad on the floor.  Should be one if you are at the AM desk.  You can also usually rest a foot on the table supports and switch them as needed to give them a break.  When home soak feet in warm water with Epsom salt.  

You said overweight so are you diabetic? If so or possibly so you need to really watch your feet and legs.  Medical accommodations might be needed.  Also new people often have foot pain for the first few weeks and sometimes adjust.  If you have blisters, Amcare should have blue blister pads to help.

And just remember this when your AAs are limping around and try to be nice
[jy4g5nk] (score 2, diepte 2) You can be reimbursed for shoes you purchase outside of Amazon. Safety shoes are mandatory, and if you take your receipt to HR they will reimburse you for the cost of your safety shoes. It’s one pair per year, and you can use your Zappos credit for insoles, socks and other overpriced junk on the site. Amazon doesn’t advertise this to employees, but just make sure the safety shoes are compliant for your warehouse. Some positions and warehouses require steel toes, so just make sure the ones you purchase are compliant to your position and warehouse. How do I know this? I used to work HR.
[jxohjbb] (score 2, diepte 0) What shoes are you wearing? I bought sketcher memory foam safety shoes and they've been a game changer on my feet. All my previous safety shoes used to hurt so bad, also I've lost 40-50lbs in the last year and feel like that's helped me out a lot too.
[jxoobiz] (score 2, diepte 0) "smoke weed errday"
[jxpf3xm] (score 2, diepte 0) Make sure your toes have room to spread, so if needed get safety shoes with a wide toe box. 

Inserts are mandatory. Get the ones for over weight people and for standing and walking on concrete (look on Amazon)

Compression socks. They help stop the blood from pooling in your feet. 

When you get home put your feet up to help move the blood that remains pooled in your feet. I used to put the up on the wall so they are above head and heart level. 

It's gonna take time. Your feet are always long to hurt to some degree but you get used to it. I was about 5 months in (seditaty before that) before I figured out the job wasn't going to kill me lol. I was convinced it was.
[jxu2c2n] (score 2, diepte 0) use two pairs of shoes. swap them halfway through your shift. also bring clean socks for the shoe change and let your feet air out for a bit before you put the fresh set on.

if your feet get sore and/or sweat a lot this is a game changer.
[jxnrzps] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[jxntie4] (score 1, diepte 0) Good shoes, insoles, compression socks! If you’re able to, walking around too - that always feels better to me than just standing

If it gets worse and nothing helps, maybe seeing a doctor to get a medical accom?
[jxrjcr0] (score 1, diepte 2) Are you in with your OMR/WHS partners? My site had some incredible insoles for AMs.
[k44azse] (score 1, diepte 3) All sites atleast in Oklahoma won’t reimburse. You either use the credit for Zappos or you’re out your own.
[jxohukg] (score 1, diepte 0) Yea drive to Walmart and buy some Shultz for your feet, wear wide-safety shoes. Massage your feet at home daily, they will get used to it over time and the Pain will go away.
[jxohv8b] (score 1, diepte 0) Let your feet build up callous, you gotta get used to the pain lmao
[jxqi639] (score 1, diepte 2) Take my imaginary up vote
[jxpq4s2] (score 1, diepte 0) Im overweight myself and I'm not going to lie to you it's brutal.

These shoes (order half a size up) [https://www.amazon.com/dp/B095WYM1BY/ref=twister\_B0C7GS7CSC?\_encoding=UTF8&psc=1](https://www.amazon.com/dp/B095WYM1BY/ref=twister_B0C7GS7CSC?_encoding=UTF8&psc=1)

&

These insoles [https://www.amazon.com/gp/product/B01M8O5HLY/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B01M8O5HLY/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

are the best I have found to take the edge off and make the shifts tolerable.
[jxqe5ex] (score 1, diepte 1) These are really light and you can use your yearly Zappos for the insoles. I would work 50 hours a week in these and no feet pain. Sole is light rubber and not plastic. Safety shoes as well. They are not on Zappos but I get 1 year out of these and I always buy them on Black Friday if I can.
[jxqlp1x] (score 1, diepte 0) Do you have flat feet or regular arch?
[jxqm9g5] (score 1, diepte 0) Get pace insoles from treadlabs and the orange ones from superfeet while you wait dor the order to arrive.  Superfeet can be icked up locally.

Get the dolomite shoes from orthofeet.
They're also sold on zappos

https://www.orthofeet.com/products/dolomite-work-shoes-brown?currency=USD&variant=39831880826951&gclid=CjwKCAjwoqGnBhAcEiwAwK-OkUc-caSc1gCQBJhTHHcbDt3FKskvOFl4mvi8M1PdibsTHNK9VcaGRRoCqmcQAvD_BwE
[jxqo9i4] (score 1, diepte 0) Fo somewhere or use a brannock device to get your foot size.  Go to the brannock website to be sure you're using the device properly. 

Order pace insoles from treadlabs.  While you wait buy the orange superfeet to use while waiting for treadpab order.

Get dolomites from orthofeet.  They are also sold on zappos
[jxqpcpe] (score 1, diepte 0) Buy gel insoles and wide safety shoes, also you mentioned you just started so this is very normal, your feet are going to adjust is about 2weeks. Try taking some pain killers, just push through eventually your feet get used to it, it's just those first few weeks that are brutal.
[jxqt3o1] (score 1, diepte 0) Fight for microbreaks for you and your AAs. Being on your feet for so long causes health problems
[jxr82qg] (score 1, diepte 0) Every chance you get, take your shoes off and do plantar/dorsiflexion. Also rest, ice, compress, and elevate once you get home.
[jxt61da] (score 1, diepte 0) Buy sorbothane insoles. Seriously. I’ve spent so much money on everything else but sorbothane specifically is shock absorbing. I think they have a couple different types of insoles so check out which you think would work best for you. Helps relieve any knee & Achilles tendon pain. I’m not sure what durometer other insoles are but by the 6th hour I wanted to rip my feet off. Every other insoles I’ve tried sucks ass & I was leaving with swollen ankles when I first started. I’ve never had swollen ankles in my life & am athletic. Concrete will mess you up walking on it that long. I’m RT shift so I feel your pain. Hang in there.
[jxu5jny] (score 1, diepte 0) I tell this to everybody, to go CVS or whatever pharmacy, get acetaminophen or ibuprofen 200mg, compression socks or leggings (the socks help but they squeeze a bit too much for 12 hour shifts), gel insoles, caffeine pills (smarter vitamin from Amazon, I highly recommend, we call them senzu beans) if you're overnight just in case you got shit sleep or you're just sapped.  If you're just standing around at a desk, find a tote to elevate one foot at a time, let's the pressure off a lil. You could also cover a rebin wall, moving helps.
[jy32w4l] (score 1, diepte 0) AYE 12 HOUR SHIFT GANG
[jxowf8c] (score -1, diepte 0) Stop eating
[jxphwrw] (score -1, diepte 0) Best for you to quit.

=== THREAD kbwaec ===
SUBREDDIT: r/FASCAmazon
DATUM: 2020-12-12  SCORE: 5  REACTIES: 34
TITEL: My feet are killing me!
POST (source_id=post):
I just started my job at an Amazon fc and got trained as a packer. I like the job but the worst thing about it is that my feet are killing me !! During the middle of the shift on breaks I’m in so much pain just walking to the bathroom. Are there any methods to try and reduce the pain as much as possible ?

Edit 1: I forgot to mention that I have flat feet !

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gflrcsy] (score 5, diepte 1) I see people walking around in Uggs and Chucks, even backless house slippers. TF... I look and wonder how they’re not absolutely dying?!
Months in, and the first wk of Peak had me limping by first break.
[gfl1g7w] (score 3, diepte 0) It took me several weeks for my feet to get used to standing for so long. Did you buy the pair of shoes through Zappos that Amazon pays for? Don't buy shoes with memory foam, wide shoes may help, and make sure they are quality shoes. I had a co-worker that wore Wal-Mart shoes and complained of foot pain.
[gfl62me] (score 3, diepte 2) I bought the Reebok fusion flexweave work and they are very comfortable.
[gfl5d5y] (score 3, diepte 0) I also have flat feet. You have to get the expensive Dr. Scholl's that cost like $40 and you stand on the machine and it measures your feet. Don't get the 10 dollar Dr. Scholls they do nothing. Most of the shoes on Zappos are not going to be comfortable if they're composite. I wear regular tennis shoes. My foot pain was unbearable and no I didn't get used to it. The inserts were a lifesaver.
[gflj3zb] (score 3, diepte 0) Go to zappos.com/AmazonSafety and create a Zappos account, then put in your first and last name and your Amazon login ID (ex. johnsy, not your employee number). You get a $110 credit and a 10% discount for anything spent over the initial credit. I got a free pair of shoes this way. The credit renews anually.

Edit: it took a week or two after I started before I was eligible, I guess it takes a bit for the information to populate in Zappos' system.
[gfmrqz0] (score 3, diepte 0) Mine will too again when I come back. But I'll take sore feet anytime over having covid again shit
anyhow having nearly flat feet as well , one thing that helps me, which may just be psychological is to always have another pair of shoes with me to switch into halfway through.
[gfndt1u] (score 3, diepte 0) Amazon gives u the $110 for Zappos I used it on insoles and shoes, the shoes didn’t work out but the imsoles are a big help.  So I would say use the money on the insoles with the best rates (which u can see if u click on the item) and left over use to get shoes.  Have to be Amazon approved so just type Amazon in the search and it comes up
[gfkxtg6] (score 2, diepte 0) Dr scholl's insoles
[gflfoec] (score 2, diepte 1) The hell they do.
[gfn3um0] (score 2, diepte 2) Uggs are the most comfortable - don't believe the hype.  Uggs classic boots are heaven.  Also, Vans Sk8 and Nike Tanjun.
[gfl8am9] (score 2, diepte 1) this. they range from 40-60 and are 100% worth the investment
[gflsql8] (score 2, diepte 0) If you don't have a hike to your car and have time change your socks and shoes during Breaks.

I buy a $65 pair of New Balance every 3 months.
[gfn7r2g] (score 2, diepte 0) 100% get new shoes, you should be able to get good free shoes off Zappos. Talk to HR or your manager if you need help but it should be straight forward going on the app. If you work often you might want to alter between two shoes though. Nike Tanjun or any Sketcher/New Balance work shoes should be good for under $50.
[kukq24g] (score 2, diepte 1) Ahh I just rolled my feet on a ball... the relief! Thanks
[gfopjrs] (score 2, diepte 0) I ice my feet each break and for 20 minutes when I get home. It does get better. I have a condition that causes severe swelling in my feet in general. I thought I was gonna die my first few weeks but it does get better, I promise
[gfqpd3j] (score 2, diepte 0) Don’t underestimate how much good shoes help. I paid about $80 for some new balance shoes meant for being on your feet for long hours, my feet slightly ache when I get home but it’s so much better than limping like I was before. Get a slightly bigger size because of swelling. I also soak my feet in epsom salts after every shift, takes the pain away completely. I also high recommend insoles. Good luck.
[gfl4yct] (score 1, diepte 1 OP) I haven’t been able to figure out which shoes on Zappos are best for flat feet. Are any of them good ?
[gfonqod] (score 1, diepte 3) Comfy yes, but for walking 30+ miles in five days? Nope.
[gfmt66j] (score 1, diepte 1) Link to the Zappos shoes please
[gfl8hnw] (score 1, diepte 0) get some really good insoles. that way you can move them to different tennis shoes. also having one or two different pairs for work is good as well. switch them out daily.
[gfle4q8] (score 1, diepte 0) I'm repeating what others have said, but nobody has said all the things, so here goes:

* Good shoes! Don't be afraid to spend a lot on shoes, because it really is worth the investment.
* Multiple pairs of shoes. Switch them out daily.
* Insoles for your shoes.

It really is all in the shoes. I don't really know any other method to reduce the foot pain than to have really good shoes. [Here's the ones I bought](https://www.amazon.com/Timberland-PRO-Powertrain-Industrial-Construction/dp/B01MY33FE5). I also have flat feet.
[gflhdzb] (score 1, diepte 1) Not bad. For $100. I wouldn't recommend anything under $160-200 though. Look up Hoka One One. Thank me later. Docs recommend to people with foot issues, flat feet is the least bit.
[gflq9aa] (score 1, diepte 0) Vionox insoles*. More than one pair; rotate. I wear trail runners. Brooks and Saucony.
* I’m 99% sure you can use your $110 Zappos money on insoles. And they are awesome - call them and they’ll help you choose the best product for you. I bought Terra and other than being heavy, they’re comfy - but I only wear them every third day. 🤷🏼‍♀️

My FC is only having new associates work 40 hour weeks during peak... I hope you didn’t start on 55s. Ouch!
[gflqf4h] (score 1, diepte 1) Oh. And I do highly recommend Nike Vapormax.
[gfn11eh] (score 1, diepte 0) I had the exact same problem. I went out bought some new balance sneakers and some good insoles. Most importantly I bought a bigger size. Your feet swell after being at work. Make sure you have shoes that give your feet plenty of room. You should not ever have to "break in" a shoe. If it's tight now it will be agony later
[gfnbgit] (score 1, diepte 0) Even with the best shoes and feet it takes a few weeks before basicly anyone can get through the shift or work week w/o any feet pain....good shoes and socks and or insoles do go a long way though...

Also stay hydrated and don't forget your feet when stretching.
[gfnttym] (score 1, diepte 0) Stretch at least once an hour. Pause and crouch down for like ten seconds making sure to bend your knees.
[gfo27nf] (score 1, diepte 0) Stretch before your shift/breaks/end of shift, insoles are a life saver, and when you’re not working roll your feet on a small ball like a lacrosse ball to release tension!
[gfoff04] (score 1, diepte 0) Not sure if it would help much, but I usually have blister-resistant socks. Probably won’t help the pain, but might help in a different way
[gfohckj] (score 1, diepte 0) Expensive insoles really helped me
[gfqr2xb] (score 1, diepte 0) If you have flat feet like I do try using some tape if your skin isn't sensitive  to tape it really helps the method. Not just any normal tape https://youtu.be/fj6LVji7IxU kinesiology tape caus everything like comfy shoes this and that sure it helps a lil for the start but at the end sheesh. Whenever you have the chance try it out, it helped me a lot more then it did with insoles and shoes the tape. I use kt pro tape since it sticks really good
[gfsrluo] (score 1, diepte 0) Buy some insoles
[ocy6mfc] (score 1, diepte 0) I'm not sure if you're still there, but Amazon sells these extra wide steel toe shoes that worked well for me as well as inserts and orthotics. I also have flat feet. My feet still ached, but definitely not as bad as they did without all that stuff.
[gfkys39] (score 0, diepte 0) Inserts, and after a week at most your feet adjust.
[gfm1jsz] (score 0, diepte 2) Mine adjusted after a week.
[gfl1p8q] (score 0, diepte 0) I had the same problem when I started had lots of pain from my lower back all the way to my feet id take some pain killers but it was still there after like a week it wasnt hurting as much. It sucks but just keep pushing on idk if it’d help you but talking to yourself kinda helps keep your mind off the pain.

=== THREAD zzxpfr ===
SUBREDDIT: r/Construction
DATUM: 2022-12-31  SCORE: 81  REACTIES: 34
TITEL: Condition your boots! They’ll last longer and keep your feet dryer.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j2e7vp5] (score 22, diepte 0 OP) Felt like I had to make a post about this. The reason all your boots aren’t lasting is moisture. They get dried out and either bust at the seams or crumble. Every time mud or concrete drys on the boots it pulls moisture out. You have to knock the junk off and wipe a conditioner on like once a week. People used to know this. Shoe shiners literally made a living out of it. They weren’t just there to make rich peoples loafers look nice. They were there to keep working men’s boots from falling apart because good boots were expensive and made to last. They still are, but you have to take care of them a bit to get that life out of them.
[j2e80ov] (score 9, diepte 0) I use neatsfoot oil on my tool pouch and boots
[j2er2yu] (score 8, diepte 0) You also need to replace the soles and the insoles. Walking on worn boots can alter your step and fuck your feet up.
[j2elemk] (score 7, diepte 3) Doesn't that just dry out the leather though? Without a protective coating of wax or just some conditioner I'd imagine the leather gets dry pretty quickly. I usually do a couple layers of conditioner and seal it with wax and that usually gets me through about a month or 2 depending on what conditions were in
[j2emoi4] (score 6, diepte 0) I've been preaching this for years. Everyone on my jobsite goes through a nice set of Redwings or Irish Setters in like 6mo-2 years. My $100 set of Carolina loggers is currently on year 5 and have been through some pretty awful conditions and I can still wear them casually because they look great (minus a few scratches). There are two key points to keeping your boots lasting long term: 

1.) The more leather, the better. 

Yeah, leather isn't as breathable as other materials, but it's much, much more durable than goretex or canvas. Those materials cannot be maintained so they inevitably wear out (long before the leather does). Almost every pair of boots I've seen that need to be replaced are ripped along the seam where goretex meets leather and that's not a coincidence. 

2.) Constant maintenance. 

It's not enough to hit it with a brush and get the top layer of dirt off. Plenty of mud/sand/etc gets into the leather grain, and as it dries out, so does the leather. Like OP, one should use saddle soap to coagulate and remove these particulates, then condition (to put moisture back into the leather), then wax to create a protective film (you can also use those hydrophobic sprays but that will damage the leather over time.if you're not constantly maintaining the boots). 

I just know I can't afford to drop $400 every 6mo-2yr when it's entirely preventable with a little elbow grease. Plus, my boots have been getting broken in for 5 years now - they're insanely comfortable and hold up to conditions immaculately. Polish ya damn boots
[j2fa7d7] (score 5, diepte 2 OP) You guys are hating with the downvotes a bit but it does say polish on the can.
[j2etkbr] (score 5, diepte 1) This is the way to do it.  Coming from a horse person lol.  OP use some neatsfoot oil on your boots after the saddle soap.  The soap will clean the boots, but it won’t condition the leather very well.  Neatsfoot oil will keep the leather nice and supple, and more waterproof.
[j2eay06] (score 4, diepte 1) Do you saddlesoap then oil? Or just saddlesoap
[j2eoilc] (score 4, diepte 1) Oh my god yes!

I had a pair of leather boots I polished twice a week back when I worked on a farm. Same boots that saw 2 feet of mud and shit regularly also got compliments for their shine. Wore them close to every day and they are still with me after 15 years
[j2et6j1] (score 4, diepte 0) I accidentally got fluid film on my boots once and it actually works out pretty well.
[j2ebo4b] (score 3, diepte 2 OP) Just saddle soap has worked well for me.
[j2epmcc] (score 3, diepte 4 OP) I’m just doing the bare minimum here with the saddle soap.
[j2eljuq] (score 3, diepte 1) It's saddle soap, and it's made to remove all the particulates that get wedged into the leather grain. As those particulates dry out, they dry out the leather as well which makes it prone to ripping.
[j2gm3tc] (score 3, diepte 1) do you swap the outer soles? For me, the soles usually wear out before the leather fails.
[j2eu4h9] (score 3, diepte 1 OP) That’s an interesting idea
[j2ejlp3] (score 1, diepte 0) Bear grease
[j2ejxpl] (score 1, diepte 0) What does it do to help and what do you use ?
[j2ig9uq] (score 1, diepte 2) I don't personally because they're vibram soles and I have a pretty good gait, there's not much you can do about that though except avoiding wedge sole boots
[j2j7g3u] (score 1, diepte 3) I wear Lowas with vibram soles too, didn’t change anything regarding wear
[j2l64bk] (score 1, diepte 1) Fluid Film has lanolin in it, which works wonders on leather.
[j2etsfw] (score 1, diepte 0) Take care of your equipment! They’ll last longer and work better.
[j2f5n36] (score 1, diepte 0) Then put them in the oven on low for 10 minutes to let that get in the pores and stitching.
[j2fdv91] (score 1, diepte 0) I use mink oil about once a month. Granted im a supervisor so I dont get too dirty but I’ve kept my boots in great shape doing this.
[j2fk5o7] (score 1, diepte 1) I do the same thing and I would highly reccomend it!
[j2l6f9q] (score 1, diepte 1) Go easy on  the mink oil. It has a tendency to soften the leather. If you are not careful you can end up with safety moccasins.

Go with something like snowseal for the longer term.
[j2fdxyx] (score 1, diepte 0) Taking care of your boots is super important, in my book.  

About once a month on a Friday I will scrub all the dirt and mud off with warm water and a sponge.  Then they go on the boot dryer over night.  Next I put saddle soap on them. Sunday morning I will rub a little mink oil into them, replace them and put them back next to the door.  I have never had an issue with the leather on any of my boots.
[j2fsmz7] (score 1, diepte 0) Thanks for the reminder now I just need to find my kit.
[j2furwa] (score 1, diepte 0) What kind of boot oil or wax do you recommend?
[j2fwhem] (score 1, diepte 1 OP) I’d recommend what go pack go said above
[j2gajid] (score 1, diepte 0) Get a boot dryer! It will change your life. Use it in the summer when your boots  are sweaty as a swamp!!!!!!
[mb69ir8] (score 1, diepte 1) Ironically my feet as dry as a bone in summer. Only winter do they get wet.
[j2ge6a3] (score 1, diepte 0) I’ve been putting off saddle soap and conditioning my work boots for like 3 months now. I think I’ll ring in the new year by giving them a little love. Might get another year out of them with a resole as well!
[j2ggh2e] (score 1, diepte 0) Do Keens Cincinnati need this?
[j2gsbw8] (score 1, diepte 0) Mink oil
[nofwhm9] (score 1, diepte 0) Clean with dish soap and water, condition with Obenaufs
[j2en9ok] (score 0, diepte 1 OP) Keeps the leather supple so it doesn’t break down as fast. I use saddle soap. Takes five minutes. You just wipe it on with a paper towel. Boot oil works too is my understanding.

=== THREAD 1gxovlj ===
SUBREDDIT: r/Construction
DATUM: 2024-11-23  SCORE: 5  REACTIES: 34
TITEL: Keeping feet warm?
POST (source_id=post):
Need some good advice when it comes to working outside in the winter and keeping my feet warm. Today was the first day that it’s been really cold and my feet got really cold to the point wear my toes hurt. I wear pull on boots “cowboy boots “ with merino wool socks and my feet were freezing. I stand a lot at work for hours at a time outside. I’m a vacuum/ jet truck operator for sewer cleaning company and I stand for hours at a time at the hoes reel cleaning the sewer line. I really don’t know what I’m doing wrong, I bought good quality soaks and my feet are still getting really cold.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lyiotaj] (score 9, diepte 0) I work for a local county and our job primarily is snow removal. (In the winter) My first winter was -60° wind chill. 14 days in an Oshkosh with a snow blower attachment. Baffin Boots. Arctic, polar, what ever you think will fit the bill. They have big air pockets as interior foam, mold to your feet and keep that air layer between you and the boot. And a thick sole. I was fortunate enough to get some 200+ dollar boots at fleet farm for 60 bucks on clearance. I bought two styles. Ones I can drive with and ones I can just stand there in. I hear they use them in North Dakota in the oil fields. 

Something worth looking into for your needs.
[lyiv1go] (score 7, diepte 0) Buddy cowboy boots for a vac truck In The winter? You’re stressing me out as a Canadian. I wear bogs they’re like a neoprene rubber, I prefer the full length, they’re fully waterproof… probably not warm enough for you you probably want baffin’s but, they’d be a start. My feet stay warm but my job is pretty active. 

Changing socks is big, every break. 

https://www.bogsfootwear.ca/shop/style/72132PP-001.html
[lyinecm] (score 5, diepte 2) It can be tedious and smelly but switch to shoes or non insulated boots hopping between jobs .  You’ll be comfier for the drive either eay
[lyj00mw] (score 4, diepte 2) go to their website, get the heavy hiking socks.  I have a some that are older than my kids, who I just went to the bar with the other day.
[lyiwyew] (score 4, diepte 1 OP) Thank you I really appreciate it. I’m thinking of putting the cowboy boots away for the winter and going buying better boots. My feet shouldn’t be this cold this early in the season. This is the first year wearing cowboy boots for winter.
[lyjjz3w] (score 4, diepte 2) Cowboy boots are awesome but imo they have no place in construction…. That said I’m on concrete and asphalt 90% of the time so I have green patch “running shoes” for the indoor/warm months…. My cowboy boots go on when I go out at night… guess I’m a poser😉
[lyimm5y] (score 3, diepte 1) This.  And change your socks at lunch.  Wet is cold
[lyiux96] (score 3, diepte 0) heavy Darn Tough socks have always done it for me, I also wear lace up boots that are insulated in the winter.  non-metallic toes can help as well
[lyiv8fy] (score 3, diepte 0) If you're not in extreme cold, like below 0 rubber over shoes will help.
[lyj1rui] (score 3, diepte 0) Cowboy boots have zero insulation size up in width for your winter pair. You’re gonna need bigger socks… or better boots.
[lyjhv2m] (score 3, diepte 0) I worked in northern alberta for a few winters and wore these

[https://workboot.com/products/bama-inserts](https://workboot.com/products/bama-inserts)

They are amazing.

Get a couple of pairs, and switch them out during the day as needed. They will wick up all your foot sweat, and you won't have to change your socks, just the bamas.
[lyim7wz] (score 2, diepte 0) If your standing around you want something rated to -40 you’ll never get cold but you will sweat in them if you wear them inside or driving to work with the heat on and then get cold
[lyiz8lg] (score 2, diepte 0) I work outside all winter as well and I spend 4 bucks a day on foot warmers that look like a shoe sole. They are made by hot hands brand if I remember correctly. Work at a job now that buys them for us. Worth every penny to keep my feet warm.
[lyjxk5d] (score 2, diepte 0) I have a pair of insulated Red Wings that do pretty good. But, for those cold days I have a few pairs of battery powered heated socks. I can adjust the temperature so that the battery lasts 8hrs and they are just warm enough to keep my feet comfortable. On the really cold days, I am able to switch out the batteries to keep them going.
[lykdu72] (score 2, diepte 1 OP) Seen the heated insert on Amazon, was tempted to buy
[lyk1l74] (score 2, diepte 0) Insulated boots and keep them dry. Real wool socks over cotton ones of you can stand the feeling.. change them if you sweat.
[lyk2xs0] (score 2, diepte 0) The best part about working outside is not thinking about working outside yeah it could be cold or it could be wet that day but warm thoughts nice sunny day in the Bahamas fort Lauderdale Kissimmee all good warm spots 33plus anyways I work outside year round in plus 30 to minus 40 in the winter it could be for days out in the cold you get used to it but the mindover matter mindset is crazy you'll be toasty warm just takes some conditioning
[lyk3rvi] (score 2, diepte 0) Wool socks.
[lyk7pie] (score 2, diepte 0) "good socks" how many pairs do you wear. Even with good insulated boots I'll have a pair of cotton socks and a pair of those this triple wool socks at -10 c. When is -20 I'll have two pair a of cotton socks. It's also important to have the right size socks that aren't too tight and cutting off circulation. You also don't want the boys to be too tight as air is what really insulates you. So if you're socks or boots are too tight sometimes it's better to wear less socks. 


As for boots, Dunlop or Baffin make good "insulated" rubbers, make sure to get them big enough to wear whatever socks you want. You can also get socks/little slipper things that will wick the moisture away from your feet, which some people find help. When looking for a more normal winter work boot make sure it's insulated and has a composite, not steel, toe. 


[insulated rubber](https://a.co/d/d6Yn0zH)


[general purpose winter work boot](https://www.marks.com/en/pdp/dakota-workpro-series-men-s-8-inch-composite-toe-composite-plate-8516-waterproof-hd3-work-boots-11461920f.html?colorCode=COLOUR_BLACK)


[boots for extreme cold](https://www.marks.com/en/pdp/dakota-men-s-thermalectric-heated-composite-toe-composite-plate-winter-boots-81781672f.410037862340.html?gclsrc=aw.ds&gad_source=1&gclid=CjwKCAiAl4a6BhBqEiwAqvrquvwOgbeMXU5zhUbrEB4r_uwKy9x-OhZSmkL-vo4nFc9ywFgPyjFv1BoCxdMQAvD_BwE#store=12)


I have 3 pairs of winters of these types depending on the specific work I'm doing. Make sure to only use them when it's cold enough as they're generally made with softer material, as the cold hardens it up. So if you wear them when it's too warm they are going to experience significantly more wear and tear and you'll be cutting down their lifespan quite drastically. Kinda like winter tires in the summer. 


Anyways hope this 3am Reddit boot rant helps. Also a general thing for staying warm in winter is layers, lots of little layers keeps you just as warm and more mobile than having a couple really thick layers.
[lykand2] (score 2, diepte 0) Walmart sells toe warmer packets like for camping they work ,they are alittel uncomfortable at first but when they get flat and hard they are great
[lykie22] (score 2, diepte 0) I work as a pipelayer outdoors most of the time in Canada. I use a pair of timberland pro men’s pac max winter boots and my feet are always warm. Also very good at keeping water and snow out.
[lyimt98] (score 1, diepte 1 OP) I appreciate your advice! Probably is I drive to the job site and do the work and move on to the next all day long. I could be at one job for 6hrs and the next day I could have 5 jobs at 1hr each and spend more time traveling to the next job.
[lyimjo0] (score 1, diepte 0) Change your socks frequently. Once you start sweating, and your feet sweat like hell, staying warm is impossible.

An old J-man of mine used to always talk about how he would throw his clothes in the dryer at the local laundromat to warm them up. Never had the opportunity, but it sounds awesome.

I also wear insulated boots, makes a world of difference up here in Massachusetts.
[lyiqba4] (score 1, diepte 0) Make sure the rest of your body is warm. Layers
[lyit7of] (score 1, diepte 1 OP) Rest of my body is warm. Just hands and feet are the issue. But feet are the main problem
[lyiru5n] (score 1, diepte 0) Nice quality wool socks and waterproof boots. Nothing fancy.
[lyiswnn] (score 1, diepte 1 OP) I need to find a good pair of socks. I have merino wool but that doesn’t mean they’re actually merino wool. Could just be labeled that for higher retail prices. Because I feel my feet shouldn’t be this cold already at 30 degrees out with good socks. It’s only the beginning of winter and going to get colder
[lyixidu] (score 1, diepte 1 OP) Just ordered a pair of darn tough off of Amazon, highest merino wool I could find was 79%.
[lyktzt1] (score 1, diepte 3) Yeah; I've been wearing these under my Keens and Twisted X boots in near-freezing temps and my tootsies stay toasty. That's absolutely worth the $27 a pair.

The Amazon blend is crap. Way too thick and yet hardly any warmth. Those are my house socks now.
[lykdog3] (score 1, diepte 1 OP) My company provides the hand warmers and feet warmers as well, but wouldn’t the feet warmers cause my feet to sweat ?
[lyjzxyb] (score 1, diepte 0) You wear uninsulated cowboy boots that probably aren't waterproof in a job where you're standing still and got water everywhere. 

Get some proper insulated boots. 

Everyone likes Dunlop Puroforts but unless your feet are moving, you'll get cold feet. My buddy sells em and was telling me the way they keep you warm is the lining generates heat with friction or something (he told me years ago tbh). 

Get some big shit kickers that have lots of insulation and make sure your socks are staying dry, bring extra pairs if you have to.  This includes sweat as well.
[lykf3bf] (score 1, diepte 1 OP) I have a pair of tingly ASTM F2413-18 , not sure if those are better to wear. I would wear them when in the sewers we’re the water can be high
[lykf6ju] (score 1, diepte 0) Get yourself a pair of 5 buckles. Easy on easy off over your cowboy boots.

=== THREAD 6idsq7 ===
SUBREDDIT: r/electricians
DATUM: 2017-06-20  SCORE: 13  REACTIES: 34
TITEL: I'm desperate for some boots for my nasty, hot, sweaty feet..
POST (source_id=post):
I'm at a loss here..I've tried more socks then I can count. I love my red wings but they just cant do it for summer. Can anybody recommend some good summer boots? 

It does not have to be waterproof. It definitely needs a composite toe, and I would really prefer maybe a 4" or 6" for ancle support. Electrically insulated is preferred, but I guess not mandatory.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dj5etjt] (score 18, diepte 0) If you find a good pair of summer boots,be sure to let us know.
[dj5s8mu] (score 8, diepte 0) Whatever you find, I highly recommend buying two pairs. Rotate boots daily and throw them on a boot drier.
[dj5otq2] (score 5, diepte 0) Keens
[dj5g7t7] (score 4, diepte 3) Thank you friend
[dj5g75c] (score 3, diepte 2) > OSHA does not generally consider the wearing of steel-toe shoes by electrical tradesmen to be hazardous, so long as the conductive portion of the shoe is not in contact with the employee's foot and is not exposed on the outside of the shoe.

Also, they're both EH rated.
[dj5iagw] (score 3, diepte 0) Check out rebooks rapid response boots.  They are fairly cheap 125$ the only down fall for me is that I only get about 6 months or so out of them.
[dj5nj6g] (score 3, diepte 0) Just moved to MyrtleBeach about 8 months ago. I had RW, made the switch to Ariat slip ons. If you're used to paying Red Wing money These Boots are definitely worth it. Dicky all-weather socks make them that much better.
[dj5px8u] (score 3, diepte 1 OP) Specific pair in mind orrrrr..
[dj5s9du] (score 3, diepte 0) I got some Danner Vicious in 8" and they have been really nice.
[dj67uig] (score 3, diepte 0) Fuck, I went to my red wing dealer and they had some 8" black boots with breathe mesh on the sides and composite toe and electrical hazard rated.

I don't remember which ones but they were so breezy and light and comfy perfect for summer and only like 150

But then I had to have truck repairs
[dj5ets6] (score 2, diepte 0) I've been using [these rocky's for about a year](https://www.amazon.com/Rocky-Composite-Tactical-Military-Boot-RKYC027/dp/B00SQEA0NY) and wore the normal S2Vs for about six years prior.

[Dickies](https://www.walmart.com/ip/Genuine-Dickies-JobRated-Brawn-Waterproof-Work-Boot/28858380) also made a EH rated boot that's quite a bit cheaper, but also heavier and no where near as good in the summer.
[dj5pqa3] (score 2, diepte 1) I've loved the couple pairs I've had. Solid shoes
[dj6d7bb] (score 2, diepte 2) Keen makes a black and yellow pair that's made in America, electrical rated toe and heal guards. They lasted me a year and didn't start to even stink for 8-9 months. I couldn't last a week in Redwings without them smelling like death and almost having trench foot.
[dj5wmni] (score 2, diepte 0) Do they have to be boots? [I just got these](http://www.weinbrennerusa.com/dspNavCategory.cfm?rootID=4&prodid=685), though I haven't started wearing them. But I've heard good things

Otherwise, [I've been wearing these](http://www.weinbrennerusa.com/dspNavCategory.cfm?rootID=168&catID=169&prodid=147) for over a year with no foot sweat issues, even in winter with heavy socks (when I am more prone to it than summer heat and lighter socks)
[dj63fki] (score 2, diepte 0) Talc-powder boys. I prefer the Dr. Schol's odour eater. Keeps the swamp feet away.
[dj6baen] (score 2, diepte 0) I know you said you tried a bunch of socks but I want to suggest [these](https://www.amazon.com/gp/product/B002ACB3PW/ref=oh_aui_search_detailpage?ie=UTF8&psc=1). The key is finding socks that don't contain cotton because cotton absorbs and holds moisture and is what gets stinky. These mostly wool socks are very plushy and comfortable and they wick moisture like high performance sports gear so they keep your feet almost totally dry. I can even wear the same pair of socks two or three days in a row with no smell.
[dj5g1ij] (score 1, diepte 1) Isn't wearing steel toe boots as an electrician a big no no?
[dj5wsxg] (score 1, diepte 3) They really should revisit this, as my boot toes get drug around non-skid a lot, and exposing the steel isn't uncommon, which makes an otherwise serviceable pair of boots useless.

Just make it mandatory for electricians by  a certain date in the future, so folks aren't scrambling to get replacements
[dj5y1p1] (score 1, diepte 4) I've done many hours of crawling and haven't been able to tear a hole in mine. Rocky's use composite material for steel toe anyway, but I'm not sure what having a tear in the boot would do to the EH rating. I fixed the link to amazon where it actually lists it as composite.

Also, if you're doing something where it's possible your feet are going to come into contact with energized parts you should probably invest in some dielectric overshoes.
[Here's](https://www.osha.gov/pls/oshaweb/owadisp.show_document?p_table=INTERPRETATIONS&p_id=21066) a link to the OSHA email talking about steel toes.
[dj650o5] (score 1, diepte 2) Well, pants.
[dj6jfvg] (score 1, diepte 3) Just sayin... my cousin is a farmer and swears by ariats. I told him I prefer my boots to be made by some dude in MO or MN with health insurance and a 401k. 

I've never seen a pair of ariats that didn't come from China. Which is fine--China makes good stuff too, but why charge that much?
[dj6i1bg] (score 1, diepte 1) i throw mine on the boiler at home. Dryes them by morning
[dj621l3] (score 1, diepte 0) Terras were great for me wrt not over heating my feet. Their quality has gone down but I'd still pick them up if I needed a new pair.
[dj6lz1g] (score 1, diepte 1 OP) Tried talc powder, corn starch, some spray powder and even chassis man powder (great for the balls) powder didn't work. I used so much gold bond once that it became pastey between my toes
[dj6mb38] (score 1, diepte 2) Have you put antiperspirant on your feet? I've never done it but it's worth a shot. Maybe get a spray can douse your feet let it dry then gold bond those babies
[dj6mhju] (score 1, diepte 2) Well geez no wonder your boots stink. They're probably rotting on the inside now
[dj6n74u] (score 1, diepte 3 OP) Truthfully the boot stink isnt the problem, I've got my remedies for that. The problem is my unaturally Stanley ass feet
[dj6lvip] (score 1, diepte 1 OP) Will it prevent my feet from blistering from sweat or from getting dry as sandpaper
[dj67d56] (score 1, diepte 0) Check out r/goodyearwelt they might have a bit more familiarity with the shoes you are looking for even though they have a lot of fashion based users.
[dj6lt0o] (score 1, diepte 1 OP) Tried em. Actually those worked decent. The problem is they're so fucking uncomfortable...they're so loose and rough.. same with the wool socks I own, and the toe seam is so big it gives me blisters
[dj892gh] (score 1, diepte 0) Haven't found great boots yet,  but this stuff is helping!  You roll it on before bed and it works for a couple days. https://www.walgreens.com/store/c/certain-dri-perscription-strength-roll-on-antiperspirant/ID=prod2303234-product
[dj5yf1e] (score 0, diepte 1) Red wing makes a slip on called "Pecos". Most comfortable boots I own. And you don't have to walk around looking like a cowboy.
[dj66a05] (score 0, diepte 0) [Here you go, your welcome](http://www.thecolloidalcompany.com/blog/colloidal-silver-socks).  

This will kill the bacteria that cause the smell, its cheap and it fucking works.
[dj5zd7b] (score -1, diepte 0) Red wings!

