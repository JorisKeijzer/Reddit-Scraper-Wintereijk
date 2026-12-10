# Label-batch batch_0259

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
Schrijf het resultaat naar `batch_0259.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: k85zpz, 1h1chv2, 1uhj9xm, 10hkyxv, q904jq).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD k85zpz ===
SUBREDDIT: r/Target
DATUM: 2020-12-07  SCORE: 93  REACTIES: 44
TITEL: Do your feet hurt all the time? Here's some advice to people dealing with feet pain (especially for people in fulfillment)
POST (source_id=post):
1. Wear Nike New Balance shoes. You can get a pair online for under 60. Nike New Balance is way better for your feet than Vans or other shoes. Vans or cheap $20 shoes will kill your feet. 
2. Wear compression socks. You can get a pair online for around $10 and they reduce swelling and foot/leg pain. Try to get compression socks that go up to the knee. The compression will reduce swelling and pain in your leg. 
3. Use Dr. Scholl's gel insoles and replace them every few months. These are less than $15.
4. If your shift is 7+ hours, take one Aleve before the start of every shift. It will take the edge off the pain. 
5. If you work fulfillment, spend less time doing OPUs and more time packing. The more you walk, the more strain your put on your feet.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gewaj8y] (score 23, diepte 0) To piggy back on the good shoes. If at all possible have two different brands or styles of shoes to rotate daily. I consistently put in over 110K steps a week and have very little pain for a person of my age. 

Compression socks are great and wearing different good shoes with gel insoles daily really does make a huge difference.
[gew7zg2] (score 19, diepte 0) Epsom bath soak if u have a tub soo good
[gewl9bd] (score 15, diepte 1) what the heck is wrong with taking an aleve before your shift
[gewll0b] (score 15, diepte 3) what the heck is wrong with u those are V different things
[gex0lcb] (score 10, diepte 1) I feel your pain. Hopefully, in January they let us walk around again and do other stuff than just "Sir, Can you wear a mask? No? Go fuck myself? Ok then." :(
[gewkwyx] (score 9, diepte 0) Adidas Cloudfoam are my go-tos. Love them! I do like pp and have a few that I rotate through. Sneakers have an "expiration" after certain mileage/step count. The worse condition they are, the worse your pain will be.
[gewnm7c] (score 7, diepte 1) Just because your feet rarely hurt means nothing.  I developed planters fasciitis a couple of years ago and it got way worse when I started working at target. After 9 months of working there and doing the same amount of walking/standing there was absolutely no improvement. And I wore tennis shoes every working day with inserts. It’s not just about getting used to doing something. And it’s definitely not one solution for all.
[gewqryi] (score 7, diepte 5) lmaoooo I can't with you...yeah, go work your miserable painful stressful retail job, without any coffee, or any aleve, and definitely don't relax with a glass of wine when you get home, that'd be pathetic.
[gewln04] (score 7, diepte 0) Am I doing something wrong with compression socks? They dig into my shins and cause painful red marks.
[gewnp46] (score 7, diepte 0) Try being tss and standing in one place for 7 hours at the door only leaving for lunch/ breaks
[gewq4g4] (score 6, diepte 3) Well coffee is also technically a drug so are you going to start hating on people for drinking a cup of it before their shifts too?
[gewqow5] (score 6, diepte 5) Well, good for you, it must be nice to be so morally superior to everybody and also have enough time in your day to get an appropriate amount of sleep, something most of us haven't been able to do since middle school, lol.
[gexo5us] (score 6, diepte 7) I never wanted to work in retail and I've worked my butt off my whole life to avoid jobs like this...it is most certainly *not* my "career"...but I was laid off from my fantastic opportunity of a job back in March due to the pandemic and I have bills to pay so here we are...any job is better than no job...still actively job searching of course, never settling, and not intending to stay here any longer than absolutely necessary.
[gey4z7w] (score 6, diepte 0) I don't get how some of you kids wear Chuck Taylors or slip on shoes. I get not wanting to buy new shoes for work and wanting to look fashionable but holy shit how is it worth having foot, leg and back pain?
[gewwxqo] (score 5, diepte 5) i mean... ight
[gewaz5z] (score 5, diepte 0) Theragun in your calves and feet helps tremendously
[gewps2z] (score 4, diepte 1) lmaoooo are you seriously trying to judge people for taking ONE aleve aka "drugs" to help combat pain and get through their shift slightly more comfortably?

I suffer from frequent debilitating migraines as well as back pain due to a back injury five years ago and my feet ALWAYS hurt at work, and no, I'm not out of shape, I've just always worked desk jobs and only ever walked/ran recreationally like with my dog or hiking or whatever...I practically live off of Tylenol at this point. LOL
[gewrt7x] (score 4, diepte 0) I've started taking Aleve (or, more accurately, the generic up&up naproxen sodium) on days I know I'll have to throw the truck. Definitely a big help for my lower back pain.

I've tried various brands and models of $60-ish running shoes, and I almost always seem to prematurely rip a hole in the mesh bit above the toes. Usually in a stupid way, like accidentally kicking a sharp part of the vehicle I'm pushing. I tried indoor soccer shoes for a while since they don't have thin material across the top, but they're generally too narrow for me.
[gewq9co] (score 3, diepte 3) There's a huuuuge difference between drinking a cup of coffee to wake yourself up, popping a Tylenol or two to get rid of a headache/foot pain so you can make it through your shift relatively pain free, and going to work, and shooting up heroin in a dark alley just for funzies...if you want to view those two things on the same level, good for freaking you I guess...what's your take on alcohol? LOL
[gewntan] (score 3, diepte 0) Freeze bottles of water and roll them around under your feet when you get home from work... It massages your feet and the cold will help with the swelling... Make sure you keep your socks on
[gex513v] (score 3, diepte 1) Dude same. I would blow through like a pair a month, got sick of all the waste. What I did is I saved up for a pair of Red Wing Iron Rangers. Sized up a half size so I could put some orthotic insoles in the boots, Red Wing has some custom insoles that are expensive but worth it IMO. If you go into the store, they have a machine that will measure your feet and fit you to the right one, like tell you what kind of arch support you need, get you the right size so that way the arch support is actually under your arch, etc. The boots look nice but also last long and I like that they’re resoleable so if the tread wears out instead of throwing out the whole boot, I can take them back to Red Wing and they can just replace the soles.
[geyjyj3] (score 3, diepte 0) Does anyone have a link to the shoes and know if they come in smaller men’s sizes? I’ve been looking for good shoes but most of them don’t come in my size since I have small feet :( Also, I’ve been avoiding packing since the pain gets a lot worse for me personally if I’m not constantly moving...
[gewtgri] (score 2, diepte 1) Did this for my first week. Helped tremendously.
[gewnlop] (score 2, diepte 1) I agree -- good shoes are a must. I wear those awful-looking New Balance shoes that cost $125, but my feet don't hurt, and that's more important to me than being stylish at work. Rotate & replace your shoes often, and good orthotics are worth the investment, too.
[gewgd1i] (score 2, diepte 0) You are a godsend. Thank you so much
[gex9jvu] (score 2, diepte 0) I buy $10 Walmart shoes with memory foam insoles in a wide size and one larger than I need. Haven’t had issues since I started.
[gexbgr9] (score 2, diepte 0) Just bought me some Dr showed insoles and compression socks. Thank you for the Aleve advice!!
[gezab23] (score 2, diepte 0) half my guest services team called out yesterday and the majority of them were off at 2/3:30 while I worked till 7:30 and we had only one person manning the desk while I did drive up by myself. the few people who did show up to their shift kept getting pulled to do help the front lanes so I basically did drive up all day by myself and then when I left I felt so bad because my partner had like 13+ drive ups on the way/outside waiting and I had only gotten to pull about three of them before I had to clock out. the store was insane people were going crazy for the 10% off and for some reason it seemed like everyone was missing their target circle so it was busy and yeah MY FEET AND BACK AND EVEN MY ARMS ARE KILLING ME I am never wearing vans to work again.
[gezoeqa] (score 1, diepte 2) You can request an anti-fatigue mat like the ones they have behind the registers.
[gezuy6i] (score 1, diepte 3) Can't. My APBP does not want us standing in front of the door. We have to be moving around in front of the doors.
[gezgums] (score 1, diepte 1) Try hiking shoes they tend to be more sturdy albeit a bit more pricey. I got some Adidas ones and they have lasted me almost 2 years so far, they are still in good shape but I bought new ones because the old one have stains and are scratched from bumping into things, no holes or rips.
[iiqwnfc] (score 1, diepte 1) Long term Aleve causes serious kidney problems.  Ask any kidney specialist.  Its a leading cause.  I other know this from seniors I know. You usually don't have issues until you are in your  60's and 70"s....and then its too late. Same with advil etc
[gf5n1l0] (score 1, diepte 1) i get not wanting to buy ibuprofen for lunch, but you’ve got to do what you’ve got to do
[geyjbds] (score 1, diepte 0) Idk, I wear my vans to work and I often hit 19k+ steps... maybe doesn’t hurt because i have no feeling left
[gf02a31] (score 1, diepte 1 OP) Wow that sounds terrible
[gezrmgv] (score 1, diepte 0) I have a $20 walmart brand shoes, but got a $65 soles and I've never gotten foot pains again lol
[gf152rc] (score 1, diepte 0) I found  2 brands of shoes, not main stream. One is called Clove and was designed with healthcare workers in mind. They're also supposed to be waterproof. They retail for $129
 The other one is called  Kuru and is designed for retail workers. The insole cushion design seems interesting. These retail for $130+ depending on shoe style. 
I haven't tried either but I'm planning on investing in a good pair and these are at the top of my list .
[gewpv2x] (score 0, diepte 2) aleve is a drug?  Not sure how you could possibly argue otherwise.
[gewqb3w] (score 0, diepte 4) I think it's sad, sure.
[gewugm9] (score -2, diepte 6) Sorry you find your job painful and stressful.  If you'd like to be healthy, perhaps I could suggest finding a new career?
[gewqlre] (score -3, diepte 4) People that use alcohol (myself included here) are pathetic as well.
[gewnp99] (score -5, diepte 2) ok cool, you have an unusual foot disease.  Obviously you need to take special care of yourself.

most people don't have plantar fasciitis.  I'm wondering if you do since you don't even know how to spell it, lmao.
[gewluly] (score -15, diepte 4) True, but I don't take medicine unless it's super necessary.  Why would I take Aleve to eliminate very minor pains I can deal with normally?  If I just deal with it the pain is...er...alleviated on its own.  Or I could take a pill and become tolerant to it and then when I "really" need it it won't work.
[gewlf2m] (score -24, diepte 2) what the heck is wrong with taking heroin before your shift?
[gew8xdw] (score -26, diepte 0) No, my feet rarely hurt and I am morbidly obese.  The only thing that will make your feet not hurt is to just get used to walking and buy decent shoes.  I cannot get behind taking drugs before your shift, just figure out a natural solution.  

For reference, I'm 36 BMI, worked retail for 11 years now, and average over 15k steps per day (including days off, about 20k per day if actively at work - max steps is about 40k)

The best thing you can do is to find decent shoes that help your feet.  The rest is all small benefits.

=== THREAD 1h1chv2 ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-11-27  SCORE: 13  REACTIES: 44
TITEL: (pick) feet hurt badly by end of shift, any advice?
POST (source_id=post):
These 60 hr pick weeks are going to be near impossible for me to get through if I cant solve my pain problem. I've tried the amazon issued insoles along with many different shoes but nothing seems to truly solve the problem. Maybe I'm just a pussy??

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lzafjf3] (score 7, diepte 0) Is it that your feet are really achy, or are you getting blisters?

My first two weeks were awful with both.  I found stretching my legs was a big help, along with wearing recovery slides when I got home.  I’d keep a pair of old sneakers in my car, and kick off my shoes to wear those on the way home.  

KT or blister tape over blistered or store spots helps a ton.  I think good socks are important too.  Soccer socks work really well for me.  They’re a little padded and a little compression.  

Otherwise, every 4-6 hours, I pop ibuprofen or acetaminophen.
[lzaknvh] (score 7, diepte 2) Try compression socks and ibuprofen.
[lzagvsa] (score 6, diepte 1 OP) ive tried multiple iterations of both and neither seem to help
[lzaurpn] (score 6, diepte 0) I went to Red Wing shoes and spent a couple hundred dollars on their BOA Ecolite line of shoes. Ultra lightweight, aluminum toed safety shoes with these nifty laces that you like… Slide your feet into and pop a tab closed and twist to tighten them - pulling the tab releases the lace system immediately allowing you to slide them off with ease. I was a little leery of that whole system at first, but they really grew on me.

I also went there because they provided a custom fitted arch support insole as well, to offset the tendency to pronate, or roll to inward during the impact of my steps.

Altogether it cost about $300, but the difference was literally night and day overnight. If you spend that much time on your feet, do yourself a favor sooner than later - invest in quality footwear.

For context: I had been working as a new warehouse associate for about two to three weeks at the beginning of peak season 60’s and wearing Caterpillar branded safety boots from the local retail mega mart.

These are what they look like:

https://preview.redd.it/8qv6zc5jai3e1.jpeg?width=1290&format=pjpg&auto=webp&s=890992812bfd980ae5bad346e55cdd34e42163ae
[lzanynt] (score 5, diepte 0) It’s your shoes 100%. I’ve been here 4yrs and my feet will hurt still. I have to be careful what I do. I have 6 pairs of shoes that I rotate. I never wear the same pair 2 days in a row, never. Soak them in Epsom salt once home, and elevate. Take some Motrin or Tylenol (whichever one works better), I prefer Tylenol for feet pain. 
On breaks, sit where you can put your feet up in a chair across from you. I do this every time, it helps.
[lzaqf2z] (score 4, diepte 4) Yeah, those are shitty.  Expect to spend like…$15-$25 for one pair.
[lzagt4r] (score 4, diepte 1 OP) im 5'11 160
[lzakxno] (score 3, diepte 3 OP) okay👌these dr scholls compression socks i got at walmart dont seem to make much a difference, should i get tighter ones?
[lzdak56] (score 3, diepte 4) pro tip: invest in your physical health.
[lzafy75] (score 3, diepte 0) insoles and compression socks. The later helped me a ton.
[lzaibyk] (score 3, diepte 0) Wear 2 socks
[lzago08] (score 2, diepte 1 OP) I solved the blister issues by getting new shoes and insoles but my feet get sooooo achy throughout my shift, regardless of any insole/shoe ive tried
[lzajcy7] (score 2, diepte 0) Try the hardest insoles you can find if you only stuck to soft ones. Strangely enough, the rock hard ones are the best ones for me and the soft ones just hurt.
[lzapdbx] (score 2, diepte 0) Cowboy boots are a game changer. At first I thought they are too heavy and not good for walking. After you break them in they become super comfortable
[lzare0a] (score 2, diepte 0) Blisters=new shoes. Feet aches new insoles or stretching your feet. Google feet stretching. It helped  me. Also if your toes start to callus=new insoles
[lzb22tz] (score 2, diepte 0) Have your feet been sized by a shoe shop?  You might need a different size.  It's also a good idea to get a half size larger since your feet will swell a bit.
[lzb5tj0] (score 2, diepte 0) While working as a server before every shift I put tiger balm on the soles of my feet.
[lzbj454] (score 2, diepte 0) I wear padded runners socks. I’ve tried compression socks and they didn’t cut it. I also change them on my lunch break.
[lzbzsoa] (score 2, diepte 0) Wear 2 socks.
[lzebry9] (score 2, diepte 0) Drshoals makes a "sore soles" insole w little bumps on it. Its very therapeutic and doesn't get old after 10 hours.  Also, there's a power step work insole that I like.  I picked 4 years 5'10" 155lb.  The blue gel insoles are nice at first but "orthotic" type are the best. Don't do anything that says "high arches" or "extra arch support." That shit gets old. Btw those protolus insoles are trash. I got a foot injury after wearing 2 weeks and I blame the protolus crap. Lastly, change your insoles every 3-6 months.

Btw keen has some nice lightweight work shoes wore 3 years, the esd's wo laces. Currently I'm wearing mid top Reebok's E width bc they run narrow.
[lzaexj9] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[lzaiq3e] (score 1, diepte 2) Insoles feel great for me the first week, after that I need to replace them. But for me the compression docks are great. I also put a little baby powder in my socks to keep my feet dry.
[lzaj3ns] (score 1, diepte 3 OP) ive been using carpe for my feet and groin and its really helped with chafing and blisters but my feet still get sooooo achy. everyone loves those protalus insoles but i find theyre way too hard for me
[lzakjyr] (score 1, diepte 5 OP) im in pick so im constantly walking lol
[lzai401] (score 1, diepte 0) I would stretch every hour when I worked in pick. 1. They can’t tell you that you can’t and 2. It gives you a sec off your feet (I stretched on the floor) do a few good stretches for your legs and arms and then get back up. It helped me get through
[lzane37] (score 1, diepte 0) I use either airplus (I think?) or Dr. Scholls work insoles. The Amazon ones are trash.
[lzao6ka] (score 1, diepte 0) Get over the calf compression socks and order your free insoles from Zappos . The insoles are like a $65 value. They are the free ones u get for being an Amazon employee
[lzavxmf] (score 1, diepte 1 OP) i got those insoles but they really dont seem to help, in fact cheaper ones ive gotten helped more
[lzb8tvu] (score 1, diepte 2) Are you talking about the Protalus insoles? Yes, those are trash but you can also get any insole they sell on Zappos by using your shoe credits.
[m22zhqx] (score 1, diepte 2) I like mine. But they gave me heel blisters
[lzaolmi] (score 1, diepte 0) Me personally I am a size 8 wide width I had to go up a size 9 be careful of TOT. I would be going to that restroom and taking some breaks. And those exercises they have us doing I would be doing them at my station maybe it might help. Good luck. Updated.
[lzaplll] (score 1, diepte 0) I was taping my heels, instep and any sore spots with mole skin which helps, just switched to kt tape at the recommendation of a coworker and I think I like it better.
[lzbdzth] (score 1, diepte 0) Alot of people say compression socks, i personally go with diabetic socks, the fluffier the better. Oh and I pregame 2 aleve before each shift
[lzddy63] (score 1, diepte 1) What brand would you recommend?
[lzg6dub] (score 1, diepte 2) I used my Zappos credit (the one for the shoes) and got some Feetures ones free which are quite nice. I do also have a pair of Bombas and Smartwool ones that are good but I don’t think they’re on the Zappos amazon employee store anymore, and quite pricey for socks sadly. None of them shift or roll during my shift either, I’ve had that with other brands before which causes blisters.
[lzc93h2] (score 1, diepte 0) I switched to cushioned socks. They made a big difference.
[lzcov5n] (score 1, diepte 0) If you’re new just give it time it’ll get better(you won’t feel it as much) if you’ve been doing this for 3+ months and still hurting you might wanna seek professional help
[lzcpumc] (score 1, diepte 0) I’m pick & have PF in both feet. SN SOX help they are like compression anklets, wear under thick comfy socks. Tried a bunch of shoes but a cheap pair from Amazon are the most comfy for me, DYKHMILY. I switch shoes & socks on last break. I’ve tried tons of inserts but 4D Cloud surprisingly worked the best. Epsom soaks help. Also cut back salt. Notice a huge difference
[lzcsjeq] (score 1, diepte 0) Compression and cushioned socks combined help tons for me. I've got big calves so I had no issue getting tight enough ones but I've got pairs that go up to the knee, then put a pair of cushioned socks over them.

I HATE the crappy insoles we get for free on Zappos, I think I found the insoles I like at Cabellas or some sporting goods store.

I will also take Tylenol during my first break and again on my last break. I personally don't do Ibuprofen/NSAIDS because they can be harsh on the stomach and cause ulcers if taken regularly.

Don't be afraid to do your stretches at work either! I've seen lots of people avoid them because they feel silly but they absolutely help. Idk if every facility gives out the little PT balls but those are amazing to roll out your feet at the end of the day.

I've also made a routine where the work shoes come off as soon as I'm in the car and my cross go on. Then I immediately roll out my feet and back (got a back roller) and soak my feet in epsom salts.
[lzcwcqv] (score 1, diepte 0) Soaking your feet in warm water and Epsom salt helps, too.
[lzddrcl] (score 1, diepte 0) I’ve worked here for 3 years and my feet still hurt really bad. No blisters just aching pain. I’ve tried many insoles, thicker socks, variety of shoes.
[lzdlc09] (score 1, diepte 0) Buy adidas slides with the tiny pegs on the sole. Trust me. Or search “acupuncture sandals” best thing ever
[lzdq3oj] (score 1, diepte 0) I had the same problem you had in pick and tried a hundred different things to fix it and nothing helped. I had to get an accommodation to get out of pick. I did stow just fine, and I’ve been in pack for the past 6 months. Something about the movements in pick or maybe the overuse of the ladder just killed my feet. That’s the only path I’ve ever had pain in my feet.
[lzksvwb] (score 1, diepte 1 OP) i cant seem to find the dr scholls insole youre talking about
[mgqh15h] (score 1, diepte 0) Try superfeet, Sole with zappos budget. BUT If OTC ones not helpful to reduce foot pain for your feet, then use custom insoles. I have been using custom insoles for long walking hours in warehouse. But instead of buying those expensive ones, thx to tech nowdays, there are MUCH MORE affordable custom insoles solution online: sooley, sprinsole, etc, around only $70ish. Their quality is as good as those from my podiatrist and I can feel the support but very smooth (it might not fully remove the pain, but definitely make it much better). Moreover, they allow you to scan your feet with your phone without leaving home. So if OTC insoles cannot pamper your feet well, my suggestion is just ease in custom insoles from affordable ones instead of blindly investing $200 in those expensive ones.
[lzakd98] (score 0, diepte 4) when i am waiting for a new pod, i take a mini walk at my station to keep the blood flowing to my feet.
[lzage77] (score -9, diepte 0) Fat boy
[lzaico5] (score -10, diepte 2) I'm sorry babe

=== THREAD 1uhj9xm ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-06-28  SCORE: 188  REACTIES: 44
TITEL: Water spider insoles lol
POST (source_id=post):
I laughed so hard I cried for like five minutes 😭 happy prime

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ou8buxd] (score 55, diepte 0) That shit reek you know it
[ou8cb9c] (score 18, diepte 0) Imagine how the feet look
[ou8dujz] (score 15, diepte 0) That why you buy quality ones and not the ones they give you for free. Protect your feet
[ou8ciq4] (score 14, diepte 1 OP) Idk, I didn’t smell it
[ou8d7mn] (score 14, diepte 0) "Safety is our number one concern for our associates"
[ou8ijfi] (score 13, diepte 1) The safety shoes are the worst. The most annoying part is Amazon owns Zappos and how do they not make shoes made for walking on hard surfaces is beyond me. Why not make warehouse shoes for their workers being as we are forced to wear them...
[ou99kdt] (score 12, diepte 2) My natural instinct would be to sniff it. I know I'm weird 😔
[ou8u4jl] (score 11, diepte 2) Pretty sure we all do, it's included with our new shoes every year, on zappos you just have to add it to your cart, they're free
[ou8oivs] (score 9, diepte 0) If the insoles look like that, I wonder how the shoes look? It takes some effort to do that with some insoles. I've had insoles in basketball shoes for years that I've probably ran around the world and back in that don't look like that lol
[ou8cauo] (score 7, diepte 0) I think you need new ones 🤔
[ou8e8ya] (score 7, diepte 0) Those insoles have been through more scans than the packages you were picking.
[ou9iglk] (score 6, diepte 2) my toes are curled, so any safety shoes rubs them raw in less than an hour of walking.
[ou8tm09] (score 6, diepte 1) You guys get free soles?
[ou8v6xl] (score 6, diepte 0) Work as hard as your wage is worth. No more, no less.
[ou99seo] (score 5, diepte 1) actually I let my dogs out on breaks
[ou9847p] (score 5, diepte 2) Wait so you were holding someone else's nasty old insoles!?!? 🤢🤮
[ou9bvco] (score 5, diepte 2) Amazon actually fairly recently made their own amazon basics safety shoes. Idk how good they are but they anounced their launch at my old site when they gave us our shoe credit
[ouak655] (score 5, diepte 3) I've been wearing those shoes for almost a year and I love them. I've been waiting for them to actually go up for sale.
[oudjh46] (score 5, diepte 2) At the beginning of the year when we get the shoe credit, it sends us to a link for "collection recommended for warehouse workers". They need to do better with those picks
[ou8xr7q] (score 5, diepte 2) Yeah free insoles whenever you have shoe credit. Sometimes you have to add it separately after you order your shoes because it can mess up in the cart combined with the shoes. I just get them free with each new pair and then stock them up in my closet for when my shoes really need them. I have 3 new insoles I haven't even used yet since my shoes last a decent amount
[ou8flnq] (score 5, diepte 2) At 30K steps a day those insoles probably have their own rate and a write-up for not making scan compliance.
[ouce6b5] (score 4, diepte 3 OP) LOL ok 😭😭😭 this is so funny ty for being honest
[ou8u4sl] (score 4, diepte 2) Some have additional credit for insoles, others allow you to use remaining credit from your shoes on insoles.
[ou8y9lh] (score 4, diepte 0) So true. We go through insoles and shoes faster compared to most people. I buy two pairs of insoles at a time.
[ou9il0x] (score 4, diepte 0) Not for the faint of heart
[oubiz0w] (score 3, diepte 3) 🤨
[ou9tf6i] (score 3, diepte 3 OP) They’re my bfs 😭😭 not some random person
[ou8zz2r] (score 3, diepte 3) Yes, but Amazon owns Zappos and gives us credit only for shoes on Zappos. They have the capacity to offer us shoes specifically for their warehouse workers and don't. Amazon says "safety for our associates comes first" unless it's really expensive. Also, if Walmart was selling bad Dr Pepper you would notify them, get a refund and if it was enough of a issue they'd do a batch recall. Amazon allows you to turn in safety shoes for a new credit if they've never been wore but you aren't going to know how good a pair is till you've worn them and realized they hurt your feet.
[ou94jfn] (score 3, diepte 3) bro don't make excuses for billion dollar companies
[ou8eerx] (score 3, diepte 1 OP) The water spider was taking like 30K steps everyday
[ouc9cnb] (score 3, diepte 0) All that standing and yapping will do that.
[ou9i2gz] (score 2, diepte 2) [ Removed by Reddit ]
[ou8vayj] (score 2, diepte 2) Zappos is the seller of shoes from the many manufacturers that create them. Zappos doesn't make the shoes. 

It's like blaming Walmart for having a bad batch of Dr. Pepper on their shelves. Is Walmart supposed to crack open a can of every case they have on the shelves to test?
[ou99zs4] (score 2, diepte 4) Fr tho💀
[ou8skiz] (score 2, diepte 0) 05-09 mustang but I can’t tell if it’s the base interior. Leather seats but black steering wheel which means it doesn’t have mycolor gauges I think?
[ou9b7fm] (score 2, diepte 0) Just by the small part of hair In the top left corner I can tell it was that dirty ass foos insoles
[ou8adx0] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[ou8cfed] (score 1, diepte 1 OP) They ordered new ones
[oua6bff] (score 1, diepte 2) There are VERY FEW styles that both look good AND function well.. get the Ariat Chelsea boots w/ the carbon toe or the timberland-pro radius knit slip on (if a neutral color is available) if you wanna look *decent* and stay comfy. If you dont care, find the healthiest looking amazon elder and buy whatever they're wearing...

Amazon workers be like "y my foots hurtin bro?" Meanwhile they are wearing "SaFeTy ShOeS" made by Puma, or fucking Volcom. Stick with brands who's whole ass game is/has always been "workwear" or "ranchwear."

 This is coming from someone who will probably put in their will "please bury me in my favorite Vans/Adidas running shoes." A true "city boy" if you will..

 **WEAR THE REDNECK SHOES, THEY MAKE YOUR FEET GO BRRRRRRRRRRRR**
[ouceper] (score 1, diepte 1 OP) lol what? Since when does long hair correlate to being dirty?
[oua2b22] (score 1, diepte 0) wow
[ouc50ub] (score 1, diepte 0) https://preview.redd.it/ml42wlsmu1ah1.jpeg?width=3000&format=pjpg&auto=webp&s=4e7a0d0a8337f1c964535bcd3a9f54904e3c0336
[oufkp3p] (score 1, diepte 0) ![gif](giphy|RTxHDsC95WhAP5sGZD)
[ov14kay] (score 1, diepte 0) Idk how yall do it. Respect. That’s my nightmare position
[ou9blee] (score 0, diepte 2) My site gives us shoe credit every jan 1st, and then insoles every 6 months

=== THREAD 10hkyxv ===
SUBREDDIT: r/FASCAmazon
DATUM: 2023-01-21  SCORE: 28  REACTIES: 44
TITEL: Best way to rest your feet during break?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j595rjj] (score 43, diepte 0) Use your PTO or UPT and go home
[j59qmyu] (score 27, diepte 1) Bold to assume I have any
[j59ess4] (score 23, diepte 0) ![gif](giphy|w4rZ2SFiYTnaM)
[j5a112h] (score 23, diepte 0) Cut them off
[j59g6ec] (score 13, diepte 0) I usually take shoes off, leave compression socks on, and hit them with massage gun. Its effectiveness varies from day to day. It feels really good every time, but it only makes them feel better after break some of the time.
[j5cy9ff] (score 12, diepte 0) Sit. Good boy
[j5azv7a] (score 11, diepte 0) Find a new job
[j5cs5hw] (score 11, diepte 0) Going home
[j5bfduh] (score 10, diepte 0) Lots of narcotics will have you walking on clouds. Or just stre6ch and get better safety shoes and insoles. If your safety shoes/ boots cost less than 150, that might be why. 

It's like sleeping on a $20 sofa and wondering why your back hurts. Don't be skimpy when it comes to shoes or a mattress and ofc, your narcotics.
[j5djwfe] (score 10, diepte 0) Bring a tennis ball and roll your feet on it every break. For obvious reasons do this in your car lol
[j593wj6] (score 9, diepte 0) Feet on the chair 😭
[j5bivug] (score 9, diepte 0) 1. Have good insoles/shoes. Dont care about looks care about support. 2. Compression socks. 3. I would use biofreeze/IcyHot. 4.Elevate when you get home.
[j5axwgt] (score 8, diepte 0) It's best if you keep working, so your feet don't get sore. 
           Thank AmCare
[j5gd8x9] (score 8, diepte 0) VTO
[j5ciw6f] (score 6, diepte 0) I would take a can of soda and roll my bare foot over it. 
You'll get used to being on your feet like that in about a month.
[j5d6efa] (score 6, diepte 0) Shoes off lol sometimes I prop them up. I sit in my car.
[j5ej9d5] (score 6, diepte 0) With a fat joint.
[j5987vw] (score 5, diepte 0) Lay down.
[j5abk6y] (score 5, diepte 1) Why are you showing everyone my feet?
[j5b9l7o] (score 5, diepte 0) ![gif](giphy|mBuwV7IQWSIDWKUBMK)
[j5cqk56] (score 5, diepte 0) I sit crisscross-applesauce on a chair to let my feet rest,
You get used to the weird looks
[j5cvxrb] (score 5, diepte 0) I always tell new hires to wrap their feet in that's sticky medical gauze stuff for awhile. Like compression socks but you're in controll of how tight or loose you want it. It saved my feet when I first started.
[j59fku6] (score 4, diepte 0) During the summer and part of the fall/winter I would go outside and take both my socks and shoes off and take my break walking in the grass. 

This is called earth grounding and is used to get rid of the electrical charge we build up from being insulated all day. It is supposed to help the body heal from inflammation.
[j59v2ek] (score 4, diepte 1) I was with you until I read message gun. Holy moly didn't know that was a thing.  I just massage my own feet but wondered if there was something else that would save my fingers.
[j59que3] (score 4, diepte 0) Let me paint your toe nails so relaxing!
[j5ap9yv] (score 4, diepte 0) Handstands
[j5bjw18] (score 4, diepte 0) Honestly, the best thing is the legs up the wall yoga pose (full or modified with a chair) - even just 10 minutes makes a huge recovery difference. That’s assuming you can find a space of floor you’re willing to lay down on.
[j5atypc] (score 3, diepte 2) 2

![gif](giphy|UvBxwmRFCPGWhdj7LN|downsized)
[j5bprzk] (score 3, diepte 1) I invested in a leg massager,  hand massager and I have a blanket with a built in foot massager. Relaxing after 40+ hours.
[j5c5kun] (score 3, diepte 0) When i am packing I use the totes flip 4 um to get a slight rest sit down and still pack. You can also do the stowing and picking. Just hit rate good and dont
[j5cdp5p] (score 3, diepte 0) How long have you been there? My feet never hurt anymore. Pain will go away.
[j5cjexa] (score 3, diepte 0) I sit down when my feet hurt
[j5du5ji] (score 3, diepte 0) I put on a fresh pair if socks every break. Dry, comfortable, clean socks. Helps energize me until the next break.
[j5hrpvr] (score 3, diepte 0) I head to the break room kick my feet up on the chair across from me, pull up my Google drive and watch a torrented episode of Kamen Rider Geats and occasionally super sentai
[j5chruy] (score 2, diepte 2) Bold to assume he don't identify as a psychic
[j5cy4r4] (score 2, diepte 1) B sitting whole shift , just rest 5 min every hour works great i copied it from another person
[j5gd49o] (score 2, diepte 0) A couple globs of sloppy sauce 🫠
[j5k7fg0] (score 2, diepte 0) Sleep on the table in the break room.
[j5914z8] (score 1, diepte 0) Welcome to FASCAmazon, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FASCAmazon) if you have any questions or concerns.*
[j7c9dt2] (score 1, diepte 1) God. I miss my Tramadol prescription. I’d be the fastest fucking stower (and happy while doing it if that were the case).

Bought via the dark web for a while but then during the early months I’d Covid, Interpol took down all the major onion sites so I lost my source and it’s now even harder to access the DW. Even if I could, I wouldn’t know what site to check out or even what seller to purchase from. The funny this is, if I were high on Tram right now, I could probably figure it out because unlike most narcotics, it honestly makes your brain work better.

Anyway. :(
[j7cde67] (score 1, diepte 2) I actually 100% agree with you on that. I was on them when I hurt my back and it made everything smoother. Wish I could help you
[j5i9jah] (score 1, diepte 1) Look for insoles designed for warehouse floors
[j5u0955] (score 1, diepte 0) I sit down in my car, but my feet really don't need to rest.

=== THREAD q904jq ===
SUBREDDIT: r/Teachers
DATUM: 2021-10-15  SCORE: 129  REACTIES: 44
TITEL: A kid took pictures of my feet today
POST (source_id=post):
Like the title says I caught a kid taking pictures of my feet today. 

For context, I teach 9th, so this kid is 14/15. I’ve had a previous weird foot related encounter with this student before about 3 weeks ago. He was hovering around my desk during study hall and noticed I had taken my shoes (slip on sandals) off to use my footrest under my desk. He was kneeling next to my desk and asking slightly weird questions about my feet, like if I was allowed to be barefoot, and if I liked being barefoot. I was looking at my computer while he asked me this, but in the corner of my vision is really looked like he had his hand in the pocket of his gym shorts… and it wasn’t staying still. It skeeved me out, so I said I needed to help another student and he had to go work on his missing work at his desk. 

Today was another Study hall period with Foot Kid. Same start, he suddenly appears next to my desk asking about his grade. He is way too in my personal bubble, but I’m used to 9th graders being odd. I turn to look at my computer monitor to bring up the grade book and when I turn back to say something this child has he phone out and is TAKING PICTURES OF MY FREAKING FEET. I had 35 other kids in that room, so I didn’t call him out right then and there, but y’all. I feel so icky. I told foot kid to go work on his test corrections and tried to work on some grades. But UGH. I do not want to be the beginning of some kids new fetish. 

At the prompting of a coworker and my husband I went and talked to foot kids AP (who is my favorite AP on campus). She was also super creeped out. She is now handling it for me, contacting parent and will be talking to kid next week about boundaries. 

I just needed to vent about the wtfness of it all. What kind of kid takes pictures of their teachers feet?!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hgsuspx] (score 108, diepte 0) An adolescent foot perv. That's going to be a story you will be telling forever. You could just pull him aside and whisper in his ear, "If you ever even look at my feet again, I will call your mom and have her go through your photo roll in front of me, the principal and law enforcement. Got it?"
[hgt1wr5] (score 76, diepte 0) Last year I wore some nice wedge sandals as part of a costume day for homecoming week. Well one of my students, after watching my feet attentively all class, states in front of the whole class that my feet look “so hot in those shoes” as he leans down to try and tough my feet as I walked by. I now wear sneakers to work and refuse to wear anything that shows my feet at all
[hgt1mkm] (score 64, diepte 1 OP) His AP (who is a no-nonsense kind of woman) is going to be sitting him down on Tuesday and giving him a come to Jesus talk. Also, his mom speaks no English. They’re also thinking about having him switch classes, but the other Adv. teacher is also a young female, so it wouldn’t necessarily help. 

But also yeah, once I get over the ick this is going to be my goto party story lol.
[hgt2h89] (score 49, diepte 1 OP) It’s just so gross! I don’t even have nice feet! My heels look like the badlands of South Dakota.
[hgt3900] (score 39, diepte 0) I would have called him out in front of the entire class. Idgaf. I’m not staying silent about sexual harassment, and that’s exactly what that is. For people with foot fetishes, their brains are wired to look @ feet as if they were breasts or another sexualized part of our bodies. They see it as a sexual object. I will call your ass out in a heartbeat, dude.
[hgt5am4] (score 32, diepte 1 OP) My coworker is also all about calling this kid out, but I didn’t stay silent for his sake, but mine. I really don’t want to be the foot pic teacher. Freshmen gossip like old ladies. And that class is already crazy, I’d never be able to get them back on track.
[hgt6zuv] (score 23, diepte 0) Okay, I'm not sure if I've told this story on Reddit before, but this seems like a good time for it, and it might just help you through your thing.

A few years ago when I still taught martial arts, I had a sixteen year old student steal a lock of my hair.

The story goes like this. It's after our adults Jiu-Jitsu class and I'm wrestling with one of our senior students so that I can get my own work out in. Now I have extremely long hair, like, down to my waist long, and when you wrestle with long hair it invariably gets pulled out. Well this time a considerable chunk gets pulled out. Whatever, I put it off to the side of the mat and didn't think anything of it until I go to throw it away and see that hair thief kid has it. I'm like, "Oh hey could you throw that away?" HTK: "No, I'm going to keep it." 
Me: "Wtf? No, like I either need you to throw that away, or like give it back to me."
HTK: "No way, this is like a trophy, I'm going to keep it." At this point I'm seriously contemplating breaking this fuckers arm in order to get my hair back.
Other student I was just wrestling now chimes in. "Hey you know that's kind of gross to play with someone's hair like that."
HTK: "No way its totally clean, I mean Wizrad has OCD so I'm sure their hair is clean." 
Other student: "Not really what I meant by gross, but I mean, if that's where you want to go with this, I was just wrestling with Wizrad, so that hair was totally in my balls a few minutes ago."
At this point I'm pretty sure that somehow enhanced the value for this little pervert. 

Anyway, a bit more back and forth happens before I decide that this isn't going anywhere, and I'm just going to drop it for now. After I get home though, I contact one of the other teachers at my martial arts school, and tell her about the incident, and ask her to back me up with the kid next time. Anyway, the next night rolls around and the other instructor and I are setting up for our children's Jiu-Jitsu class. Hair thief kid comes in with this weird clip board that has like a storage space inside it. He always carries this thing with him. Anyway he opens his clipboard and inside, folded over as one does, is my lock of hair. I muster up all of my reflexes to snatch that lock of hair out of the clipboard, only to have my fingers meet plastic. This little sociopath has somehow laminated my hair into his clipboard. In my rage and confusion I shout what the fu- luckily stopping myself from shouting the F word in front a room full of elementary age kids. Other instructor looks at HTK and says, "Is that a lock of Wizrads hair?"
HTK: "yeah"
Other instructor: "I'm gonna level with you, that's weird." Proceeds to have a come to Jesus talk with the kid, after which I watch the fucker throw away my hair, and I promptly take out the trash. 

There were plenty of other issues with this kid, like honestly he had issues that most of the other instructors and adult students brushed off as, "He's just an awkward Christian home school kid." Honestly the way he was around some of our younger students made me quite uncomfortable.
I won't be surprised when he ends up making headlines for the wrong reasons.
[hgtkksr] (score 19, diepte 2) >My heels look like the badlands of South Dakota.

I'm dying now. Are you happy? LOL
[hgtbulu] (score 13, diepte 2) You see, my problem is that I lack your restraint. I would have never thought of that. I just full send it
[hgtljoh] (score 13, diepte 0) I had 8th graders who were openly planning how to sell feet pics for big money. They wanted me to reassure them it wasn’t gross like porn, since it was just feet. 😳 There are times I just back away from a table of kids and remind them that my main professional goal is to keep my job...
[hgsvden] (score 12, diepte 0) Ewwwwwww I am so sorry this is happening. I teach 8th. I couldn’t fathom dealing with this.
[hgtsgrq] (score 11, diepte 1) Primary kids will still sometimes try to touch your shoes when sitting on the carpet or even occasionally pet a leg if you are wearing nylons...but it's coming from SUCH a different place.
[hgsvdug] (score 9, diepte 0) Like another comment had mentioned, ask him to show you his camera roll with your Admin with you. I’m so sorry, that must be extremely uncomfortable, ugh.
[hgtprvg] (score 9, diepte 3 OP) Oh believe me, I’ve tried so many things. When I have the time to take care of them I use some stuff that is so caustic I have to wear gloves to put it on my feet. Then I use what is essentially meat tenderizer, followed by extreme foot cream. I get cracks in these bad boys half an inch deep, and the callus on them is thick enough that my feet failed an EMG test just because the electrode couldn’t penetrate.
[hgt0p7e] (score 8, diepte 0) Yet another reason I prefer the little ones.

So sorry you're dealing with an adolescent with a foot fetish!
[hgt8280] (score 8, diepte 2) The really scary part of it was a few months later I found out from another student that HTK got a job as a camp counselor.
[hgtcksw] (score 7, diepte 3 OP) Lol, I think in the moment I was mostly in disbelief. Like am I really seeing this? Again?!
[hgt7srt] (score 7, diepte 1 OP) Ugh, I’m so sorry that happened. I’m happy the other instructor backed you up though.
[hgtp97k] (score 6, diepte 2) Eucerin foot cream to the rescue! My feet take a beating from sports and from being barefoot at home, but a dab of this stuff every night, keep them smooth. 
https://www.walgreens.com/store/c/eucerin-intensive-repair-foot-creme-fragrance-free/ID=prod6105301-product?ext=gooPersonal+Care+-+SSCPersonal+Care___online&gclsrc=aw.ds&&gclid=CjwKCAjwzaSLBhBJEiwAJSRoksNfWmNKlyoYDLld8Q58aOzlKbeOwX7FO2UCR_PQJnp0RMOYwyrm6hoCcFQQAvD_BwE
[hgtqd1z] (score 6, diepte 5 OP) Surprisingly not, mostly because it’s all dead skin anyway! Though the deep cracks can hurt if they get to the part that’s still alive.
[hgt4bn4] (score 5, diepte 0) I caught a kid a couple of weeks ago looking at a website of famous women’s feet on his phone. It was the weirdest tech violation ever. I’m so sorry this is a thing you are dealing with.
[hgtse2g] (score 5, diepte 1) Nope, awkward is like having trouble with small talk not stealing and laminating hair.  What a weird, uncomfortable situation.
[hgt85vv] (score 5, diepte 0) Tell him you want at least 2% of the profit from him selling them online….Or, find a way to press charges. That has to be some kind of sexual harassment.
[hgtpezq] (score 5, diepte 1 OP) Their own feet, or other peoples feet? My mom joked with me that maybe I somehow stumbled on the next weird tiktok trend; sell your teachers feet pics
[hgtx331] (score 5, diepte 0) sorry this makes me think the foot episode of King of the Hill - watch it and you will understand. I would have freaked out to. I think you did the right thing.
[hgv8fad] (score 3, diepte 2) In the first grade class I support, there a re two little girls that think they are cats. The other day they came up to me and, "pawed" my legs. It was weird, but like still kinda cute, I guess. Now if middle/highschool kids did that, I might just punt them out of reflex.
[hgtx9zp] (score 3, diepte 0) Kid has feet fetish
[hgtpx2h] (score 1, diepte 4) That sounds painful!
[i0pjc4z] (score 1, diepte 1) Is it really your business?
[i0spucu] (score 1, diepte 2) If it’s happening during class, then yeah. Phones aren’t allowed. Outside of school, I don’t care.
[hguqf4p] (score 1, diepte 0) That's freaky. Like super freaky. Not saying foot fetish people are freaky but you gotta respect boundaries.
[hguqpk9] (score 1, diepte 0) I am not one to kink shame but Jesus this kid is asking to get locked up. Glad you took proper action OP.
[hgutfmi] (score 1, diepte 0) An aspiring perv with a foot fetish… that’s who
[hk5n94f] (score 1, diepte 0) The ultimate Chad of Chad's
[hkav8zm] (score 1, diepte 0) Nothing inherently wrong with a foot fetish but goddamn is there something wrong with taking secret feet pics of your teacher. Highschool is by far the absolute weirdest time to teach. I sincerely hope this works out in your favor. Just...ugh it feels so uncomfortable and I'm just reading about it on reddit.
[hmixzhm] (score 1, diepte 0) Maybe you should not wear open shoes. To a male with a foot fetish, seeing bare feet is the equivalent to seeing a naked woman for a "normal" straight male. Maybe you should educate yourself on the foot fetish and understand that you are causing this 16 year old to act this way due to exposing your feet in front of him. Think of it like this, a "normal" 16 year old straight male is being taught by a teacher who isn't wearing a top... How do you think they're going to act!!! To be honest, I'm quite surprised that after the first experience, you still decided to expose that part of your body in the same room as him. 

Surely pulling him to one side and telling him "Look, I understand that you have a foot fetish so therefore I am not going to be exposing that part of my body to you anymore because it distracts you from your work. I have also noticed that you have been taking pictures of my feet so I'm going to need you to show me your phone and delete the images right now in front of me. If not, I'm going to have to call the Principle about this behaviour."

That would've been the best way to go about this entire situation.
[hgyq2an] (score 0, diepte 0) Eww. Bare feet have no place at work. I think it is unprofessional to wear any sort of open footwear of this sort, unless it is for medical reasons. Frankly, it’s gross. No one should have to look at someone else’s naked feet at a school.
[hzhl6li] (score 0, diepte 0) Ur an idiot who hasn’t heard of foot fetishes

