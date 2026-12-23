# Label-batch batch_0349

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
Schrijf het resultaat naar `batch_0349.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1nt7pit, 6in6zl, 7h3qww, 1wx8c88, 14dzxli).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1nt7pit ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-09-29  SCORE: 0  REACTIES: 35
TITEL: Shoe soles for flat footed folks who walk on their toes?
POST (source_id=post):
Hello!

This is my third rodeo buying sole supports for work shoes. I got told by everybody to go big or go home with the prices, but it's done nothing but kill my bank account. 

When I walk, I frequently blow holes in the metatarsal area. I'm sick of getting recommended insoles with 0 metatarsal/phalanges support. After a single 8 hour shift, they feel like they've been stretched on a medieval torture device.

What are some good soles that do not feature weird arching and can support the metatarsals? Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ngrqco7] (score 23, diepte 0) I think your best bet is orthopedic inserts from an orthopedic specialist.
[ngrxe94] (score 18, diepte 0) I'm going to say something that you're not going to like... It's not the shoes or insoles, it's YOU. *This is coming from someone who always used to walk on their tiptoes, and sometimes I still do on the rare occasion.* It's not good for you though. It messes with your knees, hips, and feet... (I'm talking about long-term side effects like improper alignment, and joint pain.) 

You need to train yourself to not do that. Correct yourself the moment you notice and it'll get easier with time. You don't need to see a specialist or physical therapist as long as you're not in pain once you've corrected this issue. You just need self control. *Again, I'm not trying to be rude, but I think you need to hear this.* My feet are much happier when I'm walking normally v.s. tiptoes. No more sharp and painful foot cramps!

Your bank account and your body will thank you. :)
[ngrrfwf] (score 15, diepte 0) Go to the podiatrist! They also recommend specific shoes.
[ngskxxq] (score 10, diepte 2) Yeah, and can you kindly stop spreading misinformation please? Thanks
[ngrypbe] (score 9, diepte 1) Definitely this. People have the ability to stop walking on their toes.
[ngs9cy0] (score 8, diepte 0) PLEASE seek medical advice to resolve the toe walking as part of your journey.

There is a point of no return and the damage can be permanent.

Even neuro divergent cases can eliminate toe walking with physical therapy. Left untreated, it's not pretty.
[ngs79ib] (score 7, diepte 0) Have you been tested for neurodivergence?  The “walking on toes” is common in some cases.
[ngsbuvg] (score 5, diepte 1 OP) you know, my mom totally ruined her feet with ballet to the point where she cant even walk without pain, maybe there really is something up. i dont really like being told theres something up because ive found out by and by its a rollercoaster of issues, but i also dont want to be in constant pain. thank you tons for the advice my friend
[ngsbxqx] (score 4, diepte 1 OP) my family has autism going back about 4 generations, i have it and so do all 3 of my siblings, didnt realize its a neurodiverse thing
[ngt49we] (score 3, diepte 2) I too escaped misleading narratives from my Mom.

Doctor > Parent
[ngs0oj0] (score 2, diepte 0) I was recommended to see a podiatrist, which I suppose I will still do at some point, but in the meantime my physical therapist recommended Orange insoles to me and they are absolutely wonderful. I have “high collapsing arches”—flat footed when standing but still some arch when I’m not. These insoles have quite a high arch and firm feel yet are the most comfortable things ever. I highly recommend trying them as a supplement to, or first purchase before, seeing a podiatrist.
[ngs27dc] (score 2, diepte 0) This a job for custom orthotics. Go get your gait properly tested, get your feet scanned, and buy proper orthotics. 

They're expensive, but they will prevent damage and health problems that would end up costing you significantly more.
[ngu0jsy] (score 2, diepte 2) If she did ballet for longer than a year then I would definitely believe that ballet played a role in messing her feet up.
[ngsgeqe] (score 2, diepte 0) If your metatarsals are slipping and you're having significant gait issues you should really discuss this with some professionals.

  
That said, you can also adress the issues yourself with some prehab/rehab exercises but you run the risk of misunderstanding something and making the issue worse.

  
I had to teach myself how to walk properly again in my 20s because my ankle and foot had gotten bad enough I could barely limp 50 meters without having to stop and rest.  Identified what the problem was, started doing specific exercises to address the imbalance, and now I can wear any shoe and walk all day.  I had to change what angle my toes were at since my hips and back were tight and that caused my toes to angle outwards significantly and I was rolling diagonally over the ball of my foot which put immense pressure on the joint of my big toe.  I was basically only using like 10% of my foot to walk and not even doing that properly.

  
Barring specific medical issues or injuries, you want your toes pointing straight forwards.  If that feels tight or uncomfortable you probably have a muscular imbalance.  It can take a few months to properly address that without injuring yourself.

  
Remember that your lower back and hips are very much connected to your legs.  Something wrong with your lumbar back can easily result in an issue in your foot since your foot is where all your weight ends up.

  
Plus something a lot of people lose sight of is that not all shoes are sized to fit all feet.  Generally each shoe is made to fit a specific sample foot.  If your foot is a different shape, like your toes are wider or your arch is higher, then sizing up to fit will mean that by the time you can get your foot in the shoe the shoe is the wrong size.  This is why some guys end up thinking they need size 12 shoes but when you look at their foot they only need size 9 or 10.



Go to a proper dedicated shoe store with a brannock device and get your foot measured and talk to them about which shoes are designed to fit the shape of foot you have.  In some cases this might only be 1 or 2 options in the entire store, if your foot shape is uncommon.
[ngsif2g] (score 2, diepte 0) My friend.  My feet are so flat I make suction sounds.  You are going to totally mess up your glide and bone wear and not to mention muscles and tendons long term.  I’m close to 50 and let me tell you that is your future.

I bit the bullet and got custom insoles made and at first I felt extreme pain on my feet wearing them.  But then you get used to them. Now if I walk without them I sense how unsupported I am.  

Please get proper support for your feet’s. Your entire bodies weight are on two sticks.  Even if custom is out of your price range go find an athletic or running store.  They can get you off the shelf.

Start wearing on the weekend as long as you can.  Take them off when it hurts.  Then on again longer.  After a bit of time you will also see just how unsupported you are and don’t know it.
[ngt0hau] (score 2, diepte 0) You should see a podiatrist. They will make molds of your feet and get your prescription insoles.
[ngu4aax] (score 2, diepte 0) You need to see a podiatrist and/or a foot store that does custom insoles and NOT the internet.
[ngrovpe] (score 1, diepte 0) Hello /u/Leafyyay! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[ngrr0f9] (score 1, diepte 0) You can get custom molded foot beds from a podiatrist. My dad did and said it was on of the biggest wastes of money he'd ever done. He didn't have your particular issues, but your issue is so particular I doubt there's another approach for you.
[ngxwp81] (score 1, diepte 1) And request physical therapy to loosen those tight calf muscles and build strength in the arches
[ngsc704] (score 1, diepte 1 OP) used to, but not much anymore, just on the metatarsals. now my socks? thats a different story lmao! the tops of my socks are always cut and i thought it was just my nails or something
[ngshee2] (score 1, diepte 2) It seems that these days, there are those that call having autism as being neurodivergent.
[ngtsy4g] (score 1, diepte 3) Neurodivergent is a spectrum term covering a variety of different conditions. Usually used to refer to autism and/or ADHD, but can also really in its technical sense be used to refer to anyone with any kind of neurological or mental health condition. Anxiety is, definitionally, a condition which would qualify someone as neurodiverse. But people use it more colloquially for the autism and ADHD subset of conditions.
[ngu0dy2] (score 1, diepte 2) It’s not part of the diagnostic criteria but it is something that is common with autistic folks.
[ngsc485] (score 1, diepte 1 OP) my mom permanently had her feet messed up by like 26 but she always told me it was ballet that screwed em, wonder if she just did what i did too
[ngsafrv] (score 1, diepte 0) I’m flat-footed too and blew through cheap insoles every month. What finally worked was carbon fiber insoles paired with a metatarsal pad. The rigid plate stops my forefoot from flexing so much, and the pad keeps the bones from slipping around (feels odd but works).
[nguor7o] (score 1, diepte 0) Are you physically capable of walking flat without pain? If yes then you should look into shoe squeakers and anti toe-walking socks. You'll see these marketed to people with autism who toe walk more frequently than NT people. Toe walking will stress your joints and spine and short your tendons.

If flat footed walking hurts then find an orthopedist or foot/ankle doctor and get a consult for PT. See if you can fix this with PT and stretching. 

Chronic toe walking can lead to a permanently shortened Achilles tendon which requires surgical intervention if it gets severe enough.

Orthotic inserts made by a podiatrist can help. But you need to stop the behavior to the best of your ability first.
[ngur3m3] (score 1, diepte 0) There are several subs that deal with foot issues, highly suggest you ask there.
[nh03h8r] (score 1, diepte 0) you wont find a solution via shoe inserts because its the way you walk based on your description. i was born with intoeing and it has caused foot pain my entire life. learning to be aware of my steps, my feet, etc has helped me more than shoe inserts, shoes, drs and therapies.
[ngruls9] (score 0, diepte 0) Do you mean that you wear holes in the tops of your shoes with your toes? If you do, I’ve always been flat footed and have the same problem, and it turned out what I needed was an appropriate amount of arch support. Apparently the toe thing may have been compensation to avoid overpronation. Go to a podiatrist.
[ngsg7dc] (score 0, diepte 0) Redwing makes a custom 3d scan of your foot insoles.  Really helpful.
[ngsxc96] (score 0, diepte 0) I used Birkenstock Blue Footbed when I blew holes in the same spot, pain and slippage vanished within 2 shifts.
[ngrqj7t] (score -1, diepte 0) I don’t know about just insoles, but I would recommend looking at Tennis and/or Pickleball shoes. 

They tend to feature a pretty low profile arch and a flat outsole for increased contact with the court. They are also designed for lots of lateral movements, so they lock your foot down really well and support it side to side. And they have very beefy in and out soles so you shouldn’t wear through them nearly as quickly.

If you have wide feet look at new balance and Nikes tend to run narrow, with asics and adidas fitting right in the middle. 

Happy hunting!
[ngunynt] (score -2, diepte 2) Except for people with autism so no not everybody can control it
[ngs8j73] (score -13, diepte 1) I was going to say "Ask your mom how much she loves tylenol" if you know what I mean. Same general gist.

=== THREAD 6in6zl ===
SUBREDDIT: r/BuyItForLife
DATUM: 2017-06-21  SCORE: 11  REACTIES: 35
TITEL: [Request] I walk six miles a day on pavement. I'm looking for a shoe that will last longer than three weeks.
POST (source_id=post):
I've bought a pair of Adidas Samba Classic.  The arch support took some getting used to (moreso, I think, because I was coming off of bad shoes).  The rubber sole seems the be a thousand times more durable than what I had before.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dj8dshq] (score 9, diepte 2) They're here asking for help. If you have none to offer then please share your knowledge.
[dj875zw] (score 9, diepte 0) I've walked hundreds of miles in Red Wing Iron Rangers, and there are hundreds left in the soles, which can easily be replaced.

Wearing out as quickly as you have suggests you might be scuffing your feet as you walk; look into your gait and you may save yourself some money.
[dj8fzwf] (score 5, diepte 0) Have you thought about going for a Goodyear welted shoe? 

That way you can resole them. Take care of the leather and buy two pairs and rotate they’ll last for years.
[dj7j1r5] (score 4, diepte 0) I have the Lowa Renegade II GTX low cut hiking shoes and have been really impressed with them. Two years and countless miles on pavement and the Vibram soles show virtually no wear. I did replace the insoles with superfeet once about a year ago, but nothing else has worn out on them - not even the shoelaces.
[dj7n7dz] (score 4, diepte 2) Indoor soccer shoe. They are made to do miles and miles and miles, and usually have reinforced toes and heels. Mine always outlast the rest of my shoes by years, I tend to wear out the heel area or sole of the heel on other shoes much faster.
[dj7uhjd] (score 4, diepte 2) Honestly I think cheap running shoes are probably what you are looking for, but you just haven't found the ones that work for you. What brands have you tried?
[dj7u553] (score 3, diepte 2) Well FWIW I walk about 8-10 miles a day at my job (on thin carpet over cement) and I wear Romeos every day. They're the only shoes I've found so far that are affordable, reasonably comfortable and durable. My current pair is over a year old and still going strong.
[dj835dw] (score 3, diepte 1) I always had the glue coming undone till I got some redwing irish setter countrysetter shoes/boots. I also work IT. Those lasted me 3 years before the leather where the sole stiches in wore out. Every other shoe I wear, which is that sort of style or cheap sneakers for home / lawn/ exercise wear just has the glue wear out. I even bought shoe goo and many different loctite / super glues and they wouldn't help for more than a few months either...
[dj86grd] (score 3, diepte 0) Consider a dedicated road running shoe, like a Brooks or Asics, they're literally built to do miles on hard pavement.  I do 5+ miles a day on concrete in my current job, and wear a pair of Brooks, I get 12-18 months out of them. Brooks in specific offer a lot of their shoes in black on black and other office friendly colors.  
While you're at it, if you have one in your area, go to a store that specializes in this sort of thing, like a Run-n-Tri, and they can measure your gait and such as well, maybe fix a problem you didn't know you had.
[dj7jiib] (score 2, diepte 0) I have this same problem.  I have spent $80-150 on shoes from various "store" brands (American Eagle, Nike, Adidas, Sketchers, etc.), and none seem to last me more than a month or two.  I wear out the soles or glue/stitching comes undone.  I'm looking for something work appropriate, but not dressy (IT work).

Any thoughts?
[dj7kxrz] (score 2, diepte 1 OP) Apart from what I made the request for, I have a pair of Georgia Giant Romeo Work Shoes that I really like.  Leather, supposedly oil-resistant, comfortable.  They just don't seem appropriate for doing laps in the morning.
[dj8ajsu] (score 2, diepte 1) yeah but have zero arch support
[dj83prn] (score 2, diepte 0) Salomon trail running shoes.
[dj95cwy] (score 2, diepte 0) Try some Doc Marten's they seem to hold and they have a warrenty similar to LL Bean
[djao45d] (score 2, diepte 0) Uneven wear pattern on the sole suggest you are dragging your feet, and probably over/under pronating as well.  No shoe will survive that since you're basically taking a palm sander to the shoes every time you walk.

If you are overweight the shoes will also wear out faster than normal.

Your best bet might be to get into a specialist store and get a gait analysis done.
[dj83326] (score 1, diepte 1) I always had the glue coming undone till I got some redwing irish setter countrysetter shoes/boots. I also work IT. Those lasted me 3 years before the leather where the sole stiches in wore out. Every other shoe I wear, which is that sort of style or cheap sneakers for home / lawn/ exercise wear just has the glue wear out. I even bought shoe goo and many different loctite / super glues and they wouldn't help for more than a few months either...
[dj833rd] (score 1, diepte 1) I always had the glue coming undone till I got some redwing irish setter countrysetter shoes/boots. I also work IT. Those lasted me 3 years before the leather where the sole stiches in wore out. Every other shoe I wear, which is that sort of style or cheap sneakers for home / lawn/ exercise wear just has the glue wear out. I even bought shoe goo and many different loctite / super glues and they wouldn't help for more than a few months either...
[dj7jjbx] (score 1, diepte 0) what style are you looking for? Sneaker, boot, dress...

Red Wing Postman Oxford could be a good choice.
[dj7kq32] (score 1, diepte 1 OP) I've been using cheap running shoes until now.  I tried a hiking shoe/boot, but it was heavy and wore out just as fast.

This isn't for pacing around an office.
[dj7v5yv] (score 1, diepte 3 OP) I've gone through three pairs of Skechers Go Run 400, Reebok 3D Ultralite, and Nike Revolution 2.  The boots are Columbia.
[dj7y6sn] (score 1, diepte 4) Often times you can find Asics on salr or a cheap model at running stores. I find that Adics have a more durable tread than Nike. 

As a different suggestion, can you make your way to a running store? If you say you're looking for an economical pair of walking shoes they can probably help set you up. 

Third advice, when you find a pair you like you might want to buy more thsn one pair. It's good for the shoe to let it dry out all the way so having more than one pair let's you rotate them.
[dj7yx9w] (score 1, diepte 5 OP) Running store?
[dj98ryq] (score 1, diepte 6) As a runner, I've found if I go to a running specialty store, I will find better quality shoes for walking/running, and I will probably pay more for them (I pay around $100 for a pair of running shoes, they last about 500 miles). But these shoes are literally designed to pound pavement several miles a day. 

Another thing runners do is buy two pairs of shoes, and alternate days wearing them. The idea is to give shoes time to "bounce back" from all the compression, but that could very well be BS. 

I go to a local store, but Marathon Sports and Running Room and two chains.
[dj7xnnx] (score 1, diepte 0) Adidas Sambas are well known for being solid quality and are built to be run on, they should last quite a while.
[dj8co67] (score 1, diepte 2) Okay? Get superfeet insoles then lol.
[dj808c2] (score 1, diepte 0) Are you wearing out the soles or the fabric? 

Either way you are probably going to need to up your budget from cheap runners and Colombia hiking boots.

If the sole is going quickly, get something made of Vibram (easy to identify because the sole is branded with a yellow logo). Vibram just won't quit - it is heavier than conventional rubber though. I'd suggest looking at a trail running shoe. Salomon, Keen, possibly Scarpa make them. They are not cheap but they soles and fabric should last well.
[dj80moz] (score 1, diepte 1 OP) The sole is wearing from the bottom to where it's too uneven to use.
[dji3ww8] (score 1, diepte 2) If that's the case, you're probably over or under pronating. A proper shoe insert or orthotic will likely fix the problem.
[dj88x53] (score 1, diepte 0) Florsheim is pretty good. I would say buy from companies that have been making shoes for adults for long time.
[dj8wfsx] (score 1, diepte 0) Look at SAS - San Antonio Shoes. Made in the USA and the soles last quite a while.
[dj9mcy1] (score 1, diepte 0) The Sambas are turf shoes... Personally I would grab a pair of running shoes. Something thick with some weight to them. Not trainers, they are too light weight to hold up long term. Look at shoes with deep treads if running shoes dont tickle your fancy.
[dj9qj4c] (score 1, diepte 0) Get shoes with longer lasting soles if they are wearing out. Dr martens, clarks desert boots with the crepe sole, shoes for crews, vans authentics are all pretty cheap and relatively long lasting. They are all still shoes that will not last forever.

You may be able to glue a new sole onto the shoes you are currently wearing through, or just a new heel and toe where most of the wear is. Even on cheap shoes. Check with a shore repair place. Not really worth it unless it is really cheap to fix.
[dj9xlzh] (score 1, diepte 0) Samuel Hubbard. Not cheap but all leather, vibram soles, resolable. Most comfortable shoes I've ever worn.
[dj8aity] (score -6, diepte 1) > American Eagle, Nike, Adidas, Sketchers

hrm wonder why
[dj8fqlp] (score -9, diepte 3) Are you finished or yall done?

=== THREAD 7h3qww ===
SUBREDDIT: r/Frugal
DATUM: 2017-12-02  SCORE: 9  REACTIES: 35
TITEL: Getting back on my feet, no kitchen, need to figure out how to feed myself cheaper
POST (source_id=post):
I have a very small rented space with a microwave, no counter space, no kitchen, no pantry, a bed, a closet, a computer desk and a mini fridge. After long period of unemployment, I have a job. I want an apartment some day.  I eat out every meal and it's expensive.  What can /r/frugal recommend for reducing my fast food intake and eating with minimal available kitchen resources?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dqnuwum] (score 37, diepte 0) Go to the thrift store get a crock pot and a rice cooker. If you are feeling fancy get a griddle or toaster oven. I've been cooking like that for weeks in a small rented space. Don't need anything else. Even made lasagna in the slow cooker
[dqo04fi] (score 13, diepte 0) With a crockpot, a hot plate and a pot/pan, you'll be able to make anything. You can store your whole kitchen under your bed in a box/bin when you aren't using it. Dollar store has crockpot liners, which help mitigate cleanup.  You can hang a shoe organizer on the back of a door and use it for food storage. Dollar store has them (and I bet every thrift store has at least one lol). Snacks: Jerky, popcorn, nuts, crackers, peanut butter, canned tuna, trail mix, fresh fruit (apples, bananas). Breakfast: eggs, oatmeal, cereal, pb&j, granola bar. Want a zillion ideas/tips? Lookup "dorm cooking" on Pinterest. Good luck!
[dqnwkwu] (score 10, diepte 1) Agree with the crock pot, but not the rice cooker. Either an electric wok (preferred) or fry pan. Either can be used as an element for everything from boiling pasta water, stir fry, frying or steaming. 

For something like toast simply very lightly oil the wok or frypan and toast the bread. 

Assuming OP is in North America, if there's enough space skip the above and get a [rangette] (https://www.nlclassifieds.com/images/users/images/2016/10/06/1475785162212_2091533_resized.jpg) Basically a two burner hot plate with an oven. Usually only found second hand these days. They allow both elements or the smaller element plus oven. Because they have a 110 outlet they take longer to boil or reach frying temperate, but they are a stove & quite usable.
[dqo0q5b] (score 10, diepte 2) I like the rice cooker cause you can cook entire meals in there plus my basic diet is rice plus something else so that helps a lot. Depends on space and money too
[dqocndk] (score 6, diepte 1) Borrow books from library
[dqnymle] (score 5, diepte 0) Through your fridge, you can have sandwiches, salads, leftovers and so on...

If you like hot food, invest in a hotplate and saucepan.  A saucepan can also function like a frying pan for grilled sandwiches, toast, eggs, sausage and so on. ...in addition to boiling pasta and veggies.  I used a saucepan to fry up a steak before.  

***If you plan to fry anything on a hotplate, be sure to get the kind made entirely of metal.  The ones made of plastic will melt.
[dqnv1r6] (score 4, diepte 0) Buy a dedicated microwave cookbook.

People often don't realise they can cook entire meals in their microwave *oven*. I myself learnt to cook combination rice just last week - and it tasted excellent.

A quick search found various cheap books on Book Depository, Amazon, and similar.
[dqnwjec] (score 4, diepte 0) I second the crockpot!

And the microwave cookbook is an awesome idea!

When my son moved to college, I gifted him a cookbook called “A Man, a Can, and a Microwave”!
[dqoqb6t] (score 4, diepte 2) Buy a couple of plastic tubs to wash and rinse dishes (and laundry, if necessary).
[dqohyhm] (score 4, diepte 0) Before you invest in hot plates and pans, you’ll need a place to wash the dishes. You could probably do this in a tub or shower, but you just need a place and a plan for it. 

Hot plates, crockpots, rice cookers etc recommended here are all good suggestions. Maybe also an electric kettle? 

Also, you can definitely eat without cooking, or with minimal cooking. Rotisserie chickens and ready-rice that you microwave. Steamed veggies. Lunch meat sandwiches. Take an afternoon and wander your local grocery store. Literally wander each aisle, and see what you come up with. There is a lot you can work with, promise. Use this as a time investment towards your future. You can do this!
[dqnuxt0] (score 3, diepte 0) You could buy an electric stove, and a little pot, and that would allow you to expand your choices quite a bit. That would allow you to make things like rice and pasta. Apart from that basics like bread, lunch meat, the almighty ramen...
For storage, stack on top of the fridge or wherever you can, there are no points awarded for looks.
[dqoclad] (score 3, diepte 0) Eat mostly raw fruit and veggies for now. Apples, carrots, bananas, etc... and peanut butter sandwhiches.
[dqocozf] (score 3, diepte 0) Go to thrift store  and buy glass casserole  dishes  with lids to use in microwave
[dqoduph] (score 3, diepte 0) Check the prices for one or two burner hot plates. Walmart online has one burners for as little as 14 dollars.  That and a second hand pot can have many meals made.

It's amazing how far a grocery store rotisserie chicken will stretch with a starch and a vegetable.  It's already seasoned so you save money there. Sometimes, at the end of the day, they are marked down.
[dqo9h4i] (score 2, diepte 2) I've never heard of a rangette before. How handy!!
[dqozftm] (score 2, diepte 2) This. I have a stove and use my griddle more. It's even good for reheating leftovers. I keep mine well seasoned so I don't need to use much oil or butter when I grill.

Also saves me from having to wash pans. It's basically self cleaning.
[dqocqoy] (score 2, diepte 0) Pierce a potato and microwave.  Add cheese and some salad horse a complete  meal
[dqoflwj] (score 2, diepte 0) Lots of good ideas in here. I'll add an electric grill like a George Foreman grill is a good way to cook with limited space.
[dqopizb] (score 2, diepte 0) Invest in an instant pot. You can sauté, use it as a pressure cooker, rice cooker, etc.
[dqoudcj] (score 2, diepte 1) I'm surprised more people haven't recommended an Instant Pot. The more tasks a single appliance can perform the better, especially when space is limited.
[dqo4u6l] (score 1, diepte 3) Whereas I learned to cook rice in a wok.☺️
[dqovtqn] (score 1, diepte 1) Griddles are definitely a good alternative and should probably be the first thing purchased
[dqung4p] (score 1, diepte 3) yeah i use my cast iron pan for most things..same concept
[dqo0oas] (score 1, diepte 1) I just leave it on the floor or on top of a small box. I cook with the griddle on top of its original box.
[dqoebi7] (score 1, diepte 0) Do you have a place to wash your dishes, crock pot, etc? 

I put food in a Reynold's oven bag - the kind you cook a turkey in (it's in the section of the supermarket where you find wax paper, etc.). You can put the whole thing in a microwave popcorn popper (a big bowl with a cover) and eat right from the lined bowl. Then throw out the bag.
[dqohswv] (score 1, diepte 1 OP) I have access to a bathroom sink, not exactly the ideal place for doing dishes but it'll work.
[dqow4ap] (score 1, diepte 2) I just bought mine. Instantly cleared off two small appliances on my counter and I barely need to use my stove anymore. It’s definitely pricier than a crock pot but for all the functions it can do, it really evens out.
[dqoq8hd] (score 1, diepte 0) Some towns have programs that lets you just pick up a bag of groceries for free, no questions ask. All the food inside is usually donated by people. You don't get to choose what kind of food is in there but I haven't had bad food in there.
[dqos6x9] (score 1, diepte 0) Buy a rice cooker and rice in bulk. You can eat for next to nothing.
[dqovn2f] (score 1, diepte 0) You can search Google and YouTube for ideas on how to use different foods as well as appliances in ways you had no idea you could. Though you'll most likely run into the problem of not being able to cook more than one thing at a time which means the majority of your food will go cold and that's no good. I'd suggest slowly integrating grocery foods by substituting what you'd normally get for takeout with something you've bought at the store that has 4 portions, not just 1(i.e. getting a burger and instead of fries and a drink you eat the pasta salad you bought at the store the day before).Most grocery stores sell fully cooked warm rotisserie chickens for about $5, as well as hot side dishes in both single or family size portions, and the deli will usually have an array of hot and cold dishes/sides too. 

Also, if you do decide to invest in a hot plate, there are TONS of "one pan" recipes out there, as well as entire frozen meals in a bag that only require one pan.
[dqoxoy7] (score 1, diepte 0) Get a rice cooker or slow cooker. You can get a decent one for 20$. If you're allowed, you can also buy a single burner or a toaster oven.

For breakfast: overnight oats. It's just oats, some type of milk (I reccomend almonds), if you wanna be fancy you can add chia seeds. Add more liquid than you would usually use and store it in a jar or container. In the morning you'll have oats ready to go. Top it off with fruits/seeds. 

Lunch: leftovers are obviously good but salads are always quick and easy to make. Add some quinoa so it's more filling. Sandwiches don't require heat either.

Dinner: One pot recipes will save your life. Chillis, mac and cheese, etc are all good. You can throw a potato in the microwave, season it and voila you have a side dish.
[dqp6pt8] (score 1, diepte 0) I'll just repeat what others have said.  Crock pot and rice cooker will allow to make meals with the cheapest cost per calorie.  A whole crock pot worth of food will feed you for days.
[dqpbq5p] (score 1, diepte 0) Buy fresh fruits and vegetables that you can eat raw. Apples as snacks or even simple oatmeal if you can get boiled water from somewhere (if you ask a coffee shop, often they'll give you hot water for free!).


Or you can purchase an electric kettle to use in your space.


Crock pots are wonderful as well, as others have suggested. There is literally so much you can make in them! And they are great for making large portions of food at one time. So invest in some containers to divide up the portions.


Get some magnetic spice holders so you can season your food! They will save space and you can put them on the mini-fridge.

I would get some plastic dish bins to wash your dishes in if you do not have access to a sink. 


Better yet, if you have access to the outdoors, get a camping stove. You can literally make anything on them, and the little propane cylinders are cheap. You can grill hamburgers, sausages, cook bacon, even do toast and make coffee on them!
[dqpejeg] (score 1, diepte 0) Lots of great suggestions on appliances, im gonna give my  2 cents on food you dont have to cook.  

There are lots of cheap healthy foods that dont require any cooking or refridgeration, and can cover most of your nutrition/calories for a day:

Snacks:
- Apples, 
- Bananas, 
- Lara Bars (date+nut bar, 16-250cal bars for $16)
- Peanuts (69cents/100g, 1cup 900 cal for $1 ) get different seasoned flavors for variety.
- Carrots ( dipped in hummus if you can spare the fridge space )

Breakfast:
- Rolled oats: 1/2 cup oats in a microwave safe bowl and enough water to get them wet, microwave 1-2min, add liquid (milk/water) to get the right consistency, add:
-- peanut butter and chocolate chips, or
-- canned peaches (use the syrup in the can for sweetener) and optionally chia seeds

Dinner: 
If you have that micrwave safe bowl, you can steam/boil veggies in the microwave, then just season with salt.
[dqpggfc] (score 1, diepte 0) Instantpot!  It just plugs in to the wall.  It cooks almost anything.  Is simple to use and can make meals that last for days in less than an hour.  Complete set it and forget it!
[dqpzrj0] (score 1, diepte 0) Get one of those plug in electric skillets. When I didn't have a kitchen I used to cook almost everything in it. If you get a deep enough one it will even boil water. And a Crock-Pot.

=== THREAD 1wx8c88 ===
SUBREDDIT: r/Nurses
DATUM: 2026-10-04  SCORE: 13  REACTIES: 35
TITEL: Foot care question!
POST (source_id=post):
I am a Med/Surg RN, working 3-12 hour shifts a week with some extras. I am 44 years old. I have started wearing compression socks, but my feet still hurt. My husband bought me nice insoles, but now my big toes feel sore from feeling pinched at the toe of the shoe. 

Any advice on how to have happier feet? I have nice quality shoes that are Sketchers. I am open to any and all suggestions! 

For additional info: every night I get home, I have an Epsom salt foot soak bath for at least an hour, but I am still stuck with sore, aching feet every day. Do I layer "regular socks" with compression socks on top?? What do you all do??

Thanks for any input! 💜

Edit to Add: thank you ALL so much for your suggestions! I have Lupus and Ehlers-Danlos, and that may be a factor here. I will look into each and every suggestion. Thank you fellow Nurses, you are all the best!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pdvntat] (score 37, diepte 0) I already recommend to new nurses to not wear the same shoes two shifts in a row. The padding needs time to reinflate. I also used to sleep with my legs elevated with a pillow after a particularly rough shift.
[pdvgp97] (score 15, diepte 0) See if you can find a running company near you, where they put you in a treadmill and assess your gate and the. Recommend shoes accordingly. Good luck!
[pdxcxko] (score 15, diepte 1) This is also my podiatrist’s #1 recommendation after I tore 2 tendons in my foot. Even if you have 2 of the same identical pairs of shoes they will wear a little different and yes, let the padding rest in between wearing.
[pdv8k9t] (score 13, diepte 0) If you are going to layer socks, have the compression socks next to your skin, and regular socks over that. 

Choose your work shoes by trying them on *with the special insole*, to make sure the toe box is tall enough.
[pdvq7d6] (score 6, diepte 0) Running company and do a gait analysis.  I’ll die on the Dansko hill, too
[pdvc4wm] (score 5, diepte 0) You go to a running store/specialty shoe store and have them analyze your gait and weight distribution. You tell them what hurts, what works, what you do for work. They fit you with shoes then analyze your gait again. Rinse and repeat until you find a pair that works. Then you buy those (or two pair to alternate). 

I've been doing this for 10 years. My back pain doesn't flare up, my hips don't hurt, my feet feel fine. The one time I bought different shoes because I liked the look, within a week my feet were hurting so bad I thought I broke a bone. 

These stores usually have very generous return periods, 3-6 months, so you can buy with confidence. 

Fleet feet is a popular one if you have one near by. If you need help finding one, I'd be glad to look. Send me a PM.
[pdvqzsy] (score 5, diepte 0) Try searching for new balance wide size
[pdxf0fj] (score 5, diepte 0) I am 55 and have really sucky feet. They are flat and I have bunions. Ive also had plantar fasciitis. I wear Sockwell high compression socks and Hoka Bondis that I replace every 6 months. Brooks Ghost Max also works for me. I use arch supports (PowerStep). I get 10k steps every shift and my feet do not hurt at work, ever.   
I agree with getting fitted at a running shoe store. If your big toe is hurting you may need to size up a little, and/or you may need a wider toe box.
[pdxpm1q] (score 5, diepte 0) Look into Topo shoes or Altra shoes both make wide toe box standard with their shoes and even with compression socks they will move around quite well with these shoes.  Used to swear by Brooks or Hoka shoes never again.  Developed several foot issues because of my toes being jammed into the tips of my shoes even when properly fitted.  Your toes are designed to fan out with each step compression socks won’t restrain your toes if your shoe has a proper and more natural toe box.
[pe0oebu] (score 5, diepte 0) Some people also recommend changing your shoes mid shift like wearing your good gym shoes and then changing to clogs or a different shoe for the other half of your shift.
[pdxm2aj] (score 4, diepte 2) All of this. OP, you should also go see a podiatrist. You've got a lot of years left on those tired feet. Take care of them and they'll take care of you.
[pdvyeto] (score 4, diepte 0) Like some one else said find a shoe that has a larger toe box ( some diabetic shoes really help).  I too lift my big toe when walking ( you might be doing that).  You might need to cut your toe nails short and round the edges,  check for ingrowns along the side also ( that was part of my problem).  There use to be special shoes built for nurses ( nurse mate I think from the 90's) and it helped her in the 12 hour shifts in ICU.
[pdws72k] (score 3, diepte 0) I agree with the running store recs bc really this is a lot of trial and error! 
Running shoe companies change their trainers every year, you often have to trial every new year over again. I thought I found my forever shoe with the brooks glycerin 21 until 2025 when they tweaked it and suddenly they didn’t fit right and even when they did, they gave me back pain. I switched to Hoka Anacapas and Oofos sneakers, and that got rid of my back pain, but oofos wear out after 4 months (they are priced accordingly tho so it’s not like with hokas) and hokas after six. I alternate to stretch it, but there comes a point where I have to throw them out and replace or be in constant pain. 

So TLDR it can be an expensive game of trial and error and what works for me may not work for anyone else, but the right shoes plus compression socks and you shouldn’t have pain during OR when you get off shift. The dream is achievable!
[pdxbhp0] (score 3, diepte 0) Be sure your shoes are sized correctly, you may need them wider.  And compression socks can actually contribute to the pain of arthritic feet, or if you have fallen arches.  Finally I don't recommend running shoes, you need shoes designed for comfort and being on your feet all day.  I've recently retired from 38 years of nursing. That and hypermobility destroyed my feet.  Oh and look at Orthofeet, that's all I wore for years.  Might be worth seeing a podiatrist for some foot x-rays.
[pdve93z] (score 2, diepte 0) What kind of foot pain?  Are you possibly dealing with plantar fasciitis?  The only think that helped me was changing out shoes every 6 months at the longest and found brooks worked best for me (on cloud and hoka’s have been highly recommended from nursing friends too) the other thing that gave me some relief were stretches designed for plantar fasciitis relief (quick google search will show you some). Lastly make an appointment with a podiatrist to get to the bottom of what is truly wrong vs random advice from random people like me who don’t know what your issue is!  And in the end the only thing that truly fixed  my plantar fasciitis was switching jobs from nonstop on my feet for 12 hours to more time to sit during my shifts
[pdwub2m] (score 2, diepte 0) Dansko’s
[pdxd2vi] (score 2, diepte 0) Altra running shoes have a wide toe box. 

Do Mg, K, Ca supplements. Take some Motrin/Tylenol while working, if you’re comfy with that. Once home, elevate legs, put a peppermint foot cream on and then ice those feet/ankles. I bought a post surgery leg elevation pillow that I recline on the couch with while I ice my feet. I bought the pillow, peppermint cream, and ice wraps from Amazon.
[pe90a3j] (score 1, diepte 3 OP) Agreed! Thanks so much 🤗
[petzkes] (score 1, diepte 1) Agree with this!
[pdw1xhs] (score 1, diepte 0) Gotta get them New Balance shoes. 
But I second the running store. They measure your weight distribution, gait and stride style. Also, calf raises both in shoe and barefoot after shift, whenever youre standing still. Prevents and treats plantar fasciitis.
[pdz79lo] (score 1, diepte 1) This 👆
[pdw6ycb] (score 1, diepte 0) I use compression tights and those are INFINITELY more comfortable than the socks to me and they’re effective (for me anyways)
[pdw93b1] (score 1, diepte 0) Highly recommend going to get properly fitted for shoes. There's a running store near me that measures my foot print, size, and shape with a fancy machine, then they watch my walking and running gait, then recommend shoes based on all that. It has been one of the best things i have done for my feet. 

If your toes hurt with the compression socks, try the "toe-less" or "open-toe" socks. 

Pedicures! I only get them once a year, but someday I'll go more often. Get the works! Hot stone massage, hot wax therapy, etc. It's worth it.
[pdwioao] (score 1, diepte 0) Honestly I had so many issues buying standard shoes, I went to a podiatrist and got properly fitted for inner soles that work for my foot shape.
[pdzoh2i] (score 1, diepte 0) Try the dansko clogs
[pdzolhd] (score 1, diepte 0) If I wear sneakers my feet hurt . I can only wear dansko clogs
[pe0nnu5] (score 1, diepte 0) Try Ryka brand... it's the #1 recommended by physiotherapy, podiatry and many others... if you can't afford em, try ebay...I get mine from ebay... new with tags but a fraction of the price
[pe0oqnc] (score 1, diepte 0) I wear compression Stockings with no toes then socks over those. That helps with my toe pain. I have really long toes (I know thats weird) and regular compression Stockings with toes scrunch them. I also found shoes from Orthofoot.com for work. They come very wide and my larger self doesn't does break down the soles as quick as a Hoka foam or something like that.
[pe1s75i] (score 1, diepte 0) Altra- best shoes I’ve found for working.   And it sounds like you need a bigger size compression sock.
[pe466l1] (score 1, diepte 0) Is it possible that your insoles are making your shoes too tight?  You might have to go up a size or half size if you use insoles.
[per6uhz] (score 1, diepte 0) I was getting blisters on my baby toes from them folding under the one next to them. I thought I needed to invest in wide toe box shoes, but went to a shoe store and they told me to just try wide width shoes. It’s been a dream! The first time I was standing at work and was able to wiggle my toes I was so happy!

Skechers are always too narrow for me at the base - I’m always turning my ankle in them so I haven’t even tried the wide width ones.  

I had plantar fasciitis when I was 16 and have worn arch support insoles ever since. Then k dealt with sciatica for a while. Shoes are my biggest clothing expense. Bad shoes mess up my back, my hips, my legs, feet, toes… so I don’t play with shoes. I went to a quality shoe store in town and got arch supports and good shoes from them. It’s a small shop and the sales woman spent a lot of time educating me, measuring, and testing my gait and walking pattern.  

Compression socks are great! But they have to be in combination with well fitting shoes and arch supports. I agree with other posters that you shouldn’t be wearing the same shoes every day. Sometimes when it’s especially bad I’ll take a second pair and change on my break so my feet have something different for the rest of the shift.
[pf5mfvc] (score 1, diepte 0) Second the reco for Altra. The toe box is wide but the rest of the shoe is not. Also Danskos 4EVER. I go back and forth between my Altras and 2 pairs of Danskos
[peal4ay] (score 0, diepte 1) Yes, I also sleep with my legs elevator after I do my field visits. I’ve been walking all day. I’m exhausted and I have to elevate my legs.
[pdw2q55] (score 0, diepte 0) I swear by my Hoka Bondi sneakers. Great support and they are SO comfortable. Had plantar fasciitis in both feet, and after wearing them for a few months it disappeared. They also have extra-wide sizes.
[peawggt] (score 0, diepte 0) Get HOKAs!!

=== THREAD 14dzxli ===
SUBREDDIT: r/cna
DATUM: 2023-06-20  SCORE: 18  REACTIES: 35
TITEL: My heels HURT, what shoes would you all recommend?
POST (source_id=post):
Hello everyone. My heels have been hurting tremendously lately and it’s only my second day training as a CNA. I can’t see myself lasting doing certain tasks because of my heel pain. I was a few hours in and my heels were HURTING. When I went home, they were legit aching and I’m only 19! I feel like I shouldn’t be so sensitive but I guess I am. I’m currently wearing Nike tanjun shoes. They were comfortable, but I guess not comfortable enough to walk and stand around in. So please! If anyone has experienced this problem and overcome it, please let me know what to do and what shoes you’d recommend. I’d greatly appreciate it! Or is this normal? I sure hope not. Again, thanks :)!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jotrs3q] (score 14, diepte 0) Good supportive shoes like Hokas. Also, you may want to look into some sort of orthotic inserts. There are custom inserts from a podiatrist, or OTC ones like Sole brand insoles.
[jotk0lg] (score 8, diepte 0) Hokas and cloves work well for me!
[jotpkga] (score 6, diepte 0) Go to a running store and get fitted. You’ll need to pay at least120 for quality shoes. The good thing about running stores is they usually have 30 day return/trial. After you find shoes that work. You can buy them on clearance at the store or online. I’ve heard of some stores offering discounts to health care workers.
[jot1vec] (score 5, diepte 0) I splurged on a pair of Danskos when I was a cna under recommendation of a nurse I worked the covid desk with - with a pair of compression socks.  It kept my fat ass in good shape!  Although it did take me about two weeks of 3/12s to get used to the activity level
[jou6a3y] (score 5, diepte 1) I’ve been wanting try cloves! Worth the price tag then?
[jou58go] (score 5, diepte 1) I couldn't believe the difference between Hokas and ordinary sneakers. It's not just marketing, I feel less strain after a 12.5 shift with them and do 4 days in a row without sore feet now. Wish I discovered them years ago.
[jou5uif] (score 5, diepte 2) Hokas are the best in my opinion. I wear them to work every day. I wear Keens for any hiking I do. They are super comfy and durable.
[joslxaj] (score 3, diepte 0) I prefer Asics, Adidas, and New Balance. All of my shoes retail at $150 or more. But I buy them on sale or clearance mostly on Amazon.
[jou6cug] (score 3, diepte 1) Came here to suggest ASICS! They have great sales on them on Amazon.
[jou9pk3] (score 3, diepte 2) Yeah! I love them so much cuz I happen to be clumsy and spill things. Though if you have wider feet they may not be for you
[jotmnfs] (score 3, diepte 0) Look up plantar fasciitis. Might be the cause of the pain.
[jotv443] (score 3, diepte 0) As a woman who currently has broken hardware in my foot & two broken toes (which I’m still going to work with) and has had 20 surgeries on my ankle/foot in the last 2 years, Hokas make it possible. I have so many pairs of sneakers and if I don’t wear my Hokas, my feet throb and buzz with neuropathy at night.
[jouzmh3] (score 2, diepte 2) IMO not at all. They're super cute & waterproof, but super uncomfortable after a 12 hour shift. My feet couldn't take it, so they sit in my closet looking pretty while I wear my HOKAs for everything.
[jotk24n] (score 2, diepte 0) You need something with really good arch support.
[joub5sg] (score 2, diepte 0) I haven’t worn them personally, But ALLLLLLL of the nurses and LPNs where I work at wear Hokas. 
And they all swear by them.
[joy1e25] (score 2, diepte 0) Try insoles before you go buy expensive shoes. Superfeet makes different ones for different foot shapes.
[josqiso] (score 1, diepte 0) If you can afford it and you have a fleet feet or another running shoe store where they measure your feet go there! They can recommend different shaped shoes and ways to tie your shoes to decrease pain
[jostrzi] (score 1, diepte 0) Even though they don't look even remotely like a running shoe I find heydudes very comfy when I'm on my feet all day.
[jostvbb] (score 1, diepte 0) Ultraboosts are comfortable but they don't do well with wet floors, in my experience anyway. Asics are pretty good too
[josyi7b] (score 1, diepte 0) It's normal for your feet to hurt if you aren't used to the amount of walking. Hell, I'm years in and my feet still ache after a long day.
[jovb4ax] (score 1, diepte 1) This will always be my recommendation too
[jotj883] (score 1, diepte 0) Ultimately everyone’s feet are different and require support in different areas. If it’s your heels that hurt find a shoe with good padding there. Not soft but thick. Once they brake in it should help. Also get use to the fact your going to need new shoes every 6-8 months. Depending on how much you walk. Try a good pair of compression socks. Uniform shops and pharmacies usually have a selection. You might be thinking “im to young for those I don’t need that” NO start warring them now! Your feet will thank you if your still working on your feet in 10 years. Lastly the soles of your shoes are like sponges in the way that when you ware them they compress and and the end of the day they need time to expand again. I have two pair of shoes for work. And I rotate them every other day to allow them to come back to shape. I buy shoes less often this way (again 6-8 months of ware per shoe but I only ware them every other day. I get new shoes every 12-18 months) if the pain continues and your doing everything right. See a pediatrist
[jout1fr] (score 1, diepte 3) Thanks for the info!
[joujx9d] (score 1, diepte 1) I have Hokas and my heels still hurt like crazy when I work.
[jotvvjq] (score 1, diepte 0 OP) Thank you all!
[jotz8oc] (score 1, diepte 0) Shoes are everything fit healthcare workers. 
I second Honda but sketchers foamies are cheaper and so comfortable
[jou2olm] (score 1, diepte 0) Clouds, and Hokas seem to be all the rage rn, I myself have a pair of clouds that I wear everytime im at the hospital. Im also a nursing student so I wear them to clinicals too. My feet never seem to hurt that mivh at all! Been a game changer
[jou592g] (score 1, diepte 0) good shoes (Hokas, Brooks, Asics) and COMPRESSION SOCKS!!!
[jou9g4f] (score 1, diepte 0) get your feet scanned at the new balance store
[joub5db] (score 1, diepte 0) On cloud!
[jowey12] (score 1, diepte 0) Brooks!
[jowtwn4] (score 1, diepte 0) What about crocs without the holes?
[jowxnxs] (score 1, diepte 0) Danskos are the only way for me. I’ve tried so many shoes and these are by far my favorite. I can work 12 hr ER shifts in Danskos. They’re pricy but it’s worth it if it keeps your feet from killing you 4 hrs into a shift. But you’ll have to find what works for you. Good athletic or compression socks are a game changer.
[joxwkai] (score 1, diepte 0) Sauconys are amazing, and very affordable at your local sporting goods store.
[jozhxy7] (score 1, diepte 0) Air max 97

