# Label-batch batch_0340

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
Schrijf het resultaat naar `batch_0340.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: tmep5t, pu68rw).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD tmep5t ===
SUBREDDIT: r/nursing
DATUM: 2022-03-24  SCORE: 11  REACTIES: 36
TITEL: New grad nurse whose feet always hurts after 12 hour shifts and how to prevent this!!!
POST (source_id=post):
Hey I’m a new grad! Every time I get off my 12 hr shifts, my feet kills me and goes into the next day! The shoes I wear are from last year since I was in a student nurse budget and I don’t wear compression socks. Also my left foot has a bunion. Any advice on what shoes/socks prevent foot pain after work ?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i1xto83] (score 14, diepte 0) Change out your shoes every 6-8 months, use compression socks, try inserts, and depending on how big your bunion is, consider wide-width shoe.  I have a bunion on my R foot and when I switched to a wide-width shoe it stopped bothering me.
[i1xu7a8] (score 9, diepte 0) Go to a podiatrist and get prescription orthotics. They insert into your shoes. Most all insurances will cover the entire cost.

I was told to get these for years. Then, when I finally got a pair, my feet stopped hurting.
[i1xqw6e] (score 6, diepte 0) In addition to wearing inserts I would definitely recommend compression socks. If you plan on doing this career for a long time then you will definitely thank yourself for it down the road. I also have this other pair of crazy looking [socks](https://www.my-happyfeet.com/products/multi-color-foot-alignment-socks?variant=4753188996&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&keyword=&matchtype=&adposition=&device=m&network=u&gclid=CjwKCAjwrfCRBhAXEiwAnkmKmd4Cv0OlL8U5ez_F7GJZKUYSCiDlsZsD4yoSxySIK1eYzhrVjItsXRoCDUoQAvD_BwE) that spread apart all my toes that I wear to bed lol. To me it feels really good, like it’s stretching out all my foot muscles. I sleep in the socks with my feet elevated on pillows and usually my feet feel ok by the next day.
[i1xwhf0] (score 6, diepte 0) My dude, try Altra. The have a zero drop heel and a wide toe box and are super comfy. Add in compression socks and you’ll be set. And, yeah, like the others said, you gotta swap out the shoes more frequently than yearly.
[i1xyvyo] (score 6, diepte 0) Go to a running shoe store and get fitted for shoes that fit correctly.
[i1y4g5p] (score 5, diepte 1) Try out the brand Altra.  Their shoe design is focused to allow for the spreading of toes when walking/running.  I have found that this brand is far and above every other brand for running, and for foot comfort while working as a nurse.
[i1xqr66] (score 4, diepte 0) Sockwell compression socks have made a huge difference for me. You can get them on Amazon or their website. I took advantage of their last sale and bought a few discounted pairs.
[i1y9kl4] (score 4, diepte 1) These are my absolute favorite!! I came here to say this. They are wool, but it’s thin and breathable and your feet don’t stink at the end of the day, I love them so much.
[i1yexrh] (score 4, diepte 2) I have BCBS PPO, and mine were covered.
[i1xy0gs] (score 4, diepte 0) Compressions socks and hoka have been a game changer for me. Hokas are costly but the have lasted way longer then other brands I have tried.
[i20ffw5] (score 3, diepte 1) LOVE Sockwells! Breathable and fairly affordable.
[i1yd4wr] (score 3, diepte 1) I’m an insurance nurse and I don’t see these covered by many plans. The plans I work with don’t at all except for Medicaid and 1 other state-operated plan. It’s worth checking if your plan does though since they can be so beneficial.
[i1y0igp] (score 3, diepte 0) Different folks have different things that work. For me, I need new shoes every 4-6mo MAX. I wear compression socks and found running shoes that just work for me. I tried dankso, could never make them work. Did 6mo in school and they just killed me every day.
[i1yb6aq] (score 3, diepte 0) Try compression socks, hot soaks after work to help relax your muscles, stretching, also, as others have suggested, get a new pair of comfy sneakers. I wear Nike Flyknit (?) I believe they’re called.
[i1ycsmf] (score 3, diepte 0) I never go a shift without compression socks. I also have 2 pairs of work shoes that I alternate each shift, replacing each pair every 6 months, so I buy a new pair about every 3 months. My feet still ache after particularly busy shifts, but much less frequently.
[i1xsup7] (score 2, diepte 0) I've never had any pain since I started wearing new balances but they do wear through pretty quick
[i20f6gn] (score 2, diepte 2) YES any shoe with a wide toe box (and a zero drop heel for me as well) is so good for the feet. I wear Lems to work (stand all day cause cath lab) and I have 0 foot pain since I made the switch.
[i20gfv1] (score 2, diepte 3) Yes 0 drop heel is everything.
[i20xnt5] (score 2, diepte 1) I love my Altras. I’m an ED tech and often put in 10 miles a shift. I’ve had no foot pain after getting Altras. They may not feel as cushiony and cozy at first as say Hokas or Nikes but I find them to be comfier on my feet after a long day. 

Keep in mind that changing to zero drop shoes can stretch your Achilles more than it’s used to. If you get some tenderness there wear another pair for a shift and ease back in. It might take a couple wears to transition.
[i1ya0a8] (score 2, diepte 0) I’ve had good luck with alternating two pairs of work shoes, I alternate each shift or so. One pair is basically a nice running shoe (stability shoe with more support) and the other pair a trail runner with more support. Brooks adrenaline and La Sportiva Bushido II, respectively. I like to shop at REI for comfy work shoes because if they turn out not to be a good fit for me they have a generous return policy no questions asked for a whole year.


Like another poster mentioned sockwell compression socks are absolute gold!
[i1ycsba] (score 2, diepte 0) Don’t skimp on your feet. Shoes compress after several hours. I work 12-15 hour shifts. The only thing that works for me is having several pairs of Nike sneakers with good arch support and well cushioned heels (love their website clearance). I rotate to a different pair each day. Your feet are worth taking care of, and will prevent future knee, hip, and back problems too.
[i1ynbzl] (score 2, diepte 0) Compression socks and inserts. When I started working 12s I tried wearing my normal sneakers and barely survived one shift...feet throbbing, low back felt like it was about to break, shooting pains everywhere. 

Here are the inserts that worked for me: [firm support](https://smile.amazon.com/dp/B07VWMY15J/ref=cm_sw_r_awdo_YYSFFJ9MT865SS7TKRNJ) and [cushy support](https://smile.amazon.com/dp/B00GSUG834/ref=cm_sw_r_awdo_ZPE5RQVYFN6WWRNXETWH)

The cushy ones feel more comfortable on my feet, but both prevent the foot and back pain for me.
[i1zavz0] (score 2, diepte 0) Get new shoes. Someone people really care about splash/waterproof, but I value comfort above all else. I wear sketchers GoRun Ride 7. Never had foot pain with them. And I'm flat-footed af. I swear by sketchers for comfort. If you're looking for more sealed shoes for fluid resistance, consider New Balance. This is just my personal opinion.
[i1ztkq9] (score 2, diepte 0) I wear Kuru. They’re made for plantar fasciitis and they’re the most comfy I’ve found yet. They also come in wide for my hobbit feet friends like me.
[i1xqcwr] (score 1, diepte 1 OP) Not I don’t
[i1yp9m2] (score 1, diepte 1) I think I'm going to order a pair of these!
[i1yhk2f] (score 1, diepte 0) Hokas Clifton 8!
[i1ylaik] (score 1, diepte 0) Sounds like you know some basics of foot care to solve your problem. Try the things you listed in your post. If those don’t work, circle back.
[i1ys3kd] (score 1, diepte 0) Get some compression socks. They helped with foot and leg pain.
[i1zs4r3] (score 1, diepte 0) Not a nurse, but I am on my feet a lot. I went to a running shoe store and got fitted. Best thing that I ever did for myself. I currently wear black leather shoes that don't really look like running shoes.
[i1zuj0q] (score 1, diepte 0) I went to a running shoe store that scans your feet and recommended specific shoes for your feet. I'm now wearing Hokas half a size larger than what I had been wearing. I also wear compression socks. Both those things have greatly help with foot, leg and back pain.
[i205y1b] (score 1, diepte 0) I have tailor's bunions and wear Brooks wide. They definitely help. I went to a running store to get fitted. They had a great return policy (I changed some Hokas for the Brooks). Brooks also don't squeak which makes me happy since I am a night shift nurse.
[i20a3di] (score 1, diepte 0) 100% compression socks. You ca get them cheap on Amazon and in fun patterns (I have sharks, llamas and unicorns) 

They make a HUGE difference.
[i210zlr] (score 1, diepte 0) Homyped shoes!!! The only shoes I wear now. Has a wider step and proper arch support. My feet stopped hurting on 12-hour shifts after I bought them. 👌🏽
[i21wm7t] (score 1, diepte 0) anything wide should help such as New Balance

https://podiatryadvice.com/best-shoes-for-nurses-with-bunions/
[i27m83k] (score 1, diepte 0) I’ve always worn Birkenstocks. Any days I go it with other shoes on I feel the difference. As an added bonus they’re fully leather so it’s protective and easy to wipe

=== THREAD pu68rw ===
SUBREDDIT: r/Residency
DATUM: 2021-09-23  SCORE: 29  REACTIES: 36
TITEL: Comfiest Mens shoe recommendation?
POST (source_id=post):
For both surgical and non surgical settings.

Edit: I do have chronic bilateral plantar fasciitis.

Edit 2: have tried Clark’s but find sometimes they’re too hard and after hours of standing my feet are numb and dead. I have to massage them back to life in the evening once I’m back home :/

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[he16pbi] (score 30, diepte 0) Ultraboosts
[he0vez7] (score 13, diepte 0) Plantar fasciitis here. Only can wear Danskos
[he1qwqr] (score 10, diepte 0) Hoka one one changed my life.
[he0z1ds] (score 9, diepte 0) Surgical setting: Calzuros, Danskos, Crocs, Ultraboosts if you remember to wear shoe covers, On Clouds, Merrell Mocs, Hoka's.

Nonsurgical: Clarks, Cole Haan (the ones with the Nike soles), Allen Edmonds, Amberjack.
[he1w663] (score 9, diepte 0) Birkenstock clogs Boston 👍
[he156c6] (score 6, diepte 0) I wear sketchers. Love that memory foam insole
[he10tma] (score 5, diepte 0) I like air max 95s and air jordan 12s. Clouds for the feet and after you’re pissed that the mid level shat on your notes you can take out ur stress by playin ball
[he18aho] (score 4, diepte 1) Wouldn't want to get blood on those Boosts
[he163ak] (score 4, diepte 0) Danskos are great for standing for long periods of time but clunky when you’re walking. They also need some time to break in, at least for me. I would recommend trying them on in person since the sizes are European I think.
[he0qj2g] (score 3, diepte 0) Depends on what you want. Crocs are super comfy but sweaty. SAS are like walking on clouds but they’re super expensive and if you have plantar fasciitis or flat arches then you want something with a harder sole to give you support - a la cowboy boots worn by most surgeons I know. But boots have a long break in time. Danskos, and the like, are super good for support if you value that over not breaking an ankle.
[he1qyy6] (score 3, diepte 2) I’ve had two pair of these that I’ve been wearing since 2012

https://www.dansko.com/wayne-black-full-grain
[he0vfbv] (score 3, diepte 0) Always got made fun of for my dressy Clark’s but they kept me zooming. I was the speedy intern in my class.
[he11lat] (score 3, diepte 0) Check out ecco’s
[he18b6t] (score 3, diepte 0) Nike Zoom Pegasus
[he0uygv] (score 2, diepte 0) Danksos
[he0zhmj] (score 2, diepte 1 OP) Any specific model/type of danskos?
[he13itn] (score 2, diepte 0) Merrell Jungle Moc Nubuck(leather uppers)...I like em for running around and OR time. Might throw a new pair of insoles to boost the performance
[he4g65x] (score 2, diepte 1) Same. Never have any foot pain when I wear them even during long calls. Rockport and Ecco also make good shoes that are comfortable and waterproof.
[he4h8lv] (score 2, diepte 2) Sketchers has a professional/work line that I wear in the or and just wipe everything off of too.
[he1d086] (score 2, diepte 0) Most comfortable shoes I have EVER owned were sketches no slip memory foam shoes. I could wait tables in those for 12+ hours. And my feet wouldn’t bother me till hour 10 or so.
[he1e1go] (score 2, diepte 0) Get custom insoles and then stick them in a Hoka. Clogs are nice for the support but having something specifically modeled to your foot can’t be beat.
[hebsioa] (score 2, diepte 2) Black Bondi slip resistant. Great for the OR where bodily fluids tend to fly everywhere. Saved my neck a few times from slipping in the trauma room. Also super easy to wipe off.
[he2ygxs] (score 2, diepte 1) Birkenstock forever
[he2e8m8] (score 2, diepte 0) Adidas Ultraboost. You can even throw them into the washing machine.
[he2yund] (score 2, diepte 0) Cowboy boots for the win. Best OR shoe out there!
[he44k3f] (score 2, diepte 0) Birkenstock Boston’s. They’re legit supportive and are easily wiped clean.
[he1fvv6] (score 1, diepte 1) Which ones do you have?
[heat9lx] (score 1, diepte 1) What model do you like? I have the newest Cliftons.
[he1sueb] (score 1, diepte 0) Try GDEFY
[he1u45l] (score 1, diepte 0) I have bad plantar fasciitis too - I've switched completely to birkenstock shoes (yes, they make shoes and boots as well) and I find it made a big big difference!
[he1vo61] (score 1, diepte 0) I love my Danskos
[he44muy] (score 1, diepte 1) Good for OR and clinic. 10/10.
[he1wa3l] (score 1, diepte 0) Nike free runners with shin high socks
[he23tw0] (score 1, diepte 0) Oofos clog....ugly as hell, insanely comfortable
[he4acgk] (score 1, diepte 0) Keens. Most comfortable shoes I've ever owned, and waterproof.
[hefxrl2] (score 1, diepte 0) Ariats for both

