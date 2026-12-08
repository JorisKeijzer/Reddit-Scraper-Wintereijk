# Label-batch batch_0245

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
Schrijf het resultaat naar `batch_0245.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1m8h7qt, 1gpwol7, 1o8trtm, 10wk0nz, 72g6n4).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1m8h7qt ===
SUBREDDIT: r/Costco
DATUM: 2025-07-24  SCORE: 835  REACTIES: 46
TITEL: My tomato plants from Costco are 6 feet tall. The basil is around 3 feet tall.
POST (source_id=post):
Celebration and Better Boys. Never had better production. Given tomatoes to friends, family, neighbors and strangers from Facebook. Also mowed down the basil to make pesto and to give away. Unbelievable.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n4zdbi7] (score 45, diepte 1 OP) On 5/1 and we planted them within a couple of days of that.

https://preview.redd.it/jl27s3vgbwef1.jpeg?width=1179&format=pjpg&auto=webp&s=b83c5837dfa769435edbd8f6929206fb869065ac
[n4zhh02] (score 42, diepte 0) I have cucumbers that would make an adult film star shriek.
[n4zc1qj] (score 35, diepte 0) When did you purchase the plants?
[n4z9qm9] (score 16, diepte 0) Can I borrow some basil?
[n50didl] (score 15, diepte 1) Yeah however, the thing with big cucumbers is that they tend to get bitter and or super seedy.
[n4zjswa] (score 14, diepte 0) Even the plants you grow come in bulk
[n50mwgr] (score 13, diepte 2) once tomatoes get going they REALLY get going
[n50ooy5] (score 11, diepte 0) My neighbors growing tomatoes behind a tall fence, and I noticed through the crack in the cement all of a sudden I have a tomato plant, I’ve been watering it and it now has a little small tomatoes on it. I’ve never grow a vegetable plant in my life.. I might be inspired to have a garden next year.
[n4zddjo] (score 10, diepte 1 OP) Just chicken wire.
[n508vfo] (score 10, diepte 2) There’s no way they’re going to return the basil. Last year I let them borrow some water…./s
[n4zl7x6] (score 9, diepte 2) You can probably make it into an electrical one with a car battery if you’d like
[n4zd75j] (score 8, diepte 1 OP) Yes!!
[n50u7pq] (score 8, diepte 2) You have excellent soil!
[n4zgpbp] (score 8, diepte 0) You'd get more fruit if you pruned that tomato plant more appropriately. That much green growth is just wasted energy the plant could have used to produce more fruit.
[n51k01a] (score 8, diepte 1) sir, this is a costco's food court
[n4z90eb] (score 7, diepte 0) Is that an electric fence?
[n4zfqbu] (score 7, diepte 2) Thanks!
[n4zfm5r] (score 7, diepte 0) Do animals eat the basil? I have a small plant in my kitchen window, but it isn’t thriving. I’d love to plant it, but I worry about raccoons, possums, birds, etc.
[n4zo6fa] (score 5, diepte 1 OP) Have not had a problem with animals or bugs on the basil at all.
[n51z4d6] (score 5, diepte 2) Plant some pineapple nearby
[n52csp3] (score 5, diepte 1) Sounds like a squirrel may have dropped some seeds there and replanted. People also talk about their compost piles similarly having "volunteer" tomatoes (and pumpkins, etc.) popping up due to putting those veggies in and the seeds taking off.
[n536l3y] (score 5, diepte 1) For high school (Decades ago) we had to grow cherry tomato plants, one set was treated with some kind of solution and the other was natural. The treated one grew so much better and at the end of the biology class we got to take them home. I planted them in the backyard and the cherry tomatoes that fell into the soil left seeds that would regrow the next season. They kept replanting themselves year after year. I had to move eventually but it was probably 7+ years where it did that. Free cherry tomatoes each summer.
[n4zoaqh] (score 4, diepte 2) Nice, thanks
[n4zpj91] (score 3, diepte 1) 🤣
[n53qxtq] (score 3, diepte 3) Its a mystery =)
[n4zpfhf] (score 3, diepte 0) We picked up the juiciest sweetest tomatoes from Costco. The best I tell ya!
[n4zraft] (score 2, diepte 0) Costco really does it all, huh? I got tomato plants from a local greenhouse and they aren’t producing. What I wouldn’t give to have these bad boys.
[n4zx1y1] (score 2, diepte 0) Please make gaspacio (that cold tomato soup) with these. 


My absolute favorite thing to make with garden veggies.
[n50o6c2] (score 2, diepte 0) Impressive for sure!
[n546bia] (score 2, diepte 2) That’s very sound logic… I’ve been taking care and guarding over this plant. I’m surprised how big it’s gotten just through a 1/4 inch crack.
[n546mpx] (score 2, diepte 2) Great story… I believe these are cherry tomatoes.
[n50zdq0] (score 2, diepte 0) They look awesome!

My neighborhood has an HOA so I can't use my yard to garden the way you have it set up in the 4th pic. It's really sad. My garden is all the way in the back of the backyard and doesn't get great sun because there are giant trees right next to it.
[n532al2] (score 2, diepte 1 OP) I’m in a historic district but they kind of leave our backyards alone. It’s more about the street facing parts of the house.

I need to get out and weed, but it’s been so hot and humid here (St. Louis) that I’m not terribly motivated to work for more than a few minutes at a time out there. We usually have a more aesthetically pleasing garden.
[n55mk4e] (score 2, diepte 0) >The basil is around 3 feet 

PESTO for days :o)
[n55mp9h] (score 2, diepte 1 OP) https://preview.redd.it/8u6x03u243ff1.jpeg?width=3024&format=pjpg&auto=webp&s=0135defd76d900e9b230cf41c712222ed13bef93

I’ve already started batching it up!
[n55necz] (score 2, diepte 2) Can I come over if I bring a nice bottle of oak-y Chardonnay?


;)

j/k glad you're having a great harvest
[n4z7zl2] (score 1, diepte 0) Posts that do not follow r/Costco subreddit rules **MAY** be subject to removal. 

**Reminder: No vague non-descriptive post titles or availability questions.**

When applicable, please make sure that you're using a descriptive post title with product name(s) and/or exact question mentioned as it yields better subreddit search results. 

**Including item number, price, and approximate location or region where found is also helpful since product availability can vary.**


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Costco) if you have any questions or concerns.*
[n53j9ve] (score 1, diepte 2) I'm not certain whether or not you're being euphemistic.
[n55rh19] (score 1, diepte 3 OP) What I really need is some good bread for slathering purposes! Grab a loaf and head over!

=== THREAD 1gpwol7 ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-11-12  SCORE: 32  REACTIES: 46
TITEL: Feet are killing me everyday
POST (source_id=post):
Anybody have any recommendations of the perfect footware or insoles you use? Anybody find a shoe that got rid of the agonizing pain in your feet your whole shift? Feels like im being tortured throughout the day because of the pain lol

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lwtjgsu] (score 10, diepte 0) Compression socks, new shoes… which ones do you have? I get the Reebok flexweave and have no problems. And they’re very lightweight. There’s a multitude of insoles available at Walmart too, fairly cheap. Amazon has some but they don’t have the best reviews.
[lwv1ij5] (score 6, diepte 3) ^ this. 

Literally Amazon tells you so many times in emails, start up, managers say it, you get emails and notifications about it. Literally there's no excuse to not have whatever shoes you want and insoles. They will absolutely make sure you have what you need. Learning to walk in work shoes and how to stand, is on you though. You gotta walk heel to toe and stand up straighter otherwise you're going to kill your entire body. So many people walk on the fronts of their feet and then they put those work shoes on and you can't walk like that, the shoe prevents it and will cause enormous pain if you force it. 


My tip is to wear really comfy and padded socks(socks are more important than the insoles!) Way more important! Get good socks! Double them up if you have to! Socks, insoles if you need them, the right shoes, and making sure you walk heel to toe.
[lwtknps] (score 6, diepte 1) the fuck they are, espically for 60 dollar insoles. Go to walmart in the pharmacy and get the Dr. scholls inserts
[lwto0vw] (score 6, diepte 0) I use the Reebok Flexagon 3.0s, the green Protalus insoles, and socks from the Redwing boot store. Been using that combo for a year now.
[lwtle88] (score 5, diepte 0) I am diabetic with extra wide feet. I had to order these. They are super light weight and so much extra foot room. I also paired them with the Dr. Scholls work insoles for like 13 bucks.

  
[https://www.amazon.com/FitVille-Steel-Composite-Puncture-X-Wide/dp/B0CFZVFMB7/ref=sr\_1\_1\_sspa?crid=1PAHQBL9ME8GH&dib=eyJ2IjoiMSJ9.JXITEjGpc3RTxTh51ROaOhRC\_LHxpfhT0MJ5yoxeNEIZd3VnP591iFdgzyqratxXAIChUYU-ike700EP0IZnkM\_s1s\_FYhBmQrdCZMa03rmM9GmeWyrkKmGwgXoZ\_xZIb1rvAViMYEQv-830PeBmPP3Q3ZaF-4VARDlaEy1ba8NEkavtEexlBvNNa1iQlmE5FbPsEeiAye5n458BKIfntB2Mm9G1UgE4MuYQhDezhA08bWQfgltPvFtrllHrGTzqH7vjTkvRasoNiJ2zhQvcavxrmi61JaWn4ePzDappHEs.1OCAP\_O3GdLXuCDBikdXddwgMXzxjCVjQ9t9l7qY9bc&dib\_tag=se&keywords=fitville+extra+wide+work+shoes+for+men+composite+steel+toe&qid=1731450019&sprefix=fitville+shoes+for+men+extra+wide+compo%2Caps%2C169&sr=8-1-spons&sp\_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1](https://www.amazon.com/FitVille-Steel-Composite-Puncture-X-Wide/dp/B0CFZVFMB7/ref=sr_1_1_sspa?crid=1PAHQBL9ME8GH&dib=eyJ2IjoiMSJ9.JXITEjGpc3RTxTh51ROaOhRC_LHxpfhT0MJ5yoxeNEIZd3VnP591iFdgzyqratxXAIChUYU-ike700EP0IZnkM_s1s_FYhBmQrdCZMa03rmM9GmeWyrkKmGwgXoZ_xZIb1rvAViMYEQv-830PeBmPP3Q3ZaF-4VARDlaEy1ba8NEkavtEexlBvNNa1iQlmE5FbPsEeiAye5n458BKIfntB2Mm9G1UgE4MuYQhDezhA08bWQfgltPvFtrllHrGTzqH7vjTkvRasoNiJ2zhQvcavxrmi61JaWn4ePzDappHEs.1OCAP_O3GdLXuCDBikdXddwgMXzxjCVjQ9t9l7qY9bc&dib_tag=se&keywords=fitville+extra+wide+work+shoes+for+men+composite+steel+toe&qid=1731450019&sprefix=fitville+shoes+for+men+extra+wide+compo%2Caps%2C169&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)
[lwtju3i] (score 4, diepte 1) I just got those last week I really like them but they make my shoes really tight I wish I went half a size up. The stock insoles are killing me though. I really don't want to pay out of pocket for a half size up.
[lwtilsz] (score 3, diepte 0) Amazon workers get some free inserts, Protalus. It's the Protalus Work Credit. They're like $64 but we got them for free. They're quite comfortable
[lwv0meu] (score 3, diepte 2) go to safety and let them know they will get you a half size up zappos is pretty good on returns for amazon work shoes 👍
[lwuphoj] (score 3, diepte 2) I agree with you about Dr. Scholls.
[lwtjjyz] (score 3, diepte 1) You can return your current shoes and get a new pair free of charge
[lwu8usa] (score 3, diepte 2) these are composite toe, i refuse to get steel toe. there is no need for them.
[lwu10rv] (score 3, diepte 0) Compression socks helped me immensely. Never used them in my life until Amazon.
[lwu6nun] (score 3, diepte 0) https://preview.redd.it/ls4pmkkwbk0e1.jpeg?width=854&format=pjpg&auto=webp&s=fd00195689bd4c10b94c3e50442bdddde80292a4

These Zappos shoes are 🤌. So far these are my favorite of all the zappos ive tried because theyre soft on your feet due to the thick sole of the shoe. Also really liked the soft, snug interior ankle support and the extra height it gives you.
[lwufcot] (score 3, diepte 0) I personally have been through like 5  pairs of safety shoes in 3 years. What I have learned is… always go up in size.  A half a size even a full size to accommodate for all of the swelling that is going to happen when you were on your feet for 10 or 12 hours 50 hours a week. also if your feet are even a little wide… GET A wIDe shoe. Check with safety at your site they might have insoles they can give you. Also this works for me sometimes if my feet are really bothering me… loosen your shoelaces a little bit. Make sure they’re not tied so tightly that they’re constricting the blood flow to your feet. And this is just my own personal observation. I’ve had the timberlands., Doc Martin, skechers, a pair from walmart. the best pair I have found are the keen utility. I had the shoe first, but then switch to the boot.
[lwthrmo] (score 2, diepte 0) I got Dr. Scholls work inserts, make sure you rest your feet in some Epson salt if you can. If you get new shoes, it takes a minute to break em in as your work, you can try to manually break em but yeah
[lww8e6q] (score 2, diepte 3) I didn't even know that was an option. Will definitely be going to safety
[lwwt8cd] (score 2, diepte 1) I wish I could get new insoles. I have to get them custom made for me because my feet are as flat as a board.
[lwxkfvm] (score 2, diepte 1) Yes they're the best.  I'm not here for style.  I'm here to work and be comfortable.
[lwu8jb1] (score 2, diepte 1) Are they composite or steel toe? We were told there's a ban on the steel toe in NA Amazon's now.  They're even giving people that got steel toe a new credit. But I need something extra wide so bad.
[lwtmqjc] (score 2, diepte 0) If you want to solve this you need to get a brannock device and find out your actual foot size.  Ball to heel is  important.   I found out I needed a larger shoe

https://brannock.com/pages/instructions-fitting-tips

Then you need to find out what type of arch you have and buy the appropriate insole.  I recommend from superfeet 


https://heelthatpain.com/foot-arch-type-test/?srsltid=AfmBOooxVu22vXr7aXqj_J0rmeChC7oUBnL6rYlMbOS71LT4Ujy2MPyC

I've tried all kinds of shoes and inserts but the above info is what finally helped.
[lwtyx8i] (score 2, diepte 0) My feet feel great every day.

Shoe: Thorogood Crosstrex Mid Waterproof Comp Toe. These are so good I've gotten a (free) pair every 6 months for 2 years now. They last way longer than that though.

Insoles: Megacomofort Personal Anti-fatigue Mat. Much better than the decent insoles that came with the above shoes, and imo much better than the free Protalus we got.

Compression socks.

I also used to do Epsom Salt foot baths sometimes but my feet adjusted and it's no longer necessary... well, was never really 'necessary' it was more of a proactive measure. Your mileage may vary.
[lwu6h89] (score 2, diepte 0) I wear diabetic socks cause they're extra insulated. It helps for me.
[lwu6ull] (score 2, diepte 0) The prolatus are junk soles get Chelsea boots I have Chelsea boots from dockers they look like work boots and are comfy
[lwudxjn] (score 2, diepte 0) I alternate between keens and new balance shoes , I have plantar fasciitis in my right foot and the only Insole I've found that works for me is the Pinnacle Maxx.
[lwusmpk] (score 2, diepte 0) I’ve had calluses on my left foot, due to standing on concrete floors. If you cannot take the pain, please call a Podiatrist & make an appt. Get foot x-ray done, if needed. My foot doctor said I had a bone spur & had surgery done on left foot. I’m out for 6 weeks on medical leave. Do not depend on Wellness Center to heal your pain. They are not medical doctors!
[lwtgbg3] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[lwtje7n] (score 1, diepte 0) Soak your feet in an epsom salt after work. Massage and just make sure to take care of them after work and on your time off.

They will toughen up eventually but I will say they won’t fully be used to it. Any rigorous activity is going to put stress on your body. 

But other than that I got the insoles they offered, and they work pretty good for me.
[lwx6ly2] (score 1, diepte 2) Amazons insurance covers that
[lwu8z0s] (score 1, diepte 3) It mentioned both so I wanted to be sure! Definitely ordering these on Friday!
[lwuklog] (score 1, diepte 0) This time around I got the Carolina Aligns. They are super squishy and you feel like you're on springs, which took a bit to get used to. But only mild discomfort from them, which is a miracle since I have plantar fasciitis in both feet.
[lwukqxv] (score 1, diepte 0) Bro, I swear I always had foot pain even with those zappos insole but buy the valsole heavy duty from Amazon. When I work 60 hours a week, absolutely no pain.
[lwv5ggo] (score 1, diepte 0) Look into airwalks by far the best work shoe I've found. Make sure to get the wide version if you need it. When I had a bad pair of shoes my feet always hurt with these I don't feel a thing.
[lwvdni6] (score 1, diepte 0) https://preview.redd.it/fv9nva3znl0e1.jpeg?width=1125&format=pjpg&auto=webp&s=3ebb001c143adea0f9c46c1f2d620c335fa88f5e

I’ve tried a lot of shoes from Zappos and my feet was in pain  , and I got these, the most comfortable from all the shoes I tried, u can get these on ur Zappos shoes approved credit too!!
[lwvecc2] (score 1, diepte 0) Get it checked out. I had nasty foot pain, thought it was the shoes and it turned out i had a heel spur.
[lwvgxse] (score 1, diepte 0) They dig into my ankles but it’s getting better. My feet pain is completely gone and I haven’t tried the insoles Amazon covers yet. My last pair (Timberlands) had me limping at the end of the day.  https://www.zappos.com/p/womens-avenger-work-boots-north-haven-sting-ct-purple-pink/product/9795906/color/16169?utm_source=google&utm_medium=pla_g&utm_campaign=21788194469&utm_term=_o_55699936&utm_content=_g_167265110134_w_pla-2376586426532_l_Cj0KCQiAlsy5BhDeARIsABRc6ZtFHYdWGuSJ21UCrmJqhAONd5W5l5fFLnqhD2WCrhHM7vek78yMZ9gaAp-XEALw_wcB&gbraid=0AAAAADnIwa9l7bo66XT5FCyYdSUNVyE-a&gclid=Cj0KCQiAlsy5BhDeARIsABRc6ZtFHYdWGuSJ21UCrmJqhAONd5W5l5fFLnqhD2WCrhHM7vek78yMZ9gaAp-XEALw_wcB
[lwvjae1] (score 1, diepte 0) Get one of those ball massagers for your feet. Should be a half size to full size too big to allow your toes to properly splay while walking. Insoles help a lot. Use ice on your feet after and take some Ibuprofen. Also get some lotion and rub the bottom of your feet down really good. Compression socks work only so much. But anything is better than nothing. I'm prone to Planters Fasciitis so these things have helped me.
[lwvjzlb] (score 1, diepte 0) As far as insoles go, spend the extra few bucks and at least get the Dr Scholls brand.
[lwvtvxy] (score 1, diepte 0) Keens. Get them in wide and 1 full size UP. *Dr. Scholls Float On Air insoles are 👌🏽
[lww05jt] (score 1, diepte 0) A lot of people have already mentioned them, but compression socks! And akusoli insoles.
[lww6hcg] (score 1, diepte 0) Ibuprofen with acetaminophen
[lww7ye2] (score 1, diepte 0) If you are already skinnier this obvi won’t help, but if you have extra fat - lose weight. I lost 30 pounds and the difference it made on my foot pain after long days at Amazon is night and day
[lwxa25h] (score 1, diepte 0) They are all painful for me  but I found that buying the safety shoes one size bigger and wide width takes a lot of the pain away.
[lx6znd1] (score 1, diepte 0) I got Redwings. Yes they're expensive as fuck but worth it if you're going to be on your feet this much
[me97wbl] (score 1, diepte 0) Well, Usually, superfeet OTC insoles might just work for most people. But for my flat feet in safety shoes, I ended up trying some AFFORDABLE custom insoles around $80?: fitmyfeet, sprinsole, sooley, etc, which works just as good as those from clinics, providing firm and comfortable arch support to reduce my foot pain after all day walking in warehouse.
[lwuqw60] (score 0, diepte 2) It sucks paying for another pair, but it's absolutely worth it.
[lwtundh] (score 0, diepte 0) I use diabetic socks and wear the Timberland Pros. My feet aren't as miserable as when I used sketchers.
[lwut455] (score 0, diepte 0) Justin cowboy boots. They offer a lot support. I wear them on my days off. Very comfortable once you break them in.

=== THREAD 1o8trtm ===
SUBREDDIT: r/AmazonFC
DATUM: 2025-10-17  SCORE: 45  REACTIES: 46
TITEL: Easiest job…if you don’t love your feet
POST (source_id=post):
So yesterday was my first day and we just had that class or whatever. And today they were putting people in their jobs and I got pick. I was freaking out so bad but the first like 4 hours went well! And then my feet started to hurt and now i’m 8 hours into my shift and i’m ready to go LOL. They hurt so bad I might chop them off but this job is genuinely so easy when you get used to it 🥹🥹🤞🏾 (i’m just ignoring the fact that the robots left when I still had items in my hand)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[njxh3u5] (score 31, diepte 0) The job is stupid easy, but yes your feet hurt like hell in the beginning. I know it may sound like bs to hear but it really does get easier in a few weeks once you break those shoes in. People say “oh you’ll get used to the pain”, but no after 10.5 hours my feet don’t hurt anymore at all. It’s all about breaking those shoes in and getting good insoles help as well. I want new shoes so I can alternate them throughout the week but scared about the pain that comes with new shoes.
[njxm056] (score 11, diepte 0) Be careful with that last part because for quality reasons you want to try to do one piece flow, and I’m assuming you have FIDO and were trained on how the robots will leave after you’ve scanned your last item from that pod. You’ll get dinged for “amnesty last touched” meaning you were the person who last touched a bin before something fell out or you took out items you weren’t supposed to, which could escalate to a writeup depending on how many it is, but will probably just be a verbal talking to especially when you are new.
[njxiz5m] (score 9, diepte 2) I tried a few and finally settled on Dr Scholls men’s plantar fasciitis insoles. I don’t have PF, and I’m a woman, but they are the most comfortable for me.
[njxmr4m] (score 5, diepte 0) Amazon is my side gig but collectively i work 60+ hrs on my feet, you will get use to it. I have 15-20 different pairs of safety boots and shoes....I find the Reebok athletic shoe style to be most comfortable. Definitely get some insoles, the one through zappos is actually pretty good but can't go wrong with Dr scholls. 


What people seem to forget is wearing some quality socks for when you are working. Extra cushioning, arch support, reinforced heel and toe, breathable moisture wicking etc. Couldn't tell you the brand I have but I know they make a difference.

Buy some. Thank me later.
[njxxasx] (score 4, diepte 0) Later in life you dont need your feet, you will just be upgraded to a wheel hair. 

https://preview.redd.it/k24rvqft0nvf1.png?width=982&format=png&auto=webp&s=ea5ef8503b3fd97ed77e204067e64cc2c4677c02
[njyicrk] (score 4, diepte 0) You’re in a robotic building and your feet hurt picking? Try a legacy building where you have to walk aisles and aisles to every pick 😅🤣
[njxhmzd] (score 3, diepte 1 OP) Are there any insoles you recommend? My site provides them when you order your shoes but they haven’t came in so idk how comfortable they’ll be.
[njxxmvr] (score 3, diepte 2) I've tried so many insoles and none of them really help. I've heard custom insoles are best because they are molded for your feet. I was thinking about trying them but haven'tgone for it yet. I've been using thick memory foam ones from Walmart in all my shoes they are alright.
[nk0u8j1] (score 3, diepte 3) What stopped mine from hurting was I went to a wider shoe and a half size bigger in the work shoes. Then I ordered those timberland  pros, and now my feet are perfect. Good luck.
[njy8yab] (score 3, diepte 0) Repost how easy it is after working there for 5 years
[njze7gg] (score 3, diepte 1) Tell me about it. I'm walking close to 20 miles some days
[njzp9wy] (score 3, diepte 2) Yea I’ve been there, these robotic buildings have it made. I’ve worked in both types yet prefer the legacy buildings just because I don’t like being stuck at stations.
[njypbma] (score 2, diepte 2) I have extra wide feet so I'm stuck with the Dr Scholl's fat guy insoles.

They're pretty comfy aside from nuking your shoes airflow and making my feet sweatier.
[njyqpm2] (score 2, diepte 2) 7 bucks and they work wonders night and day difference, and if you pair them up with compression socks even better 

https://a.co/d/9AQ4xA9
[nk0d69c] (score 2, diepte 2) Ugg ones are really good as well !
[njzln35] (score 2, diepte 1) Rotating shoes makes a huge difference for me. They last longer because they can dry out completely after wearing and my feet don't hurt.
[njzm1jm] (score 2, diepte 2) This too for sure
[nk0tbze] (score 2, diepte 1) Boggs are a great choice too
[njxp32o] (score 2, diepte 0) Or back!
[njycv3g] (score 2, diepte 0) Compression socks help. I've used some that are from Amazon and they weren't a name brand just some my sister in law had cause she's an RN. Should look into them.
[nk4p4c8] (score 2, diepte 1 OP) Tbh if I had music i’d do that since i’m not in one place, and I enjoy walking :DD but the robots are definitely easier
[njyk9np] (score 2, diepte 0) 6 weeks and you'll be fine. Good shoes and insoles are literally a game changer.
[njyna74] (score 2, diepte 0) Honestly if the first day was physically strenuous to you in any way it's too early to consider it the easiest job
[njysbug] (score 2, diepte 0) Copy/paste of what I wrote the other day on managing foot pain;

I've found just arch inserts work best for me, like the link below. I use these in all my shoes with the size being dependent on the shoe. But #2 is the one I use must frequently; the second smallest, 1 being smallest.

I've found, especially with safety boots with a protective cup, full insoles push the whole foot up, causing the arch to be less effective and also pushing the front of my foot, at it's widest part, up into the cup, causing another pain point. That will be shoe and foot dependent, of course.

[https://www.amazon.com/dp/B001E6OS9S?ref\_=ppx\_hzsearch\_conn\_dt\_b\_fed\_asin\_title\_1&th=1&psc=1](https://www.amazon.com/dp/B001E6OS9S?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1&th=1&psc=1)

I also use these heel pads/lifts. They come apart if you feel it's too thick. Lifting the heel helps put more of our weight on the front of the foot.

[https://www.amazon.com/dp/B01DL7FDGY?ref\_=ppx\_hzsearch\_conn\_dt\_b\_fed\_asin\_title\_2&th=1](https://www.amazon.com/dp/B01DL7FDGY?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1)

Before I bought the Pedags I would make arches by hand, using paper towels and packing tape. I'd just fold paper towels into a flattened rectangle about 3" by 2" then wrap in tape. So try that if you're curious. They are irritating at first, until they form to your arch and pack down a bit.

A lot of foot, ankle, knee and hip pain comes from a lack of arch support. Most heel pain does. People think they need heel padding when they really need arch support, as it's the tendon pulling on the heel as it stretches when your foot is flattening too much.
[njz2xas] (score 2, diepte 0) Yes, working 1/4 of what they'll ask of you later. Trust me it gets worse after first week.
[njzg04l] (score 2, diepte 0) Man I just recovered from a grade 2 Achilles sprain from July during pick for two straight weeks lol..

The best thing to do is get insoles and walk around (if you’re on OP then rest on breaks)
[njznwpi] (score 2, diepte 0) Freeze 2 water bottles and roll your feet on them after work for a while. It helps a bit, but there’s no real cure for being on your feet for 10+ hours
[nk0d0rz] (score 2, diepte 0) Been trying to get back onto Amazon . Finally back after a year .
[nk0p5vu] (score 2, diepte 0) Easiest job ever. Can’t really complain considering all they give you for doing a job anybody can do.
[nk1icpk] (score 2, diepte 0) My boyfriend just used his 10 hours on his third day, bc his body hurt so bad. I did the same thing my first week a year ago, lmao. But u get used to it asf
[nk1ig2e] (score 2, diepte 1) 10 hr of free upt*
[nk1n87p] (score 2, diepte 0) It’s really just the beginning, wear double socks it helped me a ton. My feet don’t hurt anymore 3 months in.
[njxgnn3] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[nk4o7sv] (score 1, diepte 1 OP) Yeah, No one’s really came to me about it but I know i’ve made some more mistakes already..the most common for me is scanning an Item when the tote should be changed so the product I scanned is in the full tote when It should be in a new one. But i’ve been getting better, and even gotten a few compliments! But i’ll definitely be more aware of that kind of stuff. I’m just scared i’ll drop something on the floor and can’t get it😥
[nk6i3ub] (score 1, diepte 2) It’s fine. If something drops on the floor just create an andon from the screen on the station. You’ll have an AFM pass by when available to pick it up. OM here👋
[nk4ole4] (score 1, diepte 1 OP) Can I get a metal cauldron and yosemite hammer instead? Maybe even a tree I need to get over🤔
[njzpf4i] (score 1, diepte 1) Exactly
[nk4ouds] (score 1, diepte 1 OP) boyyyy I am not staying there for 5 years..2 years tops so I have a year of free prime

https://preview.redd.it/1cz9p7lg4vvf1.jpeg?width=720&format=pjpg&auto=webp&s=357534ea2cf87fde2a68f800ef2f66c17786492c
[nk4oxoo] (score 1, diepte 1 OP) i’m just grabbing and scanning..that’s very easy. Which is why I said it was easy lol
[nk5f1wa] (score 1, diepte 2) It's a simple job, yes, but you were "ready to go home" 8 hours into a 10 hour shift because your feet hurt. ANY physical complaints on the first day is definitely too early to consider it the easiest job. Besides that rates aren't a factor the first few weeks. Personally I'd say it is what it is, but you gotta do it at least a month to accurately determine if it's an easy job
[nk4p76o] (score 1, diepte 1 OP) TYSMMM
[njyynd9] (score 1, diepte 0) That’s why I love other peoples feet 😜
[nk4p7zl] (score 1, diepte 1 OP) https://preview.redd.it/zqhpuf735vvf1.jpeg?width=1179&format=pjpg&auto=webp&s=67d43ed11c91dadda70e6674b79ec8332bdfa00a
[nk4pd1s] (score 1, diepte 1 OP) u lyin..

https://preview.redd.it/wzq15v185vvf1.jpeg?width=480&format=pjpg&auto=webp&s=7569a841dd1e9049a39f7f66d9de81ca848ac771
[nk4ph0q] (score 1, diepte 1 OP) YAYY CONGRATS
[nk4pn3s] (score 1, diepte 1 OP) I did two days and decided I was gonna use those hours..now I have four days to contemplate life..
[nk4pr4w] (score 1, diepte 1 OP) I wore double socks today and I think it was even worse, it constricted my toes..but i’m planning on looking into some compression socks so I won’t have to do that again
[nkbggcz] (score 1, diepte 0) Next time you get shoes go half a size up!! It makes such a difference!! Also if you have other shoes I’d switch the insoles if you could. Walmart sells like $50 dr scholl ones that are supposed to be custom for your feet (there’s a quiz you take) and my bfs dad uses them for his welding shoes. But if not just the Great value memory foam ones work pretty well too

=== THREAD 10wk0nz ===
SUBREDDIT: r/Construction
DATUM: 2023-02-08  SCORE: 0  REACTIES: 46
TITEL: Any idea the price range to lift this section of the roof up to match the rest of the house (and add a few feet to the upstairs room)?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j7npe3f] (score 68, diepte 0) Not worth it
[j7o66lb] (score 38, diepte 2) That’s definitely not going to make any return on the money spent. 

You’d be better of redoing the kitchen or bathrooms with that money. That’s what buyers want to see, not an extra 10 square feet.
[j7nlzap] (score 36, diepte 0) 20k if you want nothing to match on the exterior
[j7nup72] (score 18, diepte 1 OP) I'm mostly asking to convince my partner that it's not worth it. He also wants to add a balcony and large porch, and he thinks it will all be a better investment than just getting a new house 🤧
[j7nxvhh] (score 12, diepte 0) More than its worth doing.
[j7nmoxb] (score 10, diepte 1) Funny, exactly my guess.
[j7nmu4a] (score 9, diepte 1) I came here to say this.   The hard part is patching in the siding and roof, but with permits and all it’s going to be damn expensive just for a hack job.
[j7nnore] (score 9, diepte 0) Maybe add a nice tinted skylight on each side. Would feel bigger but would cost a fraction of what you're talking about doing. 

*Just a thought*
[j7p6sbs] (score 8, diepte 1) Zero chance that costs 20k. Zero. 50k minimums on jobs like these. Maybe 20k from a handyman, or in 2017. Not in 2023.
[j7nv00f] (score 8, diepte 0) You won’t get your money back in increased value.
[j7o0c09] (score 5, diepte 0) 30-50k in New England
[j7p03se] (score 5, diepte 0) There's a lot of Midwest prices in here.. you're looking at significantly more than 20k and not remotely worth the trouble for so little additional space
[j7novrp] (score 4, diepte 2) Leave the barge rafter there and keep the shed dormer addition look.
[j7o5tfa] (score 4, diepte 0) Going to be the most expensive closet in the world. I'd guess about 80k
[j7nl4b0] (score 3, diepte 0) As a "look" or a legit bigger room?
[j7p300f] (score 3, diepte 2) 50k the right way. Another 20k for the. balcony. The bath will add 50k, but you’ll only find out about that after you get the permits and contractors lined up. Then you’ll get the bath request.
[j7nu7bc] (score 3, diepte 1 OP) The room is a kitchen, and cabinets are built into the wall floor to ceiling in the corner 😔 but we've talked about adding a skylight, as it is now the kitchen is so small that the fridge blocks a good portion of the window/light
[j7nnves] (score 3, diepte 0) 15-20k
[j7o4q1v] (score 3, diepte 0) I would just doze that thing over.
[j7ntwo7] (score 2, diepte 1 OP) I want to make that room bigger. The bathroom is the window on the side of the house, idk why the people who built the house would cut the next room shorter.
[j7pepdq] (score 2, diepte 2) Me too
[j7qd7vp] (score 2, diepte 3) Extra 10sf of head space, won't even increase their total sqft of living space.
[j7q2p22] (score 2, diepte 2) The space added for the money you are better off adding a room somewhere else.
[j7nw0a5] (score 2, diepte 0) Enough money and trouble to not want to do it.
[j7pvbe0] (score 2, diepte 2) Unless your partner is a working professional in residential real estate in your area, it’s almost guaranteed your partner is dreaming rather than analyzing when anticipating, resale potential.  Have they run their dreams past a qualified professional for a cold shower of reality? Besides building I also buy foreclosure property.  Lots of people use the bank to finance their dreams, and then their financial situation changes and they lose not only the dreams but the house they started with.  So if you go with any of these dreams, success depends, entirely on excellent communication and financial discipline. Never ever borrow as much as the lender says you can handle.  As a rule of thumb, I always divide that number by at least two.
[j7o2of5] (score 2, diepte 0) More than your thinking.
[j7o59kl] (score 2, diepte 0) Im sorry i know this isnt what youre asking but this ia so not worth it, just the disruption to your life alone isnt worth the tiny bit of space, and the price to have it done right depends on where you are but it will be alot.
[j7owxot] (score 2, diepte 0) Some zoning laws prohibit full end to end gables or just put limitation on percentage of roof area that can be dormer or limit the length of dormers. You’re probably not located in a municipality that has strict zoning but that’s the first thing I would check.
[j7pth9g] (score 2, diepte 0) The time to even consider doing this is when you were going to put an entirely new roof on the whole thing.  Consider that a fixed cost, and start totaling the cost to demo functional framing and interior/exterior wall, coverings and moving mechanicals, then building new framing and wall coverings. Include the cost of the structural engineer because you’re talking about changing loadbearing walls. Don’t forget insulating.  That’s a very large cost just to add the space to the upstairs rooms. whether it’s worthwhile is a question about the useability of the space and the reality of your particular market. A small point, it would make the roof more useful for solar.  Last if you NEED all new siding as well as a whole new roof, the siding part moves from the “extras” to the fixed cost column.
[j7puisw] (score 2, diepte 1) I’m replying to myself to set this thought apart. My first answer was about hoping to recover the cost when you sell. You can never be sure about that by the way, as we saw in 2007 markets to drop suddenly and by a lot.  That said, there is an entirely different way of asking is it worth it and that is is it worth it you and your family’s enjoyment and use of the space for as long as you live there?  If you have the money and wouldn’t mind losing a few thousand at  closing, you might look on that money as a good bargain for the joy you get from the space while you’re there.  In that sense no one can answer if it’s worth it except you.
[j7qd5oc] (score 2, diepte 0) 70k.. My "I don't want it" price.
[j7nzphe] (score 1, diepte 0) You really want to start messing structurally with a stick built house that old?
[j7ojc7t] (score 1, diepte 1 OP) It's my partner who wants to do a whole bunch of projects on the house. He thinks it's be better to change the house than to save up for a new one 😬
[j7ojtvq] (score 1, diepte 0) 12k would be probably the lowest bid you’d get, but it’d be bullshit and you’ll end up at 15k minimum if you get super lucky. 20k would be a realistic estimate, depending on labor cost around you could be more. 

You are going to gain maybe 15 square feet by doing this, paying $1000 per square foot is absurd. It’s a bad plan, investment cost won’t be offset by gained home value.
[j7pa2su] (score 1, diepte 0) Way too much for the benefit.
[j7pdybk] (score 1, diepte 0) Easily $40k
[j7pfc0l] (score 1, diepte 0) More than $50
[j7plpzs] (score 1, diepte 0) About 350
[j7pmlel] (score 1, diepte 0) Bout  tre fity
[j7prsg6] (score 1, diepte 0) $325/sf
[j7q0tia] (score 1, diepte 0) Bout tree fiddy
[j7q36ul] (score 1, diepte 0) When I was a young man, I really wanted a Chevy blazer. I couldn’t afford one but I had a pickup, so I bolted down a set of seats and found a topper for it for free! The truck was blue, the seats red velour, and the topper was a faded yellow piss color. If you’d like, I’ll try to track down that cobbled up shitbox that came from my 17 year old self. You can park it next to the house, it’ll match!
[j7qkn66] (score 1, diepte 0) No homeowner posts
[j7olbh4] (score 0, diepte 0) It will really ugly up the house
[j7omzdg] (score -1, diepte 0) It worth it. After seeing that’s a kitchen with cabinets I’ll say it would be even more than 20k which is a great estimation if everything inside is simple. Now it’s not with the fixtures and cabinets.

Also I hate homeowner posts.

=== THREAD 72g6n4 ===
SUBREDDIT: r/Teachers
DATUM: 2017-09-25  SCORE: 23  REACTIES: 46
TITEL: Comfortable but Professional Shoes (Female)
POST (source_id=post):
I’m a history education major and I desperately need shoes that are comfortable and won’t blister my feet beyond repair, but will still be professional looking enough for my tutoring job & when I go into schools. Up until now I’ve been wearing my sperry’s, but these have been killing my feet! I would love any suggestions

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dnict83] (score 16, diepte 0) Clarks or danskos. Those will mostly be in the 100-150 range.  Mephistos if you happen to be rolling in it.
[dnib34j] (score 12, diepte 2) You spend 30% of your life in bed. Probably another 30% or more in shoes. Dont skimp on either.
[dni9vjs] (score 10, diepte 0) So I'm 7 months pregnant and based on a recommendation from a pregnancy community picked up...crocs

Okay I know. But 1) they're not the crocs of a decade ago. I got two pairs of slip ons, one black and one brown. 2) they're so fucking comfortable. 

I also got them at an outlet so it was buy two get one free so I grabbed a pair of slippers. 

Seriously I wore the brown ones today for the first time and I got three coworker compliments and had zero blisters like you'd normally get with new shoes the first time you wear them. 

Also I bet if they get gross I can wash them in the dishwasher. 

Edit: also each pair was like $20
[dni9bun] (score 9, diepte 0) Birkenstocks. I wear them year rounds, and they're amazing.
[dnie5xu] (score 6, diepte 2) They last forever. My grandma has been wearing them since before they were cool and they last forever. Years. She’s a hairdresser (overweight and a lot of health problems) so she’s on her feet all day and she damn near make it through a whole day so that’s saying something.
[dnie48q] (score 5, diepte 1) I bought some but my feet sweat more in them and wind up making that squeaking sound lol
[dnia18u] (score 5, diepte 0) Dansko makes some very comfy shoes, as does Börn and Earth shoes too!
[dnidmk0] (score 5, diepte 0) Clarks, well worth the $50ish dollars. They're super-comfortable and last forever.
[dnifylo] (score 5, diepte 0) Loving this thread. Am student teaching, I can get away with wearing some low-key all-black Reeboks to school each day. My feet are very happy.

I also have some thrifted oxfords with inserts (uhh...not thrifted) when I need my shoes to make scary clicking noises.
[dnig9yq] (score 4, diepte 0) I buy exclusively Vionics. I have plantar fasciitis and being on my feet leaves me in tears on the regular, but vionics keep my feet comfy all day. Even the heels! I love them.
[dniazc6] (score 3, diepte 2) I wear them daily, and I have a pair that are two years old that still look great. Don't get them wet and they treat you well.
[dnia9hp] (score 3, diepte 1) I second this. I've been wearing crocs for the past few weeks. My feet don't hurt anymore
[dnidb2j] (score 3, diepte 1) I have a few Clarks that were about $50. Check their sales/deals OP! I've heard good things about Dansko too. I should start checking them out
[dnif8fh] (score 3, diepte 1) Seconding the Clark's. I spent most of my last semester alternating between 2 pairs of their heels. First time with no foot issues.
[dniv3h7] (score 3, diepte 0) Sketchers Relaxed
[dnizpqx] (score 3, diepte 0) Clarks and Dr. Scholls. I’ve gotten both on clearance at DSW before! 

I actually really love Toms for teaching. The basic canvas style. Comes in cute colors and prints, lasts a long time, and I think the soles are super comfortable.
[dniax7p] (score 2, diepte 1 OP) birkenstocks look so great but I’ve been wary about buying a pair due to the price of them
[dniw2u1] (score 2, diepte 2) I’ve been teaching for 8 years and have worn Birks for the past 7.  They are so worth the price.
[dniat5f] (score 2, diepte 1 OP) I’ll definitely have to look into this, I’ve only seen the older versions but even those were comfortable. I’ll definitely look into some new ones, thank you!!
[dniduzr] (score 2, diepte 0) Sperry, Birkenstock ,Toms are what most of my school wears until it starts to snow, then its nothing but leather boots and rainboots when its slushy
[dnie48i] (score 2, diepte 0) I bought a pair of allbirds wool runners two weeks ago and have worn them to school every.single.day since then. I have Danskos, I have Clark's, and I have Crocs. Nothing compares to how comfortable these feel. OK, I'm going to stop because I sound like an ad.
[dnizsal] (score 2, diepte 1) OMG ALLBIRDS. They’re my favorite. I would have recommended them but I haven’t worn them at my new school this year because we have stained concrete floors and they SQUEAK to high heaven. So sad.
[dniejn1] (score 2, diepte 0) My sketchers versions of Birks (only about $40 but usually on sale) are the best! Lasted me 2 years of constant wear so far! Also Emmie Lucky flats are so comfortable, about $60 from Dillard's but they only go to size 10 so they won't work for my huge foot 😶
[dnlxasb] (score 2, diepte 1) Have I got news for you! Emmie lucky flats are on Amazon,  extended sizing and wide width  (for some colors!) I literally wore the light brown ones in an 11 wide to work today!
[dnifadl] (score 2, diepte 0) Check out nordstrom rack. Good shoes for cheap. 

I usually wear dr. Martens or sanuks.
[dniip5h] (score 2, diepte 1) I second that! Vionics have CHANGED MY LIFE!
[dnigkfe] (score 2, diepte 0) Poppy Barley’s soft oxfords. They aren’t cheap but mine have lasted through a lot and they are the only shoes that don’t kill my feet on the polished concrete floors
[dnigmlx] (score 2, diepte 0) I love Naot shoes - the first time I tried on a pair, I teared up because they felt so good. They're $100-200...I have one good pair for summer and one for winter that I basically live in. Worth the investment! You could also look into getting orthotics that might make your current shoes more comfortable. I have a pair of Birkenstock orthotics that I'll slip into non-Naot shoes for arch support.
[dnijkap] (score 2, diepte 0) Check out Merrells or Danskos.  It is what a lot of nurses wear.  I would also recommend a good insole.  Check out superfeet.
[dnip8hp] (score 2, diepte 0) Birkenstocks, Danskos, and Sorrel boots are my go-to footwear. All are pricey, but you'll get a lot of wear out of them. I only have like two or three pairs of shoes that I rotate for the classroom and I dress fairly stylishly, so it's definitely possible.
[dnj1jad] (score 2, diepte 0) Superga sneakers or van slip ons. A little more casual, but most understand that we're on our feet all day and need to be comfortable too!
Plus they come in lots of fun colors :)
[dnj2k0t] (score 2, diepte 0) I'm a guy so this may be different.

I tend to wear slacks and a nice button down daily. BUT, I'm a very active, on my feet all day, kind of teacher. Therefore, I have a couple of pair of running shoes - one all black, one all grey, and one all white. I wear them with my slacks, matching colors. 

If anyone notices they don't say anything.
[dnj3q1q] (score 2, diepte 0) I have these in all three patterns:
http://www.crocs.com/p/womens-crocs-laura-graphic-flats/204086.html?cgid=women&cid=6MY#&origin=category&srule=CatPosition-SearchPlacement-Revenue7day%2FSKUCoverage&start=10&sz=36&prefn1=variationSize&prefv1=&prefn2=refinementColor&prefv2=&prefn3=fitGuideFit&prefv3=&prefn4=lifestyle&prefv4=Flats
[dnjlm8a] (score 2, diepte 0) I wear Tieks, which are insanely expensive but worth every penny. I've had a couple pairs for 3 years and they're still going strong.
[dnif88m] (score 1, diepte 1) I was so disappointed in myself when I eyed a pair of crocs at DSW... thought I'd never do that but they looked so comfy.
[dnix81n] (score 1, diepte 1) Ditto! So comfy, cheap, and they have really cute ones now!
[dnkrw62] (score 1, diepte 1) I have like 5 pairs of crocs! They're so comfy and the new styles you wouldn't know were crocs by looking at them.
[dniaqy8] (score 1, diepte 1 OP) Thank you!! I’ll definitely have to look these up!
[dnijqee] (score 1, diepte 1) Seconded. I have a pair of Clarks that are ridiculously comfortable. I think I spent $65 for them.
[dnjajlg] (score 1, diepte 1) Clarks has an outlet, too!
[dnig6qw] (score 1, diepte 1) I had a pair of Bobs, which are the Skechers version of Toms, and those lasted me all year and were enough memory foam that they didn't bother my feet. No blisters either!
[dnige3z] (score 1, diepte 2) I love Bobs! I find their memory foam and general quality is better than Toms - plus they have cute prints that work when you're teaching primary.
[dnii6vp] (score 1, diepte 2) I was gonna suggest Bobs myself. My mother-in-law suggested them, who is a nurse on her feet all day, and they've been great to me so far (a month into school).
[dnj1pn9] (score 1, diepte 2) They really are comfortable. I do wear socks. 

Stained concrete floors sound practical for cleaning up after kids. How do they look, and are they hard on your back after a whole day?
[dnjsj4w] (score 1, diepte 3) It’s only the second year the building has been opened and the first year my room has been used, so they still look new. Definitely easy to clean, but after coming from carpeted floors AND not wearing my allbirds, but feet are always sore. Any my ankles, weirdly enough. 

I’m team #nosocks but my husband wears socks with his
[dnj3rlq] (score 1, diepte 1 OP) Thank you!! I’ll definitely check these out

