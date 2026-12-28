# Label-batch batch_0377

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
Schrijf het resultaat naar `batch_0377.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(7 threads: 1ircaf6, 1ivdrxy, xpnaka, 3w071s, 1e1v59v, 1urpqiq, tq8zze).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ircaf6 ===
SUBREDDIT: r/Hypermobility
DATUM: 2025-02-17  SCORE: 14  REACTIES: 33
TITEL: Does anyone else have plantar fasciitis?
POST (source_id=post):
I've had plantar fasciitis since 2021. I've tried everything. Recently I went through a round of PT and I'm worse off and have nerve pain as well in my feet. I feel completely hopeless I'll never get better. I'm only 27 and I am just so sad. I can't keep up with my friends and nobody understands how bad the pain is. I just wonder if it's related to hypermobility and fibromyalgia and there's no way for me to get better. Apparently I have flexible flat feet. I will do anything at this point, if anyone has advice.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[md7b4ks] (score 12, diepte 0) I also have flat feet. Very high arches that collapse very easily. PT can help, but biggest thing has just been good arch support inserts and shoes. Got some prescription inserts, they help a lot. Not so much with feet pain, but they keep my knees/hips/back in a better position and that helps a lot.
[md7hr1u] (score 7, diepte 0) Yes severe pain .. awful. The first got it when I was about 25 and the extreme pain lasted about a year and then it just hurt whenever I’d stand too long but then I re-injured it and again it took six months to heal, you just have to be careful forever!
[md84gcg] (score 6, diepte 0) It’s so awful but is there is hope, i got rid of mine completely. For me it all came down to footwear in the end. Mainly I can’t be barefoot at home, crocs are among the best for it, they’re supportive and soft. Out of the house I only wear trail runners or other athletic running/walking shoes. Currently in altra which are amazing but the zero drop may not be what you need right away, i used Merrill and inov8 before them. Good luck!
[md7qjkh] (score 3, diepte 0) You can try off the shelf orthotics - I have flat, over pronating wide feet and an extremely rigid orthotic works well for me. 

Obviously you need to find out what type suits you, there's full length, 3/4 length, comfort types and the rigid types. 
An example is Vasyli brand you can look up and see the various types. 

You can get an ultrasound and have cortisone injections to give you some relief. 

Calf stretches can help but I do understand what you're going through. My feet are absolutely shocking and I can't wear so many types of shoes as my whole foot and toes just ache. 

My podiatrist said I've got the most hypermobile feet he's ever seen 😄
[md8m2nd] (score 3, diepte 1) I agree with the rigid orthotics. I tried various different inserts, gel, felt, heel and full. It was only once I got some that were super rigid at the arch that I started to feel improvement and was able to slowly walk again.
[md8n020] (score 2, diepte 2) It's definitely trial and error. I have some custom orthotics and they're ok but nothing special. They have lasted years so luckily the $ was worth it but I wouldn't get them again.
[mdagjj0] (score 2, diepte 1 OP) Wow! It's good to know I'm not alone. I figured it probably has to do with hypermobility. Fingers crossed more PT helps if I don't overdo it and the new orthotics from my doctor (custom)
[mdag9qr] (score 2, diepte 1 OP) Thank you! I'm trying to take it easy to let my feet rest but I got very discouraged yesterday because I went through 2 stores and I was in so much pain even with meloxicam. I might need to try some different shoes right now I do hokas gym shoes and recovery slides.  I always end up wearing out my other slippers so fast.
[mdaz5kn] (score 2, diepte 1) Wow, I went through a similar journey!  I also only wear crocs at home and wear Altras all other times, I use superfeet inserts, though (berry). The combo has worked for me. I try to do foot exercises from the various times I went to PT for PF, do the alphabet before I get out of bed every morning, but the only other thing I've been able to stick to is rolling my feet over a spiky ball every day(I have the rad roller ball).  I am so glad to see that I'm not the only one that finally landed on crocs at home :)   I have really wide feet and the new widened splay that came from strengthening feet and using Altras means that finding shoes is hard!   I used to use Merrils before, but got to be too narrow and can't go back. Good luck! You can find relief -- but may slip back into pain again, that may mean you need to get new shoes + up your foot strengthening exercises.
[md8mkoh] (score 2, diepte 0) A combination of custom orthotics and more importantly, the Tenex procedure got me to nearly pain-free function of my feet. The Tenex procedure removes the scars tissue on the plantar facia. Setting up the equipment took longer than the treatment itself and recovery was about two weeks in a walking boot. I can't recommend the procedure enough for chronic extreme pain and disfunction.
[md8nt44] (score 2, diepte 0) I had it bad for several years. Tried everything, including seeing a podiatrist who eventually (after prescriptions creams, physical therapy, and sleeping the boots) recommended SURGERY (what?!).

I happened to go with my wife to a chiropractor (don’t get me started) and asked him about plantar fasciitis, and he sent me to this lady with a PEMF machine (used on horses). I had 5 total treatments ($75/each; not covered by insurance) about 7 years ago and it has completely resolved. 

She also claims it works on other areas (carpal tunnel, backs, etc). I tried to resolve issues with my shoulder but didn’t have any luck with that. So I have no idea why or how it worked, but it did work on my feet.

You can probably google PEMF near me and find someone nearby (likely at a Chiropractor, although the lady I saw was in a barn!). The larger machines they use are upwards of $20K. 

Good luck!
[mdal00u] (score 2, diepte 2) Completely painless. Literally couldn't feel anything.
[md8oihm] (score 2, diepte 0) Ugh yes. I’ve had plantar fasciitis off and on since college. I’ve always assumed it was related to hypermobility and flat feet, but I guess I don’t know for sure.
[mdafc2a] (score 2, diepte 1 OP) It has to be. It's so annoying how there's not a specialized doctor to help with the big picture and how it affects you
[md94g12] (score 2, diepte 0) I actually got PF from orthotics that were supposed to help my flat feet.  They also destabilized my pelvis/SI.  I did all the things but what got rid of it was shock wave treatment.  I wear Oofos shoes in the house and outside I always wear Brooks sneakers that I had a running store help me get fitted for.  The stretching boots helped a little too.  Shockwave was expensive and painful but worked.  Some chiropractors offer it and my foot doctor even offered it.
[md9ikor] (score 2, diepte 0) A combo of good arch support insoles, calf muscle stretching, and working on massaging the knots out of the calf muscles did wonders for my plantar fasciitis type pain. I need to do some maintenance, because the calves are so prone to tightening up and causing problems. YMMV, but good luck figuring out what works for you!
[mdaetjn] (score 2, diepte 1 OP) Thank you, I'm determined to figure it out! They are ordering me custom inserts
[mda258t] (score 2, diepte 0) Plantar fasciitis, flat feet, and bunions for most of my life. I can’t speak for fibromyalgia, but it is very likely related to hypermobility. My podiatrist was the first to notice that my foot pain was probably caused by alignment issues starting in my super hypermobile hips. The biggest change for me was getting prescription inserts, but I’ve heard that other inserts might be just as good. Find another PT and see a podiatrist if you’re not already (seems like you are, so keep going to them or switch if it’s not helping). 

I know how hopeless jt feels and I’m sorry. Mine eased up, and I hope that yours does as well 🖤
[mdagobn] (score 2, diepte 1 OP) Thank you 😊 some days are harder than others to stay positive. It really helps to know I'm not alone 🩷
[mdd4v0y] (score 2, diepte 2) Never alone dear :)
[mdb2f5u] (score 2, diepte 0) This might sound crazy but so does hyper mobility 😝 have your B levels checked. Low B levels can be contributing to feet issues. It was my issue once I got my B vitamin levels to where they should be my foot issues resolved
[meb3or4] (score 2, diepte 0) I have plantar facilities, had it since I was around 15 (19 now), aswell as flat feet + ankles that roll in, and good old hypermobility. It the hight of it, I struggled to walked from class to class in high school. The main culprit was that i was wearing doc martins and flat thongs (flipflops) everday outside of school. Which doc martins are the WORST kind of shoes for people with feet issues. Iv been through a few rounds of electrical stimulation (WHICH SUCKED). I now have my plantar facilities & hypermobility mostly under control, I work a job that has me standing for up to 12 hours a day, which I'm able to do without a alot of pain. 
My main tips r (and this is from my experience, everyone is different, so some things might not work for you and your lifestyle) -
1. Buy good shoes - I normally spend 100+ bucks on a pair of shoes, my work boots r 250 bucks (ain't flexing, just trying to make the point.) Buying good quality and more importantly, shoes made for feet issues is the biggest way I control my pain. But at the same time, I am barefoot ALOT (average Aussie moment), when I'm at home, I'm barefoot, walking to the beach, barefoot. letting my feet be feet (ik sounds weird) has helped alot too, specially with building strength (point 3)
2. Orthotics - I have custom orthotics from a podiatrist. Those mixed with good shoes r the key. If u r able to spend the money, get custom orthotics, not just ones from the chemist. And get check up ever few years to make sure they r still working for u.
3. Feet strength - when I first started my job, it was hobbling up my driveway, I could barely walk. Now I can go meet my mates after work and walk about the shops, even wear my doc martins to the pub for a few hours (they wouldn't let me in in my work boots, could be considered a weapon). Building practical strength in your feet is so important. And I say practical, coz I ain't saying stand for 12 hours a day to build strength, more do thing normally to build that strength. But balance that with a good portion of rest, don't let the thought of pain stop you from moving, because it will only get worst.
 I ain't saying these things will get rid of all pain, I still have alot of pain everday, 1 part of all this is that I have just become numb to most of my pain.
I understand what your going through, I thought I would be in a wheelchair by now because of the amount of pain I was experiencing. You have this mate, it fucking sucks but celebrate the small wins, keep your head held high, and remember what your doing this all for
[md7c2c4] (score 1, diepte 0) I have it too. Still working on all of it with phisio
[md7dyjx] (score 1, diepte 0) Try capsaicin supplement, daily 2x day for at least a month.
It's found in chilli peppers. My mom found a letter in which my grandpa said he cured his that way, and she had it too so she figured why not? It worked for her too.

I've never had it long term myself but who am I to argue with grandpa cures.
[md9cee5] (score 1, diepte 1) Whaaaaaaaa!
[mdao1ri] (score 1, diepte 2) There actually have been quite a few clinical studies showing its effectiveness against neuropathic pain, mostly in high dose topical applications. 

Here's one if you're curious! https://bmcneurol.biomedcentral.com/articles/10.1186/s12883-017-0836-z
[mdbrgo9] (score 1, diepte 3) Just ordered some supplements and cream from Amazon.
[mdafvpv] (score 1, diepte 1 OP) I actually tried it and it didn't do too much for me. I'm wondering if maybe I need another scan to see if there's tears or a lot of scar tissue again. Glad it worked for you!
[mdafkdb] (score 1, diepte 1 OP) Thank you!! I'll have to ask about it. Did it hurt?
[mdaf73a] (score 1, diepte 1 OP) I'll have to ask about this! I was not a fan of the graston technique so maybe that or acupuncture I heard can help.
[md99e04] (score 1, diepte 0) The only thing that helps me is special insoles for my shoes
[mdaf1a1] (score 1, diepte 1 OP) I have been wearing only hokas but just this week getting custom inserts from my doctor. Hopefully they help
[md9k8qa] (score 1, diepte 0) I and other friends of mine have gotten relief from this prostretch foot rocker
[prostretch foot rocker.](https://myprostretch.com/)
[mde6ypm] (score 1, diepte 0) Yup. I, therefore, love my superfeet insoles & my massage gun.
[mdoox9z] (score 1, diepte 0) Yes! I can only wear Vionic shoes. There’s a dr berg YouTube video about stretching the opposite way from what everyone else says this worked for me. I had it for years but it’s resolved now.
[mez9i2s] (score 1, diepte 0) Only thing I have found to help are Protalus insoles. Not the Elite model though - too thick. You have to get the T-100 or the OLD black and blue ones. The T-100 are great though and last forever. It actually corrects the ankle which is good!

=== THREAD 1ivdrxy ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2025-02-22  SCORE: 19  REACTIES: 33
TITEL: Shoe recommendations for hypermobile ankles and feet?
POST (source_id=post):
My hypermobile feet and ankles suck. My arches are high until I stand, where my feet overpronate and my arches flatten. So many shoes don't seem to support my feet nearly as well as crocs do- the only shoes I really wear anymore. Aside from that, I also prefer shoes with a wide toe box- preferably the type found on barefoot style shoes. I'm honestly trying to find a happy medium of good wide-toe shoes with good arch support.
Anyone have any recommendations? Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[me4uj2j] (score 19, diepte 0) Hoka’s are really good! They’re just kinda expensive. But they’re wide toe box and really comfortable. I have flat feet and no arches and they help so much. And they support so well.
[me4v3hf] (score 5, diepte 0) Hoka bondis are more stable, Clifton's are softer but still supportive. I love both, but wear Clifton's more often. The Clifton's I get half a size up and they have a pretty roomy toe box, the bondis I got a men's wide and they're good too. I have big, wide feet with fallen arches and can walk miles in my Hokas.
[me52zmw] (score 5, diepte 0) I have almost completely flat feet and overpronation too. I also have a bunion which causes a lot of pain. I've been wearing classic Dr Martens for a few months now; the way they lace up past my ankles has really helped with stability, and the wider than average (although not technically wide) toe box has been great. I went a size up for more toe room, and I have to wear a tie spacer for my bunion, and two insoles, one for arch support, and one under that to close the gap between the top of my foot and the shoe, as I have very narrow feet. I've found them to be overall far more supportive than any other shoe I've tried. They also don't get damaged anywhere near as much as other shoes, and are pretty water resistant in wet weather.

The only downside really is that they're not great during hot weather, but I'm in the UK so it's rarely an issue for me.
[me4rrg1] (score 4, diepte 0) I wear keens they hold up and helps my feet. But I also will use compression stocking on bad days for ankle or brace. I just got a pair without backs for that.
[me724x4] (score 4, diepte 0) Birkenstocks! Not just for hippies lol. After a laaaate diagnosis the fact I loved them teens on made sense. Yes there is a level of breaking in for some. Not for me. My arch is so high it barely touches the shoe’s arch. Wide enough my little toe barely rubs. The toe bar to grip when you walk is nice and I think it helps keep my feet strong. It’s not all sandals. The deep toe cup helps with cushioning as well.
[me6gbic] (score 3, diepte 1) My life changed when I got my first pair of hokas tbh. I can walk twice the distance a day in them
[me598k9] (score 3, diepte 0) I just got [these](https://www.amazon.com/dp/B098DG6153?ref=ppx_pop_dt_b_product_details&th=1&psc=1). I went on vacation and walked all over and my feet didn’t hurt!  I got them from a recommendation on this subreddit.  Wide toe box and arch support but also flexible material because my feet swell.  BZees ankle boot.
[me5pm11] (score 2, diepte 1) Dyads got replaced by the Ghost. I personally prefer the Brooks Adrenaline GTS which is a stability shoe with Guiderails. I found what worked for me by going to a running store and trying on a bunch of options to narrow down the best fit and feel.
[me4vbs1] (score 2, diepte 0) I have the Hoka anacapa mid which are fantastic for ankle support. However I use custom orthotics with them for arch support.
[me69awt] (score 2, diepte 0) There’s a danish company Ecco, I got my son some. He has hypermobility and they’re soft but wide toe box seem good.
[me6jmd8] (score 2, diepte 0) I’ve been really liking the Vivaias I took from my mom. Bonus you don’t have to bend down to take them on and off
[me7mlei] (score 2, diepte 0) Much like our disorder is going to be a spectrum of feet and shoes.

I'd suggest going to an podiatrist and see if you need orthotics to help support your feet.

Fleet feet is one chain of stores that also offers foot modeling to help find shoes that will best fit your type of foot. I've found them to be really helpful, and it's helped me figure out which shoes work best for me. I'm sure there are other stores with this tech but this is the one that comes to mind first.
[medg3sp] (score 1, diepte 2) Funny, I was going to recommend Ghost. I was fitted at the Running Room years ago when I was doing CouchTo5k. Unfortunately, my knees got angry after about five weeks and I could only walk, no more running for me.
[me85uyh] (score 1, diepte 1) They are expensive but I have found them at places like Ross or Gabe's for a lot less money
[me7x3ys] (score 1, diepte 1) Gonna give these a try, I think. Thanks for linking!
[me5ym71] (score 1, diepte 0) I wear almost exclusively Solovairs in winter (with orthotics), and I’ve been always wearing boots that keep my ankles in for more stability. I usually go for a full size up for the extra toes space and for the orthotics. In summer I found that crocs are really comfortable even if they ugly as sin, but the fact that they are wide AND that I can put the strap on behind my heel helps a lot. I can’t wear other sandals or Birkenstocks because they are too heavy and hard on my feet and without support I injure myself easily. Been dealing now with a muscle oedema in my right foot for two years and a couple of sprains in my left foot. Learning how to walk again with my PT lol
[me8grsd] (score 1, diepte 1) Love them.  Been wearing them for years.
[me8gwdq] (score 1, diepte 1) Me too! They have a really stable sole
[me8hope] (score 1, diepte 2) Yes I was very surprised.
[me6nlm8] (score 1, diepte 0) I like Hoka, and just last year I got two pairs of sneakers by Merrell for a trip to a rainy place - liked them so much I ordered another style, which is proving just as comfortable. I also like Ecco, and some of the Cole Haan shoes if I need something dressier are fantastic.

I have very high arches and I try not to overpronate. I have knee problems that get spicy when my plantar fasciitis does, but I also have lots of heel papules - one is the size of a marble and can be achy. I don’t feel it at all in the Merrells.
[me6qj95] (score 1, diepte 0) I usually wear crocs, but for something more substantial, I got custom orthotics and wear them with barefoot shoes, which tend to have a wide toe box.
[me6qkps] (score 1, diepte 0) I have similar issues as you and have recently gone through this same shoe journey! 

Re: arch support, I recently learned that it is really important to get stiff shoes that don't bend or twist if you press on the opposite ends! 

It can be tough to find shoes with both wide-toe boxes AND good arch support--I get around this with insoles! I use these ones: [https://pedagusa.com/17947-287947-holiday/](https://pedagusa.com/17947-287947-holiday/), but that brand has a lot of other options depending on what kind of support you need for your arches exactly. Really high quality and pretty affordable too. If you decide to go with insoles, ideally you would bring them with you to shoe shop to make sure they will fit ok in whatever shoe you end up getting. 

Birkenstocks are good shoes because they have built-in support, I have a pair of there sort of "croc-style" slides as my house shoes. 

I also recently got a couple other new shoes I'm really liking so far:

I got these Dansko shoes recently, they have some level of support built in too [https://footwise.com/collections/shoes/products/4359-751075](https://footwise.com/collections/shoes/products/4359-751075) 

And I also just got a pair of the Hoka Gaviota 5s which I LOVE. Very wide toe box (comes in a wide size too!), very comfortable. These don't have any built in arch support though, so insoles are a must for that: [https://footwise.com/collections/shoes/products/1134270bwht](https://footwise.com/collections/shoes/products/1134270bwht) 

(This isn't a shoe recommendation, but if you are able to see one, a good podiatrist can help with picking out shoes that will work best for your needs!)
[me6shx2] (score 1, diepte 0) Brooks Adrenaline line is where it's at for stability and high arches. Had the Ghost model asa hybrid and medium arch before that.
[med03r0] (score 1, diepte 1) came to suggest the same. i have leather bostons. eva bostons. and a pair of mayaris. i'm planning adding a pair of their sneakers to my collection soon. burks are deceptively comfy and help me to stave off muscle fatigue in my lower extremities (unlike any other footwear i've tried). being able to have them recorked/resoled is an added bonus.
[me79qey] (score 1, diepte 0) Not a specific shoe reccomendation, but you're going to want to look for shoes labeled as "stability" shoes. They are for overpronaters and will have additional support for the arch. I'd reccomend going to a running store and asking them to bring you a bunch of stability shoes, and just trying them on to see how they fit *you*. Everyone's feet are different and weird in their own ways so I don't know how much specific reccomendations will help you. Alternatively, if you are able, you can see a podiatrist who will be able to prescribe you orthotics or if your insurance covers it, get you fitted for custom orthotics. 

I feel your pain though, I'm also a severe overpronater with very high arches until I put weight on them! It's been a real challenge but my orthotics help a lot.
[me7a1us] (score 1, diepte 0) I am in love with Arcopedico shoes. They are pricey but I've had pairs last years. They have excellent arch support and supple uppers (I buy the vegan ones, but the leather ones also look soft) that accommodate funny toes and bunions and stuff. Lots of styles, but I'm a big fan of the boots and mary janes. They also have more sneaker-y things. 

They have several different sole styles and for me the "posh" soles are miles better than some of the other ones, but I expect this will be different for everyone. 

Aside from sneakers, these are the best shoes for my weird EDS issues (super f'ed up achilles tendons, pronation, arches that smoosh on walking, strained plantar muscles, inexplicable big toe pains, etc.)
[me7bqj7] (score 1, diepte 0) Birkenstocks work really well for me
[me839jf] (score 1, diepte 0) I have the same issue. I wear ASICS. I also use to have shoe inserts but my ankles got so bad that I currently have ankle & foot orthosis (AFOs) & my doctor told me I need foot surgery because my ankle isn’t above my foot. I’ve been told to wear ASICS by multiple podiatrists. Definitely see a doctor you might need inserts or some other intervention to keep your feet up properly.
[me85epp] (score 1, diepte 0) Brooks Ariel shoes are great!
[me8d318] (score 1, diepte 0) Oofos!
[me8ng3f] (score 1, diepte 0) I don't have a particular shoe recommendation, but I do have an insole recommendation. My PT has me wearing these and they've helped a lot. [Power Step Pinnacle Insoles](https://a.co/d/47xxBJS)
[me9nehv] (score 1, diepte 0) I am the biggest fan of Danner's hiking boots. No wide width women's shoes for some insane reason. The boots are insanely comfortable, supportive, warm, durable. Expensive and 100% worth it.
My aunt wears Hokas to deal with her collapsing ankles.
[meekqnn] (score 1, diepte 0) I love several Dansko styles.  For summer flip flops I swear by Archie’s.  Ecco doesn’t have quite enough arch support for me.  For insoles, Sidas are the best.
[mervzns] (score 1, diepte 0) I have high arches and extremely bendy feet. I swear by FitFlops. They have a million styles of sneakers, sandals, boots, and dressy flats, the sales are pretty good, and you can get a secondhand test pair on Poshmark or Mercari for $30. They're so supportive I wear their hightops for pro-level hip hop and house dance classes.
[me4rpcj] (score 0, diepte 0) Brooks Dyads tick all the boxes. I've got similar foot issues and they're what my podiatrist recommended... with a professional fit, I've ended up with wides, which have a really roomy toe box (no more ingrown toenails, for the first time in my life!).

Frustratingly, I overdid it walking in them up and down slopes and ended up with metatarsalgia which didn't resolve with conservative measures... but on the plus side, the Brooks have plenty of space for my new custom orthotics. 🤦🙃

=== THREAD xpnaka ===
SUBREDDIT: r/Biohackers
DATUM: 2022-09-27  SCORE: 8  REACTIES: 33
TITEL: Improving circulation to hands and feet?
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iq5ey4q] (score 6, diepte 1) I second wim Hof! It’s been absolutely amazing to improve circulation for me.
[iq54sw5] (score 4, diepte 0) Yes, exercise. The greatest blood flow promoter
[iq4z6gn] (score 3, diepte 0) Look into the Wim Hof method. He has some great free videos on YouTube or there is premium content on his website.
[iq55sj2] (score 3, diepte 1) I appreciate this answer, and should have been clearer in my message - my fault. I do exercise - typically about 60 minutes of strength training 4 days a week and 30-45 minutes of aerobic exercise 3-4 times a week (generally running or rowing machine, periodically biking). 

Should I be doing something different than the above?
[iq7kstr] (score 3, diepte 3) Shit tier advice, anaemia doesn’t cause cool peripheries and aspirin doesn’t improve circulation.
[iq5zvfr] (score 3, diepte 1) Thc destroys the body?
[iq5mknw] (score 2, diepte 2) Is it good for raynauds?
[iq562of] (score 2, diepte 2) Great job, that’s a really good routine. Keep it up. There are some things like aspirin that helps circulation but honestly, you may want to get a comprehensive blood test. Check your CBC and other blood markers. You could be anemic, the only way to know for 100% is to get tested
[iq577rn] (score 2, diepte 0) Have you tried hypoberic chamber? This may help increase oxygen flow to your blood vessels. There are places like Restore that have it. I would look into sauna and red light therapy too.
[iq5g1ad] (score 2, diepte 1) I have a red light unit, and want a sauna. Saving. 

Would I need ongoing hyperbaric or just a series
[iq5rmyi] (score 2, diepte 0) I tried the speed hound compression boot system. It was effective for reducing recovery time and I also felt less numbness/tingling in feet which is one sign my circulation is not up to par.
[iq62luz] (score 2, diepte 1) Lol
[iq68lir] (score 2, diepte 0) Vitamin b-12 deficiency is a common reason
[iq6omx9] (score 2, diepte 0) Or cayenne pepper or royal jelly
[iq79shw] (score 2, diepte 0) Not sure about your gender, and if you go on birth control pills, but for me all my coldness in my body almost vanished once I stopped with them. I’ve always been known as the most freezing person at any place I’ve been. Not anymore.
[iq5gdt4] (score 1, diepte 2) I would try 4-5 sessions and see if it helps. Some places offer packages.
[iq5r78p] (score 1, diepte 2) How are your results with the red light therapy and what are you using it for? I’m looking at the PlatinumLED BioMaxx 1500
[iq6rep7] (score 1, diepte 2) How is your glucose level?
[iq7xzrs] (score 1, diepte 3) In range.
[iqairr9] (score 1, diepte 3) What?
[iq5mytt] (score 1, diepte 0) Do hot yoga a few times per week, which has massive benefits both physically and mentally, including improving circulation to the hands and feet.
[iq5odui] (score 1, diepte 0) Supplements that seem to help me at times with this:
Cayenne, Pomegranate, Mg, Iodine, EGCG, Taurine, Vincamine, K, Gingko, Forskollin, cod liver oil
[iq8ubz5] (score 1, diepte 1) Got to love some good K
[iq7c313] (score 1, diepte 2) https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2228270/
[iq6k3fv] (score 1, diepte 0) Have you tried Diosmin Hesperidin before?
[iq7jme9] (score 1, diepte 0) Low thyroid activity. A bit of iodine and you should feel warmer immediately
[iq9634b] (score 1, diepte 0) Guarana helps bloodflow
[iqbopp8] (score 1, diepte 0) Anemia. Which doesn’t just mean Iron btw. Try folate in the MTHF form, it’s cheap and definitely stopped by cold hands and feet. Now Vitamins sells one and it’s like $13 for 90 tablets I take 4 every morning. Also wouldn’t hurt to add in methyl b12. They work together.
[iq92pbx] (score 0, diepte 4) Oh shut your dumbass up. Me telling him to get bloodwork is shit tier advice? Yeah, go ahead and tell him to try your herbal drink in order to fix his mysterious problem
[iqa1mjj] (score 0, diepte 5) 😂 alright edgelord calm down, I didn’t say that, I pointed out precisely the bullshit you wrote. Perhaps if you spent less time posing in the mirror and more time reading you’d be able to give better advice 👍.
[iqa1unw] (score 0, diepte 6) [https://www.piedmont.org/living-better/5-symptoms-of-an-iron-deficiency#:\~:text=Cold%20hands%20and%20feet%20can,provide%20oxygen%20to%20their%20tissue](https://www.piedmont.org/living-better/5-symptoms-of-an-iron-deficiency#:~:text=Cold%20hands%20and%20feet%20can,provide%20oxygen%20to%20their%20tissue).

You are a nobody
[iq54uit] (score -2, diepte 1) Lol no
[iq5vvmo] (score -4, diepte 0) Stop taking thc. It s destroying your body…

=== THREAD 3w071s ===
SUBREDDIT: r/walmart
DATUM: 2015-12-09  SCORE: 6  REACTIES: 33
TITEL: What kind of shoes do you wear?
POST (source_id=post):
I've been an unloader for about two months now and I've been wearing plain old tennis shoes with relatively cheap insoles I bought months ago. They're starting to wear down and I feel like I should replace them soon.

Any suggestions on comfortable and durable shoes/insoles? Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cxs9e4v] (score 3, diepte 0) Dr Scholls sold at Walmart
[cxsdfhf] (score 3, diepte 0) Alot of people at my store wear sketchers,they seem to last a little better
[cxsckvx] (score 2, diepte 0) Was wearing Saucony's, but was wearing them out too fast (like, a pair every 3 months.) Turns out running shoes aren't actually meant for all-day wear (even though they are super comfy.) Now I have a pair of the Tredsafe work shoes that we sell (Converse style) and they are actually pretty comfy.
[cxsde4a] (score 2, diepte 0) Superfeet insoles!
[cxsfbyk] (score 2, diepte 0) Skechers memory foam shoes. They were a bit pricey, but I like to have room for my feet, and to be comfortable because I do a decent amount of walking at work.
[cxta8rn] (score 2, diepte 1) fellow support manager here. i like that i didnt have to break them in. bc a 10 hour shift needs to be comfortable on day 1
[cxsiiix] (score 2, diepte 0) Always a pair of Nike's mostly running shoes but I had a skater pair that I love that I pair with some Dr. Scholls my feet have never felt better.
[cxsy4x7] (score 2, diepte 1) I'm on ONs I need a new pair of Nikes every 6-8 months. They are the most comfortable.
[cxsmhln] (score 2, diepte 0) Various pairs of Nike's.
[cxs8hd4] (score 1, diepte 0) I wear converse, but I got proper insoles so my back doesn't hurt
[cxsaje0] (score 1, diepte 0) Kmart shoes.
[cxsbmjj] (score 1, diepte 0) Asics nimbus. With custom orthotics. Never achy feet. Never. The one thing in my life I will spend serious $ on is my shoes to prevent sore feet!
[cxsbwte] (score 1, diepte 0) Expensive running shoes, and I even ear those out fairly quickly. I went to a Podiatrist and even he was surprised by how quickly I wear down my shoes.
[cxsdaag] (score 1, diepte 0) New Balance
[cxta4py] (score 1, diepte 1) they are super comfy compared to nikes. for me anyways
[cxsdg30] (score 1, diepte 0) DCs
[cxse3ie] (score 1, diepte 0) non-slip shoes for crews with beefy insole padding cause i also work part-time for taco bell, my feet never hurt even after 15 hour days
[cxsf17o] (score 1, diepte 0) Skechers work shoes and then a couple random cheap pair that we sell at work.
[cxtg2gz] (score 1, diepte 2) Yeah, I can sometimes walk around 13 miles a night. Good shoes are a necessity.
[cxsfoad] (score 1, diepte 0) Timberland hiking boots with insoles.

I used to always tell myself it was stupid to spend a lot of money on shoes, and I would just buy cheap Converse knock-offs for $20 and wear them out in 6 months and buy another pair. I've had these boots for about two and a half years and they're still super comfy. They're only just now getting to the point where the front of the soles are slightly loose and I can probably fix that with some kind of shoe glue.
[cxsgpbn] (score 1, diepte 0) Nike Free
[cxshwan] (score 1, diepte 0) Steel-toe boots. Ever since I broke two toes at work, steel toe boots. I get the Dr. Scholls inserts, too. I'd like to get the ones that are custom made, where you step on that machine and it'll tell you the right ones to get, but they're pretty expensive.
[cxsj2s4] (score 1, diepte 0) as a Cap 2 person who spends most of his day in the backroom, I usually buy a pair of interceptor boots/shoes that have a steel toe and put comfy inserts in them. 

I tried going with a comfy pair of sneakers one day.  I lost count of how many times my toes got hit with things.
[cxsj93z] (score 1, diepte 0) New Balance 608's. Best damn work shoes I've ever owned.
[cxskva3] (score 1, diepte 0) never go cheap

from my experience 

new balance, nike is good
[cxslk9q] (score 1, diepte 0) My old pair of some Nike Air Force Ones (I'm an assembler)
[cxsmuih] (score 1, diepte 0) Brooks . They are pricey but they last and have never hurt my feet even when brand new
[cxsoaz7] (score 1, diepte 0) Shoes for crews steel toe boots. I don't know how many times people could save getting hurt by having steel or composite toe shoes.
[cxthkcb] (score 1, diepte 0) Sketchers
[cxtl2az] (score 1, diepte 0) I've been wearing some Brahma steel toe boots for a few weeks with Dr Scholl's massaging microbit insoles. The boots are ok.
[cxtzk5m] (score 1, diepte 0) Vans and Converse are what I personally like
[cxysrzi] (score 1, diepte 0) I use the 5 dollar Dr Scholls insoles. They have support for the ball of your foot and the arch. They last me about a month. As far as shoes I wear Nike Dual Fusions. They wear out in about 3 months though.  If you want something durable get New Balance.
[cy09nai] (score 1, diepte 0) You aren't required to wear steel toe boots while working in the back room or using a pallet jack? 

I wouldn't wear anything else. Get a good pair, anything cheap will kill your feet and not last long.

=== THREAD 1e1v59v ===
SUBREDDIT: r/walmart
DATUM: 2024-07-12  SCORE: 11  REACTIES: 33
TITEL: My feet hurt super bad, advice?
POST (source_id=post):
So I’ve been working here for over a year now, I’m a Cashier. So I’m standing in mostly one place all day.

My feet absolutely are killing me. I have good shoes that weren’t cheap and are normally pretty comfy for walking and stuff, and I have relatively expensive insoles which I recently got to replace my old ones and my feet still hurt like hell.

I have a mat to stand on too but it doesn’t help much.

Any advice on what I could do?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lcwyr07] (score 10, diepte 0) Redwing Ashby boots and insole of your choice. The sole on them was built for concrete. They work so damn well they are more comfy Than shoes and lite weight. I work 12 hour shifts In them and have no foot pain. 8 years in now and when I started when I was 16-19 I had awful crippling foot pain. I feel you on this one, it’s miserable it’s all you can think about.
[lcx4ysy] (score 6, diepte 0) Zone your aisle more. I also cashier and when I don't have a line I'm walking around, checking out my area, returning go backs and lock boxes, wiping down. Helps a bit for sure
[lcx9vot] (score 6, diepte 0) I wore Hokas, they're kind of expensive, but very comfortable. Move around too, that does he,p
[lcxi8ds] (score 5, diepte 0) My insole choice is getting measured at a Fit 2 Run and purchasing whatever pair their machine recommends for you. Its about $65 per pair but I wear my work shoes 45+ hrs a week and I only need to replace them once every year or so. Obviously, if you're already in pain it's gonna take a while for the pain to go away even if you've made changes. A broken leg's still gonna hurt to stand on even if you've got it in a cast yeah? Take ibuprofen and use Epson salt baths to reduce the soreness and swelling until you find and shoe/insole pairing that works best for you. You can even try those thicker diabetic socks as well to help add some extra cushion.
[lcww3jt] (score 4, diepte 0) As for an accommodation. You can get those kitchen mats from housewares cut one down, and carry a piece with you.   
You may have to get a note for some to allow this to be used.
[lcxyokl] (score 4, diepte 1) I agree with this.

I have flat feet and wearing running shoes, or insoles made my feet hurt.

I worked at Walmart for 17 years, and the majority of the years I wore converse.

People kept telling me my knees and feet would get messed up for wearing them but it's been 2 years since I left Walmart and my knees and feet couldn't be better. Then again I have a cushy desk job with a standing desk.
[lcxlgqb] (score 3, diepte 2) They do 

[redwing](https://www.sportsmansguide.com/product/index/irish-setter-womens-setter-fifty-6-wedge-moc-toe-boots?a=2303388&szc=3hx&clrc=182&utm_source=google&utm_medium=pla&utm_medium=pla&utm_channel=pmax&utm_campaign=20079052779&utm_product=wx2*07374451823hx&gad_source=1&gbraid=0aaaaadzpao3a2z4rsbtjib6lvofylhs2i&gclid=cjwkcajwqmo0bha8eiwaftlgigrezazri4pjikmgtmeb8gjnio0ers0y1vcupa0xwunvepykyofejxocg10qavd_bwe)
[lcx75rm] (score 2, diepte 1 OP) So they make them for women?
[lcxysq9] (score 2, diepte 1) Second this. I had a pair of redwing boots that lasted me over 10 years. The sole on them was great for hard floors.
[lcxibi2] (score 2, diepte 0) Your shoes might not be cheap, but are obviously wrong for your feet
[lcykz3h] (score 2, diepte 3) Youtube has videos explaining flat feet. If you have no arch and your feet sit flat on the floor barefoot then basically that's flat foot. I have flat foot because I have Ehlers Danlos syndrome which is a connective tissue disorder.
[lcxuivm] (score 2, diepte 0) Hiking socks. Trust me.
[lcxvvvh] (score 2, diepte 2) Yeah! I got my current ones at Walmart when I started at the warehouse. My feet still hurt but not nearly as much
[lcxxhhj] (score 2, diepte 1) They're not for everyone. I got a pair recently and they felt fine the first two hours, then I started to get extreme heel and hip pain, the latter being something I've never had before ever. 
For some, Hokas are just too cushioned. For me it felt like walking on high heels. I returned them
[lcxy5hl] (score 2, diepte 3) I'm super glad they worked for you! I hear so many amazing things about them from people. 
I've tried tons of shoes that would work for me (I work OPD and am overweight with one collapsed arch), and the best pair I've found that eliminated any and all pain was New balance 880v14's with custom RoadRunnerSports insoles. Nothing else worked and I'd come home limping
[lcxyz3l] (score 2, diepte 0) Sometimes top of the line shoes are as bad as cheap ones. Maybe try a basketball shoe. Or a good running shoe.
[lcyhz2s] (score 2, diepte 2) Have you tried compression socks?
[mkj9gca] (score 2, diepte 3 OP) I mostly just got a solid pair of shoes and some really good insoles. You can also try some more comfy socks. Or try and break in new shoes. Mine are broke in to the point where they’re starting to fall apart a little bit but they’re far more comfy now.
[mkj9obz] (score 2, diepte 4) Well, sounds like their is hope.
[lcyhctu] (score 2, diepte 0) Insoles and more appropriate shoes
[lcyzi47] (score 2, diepte 0) I use compression socks. Gets kind of weird with sweat but when I don't wear them my legs ache when i get off work. Also comfortable shoes or thick insoles
[lcz4tfe] (score 2, diepte 0) Go to the shoe market store if you have one in your area. They will hook you up with socks and shoes to help your feet. Be warned though its expensive but like everyone else says don't skimp out on shoes and socks.
[lczttjx] (score 2, diepte 0) Make sure  you're  drinking  enough  water and  don't  wear tight socks get one size up for  your  feet.
[lczzywr] (score 2, diepte 0) Get diabetic shoes.   When you do a lot of walking on hard floors, your feet can swell a bit causing regular shoes to be restricting.   This is causing a lot of the foot pain.   Diabetic shoes are made looser so there is room for when the foot swells and the soles seems to absorb the steps better.    Since I started wearing them, my feet don't hurt at all.
[ly2j916] (score 2, diepte 0) I think you're wearing the wrong shoes. If you don't have the budget to change them asap, try using some insoles (akusoli worked great for me); they could be a great choice after you change your shoes, too (or maybe you'll notice that your old ones work just fine with them). Also, try to move around more when you're not doing anything to avoid your feet getting stiff.
[lcxvpje] (score 1, diepte 3 OP) Then I’ll have a look at them :) thanks for the suggestion!
[lcyi1u4] (score 1, diepte 1 OP) Thanks for the suggestion:)
[lcyhyxn] (score 1, diepte 2 OP) How can you tell if you have flat feet? I feel like I might but I’ve never been sure.
[lcxvnpr] (score 1, diepte 1 OP) Hiking socks? Huh, do they sell those at Walmart?
[lcyhovj] (score 1, diepte 3 OP) Thanks for the recommendation, I’ll keep that in mind.
[lcxvsoi] (score 1, diepte 0) HOKA
[lcxxwrz] (score 1, diepte 2) Bummer, love mine! Like clouds!
[lcyhv35] (score 1, diepte 2 OP) I have super bad foot and back pain at work, I don’t know if it’s because of the shoes or if it’s because of the concrete, or maybe a bit of both.
[lcyhmf5] (score 1, diepte 1 OP) Mine are some sort of Nikes, they’re super comfy unless I’m at work so they do fine with running and walking but standing all day not really. When they have me on returns my feet never hurt, but when I’m just doing cashier stuff it’s awful.
[lcyil3w] (score 1, diepte 3 OP) I have not no. I’ve kinda just dealt with the pain on the year that I’ve been working here, and for a while it wasn’t so bad and the pain lessened (presumably because I got used to it?).

But recently I was out of work for two months due to a major health issue I was having that was really scary so I couldn’t work. Now that I’m back the pain is back and kicking my ass hard.
[mke106w] (score 1, diepte 2) OP did you ever find a fix for your sore feet?  Mine are killing me.
[n64hzce] (score 1, diepte 0) I had the same issue standing all day good shoes and regular insoles didn’t cut it either. What finally helped was switching to shock-absorbing insoles from a skate brand called FP (Footprint). They’re made for repeated impact, and they seriously helped with the foot fatigue I was getting on long shifts.
[lcwu6xd] (score -6, diepte 0) Get a job sitting down

=== THREAD 1urpqiq ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-07-09  SCORE: 0  REACTIES: 33
TITEL: What shoes are the best and comfortable?
POST (source_id=post):
I’ve been with Amazon fulfillment warehouse for the last 1 year and it’s time to order new shoes. Can you please suggest me some of the best and comfortable shoes to wear? I need insoles too. Will they come together or I need to buy?  
They are offering me $130 dollars to order and my feet size is 8.5. I need all of your suggestions please. Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[owhhnhk] (score 6, diepte 0) You need to figure out what type of feet you have first. Flat? High arch? Wide? Long toes? Do you have any issues? Are you male or female?

Just because a shoe is comfortable for one person, it might not be comfortable for another.  I see people recommend Timberland Pro all the time. They kill my feet. 

You can easily Google your concerns or wants in a composite toe shoe and probably get a better recommendation.

Good luck!
[owhm4z9] (score 6, diepte 0) Reebok flexweave. I'm on my 3rd or 4th pair
[owhiccw] (score 2, diepte 0) I love my Keen Utility Overton sneaker! If you’re into some shoes that look like Nike’s low/high dunks, they are pretty similar looking! I’ve had a few trainees ask me if my shoes were safety approved and they were shocked by my response. I have not gone back to any other safety shoes I own

https://preview.redd.it/zm93k1t4f7ch1.jpeg?width=1290&format=pjpg&auto=webp&s=361e53be1136001c57bd2b961b0f9213193b5a53
[owhk49c] (score 2, diepte 2) My FC gave us credits to add an insole if we wanted to but I forgot which one was covered specifically. However, I did not like the insole so I just bought a different pair off Amazon for $10-$15 with my own money that worked better for me! Just remember to take out the original insole of the shoe if you plan on getting different insoles! I’ve heard people not realizing to take out the insole before putting a different one in!
[owhkeri] (score 2, diepte 2) Oh nooo, I’m wondering if they sold out or don’t sell them on Zappos anymore… darn 😭

https://www.zappos.com/p/mens-keen-utility-overton-star-white-black/product/9958181/color/134311?utm_source=google&utm_medium=pla_g&utm_campaign=23689879353&utm_term=_o_58654575&utm_content=_g_196282153122_w_pla-2478366112929_l_Cj0KCQjwjb3SBhDgARIsAMKiWzj9IzHXDPsdsEwYb9rqNWKhuhMrdF17z3I1h8s4ABRdMTVVbWGe4skaAoJ-EALw_wcB&gbraid=0AAAAADnIwa-ho4Vyt8RuxtWZXfoZlDxKC&gclid=Cj0KCQjwjb3SBhDgARIsAMKiWzj9IzHXDPsdsEwYb9rqNWKhuhMrdF17z3I1h8s4ABRdMTVVbWGe4skaAoJ-EALw_wcB
[owhl10t] (score 2, diepte 0) I’ve been using the Reeboks (I think it was one of the most popular options so it should come up).   
I needed to wait until they gave me an additional free credit to get the insoles for free.

It just so happened I was hired a little before the annual rollout of another credit so it worked out
[owhy3k9] (score 2, diepte 2) I have #4 and wear them with the free insoles you get from Zappos. Along with compression socks.
[owhyz4h] (score 2, diepte 3 OP) Thank you so much. So you’re saying, if I order, I’ll get free insole and socks too? Do  
I need to inform or they just will come the the shoes? Thanks again!
[owi0efc] (score 2, diepte 4) On the banner on the Amazon Zappos site it says claim your free insoles. I had to do two separate checkouts for it to work. 

One for the shoes and one for the insoles. 

The socks I bought from Amazon. Any compression socks will do. I have flat feet but this combo works for me.
[owi2bki] (score 2, diepte 5 OP) Thank you so much!
[owinu0r] (score 2, diepte 0) I like the reebok flexweave. I have flat feet so I went on Amazon and bought some power step insoles for flat feet. And yes we do get a free pair of insoles every year but they're made by Nautalis.
[owjlgp3] (score 2, diepte 1 OP) https://preview.redd.it/5ds9a7p209ch1.jpeg?width=1320&format=pjpg&auto=webp&s=261bdd07a5f39c6662ab3837b2863a62ccf2c56f

  
Which pair did you buy? Thanks!
[owjzpz0] (score 2, diepte 2) Either 1 or 3
[owjnbl1] (score 2, diepte 2) Ordered number 1.
[owlivct] (score 2, diepte 0) I went through 6 pairs before I found a pair I liked. Reebok, keen, timberland pro, red wing shoes... 
They ended up being the $49 Brahma shoes from Walmart.  
I mostly unload trucks and am between 54k-67k steps per 10hr shift.
[owhgevu] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[owhk11s] (score 1, diepte 1 OP) I searched the brand and found but couldn’t find the same shoes. They have different names.
[owhrgcr] (score 1, diepte 3 OP) They are gone 🥲
[owhrep6] (score 1, diepte 1 OP) https://preview.redd.it/j0pgipzqm7ch1.jpeg?width=1320&format=pjpg&auto=webp&s=825fa7158dde0b712a52b277687b09b0a4f34d0a

  
Which one please?
[owhqhe2] (score 1, diepte 1 OP) Will insole free? Thanks!
[owhr3g6] (score 1, diepte 1 OP) https://preview.redd.it/yjc62trdm7ch1.jpeg?width=1320&format=pjpg&auto=webp&s=2da872efcacddfeaad2a74352e86487d98c47510

  
Which one please?
[owhnj3k] (score 1, diepte 0) OrthoFeet, no question. The best.
[owhqdtv] (score 1, diepte 1 OP) What’s the name of the shoes please? I didn’t find any with with Orthofeet.
[owhrb0q] (score 1, diepte 2) OrthoFeet is the name of the company. They have a wide toe box, and come with orthotic support if you have a high arch. I forget the names of the styles, but I got them from Zappos.
[owhs47s] (score 1, diepte 3 OP) I didn’t find them 😢  
Thank you !
[owk8ras] (score 1, diepte 4) Try calling Zappos on the phone, talk to a real human person. It worked for me.
[owjaz9m] (score 1, diepte 0) Order shoes and proteus 
Insoles they pay for.  Shoes wide and half size up.  Choose the ones that say lighter weight.  I too always order the Reebok flex weave.   I feel they improved them even more from last year...lighter, looser.  I learned from this sub to buy iramy ankle compression socks..perfect thickness for your feet to move around in the shoes and protect them.
[owjdqnr] (score 1, diepte 1 OP) https://preview.redd.it/4paoh8wbu8ch1.jpeg?width=1320&format=pjpg&auto=webp&s=6811b42f608a858082ca72bf94bc3d4bd3280e2a

  
Which one did you buy? Thanks!
[owl9hfb] (score 1, diepte 0) Hopefully you're a man, not a boy.
[owm1auc] (score 1, diepte 1 OP) I don’t find them in the Zappos
[owme9zb] (score 1, diepte 2) I got them from my local Walmart
[owhjak1] (score 0, diepte 1 OP) Will I get free insoles too? Thanks!
[owhrccj] (score 0, diepte 1 OP) https://preview.redd.it/po3glguom7ch1.jpeg?width=1320&format=pjpg&auto=webp&s=d1befea19536524e1763c522e158c7c89b7f632d

  
Which one please?
[owhi9gh] (score -6, diepte 1 OP) I’m a boy. Thank you!

=== THREAD tq8zze ===
SUBREDDIT: r/AmazonFC
DATUM: 2022-03-28  SCORE: 7  REACTIES: 33
TITEL: safety shoes recommendations?
POST (source_id=post):
The ones i got from Zappos (Reebok) are definitely not me helping out, they are even tearing up inside and i have insoles which i probably gonna buy new pair before i get new shoes. Only been two months and shoes are not comfortable anymore. Any recommendations from Zappos or other safety shoes ?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i2fne6a] (score 5, diepte 0) I've already returned 4 pairs trying to find one I like. My main issue is the toe box feels so tight with the composite toe. I've found the New Balance 589v1 in wide has more room than the others, although they don't feel all that comfortable. And you can also go extra wide if that's not enough room.
[i2fsun4] (score 5, diepte 0) Timberland pros are comfortable. I had the Reebok sneakers last year and they made my feet hurt after wearing then for 2 hours.
[i2g3alp] (score 3, diepte 0) If you don’t mind spending your own money, I’d recommend going to a shoe store and try on the safety shoes that they offer. They’re usually better than the ones on Zappos and you get to try them on beforehand. If your current shoes are just uncomfortable because of the soles, try inserts. Those usually help make standing and walking feel more comfortable
[i2g5loj] (score 3, diepte 0) I got the Sketchers Sneakers.
[i2fn9v6] (score 2, diepte 0) I got Reebok half boots (black all around) I like them but they 100% need aftermarket insoles.
[i2fohsl] (score 2, diepte 0) Have you tried the Reebok fusion flexweave?
[i2fvdto] (score 2, diepte 0) Merrell. They cost a little extra but the durability is insane
[i2gd766] (score 2, diepte 0) I love my Redwings. I’ve worn them for years (last job and this one) and have found them comfortable right out of the box. I’m currently wearing the Worx style zip/lace boot.
[i2gfiun] (score 2, diepte 0) Reebok safety shoes are quite uncomfortable. Sketchers feel way better, specially for long hours shifts.
[i2hqdld] (score 2, diepte 0) **Timberland Pros** get a lot of praise (never specify which ones though when there a bunch of various Timberland Pros) though I found them (Drivetrains specifically based on others at my FC wearing them) to be a very poor fit.

**Reebok Fusion Flexweave** needs a change of insoles and it was a hassle to remove the ones they come with, but once done they have done okay for me. Before changing insoles though I was getting significant pain in my knees and hips, only while using those shoes through the day.

**KEEN** has been getting a lot of mentions lately and is popular at my FC. Still waiting on my refund to go through (3 months processing a return and checking on it at least once a week so I doubt it’s going to happen).

I have had 2 long time friends (one recently left Amazon, the other is working at Target warehouse) recommend **Nike Air Max 90 Surplus**, without changing from your normal fit. Obviously a very small sample size to go off. I’ve ordered some to give it a go. They won’t be found on Zappos however.

Other than that, you will likely see the occasional **Skechers, Red Wings, Irish Setter**, recommendations pop up.

For some people going up to a wide or a half size bigger helps for any of these, but not always. It’s something you just have to try on, wear around for a day, and return until it works out.
[i2huptk] (score 2, diepte 0) I got the Danner Run Time shoes. I wore safety shoes/boots for since 2015 in various jobs/gigs, I can tell you right now these are the most comfortable safety toed shoes I’ve ever worn. Zappos had them for $130 i believe but you can order them from Danner for $85 (they’re currently on sale). No need for insoles or anything, they’re perfect right out of the box
[i2fmaog] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. We have a [Discord](https://discord.gg/amazonfc) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[i2g3hab] (score 1, diepte 1) I am also on my 4th pair. I have tried Keen, Rocky, 2 other pairs from Amazon. Having issues in toes. Either they are tight, go up 1/2 size way big. I am thinking about just using toe covers. This stuff is ridiculous with all the returns.
[i2ggt4e] (score 1, diepte 1) Buy a size larger than you normally wear, and also get a pair with a wide toe cap
[i2hypnn] (score 1, diepte 1 OP) Yes those are the ones im using at the moment the cage composite toe
[i2gc5lh] (score 1, diepte 0) I have reeboks idk the name but there were one of the most expensive ones on Zappos
[i2gc78v] (score 1, diepte 1) Meant to say they’re great btw. Comes with nice insoles already too
[i2gcxn7] (score 1, diepte 0) Wolverine I-90 EPX Romeo CarbonMax. Paid a bit extra for them because the credit didn’t cover all of it, but I love them.
[i2hyxei] (score 1, diepte 1 OP) Yes i have the fusion flexweave cage composite toe and they were okay jan and Feb now my feet are hurting
[i2hzh22] (score 1, diepte 2) I don't remember which Reebok I got but they were uncomfortable from the very beginning and it only got worse the more I used them. Lucky me, that was last year and it wasn't mandatory by then. This year I went and got a black pair of Sketchers and they are better. I haven't been heard anything good from Reebok safety shoes, although they do look dope.
[i2i7c4b] (score 1, diepte 3 OP) Yeah my FC we have heavy machinery so its mandatory. Buying new insoles see if it helps out if not ill end up getting other shoes
[i2gl4y8] (score 1, diepte 0) I like the Carhartt black leather hikers. Comfortable, durable, pretty light, waterproof. Rocked em for two yrs. Just bought another pair. Exceeds the credit a bit, but I only had to pay $17.

Only downside is they don't breathe well at all and my feet tend to sweat if it's a 10hr shift.
[i2glc0b] (score 1, diepte 0) I finally found the ones that fit me ( third pair, Reebok). I had to go two sizes up and wide with inserts. It was a struggled to find the right pair.
[i2gp60t] (score 1, diepte 0) I had an AM recommend the brand KEEN. I got some ordered and they are pretty comfy besides the insole. I just switched the insole out with something more comfortable for my foot shape and I have not had any problems with mine so far. Have been wearing them since January. They also said to get them in wide so that way the composite toe cap doesn’t squish your toes together, so if you want something else that’s what I recommend as well
[i2h3xm8] (score 1, diepte 0) Heard some good from sketchers and timberland pro endurance
[i2hehpa] (score 1, diepte 0) Skechers and or Timberland Pro. Make sure you get at least a half size bigger. I wear size 9 and I ordered 9.5. I also recommend getting Dr. Scholls insoles heavy duty.
[i2hgqaq] (score 1, diepte 0) Irish Setter Wingshooters
[i2hixht] (score 1, diepte 0) Reebox Work Fusion flexweave.  they are the best ones i have ever had. for boots they are pretty light and don't feel like safety shoes at all.
[i2inuej] (score 1, diepte 0) If you haven’t already go to your local Walmart they have some safety shoes that won’t hurt your feet as much and are more comfortable
[i2io7yc] (score 1, diepte 0) Nike AirMax Surplus
[i2ixyxo] (score 1, diepte 0) I got the Keen’s, plenty of room in toe box, great soles, very comfortable
[i2kxeu7] (score 1, diepte 0) Any of the Timberlands with the anti fatigue soles!!  I've got some keens that aren't awesome but very durable. They just aren't super comfortable.
[i2fycgq] (score 0, diepte 0) Always get boots for safety toes. 99% of boots are built with that in mind. Sneakers? Not so much.

