# Label-batch batch_0204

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
Schrijf het resultaat naar `batch_0204.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1d7473f, 1wa1zjl, 1ubqiys, 1jmpn81).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1d7473f ===
SUBREDDIT: r/Chefit
DATUM: 2024-06-03  SCORE: 7  REACTIES: 51
TITEL: Best shoes that aren’t clogs
POST (source_id=post):
I’m a private chef, and do a lot of lugging gear around. As we all know we are on our feet for long hours. I need more support than a clog- after decades of my birki’s my feet just need more. Any suggestions?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l6wspgp] (score 13, diepte 0) Blundstones with good feet insoles. I replace the insoles about once a year and the shoes themselves have lasted me 5 years now. I do also rotate some Birkenstocks in there maybe once a week.
[l6wwowg] (score 8, diepte 0) HOKA. Game changing.
[l6wqq05] (score 5, diepte 0) Vans has a line of shoes for the industry called "makers 2.0" H&B did a collab with them, I rock the high tops.
[l6ww7gu] (score 5, diepte 0) I’ve recently considered timberlands, anyone use them for kitchen?
[l6wx32z] (score 4, diepte 1) Same here, I used to wear Danskos but I kept rolling my ankles on our slippery work floors because of how tall they were. Switched to Blundstones 8 years ago and never looked back. I’m only on my second pair in that time, but do keep up on good insoles! I switch mine every 6 months or so
[l6wt3f0] (score 3, diepte 0) Honestly the advertise like crazy butt snibbs are great
[l6wz18c] (score 3, diepte 0) Redwing has many high quality shoes and boots. I used the same model for 20+ years. They're not cheap. I would get about three years from a pair before replacing them. The boot I bought came with free laces and tightening of the hooks and eyes for the life of the boot. The latter service I never needed. The boot came with a warranty on the outer layer of the soles. If I wore through in a year, they would replace the boot. I have yet to wear out the soles on a pair. The leather upper gives out first. And, they're made in USA.
[l6xicaq] (score 3, diepte 0) I had plantar fasciitis really bad, and went through a period where I spent nearly $2000.00 in desperation, trying to find a shoe that didn't cause agony. Probably bought a dozen pairs. Kuru shoes helped a lot, but shockingly Sketchers with Goodyear nonslip soles boots were far and away the winner. I was shocked. First pair lasted 18 months, I'm a year into my second. Really comfortable.
[l6ww4pg] (score 2, diepte 1) I got a pair of the Hedley and Bennett Vans two months ago, my feet are grateful for this purchase.
[l6x4m8y] (score 2, diepte 1) Did they finally fix the adhesive? I’ve had 3 pairs fall apart within a month of wear
[l6wzfn8] (score 2, diepte 2) Agreed! I have had bad plantar fascia pain and kept trying out different insoles. They would help for a for days then the pain would return. I did some research and found some foot stretching/strengthening exercises on YouTube and im mostly pain free now
[l6ws48q] (score 2, diepte 0) I've tried everything over the years from cheap shoes at Walmart to expensive chef designed shoes, and I've settled on Sketchers as they are the only ones that stay comfortable.  Now they blow out after 8-12 months of kitchen work and I have to replace them.  But I'll spend the $60 a year so my feet don't hurt all the time.

I've found that kitchen shoes last a lot longer if you only wear them when working.  So I keep them at work or in the trunk of my car and change them as I get to/from work.  And it helps to not get kitchen gunk all over my car's floor liners.
[l6x7aje] (score 2, diepte 1) I have been considering this move. I have yet to hear a less than glowing review.
[l6xcmua] (score 2, diepte 2) They just last forever I will say the first month can be rough. But it gets better
[l6xg3ky] (score 2, diepte 3) +1 vote for blundstones. Keeps my feet dry too. Only kitchen shoe I can work in with a gout flareup as well
[l6xh3wu] (score 2, diepte 1) They're so ugly but damnit I'm curious, fiancé swears by them and she's a physical therapist
[l6zkcut] (score 2, diepte 2) All kitchen shoes are ugly. NMP
[l6x4y2o] (score 1, diepte 1) I’m also a private chef and lug lots of equipment around. The H&B Vans are mostly great but not quite as non slip as other shoes. Breathable and comfy though.
[l7fz19s] (score 1, diepte 1) Hated these shoes. If you're working in a fast paced kitchen, they fall apart in a few months.
[l6wrhc3] (score 1, diepte 0) I rotate Brooks non slips/Hoka SR/and birkis (which are clogs just telling what I do)
[l6wue22] (score 1, diepte 1) I also rotate, Hoka SR, Birki profi, Birki Tokyo, New Balance Airishi slip resistant. I wear either a recovery sandal, Birki sandals or Hoka, new balance outside of work. Stretching is key to reducing pain.
[l6ya2tc] (score 1, diepte 2) They were a pain in the ass to break in and just as I was starting to regret it they became the most comfortable shoes I’ve ever worn.


It’s not something I consciously think about, but when I switch into my vans at the end of the night it really hits just how much better they are.
[l6wu4b2] (score 1, diepte 0) Nike Mules.
[l6wv4eh] (score 1, diepte 0) Don’t waste money on shoes, invest in properly fitted orthotic insoles. Buy the best you can afford and they will last you for years.
[l6xew1y] (score 1, diepte 1) I myself havent tried these, but i know quite a few who wear the steel-toe nonslip boots. I used to work at olive garden, and sometimes the pasta drawers will pop out with 20 lbs of pasta and go straight to the toes of whoever was refilling it. I wish I had these when i was working there, cause that shit hurt like a bitch lol
[l70ppjd] (score 1, diepte 1) Timberland pros. They run hot so you'll have some sweaty stinky feet end of shift. But youll be walking on a cloud all day and your toes will be safe from heavy shit. Pair them with Dickies work socks and the smelly will be much less.
[l6x9ymk] (score 1, diepte 1) Came here to say this. I'm about to hit a year in them and they've barely worn down at all. Never gone this long in a kitchen without my feet or back hurting or my shoes coming apart. 

*they are almost cartoonishly clunky, but dammit, they're comfortable.
[l6z5mpb] (score 1, diepte 1) Can you link the style exactly please? None in the website seem to say "oil resistant".
Or are they all inherently kitchen safe
[l6zk9ju] (score 1, diepte 2) I don't have a link but the style name is "BONDI SR".
[l6z9qrz] (score 1, diepte 1) I second this
[l6wx0fy] (score 1, diepte 0) Not for work, but wear oofos at home or around the house , a good recovery shoe for athletes , I ma guessing someone on there feet all day as well
[l6wzq56] (score 1, diepte 0) I love my pair of mise relaxed fit.. they can be worn as a clog or a normal shoe. The standard is also great but I found them to be a little more of a pain to break in since I have wider feet.
[l6x1hpk] (score 1, diepte 0) I have been wearing either red wing moc toe boots or my red wing Pecos that I had a slip resistant sole put on. Both are immensely more comfortable then my Birkenstocks ever where and if you wear out the sole you can get a cobbler to put a new one on. 

Red wing is having a clearance sale currently so you might be able to find a deal on a pair in stores depending on where you live
[l6x1rwx] (score 1, diepte 0) The real secret is go to a shoe store and have them size your arch profile for inserts. You can always take this information to a cobbler if you ever want custom shoes, but good arch support will make or break even a shitty pair of Walmart tredsafes. 

That said, I really like boots for work, and the 2 best pairs I've ever used were jim green African rangers(also look cool so they double as fashion if you care), and Red Wing Trugard Lights. 

Note on Jim greens they are hand made in South Africa so mine took about 3 weeks to get to me
[l6x1sl9] (score 1, diepte 0) I have bad ankle arthritis so I had to switch to a lace up brace paired with mid/high top athletic shoes a few years ago. Thankfully, I work in a private kitchen so I don’t have to worry non-skids/work shoes.
[l6xaiwk] (score 1, diepte 0) Skechers are dorky looking but I’m pretty sure they have a line for service workers with a firm memory foam sole and come in simple colors
[l6xl7al] (score 1, diepte 0) I wear a slightly oversized croc clog. Honestly too many cooks try to get a fitted shoe and don’t account for the swell. Try going just a tad bigger than you normally do. Works wonders.
[l6xrbq5] (score 1, diepte 0) I've used SAS shoes Patriot for several years now. I haven't stepped foot in a kitchen since then, but only noticed a little bit of scratches on the leather. Very comfortable, form fit, and I'm curious if they could make it 5 years.
[l6xzdur] (score 1, diepte 0) Merrell
[l6y5uo2] (score 1, diepte 0) Sketchers steel toe non slips with the wide toe box, they generally have good soles, but upgrading to custom is worth. Pros: breathable, you can like an industrial soup pot on em, boxes and crates with no worries. Cons: Laces
[l6ykhzy] (score 1, diepte 0) Redback  boots. Similar to blundstones, but better quality, more durable and superior comfort. It has a thicker full grain leather upper and copious amount of foam cushioning. You don't really need any special insoles (default is fine) as the cushioning is more than enough. By far the most comfortable boots I own. I wear these all the time even just casually because of the comfort level and slip on convenience.A quick YouTube search should reveal the Rose Anvil video. He does a great job cutting up the boots and explaining why they are so good.
[l6z094w] (score 1, diepte 0) Carhartt force boots. Nonslip and very comfortable
[l6z9osr] (score 1, diepte 0) Hoka Kitchen shoes have been great for me
[l6zrc65] (score 1, diepte 0) Dansko guy for almost 2 decades, gave me a Bunyan. Can’t directly connect danskos to a failed metatarsal, but switched to slip proof Crocs. Love them so much I bought a pair for home. A week or two break in period. Haters gonna hate but they’re legit.
[l70pcoe] (score 1, diepte 0) DeWalt nonslip boots that are made for electricians. Non-conductive, steel toe, the best non-slip I’ve come across even in super greasy/wet environments. Great arch and ankle support, my feet almost never hurt after 16+ hour days.
[l71uqpg] (score 1, diepte 0) If you're a freak, barefoot shoes. I wear them outside of work but in the kitchen I have steeltoes pretty hard rubber soles and memory foam insoles. Same idea as clogs with the hard rubber but the memory foam is a little more comfy
[l73y0oz] (score 1, diepte 1) Freak here , switched to zero drop , minimal shoes. Fixed my large toe joint from pain , grew a whole foot size . Lems court grips are a nice choice , minimal but with a slight cork insole . Needed a bit of padding for standing.
[l73xco2] (score 1, diepte 0) I only wear zero drop shoes. The problem
 With getting higher and higher insoles your tendons start to shorten and have less overall foot strength. It takes about 6 months to transition. I wear lems court grips. No heel , slight cork insole. My foot has grown almost a full size . Just my thoughts
[l7fytfs] (score 1, diepte 0) Just don't buy the Hedley & Bennett / Van's collab shoe

I LOVE high top vans,and the idea of a non-slip high-top pair of vans that are supposed to be water and dirt resistant sounded like A DREAM to me. I've never been more comfortable in any pair of shoes than I have been in vans.

So of course when I was in my chef apprenticeship I saved up for a pair.

Worst decision ever.. they were far from water/dirt resistant (yes I'm aware this is different than "water proof"). They were not non-slip, they fell apart after 4 months, and they were WAY overpriced all things considered.

This really took impression of that brand from meh to poor and solidified this.
[l6xc8d8] (score 0, diepte 1) Mine fell apart almost immediately. Dansko or death.
[l6wrl43] (score 0, diepte 0) UPower Varsavia
[l6wwzic] (score 0, diepte 1) I agree with this wholeheartedly because even the best shoes will break down fairly quickly but I’ve had the same custom orthotics for 3.5 years and there’s nothing wrong with them. I just put them in whatever stable wide base sneaker is in the clearance aisle, honestly, rotate out every 6-9 months
[l6wx7ru] (score 0, diepte 2) True, but it’s so much easier to just buy Dr Scholls
[l6wyusl] (score 0, diepte 3) Oh for sure, these just helped me in particular because my feet are flat and when I got them I was mostly at a station I was too short for and was like hyperextending my knees all day. 

I had had dr. Scholls and got these and it made a big difference.
[l6x1rqc] (score 0, diepte 0) Go to a running shoe store like fleet feet or running wild and ask what shoes you need.  I finally did this and felt immediate results.  Also spring for the insole insert

=== THREAD 1wa1zjl ===
SUBREDDIT: r/Serverlife
DATUM: 2026-09-07  SCORE: 13  REACTIES: 51
TITEL: Does foot pain go away after a while?
POST (source_id=post):
Just got hired last week as a back waiter and loving my job except for the foot pain it kills me every shift. Is foot pain normal while my feet get conditioned or does my footwear just suck?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p8euqzb] (score 20, diepte 0) 2-5 weeks depending on you shoes/insoles
[p8f986n] (score 14, diepte 0) At some point you die, and I assume the pain ends then
[p8euhyn] (score 11, diepte 0) Your footwear probably does suck but it’s normal to feel discomfort when switching to serving. Went from a desk job to serving and the transition was very difficult. I’d come home, feet swollen and in pain, and I’d have to roll my feet over a tennis ball to massage them.

Stretch, get better shoes, maintain good posture. It’ll get better after a couple weeks.
[p8f0w9r] (score 9, diepte 0) So my feet were killing me my first year back to serving, I went through 3 different pairs of shoes all them sucked. Then I found new balance non slip shoes and the difference was amazing, unfortunately they are either unavailable right now or being discontinued. I plan on contacting new balance to see what the deal is because I would recommend these to everyone who is a server. I will update when I find out.
[p8hydtd] (score 9, diepte 1) Not if you're Catholic.
[p8eulxu] (score 6, diepte 0) I dunno. Heading towards old age™ and still got the pain
[p8evl60] (score 5, diepte 0) NO!!! God i wish. Go buy you a foot spa and foot soak. It does help.
[p8ggii0] (score 5, diepte 1) Yep, came here to say this. I've been serving for 3 years and my feet still burn after a long day but a hot epsom salt foot bath does wonders nearly immediately. I usually get home, hike up my pants, and soak my feet for 30mins and just decompress right after getting home. Then I'll shower and get on with my day
[p8hac8b] (score 2, diepte 1) Epsom salt for the WIN!
[p8exyw3] (score 2, diepte 0) Yes! You get used to it!
[p8f3qxw] (score 2, diepte 0) Invest in really good shoes. What are you wearing for shoes now? Also - soak your feet when you get home epsom salt soaks
[p8f53cj] (score 2, diepte 0) Invest in good shoes and insoles. Trust me,  it's very much worth it.  I recently bought new shoes after 4 years,  and didn't put my insoles in them.  My feet hadn't hurt that bad in 3 years and my old shoes were literally falling apart.  Put insoles in,  no pain.  Also after work,  lay down with your butt by the wall and put your feet up against the wall.
[p8fagjd] (score 2, diepte 0) After about a year and a half on your feet, the blood bags, flopping about in your shoes, will just feel normal.
[p8hbrk6] (score 1, diepte 1) Good foot massager helps a lot too.
[p8exti8] (score 1, diepte 0) New shoes? They’ll take a few weeks to break in. I also use additional insoles and they do help me out.
[p8h0iz4] (score 1, diepte 1) If you're lucky. 25 years serving and cooking, 24 years severe foot pain. My shoes are $250 and designed for comfort working in restaurants, and in those shoes are $65 insoles designed for working long hours. I also have a high dollar athletic massager I have to use after every shift.
[p8eycon] (score 1, diepte 0) Pay up for shoes. I used to push $60 shoes 2-3 months beyond where I should have and keep them for nine months and get plantar fasciitis. Now I spend $230 on shoes that last me 2-3 years and no foot pain.
[p8f9khf] (score 1, diepte 1) I just got over dealing with Plantar Fasciitis and it’s fucking miserable and so painful. I wouldn’t wish it on anyone! I still had to work everyday through the pain.
[p8hyidf] (score 1, diepte 1) The first half of this comment had me excited and ready to run to the NB store tomorrow, then I kept reading 😭
[p8jqeg8] (score 1, diepte 2) They are still available, I wasn’t finding them when I searched but used there chat and they found them. https://www.newbalance.com/pd/fresh-foam-arishi-v4-gore-tex/WARISGV4-42239.html?dwvar\_WARISGV4-42239\_style=WARISGB4#dwvar\_WARISGV4-42239\_style=WARISGB4&dwvar\_WARISGV4-42239\_width=D&pid=WARISGV4-42239&quantity=1  
They’re fresh foam arishi v4 gore-Tex, in case the link doesn’t work. Literally the most comfortable work shoes I’ve found.
[p93mfmm] (score 1, diepte 1) I had new balances for years too but my model got discounted. I just buy hokas now and wow i can work 12 hour doubles everyday and my feet will be fine
[p8f1apt] (score 1, diepte 0) Support Socks help with circulation and swelling.
[p8f4x44] (score 1, diepte 0) I used to be like that but man I fucking live sketchers. I get the slip on ones and man they’re amazing
[p8f522g] (score 1, diepte 0) I haven’t worked in the industry in years and still can barely walk… GET GOOD SHOES damn it
[p8f78wh] (score 1, diepte 0) No
[p8f98wv] (score 1, diepte 0) Two pairs of socks.
[p8f9lvz] (score 1, diepte 0) Get several pairs of shoes. Rotate them  
Daily.
[p8fbq0c] (score 1, diepte 1) This is key. I’ve had podiatrists tell me that the best thing you can do is never wear the same pair of shoes two days in a row and this goes for everyone, not just people who work on their feet. And if you work a double, bring a pair to change to about half way through your day.
[p8fgv7e] (score 1, diepte 0) Compression socks, shock absorbing insoles, zero-drop shoes. I served for 15 years and this was my remedy. Also, work on building up your calf muscles, it helps with plantar fasciitis.
[p8fjoou] (score 1, diepte 0) Make sure your shoes have space in the toes, your feet swell a little throughout the day. I sized up and it made a HUGE difference.
[p8fnxah] (score 1, diepte 0) You will build up an endurance over time but it still never stops feeling better as soon as you get home and prop them up.
[p8fo4ad] (score 1, diepte 0) Purchase good shoes and STRETCH before/after/during shift.
[p8fqkhp] (score 1, diepte 0) Brother you need better shoes or inserts in your shoes. Or both.
[p8fqrnk] (score 1, diepte 0) Depends on your shoes. I realized I had plantar fasciitis so I have certain insoles in my sneakers and it’s been a game changer
[p8fvclt] (score 1, diepte 0) If you have high arches please buy high arch insoles. Literally game changing. I also got a foo massager for Christmas.. and I genuinely cannot recommend them enough. The foot pain never when away for me. It was always excruciating until I got inserts, and even better when I got a massager that you can put your feet into!!!!
[p8g227e] (score 1, diepte 0) is it like normal to where they just kinda hurt or is it more like when you get home you don’t want to walk at all on your feet? if it gets too bad and doesnt get better get a nice pair of shoes. i’ve had my hokas for work for 2 years and they’re still perfect for my feet problems. also look into getting some supporting insoles to put inside your shoes. i have plantar fasciitis so it’s a necessity for me to have my insoles and special shoes.
[p8g34ch] (score 1, diepte 0) insoles!!! and stretch out your calves and ankles before & after shifts to strengthen mobility
[p8g3cmq] (score 1, diepte 0) I bought a great pair of shoes that were comfy. Slapped some work insoles in those bad boys and no problem! 

You’ll learn.
[p8gf0im] (score 1, diepte 0) Yes, as far as like 5-9h shifts. 

Once im in 10h deep, all I can do is ibuprofen or Tylenol and hope im not scheduled 5h3nn3dt day
[p8gfbtr] (score 1, diepte 0) How old are your shoes. Sounds like you need a good shoe with lots of cushion. Don’t skimp on your feet.
[p8gyict] (score 1, diepte 0) You definitely get used to it but definitely spend money on some good shoes. My feet still ache after a busy shift regardless but not anything abnormal (to me atleast). If i go on vaca for a week or so, when i come back to work i definitely feel the pain like crazy for a few days lol
[p8h07l5] (score 1, diepte 0) You sweet sweet summer child. Bless your heart.
[p8h3tev] (score 1, diepte 0) I have these shoes from nurse babes and they have been the only ones where my foot pain hasn’t been noticeable throughout the shift and I no longer get the aches after I sit down after a shift to the same extent as some other brands I have tried (sketchers/hokas/anything I’ve bought off shoesforcrews)   
https://nursebabes.com/products/ortho-pro-womens-classic%E2%84%A2-black  
I work at a **large** high volume sports bar and average about 15,000 steps during a steady shift for referance   
Your feet will likely get used to the pain but the right foot ware will make it that much easier
[p8h60rz] (score 1, diepte 0) Take care of your feet!  
Also have you tried compression socks?  
Game changer
[p8h9vo8] (score 1, diepte 0) Invest in good insoles. Get the best you can afford until you can afford the best. 

Get good shoes. Once they're broken in it will help make your shift easier on your feet/legs/back. As for good shoes, there's pinned threads for which ones servers recommend and why on this sub.

Freeze water bottles. When you come home spend 10 minutes rolling them under your arches, your toes and heels while sitting in a chair.

Get Epsom salt from Walmart- I love Dr. Teals lavender scented, it's very calming after a busy shift. If you don't have a tub, get some big enough to soak your feet in and put it in the shower. Use hot water and water the recommended scoop amount is and soak your feet for 20-30 min. I used to do this after showering and eating while I was unwinding, sit on the side of the tub and read, play on my phone or listen to music. It not only helps with the ache, it helps relax you before bedtime.

At a certain point your body will acclimate to the amount of time you spend on your feet. It just takes time and it depends on how much off time you have in between shifts. If you are part time you should try to get steps in on the days you aren't working to keep up the transition period.
[p8hi81z] (score 1, diepte 0) It’s a mix. Your body will adjust but you might look at footwear. Try one shift with one and then the other to see. I actually don’t really get sore until I sit down for a while after the shift and then get up.
[p8hoa86] (score 1, diepte 0) My feet get so sore and stiff after every shift it’s absolutely terrible.
[p8hr8rm] (score 1, diepte 0) Try different shoes, drink more water and you might have to do some light exercises. I noticed pain changed when I got different shoes and also worked on my posture. Also, my body doesn’t hurt as much when I drink water through out the day.
[p8ilpwu] (score 1, diepte 0) Get yourself some good shoes. I personally wear a pair of waiter shoes, that cost $300. But they are dress appropriate for FOH but also slip resistant.   
This is a lot of money, to spend on shoes, but believe me, you will feel the difference. 

New Balance makes a whole line of running shoes, that don’t look like they’re running shoes. Get a look at their website. You will see a lot of footwear that doesn’t make it to stores. They even have tactical boots, with the same support. TSA Agents are issued a pair yearly. 

Your feet change size, throughout the day. They are smallest in the morning and largest during late afternoon. Many busy professionals make the mistake of buying shoes during the early morning. They are often the first customer in, get something that fits quickly and get on with their day. 

Many people dismiss foot pain as their new shoes still breaking in. When in reality, they are wearing shoes that are not the right size for their feet.
[p8j0sl8] (score 1, diepte 0) You need good shoes
[p8lkrq0] (score 1, diepte 0) Compression socks are a life saver
[p8sn6oj] (score 1, diepte 0) You gotta break those shoes in, i got new shoes a week ago and mine are finally not feeling like daggers stabbing me mid shift. Also depends on the shoes mine are i think a little thinner which i had thin feet so i didn’t think it would affect me but here we are
[p9141pu] (score 1, diepte 0) What kind of shoes are you wearing and when were you last measured ?   I started going to higher-end store, got re-measured (I have very wide feet….hate ‘em), and spent twice as much as planned.    But worth every penny (ex: I had NB and went with Brooks)
[p9sg4f0] (score 1, diepte 0) Echoing that you need better shoes.

=== THREAD 1ubqiys ===
SUBREDDIT: r/bartenders
DATUM: 2026-06-21  SCORE: 18  REACTIES: 51
TITEL: Shoes
POST (source_id=post):
I am starting a new bartending job where I am required to wear ‘sexier’ shoes. I tried a pair of Dream Pairs platform heeled boots per the dress code and they were horrible, even with good insoles for my high arches added. The other bartenders and waitresses wear even cheaper Amazon brands and I cannot fathom how they don’t hurt them like they do me. I need something that will fit my dress code and not hurt the balls of my feet to the point of tears and make my toes go numb and cold (FU dream pairs). If anyone has any suggestions I would be so grateful.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[osy7s2w] (score 50, diepte 0) I think doc martens are sexy.
[osxzdpz] (score 41, diepte 0) Only a predator would think I look sexy limping around.
[osyogv6] (score 34, diepte 1) Not for free!  Not mine anyway.
[osyag2q] (score 25, diepte 0) Can people even see your feet??
[osz95cq] (score 17, diepte 0) Pleasers are made for working on your feet (they’re made for strippers) but you can get 5-6 inch ones too, they don’t have to be super tall
[osz0gt2] (score 12, diepte 0) I'm sorry do people not find crocs sexy?
[oszaqav] (score 12, diepte 0) I … hate this. I am getting older and struggling with sore feet because my bar is poorly designed with no mats. I think of how I used to wear flats and wince now
[osyx84b] (score 11, diepte 0) I have some dansko wedge booties that lace. Pretty sure they are non slip but I bought them 5-6 years ago.
[oszxmlc] (score 9, diepte 1) Came here to recommend pleasers or hella heels! I pole dance recreationally and can dance in them for hours. While I don't love standing/idle time in them, they're actually much more comfortable than you'd imagine.
[osyc9va] (score 8, diepte 1) Hot
[ot1mnc5] (score 7, diepte 2) I wear Doc Martin Chelsea boots behind the bar. I’ve always bought them slightly used on Poshmark or eBay. It’s worked out well for me.
[osyxrsn] (score 7, diepte 1) Also maybe the Sorel wedge boots are pretty comfy!
[ot174si] (score 6, diepte 1 OP) Exactly. It’s stupid to have such a strict footwear dress code when no one can even see them. I tried bringing this up and was brushed off
[ot1kc8s] (score 6, diepte 1) As someone who stripped for 6 years, bartending in these would be ridiculous
[ot16yt0] (score 5, diepte 1 OP) LOL true
[osy0v53] (score 5, diepte 0) Platform heeled boots specifically? Or other shoes OK too?
[ot17275] (score 5, diepte 2) I have had these for 10 years and they are still rockin. Need to have the soles redone.
[ot1bxl3] (score 5, diepte 0) Shoes For Crews has a huge selection of shoes that are non slip but look cute
[ot1cuyr] (score 4, diepte 2) Clarks has some mary jane style shoes. They are known for being comfy and they don't look too crazy different. I have also had good luck with naturalizer brand, although not the styles you have mentioned ( might have them though!)
[ot1czdc] (score 4, diepte 2) Theyre not great to work in unless they're pretty broken in
[ot16ess] (score 4, diepte 1 OP) I wish I could wear pleasers but the heels are too narrow. I would break my ankles standing on those mats made of rubber and holes they have behind the bar
[ot12p1f] (score 4, diepte 0) I have some cute leather heeled loafer like shoes that are clarks and I love them. Very comfortable and look nice. Got them for about $80 on Amazon a couple of years ago. My feet get sore very quickly in cheap shoes, and they never hurt in these. Here's the link for the specific shoes, but I love clarks in general. They do tend be fairly narrow, so could be problematic if you have wider feet. 
https://a.co/d/04lPiHMM
[ot1vk9f] (score 4, diepte 0) Also look at Blundstone. Harley Davidson are t what they used to be but some styles are still decent. Danner is another possibility but size up and be prepared for a brutal break in period. 

If you have a decent cobbler around, you may be able to take in a “normal” boot and get it resoled nonslip with something like Vibram soles. 

Orthotics are the other piece if not having numb feet. I really like power soles and Orthofeet but what you like is going to depend  on your stride, foot shape, and the shoe.
[ot16xj8] (score 3, diepte 1 OP) I’ve heard such mixed things about Doc’s. I looove the way they look but I’m nervous to spend $200 for them to only not work out
[ot2zm8q] (score 3, diepte 3) Same, Doc Marten Chelsea platforms only
[ot54c4k] (score 3, diepte 2) I’d recommend Solovair instead if you go that route. My understanding is that they’re made more like early Docs.
[ot05l22] (score 3, diepte 0) If they're the wrong shoes even in the slightest, they your back and legs will be in such pain.

So first make sure they're comfortable just as much as the look you want.
[ot2ahon] (score 3, diepte 1) I've been rocking blundstones for the last six months with no issues. Super comfortable and while not true non slip I'm only really slipping on the greasiest of floors.
[osycjdx] (score 2, diepte 0) Cole Haan’s are sexy AF and hella comfy.
[ot0gd29] (score 2, diepte 0) Go barefoot thats the sexiest option
[ot16pbl] (score 2, diepte 1 OP) Thank you!
[ot2j9vw] (score 2, diepte 0) I'm thinking of getting sketchers jammers! Nonslip and cute
[ot66yuk] (score 2, diepte 4) Ive had mine for a decade but theyre still intact. I wore them to work which was not level and I never rolled an ankle. They do take a minute to get used to the height. I also had at least 4 pairs I rotated through so maybe thats why they lasted longer. But as far as my feet went, these helped a lot. You can even put insoles in them. They dont come in half sizes and I'm a 6.5 so I always got a 7 and wore thick socks for comfort since noone cam see them anyway.
[ot2y55w] (score 2, diepte 0) I love docs, but I like goth sexy.
[ot3jwcq] (score 2, diepte 0) I wore the sketchers Go Walk Lite ballet flats for the past year and a half at work. Went through 2 pairs. Added quality insoles. They were cute. I switched to hideous Frankenstein hokas because I was fooled into thinking they'd be kinder on my feet. What a crock of shit. After just a couple of months I'm thinking about buying a new pair of the go walk lites again. My feet are absolutely dying in the $180 hokas.
[ot3m75i] (score 2, diepte 0) Obviously, Blundstones are popular, and for good reason! I’ve been wearing mine since December and they are literal perfection (I’m a wide foot, high arch girl). I am obsessed with these. https://www.llbean.com/llb/shop/503070?itemId=525176&attrValue\_0=Black&sku=1000256741&pla1=0&qs=3156259&gclsrc=aw.ds&gad\_source=1&gad\_campaignid=23904770304&gbraid=0AAAAADoqq1JWO6e2NolSi-LGSezb9sXmb&gclid=CjwKCAjwuuPRBhAnEiwA2Ji8evkRyyJ5A-fIeejGGgnfws8cBv7st7x0em1WscFL8Me9E0aZlHIa5RoCHzEQAvD\_BwE&originalProduct=130394
[ot9lwgt] (score 2, diepte 2) It looks like, according to reviews, that they fit true to size. I’ll have to go in store to try on.
[otabbib] (score 2, diepte 3) I should’ve said I haven’t tried the heeled boots, I have the regular and they are the best shoes I’ve worn in my 15 years bartending!
[ot16k3n] (score 1, diepte 1 OP) Mary Jane style is okay too but they want the boots ideally
[ot5cn0c] (score 1, diepte 3) The older boots are actually higher quality so this is a pro move
[ot17asn] (score 1, diepte 1 OP) I will look them up, thank you!
[oszv471] (score 1, diepte 1) Am I crazy or are their shoes sized differently somehow? On their website they all start at 9 and don't include half sizes but do say it's women's US sizing.
[ot2cd4r] (score 1, diepte 2) Yeah true I forgot about things like floor mats, my mind went to serving for some reason
[ot1gnqu] (score 1, diepte 0) I don’t have anything helpful to add except i was going to agree with the comment about Dr martens.  
I have worn them to bartend and while I love them, shit did my feet hurt. (they are not broken in)

BTW..I came into this chat expecting negativity of some sort from both male/ female bartenders in regard to dressing for look rather than comfort or function.

Instead I find what I assume are mostly women who have likely had to wear something for their job that was more about looking sexy than how you feel in it being as helpful and supportive as they can.

Is it because there are likely no men who commented after reading just the headline?

I’m going to keep further thoughts on this subject to myself.😁
[ot1gpm3] (score 1, diepte 0) I’m a stripper who occasionally bartends and most of us wear pleaser brand shoes. They are available in shorter heights (not all 6-8+inches). They are made to be safely and comfortably worn all night. Maybe look into some of them
[ot2slp9] (score 1, diepte 1 OP) I wish I could wear pleasers but the heels are too narrow, I would be tripping all night on the rubber bar mats that are covered in holes. I own a pair of pleasers and they are great, just not for bartending.
[ot2ku20] (score 1, diepte 0) Can you wear stack boots? I used to manage a bikini bar and  I could never figure out how girls just wore heels all day, I wore stack boots. They made me tall and since they were boots they were considered sexy enough even though the heel was like 1/2 inch.
[ot2sx4e] (score 1, diepte 1 OP) I don’t know what stack boots are. Are you talking about platform boots?
[ot2yu93] (score 1, diepte 2) Yes. Sorry, Ive always called them stacks. The Demonia brand ones are actually really comfortable.
[ot36z7b] (score 1, diepte 3 OP) I mentioned above that I had tried Dream Pairs platform boots (the reviews claimed that they were very comfortable) but they are so cheaply made and fall apart quickly. I’ve heard mixed reviews on Demonia’s. Have yours lasted a while?
[ot9731b] (score 1, diepte 6) Reddit doesn't like that share link from Google. 

We didn't remove your comment.
[ot97d53] (score 1, diepte 7) My apologies. I deleted the link
[ot97tzb] (score 1, diepte 8) Might as well cut/paste the comment, Reddit won't restore it.

https://preview.redd.it/ko6y5o509y8h1.jpeg?width=721&format=pjpg&auto=webp&s=1f9dd2ea714832e3c9e2320501c7932b9316e387
[ot6qvfk] (score 1, diepte 5 OP) Nice, thank you!
[ot3suj5] (score 1, diepte 1 OP) I wonder how they fit a narrow foot, thank you!
[otjshiv] (score 1, diepte 4 OP) Thank you!
[ou344k8] (score 1, diepte 0) Tall boot?

=== THREAD 1jmpn81 ===
SUBREDDIT: r/retailhell
DATUM: 2025-03-29  SCORE: 71  REACTIES: 51
TITEL: How can I address a customer's unbearable smelly feet?
POST (source_id=post):
I work in a second hand store. Customer service is advised to be cordial and well-mannered.

There's a customer that usually comes five to ten minutes before closing time, in his work outfit.

I understand he comes directly from work and that's why he's late and smelly. 

But DANG HIS FEET STINK. If he wanders a bit through the store the air become dense from his reeking feet. 

I hold my breath when I'm facing him and whenever I can I catch some unavoidable cheese stinking air.

It's the worst smell I've ever smelled and I worked as a vet tech.

How would you address this? Non confrontational, please. But I could use some laughs.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mkdi5no] (score 66, diepte 0) Are you sure it’s foot cheese you’re smelling, and not some other? 😮
[mkdims0] (score 33, diepte 1 OP) Aw come ooooon 🥲
[mkdkvzw] (score 31, diepte 1 OP) Spa workers didn't do me wrong
[mkdsl4h] (score 28, diepte 0) Legally speaking you do have a right to refuse service as long as you’re a privately owned business and it’s not discrimination. 
Customer hygiene can affect the business’ ability to operate if it possesses a health or safety risk (such as a contamination issue or the smell is making customers/associates nauseous or otherwise sick) or if it’s affecting sales (such as if the customer’s lack of hygiene is driving away other customers).

Broaching the subject to the customer can be incredibly dicey however. Something like bad foot odor could be simply resolved by switching to a different type of sock, for instance. Cotton and wool is significantly better at odor management than anything with polyester. Figure out a way to bring socks into a conversation and hint that he might need to make a switch. Barring that you can gently talk to him about he needs to maintain better hygiene if he wishes to shop at the store.
[mkdlsba] (score 23, diepte 1 OP) I can't work if I'm gagging.
[mkdlv7b] (score 23, diepte 0) I really don’t you can, mate.
[mkdqlth] (score 20, diepte 2) You should bring it up to your manager. You don't get paid enough to talk to customers like that.
[mkdiqyb] (score 17, diepte 2) 🤣🤣🤣 Sorry! Can’t imagine smelling feet that are in shoes, though!
[mkdj0ky] (score 16, diepte 3 OP) Lucky you've never experienced that. It smells so bad and so strongly that his whole self smells like his feet, and it expands beyond him.
[mkdko1n] (score 12, diepte 0) A coupon for a spa day maybe? Lol
[mke97kl] (score 12, diepte 1 OP) Thanks for the serious response. 

I don't think it's a socks or shoes problem though, it smells like fungal infestation. Like a medical one.

The guy is not a bad guy, a shy type of client, I don't mean to make him feel bad. But boy it's baaaad.

Maybe I could take him out of the store for a second and gently address the subject without making him feel guilty. Like I'm worried.
[mkdjael] (score 10, diepte 4) Oh I experienced all the others! It’s awful to have to deal with. At one store, we had a lovely shopper who reeked *so badly* someone would take out air freshener when she left.
[mkdz1fa] (score 10, diepte 3) Found the stinker!
[mkdjt11] (score 7, diepte 5 OP) It happens a lot here, I think second hand stores hold a different fauna. I mean, more condensed.

I know we go through the same hell nonetheless :')
[mkebh7u] (score 7, diepte 3) Quitting your job because a customer stinks is crazy
[mkdyxys] (score 7, diepte 2) You just have to deal, I know it's nasty. If you worked in a restaurant, you would have SOME recourse to say something, as people are eating. However, in a retail environment, the less said better. I have a few stinkers that come in weekly, and I have to air out the store after they leave. It sucks, but you really shouldn't say anything. He knows he stinks, he doesn't care.
[mke970v] (score 7, diepte 0) Buy Febreeze. In bulk.
[mkea4c4] (score 7, diepte 1 OP) We do have air freshener available. It's not enough. That's how bad it is.

Sometimes I crouch and I smell it right from the bottle so it kills my sense of smell for a bit.
[mkdk0v2] (score 6, diepte 6) Well you hang in there! Pop a strong mint in your mouth when you see him coming. It helps.
[mke9ox8] (score 6, diepte 1 OP) I deserve to work in an environment where I won't feel like vomiting. Thank you for your input.
[mkeceqy] (score 5, diepte 6) It was really sad. She was a kind older gal who was trying hard to take care of herself, but it became clear she couldn’t. She came in wearing pants soiled with feces twice 😞 Luckily, she got the help she needed and started using a wheelchair with a care giver. 

It was such an awkward situation, the smell was nothing I’ve ever experienced. Mildew, bad breath, rot, and poop. We all felt terrible for talking about her, but it was literally an eye watering odor.
[mkebfm9] (score 5, diepte 2) I tried everything to get rid of one fungus infection (stupid boots I couldn’t get different ones at all and factory workers have special things they need) tell him to soak them in tea tree oil and regular Listorine (the yellow mouthwash) a couple of weeks of that and spraying the boots with the same mix got rid of it.
[mkedebh] (score 5, diepte 2) Just be glad you are not an employee at a shoe store...
[mkeaqy6] (score 4, diepte 5) We had someone like this. The most rancid smell I have ever encountered, and for a while we didn't have any air freshener so we would have to endure it for 10+ minutes after she left. It was so bad one time that it lingered in the store for multiple days during which I would periodically smell it when she wasn't in the building and hadn't been that day, to my knowledge. She was okay as a person but there were clearly some issues and I haven't seen her in months so I can only hope that she is receiving care.
[mke9uud] (score 4, diepte 3 OP) "Quit then"! I didn't hear that since I had friends who didn't need to work for a living!
[mkfdnm9] (score 4, diepte 2) I think that's a good idea, to mention your concern regarding medical issues instead of just telling him he stank. It's a very delicate subject, it's hurtful even coming from close circles let alone a stranger. I suggest you ask ChatGPT for some idea on wording it.
[mkfi1we] (score 4, diepte 1) He’s coming in five-ten minutes before closing so it’s probably not affecting sales.
[mke8hx7] (score 4, diepte 1 OP) Afaik he works at a warehouse. At least it's a big place. His poor coworkers...
[mkeo3zh] (score 4, diepte 4) ewww
[mke1mvx] (score 3, diepte 7) Or use a mint roll on under your nose.
[mke1y1l] (score 3, diepte 8) I tried that! Unfortunately I have shit sensitive skin and it burned.
[mketk3a] (score 3, diepte 9) Oh dear. Maybe a different scent? Like lavender?
[mkg7ikr] (score 3, diepte 4) Imagine having to be the person who works with him. Be glad you're not there with him eight hours a day
[mkdij01] (score 3, diepte 0) ![gif](giphy|GPBttSAXE8AzwY0fJ7)

Like this.
[mkeoaq9] (score 3, diepte 3 OP) Thanks for the advice! I'll tell him.

Also, it's quite cheap and easy to get an anti fungal cream here.
[mkew3pl] (score 3, diepte 5 OP) Yeah I mean, I was venting here but I believe I'm an okay person, not an ass that's for sure.
[mkenufw] (score 3, diepte 3 OP) A friend of mine is a piercer and she has quite some stories about smelly bellybuttons.
[mkeu054] (score 2, diepte 10) Thank you, but I actually have to use unscented products on my face. When I was young, I had beautiful skin and it’s alarming how that has changed!
[mke9hn5] (score 2, diepte 3 OP) My manager had to deal with him once and he said "boy I feel like a 4 cheese pizza".

Now seriously it's been mentioned throughout all staff and I would prefer to be the one to tell him because I'll do it gently.
[mkdyxhi] (score 2, diepte 1) This is an extremely sensitive take. Like chill, she can tell the guy he smells like ass. It's not that serious 🤷

Also nobody was asking him to wash his feet lmao thats his problem to solve.
[mknhxnd] (score 2, diepte 2) American retail seems next level bad. Everyone is so unhappy? I wish I could pay you all to be able to leave.
[mknq12e] (score 2, diepte 3 OP) Lol. I'm a Spaniard.
[mkrip8y] (score 2, diepte 4) Damn. I’m Aussie and I’ve worked only in food retail but it was fine? Two bakeries, 2 delis and a café? Everyone was just normal?
[mkrm7i1] (score 2, diepte 5 OP) I'm glad you had a good experience! Maybe it's thrift store fauna, and I've only worked in these kinds of businesses. Possibly one of the worst kinds of customers.

Also you reminded me of one of my favorite jokes, sorry if you've seen it a thousand times before:

https://preview.redd.it/8nktrut8u3se1.jpeg?width=640&format=pjpg&auto=webp&s=1cc441ff46f408db841a4a0d0d2335d93f5dcc94
[mkeqtl9] (score 2, diepte 4) Exactly. I’d rather you try to help him than be an ass. It’s really really embarrassing having this problem. So hard to get rid of sometimes too. I hope it helps him.
[mkgjj41] (score 2, diepte 6) I believe that sweetheart vents help just tidbit for you and dude so hopefully he will get better. It hurts so bad walking sometimes with some types.
[mkfzufq] (score 2, diepte 3 OP) I've GPT'd this but I was looking for a human point of view!
[mke4opy] (score 2, diepte 0) Does he perhaps work in a cheese factory?
[mkek7u4] (score 2, diepte 2) Spray it around the areas he has been walking. He’ll get the point quick smart that it’s him causing it. Hopefully it’s the wake up call to him to take care of his hygiene
[mkenmub] (score 2, diepte 3 OP) I've been told that my coworkers spray it around him sometimes. One coworker once walked into the area he was in saying out loud "it smells so bad in here!! Open the door please". 

That's not the approach I'd like to take. But as you mentioned wake up calls... Yeah, that's been done.
[mkrjyrw] (score 1, diepte 4) Damn. I’m Aussie and I’ve worked only in food retail but it was fine? Two bakeries, 2 delis and a café? Everyone was just normal?
[mks06wv] (score 1, diepte 6) You know what, you could be right. Ha I’ve never seen it! Are we meant to be laid back and chill or stupid? Haha
[mki5w1l] (score 1, diepte 0) ![gif](giphy|p6B0b835d0PkFVlLM1)
[mkjj1i9] (score 1, diepte 0) There’s this one guy that comes in my work and he doesn’t smell great. I know he’s homeless so I don’t wanna be mean. He’s nice and he always has the right money to pay for his stuff. Unlike other homeless people they come in twice a day and always ask us to front them like we didn’t say no the first million times. You came in two hours ago and I said no what makes you think I’ll say yes a few hours later ? No you don’t get it. Then he’ll go next door and annoy the vape shop people for the change it’s so annoying
[mkjku5m] (score 1, diepte 1 OP) I too get homeless people, they smell better than this guy (and they smell bad too, but it's understandable).
[mkmaj89] (score 1, diepte 0) whenever customers or coworkers stink, i just breathe from my mouth instead of my nose.
[mknq8qt] (score 1, diepte 1 OP) Yeah so I can taste the cheeeeeseeeee
[mlbnzvb] (score 1, diepte 0) Buy a febreeze can and casually spray it around the store without making direct eye contact with him. Pretend that you don't know the source of the smell. Talk to your coworkers about the smell like "Hey, do you know where that smell is coming from? Is it one of our fixtures? Etc." Do this every time he comes in and hopefully he'll get the message.
[mkdlg0u] (score -19, diepte 0) You cannot address a customer’s smell. Wtf!!!
[mkdoyzs] (score -19, diepte 0) You’re trying to figure out how to ask this random man to wash his feet before entering your store. There’s no way to do that politely. You’re in the wrong. People use this sub to shame customers clothing and body odors and ask how to fix it. You can’t. They’re people existing and they don’t owe you anything.
[mkdn2of] (score -28, diepte 2) Quit then, it’s not the correct environment. You’re not entitled to tell shoppers how to dress or smell.

