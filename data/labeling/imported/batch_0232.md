# Label-batch batch_0232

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
Schrijf het resultaat naar `batch_0232.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1ncwv7r, 1gq2q2w, 1y1z375, 195sw9g).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ncwv7r ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2025-09-09  SCORE: 36  REACTIES: 85
TITEL: How much leg and foot pain is normal post shift?
POST (source_id=post):
Ive been working in food for 8 years now and basically every day ive ever worked by the time i clock out i can barely stand. Where both my feet feel like im walking on shards of glass. When i describe the amount of debilitating pain im in post shift to my coworkers they act like im crazy. Sometimes i have to sit and take a small extra break or two because my legs feel like theyre on the verge of shattering under my own weight. 

So is this normal or not? Anyone else deal with this currently or in the past? Did you ever figure out the issue?

For context i DO have flat feet but ive talked to other people with flat feet who dont deal with my same issue.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ndcglbo] (score 88, diepte 0) Pain like that implies TERRIBLE circulation, get the compression leggings and see a vein specialist before you have to get the same surgery i just got

Also, invest in high quality(80+$ usually) insoles for general comfort 

#For every cook out there, dont fuck up your legs. You only get one pair
[ndcg43o] (score 19, diepte 0) Compression socks will prolly change your life, so will core exercises you can do at home. Id reccomend both, the core stuff adds up to like 90 mins a week and helps a lot if you stick with it.
[ndcgo07] (score 13, diepte 0) That's more pain than you should be having, imo. After a shift my feet/lower legs will indeed hurt, but nothing close to that. Maybe look in to getting different shoes? That's the most common reason for people getting painful feet; Bad shoes for your feet.
[ndcl2ki] (score 11, diepte 1) I got my leg foot and leg pain under control with barefoot style slip resistant pool shoes and yoga. Icing my feet at the end of the day also helps a ton!
[ndcmmp1] (score 11, diepte 0) Plantar fasciitis. Have had experience. It's your shoes, but you've gone too far now for it to be as simple as new shoes. You'll need good ones and it might be months or years before your feet are right again. From now on, get good shoes and insoles, stay on top of changing them out.
[ndcoqaa] (score 11, diepte 0) You need to wear better shoes. They're the most important tool you have. Your feet will love you. I've worn Red Wings for over 40 years.  No issues.
[ndd75f4] (score 9, diepte 1) As my wife once said to me, "You don't have a $20 pair of shoes job."  I pay $60-70 for the shoes, and $30 for the insoles, and my plantar fasciitis doesn't bother me anymore.
[nddfznj] (score 6, diepte 3) Not OP, but I would search Yin yoga exercises.
It’s very therapeutic and slow-paced, focusing on holding seated positions. Super accessible and not intimidating at all. 
The most important thing with yoga is tying your breath to the rest of your body. Exhaling to release tension and go deeper. YouTube is definitely your friend!
[ndcgtrm] (score 6, diepte 0) I have super flat feet n I understand the feeling of it feels like my knees might fall out from under me but never this extreme. I understand everything you're saying but to a way lesser extent. This doesn't sound normal. Maybe try different shoes/insoles or like the other comment suggested because you shouldn't be in this much pain after work
[nddaewc] (score 4, diepte 1) Compression socks for the win. Try to get some extra large ones, they go on easier and I can wear in comfort all day. I wear the Walmart work sneakers. They are superior to Clark's.
[nddmnvh] (score 4, diepte 2) I wish I had gotten this advice when my carpal tunnel started. I've had it 2 1/2 years or so now, though I'm finally working towards being in a place that allows me to get it fixed, and often wake up to a burning sensation in my hand that hurts so, so bad.
[ndcha89] (score 4, diepte 0) I did and I tore my plantar fascia. Get it checked before it gets worse
[ndchaaw] (score 4, diepte 0) short term: soak your feet periodically. do the tennis ball on your arches tricks. invest in good shoes, or two pairs of cheap ones and rotate every few days.

long term: exercise your legs. do cardio. increase your range of motion in your legs somehow. seriously. pay attention to posture and avoid locking your knees/tightening your calves. stretch your hammies. overall pay attention to repetative stress.
[ndctq9r] (score 4, diepte 1) It took me over a year to heal my feet from plantar fascititis. You have to be dedicated to actually get results. You can't just go a couple of weeks/months and then give yourself a break on your restrictions/physical training. I had to stop walking barefoot completely. Regular physcal therapy. And the hardest part was just resrtircting heavy activity. The thing I recommend the most is get a cheapo slow cooker and cook your feet on low with water and epsom salts. Luckily I had small feet that fit into one. It sounds weird but I swear it was the best thing that got me to mend.
[ndcne4r] (score 4, diepte 0) "Feels like my legs are shattering under my own weight.."

Hate to be that guy, 35 year old male in the industry for 18 years, but you've got to evaluate your own diet, my friend.

More leafy greens, more raw vegetables, less soda, whatever it may be for you, specifically.

Sounds like something has to go and good diet choices need to be introduced.

I wish you well.
[ndefs3v] (score 3, diepte 3) I have hypertonic pelvic floor. is like me. tense but weak
[nddgrv8] (score 3, diepte 1) That last statement goes for every part of your body. ANY kind of extreme pain in your body at the end of a work day is not normal and does not need to be part and parcel for the trade. Whether it’s your back, your neck, your knees, or your feet, anything beyond minor fatigue can be avoided with active steps. 

Treat your bodies with the respect they deserve and you can do what you love for a very long time.
[ndcrgba] (score 3, diepte 0) I upgraded shoes. 220 dollar Hoka SRs

I've had them for 9 months and have changed my life
[nddch0m] (score 3, diepte 0) Podiatrist, friend. Gotta treat the right thing and what you’re describing isn’t garden-variety foot pain.
[nddemse] (score 3, diepte 0) None
[nddexr5] (score 3, diepte 0) Could def be plantar fasciitis but I’d still talk to a primary care doc about it in case it’s peripheral neuropathy from another medical issue.
[ndcllm5] (score 2, diepte 1) core like trunk like abs back etc?
[nde3d36] (score 2, diepte 2) Most core work involves lower back and abs, yes. Planks are probably the most familiar, leg lifts and wall sits are extensions. Even just doing yoga for 15 minutes a day can do a lot for protecting your body from any physical work. Improves posture, lower back strength, and those tend to alleviate lower body issues that are from muscle weakness as opposed to medical stuff like poor circulation or injury.
[ndehbcx] (score 2, diepte 4) You can get PT for that to learn how to relax it
[ndeki5e] (score 2, diepte 5) I know thanks! the first person I tried was ok but the person they had assist with the exercises (not the pelvic floor exam itself) triggered my sa stuff because they didn't respect my consent/no when it came to the exercises. I didn't know I was going to be doing any that day so I wasn't prepared or wearing the right clothes and she steam rolled me after I said no until I just refused to do any more. that was the only place within 1 hour of me so I just gave up and lived with the pain until I moved. looking for a new one now. hopefully they understand consent!
[ndewz9z] (score 2, diepte 6) Ah man, that blows! I will send my best vibes into the universe that you find a good PT to address your needs
[ndfod6q] (score 2, diepte 3) ![gif](giphy|YmQAxZo3Rbv5jPVp1c)
[ndclj4x] (score 2, diepte 2) ooh which yoga?
[nddxu0g] (score 2, diepte 1) This goes double for your back - you only get one.

![gif](giphy|NCTAApICQBbNu)
[nde2z7t] (score 2, diepte 1) Lieutenant Dan would like to have a word.
[ndcxcwi] (score 2, diepte 2) That's wild. I'd never considered that
[ndenk4e] (score 2, diepte 2) I did, it's just torture.
[ndenz1t] (score 2, diepte 2) Ditto, I have supportive flip flops I wear around the house and pretty much all my other time is spent in decent work shoes. I've been hearing about kurus, do they make good kitchen shoes though? 

Yep, the shoes that did the damage were cheapies from Walmart. Wore for 6 months before I realized they were the problem. Another few years for my feet to get better. Never again!!!
[ndhnnft] (score 2, diepte 3) My work shoes right now are Kurus and they are heavenly. They're leather so somewhat waterproof/spill proof, and non slip. They do have laces, but the laces are stretchy which is great because they're effectively slip on.
[nddrjjb] (score 2, diepte 1) I really need to invest
[ndcstap] (score 2, diepte 1) Can you share the brand you use? I have just a scholls pair, but would be interested in spending good money for better ones. Thanks for any help
[ndcy9x0] (score 2, diepte 2) [This is the pair I most recently bought.](https://a.co/d/73beaQr)

The first ones I tried were the store brand at a drugstore in my old neighborhood, but I'm pretty sure it was the same manufacturer as these because their old design was identical.

I think the key is just this general structure if you don't want to or can't buy on Amazon.
[ndgeip4] (score 2, diepte 1 OP) This might have been a genuinely life changing revelation. Thank you.
[nddoziw] (score 2, diepte 0) Hoka Bondi's are a game changer.
[nde49c2] (score 1, diepte 2) And don't forget your pelvic floor
[ndlnstm] (score 1, diepte 7) I'm sorry you also had negative medical experiences! this one was oddly more traumatizing than the gyno that wanted to sterilize me
[ndg581d] (score 1, diepte 2) Barefoot squats, calf raises and Romanian deadlifts fixed my leg pain and most of my back pain. That and lots of stretching
[ndfcfdq] (score 1, diepte 1) I agree with you getting this checked out. Not to be creating fear but a fellow chef friend of mine almost died from aortic dissection.. first symptom was severe leg pain. He did in fact pass away last year in his early 40s.
[ndckwkx] (score 1, diepte 0) compression socks, weighted squats, and wide ass kitchen shoes so your feet can actually move freely in the shoe. i mean it’s worked miracles for me. also lose weight
[nddrs8v] (score 1, diepte 2) Ugh this is exactly what I’ve been doing mixed with massage gun. I burned thru crocs I need something with arch support
[ndeo5w6] (score 1, diepte 3) Im burning through crocs myself, but they work ok for me. I'd like to do better but stuff not cheap...
[ndeafhz] (score 1, diepte 1) I second plantar fascitis. I thought I would have to leave the industtry. HOKAS changed my life. They are expensive but worth it. Also Kurus. Never go barefoot, and dont wear shitty shoes even on days off. Even my house slippers have a good amount of support.
[ndcmnmd] (score 1, diepte 0) Plantar fasciitis. Have had experience. It's your shoes, but you've gone too far now for it to be as simple as new shoes. You'll need good ones and it might be months or years before your feet are right again. From now on, get good shoes and insoles, stay on top of changing them out.
[nddrjh7] (score 1, diepte 1 OP) Buddy im only responding to this one because my diet is actually incredibly good lmao. I enjoy eating my vegetables. My favorite vegetables are literally brussel sprouts, spinach, and asparagus. I eat broccoli and cauliflower regularly. I DO drink soda and maybe a couple energy drinks a week but not nearly as much as basically anyone else i know who drinks that stuff. I dont eat a lot of red meat really and tend to try and fit lots of seafood since i live close to the sea nowadays. 

My entire life actually ive eaten relatively above average compared to most americans. As a child i would eat spinach right out of the can like popeye! 

But i could use more excercise and ill likely be signing up for my local gym soon
[ndcpie1] (score 1, diepte 0) Absolutely not normal. Get some knee high compression socks (I like MD brand bamboo ones for breathability!) and change your shoes immediately. 

Personally I wear the Birkenstock Tokio SuperGrips; the name is a little misleading as they're actually not super grippy, but after breaking them in they are so incredibly comfortable! Other people I know have had excellent luck with Hoka Bondi SR's and swear by them, but I personally find them too squishy. To each their own, though.

As others said work on core exercises and flexibility. You should be able to plank for at least 30 seconds and touch your toes. 

This is a physically demanding job and you only get one body. Treat it right
[ndcpuxj] (score 1, diepte 0) I had that problem for a little while. It turned out that I’m an idiot, and I simply had my shoe laces way too tight. Once I fixed that, I no longer have any foot pain, and I work 10-11 hour shifts.
[ndcql0b] (score 1, diepte 0) I also have flat feet.  I learned long ago to change my shoes every 6 months.  When you are on your feet 10-14 hours a day, every day, you wear out your shoes FAST. Foot pain gone.
[ndcrnn4] (score 1, diepte 0) I have very flat feet due to having hypermobility spectrum disorder.

Buy insoles designed for plantar fasciitis. Look for a high arch enforced with rigid plastic and the gell ball on the heel. Spend $8 or $80, just look for that style.

I had severely painful tendinitis in my achilles tendons for months a few years ago, like it was unbearable. Bought those style of insoles on a whim and it was fixed literally overnight. I replace them about every 6 months.
[ndcylke] (score 1, diepte 3) Thank you!
[ndctkfb] (score 1, diepte 0) Voss water bottles. Those tall round circle glass bottles? Your best friend. Get one. Drink it. Then roll your feet off the bottom of it. Back and forth. Do reps with it back and forth between both feet like a 59 year old trying to win a body contest, but with feet.
[ndcu2vg] (score 1, diepte 0) Invest in good shoes.
[ndcucqg] (score 1, diepte 0) Yes. I did 23 years. I would go to family gatherings and people thought I was crippled. It took over 500 days for the pain to go away when I got my first office job.
[ndcvkoj] (score 1, diepte 0) Start stretching before and after bed. Take a short walk. I get way less stiff when I keep active, unlike this past month where we’ve been sick and I can tell my body is tightening again
[ndcvtq8] (score 1, diepte 0) The Hoka SR shoes helped tremendously
[ndcvv3w] (score 1, diepte 0) It’s called Plantar Faciitis, you need good insoles ASAP. After Croc‘s destroyed my feet doing kitchen work I went on a multi-year, very expensive journey to fix them. Long story short this is what fixed it, over time. Get decent running shoes, any brand, 1/2 to 1 size bigger, toss the BS wafer-thin insole out and put in these [www.amazon.com/dp/B07L75MSSX/ref=sns\_myd\_detail\_page](http://www.amazon.com/dp/B07L75MSSX/ref=sns_myd_detail_page) 

It’ll take a bit, but these **will work**. I am not paid to rep these, I’ve no vested interest other than my own formerly debilitating foot/leg/ass pain. They‘re $14, you’ll go through 3-4 a year, and it’s the best $$ you’ll ever spend. Good luck!!
[ndcw2xm] (score 1, diepte 0) Invest in insoles Everytime you buy new shoes, for that matter invest in good shoes. my shoes with insoles are like 300$. They are hard toe but not metal and they will resoul them for 20$. I also get a pedicure once every 6 months or so, my feet feel great for weeks after.
[ndcx5j8] (score 1, diepte 0) 1) you need to rest. I had terrible feet pain similar to what you were describing. It took me 2 months of working limited scheduling for it to eventually fade. 
2) invest in multiple pairs of work shoes and disinfect your shoes after every shift with the spray they sell, rotate which pairs you wear. 
3) invest in insoles. 
4) go to a doctor and get a once over on your circulation
[ndcz59z] (score 1, diepte 0) My back and my neck. My god damn knee
[ndczwhf] (score 1, diepte 0) I had similar pain a while back. Had good shoes, expensive insoles and still just muscled through the shift.  Finally went to a podiatrist and he scraped a ton of hard skin off the balls of my feet and my next shift was a whole new world of no pain. If you can definitely see a Doc.
[ndd1rr3] (score 1, diepte 0) It depends on how you would answer the following question: How old are you? How many hours a day/week are you currently working? Are you overweight or obese? What kind of footwear you wear during your shift? Have you ever talked about your flat feet and posture with a posturologist/podiatrist? Do you have a history of sport-related injuries?
[ndd1yzs] (score 1, diepte 0) That sucks! I would recommend trying to do a little strength training every day. I got plantar fasciitis in my early 30s. My knees and lower back went next. Then my shoulders. It can take a long time to heal. Better to do the work and build more muscle to protect your joints and ligaments. Also, be more efficient at how you carry your own weight through the day. My 2c. Hope you feel better soon
[ndd4u9r] (score 1, diepte 0) I think it's normal for them to hurt for anywhere from just a few minutes to the rest of your life
[ndd6qqc] (score 1, diepte 0) When I worked fryer, I was spinning hundreds of pirouettes per shift. My big toe developed a massive painful callous/bunion/bone spur. I got a foot massage and started howling crying and almost busted a nut when she squeezed it. 

I started being more conscious with my weight distribution. Spin the opposite direction (ambi-turner). Every movement with intention and balance. Less reaching wild flailing motions. It took months but I noticed a big difference throughout my whole body.
[ndd7acq] (score 1, diepte 0) Life is pain. Also, invest in a good quality pair of shoes.
[ndd7e26] (score 1, diepte 0) I used to have pain like that after a shift. Didn't find out til 40 years old that I have had Fibromyalgia my whole life. Explained a lot. See if you can get yourself checked out.
[ndgs9ff] (score 1, diepte 2) YW. I hope you find answers and effective treatment.  When I went to a rheumatologist for an evaluation I was given a sheet to fill out with a picture of a body to circle where my pain was. I circled a lot of places. The doc took a look at it and my other symptoms and said very simply "You have Fibromyalgia." I bawled like a baby for few. Best of luck, my friend.
[nddfkrk] (score 1, diepte 0) Ask a podiatrist (or podiatrist school) for feet x-rays.

I had to leave the industry after finding out I had tarsal coalition. 

Invest in some arch support insoles to help redistribute the pressure more evenly. 

Atlas Arch Support is a podiatrist suggested brand. Sadly it's only sold on Amazon.
[nddgy33] (score 1, diepte 0) No that’s definitely not normal.  It could be a lot of things but higher quality shoes is probably the quickest thing to try.
(15 reacties met lagere score weggelaten)

=== THREAD 1gq2q2w ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2024-11-13  SCORE: 23  REACTIES: 52
TITEL: Best Shoes for preventing foot pain for long work hours?
POST (source_id=post):
I’m not in the industry I’m looking for my dad he just worked 16 hours today and after putting pain relief cream on his back and feet I figured I should look into seeing if there’s any brand of chef shoes that the community recommends? He’s an Executive Chef so I’m not sure if that matters for the traction he needs or not. But I just want to see if there’s any shoes that can really help with those days your on your feet for really long hours.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lwv6fnb] (score 31, diepte 0) Have your dad lay on his back with his feet up on a stool where his calves are resting on the stool and his knees are bent 90 degrees.  Then have him rotate his feet 20 times clockwise, then 20 times counter clockwise.  Then up and down 20 times.  This will help reduce swelling and discomfort and make it easier to walk the next morning.  Do it after every shift
[lwv2ali] (score 18, diepte 0) Crocs Bistros. Lightweight and super springy. If they get splashed on, just hose ‘em off.
[lwv1k6f] (score 10, diepte 0) Redwing boots. They are a game changer.
[lwvigmu] (score 8, diepte 0) If you ask around here, you'll get a bunch of different answers as everyone has different preferences and people have different roles in the kitchen.

  
In my opinion, it depends heavily on what type of kitchen you work in and what your specific role is there.  For example, there's a big difference between someone who works a certain specific position on the line and stands mostly in the same spot most of their shift.  Compared to someone who maybe works in a smaller kitchen and fills in different roles and is constantly walking and moving around different areas in the kitchen and BoH.

  
Lots of people recommend clogs or bistro crocs, I've tried the latter and I found they are only good if you are standing mostly in the same spot throughout a shift.  If you aren't moving around a lot, they are decently comfy, but they are loose and having an open back with a strap is horrible for me and provides little to no ankle support if you are moving or walking around much.

  
After trying Bistro Crocs and giving them a good 2 or so months of testing, I absolutely hated them.  By the time I would get home at night, I literally could barely walk and would be limping around in serious pain, they destroyed the achilles area of my foot/leg.  I completely stopped wearing them.

  
I work in a smaller kitchen with a minimal staff, so I'm constantly moving fast around the kitchen and BoH, doing different jobs and tasks.  I personally find the best option for me is non-slip sneakers with some heavy duty insoles.  I like Sketchers, they aren't crazy expensive and I find them to be pretty comfortable and last for a good while before starting to show real wear and tear, they non-slip is very effective as well.

  
Aside from that, people also simply have different issues, types of feet, weight, body types, etc.  I think it really just varies too much from person to person and the only real way to find the right fit is to experiment by trying different types of shoes in the kitchen.

  
Crocs and clogs get a ton of love around here, and I hate them.  While I'm sure plenty of people hate kitchen sneakers, but I prefer them.  There's just way too many different things to factor in when making the right choice.
[lwwmjtl] (score 7, diepte 1) The insoles are way too soft and have no support.  They are easy on your feet but hard on your back.

  
Birkenstock clogs ftw, great arch support, mold to your foot, can still remove the insole and throw them in the dishwasher.
[lwwv68x] (score 6, diepte 1) And if you have high arches, GET THEIR INSOLES FOR HIGH ARCHES!! I left food service after 16 years to do factory work 10 hours per day. Had to get steel toe shoes and stopped at a Red Wing shop by my house. They have a foot and stance measuring thing you stand on and the guy helping me told me to try the insoles they came with versus the high arch ones. Absolute fucking game changer. I went from being barely able to walk after a long day due to foot pain to being able to go run errands or go to the gym after work in an arguably more physical job than I had before.
[lwvn4pz] (score 5, diepte 1) Seconded. Changed my life.
[lwvq8cp] (score 4, diepte 1) Dansko is a no. Sanitas, the company that used to make Dansko shoes before they moved to China, is a yes.
[lwwx86o] (score 4, diepte 1) Dont wear crocs if you are a big guy! No support and will destroy your feet!!
[lww2vhb] (score 4, diepte 0) Hoka Bondi. I've said it before on these threads and I'll say it again. Nothing has helped my feet more, and I won't buy anything else.
[lwuxbij] (score 3, diepte 0) I’m in the industry (16 years) 

I will be going back to dansko or Sanitas. I have been wearing Birki clogs (by Birkenstock) and while my feet don’t hurt, I have narrow feet and the birkis flop around on me and are loose. 

I’ve had several pairs of dansko and sanitas over the years and while they take a long time to break in, once they mold to your feet they’re great.

I will advise against any vans (hedley and Bennett kitchen collab or otherwise) - the flat sole/no support make my feet hurt so bad and also my shins
[lwvfr75] (score 3, diepte 1) Keens!
[lwuysu2] (score 2, diepte 0) Hippy clogs, danskos, birks, whatever they may be. A good pair is worth the money
[lwvljni] (score 2, diepte 0) CLOGS AND INVEST IN SOME ORTHOTICS……..PLEASE SPEND THE MONEY ON CUSTOMIZED!!!….PLEASE AND HE WILL THANK YOU….and ask his work for stress mats
[lwwmqva] (score 2, diepte 1) Yep I have 2 pairs of hoka. 1 for running/gym and 1 for work. Expensive but they hold up great.
[lwxfnpj] (score 2, diepte 2) The Bondi SR is non slip
[lwux399] (score 1, diepte 0) Brooks
[lwvqrua] (score 1, diepte 1) Dansko used to be a re-branded Sanita shoe imported to the US market.  They ended their relationship with Sanita and moved production to China about a decade ago, the shoes are narrower and quality isn’t the same.

I’m not gonna say Sanita doesn’t also manufacture in China, but I’ve owned pairs of Sanita made in Denmark and China and the quality is the same. I can’t say the same for Dansko.
[lwxaifm] (score 1, diepte 2) Yeah, Sanita has never done me wrong. Didn’t know they were being produced in China. All of mine have had the flag of Denmark sewn on as a tag inside one of the shoes
[lwwt32f] (score 1, diepte 1) Second the advice on the vans.
[lwxa5wl] (score 1, diepte 2) Man, they killed me. Also, the expensive H&B vans were torn to shreds in 4-6months too.
[lwxc9wh] (score 1, diepte 3) I got some when they first came out and they were decent with insoles. Quality declined quickly though.
[lwxbv7q] (score 1, diepte 1) Also, OP, I can advise AGAINST these danskos. They are like a squishy memory foam footpad and a rubber/plastic outer shell on the clog. One of my cooks has a pair and they have just been deteriorating and falling apart pretty quickly after six months 

https://dansko.com/products/kane-mens-black-eva-clog?variant=40366043529258&country=US&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_campaign=Performance_Max&gad_source=1&gbraid=0AAAAADRNXcWLd90pBVxX2cTR0qXcdSbrT&gclid=CjwKCAiAudG5BhAREiwAWMlSjHxud4vz3vhITjFcbz8CX4U5RwJHtMEgXUCNPfmsMEi1QJorPTqVzxoC19cQAvD_BwE
[lwuxlri] (score 1, diepte 0) https://dansko.com/products/professional-black-box?variant=40366123188266&country=US&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_campaign=Performance_Max&gad_source=1&gbraid=0AAAAADRNXcWLd90pBVxX2cTR0qXcdSbrT&gclid=Cj0KCQiAlsy5BhDeARIsABRc6ZtlofK1jER_nR6bcDOcUtc8CjZHFG9ihufiIY8O7ZNGs1GbpS9LnKsaAj_jEALw_wcB

These are the classics. When you first get them it’s best to bring your old shoes to work and wear your new dansko for a few hours and then switch if they’re too stiff or uncomfortable. Breaking them in can be rough but you’re golden once you’re broken in
[lwvobne] (score 1, diepte 1) Just saw this comment after posting my own. This is 100 percent accurate and the correct answer.
[lwuxoiz] (score 1, diepte 0) Biggest hugs. I don't have a shoe suggestion, I'm in Civil Construction but I do know there's some really great boots that those of us wear all day with limited issues - but again - in Australia and not sure these are suitable for kitchens. I'm a lurker here and not industry. One of the best things I have found, for back pain is to stretch. Mainly legs, hips and glutes.
[lwym5px] (score 1, diepte 2) I'll have to check that out. I have weird feet and shoes never fit right.
[lx1p4vh] (score 1, diepte 2) Seconding Birkenstock. The support for your entire foot is so massive that it hurts to walk with your normal shoes after the workshift
[lx2w90m] (score 1, diepte 3) I seriously considering another pair for wearing outside of work even though it's not my style at all.
[lwv2xvy] (score 1, diepte 0) https://sasnola.com/products/guardian-black

These are the best that I have found, especially if he has wide feet. I used to wear red wing since they have wide sizes but the red wing non slip is not nearly as good as the SAS shoes.
[lwv5mpz] (score 1, diepte 0) I've had good luck with Keens and Snibs. Great arch support!
[lwve12o] (score 1, diepte 0) 1000% ugly as hell, but worth it..crocs...the style is called bistro.  They are non slip and do not have holes in them. Pair them with a pair of compression socks. No more foot/leg/back pain!! I could barely walk before them after a long day! Now I don't even have to take ibuprofen and I'm 52!
[lwvidpu] (score 1, diepte 0) I didn't read the whole post but I hope you find him, he'll turn up somewhere surely, probably just having a nap in the store room
[lwvo9y4] (score 1, diepte 0) Danskos. They take some getting used to, but once they're broken in and you're used to them, you'll never go back to anything else.
[lwvsfe8] (score 1, diepte 0) I've sworn by dansko clogs for over a decade. Stopped the bunions too
[lwvtk7r] (score 1, diepte 0) Google small foot exercises
[lwyq0t0] (score 1, diepte 2) Worth every penny. I have work shoes, non-work shoes, and even their flip flops too.
[lwx71m8] (score 1, diepte 1) These don't seem to be non slip?
[lww52zp] (score 1, diepte 0) shoes for crews froggz with arch support inserts like protech
[lww5zrc] (score 1, diepte 0) I use kings work boots and just add my own insoles. Or if I don't feel like carrying the extra weight safety clogs
[lwwjrz0] (score 1, diepte 0) I tried lots of different footwear, I found hiking boots to be the most comfortable.  gotta get good runners insoles and a boot dryer.  I had two pairs and rotated.  they were expensive but lasted a long time
[lwwlivy] (score 1, diepte 0) Sketchers crocs are comfy as fuck
[lwwm35u] (score 1, diepte 0) Honestly the biggest game changer for me was a compression sock. Not the shoes.
[lwwmsxy] (score 1, diepte 0) Crocs are awful, they are soft and easy on your feet but offer no support and that moves the issues elsewhere.

  
Birkenstocks are great on the feet but cost a little more.
[lwwsx07] (score 1, diepte 0) Personally I don't believe anymore that there's any kind of shoes that prevent feet from hurting when you stand and walk for 10+ hours, but changing into different shoes mid shift helps.
[lwwt7xk] (score 1, diepte 0) Dansko
[lwwtk09] (score 1, diepte 0) Fit Boots X-bound Black/Gold
[lwwxovc] (score 1, diepte 0) It's really up to the person. 

Nike goretex waterproof are probably the best shoe out there. But are expensive.

My most comfortable shoe is the new balance work shoe. They don't last long, but I buy a new pair every 8 or so months as I compress the sole.

New Balance Men's Slip Resistant 626 V2 Industrial Shoe https://a.co/d/dt3vVLg
[lwxcfqt] (score 1, diepte 0) My regular clogs had broken on one side after a year and a half and I had no choice but to wear my on cloud black running shoes for a few weeks. They were so good for my knees and back and oddly enough seemed like they were slip resistant. I ran them through the wash twice and air dried and they were like brand new, too. Was very surprised at how great they were in the kitchen. 

I know I advocated for dansko/sanita earlier in this thread but I’ve considering just wearing black on clouds from now on.
[lwxodvt] (score 1, diepte 0) about a month in with my birki 400's and my feet feel pretty good.
[lwyamua] (score 1, diepte 0) He could have plantar fasciitis, which is a deeper problem. If he has inner heel pain it's an easy tell

I stopped wearing non slips ages ago. I wear black Hoka Clinton 9s with Spenco total support max insoles

It's costly but worth every penny
[lwyarsw] (score 1, diepte 0) Calf stretching board will also go a really long way. Available less than 50 bucks on amazon
[lwylafj] (score 1, diepte 0) 23 years in the industry. As a previous post noted, Hoka Bondi’s  are a game changer for me.
[ly42r08] (score 1, diepte 0) Oh yessss. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.

=== THREAD 1y1z375 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2026-11-21  SCORE: 16  REACTIES: 51
TITEL: I got shoes for crews and its bad
POST (source_id=post):
Cater2 they hurt my feet so badd, my broken shoes were more comfortablr, ill probably return them they are from amazon so i can, any recommendations? i dont care about spending money on it

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19szdor6d0hpe] (score 28, diepte 0) Hoka Bondi SR
[19szedqtkqq3p] (score 17, diepte 0) Shoes for crews are an insurance scam lots of places force you to buy from (off yer own dime) in order for them to be performatively compliant insurance-wise. They are slip-shod garbage.

*HOWEVER* if you slip-n-fall at a place which requires you to purchace them, if yer *NOT* wearing that crap, the cost of your injuries go right back to *YOU*.

(ANCIENT WHOLE FOODS SECRET Hmmmm...)

It's somewhat akin to wearing steel-toed foot-wear in the construction field, but in that world if you don't yer a dumbass.
[19szej9is7vdw] (score 13, diepte 0) Shoes for crews are just overpriced WalMart specials. It’s worth investing in quality shoes. Sketchers has always been my go to budget option
[19szexbdi7oo5] (score 5, diepte 1) This OP, they're amazingly comfortable.
[19szffy791ggy] (score 5, diepte 1) As a Whole Foods employee I feel this in my bones. But I just get the new balance ones, they are great for me at least.
[19szf8xotk78j] (score 5, diepte 0) Birkenstock professional birki
[19szoy949oyoy] (score 4, diepte 0) there's a place called fleet feet that will truly measure your feet and give you a model of how you walk and where the pressure is. it will tell you what fits your feet best. I highly suggest them.
[19sz6nyh4jcmb] (score 3, diepte 0 OP) (Insoles feel nonexistan like im walking in concrete lol, and the slip on is very stretched (hurting my feet), and there like 0 breathability
[19t16sktpajkz] (score 3, diepte 1) I’m a mail carrier, 8-14 miles a day, and New Balance 608s are my jam. I’ve worn them since 2021 and they’ve never let me down.
[19szdobq94aec] (score 3, diepte 0) Kitchen Crocs and Dansko were always my go-to, they'd last me at least a year. Mozos were alright but only lasted me ~6 months.
[19sziuooyd28x] (score 3, diepte 1) Dansko switched their manufacturing from Poland to China.
[19szj0il3yjkw] (score 3, diepte 2) That's absolutely devastating to hear.
[19szp5c4giv8j] (score 3, diepte 3) If you want the old Dansko quality, checkout Sanita. They handled most of the manufacturing in Poland for Dansko.
[19szfvh42n2jl] (score 3, diepte 1) Damn im so torn between these or the stand antigrav2. Haven't made a decision yet. They just look like they would get hot
[19szel2gcp4f9] (score 3, diepte 0) HOKAS AND SKETCHERS 4 LIFE BABY
[19szg34qv19r5] (score 3, diepte 0) I've always had good luck with sketchers
[19szg7plv1483] (score 3, diepte 0) Been singing shoes for crews for over a decade, I get new insoles and break them in properly and I’ve never had any issues
[19szivqscv6hu] (score 3, diepte 0) Hoka arahi sr
[19szoe0opwyap] (score 3, diepte 0) In my experience all of the soles of any work shoe sucks. I recommend replacing the insoles immediately with either dr scholl work/construction insole or Walk-Hero Plantar Fasciitis Relief Insoles.
[19t3ux1py3an6] (score 3, diepte 0) Most comfy ive gotten are the hoka bondi sr (slip resistant). Ugly as sin imo but have helped my plantar fasciitis and general foot pain immensely
[19szfclwb39nn] (score 2, diepte 1) Check out the Stepprs inserts, my husband swears by them in his redwings/sambas (he's not in the kitchen but is on his feet the whole shift, so he puts them in regular shoes) and they're made by kitchen folks.
[19szv8kre3stg] (score 2, diepte 4) Thank you for the recommendation! I've been out of kitchens for a while now, but I have missed the sturdiness of a nice pair of clogs. Might be time for a new pair of shoes 🤔
[19szgrorrddwh] (score 2, diepte 2) Did the bald rocket penis guy get rid of the gain share after he bought it from Glorious Leader?
[19szgwzy0v0yt] (score 2, diepte 3) That’s been gone. For a long while. Also just took away free benefits for tenured employees.
[19szh4wgnr63m] (score 2, diepte 4) Still ask you to give time/$ for an injured/sick fellow "Team Member"?
[19szhbe6vgzhc] (score 2, diepte 5) They do. But I think that’s a good thing.
[19szeu3hv1dpf] (score 2, diepte 0) I found that if you get the SFC branded shoes they aren't great but if you get the actual brands such as the New Balance collab, they are significantly better and last longer
[19szfe6xh4pes] (score 2, diepte 0) I like my Hey Dude non-slips with some added Dr.Scholls insoles
[19szhj030wujm] (score 2, diepte 1 OP) Its not that, i had to change my shoes because i had some from walmart for 2 years and they were totally broken lol (they even had water trapped inside), I got these and i feel like im walking in hard rubber, like my feel actually hurt lol.

Point is they were 30 bucks and these like 70 and I find these to be worse???
[19szi2s8fily8] (score 2, diepte 2) So I apologize for being a dick 🤣 I’ve been in that boat of buying shoes that hurt more than they help. I bought a pair of boots bc I was sick of wet feet and quit wearing them after a week bc my ankles were bleeding. I’ve finally landed on Zinc from shoes for crews, and that’s what I’ve been wearing for almost ten years now.
[19szgx0du7vs2] (score 2, diepte 0) I had to wear shoes for crews in my last fast food job.

So uncomfortable, but fuck me does the oil resistance work like a charm

You could step on an oil spot on smooth tiles and not slip

After leaving that job I kept them for winter shoes because they work on ice too
[19szntge1qzdx] (score 2, diepte 0) I recently bought the new style of hokas to replace my Skechers. They are definitely more comfortable, but almost $200. I have noticed a couple times they are not as slip resistant as the Skechers. If you decide to get the Skechers spend a few dollars more to get the max cushion version.
[19szpaqleotr9] (score 2, diepte 0) Converse just came out with a new restaurant-work lineup called "At your Service" with slip-resistant shoes. Personally, I love Converse, so I'm pretty excited about them. I've worn Shoes for Crews before, but I find them uncomfortable. Honestly, I think they're overrated.
[19t0sqaldoazo] (score 2, diepte 1) I just got the At your service Chucks and they're pretty comfortable I'd say. I prefer the fit+ feel of my Chuck 70 over them but I think they're better than Normal All Stars. I definitely slip much less but I also don't work in a typical kitchen environment (i work in a a bakery/ cafe that prepares breakfasts and whatnot.) Most of the time our floor is covered in a varying degree of seeds but I don't really slip on them anymore. They also relatively soft and bendy, from my few times wearing them
The canvas doesn't feel like normal Converse Canvas (or I'm so used to the Chuck 70 ones, idk) but it does feel more waterproof.)
[19szr7tqjb2xx] (score 2, diepte 0) Snibbs. If you need a code discount dm for one.
[19szsi4ooxhgh] (score 2, diepte 1) I just ordered a pair of these a few days ago. They’re arriving on Wednesday
[19t0p4isz9t43] (score 2, diepte 0) Try keen
[19szgnrtvdeox] (score 1, diepte 2) Never heard of the others. I’ve been wearing the Hoka’s for over 7 years. I average around 22k steps a day at work, and I generally buy a new pair every year and a half.

The upper is leather, so it has to be broken in, but I find them to be very comfortable after a week or so.

I also picked them because I have to have laces for the support, otherwise I get plantar fasciitis. It looks like the “antigrav2” is a clog style, so I would be out on those. I always felt like I was putting in a little extra effort with my feet to be stable in clogs. And I wore clogs for the first 14 years of my career. If I could go back now, I would have always worn lace up shoes.
[19t013tafar35] (score 1, diepte 1) The only answer
[19szgcsa97d0k] (score 1, diepte 0) Had shoes for crews for years now. One pair of clogs going on 3 years. I think the model or make of shoes is honestly irrelevant if you just stretch adequately
[19t0unaswc3vk] (score 1, diepte 2) Yeah, I’ve been eyeing the leather high-tops, but they sold out in my size. I’m just waiting for them to restock so I can order a pair. I’m glad to hear they’re actually pretty comfortable.
[19szq80cgob6s] (score 1, diepte 0) i love dr scholls non slips lol not cute but comfortable
[19t02b71luxlu] (score 1, diepte 0) Hoka or Crocs non slip are what's up
[19t182ryzz82t] (score 1, diepte 0) Shoes for crews sucks. I left a brand new pair in my car on not even a hot hot day in LA and they shrunk 5 sizes and I sent them back and they wouldn't give me shit.
[19t5ca1xsca74] (score 1, diepte 0) Honestly. Birks are the best. Keene also makes some good kitchen shoes. If youre really cheap crocs bistros arent so bad.
[19t87n2k1avfo] (score 1, diepte 0) SFC sucks, I bought a new pair for  a season in North artic Alaska and they just sucked. Insoles weren't comfortable, they ended up sucking for 2 months and pretty sure I got a corn in my foot from it

Red wings and Wolverine boots have been mentioned a lot here. Crocs makes slip resistants that are great for 10+hrs
[19tak1nho3cm8] (score 1, diepte 0) When you find the waiter shoes in Walmart, the ones that look like crocs with no holes are oddly comfy
[19t05gbm1ndsx] (score 0, diepte 2) Stand shoes are super comfy, but they do get hot, and then your feet sweat, then they fucking squeak.  
The squeak is bad and you can’t adjust your step to make it stop.

I wear wool socks and they still sweat enough to squeak.
[19t05hch5pbc5] (score 0, diepte 2) Stand shoes are super comfy, but they do get hot, and then your feet sweat, then they fucking squeak.  
The squeak is bad and you can’t adjust your step to make it stop.

I wear wool socks and they still sweat enough to squeak.

I also bought a pair of their slides though and they fucking slap for after work.
[19t05hmfyd9cy] (score 0, diepte 2) Stand shoes are super comfy, but they do get hot, and then your feet sweat, then they fucking squeak.  
The squeak is bad and you can’t adjust your step to make it stop.

I wear wool socks and they still sweat enough to squeak.

I also bought a pair of their slides though and they fucking slap for after work.
[19szgn9v15z8l] (score -2, diepte 0) I’ve had my shoes for crews for years. Just fine. They’re kinda like crocs. Maybe get a different job if the floor hurts your feet idfk 😂🙃

=== THREAD 195sw9g ===
SUBREDDIT: r/BuyItForLife
DATUM: 2024-01-13  SCORE: 12  REACTIES: 47
TITEL: Men’s slippers like Glerups
POST (source_id=post):
First off, I understand slippers aren’t BIFL, but this seems to be the sub with the most slipper talk. 

I wasn’t much of a slipper guy, but I live in a house with a lot of hardwood and purchased a cheap $12 pair of Dearfoams from Costco. I’m really enjoying the idea of house slippers, but the insoles on these are so thin. I feel like I’m walking directly on the rubber sole already. Plus, my feet sweat sometimes in it and the slippers are beginning to develop an odor. 

Glerups, Birkenstock and Geisswein seem to be at the top of the heap. 

I like that the Dearfoams have the insole sewn on, but that’s probably not best in the long run. 

Wondering if anyone’s got recommendations for slippers with good insoles. I really like the simple look of the slip-ons from the top three. Probably wool as well to prevent sweating. Thinking the Geisswein with the cork would be good. Seeing the reviews for Glerups and Birkenstocks go down over the years — I suppose they’re trying to cut costs?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[khp67e0] (score 14, diepte 0) I’ve had glerups for a year and LOVE THEM
[khoxnoz] (score 8, diepte 0) I have had Glerups for a month or so and really like them. They slip on but stay on (unlike scuffs or crocs). They don’t feel like I’m wearing a big slipper. Traction is pretty good. Mine have the soft soles which might not be the right choice for some pet owners or if you want to step out to the mailbox. 

Good luck on your slipper quest!
[khp5yua] (score 6, diepte 0) My Glerups lasted less than a year before the wool upper wore through. (And it’s not like I just wear slippers all day, honest!) Comfy while they lasted, but definitely not BIFL.
[khpa3q6] (score 6, diepte 0) I'm on my second pair of Haflingers, first pair lasted 5 years of constant use. I definitely wear them more than anything else I own
[khpaune] (score 4, diepte 0) I just bought glerups last week and I love them
[khpj2wq] (score 4, diepte 0) Glerups boot slippers are super comfy but the gum sole is treacherous on wet tile. Do not ask how I came by this information.
[khp1c57] (score 3, diepte 0) Cannot sing praises enough for my Stegmann clogs. They are still made in Europe. The arch support is awesome. The wool doesn’t get sweaty or smell. They are the perfect house shoes.
[khp3wcv] (score 3, diepte 1 OP) Checking out their site now. These look nice. 

Have you had any comfort issues with the insoles or does all the comfort come from the cork?
[khp3b7o] (score 3, diepte 0) Romika. Leather core and sole and extremely comfortable. Mine are over a decade old and my dad's lasted until my 20s.
[khpqt8o] (score 3, diepte 1) I’m thinking about buying my first pair of glerups. I like to wear thick socks in the winter and was wondering if the glerups are better for no/thin socks or will they be ok with thick socks? From pictures it seems like they might not stretch out much
[khptf5g] (score 3, diepte 2) Yeah, they kinda mold to your feet, so even with socks over time, they'll fit like a glove
[khr5ymn] (score 2, diepte 2) I have read that Stegmann is superior to Haflingers, which is why I purchased them! Apparently Halfingers have moved manufacturing to cheaper locales and the quality has suffered, but Stegmann has not. I've only had mine a few months but the quality seems impeccable and I haven't seen anyone displeased with them.
[khp4o0o] (score 2, diepte 0) Kuru slippers will give you relief and support in a comfortable slipper with arch support. 

They are a cozy shoe with a firmer sole, so they’re not squishy, but the shape of the sole is actually more comforting due to being a supportive shape. 

Anything plushy will wear out, so a firmer shaped sole is the way to go for longevity.
[khpvafr] (score 2, diepte 2) Yeah I wear both with mine and they’re wonderfully comfy with either. They really do stretch and mold to you from the heat of your piggies. I’m thinking about ordering my second pair because I end up leaving the house in my first pair all the time and I’m just leaning into it. Don’t buy them tight, just snug!
[khpf5x8] (score 2, diepte 2) The grizzley clogs, they're great
[khrwti2] (score 2, diepte 1) Same here.   I'm going through my second pair now.   The cork does eventually wear down but have had MUCH use.   I do find the clogs are much higher quality than the slippers.   The arch support is great.  I may take a look at some of the other brands in this thread since the haflingers are harder to find now.
[khpc3xw] (score 2, diepte 0) Padraig Cottage. Hands down the best slipper I have EVER used. If you like a bootie style these are 110% the way to go.
[khpr34u] (score 2, diepte 2) I've got another pair I use for outdoors. They're beat to hell now, but they're also about 15 years old. They're good for things like taking the dog out, grabbing the mail, and taking out the trash. Great for bringing on a beach trip too.
[khpzue2] (score 2, diepte 0) Birkenstock. The best middlefoot support a foot can wish for.
Your feet could the first week if their not used to that 

I bought mine second hand and they lasted me 5 years.
My aunt wore hers for 10+
[khq52dk] (score 2, diepte 1) Olukai is what you are thinking of. Just got a pair Moloa slippers and they are great.
[khqk9r5] (score 2, diepte 0) I love Glerups but after wearing them everyday of the pandemic I discovered I really need a version with arch support. Hope someone suggested one.
[khowh31] (score 1, diepte 0) I'm curious as well.
[khr65zs] (score 1, diepte 2) They don't have a separate insole it's like a wool slipper melded on top of the cork. I find them perfectly molded to my feet and VERY comfortable. I bought them while I was pregnant because my joints were getting more lax and it was painful to walk barefoot. These are supportive and firm.
[khqxpjg] (score 1, diepte 1) Do you know how they compare with Haflingers? They look quite similar. I’ve had a couple pairs of Haflingers that I’ve really loved, but I haven’t found them to be truly BIFL.
[khry1ug] (score 1, diepte 3) Thank you!
[kpewbs2] (score 1, diepte 3) Are these meant to be loose or snug? Just bought a pair too and trying to decide which size like!
[kphidkm] (score 1, diepte 4) I’m not really sure! Mine are a bit more snug but if I had a do-over I would have gone for a looser fit for when I want to wear a thick sock with it.
[khp2ctb] (score 1, diepte 0) Stegmann's are supposed to last long, too.
[khv80x4] (score 1, diepte 2) Size up. I’m on my 3rd pair after burning through 2 pairs of glerups. 

I also sized up the first 2 pairs I owned, and they each only last a year. 

This time I’m trying to not wear them when I’m sitting on the couch…let’s see what happens
[khpdybg] (score 1, diepte 1 OP) Oh yeah, these were the other ones I was looking at. These are very similar to the Stegmanns. 

Apparently this is the go-to brand in parts of Europe where it’s cold most of the year. 

Did you have the clogs or the slippers?
[khpd7om] (score 1, diepte 1 OP) Wow these are like baby booties but for adults lol. Nice. 

Not my style, but thanks for the rec.
[khpg32q] (score 1, diepte 0) Lusso is a great brand. I got a pair for Christmas
[khpiduk] (score 1, diepte 0) I have a pair of glerups boot slippers that are very well made but much too narrow for my feet. Keep that in mind if you decide to buy some
[khpk133] (score 1, diepte 1 OP) lol. We’ve all been there!
[khpn5xo] (score 1, diepte 0) I use a pair of Sanuk You Got My Back as house slippers. I've been using them every day since 2020 and I've definitely gotten my money's worth out of them. Sure they won't last forever, but they have already lasted long enough to justify what I paid for them and buying another pair when they eventually wear out.
[khppkqc] (score 1, diepte 1 OP) These look surprisingly nice. Maybe not gonna be in-house slippers for me, but I wouldn’t mind grabbing one of these for outdoor use.
[khq3o20] (score 1, diepte 0) Forgot the name of the brand, but it’s from Hawaii, and the brand has the maui hook. Amazing slippers
[khqhkt6] (score 1, diepte 2) I also love how they are designed so that you can step on  the heels without damaging them. This is great for family members who are too lazy to find their own slippers. Have bigger feet
[khq5oh2] (score 1, diepte 0) I got my Glerups about a year and a half ago and I love them.
[khq7o21] (score 1, diepte 0) This [crafty neighbor of mine upcycles wool](https://www.etsy.com/shop/WoolyWearables?ref=shop-header-name&listing_id=960437596&from_page=listing) into washable slippers. Just add your own wool or cotton socks. They are not rubber soles, which is what I personally prefer; they aren’t very slippery though, I think it’s leather or vegan leather. They are machine washable but also wick away moisture so I’ve only washed them once in 9 months. I do suspect they are BIFL as they are well felted, I only wear them with socks, and they’re easy to repair. She will make custom men’s sizes if you don’t see them listed; I have seen them in her craft booth and also chatted with her about my husband’s big duck feet.
[khq8l1d] (score 1, diepte 0) I love Glerups, and I put insoles in mine (I have custom ones because my feet are messed up, but I think you could just also buy some dr. scholls from the drugstore). It works just fine!
[nr7ut0o] (score 1, diepte 1) they now sell insoles with arch support.  Dunno how much. . .
[khr3r8j] (score 1, diepte 0) I really like my Gumbies! I’ve had the slip on boot style for about six months now and they look brand new.
[khrh2gz] (score 1, diepte 0) I like Glerups a lot but Mahabis Curve have become my favorite. They’re expensive but awesome. More comfortable in more seasons than Glerups.
[khrwq6e] (score 1, diepte 0) Are you interested in making your own glerup type for under $50ish? Go check out Nicole Rudolph's video from a week or so ago.
[khrxo7d] (score 1, diepte 0) My olukai Mocs have been unbelievable, I’ve been wearing them daily for 4 years, touch up with mink oil or snoseal and they are lasting unbelievably well
[kht4n0x] (score 1, diepte 1 OP) I often read that shearling is less breathable and can make your feet really warm, but their site says that they’re breathable? 

You’re talking about [these mocs](https://olukai.com/products/moloa-mens-leather-slippers-toffee-dark-wood?variant=32925608411235) right? These look nice.
[khsctuz] (score 1, diepte 0) I got my husband and I some wool Halflinger slippers. Amazing!! Holding up wonderfully too
[khselpu] (score 1, diepte 0) I've had my glerups for over 4 years (full-shoe height, leather sole) and they're still going strong.
[khsgn89] (score 1, diepte 0) I bought a pair of Giessweins, because I was fed up with cheap slippers getting worn out quickly. Those are expensive slippers getting worn out quickly. They lasted only two years, and they cost the price of a cheap pair of leather shoes.

This is ridiculous. Slippers should last for more than a lifetime. People have forgotten the way things used to be made, or they are too young to even have known. Those are slippers, for God's sake.

This means they were used only inside, on a thick carpet, most of the time with socks, most of the time sitting down, and have never been washed. There's absolutely no reason they should not have lasted 50 years or more.

Especially since they are supposedly made by hand by virgins in Austria, or something.

In fact, it's probably stupid to make slippers out of wool. Slippers are not socks. They carry the weight of a person. Cheap shoes used to be made out of wood, not wool. Wool slippers with faddish names made in Europe make for superb advertising webpages, and command extortionate prices. But they will fall apart in no time.
[lp7iiy2] (score 1, diepte 0) I've had my pair of glerups for going on 7 years now. I have the leather sole high-tops and only wear them inside the house so they've lasted a good long time. From November - March they're basically on my feet all day. I have nothing but good things to say about them in terms of quality and utility. The only downside is that they do make you look like you're trying to imitate Papa Smurf. 

I will say that if I wear them without socks my feet tend to get a little sweaty and end up being cold as a result. So, I only wear mine with a pair of socks which always results in nice toasty feet. After 7 years they have no bad smell due to the wool construction, which can't be said for other slippers I've had previously. I think this will finally be the year that I wear through the leather sole and have to get another pair.
[lxho8cu] (score 1, diepte 0) Anyone know the sizing compared to birkenstock
[nd6u6lu] (score 1, diepte 0) I can get 4-5 years out of a pair of LL Bean Wicked Good moccasins. I wear them indoors only, but all day 4-5 days a week.
[nj1r939] (score 1, diepte 0) Glerups are the best but you need to raw dog them. No socks.

