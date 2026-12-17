# Label-batch batch_0309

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
Schrijf het resultaat naar `batch_0309.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1ds8hj2, usnbkg, 18qj9sk, 13cc137, 1egigcw, 2y7hws).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ds8hj2 ===
SUBREDDIT: r/nursing
DATUM: 2024-06-30  SCORE: 5  REACTIES: 39
TITEL: Feet/Heels are Killing me
POST (source_id=post):
There’s probably a link saying ALL the typical recommended shoes for those of us on our feet 12 hours a day. I have Clove shoes and I can barely walk when I get home or next day. 

I thought about trying insoles but idk. 

Can anyone recommend shoes that are really good on the heels/really sore feet, for these long shifts? Or some other recommendation? I’m desperate lol.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lb0lulj] (score 11, diepte 0) Go to a shoe store that will scan your feet. They’ll make a personalized recommendation for your feet
[lb0rynl] (score 8, diepte 0) Cloudmonsters. My whole unit swears by them. 

I personally have 3 pair that I rotate each shift. It allows the cushioning to decompress between wears. 

 You might also try some foot and lower leg stretches and exercises to build flexibility and strength in your feet. That has helped me a ton.
[lb1q8dt] (score 8, diepte 0) Try wearing compression socks if you don’t already
[lb1bgx8] (score 7, diepte 0) Several things.... I'm near retirement and have cranky feet and chronic fasciitis in both feet. I have a rotating list of therapies I employ to keep my feet in good shape. Those include 'fresh' shoes, rest, heat, cold, massage, TEDs, Tylenol/Motrin, stretching, and sometimes taping. I've had at least 3 pairs of custom orthotic inserts made over the years but they honestly just didn't help. The boots for sleeping do help. I've also maxed the number of steroid injections allowed in a lifetime so I've had to do other stuff and I find this other stuff helps a lot. Here's my advice:

Shoe comfort is different for everyone. Shoe companies use frames called lasts that they model their shoe designs on. Lasts represent feet- foot width, length, insole placement/height, arch height, etc. You may find a brand that suits your feet because that particular brand's lasts most closely match your feet. If you find a brand that suits you well, of course stick with them. 

When shoe shopping, wear some good quality socks and also wear those socks when working. I like medium weight, mostly cotton socks and also some medium weight wool socks. They provide some cushion but also breathe well.  I have not had good luck with specialty socks that have support bands in them- I find them too restrictive and they become uncomfortable after a few hours TED hose topic upcoming)
 
Next, when shoe shopping, put on a pair that seems like you would like and walk around in them while you look for a second pair to try on. You will usually know anywhere from immediately to within a few minutes if the shoes on your feet will be comfortable for you. 

Stick with athletic shoes and replace them regularly. This will be less expensive overall than investing in the latest trendy shoe (looking at you Hoka) making promises. 

Avoid trendy shoes. Trends come and go but unless you know for sure that some shoe trend (Z-Coil (LOL!), Crocks, various clogs, etc.) has a last that really fits your feet, you will find yourself buying a lot of trendy shoes that just sit in your closet because they just don't fit well so aren't comfortable.  

Avoid specialty orthotic shoes (Clark's SAS, etc). They are often built nicely but in reality don't last much or any longer than two pairs of less expensive athletics shoes. 

Athletic shoes wear out much more quickly that you would think. When shopping buy two new pairs of shoes at a time (and throw out two old pairs to avoid becoming overrun with semi-worn out shoes). Alternate the pairs every day so one pair gets to rest, air out, and dry out for a day before you wear them again. I've found that doing this will get me 4-6 months of wear from these 2 pairs of athletic shoes. 

After 4 to 6 months of alternately wearing the two pairs of athletic shoes you bought, you will notice your feet starting to feel tired and/or sore again. This is your clue that it's time to go get two more pairs of athletic shoes. 

I know it seems weird to toss out (donate them instead) two pairs of athletic shoes every 4 to six months but it's really not. If you think about how much you stand and walk at work, you really are putting some legitimate miles and stress on those shoes. You want to be able to work for many years so investing $100- $200 a year on good, supportive footwear is a small amount of money to invest in a career. 

And finally TED hose. They really do help. I do not wear these all the time but do wear them when I'm on a long work-run or know I will be doing extra standing ro walking. I do find that from time-to-time I cannot tolerate the TEDS over the whole 12-14 hours a day that I work and I sometimes find I have to take the TEDS off at around the 8 hour mark but they do help a lot.
[lb12qrf] (score 6, diepte 0) It helps to take your shoes off if you get a lunch break. Also switching shoes mid-shift to use different parts of your feet and get fresh cushioning
[lb1yfcz] (score 5, diepte 1) Did this at a new balance store and they were some of the worst shoes I’ve ever bought.
[lb123ow] (score 3, diepte 1) I’ve has every shoe under the sun over my 30+ years of nursing and a swear my these shoes! The best I’ve ever had.
[lb0s6vg] (score 3, diepte 0) I have always sworn by Brooks. The only shoes that don't leave me aching s the end of a 12 or 16 hour day.
[lb1ykqn] (score 2, diepte 1) 2nd this. Was meant to be my running shoe but makes a good every day shoe.
[lb2otnk] (score 2, diepte 1 OP) Thanks so much for your detailed response. I definitely bought into a shoe trend and regret it. Lesson learned. When I come home and show the heat feels so nice on my feet and thought about some kind of foot massager. Interesting idea about switching out the athletic shoes, but it makes sense how much they’ll get worn in so fast.
[lb2num1] (score 2, diepte 1 OP) I don’t! I’ve thought about it but wasn’t sure how much they’d help my feet
[lb1uqes] (score 2, diepte 0) Asics gel nimbus! The heel support is great
[lb2oxee] (score 2, diepte 1 OP) I’m shocked too but thought maybe it was just another “trendy” shoe lol.
[lb2cybl] (score 2, diepte 0) I love my keens.
[lb2o8gk] (score 2, diepte 0) Might need to see a foot/ankle specialist. I have no arch and a couple of hammer toes. Orthopedic inserts revolutionized my life. He also recommended Hokas.  But the inserts were what did it
[lb30nua] (score 2, diepte 0) I have had 4 foot surgeries and have to take extra care of my feet - I work med/ surg and so u know the 12 hour shift is more like 13 before I am home and off my feet. I recommend going to have your feet scanned, also - I have used superfeet insoles (amazon) I prefer the green ones. Different pair for my different shoes, and I have the brooks glycerin (2 pairs).  Also I wear mild compression socks. My feet do not hurt even on day 3 !!!
[lb2nmm6] (score 1, diepte 2 OP) Noted lol
[lb0p3rd] (score 1, diepte 0) Vibram five fingers if they aren’t against policy @ your hospital. I really think you could even get them approved via reasonable accommodation with your doctors help if they are against policy.
[lb2nrqh] (score 1, diepte 2 OP) Cloudmonsters. Cool name. I’ll definitely look into them thank you
[lb2nyrt] (score 1, diepte 1 OP) Any particular shoe from Brooks to look at?
[lb2ua8g] (score 1, diepte 2) Depending on if you over-pronate or need cushion support (I use Brooks Ariel 20.).  You could try to go to a running store and see which brand works for you.  FYI, the “ON Cloudmonsters” are also running shoes.
[lb4b5vi] (score 1, diepte 2) I reall.like the Adrenaline line. Ghost is ok, but I usually have to use an insert with the ghosts.
[lb0uho8] (score 1, diepte 0) Dansko XP 2.0 Professional but switched to Sanitas (Same quality but preferred a different pattern after Danksko’s wore out) & Birkenstock Kay SL Birko-Flor woman’s clog. Rotate between the two.
[lb2o2ta] (score 1, diepte 1 OP) I’ve considered switching shoes after lunch or taking them off.
[lb12s2y] (score 1, diepte 0) It helps to take your shoes off if you get a lunch break. Also switching shoes mid-shift to use different parts of your feet and get fresh cushioning
[lb3ytwz] (score 1, diepte 2) I'm glad I could offer some help. Chronic foot problems are the worst. The pain really colors your whole day and can screw up your life since you have to start planning what all you can do based on the condition of your feet at any given time. Plus your unhappiness will leak out onto others making you unpleasant to be around. Even stuff like family vacations have to be considered in light of what your feet can take. Getting on to a management program really helped me a lot. 

I got tired of paying for foot treatments at spas so looked in a foot massager. I have a foot massager now and used it this week. It's kind of big. Of course I use it for my feet, but I can also turn it around and use it on my calves too if I lay on the floor. I can also set my feet into it a little bit sideways to get that spot right in from of the heel that you're talking about. That spot is the fasciitis spot where you would get the limited number of steroid injections you are allowed there. Another nurse said her doc doesn't limit the number of injections allowed there but my doc said more than three in a lifetime could increase the chance of tendon rupture which is a risk I'm not willing to take sine it's too close to the surgery/pain meds option I've ruled out.

The particular massage I have and like is made by Sharper Image. I don't know it they make it any more I've had it for years so it has held up well. 

The first massager I had was some kind of water bath massager but that thing was a hassle to use. You had to bring water to it to fill it and then it was hard to pick the whole thing up to empty it. No way was I willing to leave used foot water in it for reuse later. Gross. 


For hot water treatment, I just use a Home Depot bucket now. This may not work for you if you have feet of any size. I'm a size 6-7 and the Home Depot bucket just fits with little room to spare. If my feet were any larger I don't think they would fit. 

If you look at a massager, try to walk through how you would use it in your mind before buying one. Just thinking about how you would use something like the water massager I had might lead you to decide it would be too much of a hassle to use before you spend a lot of money on the thing. Also check any large mall near you. Sharper Image and stores like "As Seen On TV" often have shops at large malls so you can see and maybe even try a massage item before buying.

Update: Sharper Image doesn't make the foot massager I have any more. It most closely resembles a mix between these two:

It's shaped sort of like this and also has that kind of easy to clean plastic: http://salestores.com/sharperimage.html

Mine also has paddles (two for each leg) instead of wells to set your feet/legs in like this one has. I'm wondering it I can lay on the floor and put my calves in the wells on this one. https://www.sharperimage.com/view/product/Shiatsu+Kneading+and+Rolling+Foot+Massager/206997
[lb4iemb] (score 1, diepte 3 OP) Yeah I’m at the point in trying anything, baby steps first like finding a different pair of shoes. I woke up this morning wanting a back and foot massage but probably would rather have something at home. Warm water definitely feels good on the feet. I haven’t dont the taping method but will have to look into it more.
[lb1biyh] (score 1, diepte 0) I will always swear by [New Balance](https://www.newbalance.com/women/shoes/walking/). One pair served me all through nursing school and then 3 yrs of 4x12s on a busy step-down unit.

I have been wearing some version of the black 928v3's for almost a decade in my general life, so I bought a pair in the all-white hook&loop version strictly for in-hospital wear. The built-in 'rollbar' stabilization support has been such a game-changer for when you need to be standing for long periods of time.

Being plus-size, I would also wear out the insoles faster than the treads. I get the Dr. Scholl's heavy-duty inserts and they swap out easily and fit perfectly inside.
[lb2o3zd] (score 1, diepte 2) They’ll help a lot! Try them, makes a huge difference
[lb2u2l5] (score 1, diepte 2) I only have calf sleeves (not socks), but they make Such A Difference. (I use [CEP Compression](https://www.cepcompression.com).) Also, I’m a runner, so I just wear my running shoes.  

The only time I had foot issues was from the “all white orthopedic” shoes I had to wear in nursing school - they gave me plantar fasciitis; which went away a few months after I graduated and switched back to running shoes.
[lb29tdq] (score 1, diepte 0) I had clove shoes. I gave them away because they 1) pinched my toes together 2) the lack of actual laces made it impossible to adjust where the pressure was placed on my arch 3) I ended up having a heel problem with those shoes that I’d never had and never experienced since I got rid of those shoes and 4) the squeak was so annoying I hated walking around some times. 

Right now I’m wearing On Cloud X with the wider outsole and they have been the best I’ve ever worn. Hokas are terrible since they rock your foot forward which places stress on the lower back and alters your walking gait. Running shoes in general aren’t great for stationary wear. 

Snibbs and Uni are also worth your attention. They’re made for those standing on their feet for hours. They’re as good as my On X.
[lb2pa8j] (score 1, diepte 1 OP) Yeah my cloves are literally giving me all 3 of your listed problems. Like I limp around once I get home. I’ll check out the On Clouds.
[lb2b9ab] (score 1, diepte 0) I'm shocked no one has said Hoka.
[lb3u5k7] (score 1, diepte 2) Nah, Hoka is legit. It's the brand I wear for 12-hour shifts.
[lb2qc5s] (score 1, diepte 1 OP) Yeah it couldn’t hurt to see one. I’m so split on Hokas lol.
[lb4j3yb] (score 1, diepte 1 OP) For compression socks, how did you figure out the level you needed? Trial and error? And how do you know on the length you might need? Also, currently on medsurg lol.
[lbepxf8] (score 1, diepte 2) I got these on amazon- 
And they are knee high,
[lb5xoqh] (score 1, diepte 0) I always recommend Calzuro clogs for questions like these. They are the best shoes for my leg and foot pain, plus I can throw them in the washing machine or the autoclave so they're really easy to keep clean
[lb6bvvu] (score 1, diepte 0) It’s very “crunchy” but I wore vivo barefoot shoes (NOT the weird toe shoes. these just have super minimal soles) for years on a very busy stepdown unit. They were kinda uncomfortable for a couple weeks because the whole point is you have to learn how to stand and walk more ~ergonomically~ but then they were perfect. I had virtually zero pain in my feet, knees, and back.
[lb1gwdu] (score -1, diepte 0) Crocs

=== THREAD usnbkg ===
SUBREDDIT: r/nursing
DATUM: 2022-05-18  SCORE: 2  REACTIES: 39
TITEL: Best nurse shoes
POST (source_id=post):
What, in your opinion, is the best nurse shoes? For those 12+ hr, on your feet shifts? I loathe buying shoes every few months because I hate spending the money but I definitely believe it's worth it to have a good, comfortable pair of shoes that my feet aren't in pain the next day after a shift. Ive heard Brooke's,  cloves, danskos, and sketchers. I've had sketchers and, while they were ok for a couple weeks, they quickly started making my feet hurt. I've had Dansko's and once I got past the horrible process of breaking them in they were ok but started coming apart quickly. Not to mention I felt like I'd fall off them and break my ankle. So, I'm looking for opinions and why you have that opinion about the shoe.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i94jflr] (score 9, diepte 0) The best nursing shoe is the one YOU like the most. Head on down to a running/shoe store and try out some recommendations from the staff. Bonus points if the store has a good return policy and you can try them for a few weeks to see what you like. 

Brooks, Hokas, Saucony, and On Cloud are all popular but YMMV, lots of other brands out there too. 

Personally I wear brooks ghosts and hated Hokas, but that’s just like my feets opinion.
[i94l066] (score 8, diepte 0) I wore ASICS for the first 3 years as a nurse, now I’ll only wear crocs. You can Lysol them. My feet never hurt. And you can put those dumb charms in them 😂
[i94zb74] (score 6, diepte 0) I LOVE my Hoka Bondi 7’s. I feel as if I am walking on pillows. I have extremely high arches so I wear the shoes with custom orthotics. I have a pair of Brooke’s that are my workout shoes, I’ve tried them for work but found they weren’t cushioned enough.
[i95hdim] (score 4, diepte 2) My Croc clogs are comfortable as heck but the squeak like a bastard. It sounds like Gumby walking around.
[i94oj6z] (score 4, diepte 0) Went from Cloves to Brooks Ghost 13 and my feet/ legs/ back couldn’t be happier
[i94jrp7] (score 3, diepte 0) Completely depends from person to person. I’ve gone from Nike, to adidas’s, to brooks and honestly now I just wear Crocs. They’re comfortable, breathable, just wipe off if you get anything on them and plus they’re cheaper than all of the others I’ve worn.
[i94uji6] (score 3, diepte 2) Please no crocs!!! I can’t. My whole family loves them lol I can’t get myself to do ir
[i94pzzl] (score 3, diepte 1) Brooks for the win! 👍🏼
[i95fgxl] (score 3, diepte 0) I wear Kuru's.  They aren't the cheapest but as I came into the profession with chronic plantar fasciitis, they are an absolute Godsend.
[i95h8ek] (score 3, diepte 0) I am floating on clouds with Kuru these days. $220 Canadian but worth it for not feeling like I have rotten wood for legs at the end of the day. I have tried Dansko, Crocs clogs, New Balance, kung fu shoes, and (in an error of judgement) Blundstones.
[i94jxhr] (score 2, diepte 1 OP) I've honestly been considering crocs!
[i94vo4l] (score 2, diepte 3 OP) I've found some kinda cute ones! My apprehension is all related to a patient that wore them and REAKED.
[i9xzxoo] (score 2, diepte 3) I feel like SpongeBob when I walk 😂
[i94o46t] (score 2, diepte 0) Hokas get my vote. I’ve been wearing them for like 8 years. But, you really need to try them on somewhere. I also hear a lot of good things about on clouds but, myself have never had a pair.
[i95imf4] (score 2, diepte 2 OP) I've heard alot of hype around Brooks but I didn't trust it because the people bragging about them are also big into Louis Vuitton and such so I worried it was more the brand name than the actual comfort.
[i96hi91] (score 2, diepte 3) People like Brooks because they're good shoes. As far as a running shoe brand goes they're also reasonably priced. Who the fuck would brag about having Brooks shoes?
[i94qvto] (score 2, diepte 0) Hoka clifton
[i94vuv4] (score 2, diepte 1 OP) I had the sketchers ones and they were amazing but they lost that arched shape after about 2 months and killed my feet
[i956rvk] (score 2, diepte 0) Getting fitted for custom orthotics with a stable shoe (like New Balance) was a game changer. Add compression socks for more comfort at the end of the day!
[i9577wk] (score 2, diepte 0) I only wear Oofos shoes (not the clogs). Everything else makes my feet hurt.
[i95bzfy] (score 2, diepte 0) How often do you all replace your shoes?
[i95iwj9] (score 2, diepte 1 OP) I'm starting to think I may have developed plantar fasciitis but like any good nurse have been ignoring the pain. Compression socks are amazing but damn my heel hurts.
[i95l8lc] (score 2, diepte 0) I've always worn Brooks...but I used to run/race a lot back in my younger days, and they were my go to running shoes, so I just stayed with them....ONE time I trained in a pair of Mizuno's and jacked up my ankle bad..... never again
[i978gku] (score 2, diepte 0) I love my Hoka Bondi but it’s whatever fits your feet best
[i9hm1we] (score 1, diepte 1) Exactly!! My feet do not love brooks, but love Hokas. It’s all about what your feet need.
[i94k60p] (score 1, diepte 2) I personally can’t recommend them enough. Especially for the price point, because honestly if anything happens to them I really don’t give a shit compared to a $150+ pair of sneakers. I’ve been wearing them at work for over a year and have zero complaints.
[i95j7f6] (score 1, diepte 3) I never heard any hype about Brooks. I read an article written by a podiatrist that spoke about how comfortable and supportive they were. That was what made me buy a pair. After 2 weeks of wearing them I bought 2 more pairs so I could rotate them. I love them! They are beyond comfortable and very supportive for my flat arches. And I don't care for Louis Vuitton or any other expensive designer.
[i94pwfd] (score 1, diepte 0) I love my Brooks running shoes for 12 hour shifts. Comfy from the 1st minute to the very last!
[i94vklo] (score 1, diepte 0) I found these off brand Sketchers shape-up style ones on Amazon. They keep me from putting my weight on my heels when I walk which keeps my feet from wanting to fall off. I have tried Nike and Hoka too but they never worked for me.
[i94zybv] (score 1, diepte 0) I see a lot of people in Brooks Ghosts. They’re good and are available in wide and extra wide which I love. Also New Balance 990s are great.

For dressier shoes I like Finn Comfort and Mephisto. They’re not cheap, but are resoleable so they last.

As sort of an in-between I like Merrell.
[i951yij] (score 1, diepte 1) I think Allegria feel great! My feet never hurt at the end of the day when I wear them!
[i95hns7] (score 1, diepte 1) It feels like too often…every 6 months or so. Sometimes sooner, if I’m not alternating pairs. But think of the mileage we clock in  Our shoes get worn hard. I used to be if the mindset “I’ll just buy cheaper, frequently” but I really like my Kurus. I’d like to get another pair soon to alternate with…
[i95nt7p] (score 1, diepte 1) I’m pretty terrible and have been known to wear shoes much longer than one should. I’ve been trying to do better and aim for once a year as opposed to the “I’ll get a new pair when the old pair completely breaks down”.
[i95hs65] (score 1, diepte 1) Another vote for these. I feel like there’s so much hype around shoes that never cut it (for my feet). Loving Kuru right now though.
[ib14b3b] (score 1, diepte 2) I cant recommend going to a podiatrist and getting custom orthotics enough. I was a chef prior to nursing and a year after wearing my orthotics I didn't have knee or hip pain anymore in addition to getting rid of crippling foot pain.

I have flat feet that led to bunions among other things. The dr was like :/ you probably should have been in orthotics since you were 9
[ikxbmqv] (score 1, diepte 1) I have worn my Kuru atoms for the past two years with no foot pain. I love them!
[i95yqgy] (score 1, diepte 1) There was a sale last month for adidas ultra boost, after discounts it was $90 a pair.
[i96c0ro] (score 1, diepte 0) Also went from Cloves to Brooks. I’ll never wear any other shoe to work.
[i96za21] (score 1, diepte 0) I do the Birkenstock Profi Birki. Nice clog without the ankle breaking feature of Dansko. The inserts can be thrown in the washing machine and the rest can be scrubbed, so the nasty odor can be avoided as well. If your feet love Birkenstocks (you know what I mean if you know what I mean), give them a go.
[i9hly7e] (score 1, diepte 0) I have a pair of Hoka 6 bondi, and they’re amazing. I’ve been wearing them for 2 years in the OR (circulating and scrubbing) and they’re just now starting to show their wear and tear. I have a high arch so I wear custom orthotics with them, and my back, knees, legs and feet are great. But I agree with going and trying them on. So many people love Brooks, and I tried to love them, but they just didn’t offer the cushioning I need. REI and Dicks sporting good have Hokas that you can go try on. Good luck finding the right shoes.
[imrzhwo] (score 1, diepte 0) I’m a little late here but I have been wearing Atoms brand shoes for 7 months now still not worn out and as comfy as the day I bought them. No foot pain and I wear them every days sometimes 6 in a row. Just bought a second pair and don’t see myself changing brands any time soon
[j4xgslr] (score 1, diepte 0) Anyone wear Nike Air Zoom Pulse? I've had my pair going on 2 years now. Wear them regularly. My feet thank me every morning.
[j4ywn1m] (score 1, diepte 0 OP) So, because someone recently commented reminding me this post exists: I have found my perfect shoe and all my foot problems have stopped. Oddly enough, it's Van's. Just regular, plain, old school Vans.
[i95krj3] (score 0, diepte 0) Adidas boost little expensive but well worth it ASICS as well

=== THREAD 18qj9sk ===
SUBREDDIT: r/Nurses
DATUM: 2023-12-25  SCORE: 1  REACTIES: 39
TITEL: Bad place in life at the moment... trying to get back on my feet
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kevipma] (score 53, diepte 0) You were told you needed to resign to go travel nursing?  By whom?  Your boss?

I think trying to go from MedSurg to ICU while on a no-hire list is incredibly overly ambitious.  I'm also concerned that going to take naps while on the clock is something you would consider acceptable in the US.  I've worked at hospitals with some *really* slack standards for floor culture and I've never worked at one where that's okay (again, in the US specifically).

I'm not sure if you're getting bad advice from somewhere or if you just have unrealistic standards and expectations for the job you're doing.  Realistically, though, ICU has some of the highest standards for nursing, your past two jobs have fired you, and you have zero ICU or even critical care/step down experience.  Why would an ICU hire you at this time?

You need to either find a MedSurg floor that will take you back and let you rebuild some credibility and references (will your old job take you back?), then work at a Stepdown or higher-acuity floor until you've established you can handle the workload and proven you aren't taking naps or otherwise endangering your patients/defrauding your employers, and *then* ICU is a realistic goal.  

Bottom line is, you need to be performing above the level of expectations in each area before you can (or should) advance to something higher, harder, and more complex.  Right now, you're underperforming at MedSurg to the point where you were let go multiple times and you're sleeping on the job.  You shouldn't be looking ahead to ICU or DNP when MedSurg is currently out of reach.  The next rung on the ladder is getting back into a hospital and figuring out how to get yourself and your work ethic up to par, *then* exceeding that, *then* the next rung up (step down or critical care), *then* ICU, *then* maybe look to DNP.
[kevlymj] (score 46, diepte 0) I say this with as much kindness as possible: you need a reality check. You left a stable staff position, only to be fired—*twice*—for unsafe practices. The idea that you would be ready to take on some of the most challenging patients in nursing is... shocking. You need to lick your wounds, go back to the floor, and rebuild from there.
[kevh2qm] (score 28, diepte 0) So someone just “told you to quit your job and travel” and you just did. If you’ve been fired and banned from two facilities the problem might just be you. It doesn’t matter that a patient wasn’t harmed, they could have been. Call me crazy, but I really don’t think you should get a DNP and take on more responsibility for people’s lives when you can’t seem to manage as a staff nurse.  Not saying this to be mean, but your post doesn’t reflect any kind of remorse or self-reflection and willingness to get it together.
[kevkmw2] (score 18, diepte 0) I'm still trying to understand WHY you were sleeping at work... did you think that was OK? Are you surprised that you were fired for it?
[kevlh2s] (score 13, diepte 2) Still unacceptable. Sleeping on the job, in the hospital, is a horrible choice. What if one of your patients had an emergency?
[kevlb9y] (score 11, diepte 6) Yeeeikes
[kevkdu5] (score 11, diepte 1) I think the reality is OP is not going to get un-banned after napping on the ground while clocked in
[kevgdsz] (score 10, diepte 0) You were sleeping at work? Do you mean physically on the floor or floor as in “on the unit while clocked in” ?
[kevhefa] (score 10, diepte 5) You should prob take some time to focus on your health vs throwing yourself into travel jobs and setting yourself up for failure. If you’re dealing with chronic fatigue the only solution is rest. 

There are Facebook groups and subreddits for people with long covid, and will be a good resource if you’re not connected to them.
[kevq60y] (score 10, diepte 1) Everything right here is the truth.
[kevptds] (score 10, diepte 0) If you were literally sleeping in the ground on the job at a nursing home, there’s no way you can handle the sickest of the sick. Sorry that happened, but woah.
[kevh06h] (score 9, diepte 4) Girl how did that happen????
[kevhomr] (score 9, diepte 2) That’s good to hear, I hope all goes well and you are able to get yourself together. A lot of us struggle with our mental health, but we gotta step away if it’s going to put our patients in danger.
[kevmgvh] (score 9, diepte 0) Sounds like you are burnt out/PTSD and having pretty severe depression. Even the tone of your posts sound like you are struggling to care about any of it. 

There is no shame in any of that. Many of us had something break inside during COVID. We were already overworked and exhausted and then got run over by a truck.

Please talk to a professional and take care of yourself. Make yourself get out of bed, get out of the house, do some dog walking gigs on wag, anything that isn't work. 

You can't care for others if you're broken. You come first, no matter what.
[kevi1aw] (score 7, diepte 7) Ok, so keep focused on that. Now is not the time to add more (like grad school) to your plate.
[kevgy8i] (score 6, diepte 3) Do you have stuff going on personally or health wise that’s impacting work?
[kevh03q] (score 6, diepte 4 OP) long covid
[kevrmtg] (score 6, diepte 2) But the reality is that you’ve been fired and have been literally sleeping on the ground. You’re an adult. With a job. Taking care of sick people. That’s unacceptable. Full stop. 

Regarding critical care, there will be nights if you work ICU where you barely have time for a break and can’t physically leave the bedside unless a resource nurse comes to tag you out. You’ll be helping do lines, pressors, bedside procedures, working with a ton of meds (my record for IV pumps on a patient is 12) that if you screw up, will kill somebody. Some nights you’ll have patients who are 2:1 because they’re very ill.

It’s extremely difficult and can be physically and emotionally exhausting to say the least. You absolutely have to be on your A-game, foresee somebody crashing, and acting on it proactively. You need to be a team player.

I don’t want to be mean or dramatic, but you need to take a step back and set some realistic goals. I think that setting a realistic expectation and taking it day by day is going to be what you have to do. It’s a tough situation, but that is life.

You MUST be at a better place before care for people. You MUST take care of yourself. I truly wish you the best. But you need to accept that you are absolutely miles away from your goals. You’ll kill somebody in the ICU if you were to start there as you are trying or wanting to do.
[kevguyz] (score 5, diepte 2) You mean floor as in “unit” or you were on the ground?
[kevij7z] (score 5, diepte 0) Why not apply for jobs at different facilities? What exactly are you doing to get off the banned list?
[kevou0v] (score 5, diepte 1 OP) That is what I will do.
[kevrwwt] (score 5, diepte 2) But in the present you have slept on the floor, which besides being gross, also is a safety issue
[kew0pds] (score 5, diepte 0) Maybe leave the direct care sphere??? a lot of places will train people on coding or insurance… or you could go into being like a CRO at a Pharma company and you probably get paid a lot more and you get abused a little bit less??
[kevhhvo] (score 4, diepte 6 OP) That is what I am doing now.
[kevk6cy] (score 4, diepte 9) Also struggling with work is very common for people who have long covid.

https://www.cnbc.com/2023/01/30/long-covid-has-underappreciated-role-in-labor-gap-study.html

https://www.ama-assn.org/delivering-care/public-health/1-8-patients-long-covid-also-deal-unemployment
[kevgxg4] (score 4, diepte 3 OP) the ground on the unit
[kevha77] (score 4, diepte 1 OP) I am very remorseful. I decided I shouldn't work as a nurse and have been seeing psychiatry do help me.
[kevgqe7] (score 3, diepte 2 OP) For the record I have never had issues with employment until this year.
[kevi4z7] (score 3, diepte 8 OP) Understood.
[kevy87s] (score 3, diepte 2) Is there a reason you’re pushing yourself to work doubles and want to work a full time plus a side gig?

That would be exhausting for a fully healthy person, but you’ve also acknowledged you have mental/physical health issues right now. Pushing yourself is likely to make things worse.
[kevsetr] (score 3, diepte 3 OP) Understood
[kevrrp6] (score 3, diepte 0) I hope you feel better.
[kevgin7] (score 1, diepte 1 OP) I was on the floor and working for agency while on the clock.
[kevh35y] (score 1, diepte 5 OP) i could not find a breakroom
[kevlf4g] (score 1, diepte 1 OP) I have been
[kew249h] (score 1, diepte 0 OP) I was banned from shiftmed
[kevpxv4] (score -1, diepte 1 OP) I have never done that before I used to work nights as a can and was always awake
[kevll6k] (score -7, diepte 3 OP) Agreed. I would wake up to address their needs. I made sure there was another nurse on my unit to cover me before napping.
[kevpcbt] (score -7, diepte 3 OP) At nursing home
[kevl16j] (score -8, diepte 1 OP) I finished med pass for all my patients and took a nap to prepare for the next shift. Worked a double.

=== THREAD 13cc137 ===
SUBREDDIT: r/VetTech
DATUM: 2023-05-09  SCORE: 15  REACTIES: 39
TITEL: best shoes for vet techs?
POST (source_id=post):
i’m getting into the industry and i’m spending a lot of time on my feet but obviously can’t wear my normal boots with scrubs. what are your best shoe recommendations?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jjfgzfa] (score 26, diepte 0) Expensive, but I recently switched to Hokas and I am IN LOVE
[jjfhcv7] (score 19, diepte 0) Not every place allows them but I use crocs, our clinic allows any design croc but I prefer the work clogs with the no-slip bottoms. They are comfortable and help my arches. They also rinse easy for when you inevitably get something icky on then. You can find them on Amazon as low as $25 sometimes also!
[jjfkkt3] (score 16, diepte 0) Okay so this may be something you should look into but I’m not gonna push this onto you. But you really should look into barefoot style shoes (not the ones with toes) The standard of the style is a wide toe box, and zero drop (heel and ball of your feet are at the same level). And very flexible with minimal support. I can send you some videos but essentially the modern shoe ruins your feet. Your foot cannot do what it’s made to do. There’s a lot of brands, but I have the Merrel vapor gloves. Had them for ~3 months now and my feet have never felt better. People who use these swear by them. I would get home and if I sat for 3 minutes, or 1 hour; when I stood back up it felt like nails in my feet. I havnt that sensation since I had started wearing them at work
[jjg6xn6] (score 10, diepte 0) Cloves. Comfortable and easy to clean.
[jjfjjj4] (score 9, diepte 0) I just bought Hokas today- found them for about 20 bucks cheaper at a Nordstrom Rack. Even cheaper, I've heard, at a Ross. Take a peak and your discounted retailer stores to see what they got!
[jjg968c] (score 8, diepte 1) I basically HAVE TO wear a shoe like this, or one that is so minimally formed that it mimics this design.  My feet are flat, bony, and wide at the toe box...most classic shoes *destroy* my feet, knees, hips, and low back over time.

I've literally left jobs that require steel toe shoes!  They do not fit me, no matter the brand.

No idea why you're being down voted.  They're really good shoes.
[jjgf4xu] (score 6, diepte 1) After getting my feet shit on with bloody diarrhea and rinsing it off in the sink in less than 15 seconds, I will never wear anything but Cloves in this field.
[jjfjph2] (score 4, diepte 0) I know others already said this but I need to emphasize HOKAS are the most comfortable working shoe I have ever worn in my life.
[jjhotik] (score 3, diepte 1) Literally everyone wears these at my hospital. I just recently bought a paid for running and only then did I notice it was ✨a thing✨. Well worth the $145 I paid for my Clintons (I think that’s the name). Feels like walking on a bouncy cloud.
[jjht2yz] (score 2, diepte 2) They’re fantastically grippy! A little too grippy sometimes and I trip on a flat surface 😂 seriously I have never stopped shopping for the ideal shoe and I think I finally got it!
[jjhsxtb] (score 2, diepte 2) A bouncy cloud is exactly how I described them! Absolutely worth every penny after shopping for good shoes my whole career
[jjfik78] (score 2, diepte 1 OP) i have been but they just aren’t cutting it so far :(
[jjfjesr] (score 2, diepte 0) Dansko clogs but not if you don’t have flexible ankles 😂
[jjhmk2q] (score 2, diepte 1) Agreed. I have degenerative disc disease in my lumbar spine, and I only wear minimalist shoes. My brand of choice is Xero. I’ve been wearing them 2018 and I won’t wear anything else now. They are the only shoes that have helped my crippling back pain.
[jjg4etv] (score 2, diepte 0) Vans MTE. They’re like a cross between vans and hiking boots. I like that they’re water resistant. I HATE WET SOCKS and dogs like to pee on my feet and the bottoms are super grippy for wet floors.
[jjgen34] (score 2, diepte 0) I’m a hiking shoe/boot gal. I love ariats and merrell. I find I need ankle support for all the crawling around and lifting. 

When i was a surgical nurse I wore Birkenstock clogs with orthotics. Standing still for 6+ hours meant support was more important than cushion. 

Ryka for a sneaker if I have to. I also put gel inserts in all my shoes to help protect my joints from the hard floors. 

And finally compression socks to help with muscle fatigue and circulation. My fave brand is sockwell. They are wool but lightweight and moisture wicking. I even wear them in summer when it’s 100+.
[jjgo5t5] (score 2, diepte 0) I love gales!
[jjhr1eh] (score 2, diepte 0) Brooks!!!!!!!!!!
[jjf1smx] (score 1, diepte 0) Welcome to /r/VetTech! This is a place for veterinary technicians/veterinary nurses and other veterinary support staff to gather, chat, and grow! We welcome pet owners as well, **however we do ask pet owners to refrain from asking for medical advice**; if you have any concerns regarding your pet, please contact the closest veterinarian near you.

Please thoroughly read and follow the rules before posting and commenting. If you believe that a user is engaging in any rule-breaking behavior, please submit a report so that the moderators can review and remove the posts/comments if needed. Also, please check out the sidebar for CE and answers to commonly asked questions. Thank you for reading!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/VetTech) if you have any questions or concerns.*
[jjf3m8j] (score 1, diepte 0) Shoes for crews. Check them out.

Purchase some inserts and compression socks, too for a few months down the road.
[jjfhh08] (score 1, diepte 1 OP) that’s what i’ve been thinking but I want to explore some cheaper options first! how do they do in slippery areas?
[jjfii7r] (score 1, diepte 0) I wear my Hey Dudes everyday
[jjid80k] (score 1, diepte 1) Going to Ross after work!!! Tanks! I currently wear croc clogs (non-holey ones) but I have insoles and wear compression socks bc they’re not supportive enough and my legs are still tired 😭
[jjh7o33] (score 1, diepte 2) Well keep wearing them! Look on YouTube “squat university flat feet” he’s a doctor that works with Olympian’s and talks about how flat feet really just lack the muscle structure of natural feet and how you can help bring your arch back! Barefoot shoes are where it starts! Some people really don’t like that they spend a lot of money on “nice” shoes just to learn they’re horrible for your feet🙃 so the downvotes are expected
[jjhqqde] (score 1, diepte 2) Wow that sounds so painful, it’s crazy how much of a difference the shoes can make. I think those or Vivo’s are gonna be my next pair. I got my pair of Merrill’s on sale and with a discount around 60$. I’m gonna spend the 100+ on my next pair because there has been such a drastic change since I’ve been wearing them. I do all my leg workouts barefoot for the same reason so I’m glad I decided to try the shoes!
[jjg1akh] (score 1, diepte 0) Crocs has sneakers now. Very comfy.
[jjgi9tp] (score 1, diepte 0) Birkenstocks super birkis. Last forever and you can just replace the insole. You can leave them at work, or in your car so you're not bringing all that home. ALMOST as comfortable as Birkenstock sandals.
[jjglneg] (score 1, diepte 0) I wear either Adidas or New Balance slip-on sneakers (whichever happens to be cheaper at the time) - they're usually around $45ish a pair.  They're machine-washable, and my feet still feel fine after 13-hour shifts.  I've always wanted to try some of the fancier sneaker options, but can't bring myself to spend that much for something that a) gets shit on on the reg, and b) I might not even like.  Maybe if you work somewhere with a uniform allowance?
[jjglzwg] (score 1, diepte 0) Run on clouds ☁️
[jjgup30] (score 1, diepte 0) Brooks and HOKA are my go tos, and pro tip - check for deals on ebay and DePop, or similar sites! I've gotten all of my Brooks and HOKAs second hand and barely used.
[jjh548m] (score 1, diepte 0) 10 years in this field and a million shoes later I swear by sanitas. They’re like the better version of danskos. I got the patent leather kind and over time it stretches and gets even more comfortable. Usually at the end of a 10+ hour day I would be barely able to walk but these are firm support compared to a sneaker that squishes over time. Easy to bend down and not break a hole at the toes.
[jjhbvkx] (score 1, diepte 0) I wore Dr Martins as a kennel tech for years. Didn’t know what to pick when I moved into a vet assistant role. I kept my Docs and honestly I love them. My feet never ever hurt even after a 12 hour day and lots of lifting.
[jjhp933] (score 1, diepte 0) Waterproof Dansko clogs
[jjhw6tc] (score 1, diepte 0) Keds!
[jji4u49] (score 1, diepte 0) Cloves are great and easy to clean, in terms of sneakers I love my ONs and have used a few different brands but really adding the insole support is the key! Every shoe is way more comfortable! Insoles are good if you don’t want to spend a ton on shoes that could be ruined day 1 on the job.
[jjiaq6q] (score 1, diepte 0) Hoka's for ever, never any issues since wearing them. Love love love them
[jjioba0] (score 1, diepte 0) Loads of people recommend Hokas for nursing so I tried them - they were way too small width. I even tried their wide pairs and they were incredibly tight. I don’t have particularly wide feet, converse, Nike, adidas shoes all normal size for me.

I’ve ordered a pair of Brooks to see if they are any better 🤞🏻
[jjiw4ip] (score 1, diepte 0) I really like my Balas!! Waterproof, easy to clean, sharps proof (supposedly), really comfy and supportive. My feet are on the wide side and I have trouble finding shoes that fit right, but these have been perfect for me and have held up through many many shifts
[jju924k] (score 1, diepte 0) Gales

=== THREAD 1egigcw ===
SUBREDDIT: r/Serverlife
DATUM: 2024-07-31  SCORE: 7  REACTIES: 39
TITEL: Not to be weird but I genuinely want to know how are y’all feet/toes holding up? 
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lfshm2s] (score 26, diepte 0) My heels have armor
[lfsmdb1] (score 12, diepte 0) Somehow fine. 

I get monthly pedicures. I have three different shoes and wear which one my feet feel like for the day. 

At night I sometimes wear gel toe separators and or compression bandage thingy.
[lfsci88] (score 8, diepte 0) Dude… not good. Bottom of my feet’s are so rough. 😞 About to start a second job too so I’m thinking it’s time for a couple new pairs of shoes and some new inserts.
[lft3p8g] (score 8, diepte 0) My feet are fine, toes are fine, it’s my knees that suffer.
[lfsd0j9] (score 7, diepte 0) So fuckin sore. Go buy new vans socks whenever you can and make sure you buy insoles when your work shoes start to wear
[lfsxw9i] (score 5, diepte 0) It's not weird at all. My advice to all people, especially people in the restaurant industry, is always to wear good shoes and a good bra.

I have 2 pairs of shoes that I rotate every 6 months, see a podiatrist once a year as well.
[lftbdbi] (score 4, diepte 0) Hoka shoes! Doing good.
[lfuikh7] (score 3, diepte 1) I had less wear and tear in the army than I did serving. I get corns constantly now
[lft75ug] (score 3, diepte 0) I’ll get random sharp pain in my heel/ankle area sometimes while I’m lying down, not sure what the hell it is
[lfvkhji] (score 2, diepte 2) Army boots are built better than standard nonslips
[lfstovn] (score 2, diepte 0) completely fine
[lft8c58] (score 2, diepte 1) Same here. Feet are good but my knees snap crackle and pop when I bend them :,)
[lfthh50] (score 2, diepte 0) 15years in and there are holding up great. I scrub them with an exfoliate after every shift and swap out between 2 pairs of inserts so my shoes don’t get stinky and they dry out fully. Also I use rubber shoes so I can wipe them down with rubbing alcohol to kill bacteria and buy all new work socks and shoes yearly
[lfu1cfe] (score 2, diepte 0) dying. yall—if there’s a food reflexology place near you, do it!! a lot of them offer shorter massages for a decent rate, I’m in a generally expensive are but found a spot that does an amazing 30 min foot massage for $40. used to go to a place in my hometown when I was a hostess too and it has definitely saved me!
[lfu1l69] (score 2, diepte 0) The outside edge of my big toes are getting kinda thick calluses finally after 10 years. You just reminded me I’ll go get new shoes today before work lol
[lfukroa] (score 2, diepte 0) Some days they’re fine. For some reason, my feet decided to randomly get blisters this weekend from perfectly broken in shoes. 🤷🏼‍♀️
[lfunnbe] (score 2, diepte 0) my feet are fine man, my knees are 80 yr old tho
[lfv5fmi] (score 2, diepte 0) My feet hurt by the end of the night but recover. My back is killing me tho!
[lfv5glu] (score 2, diepte 0) Good shoes are essential. I paid the extra money for a good pair of slip resistant Sketchers. After I broke them in I got some Dr. Scholls inserts and now they're like walking on a cloud. I can work 12 hours straight and still not have any foot pain.
[lfthxri] (score 1, diepte 1) This! 
I had to buy some yesterday and my shoes are only 3 months old!
[lfwlinv] (score 1, diepte 1) Tell me more about that compression
[lft9u3f] (score 1, diepte 0) I wear wool socks and have great working gel Insoles in in shoes for crews. Otherwise i scrub my callouses off like once a week and my feet are feeling fine.
[lftb3ce] (score 1, diepte 0) My pinky toe  is losing its nail
[lfvl7ui] (score 1, diepte 1 OP) I’m so sorry. I recommend getting a nail repair solution and just being attentive to it.
[lftusgz] (score 1, diepte 0) Finally swapped from cute work shoes (vans, converse, doc martens) to actual black nonslip shoes. 

My feet have never felt better
[lftx9xh] (score 1, diepte 0) can anyone please recommend some comfortable waterproof shoes i can't do it anymore with the cheap ones i have
[lftyfs9] (score 1, diepte 0) I started wearing Allbirds and they’ve saved my old lady feet and knees.
[lfvefgv] (score 1, diepte 1) Maybe 🧦 sock issues?
[lfvgcf6] (score 1, diepte 2) Same socks that I always wear.
[lfvgsj5] (score 1, diepte 3) Odd
[lfumn13] (score 1, diepte 0) It all depends on the shoes maaaaaaaang, gotta invest in some solid restaurant shoes.

I have some slip resistant Doc Martens that are excellent!
[lfusoqh] (score 1, diepte 0) For over a year I’ve struggled with feet pain but since I’ve switched to sketchers non slip shoes I’ve felt a lot more comfortable. Pedicures have helped keep my toes intact from hours of being inside a shoe and on the move lol. 

I’ve gotten to the point though where it’s my knees and hips start to feel the pain instead of my feet anymore.
[lfuyb82] (score 1, diepte 0) Good. I wear danskos with orthopedic inserts and wool socks. Im also wearing sandals or no shoes most of the time off work to let them breathe.
[lfxq99r] (score 1, diepte 1) RIP my back and shoulders 😮‍💨
[lfv8yow] (score 1, diepte 0) Feet are fine it’s the varicose veins that are starting to get me so I just rock my compression socks all day
[lfvaruw] (score 1, diepte 0) I’ve found the most comfy slip resistant shoes ever and bought about 7 different pairs of them so I don’t wear the same ones every single day and break them down really fast. They come with two different insole types which is also super handy. 

INZCOU on Amazon like $35 a pair
[lfvi10e] (score 1, diepte 0) Fantastically. I have well-made, foot-health shoes, with plenty of room for my toes, and I absolutely will never work a double.
[lfwlnm1] (score 1, diepte 0) I massage my feet after every. Single. Shift. With massage oil. Every third shift I soak my feet in epsom. 

If I don’t do that it feels like someone is sandpapering my soles off and I can literally feel the skin separate inside my shoes

=== THREAD 2y7hws ===
SUBREDDIT: r/bartenders
DATUM: 2015-03-07  SCORE: 9  REACTIES: 39
TITEL: Bar shoes
POST (source_id=post):
Extremely dull question. But I've been working in bars for a while and have never been able to find the best footwear. I've just finished a 12 hour shift and my feet and legs feel horrendously painful. Anyone know of any tips?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cp6yr59] (score 7, diepte 0) [These Keens](http://smile.amazon.com/Keen-Utility-Dress-Oxford-Black/dp/B003Z4KSFU/ref=sr_1_5?ie=UTF8&qid=1425699823&sr=8-5&keywords=Keen+restaurant+shoes) are the best work shoes I've ever had, I'm on my second pair of them.  Highlights include non-slip soles, thick soles that provide protection and cushion, and waterproof leather.  

Also, investing in a good set of insoles for you shoes can make a world of difference.  I've been using [these guys](http://smile.amazon.com/gp/product/B0097ACVP6/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1) for a couple years.

All together, they're easily the most expensive shoes I wear regularly, but given how many miles I put on them I think it's totally worth it.  Foot pain is a thing of the past for me.
[cp6z39a] (score 6, diepte 0) I do the canvas chucks by shoes for crews and use dr scholls insoles.
[cp6zs21] (score 4, diepte 0) Been using Shoes for Crews for years now. Take care of your feet, people.
[cp6zk6u] (score 3, diepte 0) I've heard good things about [these kicks](http://www.mozoshoes.com/). Non slip and pretty slick/ casual.

Personally, I've been sporting [these boots](http://www.amazon.com/Generic-Surplus-Mens-Dom-Chukka/dp/B0058BL0VE) in black leather. They look good but less practical in slip resistance. Also, [superfeet](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=superfeet%20carbon) make great insoles.
[cp721w6] (score 3, diepte 0) I've been wearing Dansko for over a year now. No matter what I bought before, they always fell apart on me within 3 months or so. Aside from some minor fraying, these shoes are still nearly brand new. They're also extremely comfortable. They were expensive, but totally worth it in my opinion.
[cp74rjv] (score 3, diepte 0) Really the most important thing is the fit. You can run the gamut from boot guy or gal like myself (Docs all day, every day) to a canvas slip on wearer but no matter what you really need to pay attention to how things feel on your feet when you're trying them on. Always put style on the back burner.

That and always spring for good insoles, those things are a lifesaver.
[cp76hsx] (score 3, diepte 0) Ecco!
[cp7l14r] (score 2, diepte 1) These are very similar to the Keens I wear at work. The insole advice is sound, as well.

Another thing is to have two different pairs of shoes and change them mid shift. That helps a lot.

Also, alternate shoes on alternate days.

Yes, you need a lot of work shoes to employ my methods, but if you are changing your shoes often the shoes last 4 times as long, because they have a chance to fully dry between wearings, so after the initial huge investment it'c cheaper in the long run.
[cp7vejf] (score 2, diepte 2) Same size as regulars.
[cp74o7l] (score 2, diepte 1) And they're cheap! Double mega ultra bonus round. Order 1/2 size bigger than your usually wear, or wear thin socks.
[cp79pxj] (score 2, diepte 2) They discontinued my usual style so I'm trying the Freestyle.  Ordered them yesterday. If you can, order two pair and alternate wearing them.
[cp727p9] (score 2, diepte 0) I have had two pair of these over the last 4 years!  Comfortable, slip resistant, and durable.  Can't be beat!!!http://www.sears.com/diehard-men-s-black-oxford-work-safety-shoe/p-067VA78739912P?srccode=cii_45538312&cpncode=40-30063545-2&sid=IDx20121113x00001b&redirectType=SRDT
[cp729hr] (score 2, diepte 0) I rock some ecco fusion slip-ons since I have a buddy who is a shoe salesman and got a deal on em, also I am required to have at least decent looking shoes..  
Wish that I could wear them for everything, every day, but I just keep those babys at work so I can bang out the mileage where it counts. light, comfy, clean easy, and when I switch over to my regular walking footwear I still feel great.  
Walk to/from work every day wearing keen low cut hiking shoe/boots. Gotta care for your feet!
[cp74oum] (score 2, diepte 0) Red wings.
[cp79sa8] (score 2, diepte 0) I swear by my doc 1461 monos. Best looking and feeling shoe for the job. Plus they last 15 years or so if you treat them right! They took a while to break in, but I've never owned a more comfortable pair of work shoes.
[cp7e2tt] (score 2, diepte 0) One of the best ways to avoid foot/leg/back fatigue is to have multiple pairs of shoes. Never wear the same pair of shoes two shifts in a row. Also, insoles! Got to have good insoles, and they need to be changed every six months. 
Take care of your feet/legs/back! They are your money makers!
[cp7eugo] (score 2, diepte 0) I'm a huge fan of the Birkenstock Professional Clog. All rubber, non skid and damn near indestructible. Current pair is about 4 years old and probably has another 2 years left. Yes they're ugly, yes they look like those abominable Crocs, but they're awesome.
[cp7h73v] (score 2, diepte 0) Me and most of my colleagues wear some sort of Nike trainer, I'm very fond of my flyknits, they are light and breathable while having a good cushion.
[cp7ha3s] (score 2, diepte 0) Broken in AF1 lows with lots and lots of waterproofing.
[cp88evb] (score 2, diepte 0) Nike Roshes are my preferred choice atm. Wore a pair of converse for a 16 hour shift one day, needless to say I realised that was a pretty bad idea not too far into that shift. Only problem with Roshes, Flyknits, etc, make sure you're not clumsy cause those shoes are 100% not gonna protect your toe toes.
[cp8ivc2] (score 2, diepte 0) I've had the same problem. The best thing for me was running shoes. They are light and supportive. Even if you look ridiculous nobody sees your feet behind the bar.
[cp8ll8r] (score 2, diepte 1 OP) My manager suggested I wear my running shoes. May give them ago for my next shift atleast. It's getting to the point where my feet and legs hurt so much that it writes off the next day
[cpd8lxx] (score 2, diepte 0) New Balance 574s
[cp77498] (score 1, diepte 1 OP) Sick. Will look into these. Thanks 😄
[cp7mo68] (score 1, diepte 1) Hey I just posted a question about these but deleted because I saw your comment here.  Are they sized the same as regular Chucks by any chance or should I size up one?
[cp7vkro] (score 1, diepte 3) Cool, thanks.
[cp6zkv1] (score 1, diepte 1) [Here is the mobile version of your link](https://amazon.com/gp/aw/d/B0058BL0VE?tag=as_mi_tl-20&sr=1-1&ie=UTF8&qid=1415866438)
[cp773z3] (score 1, diepte 1 OP) Just took a look at these. Any 'style' in particular better than others?
[cp79yz8] (score 1, diepte 3 OP) Awesome will look into it.
[cp772p1] (score 1, diepte 1 OP) Very expensive. But if they're worth it I may look into it. Cheers
[cp776ax] (score 1, diepte 1 OP) Seen similar to this. May try to ladies version
[cp77104] (score 1, diepte 1 OP) These sounds like a dream! Will look into them
[cp74btz] (score 1, diepte 0) Get ruined
[cp776p1] (score 1, diepte 1 OP) Great advice. Thanks :).
[cp75de1] (score 1, diepte 0) I rock redwings or vans. Dependent on season. I think good fit and normal comfort come heavily in to play. And solid floor mats.
[cp775an] (score 1, diepte 1 OP) See I currently were vans or vans pumps and that's what seems to destroy me. I feel like they just don't support my feet at all and can feel the arch in my foot get shooting pains
[cp76qfi] (score 1, diepte 0) Docs. Non slip, they stand up to anything, look sharp, and once broken-in - feel like butter.
[cp7llt2] (score 1, diepte 1 OP) I wore nikes for a while and it helped but I couldn't afford to keep replacing them. Maybe I need to suck it up and just pay it
[cpapuhp] (score 1, diepte 0) [These](http://www.duluthtrading.com/store/product/mens-oiled-leather-wild-boar-mocs-56203.aspx) are what i like to use.  Bartended for a long time and these have served me the best.
[cpky4lf] (score 1, diepte 0) Skechers work seem good so far bit this is my first gig and first shoes I've tried.

