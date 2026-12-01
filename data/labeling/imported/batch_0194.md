# Label-batch batch_0194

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
Schrijf het resultaat naar `batch_0194.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1wwqico, pu3juu, rslv90, 1qzbx0s, 1uvxpd2).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1wwqico ===
SUBREDDIT: r/BuyItForLife
DATUM: 2026-10-03  SCORE: 28  REACTIES: 53
TITEL: What a good work shoe for hours of standing?
POST (source_id=post):
I'm in need of a good work shoe that I can stand in for 8 hours of work. I'm a door greeter at Walmart who comes home with aching feet. I even use Power Step insoles and they (my feet) still hurt after several hours. Aby help would be appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pdmqk8y] (score 47, diepte 0) Eight hours on concrete is a different problem than what insoles fix, the shoe itself has to be stiff so your foot isn't gripping and flexing all day, soft squishy soles feel great for an hour and then your arch does all the work. Get something with a rigid shank you can barely bend by hand and rotate two pairs so the foam recovers between shifts.
[pdmqki4] (score 32, diepte 0) I would recommend going to a running store and have them do measurements and analysis of you feet.

They can provide you with some good intel and recommendations based on your feet and stride.
[pdmvpc2] (score 21, diepte 1) Im on my feet all day and I went to a place that does all that. Got me some Brooks sneakers and 90% of the Plantar fascittis that I had in both feet was gone in about a week and a half. Ive been buying a new pair once a year ever since.
[pdmsdta] (score 19, diepte 1) What a difference rotating shoes made in my life.
[pdmr1xw] (score 15, diepte 0) You need two pairs of the same shoes. You need to alternate pairs between days. Remember: you are paying money for cushioning so you don't pay with your joints. 

You need new shoes as soon as cushioning goes. You will never have a buy it for life pair. Use money to buy pain free joints.
[pdmvgmw] (score 12, diepte 0) I'm on concrete for 9+hrs also. Mix of standing and walking around. I would try boots vs shoes. I have several pairs of Red Wing boots and a pair of Nicks on order. I prefer wedge soles for concrete. My favorite pair are 1907s from Red Wing. 3 years in and they're still in great shape. 

I avoid squishy shoes. Might feel good on your feet right away but that softness can mess up your feet, knees and back if your standing alot.
[pdn92oi] (score 9, diepte 2) My shoes went from lasting 6 months tops of everyday wear to years now that I have a few different pairs of each kind of shoe. Sounds crazy but I have my Merrills from 2017 that still look and feel new but have a ton of mileage on them. This is a great life hack
[pdmsbny] (score 9, diepte 0) Dude, buy boots not shoes
[pdmtpf5] (score 9, diepte 0) Get some compression socks to go with whatever shoe you get.
[pdmqngb] (score 6, diepte 0) hoka bondi - if they’re compliant with your dress code
[pdq6b34] (score 5, diepte 0) S.A.S. San Antonio Shoemaker. On the higher end but last 20 years.
[pdmt30x] (score 4, diepte 2) Right? It's wild how much of a difference it makes, they just last so much longer that way.
[pdna09l] (score 4, diepte 1) They make an all black pair that can slip by some dress codes.
[pdn8pca] (score 4, diepte 1) I try to tell ppl this all the time. I have a lot of shoes and I wear them all. I rotate my shoes. It helps my feet and my shoes aren't wearing down as fast.
[pdrqnk7] (score 3, diepte 3) I believe it. I bought an extra pair on a whim, and I dont even remember when. A few years ago?

It is absolutely worth it.
[pdmqr5t] (score 3, diepte 0) Hoka Bondi SR
[pdt506k] (score 2, diepte 2) Yep, mixing it up really does help with that muscle fatigue, especially after the second hour.
[pdp45tw] (score 2, diepte 1) Second this if you're looking for sneakers. Fleet Feet is the store unused last. 

For another option, I worked at an airport and walked miles every day on concrete. I used to rotate between Merrell Moab and Redwing lace up boots with a kind toe box, both with vibram soles. IMO, the vibram soles are the key. The redwings lasted me years.
[pdmri17] (score 2, diepte 0) Altra Via Olympus, Hoka Bondi or Brooks Ghost
[pdnhwj7] (score 2, diepte 1) i stand a lot of work and i had a bad case of planter, i got some redwing boots and i'm golden. i rotate between running shoes,
[pdmvzk4] (score 2, diepte 0) Brooks gel shoes. 

My brother is an ER dr (36-72 hr shifts) and he swears by these. My PT also recommended those specific shoes for me when I had an ankle injury. They offer good cushioning and support and eventually mold to your foot’s shape.
[pdmzvlh] (score 2, diepte 0) Ecco for retail jobs.
[pdn2luw] (score 2, diepte 0) I've gone through a lot of shoes trying to solve this problem. I ended up with Hoka Bondi and New Balance 1080.
[pdnakax] (score 2, diepte 0) Kuru
[pdp8jzu] (score 2, diepte 0) Oofos
[peqeaw2] (score 2, diepte 0) can you wear sneakers? if so new balance is the way.
[pdmplgn] (score 1, diepte 0) Hello /u/Nameuser1939! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[pdmplfd] (score 1, diepte 0) Hello /u/Nameuser1939! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[pds120a] (score 1, diepte 1) I second this about rotating shoes but I would add not to get the same shoes.
[pdms8ip] (score 1, diepte 0) Brooks or Hoka! Go to store and wear both normal size and wide side and find which ones is the best.
[pdmsulr] (score 1, diepte 0) Used to wear hookah as my cooking shoes, the wide fit, they have a nice thick sole, and they're non-slip. 

My other recommendation is more pricey, go to the feet doctor, to get proper insoles, custom made, that plus the hookas saved my feet, after working 12hrs or 15hrs.
[pdotz53] (score 1, diepte 1 OP) I did that insole thing. It hurt like hell, did it for 1 whole day, the next day I tossed them.
[pdqewba] (score 1, diepte 2) It usually hurts because ur feet aren’t shaped correctly and it’s forcing ur foot to sit how it’s supposed too. After a few days of consistent wear it should stop hurting.
[pdmyvcy] (score 1, diepte 0) Make sure the shoes are roomy.

As I've gotten older, my feet ache a bit more from spending a few hours on them.  A few years ago I bought a pair of Merrell Moab 2 boots.  My regular shoes died and I ended up wearing the Merrells as everyday shoes for a few weeks.  I found to my happy surprise that my feet felt a *lot* better after spending an afternoon walking around in them than when I did it in my regular shoes.

I realized that it was because the Merrells are very roomy, so my feet weren't being squeezed.   They're roomy for two reasons.e  

First, my feet are generally a little wider, and Merrell has an extra wide size that really is extra wide.  

Second, in addition to getting the extra wide size, I also upsized half a size, because I had planned to be wearing very thick socks with them, which I wasn't doing for the everyday use.  

Also, Merrells are very well regarded in the hiking community and have very good sole support, and good insoles.
[pdnck7m] (score 1, diepte 0) Does your employer not provide a fatigue mat? If not, request one. It's a health and safety thing. Also get good shoes. I'm in the stiff sole, good arch support camp.
[pdotpcs] (score 1, diepte 1 OP) I work at a Walmart as a door greeter. They won't provide a fatigue mat.
[pdol0zm] (score 1, diepte 0) Hoka Bondi 9 shoes.
[pdp1gsn] (score 1, diepte 0) Ariat boots work well for me in the music industry where 8-16 hour on my feet days are quite common
[pdqb23j] (score 1, diepte 1 OP) ?
[pdqs1ai] (score 1, diepte 2) [https://www.oofos.com/?srsltid=AU7gw4UrmkkYCAF7rXJoarTxzOP4awrqe83Qjj9mRCwpCJEjeikCA5Gs](https://www.oofos.com/?srsltid=AU7gw4UrmkkYCAF7rXJoarTxzOP4awrqe83Qjj9mRCwpCJEjeikCA5Gs)
[pdpeud5] (score 1, diepte 0) Didn't know door greeters were still a thing after COVID. They need to bring back 24 hour Walmarts
[pdpf6qy] (score 1, diepte 0) Adidas Evo SL
[pet2btt] (score 1, diepte 1) BINGO. This is the one I was going to suggest. For people who work on their feet, there is no other. Expensive but worth every penny. And they last a long, long time, too.
[pds5kvc] (score 1, diepte 0) Mephisto Match.
[pdt63vn] (score 1, diepte 0) no one shoe will solve this problem. 

bring a second pair of shoes to work and swap out at lunch time. swap fresh socks too and you'll have a new lease on life. 

i work manual labor, often on concrete or rough terrain, for 12-14hr days.
[pdvlfoi] (score 1, diepte 0) New on the job? Maybe need to get adjusted to stand. I once started working in a warehouse, used to drive car all day. Took three months for my feet to stop hurting. Worked in safety shoes.
[pdwl0c6] (score 1, diepte 0) Dansko. I used to be a chef. The clogs aren't for all feet, nor is the look for everyone, but they have always been my go-to when I have to work mostly standing. They make many styles if clogs aren't your thing. I think they even make sneakers?

I also used to wait tables. Earth were my favorite; I had some Ecco euro-style low profile sneakers that were fantastic.
[pe9esbr] (score 1, diepte 0) Hoka Bondi 9. They are made for kitchen and medical staff. I am one of those things. They are worth the money. Easier on the feet, knees, and back. I will buy another pair when these die.
[pdmsb6w] (score 0, diepte 0) I heard those nurses shoes are the way
[pdnbjv9] (score 0, diepte 0) A true buy it for life option would be a good pair of Goodyear Welt boots with a wedge sole.
[pdngzhl] (score 0, diepte 0) I'd recommend insoles over specific shoes
[pdnxzze] (score 0, diepte 0) I'd go with a platform boot if you're walking around on hard floors all day

=== THREAD pu3juu ===
SUBREDDIT: r/Frugal
DATUM: 2021-09-23  SCORE: 305  REACTIES: 53
TITEL: Found this while buying new hair ties. Placed a few feet apart on the busy wall. I bet most people wouldn't have noticed. I almost didn't. ($2 vs $1.50)
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[he07fjq] (score 96, diepte 0) I wonder if they're actually good though. I find that ones like that usually snap within a few uses.
[he0d0rz] (score 76, diepte 0) Might be that white are less popular because they don’t blend.
[he135mm] (score 60, diepte 0) Real frugal tip: have your mom put a new giant pack in your stocking every year for 30 years. I have hundreds of the things.
[he0efbo] (score 50, diepte 0) If you ever want to try some hair ties that last forever, I got a sample of the invisibobble hair ties (the ones that kind of look like old phone cords) a couple years ago and I have used basically nothing else since. I got a variety pack of the different kinds they make and that’s all I ever use - holds up my long, thick, heavy hair perfectly. Never had one break, and when they stretch out, heat brings them back to life, I just leave them in the shower. It feels nice having hair ties that don’t break and aren’t disposable!
[he0ej6d] (score 45, diepte 1) Yeah, I don’t buy anything but the black ones because of my hair color. Like, I would use all 40 of the black ones but would be wasting money in the other pack because I wouldn’t use the other half.
[he2mlmt] (score 44, diepte 2) It doesn't matter, they will each go missing within a week except for one brave soldier that will cling to your wrist forever stretching out longer and longer while the others desert you and are found batted around the kitchen by your cat
[he08ezl] (score 43, diepte 1 OP) They aren't amazing, sometimes the glue is shit, but a pack lasts me quite a long while. Considering Goodie brand is like 4x the price at Shoppers, I'm a bit of a frugal jerk when it comes to hair ties lol
[he0gen8] (score 25, diepte 2) Thanks, that's what I was missing. Thought it was just misprinted.
[he0amwe] (score 24, diepte 1) There are white ones behind the black ones
[he25imh] (score 19, diepte 2) Plus I’m sure Goodie is better BUT usually I lose them before I can test the longevity anyway. Therefore, I always go for the cheapies ha ha
[he0yn05] (score 15, diepte 0) I shave my head to reduce expenses on hair products and cuts.
[he0a1vg] (score 14, diepte 0) I saw similar at Dollar General the other day. Then I saw that the larger packing was for thick hair, and the bands were thicker (maybe larger?). Idk if that's what you're seeing.
[he0a2e7] (score 14, diepte 0) The one that's $1.50 only has 20 on it, though.
[he1aio9] (score 14, diepte 0) I'm confused, they both say 40 pcs
[he0fzgr] (score 11, diepte 1) Seconded! Also interesting to know you can shrink them back a bit, I will try this in the future.

Been using mine (albeit off-brand) for years now with quite thick and long hair and haven't had to buy new hair ties since. As a blonde the transparent colour is also a nice bonus, but I know they also make dark brown or black ones.
[he1shlq] (score 11, diepte 2) That’s on you for the shitty pic
[he08ltl] (score 10, diepte 2) I can't get the Goodie brand to last me a long while lol
[he1umyt] (score 10, diepte 1) I do this but with Sonicare toothbrush heads lol
[he1bd7y] (score 9, diepte 1 OP) Yes both have 40 ties. The pack on the right has 2 rows of 20. But there's a 50c difference in price for the same amount.
[he2a2ro] (score 9, diepte 0) The cheaper ones are white and I would pay more for all black hair ties. I think the white ones wouldn't be used by me at all.
[he15xej] (score 8, diepte 1) I need more of these myself! I switched to invisibobbles due to wearing my hair curly and treating it right starting 2 years ago. I too have thick heavy hair that I keep long until I donate it. It's nice not having breakage but also having good hold: pony tails, buns and braids. If I want to have one on hand, I don't have to worry about it squeezing my wrist to oblivion just in case 😂
[he1r2fv] (score 8, diepte 1) I love my invisibobble! You can actually shrink it back by placing it in a cup of boiling water. I bought a three-pack 2.5 years ago and still use it daily.
[he2ry04] (score 8, diepte 0) What will you do with all the savings?
[he0acn7] (score 7, diepte 1 OP) Nope same size and thickness, literally only difference was the other 20 on the back were white (or another mix).
[he0s54x] (score 7, diepte 2) They even make scrunches with these as the inside part that actually holds your hair - I got one in the variety pack I bought. I haven’t been a scrunchie person since middle school but if I had more that held my hair that well I might be.
[he2diba] (score 6, diepte 2) The Goodie brand goes on sale for $1 every once and awhile at Walgreens. I use my employee discount and it’s $0.93. I do use them daily and one pack has lasted me a few years.
[he2abbe] (score 6, diepte 2) I will warm them back to shape in future. They are much better than hard hair ties
[he12l56] (score 6, diepte 1 OP) I'm honestly sooo tempted at times lol
[he0v78p] (score 5, diepte 0) Maybe it's just me, but I don't care about $0.50. I live extremely frugally but I don't worry about anything less than $2 because it's meaningless at the end of the year.
[he136t2] (score 4, diepte 1 OP) There's a 2nd row of 20 behind the first row but they're white. Not mislabeled at all
[he3gw85] (score 4, diepte 1 OP) Sorry no my fault there's a 2nd row of 20 on the back sticking out a bit on the right
[he4dnea] (score 4, diepte 0) The real frugal picks them up from the curb/street, on an average walk you will definitely find one or two. Sanitize and good to go.
[he2wrns] (score 3, diepte 2) I can relate to this on so many levels. If I wouldn't look like uncle fester with boobs, I would have done it already. I have no love for my hair.
[he1337o] (score 3, diepte 0) Looks like a mid labeled 40 pack. All I count is 20 on the buck fiddy.And now I read a comment further below. Fml
[he3k1wk] (score 3, diepte 1) My mum does this for me too..never run out. She also puts nail files and packs of pens.
[he3evgn] (score 3, diepte 0) They both say 40pcs..
[he4fov2] (score 3, diepte 0) My hair breaks so many of these that I stick by one brand and have a lil container with them where I put them back in.
[he075jv] (score 2, diepte 0) Hey MrRobotsBitch, thank you for your image contribution! We like to have discussions here on r/frugal. To avoid your post being removed; 

**If you're posting something you made, repaired or refurbished**, please leave a top-level comment under your post explaining how or why you went about it, how much it cost, how much time it took, etc., and share the recipe or materials needed. 

**If you're posting a general image**, please leave a comment explaining how it relates to frugality and any other details you'd like to share! Thank you for participating in r/frugal!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Frugal) if you have any questions or concerns.*
[he0am6k] (score 2, diepte 2) Interesting, and good eye!
[he0q06s] (score 2, diepte 0) I've never had to buy these before, not sure where they come from...

I think i subconsciously steal them
[he1ea3x] (score 2, diepte 0) The 1.50 one only has 20 on it.
[he2q1a2] (score 2, diepte 0) For even cheaper (free) hairties: cut an old sock in bands!
[he38jtn] (score 2, diepte 0) If the way you're valuing your time makes this post $.50 worth you're not being frugal
[he3oe8l] (score 2, diepte 1) You have to allot time for entertainment, however it may (or may not) look to you.
[he3a96r] (score 2, diepte 0) the one on the right only has 20 though… right?
[he3sy3t] (score 2, diepte 2) oh haha I totally didn’t see it
[he3gtdi] (score 2, diepte 1 OP) Yes and a 50c difference for exact same amount
[helfu5i] (score 1, diepte 3) Edit: And how the hell did he find a fuchsia colored band?!!?! I didn't even buy that color! ,🤮😱🤢🤯
[he64qep] (score 1, diepte 1) That might be the true frugal hack. 😅 I go through packs so fast- either because my hair is so thick they break, my children "borrow" them, then lose them, and I think sometimes, they must disappear on their own.
[he1hc5w] (score 1, diepte 1 OP) There's a second row of 20 behind. I really should copy and paste the same response.
[he2891k] (score 1, diepte 1) I think this crosses the line past frugal into icky.
[he3gzti] (score 1, diepte 1 OP) I mean sure if I made a single trip to a single store for a single item. Which I didn't....
[he0a8f2] (score -1, diepte 1 OP) No? There's another row on the back and it clearly says 40 pcs on both...

=== THREAD rslv90 ===
SUBREDDIT: r/pharmacy
DATUM: 2021-12-31  SCORE: 16  REACTIES: 53
TITEL: What are your go to dress shoes that are comfortable to stand in all day but still look nice?
POST (source_id=post):
On rotations at the moment and my last few sites required professional dress. About 12 weeks in and wearing normal dress shoes are killing me. Any recommendations on some nice looking shoes that don’t kill your feet? I’m a guy but if any female pharmacists have some recommendations they’re welcome as well!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hqnk08j] (score 27, diepte 0) Yeezy Red Octobers
[hqob7p5] (score 23, diepte 0) Nope nope nope. I wore black tennis shoes to every single rotation that required “professional dress” but still  required me to walk around or be on my feet all day.

No one noticed. And if they do tell them you don’t have the money to buy new dress shoes with arch support as you have a foot problem. Case closed
[hqn9yk9] (score 16, diepte 0) Cole Haan Zerogrand shoes are pretty comfortable. On the spectrum of dress shoes, they’re not overly expensive either.
[hqnahnj] (score 12, diepte 0) Throwing in the 2nd vote for Cole Haan Zerogrand. They’re super stylish (for men and women) plus really comfy.
[hqnewdz] (score 10, diepte 0) Ecco
[hqp4wdv] (score 8, diepte 0) But for real, what are the actual employees at your rotation site wearing? I’ve never met a pharmacy employee who wears dress shoes on the job. Unrealistic expectations.
[hqpkoh7] (score 7, diepte 1) One of my preceptors said no sneakers allowed. Imagine my horror when I saw him pull up in sweatpants and sneakers 👁
[hqnzgdo] (score 5, diepte 1) The only correct answer
[hqohxdv] (score 5, diepte 0) Inserts into shoes matter more imo. But also, just get a stool. Ask for forgiveness not permission
[hqr69vg] (score 5, diepte 2 OP) This. None of them actually dress this way but expect us too. Not much I can do about it unfortunately
[hqrlu9o] (score 5, diepte 3) Suck it up during rotation to please your preceptor but wear whatever fucking shoes you want to work after graduation. Your feet will thank you and your patients don’t give a shit/would never notice what shoes you wear as long as their norco is filled on time.
[hqnu7cm] (score 4, diepte 1) 100% agree. Wore them as a student and still whenever I cover for a clinical specialist rounding up on floor. I got a black and brown pair so I’m always comfortable while stylin’
[hqna8py] (score 4, diepte 0) This gets posted like once a week. Just search this sub for "shoes" and you will find literally dozens of posts about this. I'm sure there are good recs in there.
[hqnbwvp] (score 4, diepte 0) Dansko.
[hqnfgct] (score 4, diepte 1) I will second Ecco.
[hqni5ga] (score 4, diepte 0) Crocs in black
[hqroage] (score 3, diepte 1) ….anyone wearing crocs 🚩
[hqnt39u] (score 3, diepte 0) Whatever Italian leather dress shoes on sale at Nordstrom rack.
[hqpbm76] (score 3, diepte 1) same lol
[hqrocw7] (score 3, diepte 1) I wear dress shoes on the job! 😒
[hqnopno] (score 2, diepte 2) ecco helsinki
[hqr62ga] (score 2, diepte 1 OP) Lmao. I actually have 500s, 350s and foam runners. My preceptor might send me home in the foam runners though!
[hqntcx0] (score 2, diepte 0) Dress shoe? Cole Haan. Any shoe? Hoka one one.
[hqnzex3] (score 2, diepte 0) Wolf and Shepard. They are made to be an athletic type of dress shoe and it literally molded to my feet after 1 day
[hqpcncm] (score 2, diepte 1) This is the way.
[hqpyxde] (score 2, diepte 0) Retail currently here but even during all my various rotations, though it was professional dress, it was comfortable shoes. I'd think you could ask them to be sure they're okay with that, but mine always were and I still wear comfy tennis/gym shoes to this day. Especially with how long you're on your feet.
[hqqh5cz] (score 2, diepte 0) Cole haan zero grand my friend. Looks good and still pretty comfortable for dress shoes
[hqrg3bm] (score 2, diepte 0) Clarks
[hqpbjtu] (score 1, diepte 1) this! my favorite dress shoes for comfort
[hqpgv3s] (score 1, diepte 1) Sitting at work in mine right now! Usually I wear AEs since I don’t have to do much standing or walking most days, but today felt like a comfy day.
[hqt9ztk] (score 1, diepte 1) I’m not sure if their quality has gone down and they’re just riding old coattails of the past, but I’ve recently bought these and they are a massive disappointment of suck.
[hqr8bbw] (score 1, diepte 1) Anything Cole Haan is the right answer for dress shoes
[hqot96x] (score 1, diepte 2) Third Ecco
[hqnswkb] (score 1, diepte 0) A recommendation that I got (but haven't tried) is Ascent foot ware, it's an Australian brand so may not be suitable depending where you live.

https://www.ascentfootwear.com.au/work
[hqroee8] (score 1, diepte 1) Yassss
[hqnxysd] (score 1, diepte 0) I got a pair of Blundstone shoes. They look just like the boots, but don't cover the ankle. I love them so much I picked up another pair in a different color.
[hqodkx5] (score 1, diepte 0) Whatever it is I get Dr Scholls inserts
[hqpur4q] (score 1, diepte 1) A stool? What store has time for anyone sitting on a stool? All of your employees or coworkers seeing you on stool will create resentment fast.
[hqssap0] (score 1, diepte 2) Nah, we have 4 stools. Everyone is happy. Our dm actually just was talking to us the other day about how we have good vibes and atmosphere from our team dynamic
[hqovf41] (score 1, diepte 0) All birds. Trust me
[hqpvdar] (score 1, diepte 1) They are pretty good, for 20.00 more the nike pegasus are way more comfy. However I put my sneakers to extreme use averaging 16k+ steps a day. Allbirds give me blisters. My addidas NMD1s do a better job than the allbirds too
[hqpv3ol] (score 1, diepte 1) 5 - 6 years ago and all men wore dress shoes the pharmacy. Tech or Pharmacist. 

Now the Nike Pegasus 38s are the softest shoes you ll ever find since you can wear sneakers with scrubs.

For dress shoes: you need to get semi decent ones- cheap ones will hurt your feet after 8-12 hrs of standing
[hqp8bwg] (score 1, diepte 0) Insoles will fix your feet and make you happy. I learned I had high arches when I stepped on the machine at the red wing store. The insole looks insane but my feet felt great
[hqroh7c] (score 1, diepte 1) Ooh link plz
[hvmsb74] (score 1, diepte 2) https://www.redwingshoes.com/accessories/footbeds/

They have a machine though go to the store and stand on it
[hvncter] (score 1, diepte 3) Ooh I’ve never seen these before thanks!
[hqpw27h] (score 1, diepte 0) Rockport are pretty good, I only wear them if I have to though. 

I rotate shoes & even swap them at lunch if my feet are hurting.
[hqqqnu3] (score 1, diepte 0) I’m a woman but I exclusively wear Klogs. I also wear puma arch support socks. Without that combination I’m trash and with that combination I have 0 leg or foot pain even after multiple 12 hr shifts in a row.
[hqqrwwz] (score 1, diepte 0) Have all black sketchers go walks
[hqro6sp] (score 1, diepte 0) I wear dress shoes to work …I also put ortho supports and wear compression socks (yes I’m able to stand comfortably with my Todd English dress shoes)
[hqrxk3o] (score 1, diepte 0) Mens thermoball traction mule V 

https://www.thenorthface.com/shop/mens-thermoball-traction-mule-v-nf0a3uzn I have the black ones and manager hasn’t said I can’t wear them soooo
[hqv9olm] (score 1, diepte 0) Join the Cole Haan club

=== THREAD 1qzbx0s ===
SUBREDDIT: r/VetTech
DATUM: 2026-02-08  SCORE: 50  REACTIES: 53
TITEL: Advice Needed: what are your thoughts on dehydrated, poultry feet?
POST (source_id=post):
I’d like to make this into a summer entrepreneurial / educational project and I was wondering you guys thoughts on this? 

This is what I know and that I’m considering: 

\- Strictly for pups older than 6 months or at least pups with adult teeth 

\- blanching for 5 minutes before dehydrating for 24 hours 

\- removing nails 

\- drying until crunchy (avoid bending) 

\- good for teeth

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o49n64f] (score 153, diepte 0) Lmao I grew up eating chicken feet and I was so confused as to why this was on the vet tech sub for a minute
[o49ygsy] (score 33, diepte 2) But cooked bones are the ones that splinter....
[o49pji8] (score 32, diepte 0) I couldn't. Is there nutritional value? Do they splinter? I can see these splintering and causing issue in the mouth or stomach.
[o49wpss] (score 29, diepte 1) Great in soup!
[o4a01ra] (score 23, diepte 2) Chicken feet dont have teeth
[o49vy4v] (score 22, diepte 1) I havent had them in a while but humans eat them too
[o49xvw6] (score 21, diepte 1 OP) My neighbor said the same thing, it sparked my idea on why I would like to push teaching people how to make it themselves. There’s a lot of dogs with poor dental health and long nails, if they cut the nails on the chicken feet, they’ll probably be able to cut the nails on their dogs.
[o4aqhkq] (score 17, diepte 2) yeah I’m not wasting perfectly good chicken feet on the dog, I’m making a big pot of chicken stock
[o4aevo2] (score 16, diepte 1) Chicken feet is extremely rich in collagen, and it has glucosamine, chondroitin, and calcium plus other vitamins.
[o49yrc4] (score 15, diepte 2) Do humans eat them whole? Or just the tissue. Sorry, Ive been vegan for a really long time (since I was 16) and have no idea about this type of thing. Also raised on canned foods and casseroles.
[o49v11a] (score 11, diepte 0) Looks like mealworms! Dont have any other input.
[o4a0hpg] (score 10, diepte 1) Cooked bones should never be fed to dogs.
[o4aoui6] (score 9, diepte 3) Or squirm.
[o49n9wj] (score 9, diepte 0) i have no experience but my interest is piqued.
[o4a3oj7] (score 9, diepte 3) Looks like there's one bone that doesn't get eaten- https://youtube.com/shorts/MhvHQmCpMAA?si=kW0-b6dZyvL-BCyR *that's a video of someone cooking and eating chicken feet, if you don't want to see it, don't watch!* I've never had them or seen them eaten until now.
[o49wgpm] (score 9, diepte 0) Not all dogs like them. 2/3 snubbed chicken feet while my ravenous lab that ate everything loved it. They were frozen so maybe it was the texture
[o49z99g] (score 7, diepte 3 OP) Good point, I’ll focus on that.
[o4a2yhl] (score 6, diepte 0) My dogs love dehydrated chicken feet, but I don’t know that I would make them myself. 

Usually it only takes them a few minutes to eat the feet so it’s more of a treat & less of a “health” thing for me. 

When you say they’re good for the teeth - do you mean they help keep the teeth clean? Or just have vitamins/minerals/health benefits that support healthy teeth? I feel like the only dental chews that truly help keep my dog’s teeth clean (since I absolutely will never brush their teeth regularly) are the purina fake rawhide dental chews. One every other day (sometimes closer to every 3 days) for both a 4y/o & 7y/o and neither one has tartar build up.
[o4bu6tt] (score 6, diepte 1 OP) That’s not an issues because it will be blanched.
[o4a0yy2] (score 5, diepte 2) Bones aren't always good for teeth.  We see broken teeth from bully sticks and bones all the time.  Bird bones are probably less of a risk, but the splintering would be a concern.


Besides, chewing is meh for dental health.
[o49yedd] (score 4, diepte 1 OP) That’s funny, I work with NHPs and I just gave them meal worms with their snack. I will not use this photo, thank you!
[o4a47vc] (score 4, diepte 0) i gave them to my dogs for a long time! they don’t splinter if they’re dehydrated. i just trimmed the nails before dehydrating.
[o4aeg77] (score 4, diepte 0) My dog unfortunately gets stomach upset/vomiting from them. As well as any bully sticks, other big chewies. He loved them the few times he’s gotten them though!
[o4cdlut] (score 4, diepte 1) definitely be careful with raw around any animal that eats raw. they may not be symptomatic but they can transfer diseases to YOU 

don’t let them lick your mouth or sleep in the same bed/bkanket/ pillows as you. you are at a risk for getting salmonella. 

if you don’t want to believe me whatever lol. it’s your life not mine hahah. please be careful 🙏
[o49zizg] (score 3, diepte 4) I edited my reply when I read more. I don't do any raw besides freeze dried shrimp and salmon. Contamination is just too risky.
[o4bje6r] (score 3, diepte 2) Large! He’s an 74lb Lab/Collie mix
[o4ad6yg] (score 2, diepte 3 OP) Thank you so much for explanation!
[o4ap9ez] (score 2, diepte 3) I once saw a dog with a bone impaled in the roof of her mouth that the ō only noticed when it started to smell, several days after she stopped eating.
[o4bg8ec] (score 2, diepte 4 OP) What kind of bone was it?
[o4bti88] (score 2, diepte 6 OP) What bone?
[o4a0e05] (score 2, diepte 1) Hey they use that as a hypoallergenic food protein now! My dog loves the Jiminy insect based treats! She's allergic to chicken and beef, so it's nice to find an option that is free of all traces.
[o4a8nlr] (score 2, diepte 0) I had this yesterday! Delicious, good amount of collagen as well
[o4fw0o6] (score 2, diepte 2) Definitely not something I would recommend to people, since an improperly balanced diy diet is more dangerous than some of the worst kibbles out there, and I wouldn't want to be responsible for that 🤷‍♀️ When people ask what I feed my dogs, I'm truthful, and always stress that it's not easy. 

I do follow the whole prey model, though, since I'm able to source quality, healthy, live rabbits 1$/lb, that we have to dispatch ourselves & freeze. My male is sensitive to what the rabbits eat (alfalfa, for example) so we have to remove the digestive tract. 

We also do whole quail, and add in other protein sources like pork, goat, & lamb, as well as venison & bison.
[o4bx2jc] (score 2, diepte 2) Interesting, thank you!
[o4fttmx] (score 2, diepte 0) I give a raw frozen chicken foot to my dog every day and have for the past 10 years, they are great for cleaning their teeth and a wonderful source of glucosamine and chondroitin. You can buy em in bulk at most Asian markets or Walmart.
[o49kqfx] (score 1, diepte 0) Welcome to /r/VetTech! This is a place for veterinary technicians/veterinary nurses and other veterinary support staff to gather, chat, and grow! We welcome pet owners as well, **however we do ask pet owners to refrain from asking for medical advice**; if you have any concerns regarding your pet, please contact the closest veterinarian near you.

Please thoroughly read and follow the rules before posting and commenting. If you believe that a user is engaging in any rule-breaking behavior, please submit a report so that the moderators can review and remove the posts/comments if needed. Also, please check out the sidebar for CE and answers to commonly asked questions. Thank you for reading!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/VetTech) if you have any questions or concerns.*
[o4blkbb] (score 1, diepte 5) Iirc it was a chicken bone.
[o4btmpc] (score 1, diepte 7) It was over 20 years ago, I don’t remember more than the basics.
[o5pikzs] (score 1, diepte 2) Hahaha I love all the things they use for hypoallergenic food. Always thinking up new solutions.
[o49wz77] (score 1, diepte 0) They're fine to have boiled and add to food but can splinter or cause tummy upset in some dogs.
[o4cd41f] (score 1, diepte 1) CET chews and oravet chews have active ingredients that fight against plaque. 

often the treats that “help dental health” by “rubbing the plaque off the teeth” can cause dental harm by running down the teeth. 

i’m not sure if chicken feet are rough enough for that or if they’re not rough enough and won’t last long enough to do anything. not sure ab the dental health.
[o4k0vm3] (score 1, diepte 2) The purina treats I’m referring to are a VOHC accepted product and similar to the CET rawhide chew. And yes, the active ingredients are what is making the difference, which is why:

My question was why the OP thinks chicken feet are good for dental health. 

Reference to the duration of chewing was simply that if I’m looking for a chew that’s going to provide a health benefit (mental engagement) it’s not going to be a chicken foot. They fall into the category of weird but exotic treat.
[o4a4dzm] (score 1, diepte 0) IMHO I dont like the way they look and would keep me from touching them. They seem like they would smell bad and make me puke a little.
[o4a9cr3] (score 1, diepte 0) I gave my dog raw ones as a treat a couple times. Grosses me out too much but he loved it lol

I’ve given my cats freeze dried minnows and chicken hearts too. Had no issues.
[o4cdh1w] (score 1, diepte 1) definitely be careful with raw around any animal that eats raw. they may not be symptomatic but they can transfer diseases to YOU 

don’t let them lick your mouth or sleep in the same bed/bkanket/ pillows as you. you are at a risk for getting salmonella. 

if you don’t want to believe me whatever lol. it’s your life not mine hahah. please be careful 🙏
[o4cy78r] (score 1, diepte 2) Fully aware of all the risks. It was two occasions, both were fully supervised and I knew the source of the meat directly. My pets do not eat raw diets, and never will as a sole meal plan.
[o4alxpb] (score 1, diepte 1 OP) Do you have a small or large dog?
[o4aisxl] (score 1, diepte 0) I love them so do my dogs lmfaooo.
[o4ajvoc] (score 1, diepte 0) 🤢
[o4fumez] (score 1, diepte 1) Took too long to scroll and find another fellow raw feeder. Good on you. So much misinformation out there.
[o4auugf] (score 1, diepte 0) How will you test for salmonella and other bacterial contaminants?
[o4gv6gz] (score 1, diepte 0) Correctly me if I'm wrong but I've not seen much evidence that they're actually good for teeth. Now they can make a good treat for some dogs but I find it kinda shady when people claim things are good for dental health without rigorous studies to back it up. There's nothing wrong with just a good treat it doesn't have to be super healthy or have benefits.
[o4r1vv4] (score 1, diepte 0) Your post is being removed due to it not being related to veterinary medicine.
[o4cfa23] (score 0, diepte 2) I'm aware of the dangers 👍 My vet is also aware.

I work in the professional animal field, and I never recommend raw to clients due to the numerous risks. Thankfully, it's just me & my partner, and we are both child free, so no risk of little kids getting their hands and mouths on things they shouldn't. We also have a separate deep freezer and meat grinder just for the dogs. 

One of my dogs has a carbohydrate allergy (sweet potato, rice, wheat, soy, legumes, and more) as well as to poultry, beef, & white fish. He breaks out in weeping eczema if he gets something he shouldn't. Fun times
[o4ak76f] (score -1, diepte 0) Not a vet, but I am a raw feeder. When it comes to bones, of any kind, it's really important that they are raw and size appropriate. Any animal that weighs more than 30lbs, I wouldn't touch anything weight bearing or dense(legs, femur, hoof, knuckle, antler). Weight bearing bones are incredibly dense and can break teeth. This includes most bones sold at petstores & even at butchers.

Want to make sure the bone has plenty of meat on it to cushion between it & the teeth. Those smoked rib bones sold at petstores are stripped of meat, and dehydrated, making them harsh and at risk of splintering. 

Size appropriate, a chicken foot is likely too big for somw toy breeds like yorkies, and a better option would be a wing tip. 

That all being said, this is really only for healthy dogs & healthy families. If someone is immunocompromised, any kind of raw meat can carry risks of bacteria, that the dogs can spread with saliva & fecal waste. Always wash hands like you would do when handling your own food.
[o49ybg3] (score -11, diepte 1 OP) The main thing I learned is that they’re good for joints and teeth. They could splinter if it’s not cooked and dried properly.

=== THREAD 1uvxpd2 ===
SUBREDDIT: r/Target
DATUM: 2026-07-14  SCORE: 23  REACTIES: 53
TITEL: First retail job—help me survive my feet and back! 😭
POST (source_id=post):
I need advice! I recently started working as a GM at Target, and my Converse are absolutely killing my feet after my shifts. My bra is also so uncomfortable by the end of the day because it keeps riding up every time I lift something.

Since I’m constantly walking, pushing heavy carts, and lifting throughout my shifts, I’m looking for recommendations for:

Comfortable shoes that can handle walking, heavy lifting, and long shifts (bonus if they’re also good for the gym or cardio after work!)

Compression socks (are they actually worth it?), and what are those socks that have individual toe slots? Are they worth trying?

Comfortable work pants that fit Target’s dress code. I don’t like anything too tight, so I’d love recommendations for loose or baggy styles that are comfortable to move around in.

Comfortable shirts that follow Target’s dress code. I don’t mind either short sleeves or long sleeves—I just want something cute, breathable, and comfortable.  
Comfortable bras that stay in place and are supportive during long shifts and while lifting.

This is my first job, and most of my friends work in completely different types of jobs, so they haven’t been able to recommend much since they have different dress codes and aren’t on their feet all day.

If you have any recommendations, could you please include the **brand and specific model or style name**? That would help me a lot since I’m not familiar with what works best for retail.

I want to be comfortable while still feeling cute at work. Thank you so much!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oxetu4w] (score 40, diepte 0) Get some wireless bras, trust.
[oxetas4] (score 21, diepte 0) i would recommend hokas!! their shoes can be expensive but definitely worth it. i have the hoka bondi 9s and i love them
[oxes2za] (score 17, diepte 0) Hokas are extremely comfortable walking shoes to me. Not as good for standing tho. 

As far as work pain, you either get used to it over time or start going to the gym. I went through a phase where my back hurt after every shift and a few weeks in the gym that pain was gone. When you start developing your muscles you won’t improperly use them when lifting/moving around in general.
[oxeve3m] (score 14, diepte 0) Compression socks are worth it. Sketchers are fire. Stretch jeans. Gildan shirts.
[oxeu72r] (score 8, diepte 0) comfortable work clothes are vital, & worth whatever ridiculous amount of money you have to pay for them. dont compromise. if you have to send 10 shoes back, then do it. ive switched to foot shaped shoes, & ill never go back. but their not for everyone....you also want loose fitting & cooling clothes. targets too cheap to keep the store comfortable & too bankrupt to afford a fan in the back.
[oxey6mv] (score 8, diepte 0) It took my feet a few weeks to get accustomed to being on concrete slab for hours at a time. When I first started, I made sure to elevate my feet for at least 30 minutes as soon as I got home and it helped.  
As for shoes, I like Allbirds  and have several pairs that I rotate around.
[oxeszg6] (score 7, diepte 0) Brooks glycerin are a lifesaver for me
[oxettlv] (score 5, diepte 1) Can confirm that Brooks are like walking on clouds.
[oxewywv] (score 5, diepte 2) I recently started wearing brooks after being a long time Nike supporter and I agree!   Once you get good shoes after a few weeks you will be ok!  I recently came back to retail after a riding a desk for years and it took a good month to build back my endurance.
[oxevwwx] (score 5, diepte 1) I second!
[oxeuv0n] (score 4, diepte 0) Compression socks help, I’ve noticed the pain kick in a lot later compared to when I don’t wear them. I wouldn’t get the target brand of the compression socks tho, I personally didn’t find them as good at the Dr. Motion ones I got from Marshall’s and Kohl’s.
[oxf2k9r] (score 4, diepte 0) Race back sports bras. (I like Ryka brand)

I wear Nike Vomero shoes.

TJ Maxx has a lot of baggy denim. I like OAT brand. The denim is very soft and is really comfortable/cozy

My back still hurts in between my shoulder blades. It’s unbearable at the end of an 8 hour shift.
[oxhhmf7] (score 3, diepte 1) Second sketchers! Especially the non slip “for work” ones. I used them for while and they held up super well. I still have them actually, I just work in a small format store so I don’t find myself needing them
[oxf4hoj] (score 2, diepte 0) If your back hurts a lot back brace. And running shoes or Dr sholes shoe inserts.
[oxg80nk] (score 2, diepte 0) New Balance and Asics for shoes.

FuelMeFoot and Copper Toe for compression socks.

Hanes sports bras.
[oxgl23j] (score 2, diepte 0) Gurl at my third or fourth day, I was ready to quit because my legs were shaking from having stood and walked around literally all day with no rest except for breaks and lunch, but I learned that unfortunately, you do get used to it and it does get better. For me it was because my body was simply not used to standing for so long at a time. However, converse are probably one of the worst shoes to wear cuz they are pretty flat, so definetly something like sketchers max cushioning or something similar. Cute shirts, honestly just look up red shirts on amazon and there’s a bunch that are 8-10 bucks, and at my store, you can wear Jean skirts if you’re a girl like me (has to be a little below the knee tho so either get the long that reach the ankles or the knee high ones.) I don’t know any brand for skirts cuz I don’t buy based on brand but based on prices but “maxi jean skirts” should do the trick honestly. And they HAVE TO be jeans. Very breathable too if you’re working drive up.
[oxle54i] (score 1, diepte 1) Same
[oxgjplu] (score 1, diepte 1) Gildan shirts are a godsend! So cheap, and they work so well.
[oxhoerm] (score 1, diepte 2) Have that shoes for a year - didn’t wear down
[oxf0txe] (score 1, diepte 0) I'm surprised nobody mentioned it yet, but, Hokas. I have a pair of the Arahi and Clifton. You will not regret. Just buy a pair and thank me later.

Compression socks are fine, I've tried them personally, and I tried medical grade compression leg sleeves. They didn't really make as drastic of a difference as the Hokas did.

 I wore these shirts a lot since they're crazy cheap and my store has been fine with it. You get additional discounts as well on top of the team member discount. My only suggestion is that these shirts run small, I had to size up twice. (I'm a small in almost everything, I sized up to a large in these shirts). I bought 6 of these shirts to always have on hand. 
https://www.target.com/p/women-39-s-short-sleeve-graphic-t-shirt-universal-thread-8482-red-l/-/A-95054125

Edit: I just saw where people mentioned Hokas first. Regardless, more power to that recommendation
[oxf64mv] (score 1, diepte 1) I have that shirt too!
[oxflbqe] (score 1, diepte 1) Get your hands on a very lightweight resistance band and look up how to do band pull-aparts and other things labelled as "scapular retractor" exercises, it sounds like you might have some hurt/weak traps and rhomboids. Also if you can talk to someone in the medical field, try to get assessed for a winged scapula. Good luck!
[oy15m3m] (score 1, diepte 2) THANK YOU!! I’ll give it a try!!
[oxf4mqe] (score 1, diepte 0) I used to wear converse all the time then working at target with them on I noticed my back starting to take a hit and my hips too from all the moving around ,running, climbing ladders in the back. You’re definitely gonna need something with arch support! And wireless bras! I got some t-shirt bras at Walmart they still have support without the wire poking out to stab ya and some nice loose jeans!
[oxf5ifg] (score 1, diepte 0) American Eagle Outfitters has comfy bottoms that fit the dress code. Their Jorts are perfect to wear in the summer. I like to wear the kick boot or skinny style jeans in the colder months. As far as sneakers go you want to find a shoe that has good arch support and room for your feet to move comfortably. I  personally like Skechers but many of my fellow team members wear Hokas. For shirts I would recommend the Bullseye shop. Shirts are cute and cheap. They also are guaranteed to meet the dress code. I would recommend a sports or active wear bra so it has more stretch to it and won’t ride up from your movements. They also make them breathable which you will appreciate it. Target sells some nice ones that aren’t ridiculously overpriced but you can pretty much buy them anywhere.
[oxf8gpp] (score 1, diepte 0) Ultraboost 22 are like clouds under the feet, Adidas best walking/standing shoe.
[oxfk1nv] (score 1, diepte 0) There are some slip on shoes sold at Target that are s-sport sketcher. I wear those everyday to work. 

I have the khaki, cargo pants from wrangler, also sold at target in the men's department. They might be a little long depending on how tall you are. I think the shortest ones are 30 inches and they're a little long on me but not so much that I can't wear them and the cargo pockets are nice. I have a belt with a magnetic closure form amazon. 

I get plain red shirts either in a pack from amazon or when they are on sale at Target. 

Team members now get an extra 20% off on adult Target brand clothing items, so even if they are not on sale, you can usually find something in red in the women's or men's section. 

Bonuc points if you can find red all in motion because a lot of that is moisture wicking and will help keep you from being too hot. I have a bunch of red men's ones i bought a few years ago.
[oxfkvwj] (score 1, diepte 0) I'm going to second the commenter who suggested the gym, if it's at all possible. Deadlifts and squats bulletproof your lower body from aches and pains. Done at the right weight load and using whatever technique and form is best for your body, nothing is going to guarantee you freedom from pain like building muscle.
[oxfkz7p] (score 1, diepte 0) We sell some jockey bras that have been lifesavers for me. They have a kind that doesn’t have a clasp, you just pull them over your head, and they’re wireless and the pads are sewn in. I move around all day in them and they work really well
[oxfnrhb] (score 1, diepte 0) I wear Timberland workboots. They're comfortable and handle the 20k walking day.
[oxga07e] (score 1, diepte 0) I wear new balance 3447s from figs, Auden sports bra style nursing bras (I’m a mom lol), old navy wow shorts with the 5” inseam and in cold weather American eagle dreamy drape ultra wide leg baggy jeans and target official tshirts.
[oxgjijb] (score 1, diepte 0) I personally just buy pants and shorts from Walmart or Old Navy because they’re cheap and I’M cheap. 

Size up and wear a belt (added bonus: convenient place to clip your Zebra!), or choose looser styles like widelegs. That way, your pants are less restricted and your skin stay cooler. This is NOT the job for wearing tight pants, it’ll give you massive swamp-ass and possibly ingrown hairs from all the movement. 

I get my red shirts off Amazon. Specifically Gildan DryBlend. They’re cheap, and fairly comfortable to work in. I always size up on these, too, for the same reasons I said above. (Notice a pattern here: do NOT wear tight clothing to this job. Bad idea.) 

I don’t have a specific recommendation for bras, but look into getting a bralette. Less restrictive, no wire, and helps your girls breathe. 

As for shoes: just don’t wear converse or ANY canvas shoe with no sole. Bad idea when you’re on your feet, those things are hell on a concrete floor. But whatever you get, make sure you are wearing the correct size! That makes a HUGE difference, because ill-fitting shoes can damage your feet. Look into getting a removable insole, too.

Bonus recommendation: when you’re off work, lie on your back and put your feet up on a chair or sofa. Lie there for 10-20 minutes, then slowly roll up. It redirects the blood in your feet and reduces inflammation. This practice helps when you work on your feet a lot. I’ve been doing retail for a long time, and this has helped me A LOT.
[oxgljg1] (score 1, diepte 1) Also, I wear Victoria secret wireless bras. They’re hand me downs from my mother so idk if they still make the same model, but I have to grab stuff from high places and bend and stretch at weird angles to get and carry stuff and the bra was never an issue. Or if you like the “lift” a bra gives you, the ones that clip at the front are also quite nice and they aren’t uncomfortable (for me at least)
[oxgx79m] (score 1, diepte 0) Wireless bras, my favorite are sports bra for work. 
I use running shoes, Nike running shoes are my favorite
[oxgxzoh] (score 1, diepte 0) The only thing that saved my feet and lower back were crocs 💀
[oxh0dsy] (score 1, diepte 0) In a way this is a joke. In a way not. You want to save your back and get hours. Find your team lead and higher ups and bend over. Because you are going to be there bitch. Unless you can be there favorite. I found at target its a click. If they like you. You get hours and they will break rules for you. If you are not there friend. Then welcome to pound town. Its why so much turnover rate
[oxhav96] (score 1, diepte 0) I remember when I first started working, my feet were in agony. Not being used to being on your feet all day is something your body has to adapt to. Nowadays I can get by a whole shift easily on shoes with zero support but even so over time it’ll take a toll on your body.
[oxhe1r8] (score 1, diepte 0) Get a good brand of shoes and insoles as needed. I would recommend going to a running store to get fitted for your shoes if you can.

Cushioned/compression socks are good always.

I use Auden bralettes that are almost sport bra-like; the Old Navy ones can be nice if broken in. But wired ones are not fun.

Cotton shirts will also be a good idea.
[oxhefqk] (score 1, diepte 0) Shoes : any athletic shoes, I currently use Nike they’re comfortable

Jeans: anything that says flexible, stretchable or moves with you 

Shirts: Anything that’s 100% cotton as long as it’s plain and target red
[oxhpyah] (score 1, diepte 0) Comfortable shoes depends on foot shape, different brands vary. Personally I always have to wear wide size, and I've been wearing keen, cuz I also get protected toes, and keen has a good fit for my feet.

I'd also suggest possibly upgrading the insoles, or especially replacing them at some point. With the amount of pushing and lifting, the insoles will wear out faster that usually, mine always wear out faster than the shoe itself.

I don't know what bras would be good for work cuz I don't wear them. Being a guy, I haven't thought about it past being aware it could be an issue. I would imagine that, similar to shoes for feet, it's relative to size, shape, and the type and level of activity being done.
[oxi0b6o] (score 1, diepte 0) Hoka Bondi 9s are my go-to shoes. I have plantar fasciitis, too, and they help A LOT while I work. 

I bought some stretch waist khakis from JCPenney recently; their Arizona brand. Super breathable. 

I don’t know how strict your store is with the dress code (I also work B/O a lot, so I’m not always in front), but i wear a lot of the solid-colored all in motion mens shirts. The ones that are light weight. They’re technically athletic material, which I believe is technically a no-no, but nobody has ever commented on them the two years I’ve been there, so 🤷🏻‍♀️ either way they’re pretty breathable. Also, Walmarts basic women’s v necks and are breathable too. 

As for bras - I’ve never really been bothered by mine but I tend to lean toward sports bras or other wire-free bras that still have some kind of support. It really depends on your chest size so you’ll probably have to try some out.
[oxida4p] (score 1, diepte 0) Hokas are a godsend. I have fibromyalgia and do inbound/GM and they hold up well, are lightweight, and have different options that are good for different needs.

Do regular posture checks with yourself! The more you do them, the more you'll avoid chance of upsetting your back. Knees slightly bent, hips balanced between anterior and posterior tilt, spine lifted with shoulders above hips, shoulders back but otherwise relaxed. I like to imagine a rope lifting from the top of my head to gently pull me up. 

If you're not confident about lifting any heavy/awkward items, call for a team lift. It's never worth it to mess up your back for Target.
[oxidwzo] (score 1, diepte 0) These are my go-tos.

All In Motion compression socks 

https://www.target.com/p/women-39-s-compression-2pk-knee-high-athletic-socks-all-in-motion-8482-gray-black-4-10/-/A-78463452

Avidlove bra

https://www.target.com/p/avidlove-jelly-bras-for-women-no-underwire-seamless-bralettes-wireless-push-up-scalloped-full-coverage-sports-everyday-bra-deep-grey-s/-/A-1011426350

Hoka Mach 7 (Mach 6 if you can find them)

https://www.hoka.com/en/us/womens-road/mach-7/1171938.html?dwvar_1171938_color=FTRS

Kohl's essential t-shirt 

https://www.kohls.com/product/prd-3500577/womens-croft-barrow-essential-crewneck-tee.jsp?skuId=52399362
[oxj4cst] (score 1, diepte 0) If your bra is lifting you may have the wrong size! You could try a wireless one, those sometimes stay more in place for me. Otherwise I have invested in a few Lululemon sports bras. They are pricy. But man, once they’re on, they ain’t going anywhere 😂
[oxj6k1t] (score 1, diepte 0) Shapermint bras! They last forever and are very comfortable. They stay right where they need to
[oxjui0v] (score 1, diepte 0) Congrats on your first retail job!  Buckle up tho! 😂 What's worked for me with shoes has been non slip grip, slip on steel toed black Skechers. I had a pair that lasted me two years. Easy to slide on and off, comfort soles for a lot of walking (which is a God send for me since I do fulfillment). You can go to Ross or even check out Amazon for reasonably priced, quality shoes. Hope this helps! 😊
[oxkjdmg] (score 1, diepte 0) Tbh I use Target All in Motion bras. They stick close to your body, no movement, you get that 25% off if you have a Circlecard. Easy choice. And then I wear Vans with Dr Scholls insoles I got at my store. Trust, I walk 10-14 miles daily in my store so I know the pain. But yeah cheapest option is this in my opinion
[oxl5eb6] (score 1, diepte 0) Brooks have been amazing for me for work and cardio! Target sells some really good sports bras that are like almost compression like so nothing moves. it’s the medium support racer back one i have found to work great i have 3 of them. as for shirts my favorite i’ve found was one from a new day it’s like cotton/spandex and just like a casual Tshirt but you want something breathable and light especially if your store has terrible air conditioning i also am a huge fan of the like Tshirts that cut off like closer to the shoulder bc they still follow dress code i have a couple that aren’t red but i’ll wear them with my vest. Jeans i recommend getting just the target ones get they style you like i would highly recommend always wearing a belt tho bc ive found even if they are like great fitting jeans by the end of my shift i have to keep pulling them up. maybe just me tho.
[oxlgkuw] (score 1, diepte 0) They're not cheap but hokas are worth it. I've had zero pain since I bought them and They're lasting really long. I was replacing my sketchers every 3/4 months before and I've had these hokas over a year now and still going strong
[oxn87ry] (score 1, diepte 0) Compression socks totally changed my work life at target. 

Also insoles are usually my go to over picking new shoes. I went to a drscholls foot scanner machine (usually at my myers) and got custom I soles (they give you a number and sell in store) look up how to properly use and adjust to insoles tho!
(6 reacties met lagere score weggelaten)

