# Label-batch batch_0323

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
Schrijf het resultaat naar `batch_0323.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: qaejzx, 6utxm4, 1jjigy1, 1au36bw, sys6a1, 1pgbygi, tz2y9j).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD qaejzx ===
SUBREDDIT: r/Residency
DATUM: 2021-10-18  SCORE: 21  REACTIES: 38
TITEL: Rounding with patellofemoral syndrome and plantar fasciitis
POST (source_id=post):
Please help me. The patellofemoral syndrome is the bigger problem for me. Hour 1 I'm OKish. Hour 2 I'm dying. Hour 3 and beyond idk how I get through it tbh. Standing in place and walking up or down stairs makes it worse. There are times in the middle of rounds where I just want to plop down on the floor in the middle of the hallway in front of the patient's room and present like that. Too bad that's look down upon lol

So I am looking into compression socks, investing in a new pair of shoes (I think I'll go w/ Adidas ultra boost), and I am looking into specific exercises to address the PFPS. 

Any tips ya'll can give me would be much appreciated!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hh3lg2b] (score 35, diepte 0) Per uworld you need to strengthen your quads
[hh2lc66] (score 19, diepte 0) Neoprene compression sleeves for the knees to decrease the swelling. Ice 10-15 minutes when you can. And google RX3 Air Force knee for a home exercise program, start with phase 1.
[hh4qjk2] (score 10, diepte 1) You have to target Vatus Medialis. Blindly doing quad exercises only going to make it worse since your vastus lateralis is preferentially loaded more on most quad exercises.
[hh4k0cj] (score 8, diepte 0) Hip and core stability and strengthening is proven effective for patelofemoral syndrome. If you can tolerate it, Graston technique for the plantar fasciitis
[hh2mdvn] (score 6, diepte 1) And for the plantar fasciitis I’d get a night splint and shoe inserts.
[hh42lrx] (score 6, diepte 1 OP) lol yup
[hh7s997] (score 5, diepte 2) This is an old meme.  There's no convincing evidence that the VM can even be targeted.  Most people literally just need to start squatting.
[hh3lpzp] (score 3, diepte 2) night split is often overlooked gold for PF, and always wear your shoes.
[hh6qvdc] (score 3, diepte 0) Honestly, go see a sports Med doc. A good pair of custom orthotics would probably help both problems. Structured PT for the PFPS would be ideal but if you don’t have time for that then I would find a home exercise plan for PFPS and do it 3 times a week. As others have said, quad and glute work is the most important for the knee issues. For the PF I would stretch your calves A LOT, use a roller of some sort (tennis ball, frozen water bottle), and if you’re really desperate a steroid shot can provide significant relief. FWIW, I practice sports medicine.
[hh42kep] (score 2, diepte 3 OP) Thank you!
[hh42jp8] (score 2, diepte 2 OP) Thank you!
[hh42j05] (score 2, diepte 1 OP) Thanks!!!
[hh52cqa] (score 2, diepte 1 OP) Thanks!
[hh7spxu] (score 2, diepte 3) https://pubmed.ncbi.nlm.nih.gov/24440362/

Looks like you're right, haven't read any of the updated literature on it since I last had patellafemoral syndrome back in college.
[hh4r2en] (score 2, diepte 0) Like others have mentioned, strong core and glutes are definitely the way to go to treat PFPS.  Glute bridges, side lying leg lifts, clamshells, donkey kicks, and fire hydrants are great exercises. Single leg deadlifts are great too, but they are a bit harder and require good balance and core strength.
[hh52fn5] (score 2, diepte 1 OP) Thank you!
[hh6pt5a] (score 2, diepte 1 OP) So I am planning on talking to a rheumatologist about this actually! Thanks
[hh2wj5y] (score 1, diepte 1) Thanks for sharing this, this looks way more useful than the physio exercises I got!
[hh42n78] (score 1, diepte 1 OP) Thank you!
[hha3cz9] (score 1, diepte 4) Our entire medical education is just outdated memes from boomers.
[hh52ext] (score 1, diepte 1 OP) Thank you!
[hh7qt42] (score 1, diepte 1) Especially outer hip strengthening. Hip abduction exercises single leg deadlifts, glute bridges/single leg glute bridges, side planks all will help the knee. Get a good compressive knee sleeve with patella cutout as well. 
For the PF some running stores will do a gait analysis to tell you if you’re over supination for pronating which is helpful when buying off the shelf orthotics. I personally use powerstep orthotics that I love. Also rolling your foot on a frozen water bottle at the end of the day is a good tip.  Graston tech is also really good and the handle of a butter knife will work wonders. Lastly night splits again are great idea.
[hh9rw5w] (score 1, diepte 2 OP) Thank you!
[hh4xnc4] (score 1, diepte 0) https://strengthrunning.com/2011/02/the-itb-rehab-routine-video-demonstration/

this is how i fixed my runners knee. i would look into a firmer soled shoe like merrell encore or another hiking type boot rather than a soft soled running type shoe.
[hh52hru] (score 1, diepte 1 OP) This is helpful, thank you!
[hh5908q] (score 1, diepte 0) I don't have patellofemoral syndrome, but I do have horrible plantar fasciitis.

I bought a pair of $100 shoes from Orthofeet and haven't had any problem since, even with jogging and volunteer shifts at the hospital (4h mostly on my feet). They're shoes with multiple layers of built in supports, not quite custom but more custom than Dr. Scholls. Can't recommend highly enough.
[hh6pn31] (score 1, diepte 1 OP) Thanks!
[hh5tkho] (score 1, diepte 0) Talk to your attending and see if they're willing to switch to table rounds for a bit and let them know what you're already working on in your own to help tx pain.
[hh6pp4i] (score 1, diepte 1 OP) That's good advice, thank u!
[hh5zuwl] (score 1, diepte 0) Try foam rolling your IT band. If you don't have a foam roller or are feeling hardcore, you can use other cylindrical objects like a big PVC pipe (which is my favorite).
[hh6ppng] (score 1, diepte 1 OP) Thanks!
[hh6j60r] (score 1, diepte 0) Are you sure it’s PFS? I only ask because that was my diagnosis during residency.. fast forward 2 years later and it turned out to be psoriatic arthritis. I wish someone would have knocked me on the head and told me to go the rheumatology for a workup. But if it is PFS, dead lifts/those clam leg things to build quad strength is what I was recommended by ortho.
[hh6n9m7] (score 1, diepte 0) Would definitely follow the advice in the comments about strengthening your vastus medialis, rolling out your IT band etc. When I had bad patellofemoral my physio would sometimes also tape my knees which helped immensely. It didn't solve the problem (eg when the tape came off it was just as bad), but while I was working on strengthening exercises it helped a lot when I needed some temporary relief.
[hh6pu5f] (score 1, diepte 1 OP) Thanks!
[hh9s08o] (score 1, diepte 1 OP) Thank you!
[hh6zuq4] (score 1, diepte 0) Lidocaine patches for short term relief. If it gets really bad, inject yourself with lidocaine (or get an ortho resident to do it).

Long term is physical therapy and exercises.
[hh94hh6] (score 1, diepte 0) Hi RN here. 

Plantar fasciitis is no joke! It’s killer especially when you’re working in the hospital and need to be on your feet all day. Compression socks and arch supports for your shoes will do wonders! 

I used to work retail and couldn’t stand more than 2 hours without extreme pain. Now I am stomping around an ICU for 13+ hours every shift. Seriously, my coworkers are always asking me why I’m walking so fast lol. 

The insoles made the hugest difference for me. The compression socks really help with stamina and prolong the time it takes for your legs to get tired. 

I’m also against any type of croc,clog whatever. Any comfortable sneaker with good support (new balance ftw) + insoles + compression socks is a game changer. Also make more of an effort to stand with good posture! Even weight distribution prevents you from getting worn out especially in the feet. 

When I get home I love to use the theragun and some tiger balm and socks. It helps numb the pain a bit and the smell reminds me of being sick as a kid. So I sleep pretty cozy!
[hh9s1q1] (score 1, diepte 1 OP) Thank you very much!

=== THREAD 6utxm4 ===
SUBREDDIT: r/pharmacy
DATUM: 2017-08-20  SCORE: 12  REACTIES: 38
TITEL: Best Shoes for Community Pharmacist?
POST (source_id=post):
My work requires me to wear all black shoes but so far, all my shoes do not provide sufficient support for my feet. I always finish my shifts with painful feet. I thought running shoes would do the trick but it certainly did not. So far, I have worn vans, Nike fly knit racers, and Nike free RN RN. Any suggestions on black shoes that would help my feet survive?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dlvea74] (score 17, diepte 0) adidas ultraboost caged

also some runnin shoes are better than others. Nikes have tiny toeboxes and bad arch support. New Balance and Asics are goin to be some of your best runnin shoes for the money. Vans is cheap and shit so dont buy them. Orthotics can help if you insist on wearin shit shoes though.

Youre on your feet all day, so treat them to somethin nicer than a sub $80 shoe. Your feet, ankles, knees, hips, and back will be thankin you later for it.

also wear compression socks. They will help with about any shoe
[dlvjsjp] (score 7, diepte 0) I wear Clarks for nearly everything
[dlvh897] (score 6, diepte 1) Bought an extra pair of ultra boosts specifically for work
[dlwnks0] (score 6, diepte 1) yeezys are 🔥🔥🔥🔥


eezy yeezy😍👟 what's 👌👀good👌👌? It's your 👶boy 🔥Max👌😈 B👌, what's 👀going👀 on💦💿? Just 👀checking👋 in on 😍😍you 💋appreciate❤ the 💦💕love and 👊support👊 The wa🌊ve is here⬇😏 You a 🍻🚬wavey👿👿 dude😂😂 anyway, so you 🕦🕚🕥already 😏know🙈🙉🙊 Ain't 🚫no✖ problem🙏👌👌, man, the game🎮🎲... You ✔✔already💯know👌👌 how this 🎰game🃏 thing goes🎯 Do your 🎵🏊wave nigga🏄👌😂 You got the 👔official💯 🆒wave✔ man Just✌👌, just👊👏 doing👉👌👅💦you😏😫🍆... Doing🍆you🍆🍑💋, doing🙏👌your👀wave💦And keep it 🔗loopy〰➰, I know👀👀 you're going to keep it💯loopy man👀👌👊Shoutout📢, just shout📢👌you out💯😫 Hollering😧at you✔↔man, it's all🍆🍑love💦😍daddy😻I 👌👌appreciate👌👌 the... the ✨energy⚡And we here💯👌😂😂, hit💪✊ the town🌆, we do something 😻🍆😻big💦💦👀We gonna make a 🍆big🍆 💦tsunami💋💋 up in the 🚬👀👌joint👌🍁 You already👌👀know💯what it is, ahh💦🍆💦😻😻😍👀👌👌
[dlvfaff] (score 5, diepte 0) SAS - san antonio shoes - the best work shoe. if there's a store near you, you can get yourself measured. otherwise, measuring yourself isn't too hard - they had wide versions of shoes so it helps someone with wide feet as me. - The oxford and the journey shoes are all comfy.
[dlvhfu6] (score 4, diepte 0) My bf swears by superfeet insoles
[dlvv2by] (score 4, diepte 0) Yeezy Boost 350

The only answer
[dlvilgh] (score 3, diepte 0) Rockports are Reebok's dress shoe.  Light AF and mad comfy.  I can run in them if I wanted to.
[dlvs5gn] (score 3, diepte 0) there are no "best".  everyone's feet are different.  the only way to know is to try some.

that said, some good brands (at least for runners) include: altra, asics, and brooks.  I have had pretty good experiences with asics and brooks in particular.  I am actually wearing a pair of old asics from over a year ago as my daily work shoes and still going strong.  True to size for me at least, so I wear 11 Nikes/Adidas and the 11's fit perfect with asics.  Though with shoes, try 'em before you buy 'em.
[dlvsl14] (score 3, diepte 0) New balance 990s. Look like grandpa shoes, feel like a cloud.
[dlw189y] (score 3, diepte 0) I wear the dress shoes that crocs has. My feet used to be in agony at the end of every shift until I got them. Like normal crocs, they're kind of ugly (they don't have holes at least) but my feet don't hurt anymore and they don't really stick out. They're cheap-ish, like 60
[dlwnc4w] (score 2, diepte 2) \^\^\^\^ this guy knows whats up

dude I have literally zero or almost zero foot fatigue at the end of a 10 hour shift. when I first wore em to work I couldnt even believe it.
[dlwxuqy] (score 2, diepte 2) He uses the green ones whichever those are. They all felt the same to me and just hard compared to most insoles you see but he says that's the point. They support properly rather than provide a crutch.
[dlwnmxz] (score 2, diepte 1) used to have em but they wore out in a hot minute. that bein said they were comfy and light like you said but I feel like shoes should last more than 2 months w/ normal use
[dlwswwh] (score 2, diepte 2) What
[dlvtg2z] (score 1, diepte 1) Why not uncaged?
[dlvv20b] (score 1, diepte 2) Looks a little better with dress clothes imo
[dlvvib2] (score 1, diepte 3) Ah ok, but performance wise its the same? Caged is IMPOSSIBLE to find in Canada
[dlvvrus] (score 1, diepte 4) If anything, I find uncaged a tiny bit more comfortable. Just don't think it would work well with a typical work outfit. I'm in Canada too, sportchek and footlocker are probably your best bet if you're just looking for a plain colorway!

http://www.footlocker.ca/en-CA/product/model:241399/sku:4205133/adidas-ultra-boost-mens/black/grey/
[dlvw5tb] (score 1, diepte 5) Nice, that's probably more professional, was also thinking of this one in grey : http://www.footlocker.ca/catalog/productdetail.cfm?model_nbr=266588&sku=4205136&green=21170295-8407-5008-B36E-68ED64978FFF#sku-4205135

The tip of the black plain one looks like it arches more though.
[dlvwcsh] (score 1, diepte 6) That could work too depending on your outfit and your work rules. I think on foot the arch doesn't really make a difference. The soles are the same, I just think the upper of the uncaged feels a bit softer.
[dlxqwbw] (score 1, diepte 4) yeah i've just about given up.  there's no retailer that has it in stock.  and obviously with shoes i prefer to try them before i buy them, given i've burned myself a few times just straight up buying online.
[dlwn5gy] (score 1, diepte 2) Uncaged is good too but caged looks better IMO. I think caged costs a bit more tho so maybe not worth
[dlwvyb3] (score 1, diepte 1) I tried the ultraboost but i have over pronation of the foot, kinda sucks. they have a stability version (ST) that might be better, gonna give it a try to let ya'll know.
[dlxpmcd] (score 1, diepte 1) > somethin nicer than a sub $80 shoe

that's not to say though you can't find quality shoes under $80.

like i said in another reply, asics makes shoes in the sub-$80 range that are pretty good.  although their $200+ stuff is what dreams are made of, it seems wasteful to be standing in them instead of racing.
[dm08nms] (score 1, diepte 1 OP) Tried to find an all black one and no go... All they have are black ones with white soles. Or am not searching hard enough?
[dm0judq] (score 1, diepte 2) they might not have all black in stock; its a high-demand shoe that they are limiting supply on. 

although I havent seen one witha  black sole. Why does it matter so bad that the sole be black? Do they inspect the bottom of your feet?
[dlwfay4] (score 1, diepte 1) Which kind? Comfort, pain relief, or performance?
[dlvjpwu] (score 1, diepte 0) Rockports are amazing
[dlvq2r5] (score 1, diepte 0) Nike lunarglides. Got a pair of all blacks and it's actually a pleasure to put shoes on. Durable too
[dlvs3d7] (score 1, diepte 0) Another vote for Rockports here.
[dlwngym] (score 1, diepte 1) yo their fresh foam line is bomb too
[dlwp5cd] (score 1, diepte 2) That 1080v7 looks ridiculous but I bet it's a cloud on your foot too.
[dlwpx8l] (score 1, diepte 3) yeah the colors on that one are too vibrant for most or ugly. not a bad look for runnin shoe tho
[dlw0tm1] (score 1, diepte 1 OP) Aren't those hard af to find?
[dlwnlf4] (score 1, diepte 2) yes

I dream about them sometimes
[dlw59zv] (score 1, diepte 1) Confirmed wavy 🌊🌊🌊
[dlwew83] (score 1, diepte 0) Nike running with black compression stockings

=== THREAD 1jjigy1 ===
SUBREDDIT: r/pharmacy
DATUM: 2025-03-25  SCORE: 18  REACTIES: 38
TITEL: Footwear for a female pharmacist?
POST (source_id=post):
I’m starting work as a pharmacist soon and I’m looking to get comfortable footwear I can wear to be on my feet all shift. As an intern I wore white UltraBoost Adidas sneakers, super comfortable and because they were white they still got away as being ‘professional’ (at least in my mind..no one ever said anything to me lol. i also always wore black leggings).

Now since i’ll be the RPh not sure if I can still swing the sneakers? I was thinking maybe some comfy clogs? Idk I wore flats all of pharmacy school and i’m so over them lol. What shoes do you wear? Any recommendations? Looking for comfort!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mjndqrx] (score 34, diepte 0) Compression socks are honestly more important than the shoes.
[mjnajac] (score 24, diepte 0) You can definitely wear sneakers. I wear Brooks, they’re the most comfortable ones I’ve tried.
[mjndqw3] (score 20, diepte 0) Compression socks are a must. They make a huge difference in how my feet and legs feel by the end of the shift.
[mjoimk5] (score 10, diepte 0) HOKA bondi 9 and compression socks. My cousin is a podiatrist and recommended the socks are a must
[mjowlpg] (score 8, diepte 0) Have 2-3 pairs in rotation with compression socks +/- insoles. Expect to replace pairs every 8-12 months due to heavy wear. I like Dansko Pro Clogs (thick crew socks are a must with these), Brooks Ghost Max 2, Cloud On with insoles, Hoka Bondi 9
[mjnk4gr] (score 6, diepte 0) I wear compression socks as much as I can and I use FitFlops or Bared Footwear for dressier/sandals occasions. I wear business casual for the most part in my job. I have plantar fasciitis and sciatica so investing in good quality footwear is essential to me.
[mjqjfyr] (score 6, diepte 0) I wear Ultra boosts lol not sure about the black leggings working as professional though. I would invest in comfy black slacks- Uniqlo, Ann Taylor and Abercrombie have nice ones. I think Uniqlo has slacks with elastic waists which are comfy like leggings.
[mjnmp2l] (score 5, diepte 1) Yep, this gets asked at least once a month and I always say compression socks and a good insole are more important than the shoe itself.
[mjno2r8] (score 5, diepte 0) Hoka clifton 9 literally feel like a cloud. If you prefer something a little more firm then Saucony tempus (the ones I prefer). But you cannot forget the compression socks like others have said.
[mjoy6i7] (score 5, diepte 0) No one will look at your feet, they only care about leaving with the Rx and the price.
[mjs7d9x] (score 5, diepte 0) Surprised that no one mentioned On Clouds. Excellent shoe.
[mjnpc0v] (score 4, diepte 0) Compression socks, tennis shoes, insoles

I find tennis shoes & replaceable insoles most cost effective (you're always going to have to replace them, don't need to get anything fancy).
[mjqsgw1] (score 3, diepte 1) Same!  Brooks ghost or glycerin if you want more cushion
[mjnb6l0] (score 3, diepte 0) I wear all black Sketchers GoWalk
[mjqnvir] (score 3, diepte 0) Whatever you buy, buy several pair. Do not wear the same shoes two days in a row. Give them time to dry out and for the insoles to decompress. Do not worry about what they look like. No one cares if your shoes are pretty, get the best supportive shoes you can afford.
[mjqw0ns] (score 3, diepte 0) Keep wearing the Ultraboosts if you like them. ASICS nimbus are the best I’ve found though. I’m not female but I’m pretty sure our feet work the same
[mjw08r7] (score 2, diepte 1) Here to add vote for Brooks - I see so many nurses in them and I get a new pair every six months or so (I rotate out inserts every two).
[mjve3xw] (score 2, diepte 1) I came here to say that. Calf compression makes my legs less tired but the trade off is that it makes my legs warmer.
[mjozc6n] (score 2, diepte 0) Compression socks + adidas ultraboost
[mjqdcu5] (score 2, diepte 0) who cares. just wear what makes you comfortable
[mjqud41] (score 2, diepte 0) Almost 35 years in, worked in various settings, wear what is comfortable! Retail, hospital, LTC, home infusion, I have never had a shoe dress code (except being non-slip). However if you move up into management or industry, then you may have more of a shoe dress code.
[mjr8505] (score 2, diepte 0) I wear knee high compression  socks ( they make cute ones now!) and Danskos every work day - 20 years in the operating room and 5 now in the office.
[mjreerz] (score 2, diepte 0) I’m old, I wear sneakers every day. Standing all day everyday is hard on the feet, comfort trumps style for me.
[mjs88x6] (score 2, diepte 0) Yet in the hospital setting we wear the most loud and obnoxious sneakers since every department wears scrubs after COVID.
[mjscbja] (score 2, diepte 0) Brokers or ASICS nimbus gel 26 (very specific)
[mjo1vjm] (score 1, diepte 0) I love the crocs professional line - specifically I wear the Neria Pro II. I’m a hospital pharmacist and I can run all over the hospital or stand all day in the clean room with no issue!
[mjo6qw9] (score 1, diepte 0) Several of the female pharmacists I used to work with swore by those Skechers Shape-Ups they made years ago, but Skechers stopped making them after the FTC fined them $40mil for false advertising. I know that I have some friends in nursing that swear by the CROC On The Clock work sneakers
[mjokrnc] (score 1, diepte 0) Yes sneakers 100%, except for those odd says that I feel like dressing up
[mjpxcxz] (score 1, diepte 0) New Balance is the only brand that works for me!
[mjq97ch] (score 1, diepte 0) Wear some black Skechers or Hokas
[mjr3snh] (score 1, diepte 0) Depends on where you work. I wear HOKA all the time. Not white. No one cares. Best bet is getting great compression socks and good footwear. Your legs and back will tank you for years!
[mjrbe0v] (score 1, diepte 0) I have been wearing tennis shoes. Always have in the pharmacy and most everywhere I have been I have seen others do the same. Unless you are directly told you can’t I say go for it.
[mjriuuw] (score 1, diepte 0) Me in my professional dress and my most comfortable tennis shoes. Heck I’ve even worn a dress with slimmer black New Balances. If I have to do a presentation or speak in front of other HCPs I’ll wear dressier shoes but for normal pharmacisting? Sneakers
[mjrrcou] (score 1, diepte 0) Hands down, VIONIC are the only shoes I wear.  The line is designed by podiatrists.  My feet both have plantar fasciitis and the arch support in VIONIC are second to none!  Plus they have a line for every type of shoe including cute sandals, heels, sneakers/walking shoes, and dress shoes.
[mjt57zx] (score 1, diepte 0) I wear yellow new balance. Wear what you want.
[mjuwmpx] (score 1, diepte 0) new balance !
[mjxcdhs] (score 1, diepte 0) Vim and vgr socks for the win! Good compression, durable, and fun prints. Best thing for me shoe-wise has been to alternate the shoes I wear and use Powerstep insoles when possible. Lots of great shoe brands out there - I've been very happy with Taos, Brooks, Dansko (even though they're ugly), Chaco (boots, not sandals!), and even Suav Zilkers with their minimal sole (I think my feet having freedom to move is what makes them feel good).
[mk23flf] (score 1, diepte 0) My crocs have never let me down. More comfortable than any $100+ or even $200+ shoes I ever bought. And no one cares what I’m wearing on my feet as long as I get my work done
[mjnbuei] (score 0, diepte 0) Light a candle for Saint Hubbins.

=== THREAD 1au36bw ===
SUBREDDIT: r/cna
DATUM: 2024-02-18  SCORE: 18  REACTIES: 38
TITEL: What shoes do you recommend for wide feet?
POST (source_id=post):
For context, I used to wear new balance. They fit well, but within a few hours on a 12 hour clinical rotation I was looking for a chair. When I first got my current job at the VA, I googled "best shoes for nurses" and the first one that had mens sizes were hokas. It took me a few stops, but I finally found some in my size at a running shoe store. I fell in love, and got em. 

Here's the problem - they only last 300-500 miles, and usually worn out well before then. Going by the 2k steps = to a mile...I average out 10 miles a workday that I'm not being a 1:1 sitter. That's 120 miles a month. That's $160+ shoes every 3-4 months. Don't get me wrong, their great, but that's also a pretty penny.

Do you guys have any similar suggestions for wide feet that don't require a car payment every couple of months?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kr1b8av] (score 14, diepte 0) Some crocs are made for fat and wide feet. Running shoes usually works as well
[kr26xk9] (score 8, diepte 0) I love my Hokas and they last me about 6-7 months usually. I average about 15k a shift when I am not sitting
[kr1c6aj] (score 7, diepte 0) Sketchers
[kr1ojh2] (score 6, diepte 1) My work doesn't let us wear crocs 🫠
[kr1k117] (score 6, diepte 1) This is the way. . 

I'm female but I inherited my dad's giant feet. I bought my sketchers in a men's size. I use to wear Nike all the time, but these sketchers with a memory foam insole are not only super comfortable being on my feet all day BUT, they also have a really wide toe box and don't squish my Fred Flintstone feet. I love them!
[kr4uchw] (score 3, diepte 1) These shocked the crap out of me! I had a pair of "Go Work" Skechers, and they saved my life working in special ed.  
I also had good luck with Hey Dude shoes. I could wear those for 7-8 hours and not have sore feet at the end of the day. I was also 100 pounds heavier then, so those shoes were working hard!😂
[kr1fjv5] (score 3, diepte 0) Idk if it’s good for wide feet specifically but I like Puma RS-X shoes. The heel of the sneaker is like an inch thick which makes it really comfortable to walk in. They usually go for around $110 but I got mine on sale from a footlocker for like $69.
[kr1iajy] (score 3, diepte 0) I just got hokas too and have very wide feet, I got the wide size in the cliftons and they have worked very well
Before I was using the cheapest shoes on Amazon and I used those for about six months before getting these 
I also do about 7-8 miles every work day and I find it interesting that the hokas wear down very fast and now I’m worried since I just got them haha
I’ve always just worn shoes until they had holes so I was wondering how I would know if they are worn out?
[kr1s01z] (score 3, diepte 1) Underrated honestly. I have On clouds and Hokas, my feet hurt. Air Force 1s are so comfortable
[kr1m7j3] (score 3, diepte 0) Altras! They have wide options and all of them have much wider toeboxes so your feet can spread out. You can find them on sale from other websites
[kr22sbz] (score 3, diepte 0) I wore ASICS trail running shoes. They are waterproof! I have fat wide feet too lol
[kr28uj1] (score 3, diepte 0) I always wear crocs to work and so comfy, I don’t have wide feet but I wear my size and there’s always extra room so I think they might work if you are comfy in them!
[kr348j1] (score 2, diepte 2) Crocs makes many different styles of shoes, not just the gaudy Crocs you normally see. I have some 'mary Jane's style, and some clog type style from Crocs brand
[kr1jwwp] (score 2, diepte 0) I wear Air Force 1s
[kr2jrl4] (score 2, diepte 2) Hell yeah 😂😂
[kr6ikir] (score 2, diepte 1) Better than the platform converses I wear LMAOOO
[krs3kkt] (score 2, diepte 1) I never even thought to try this!!!!!
[kr1nz45] (score 2, diepte 0) Sketchers wide runners whatever with memory foam
[kr1yo20] (score 2, diepte 0) I'm a clog fan 🩷
[kr70h9u] (score 2, diepte 1 OP) I've been looking into them regularly, because I wanted a pair of the wu-tang crocs badly...but they don't come in my size, unfortunately. However, while i'm shopping, I'll keep my eyes open and see if they have any long sizes for me to at least try on.
[krs3x7b] (score 2, diepte 1) My mom got me a pair of these Christmas of 2022 and I legit still have them for work in my locker.  If I'm working a night I'll grab my birks fr my work locker. If a day I go with my under Armour ones she got me. They're legit still in perfect shape and that's 12 hr shifts full time.
[kr32oiz] (score 2, diepte 0) I use Skechers! Skechers make shoes for wide feet. Breathable and comfortable.
[kr3iajy] (score 2, diepte 0) Skechers are amazing. I wore them as a CNA and day care teacher chasing after toddlers daily. The memory foam is wonderful and some of the shoes make you feel like you aren't wearing any at all.
[kr2jppd] (score 1, diepte 1) I know them 1s gotta be creased up 😭
[kr2o0nm] (score 1, diepte 0) Hoka bondi 8 are suuuuuper wide and last forever
[kr2olfz] (score 1, diepte 0) 45m here. I have duck feet, and Under Armor Charge (I think it’s Charge 3 now) running shoes are great! I get a new pair every year, but that’s mostly because I want to get new ones.
[kr2xay2] (score 1, diepte 0) Tried Hoka Bondi 8s and they dug into my arches  so bad, had to return them. Went with my trusty Skechers which are less expensive and more comfortable. Due to them being less expensive I won’t feel as bad if they give out early.
[kr3933l] (score 1, diepte 0) If you have flat feet, onclouds.
[kr4env0] (score 1, diepte 0) Hoka bondi 8 👍🏻
[kr5208h] (score 1, diepte 0) wide hokas. My feet have never been happier.
[kr5pfct] (score 1, diepte 0) FitVille they have wide toe boxes
[kr65bjp] (score 1, diepte 0) Altra; lone peak, almost all of their shoes are wider then then other brands even before you pick a wide I do 12 hour and definitely recommend them
[kr7uqsi] (score 1, diepte 0) Hoka’s for sure. They’re expensive but so worth it, my feet and lower back stopped hurting after I got them

=== THREAD sys6a1 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2022-02-22  SCORE: 72  REACTIES: 38
TITEL: After a long while on my running shoes and painful feet I finally got these.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hxzzv1c] (score 19, diepte 3) You know they make closed toe Birks, right?
[hxzhsxr] (score 17, diepte 0) Love em or hate em, they are the best possible shoe for the industry.
[hxzinir] (score 17, diepte 1) I found my crocs too squishy. My knees would hurt. Switched to Birkenstocks and never looked back.
[hy19k2y] (score 14, diepte 1 OP) No sex was had, but i certainly feel sexy wearing them.
[hy0989v] (score 13, diepte 0) Prepare for so much sex when you have those on
[hy12qs1] (score 7, diepte 1) Yeah they are. You just gotta watch the bottoms cause the non slip tread wears off after a while.
[hxze8fk] (score 5, diepte 0) Smart move
[hxzy4bm] (score 4, diepte 2) That's  because crocs are made of plastic and they don't  breathe at all.This leads to sweaty feet.
[hy0pfeu] (score 4, diepte 0) I use the regular Bistro, curious about these fancier ones though.
[hy19eik] (score 3, diepte 1 OP) Yes these are made for the kitchen, non slip and easy to clean.
[hy1f911] (score 3, diepte 2) I have no idea other than "control freaks" tbh. We have to have black shoes too but they never cared if I wore bright yellow sneakers. But the fire and brimstone when I wore clogs, I even wore the strap on the back too which I hate.
[hxzjc8e] (score 2, diepte 2) Finally! Another person who isn't a Crocs lover! I find them too squishy as well and they give me blisters.

I do love my Birks but being open toed is no bueno in the kitchen.
[hy240zi] (score 2, diepte 3) I am using crocs and I wanna change big time now
[hxznf8u] (score 2, diepte 1 OP) So far they are great except I totally understand what people mean with wet socks. I'm considering cutting some holes in the sides.
[hy00r93] (score 2, diepte 0) Are these non slip? I just been using my
NB Shoes For Crews.
[hy059yo] (score 2, diepte 0) Do they make them non slip? Crocs always have hurt my feet so I can’t wear them.
[hy1frbo] (score 2, diepte 1 OP) Im considering cutting the holes in the side open but at the same time afraid i will boil my feet too.
[hy2ug28] (score 2, diepte 1 OP) They are bistro crocs made for kitchen. Really comfy but ugly as fuck.
[hy27e8v] (score 1, diepte 2) mine made my back feel fucked up so I changed to birkis, now red wings
[hy2y8h1] (score 1, diepte 2) it’s only a matter of time
[hy19s9t] (score 1, diepte 1 OP) They are just normal bistro with their brand inserts, If you put some soft inserts in your normal ones they also become fancy crocs. They just slapped a fancy name on them.
[hy1a4tc] (score 1, diepte 1 OP) Vans are a bit too hard for me to stand on for 12 hours, thats why im wearing running shoes before these. For obvious reasons they were not great. I feel that people who like soft shoes will love crocs and people who like harder shoes hate them.
[hy1c9lw] (score 1, diepte 2) Yeah I was doing running/trail shoes for a few years too. The new Vans hightops are really squishy. not like regular skate shoes. So I gave them a trial. 3 months, so far so good.
[hy1agl8] (score 1, diepte 1 OP) Oh damn, do they not allow it for safety or because it looks ugly?
[hy1bt93] (score 1, diepte 0) Got them too. I love them although I know, that at some point a boiling fluid is going to pour in there an cook my feet medium raw. 
Worth it!
[hy1nxvm] (score 1, diepte 0) Im super bummed i cant find them in colors
[hy206p8] (score 1, diepte 0) Crocs are actually my favorite. I'm just now on my 2nd pair after 5 years in the kitchen.
[hy2480f] (score 1, diepte 0) Do yourself a favor and cut a few vent holes in the sides by the toes. I wear the same crocs but without any ventilation you're gonna get some serious swamp feet. I heated a metal chopstick w my kitchen torch and added a few holes on each side.
[hy29igo] (score 1, diepte 0) Dude I have these and I love the foam in them so comfy. I don’t care how they look they feel great
[hy2uhgv] (score 1, diepte 1 OP) They look pretty sexy!
[hy2temp] (score 1, diepte 0) What are those?!?! They look amazing
[hy45hc2] (score 1, diepte 2) Thank yoooou!!!! Idc how ugly they are I needed to order these yesterday lol!
[hy456vg] (score 1, diepte 0) Just got a pair of my own and wore them for the first time last night!! So much better than my Walmart safe treads
[hy1dwqf] (score 0, diepte 2) Oh yeah. Put em in the dishwasher
[hy13twy] (score 0, diepte 0) I have a love/hate relationship with those shoes. We're currently on a break and I'm seeing a pair of Vans High-Tops. They have been pretty comfy. Waiting to see how long they last before I go back.
[hy1a3ew] (score 0, diepte 0) I love these, I have PF and back problems and do so well in my regular crocs with those insoles that I got a pair of these, and now they won't let me wear them because "the back is open"
[hy1eknu] (score 0, diepte 0) Never understood the appeal of these. Plenty of sneakers (plus a gel insert if needed) are plenty comfortable for a full shift on your feet. These things look so clunky and like your heels would lift out of them when walking. I need something that's more streamlined and form-fitted so I can be nimble on my feet.
[hy2ud0f] (score 0, diepte 1 OP) I was thinking of using a Stanley knife or something to cut them. Right now it's pretty cold and I still had sweaty socks

=== THREAD 1pgbygi ===
SUBREDDIT: r/Chefit
DATUM: 2025-12-07  SCORE: 5  REACTIES: 38
TITEL: Plantar Fasciitis from stamding too long - How to fix?
POST (source_id=post):
Hi

I am a new cook - previously transited from a corporate job. After 6 months of prolonged standing/walking in the kitchen i now have plantar fasciitis 

Can anyone share tips on how to alleviate the pain? 
I am already wearing compression socks, and cushioned Hokas with insoles for my flat feet. 
I remind myself to do calf raises on my shift  (i dont do it all the time, I admit)

Any other tips will be appreciated. 

Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nsq7fak] (score 14, diepte 0) For me it's stretching when I wake up and nightly after the shift. Stretching my calves takes a lot of the pain away as well. 

I've heard putting (some of) your weight on a lacrosse ball and rolling it around under your foot daily when you get out of bed also can alleviate a lot of issues.

I've also started using toe spacers when I stretch in the evening which has helped.

Also check your employers policy and state/local government about paid sick time. Limping around doing kitchen work with all the lateral motion is bound to cause problems in the ankles, knees and hips eventually so make sure you rest appropriately when you're in a lot of pain.
[nsq8u8i] (score 7, diepte 0) Might want upgrade from stability to motion control shoes.

How's the floor condition? Nonslip overshoes have helped me.

Ibuprofen and tylenol in combination.

Do the stretches.

Weight loss.
[nss55ib] (score 6, diepte 1) Shoes shoes shoes it’s all about the shoes.
[nsr6gxh] (score 6, diepte 0) Hokas made it worse for me. Clog with an arch is better. Massaging feet and stretching Achilles helps
[nsq6mnh] (score 5, diepte 0) First of all hokas might not be the right shoes FOR YOU. they were no good for me and I was pissed because they were pricey. 

Second. Exercise is important, I know it can be an exhausting day but building muscle (especially core muscles) can help with posture and everything else will follow. 

Don't lock your knees, you'll stand weird and mess up your knees and ankles. 

Make sure you are using days off to rest as much as possible.

Physiotherapists have been a god send for me.
[nsq7lw5] (score 4, diepte 0) I majored in exercise science before eventually working in kitchens. I’ve had plantar fasciitis dozens of times from running, hiking, working, etc. 

How to treat symptoms:

A bit of ice is okay but don’t get crazy, put a wash cloth on the ground with an ice cube on top use that to massage the effected area

Get a golf ball and roll your foot out before/after work or during if you’re able to sit down for lunch. 

Before getting out of bed in the morning, give yourself a brief foot massage and warm the area up a bit before putting all your weight on it. 

Treating causes:

A study came out sort of recently showing a connection between plantar fasciitis and narrow toe shoes. They identified a particular blood vessel that can get constricted, damage builds up because no blood flow, then injury. I went this route and got relief from a real wide pair of non slip sketchers but there may be others out there. Get toe spreaders for before/after work and get new shoes if you feel it necessary. 

Increase blood flow. Blood pooling up during work isn’t helping pump new blood through the area. Calf raises are good but you’ve got to work the muscles on the bottom of your feet with low impact. While sitting on a chair, place a towel, pair of pants, or whatever on the ground and try to pull the towel towards you by only scrunching up your toes. Do this with both feet, recruiting muscles from both sides helps strengthen more than isolating one side. This helps a lot, do this until the sole of you feet feels the lactic acid burn a little. Along with calf raises at work, doing toe scrunches whenever your standing around can help. The general idea being to increase muscle activation in your feet when standing around, try to be more aware of it like maintaining good posture in upper back.
[nsr9p8o] (score 4, diepte 0) Go see a podiatrist. The insoles they prescribed to me were discounted by insurance so were cheaper than some companies and better than just the store bought.
[nss6wr5] (score 3, diepte 2) When my feel start to hurt, it’s time for new shoes.
[nsqlu43] (score 3, diepte 0) I got the surgery for that and was out for 3 months. They had to detach my Achilles, shave the bone , reattach the Achilles and then you are non load bearing on that foot for 3 months. My other foot has the same problem but I’m not doing the surgery until later, It’s really a hard time. 

I just have really good insoles and buy new shoes frequently. Epson salt foot baths work and acupuncture gives immediate relief but the pain will be back the next day.
[nsr00lc] (score 3, diepte 0) You need arch support insoles and better shoes 

I swear by Spencer total support max

You need to stretch your calves and Achilles

I swear by a slant board on Amazon for deep calf stretch

Unfortunately PF is stubborn and hard to deal with
[nss9nj5] (score 3, diepte 0) Hokas have a raised heel which could be \*CAUSING\* your PF. I got posterior tibial tendonitis leading to PF from wearing Blundstone work boots with a raised heel in the kitchen. The raised heel shortens your calfs' natural range of motion and inhibits ankle dorsiflexion, leading to calf and achilles issues, leading to arch collapse in the foot, and then PF.

  
Chef bros far and wide, heed my warning. Clogs or at least something with a flat footbed/drop heel, or you will find yourself in extreme pain, potentially needing months or even years of physical therapy and reduced load (i.e. not working or working very limited hours). This injury is hell.

Those struggling with this, you NEED to see a physical therapist NOT a podiatrist. Podiatrists just want to inject your foot with steroids and put you in orthotics/heavily padded shoes/braces that are helpful for temporary symptom relief in some cases, but will NOT fix the underlying cause(s). You will only become dependent on the gear. PTs can diagnose the kinetic chain issues that are causing your PF (it's always downstream from something else), and prescribe stretching, exercises, and tissue work that will in time alleviate the condition. 

What helped me:

\-stretching my foot, ESPECIALLY the toes and big toe

\-stretching my calves

\-stretching my hamstrings

\-stretching my hips

\-gua sha/muscle scraping to break up adhesions in your muscles to increase blood flow and healing (chef bros, even those of us with healthy plantar fascia can benefit from this)

\-strengthening my calfs, quads, and glutes

\-balance exercises to train the intrinsic muscles in the foot (there's like thirty of them!)
[nsx55n2] (score 3, diepte 0) 28 years in kitchens. PF in both feet. I tried all of the stretches and massages out there. But your feet will never heal if you are constantly on them.  Good shoes give the only consistent relief Ive been able to find.  I wear KURU. The Kivi is their non slip work shoe. These shoes have made my life bearable. I have a couple of their different styles now for in and out of work.
[nsq5ukz] (score 2, diepte 0) Shockwave therapy was the only thing that worked for me.
[nste907] (score 2, diepte 2) Like I said, it's the only thing that worked.  I did custom insoles and regular physio and it barely helped.
[nsyxb3o] (score 2, diepte 2) I would skip the ball and use a rolling pin. You don't lose it across the floor
[nssjsxm] (score 2, diepte 3) THIS. My wife (nurse) had it terribly. She ended up getting 0 lift extra wide “barefoot “ style shoes” no issues In 4 years.
[nsq95dm] (score 2, diepte 0 OP) Thanks so much! I need to be disciplined enough to do all these.

 May 2026 be a better year for all of us! ❤️
[nssajhc] (score 2, diepte 1) Came here to say this. Hokas raised heel can CAUSE plantar fasciitis by incidentally shortening your calf and inhibiting ankle dorsiflexion.
[nsr8mhl] (score 2, diepte 0) Compression socks really help me as are the right shoes.
[nsrniw8] (score 1, diepte 1) Did that help? I'm on month 12 of recovery and just had some setbacks, doc is suggesting Shockwave but insurance doesnt cover so im looking at $250 a treatment × 4 treatments = $1000 out of pocket
[nsq72vf] (score 1, diepte 0) I assume that was my problem. But i gimped around for like 6 months to a year. I had been in it for a while when this happened and had no car. I got some Walgreens planter sleeves but for my club foot that may help. I just gimped through it. 

Don’t recommend but being a cook I was a poor so i just dealt with it. Try and strengthen your foot. It’s a thing online now but working a problem area and not just stretching is real. Especially if you’re a newb. I’d been on my feet probably 15 if not more before this happened.
[nthoeo6] (score 1, diepte 1) A frozen water bottle feels good to stretch with too
[nsq7iil] (score 1, diepte 0) Insoles for heals are like insoles, but they're for your heals of your feet specifically
[nsvb2d8] (score 1, diepte 1) All of this and kt tape to help with the blood flow to the foot.
[nsqayu8] (score 1, diepte 0) Custom orthotics. Highly recommend. Pricey but worth it. I suggest Upstep.
[nsr055z] (score 1, diepte 0) Yoga. Warrior pose. Find your foot.
[nsrlqs1] (score 1, diepte 0) A sleep boot and orthotics from a podiatrist visit.
[nsrn7of] (score 1, diepte 0) You need to see an actual podiatrist for this right now. Internet advise isn't going to cut it.


Depending on how bad it is, you could be looking at custom orthotic inserts, injections, or even years of recovery.


Don't fuck around with it. You DON'T want a torn plantar fascia. Please go see a doctor. And don't let them give you cortizone or steroid injections without an MRI first, because if its torn, those can further damage the muscle. Stem cell injections are OK.


Source: am on month 12 of recovery from a torn plantar fascia and speaking from direct experience
[nsrxixb] (score 1, diepte 0) I would recommend real work shoes with actual support. Comfy doesn’t always work well in these situations. 

Construction workers and nurses work in similar conditions. I would look into shoes/boots of those sorts. They also make chef types of shoes for the profession. 

My most comfortable shoes I ever used that never gave me aches or pains were actually chefs clogs with a wooden sole, they also had a slight heal which I believe helped correct my posture. 

Hope this helps.
[nss0onn] (score 1, diepte 0) Facing upstairs, toes on the stair, lower and raise your heels repeatedly.
[nss5oye] (score 1, diepte 0) I had orthotics made for my shoes they replaced the insoles that were wrong for my flatter than flat feet. They took a few days to get accustomed to but I soon forgot they were even there. I had relief within the month on a stupid 70 plus hour schedule. They helped my achilles tendon, knee and back too.
[nssk2fo] (score 1, diepte 0) Good shoes and insoles, focus on your posture (I'm six foot and often feel kitchen work benches are made for people around 5). If the bench is too short  get a dish pallet to lift up cutting boards or spread your legs sumo squat style. Lots of kitchens have thick non-slip foam mats to put on the line that cushion your feet. Use foot alignment socks or toe spacers when you're laying down. Some people find massages help, many use medications.
[nssmp5e] (score 1, diepte 0) Learn how to tape it up every day for work until it heals. There are tutorials on youtube. I eventually switched to barefoot shoes and that fixed all my foot problems. Might not work for everyone but it did for me.
[nst87f5] (score 1, diepte 0) sounds pseudoscientific but i did shockwave therapy for my PF and it completely resolved it. it was wild

if you dig into it a bit there’s a lot of research regarding the efficacy of shockwave therapy too
[nstd07q] (score 1, diepte 0) Idk if this is possible for you and sounds insane but, start jumping rope. It’ll strengthen your feet in a way that will lessen the symptoms
[nsuct52] (score 1, diepte 0) Walking. Calf, hamstring, and lower back stretches.   Downward dog pose will hit all that.
[nsuenjm] (score 1, diepte 0) Hokas didn't work for me, Birkenstock-Superbirkis were and are my go to for the kitchen. I have had foot and toe issues in the past and they were the best I ever came across for stability/support and they are also pretty indestructible.
[nswr6nf] (score 1, diepte 0) On Clouds and Hokas. I highly recommend the Hoka recovery slippers for home wear. 

Lots of stretching, I’ve had luck with rolling my foot on a lacrosse ball and normal stretches as well.

It just started for me less than 6 months ago and these have been helpful
[nt0hx30] (score 1, diepte 0) Check YouTube for stretches , and strengthening exercises ,PF is from over use
[nt4d0ie] (score 1, diepte 0) I just recently started dealing with this. Here is what I did or a combination of these. Anti fatigue mats, better arch support in your footwear. Roll your foot on a frozen water bottle or lacrosse ball. If you own a massage gun, blast your arches. Stretching is huge. Including the sides of your calf, it’s all connected. Hot foot bath 🛁 then massage.
[nt7jcqy] (score 1, diepte 0) [Plantar Fasciitis Gel Arch Sleeves](https://www.cvs.com/shop/cvs-plantar-fasciitis-gel-arch-sleeve-1-ct-prodid-894776?skuId=894776&cgaa=QWxsb3dHb29nbGVUb0FjY2Vzc0NWU1BhZ2Vz&cid=ps_dme_pla&gclsrc=aw.ds&gad_source=1&gad_campaignid=21127674858&gclid=EAIaIQobChMI1eyzvuSxkQMVsUH_AR2P3CE3EAQYEiABEgK3IfD_BwE)


I’ve had a lot of luck with these when I had it in both feet several years ago.
[nt7jf4g] (score 1, diepte 1) And after curing it, switching to Hoka Bondi SR shoes.
[nxrjhgu] (score 1, diepte 0) Literally quit. I was in kitchens for 15 years. Formed plantar fasciitis for the last 6 year of my kitchen career. I left the industry and it healed me
[nsqejah] (score 0, diepte 0) Have you c9nsidered amputation?

=== THREAD tz2y9j ===
SUBREDDIT: r/Costco
DATUM: 2022-04-08  SCORE: 19  REACTIES: 38
TITEL: Forklift Drivers: What are the best insoles money can buy?
POST (source_id=post):
So I stepped down to driver not too long ago and my knees were fucking demolished by the end of the day. I figured I’d get some insoles, so I bought some Dr. Scholls generic ones.  

Great, right? 

Except now all the pain that my knees transferred straight down to my heels and it’s damn near impossible to work with these all day. 

Any suggestions?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i3w87on] (score 34, diepte 0) If your feet and lower extremity pain is that bad, I recommend contacting a Podiatrist. Proper form fitted insoles will make a world of difference.
[i3wanjv] (score 24, diepte 0) I don't work at Costco or operate a forklift but I spent about 10 years selling high-quality footwear. I'd recommend Superfeet or Sole insoles. Substantially better than any Dr. Scholls or drugstore brands. Cheers.
[i3wldyr] (score 11, diepte 1) Second the Superfeet rec.  Not a Costco person, but a big guy with pain issues.

Also, buy good shoes.  Highly recommend Keens.  I've had bad knees and a bad back most of my life, and weight loss and exercise help those... but when my plantar fasciitis developed, I was really upset and hopeless.  Then I switched to Keens *every* time I wore shoes - and started wearing them when I would previously be barefoot - and the problem largely went away.  YMMV, of course.

The downside is that it made me more sensitive to all my shoes, and I've come to realize that a lot of "nice" ones are terrible.  I own and have blown through many pairs of Keens.  I'm a little worried as they seem to be tacking to a more fashion-conscious brand, and are making none of their new styles in my size, so I fear they may be struggling... but I'll deal with their disappearance when it happens.

Keens for any time I can get away with them.  Eccos for nicer outfits.  Minimal anything else, but Superfeet in them when I do. No more barefoot at home, either.

FTR, reallllly disappointed in the Red Wings I splurged on, for a number of reasons, but the terrible insole was way up the list.  Superfeet fixed that, at least.  Same for New Balance and Rockport and others... once I realized what decent insole support was like, and how much it helped, I looked at a lot of my shoes in a different light.  But maybe my feet are weird... you may have other issues.

Good luck.  Take care of yourself.  Concrete floors are a lot harder on a body than people want to admit.
[i3wg7oj] (score 7, diepte 2) This is the answer, go to a good podiatrist.  I had custom insoles made and it allowed me to keep my job.  It takes awhile to recover after you get the insoles but so worth it.
[i3w9ec6] (score 6, diepte 1 OP) I will look into this, thanks a bunch!
[i3wjhh5] (score 6, diepte 1) Spenco is another brand that is generally very good and readily available as a stop gap while you work through the process of getting custom insoles

One thing to remember is this could also be plantar fasciitis.   

Couple things  that you can do also is to fill a heavy duty ziplock with 1/3 water and 1/3 rubbing alcohol. 

Double bag it and freeze it.  It will make a super cold slush. Use this to ice your feet nightly ( just te freeze the bags!!)

Also use a tennis ball on the floor  to “roll” your feet while sitting in a chair
[i3wehq1] (score 5, diepte 0) Insoles will help, buying the right footwear is essentially what you need.

Redwings or Worx ( by Redwing) are great for working on hard flora and industrial and manufacturing, when I switched to these my feet and knees were not sore or as sore with other shoes, such as new balance or sketchers for work etc.
[i3wxhu7] (score 5, diepte 0) Super Feet. The OG greens are great but you need room for them
[i3wkg85] (score 4, diepte 0) Not a forklift driver (unfortunately) but I worked on my feet for years and had a lot of foot/ankle pain due to past injuries. I now have superfeet insoles in all my shoes and have very little pain.
[i3wbiu8] (score 3, diepte 1 OP) These look great, I’ll probably end up getting them. Looks like Orange suits me best!
[i3wfi7f] (score 3, diepte 2) Nice! If you have an REI or outdoor gear store nearby, they likely sell them. They can also help ensure you pick the correct profile. Good luck!
[i3x14rc] (score 3, diepte 3) They are actually a quality product. 

I managed a sneaker store for 20 years
[i3whm5l] (score 3, diepte 0) Keen boots Powerstep insoles squats and deadlifts lose weight be conscious of your posture
[i3w8clh] (score 2, diepte 0) I'm not a forklift driver but these things saved me in the Army: [https://www.amazon.com/Dr-Scholls-Custom-Orthotic-Inserts/dp/B004G7LRJG](https://www.amazon.com/Dr-Scholls-Custom-Orthotic-Inserts/dp/B004G7LRJG) 

They are pricey, and you need to find a pharmacy or something that has the machine you stand on so it can tell where your highest pressure spots are on your foot, and it tells you which insole to buy. And your shoe almost *has to* have removeable insoles so you can take them out to make room for these, but once you do it's a huge difference (at least to me it was).

Another option is taking your shoes to an actual shoe store and asking if they can help. I did this with my more recent work shoes (office shoes) and they pulled the liner up and layered on some strips of fabric in just the right spots. This was free cause I got the shoes from that shop, but they guy really knew what he was doing.
[i3x2mhn] (score 2, diepte 2) Birkenstock is also a good brand. They are also very durable. I play basketball in mine plus daily walking and they've lasted 3 years. They are not meant to be squishy and soft. Most good insoles won't be.
[i3ww66p] (score 2, diepte 2) My podiatrist told me to save the money and just buy Spencos as they would be 90% as good as custom orthotics for me at 10% of the price.
[i3x3r81] (score 2, diepte 1) I second Red Wing
[i3xeh4v] (score 2, diepte 0) Finally something I'm really knowledgeable about, assuming you really just want insole advice for workers.

[Impact Gel Insoles](https://impactgel.com/search?type=product%2Carticle%2Cpage&q=insole)

I used to have to wear work boots on concrete/asphalt for 10-14 hours a day. These things were like magic.
[i3zdsal] (score 2, diepte 1) /u/weekendfrequent6251 If you're in a warehouse and going to spend $100 on a safety toe shoes, you might as well get the more durable and comfortable Timberland offerings. CAT shoes use memory foam insoles (feel great for 2 months, then terrible) and are made by Wolverine Worldwide (poor quality and one of the worst companies in the world ethics-wise). The Timberland drivetrain has a nano-composite toe which will be much lighter than a steel toe. Timberland shoes are also beloved for their Anti Fatigue insoles.
[i3x277n] (score 1, diepte 1) Ehh, most custom fitted insoles are clinically shown to not provide much difference over a quality over the counter insole. It's still potentially worth visiting a podiatrist or your primary care physician but note that most insurance won't cover custom insoles because of the ineffectiveness.
[i41v1qo] (score 1, diepte 2) >Reply

i haven't had custom insoles but have had multiple over the counter ones, one even recommended by a doctor. they all suck.
[i3w9h7y] (score 1, diepte 1 OP) I’ll have to give them a go, thank you very much for the response!
[i3waylp] (score 1, diepte 2) You're welcome, hope they help!
[i3wa8fe] (score 1, diepte 0) I'd check your posture and industrial hygiene too. you might be overlooking something.
[i3wbf9i] (score 1, diepte 1 OP) Never heard that term before I will look into it thanks!
[i3wb8tz] (score 1, diepte 0) 10 Seconds (used to be New Balance) pressure-relief insoles
[i3whe4a] (score 1, diepte 0) Powerstep
[i3wu5jf] (score 1, diepte 0) I don't know about you but for me losing weight reduce the body gravity pressure on the feet.
[i3xg09i] (score 1, diepte 0) I also stepped down to forklift Driver. Sure to us having to wear protective toe shoes, i ordered CAT steel toe shoes. Very comfortable and are not heavy like other brands. Here's the link to Amazon:

Caterpillar Woodward Steel Toe... [CAT work shoes](https://www.amazon.com/dp/B077SXKQH3?ref=ppx_pop_mob_ap_share)
[i3xvx7c] (score 1, diepte 0) Superfeet is a good and easy pick, but Roadrunner has customs that are AMAZING.
[i3y75hv] (score 1, diepte 0) i've tried every brand of insoles/orthotics on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and immediately all my foot pain went away (and back pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable. And much sturdier than those dr.scholls gel ones.
[i3yi270] (score 1, diepte 0) Check out powerstep orthotics, better than my custom orthotics
[i3zjfym] (score 1, diepte 0) Superfeet, until you can work with a podiatrist and get customs. My Pod even used feet wedges on the Superfeet to "trial" her plan for the customs.
[i3zpgwi] (score 1, diepte 0) This may sound crazy but from my own personal experience i will tell you to look into doing some mobility exercises. Try something like the ready state app or web site. It will help relieve the pain and stop it from reoccurring as often.The older i get the more i find it helps, Once i started loosening up i  no longer need my insoles.
[i3zuskr] (score 1, diepte 0) Not insoles. Compression socks were a game changer for me spending the day on concrete
[i435yl7] (score 1, diepte 0) When you’re on the lift try to stand with your knees slightly bent, not straight. It will greatly reduce your knee pain.
[i43jeof] (score 1, diepte 0) [https://www.amazon.com/gp/product/B07FSJPWMV/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&psc=1](https://www.amazon.com/gp/product/B07FSJPWMV/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

&#x200B;

i use these right now and feel pretty good at the end of the day. i also used sofsole
[iok9hyy] (score 1, diepte 0) Podiatrists suck. Just my two cents
[i3we9ad] (score -5, diepte 0) Insoles make you weak because they compensate for a lack of strength. If you wear them you should still perform exercises. Visit a physical therapist.

