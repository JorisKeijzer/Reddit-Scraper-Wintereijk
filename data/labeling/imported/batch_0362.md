# Label-batch batch_0362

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
Schrijf het resultaat naar `batch_0362.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: nsqmxm, anv5h6, 1s2hmwb, 188i48q, 17a8yd7, 1oarzu2).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD nsqmxm ===
SUBREDDIT: r/electricians
DATUM: 2021-06-05  SCORE: 0  REACTIES: 34
TITEL: My apartment is the wall over a large electric room with lots smart meters. I sleep just a few feet away from it. See photos. How safe is this?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[h0nz6sg] (score 21, diepte 0) Just roll over once each night and switch ends of the bed once per week. Then the magnetic field will give you that all even tan.

Don’t eat batteries or refrigerator magnets either.
[h0o5yxk] (score 17, diepte 2) Why are you asking for opinions when it seems youve made up your mind already?
[h0o5ey4] (score 14, diepte 2) You are everything horrible about the internet. Your next step? Start asking random people about 5G in vaccines, if lemon, sugar and cayenne pepper will rid your body of toxins, if the earth is flat, if 911 was a conspiracy, and if listening to Freddy Mercury gives you hearing aids.

Or you can go to r/askanelectrician.
[h0o0lgw] (score 13, diepte 2) You get more RF radiation holding your cell phone next to your ear than you do a smart meter.  Are you going to stop using your phone?
[h0o5btw] (score 12, diepte 4) Research "non ionising radiation" you will realise you are totally fine.

Going out it the sun is far more dangerous as the sun produces gamma and uv ionising radiation but we've all been going out in the sun for 1000s of years.

Don't worry.
[h0nzqgn] (score 10, diepte 0) It's perfectly safe. Electromagnetic fields are not harmful. Electricity is literally everywhere. If emf was dangerous we would all be dead.
[h0o64ux] (score 10, diepte 2) 10 people have just told you that you are fine, why waste everyones time? Also, you hold a device up to your face 10hr a day that emits signals, walk through countless microwave, RF, cellular, and EMF fields in a day much less over your lifetime. Stop wringing your hands and looking for a problem where there isnt one.
[h0o9gkc] (score 10, diepte 0) Simple solution if you are concerned.  Move as far into the Canadian wilderness as possible. A solid 12hrs away from the closest paved road.  You will be safe from smart meter cancer.
[h0oazkj] (score 9, diepte 0) Only a tin foil hat can save you now.
[h0o4mal] (score 8, diepte 2) If it does its only the same as standing next to a WiFi router or using your phone.

It's referred to as non ionising radiation. Which means it is not strong enough to damage your DNA.
[h0o15su] (score 8, diepte 0) Every second of every day you are surround by RF radiation. You are perfectly fine there.
[h0omp0h] (score 7, diepte 2) He means: find a place with no internet access so you can't bother people with your paranoia.
[h0o3mr1] (score 7, diepte 0) Electrically it looks fine.

The cable/internet installation is shoddy though and flammable material littered around a baseboard heater is a fire risk.
[h0omipr] (score 7, diepte 4) You are already a marshmallow.
[h0o0cti] (score 6, diepte 0) Your fine.  EMF is a magnetic force around wires when the have power in them.
[h0ofzio] (score 6, diepte 0) Literally thousands of studies regarding human and animal exposure to EMF of all voltage classes and RF of all frequencies have been conducted over the past 100 years. These studies have been conducted by multiple entities including but not limited to; Power companies, insurance companies representing power companies, consumers, insurance companies representing consumers, law firms, consumer advocacy groups, local governments, state governments, federal governments, OSHA, NFPA, private individuals and external entities with no financial interest whatsoever. In the end you can choose what you want to believe but the years of data and cold hard facts cannot be discounted.

     Employees who work around EMF fields of all magnitudes spend their entire lives doing so and die at the same rate and cause as every other average person in non similar fields. This is including cancers of all types and radiation levels. Exposure to RF has been proven to be safe when mitigated properly. You get 1,000 times the radiation exposure standing next to your microwave for 1 minute than sleeping in that room for a week. Cell phone manufacturers and cell service companies have included in their fine print since at least 2005 that you are absolutely not supposed to use the cell phone up to your ear under any circumstance because of the radiation emitted during a call is higher than human tolerances. You are supposed to use a Bluetooth or wired adapter to your ear.

     In conclusion, you are ok to be worried like any parent should be. You are ok to be critical and investigative like any educated person should be, but in the end, your concern should be more about the fire risk from all of that equipment and make sure that you have smoke detectors in all of your rooms and that you check them monthly and replace batteries immediately and have a fire rescue and evacuation plan for you and your family. Be aware of real risks and prepare for those situations when they may arise, but as far as your concerns go, I can personally promise you that you are fine.
[h0omrho] (score 5, diepte 1) But the the sun can still get you so you need to dig out a shelter and live underground.

Then you realise when you're underground so you're closer to the radioactive elements in the earths crust so you move back above ground. 

But then you realise the air you breath is poisoned by all the pollution from burning fossil fuels so you hold your breath for the rest of your life.

But then you realise holding your breath may be detrimental to your health. So you get out the essential oils instead.
[h0ojnwt] (score 4, diepte 0) It’s safe. Don’t come on here answer shopping and get mad when the official answer doesn’t fit your preconceived narrative or bias (especially when it’s wrong).
[h0o6f1j] (score 3, diepte 4) Dude... youre okay. Drive on.
[h0owm9b] (score 3, diepte 0) All it will do is make you stup .... nevermind
[h0nxx8p] (score 2, diepte 0) Seems fine enough, I would not worry.
[h0o6dcj] (score 2, diepte 3) Lemon sugar and cayenne does work. Iv been on the toilet for hours now removing the toxins
[h0o6lcf] (score 2, diepte 0) Being close to power meters or power lines do not have any negative health effects.
[ktthei2] (score 1, diepte 1) Not funny,  my boyfriend died from a stroke because it affects the blood brain barrier. 20 smart meters behind his bedroom.  Head right next to. You should not make fun.
[la5rb24] (score 1, diepte 2) I am so sorry. It should be illegal to not inform a tenant of the danger they are putting themselves in when they are next to these…. It should be illegal to have them this way.
[ln333p4] (score 1, diepte 2) I'm really sorry to hear that 😔 20? that should be illegal
[h0pqo1v] (score 1, diepte 4) And the signal strength is lower than what is required for your cellphone to work. There's no concerns here.
[ln34fzp] (score 1, diepte 3) There are different types of frequency which affect the body differently. Cellular radiation is safer than the 2.4 wifi router frequency and safer than the smart meter frequency in general. But if you are sensitive to any of the man made frequency you are at even higher risk to be hurt by it as the body will go into a cytokine storm as it perceives the frequency as a threat just like an infection etc
[mj9nlev] (score 1, diepte 3) Well actually, many people now use earbuds and others hold their phones away from their heads while they talk. I think it's generally accepted that the risk isn't worth it.
[ln34238] (score 1, diepte 1) Lmao
[mj9ncxs] (score 1, diepte 1) Probably true. But what frustrates me is the complete rejection of any danger. I could create a machine that kills people at the flick of a switch - no contact - just energy waves man. And if I reduced the power or changed the frequency to reduce interaction, the danger doesn't necessary just stop. There is a huge spectrum of potential effect that can occur short of death.
[mjaguyr] (score 1, diepte 2) Yeah but there is a vast difference between the type of electromagnetic radiation that could kill someone, ionising radiation and the type that we are exposed to on a daily basis, be it from electrical installations, the Sun, the earth itself or the phone in your pocket. 
There are far more toxic elements in our environment that we are and choose to be exposed to on a daily basis from the polluted air, contaminated water or just the ultra processed foods that we knowingly eat.
[ln34r4v] (score 1, diepte 3) Don't listen to this dude. 20 smart meters by your head....stay there and your life will be destroyed. Ask the emf specialists what they see when they go into houses to help these people. They are near incapacitated and crippled.
[mj9npwe] (score 1, diepte 3) "you hold a device up to your face 10hr a day that emits signals" - anybody that does that is asking for brain-cancer if you ask me.
[ln33zyb] (score 1, diepte 2) Okay but the polluted air is actually more safe than emfs. And the sun is more safe too. Especially after chronic exposure and developed sensitivity
[mj9mydk] (score 1, diepte 2) Kinda true. Sounds like you might be an engineer. Many bridges and building stay upright, and planes keep flying based on the accumulation of tried and tested responses to failure. Very similar reasoning to what you have proposed. I think it's called the scientific method. I guess though, we are talking about home-scientists who contradictorily mistrust science. Yet they try to employ the method using facebook reference materials as evidence of existing theories and well, there's your problem right there.
[k4z09cu] (score 1, diepte 1) Congrats, now we believe the poster. Try to avoid ancient jokes filled with sarcasm.
[h0opby8] (score 1, diepte 1) I shall mark this as the best answer. Oh wait this is reddit. An upvote will have to do
[la5s5i7] (score 1, diepte 0) There are options to shield yourself from this. EMF shielding paint is out there. If you paint your wall with it that will help. You could hang drapes with real silver thread in it (expensive) to block the EMF or use aluminum foil as wallpaper. These will all help protect you. You could wear a clothing that is emf shielding such as a hood to protect your head
[mj9o722] (score 1, diepte 1) Why silver thread? Wouldn't any conducting metal presumably create a kind of gaussian shield? Shields in electronic devices are not made of silver.
[llkguo4] (score 1, diepte 0) I would move 🤷‍♀️
[mj9oic1] (score 1, diepte 1) Or ask the body corporate to install shielding and demonstrate that the energy levels in the home are reduced to acceptable levels.
[ln32xev] (score 1, diepte 0) Extremely extremely dangerous. You will go mentally and physically ill. Will likely make you go crazy in the head first . It's a SLOW kill you wouldn't even realize how serious it's affecting you until it's too late!! Move ASAP don't listen to the ignorant people who say it's no big deal. The best thing you can do for your help is to keep emfs as low as possible stay away from hydro towers transformer boxes cell towers wifi routers smart meters high magnetic field. The government knows darn well how dangerous but they can't let out the truth it would interfere with economy etc
[mbdg4xf] (score 1, diepte 0) Evan Brand has a lot of awesome podcasts on EMF. Dr. Jack Kruse to name one. :) It does affect our parasympathetic state which is crucial.
[ln33e7w] (score 0, diepte 3) Your choice to stay ignorant. But if you wanted to wake up I suggest you go sleep for a long duration beside 20 smart meters. Or maybe with your head next to a wifi router. I'll visit you when you end up in the psych ward.
[ln33si8] (score 0, diepte 3) You do realize the government hasn't done long term tests on this right and just short term for the purposes of it appearing safe. A d anyone who gets sick in the test is kicked out and deemed unrelated right?
[ln33kwb] (score 0, diepte 1) They cause mental illness and chronic disease which is everywhere and getting worse and worse as we continue to bombard people with more more man made harmful frequencies
[h0o0g4q] (score -3, diepte 1 OP) Thanks for the reply but isn’t this also RF radiation. I heard smart meters emit RF radiation.
[h0ny6dp] (score -4, diepte 0) You should move....
Everything in that photo is to code (from what I can tell)
But still the amount of amps moving around you (that will never bother you)... you should move
[h0nz23b] (score -6, diepte 1 OP) Why should I move? Is it dangerous and what do u mean to code?
[h0o50xc] (score -7, diepte 3 OP) I can understand if it’s just 1 meter but that’s quit a bit meters housed there
[h0o3qz7] (score -7, diepte 1 OP) I will address that with management. Any chance of harmful radiation as my kids bedroom is literally across the wall where the smart meters sit.
[h0o6bl3] (score -7, diepte 3 OP) No not everyone one person told me I will become a marshmallow by the end of the year.
[h0o4za7] (score -8, diepte 3 OP) I am just concerned as that’s over a dozen meters houses across from where my child sleeps. It doesn’t sound right build a room a wall across it.
[h0o07is] (score -10, diepte 1 OP) Isn’t this RF radiation? I thought smart meters emit RF radiation...
[h0nz9sc] (score -19, diepte 1 OP) Why are you immature? I am asking serious question....

=== THREAD anv5h6 ===
SUBREDDIT: r/Teachers
DATUM: 2019-02-06  SCORE: 7  REACTIES: 34
TITEL: Male teachers, what shoes do you wear?
POST (source_id=post):
I have some nice dress shoes I wear but to be honest, after a day of walking around the classroom and halls my feet are absolutely killing me. Therefore, I am in the market for some new shoes. Any suggestions?

EDIT: Wow thank you for all the responses! I appreciate the feedback :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[efwdngi] (score 5, diepte 0) If you’re looking for shoes that look like dress shoes, but feel like sneakers, I recommend Cole Haan Grands. It’s an investment, but they are some of the best multi use shoes I’ve ever had.
[efwe0nk] (score 4, diepte 0) Spend 15$ on insoles.

+ i used to wear redwing boots while i was teaching.
[efwaxh3] (score 3, diepte 0) Sneakers most days.  I have fancy shoes for when I'm feeling it, and occasionally boots for outdoor labs.

...Science teachers can get away with professional dress modifications slightly easier than the rest.
[efwd63m] (score 2, diepte 0) Following!! Current Ed Student looking for new shoes to where at placements! I have heard great things about bull-boxers they are like nicer somewhat classy leather sneakers
[efwk7dv] (score 2, diepte 1) Love my redwings in the classroom
[efwf7wy] (score 2, diepte 0) New balances
[efwj7q7] (score 2, diepte 0) Sperrys? Not sure if that’s your style, but my dad used to wear sperrys casually all the time throughout my entire childhood, and my boyfriend wears them to the grocery store in his comfy clothes 😂 depending on what else you’re wearing, they might work? Also I’m not a man and I’ve never worn them - so grain of salt here lol
[efwn0hu] (score 2, diepte 0) clarks desert boots are my go-tos.  for dress shoes aston greys are pretty comfortable.
[efw8a5x] (score 1, diepte 0) The same dress shoes, but never had a problem with that. Maybe it's your heel or something?
[efw8icx] (score 1, diepte 0) Not a teacher, but my dad who worked in an office enviroment for years swears by Echo dress shoes for their comfort.
[efw8oju] (score 1, diepte 0) Invest in an insole. It makes an insane difference.
[efwammq] (score 1, diepte 0) I love a good slip on loafer, personally. Nothing too formal, but easy to move around in and slip on and off.
[efwc7rz] (score 1, diepte 0) Dr. Martens!  I stand all day long. I barely even sit to eat lunch. Works for me. Also there is a 5 year cycle when they become again, so there's that.
[efwdekk] (score 1, diepte 0) I tend to blow through shoes and am trying out keens. They've held up very well and are comfy to boot.
[efwdr3a] (score 1, diepte 0) I wear cowboy boots most days. They are surprisingly more comfortable than my dress shoes and they look good.
[efwk155] (score 1, diepte 1) A good pair of cowboy boots are more comfortable than just about anything else I've worn, to be honest.
[efwfb5p] (score 1, diepte 0) [Anything from here](https://hushpuppies.com.au/sale/collections-info/mens-canvas/) along with some insoles and I'm all good.
[efwh1jo] (score 1, diepte 0) The shoe is irrelevant without good insoles.

I use Dr. Schools for construction/work boots and they're incredible.
[efwhx7h] (score 1, diepte 0) Bought my boyfriend these Sketchers that look like dress shoes for work. He absolutely loves them. To quote: my feet don’t sweat! I think these are the most comfortable shoes I’ve ever worn!”

And he’s always on his feet in class
[efwu684] (score 1, diepte 1) I like Sketchers but they wear out quick for me.
[efwjcep] (score 1, diepte 0) I wore dress shoes my first few years, but my feet just weren't having any of it.

I'm currently wearing [these shoes](https://www.amazon.com/New-Balance-MID626v2-Training-Black/dp/B012PW8A1G/ref=sr_1_1?ie=UTF8&qid=1549492744&sr=8-1&keywords=new+balance+626).  Yea, some people say they're 'dad shoes', but they're incredibly comfortable, while not looking like casual sneakers or tennis shoes.  I love em.
[efwjoog] (score 1, diepte 0) Cowboy boots. Takes a few days to break in but very comfy when you do.
[efwk48t] (score 1, diepte 0) I have pretty serious back issues and I've been through everything. For reference; Male, 5'10" 165lb, size 10. My favorites so far depending on your preference:  
  
Rockport Dressports (currently own and loving, not cushiony, but very supportive. They run way big. I'm normally a 10 but I'm a 9 in these)  
   
Redwing boots with work insoles (also currently own, a little bulky but they made a significant difference in my body. Typically I wear them November-April).  
  
Nike ID all black Lebron Soldier 7. It took 6months for anyone to notice I was wearing sneakers. They discontinued the 7 but they were among the best shoes I've owned.  
  
Ecco (really like these but they have a thin foot bed and put strain on my calves and ankle at times. All in all a solid comfortable shoe.)
  
Dansko (not the prettiest or cheapest but they were quite supportive and held up to a lot of abuse)
[efwlyxb] (score 1, diepte 0) Any good fitting dress shoe with a removable plantar so you can swap it out with a nice plantar fitted to your foot.
[efwo5xh] (score 1, diepte 0) https://www.nordstromrack.com/shop/product/1978661/hawke-co-fairweather-lace-up-boot?color=TAN&sid=545655&aid=2980&mid=2589648596&utm_source=pepperjam&utm_medium=affiliate&utm_content=rack&utm_campaign=2980&utm_channel=affiliate_acq_p&clickId=2589648596


These are the most comfortable things I have ever put on my feet. (But I also alternate shoes almost daily so I'm not wearing the same pair all the time.)
[efwq2z5] (score 1, diepte 0) Adidas Propheres!
[efwqcam] (score 1, diepte 0) Female teacher, but I wear exclusively San Antonio Shoes. They have men’s shoes too and come in both wide and narrow sizes.
[efwu1ox] (score 1, diepte 0) Thanks for this thread I need to save it.  I move around a lot all day long.  And I coach.  I'm always in very comfortable sneakers.  But I get some grief for the polo/khaki/sneaker combo.  I've researched a few shoes that are a little dressier.  But I need them to be comfortable.
[efwuabr] (score 1, diepte 0) Also I have a fear of ordering shoes online.  Help.
[efwuh4k] (score 1, diepte 0) Loafers. Slide em on each morning and comfortable enough
[efwza0q] (score 1, diepte 0) Clark's Unstructured line.
[efxv22v] (score 1, diepte 0) Pumas.... all day haha
[efxyexx] (score 1, diepte 0) Ultra boost.

=== THREAD 1s2hmwb ===
SUBREDDIT: r/Barber
DATUM: 2026-03-24  SCORE: 8  REACTIES: 34
TITEL: Let's talk about feet
POST (source_id=post):
I'm in the market for some new shoes and I was wondering if anyone here has any recommendations. I'm pretty busy all day and I'm a big girl with teeny feet. I need something with really good cushion and support but I also HATE the look of running shoes and most exercise shoes. I love the look of vans but obviously they're not the best for being on your feet all day. Has anyone tried their ultra cush version of their classic sneakers?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oc8a45g] (score 7, diepte 0) Depends on your foot shape. I have moderate arches and wider feet so on clouds have been the best fit for me.
[oc8c9k4] (score 7, diepte 0) The foam pad under your chair where you walk around is clutch imo. Skip soft top shoes, the hairs will get inside and give your hair splitters. Personally back in the day I wore Jordans (3,4 and 11 mostly) up all day and my feet felt good. Two things I recommend are getting your feet some good insoles, wether bought or prescribed. Also, the GOATA movement, using your big toe, correcting a duck walk. This curbed my bad knees ankles and feet…
[oc8kq6x] (score 6, diepte 0) Vans makes a line of running shoes that I personally don't hate. I think they are the MTE line.  Besides that getting custom fitted insoles was the biggest game changer for me.   It significantly decreased my foot pain, but also helped a ton with back and shoulder pain, they weren't cheap but I would spend the money over and over and over again.
[oc8tqxq] (score 6, diepte 0) Look into the brand STAND+. Got mine last year, quick and easy to put on, comfy (even for wide feet), and easy to clean

But if you need max cushion; Nike vomero plus, adidas adizero SL, brooks glycerin max, asics gel nimbus, new balance 1080
[oc8c1ew] (score 4, diepte 1) Came here to say cloudform. Palladium has also served me well.
[oc8mzs3] (score 4, diepte 0) consider a more higher-end anti-fatigue mat for your chair. I have a basic one paired with ariat boots and strategic repositioning; only time my feet or legs hurt is wearing flat shoes or when I don't give myself a chance to stretch every X number of cuts
[oc8nwg0] (score 4, diepte 0) Hey the On Clouds, best shoes I've ever worn. I've tried airmax, hoka, weird ugly waiter shoes with good support etc. The ONs are the best brand I've used so far
[oc9mu11] (score 4, diepte 1) I have the Antigrav + by Stand.
[oc9jdr4] (score 4, diepte 0) Greetings from a fellow big girl in the industry! 

I have a rubber mat around my chair and I wear blundstones with an arch support insole
[oc83of3] (score 3, diepte 0) I tried the hokas and on clouds and I didn’t care for them. Then I got the new balance 1080 and they’re by far the most comfortable shoe I’ve owned
[oc84mxy] (score 3, diepte 0) I’ve yet to find a stylish shoe that is as comfortable as the running shoes but I have found a few good candidates. 

Would def recommend any Adidas Cloudfoam models and also any basketball shoes- ie Durants, Curry, Jordan’s etc. they tend to be built for movement and comfort.
[ocb3uum] (score 3, diepte 1) The mat is huge, cant stress that enough. I know guys who spent 200 on shoes when a 40 anti fatigue mat would have solved most of it. And yeah hair splinters are no joke, had to switch away from mesh shoes for exactly that reason
[occbi5c] (score 3, diepte 1) Barbershop I’m at doesn’t have any mats. Worth bringing up to the owner?
[oc8cg6q] (score 3, diepte 0) I am 6’2” 250lbs, standing on a pad averaging 8-10 hrs a day. I have tried just about every shoe in my budget that is accessible. From redwings to altras, I have yet to find a shoe that lasts very long.
[ocb005a] (score 3, diepte 1) ya the rapidwelds are super lightweight and mostly nonslip. i got like 4 pairs, some ive been wearing since like 2018.
[oc8l63d] (score 3, diepte 0) So far on clouds have been the best for me, I have wide feet that start hurting really bad on the sides if my shoes are too narrow. Hokas had good squish but hurt my feet very bad everytime I wear them, they are too hard to break in. Brooks were also good, but on clouds have been better for me.
[oc8v4dz] (score 3, diepte 1) Seconding the idea of using insoles. These make any shoe/sneaker, even men's dress shoes, comfortable. 

Pro tip: spend a little money and get good ones. I've tried the cheap ones from the drugstore and they don't do much. Try a company called Superfeet. I have a pair by them and they're terrific. They were pricey, but they're worth it.
[oc8wzfj] (score 2, diepte 1) Cap
[oc8e5r5] (score 2, diepte 0) I find that On Cloud 6s work really well for me. I’m not a big fan of most running style shoes and tend to prefer Vans and similar brands. Even with the Comfycush, they still don’t quite match the comfort of the Ons. That said, if you’re really into Vans, I’d suggest using a good orthotic to make your experience even better.
[oc8fayc] (score 2, diepte 0) Not really into brands. As long as they are comfortable to wear. I also use shoe protectors for the hair or dyes
[oc8mhvv] (score 2, diepte 0) You can make most shoes pretty comfortable with an insole! I wear redwing boots and have no issues with tired or sore feet.
[oc8vjf2] (score 2, diepte 2) Yeah you gotta invest in the good ones, but they’ll last for years! I’m picky about my shoes and sneakers just don’t suit my style.
[ocafsii] (score 2, diepte 0) I loved my Doc Scholls last year, just dont get the fake leather ones, but they do have slip-ons and sneakers
[ocagag0] (score 2, diepte 0) Go to a reputable show store that has the scanner for your feet and get good shoes with ortho insoles if needed. 

Trust me. I was in manufacturing as a supervisor for years before I started barbering with 20K steps a day on average.  There's not one thing better than correct foot support and comfort while on your feet.  It's an investment much like your tools.
[ocby3vw] (score 2, diepte 0) I wear Hokas. They cost about $200, but I can stand all day, and my feet don't hurt. It feels like I'm walking on little tiny trampolines. They are so cushy and bouncy. I wear the black ones made for working. They are water and hair resistant. I believe they are called Bondi style.
[ocbza1n] (score 2, diepte 0) I love my vionics! About to buy another pair.
[occe79e] (score 2, diepte 0) Deadass get clogs, my uncle used to work 14 hr days as a chef (RIP), so I started using them and the cork insoles really help. Only problem is you have to learn to style them cause if you don’t you kinda look like a Rtard
[ocd236z] (score 2, diepte 0) Snibbs!!
[oc8461e] (score 1, diepte 1) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[oc90kgs] (score 1, diepte 3) Definitely. I bought my Superfeet insoles 5 or 6 years ago.
[ocbpejh] (score 1, diepte 0) Don’t complicate, just wear Crocs
[occv1no] (score 1, diepte 1) Hello. Thank you for your comment/post in r/Barber! Unfortunately, your account has low or negative comment/combined karma so your submission was automatically removed. Please work on improving your karma and try again.

This action was performed to prevent spam and troll accounts from posting anything in the subreddit. Please DO NOT message mods for personal exception, it will only result in receiving this message again.


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Barber) if you have any questions or concerns.*
[odg9tdy] (score 1, diepte 0) You want the fancy old lady support shoe brands from Nordstrom! You can find them at Nordstrom Rack and sometimes DSW too. Same as you, I hate the running shoe look and rarely wear sneakers for work. I [commented](https://www.reddit.com/r/Barber/s/6Z23kKr5wr) on a similar post and included lots of brands that I have in my collection of work shoes. Some of the brands can be pricey but I have at least a half dozen that I've had for more than 5 years and they are still great so they're worth what you pay for them. The key thing is get at least a few different styles that you rotate between. It's better for your feet/body and better for your shoes too.

=== THREAD 188i48q ===
SUBREDDIT: r/UPS
DATUM: 2023-12-01  SCORE: 1  REACTIES: 34
TITEL: My Feet Are Done
POST (source_id=post):
my feet are wrecked.  all week 2 am-9 am preload 2 shifts driver helper.   Anywhere from 17.5 -22k steps in a day in steel towed boots.

By the end if today's shiftI could barely move.  did a daily disk, washed then, but what in the RF do y'all do for your feet in this state?

also what are the pay scales for a day like I've had: 7 hours preload + 5 hours driver helper.  I can literally not find that part information definitely anywhere or from anyone.

Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kbkwaa9] (score 15, diepte 0) WTF you got boots on 4. Silly rookie
[kbkzche] (score 9, diepte 1) Steel toe no less
[kbl4n5b] (score 8, diepte 0) Steel toe boots aren't a requirement for UPS. Get some sneakers.
[kbkuu98] (score 4, diepte 0) I'll talk to the Manager, you will be first in line for the Participation Award!
[kbl22a9] (score 3, diepte 0) Why in tarnation are you wearing steel toes? Get a pair of the Reebok composite ones or something composite.
[kboi522] (score 3, diepte 1) Must vary by Warehouse. If you show up at my hub with anything other than steel toed or combat boots, you're sent home.
[kblja4q] (score 2, diepte 1) I was told by the recruitment team steeltoe is required?
[kblqfnq] (score 2, diepte 2) Steel or composite toe.
[kblqjvr] (score 2, diepte 3) Is composite toe fine if it’s a sneaker?
[kbljadw] (score 2, diepte 1) Is where I am
[kblt9ue] (score 2, diepte 1) We have a driver that wears neon green sneakers.  No one bats an eye.
[kblxxbm] (score 2, diepte 0) Motrin and water man.
[kbm1kzn] (score 2, diepte 0) login to upsers, all of your pay info will be there. 

as far as boots, stop. wear something that will be comfortable after 12 hours.
[kboem5q] (score 2, diepte 0) Get a pair of docs bruther
[kbpktgj] (score 2, diepte 1) That’s what I wear everyday!
[kbkqou7] (score 1, diepte 0) Please make sure to read the common questions. If you are posting tracking info don't include your tracking number as it contains personal information. 
https://www.reddit.com/r/UPS/about/sticky?num=1 


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/UPS) if you have any questions or concerns.*
[kbqj2ln] (score 1, diepte 1) My hub requires boots. You get sent home without them. 😭
[kblqsyz] (score 1, diepte 4) Yes . They tell you to get leather uppers but it’s not a requirement . I got some cheap Amazon steal toes and composites . I switch out my foot wear for different pressure points so like one with higher arch support and one with good heel cushion.
[kblqyph] (score 1, diepte 5) Thank you!
[kblqzwr] (score 1, diepte 4) The lighter the shoe the better it is on your ankles lol
[kbl6tny] (score 1, diepte 0) Epsom Salts. I do a hot bath or at least a foot soak. Works wonders.
[kboi9aj] (score 1, diepte 1) Bros feet are in bad shape, how is he a pussy?
[kblo6cn] (score 1, diepte 0) Take care of your feet. Buy insoles from cvs or walmart (dr.scholls) immedieately.
[kblqq1f] (score 1, diepte 0) I worked 12 hours every Day this week on LTE load and driver helper. Don't wear steel toe boots to help your driver
[kbmj5by] (score 1, diepte 1 OP) I've looked and looked still nothing... I'll keep looking
[kbm5cvr] (score 1, diepte 0) I absolutely love it when people find out how hard we actually work
[kbmeidd] (score 1, diepte 0) I wear steel toes in the warehouse but when I driver hep I put on my Hoka’s
[kbmhpbg] (score 1, diepte 0) Damn youre trying to die wearing steel toes all day wtf
[kbnaa2k] (score 1, diepte 0) Y wood one wear steel toed boots while you driver help….???
[kbok3dk] (score 1, diepte 0) When you preload then driver helper you get 8hrs reg pay then 1.5x after the that.


And don’t where steel toe boots! If they “require” boots get some Colombians they weigh like a sneaker but have the “traction/protection” they demand.
[kbtpl6l] (score 1, diepte 0) A shoe in good working condition consisting of a leather upper.

&#x200B;

2 of your inside hours should be at 1.5x pay. Everything else is straight time.
[kbkvk6x] (score -2, diepte 0) it’s called stretching
[kblgypq] (score -5, diepte 0) Just don't be a pussy

=== THREAD 17a8yd7 ===
SUBREDDIT: r/UPS
DATUM: 2023-10-17  SCORE: 0  REACTIES: 34
TITEL: Email says no tennis shoes ? I’m driver helper ?
POST (source_id=post):
“Proper Footwear: Wear workboots with sturdy uppers made of leather or similar protective material, provide good support with non-slip soles. Proper footwear helps ensure your feet are properly protected and supported when walking and lifting. Sneakers/tennis shoes are not acceptable footwear.”
Is this meant for me , because I want to deliver in my brooks running shoes , they are amazing.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k5bfprm] (score 18, diepte 0) “Is this meant for me” Who tf else would it be meant for?
[k5beafm] (score 7, diepte 0) If you are employed by UPS then this mean you.
[k5c5a0n] (score 6, diepte 2) If your driver is actually looking out for you there will be no running. Walk at a pace appropriate to the conditions underfoot. 
Working in the out-of-doors in the winter in low cut, "athletic" shoes?  What could possibly go wrong?

Plenty of reasonably priced high top waterproof /insulated footwear if you look for it. Not such a hideous investment if they keep you from rolling an ankle or spending the day with wet feet in the cold. 

You do you, tho.
[k5chf18] (score 6, diepte 4) I don’t know why you’re so much flack here.  I’ve been driving for over 10 years and always wear low cut running type shoes as long as there is no snow on the ground, no reason to be lugging the extra weight of a boot when we’re getting in thousands of steps every day.
[k5cf4ru] (score 3, diepte 4) You don't have the experience to know what you're talking about so listen to the people who do instead of arguing.
[k5cjist] (score 3, diepte 0) It’s specifically meant for you, as you are mounting and dismounting a truck all day. If you step off the truck and roll your ankle, UPS wants to make sure they did everything possible to prevent some sort of workers comp claim. Just go buy a pair of hiking boots. I wear hiking boots on a daily basis. I wore them throughout my 3.5 years delivering packages. They’re not uncomfortable. They don’t make you walk slower. They won’t cause chafing. The boots I bought were about $120. You’re investing in your foot health essentially. You get paid enough, even at $23/hr, to afford ONE pair of boots per year. Maybe two.
[k5c63zu] (score 2, diepte 4) Well that makes it all better then. 

https://www.texastribune.org/series/winter-storm-power-outage/

We do preach "expect the unexpected" 🤣
[k5cac0d] (score 2, diepte 0) Unless your driver tell management about it you won't have an issue. I wear brooks and ASICS outside of winter.
[k5bca06] (score 1, diepte 0) Please make sure to read the common questions. If you are posting tracking info don't include your tracking number as it contains personal information. 
https://www.reddit.com/r/UPS/about/sticky?num=1 


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/UPS) if you have any questions or concerns.*
[k5bmlzh] (score 1, diepte 2) There’s safety toe shoes, If you’re already complaining about the idea of having to wear “Heavy boots” you’re def not sticking around long
[k5bn0g2] (score 1, diepte 4) “3 Months” lmao
[k5f29k4] (score 1, diepte 4) You’re a helper. They are just looking out for your safety and protecting themselves in the long run. If you get hurt or slip in your running shoes, they have proof they sent an email to you informing you of the proper footwear.
[k5c3dsp] (score 1, diepte 2) You’re supposed to be wearing the same in the warehouse…
[k5ci91b] (score 1, diepte 5) There’s drivers here that wear sneakers, usually sonde form of running ones though
[k5g62ee] (score 1, diepte 2) More like hiking boots. Much safer! Doing as many stops as we do not everything is flat. Think wet leafs, pinecones, acorns, mud, snow, uneven stairs. All hazards for tripping or rolling your ankle.

Right now I have some REI brand boots (not leather) that are light with good tread that I like.
[k5cq2n3] (score 1, diepte 1) This caused me to wake up my wife from laughing.
[k5djce5] (score 1, diepte 1) Key words here are “outside of winter”
[k5dl9ft] (score 1, diepte 0) You answered your own question in this question
[k5dwga2] (score 1, diepte 0) Why ask the question if you’re just gonna argue with the answer? You obviously had your mind made up before you came here to ask.  So do you.
[k5dwhqu] (score 1, diepte 0) Like a great many rules in our industry and especially at UPS they are in place to put you to blame of an injury occurs and aren't always practical(or even possible) to the job. Much like drivers technically not being allowed in driveways and so on. I'm sure the severity of adherence to rules varies from hub to hub but I wear athletic shoes daily, knowing if I drop an irreg on my foot and break it I'm SOL
[k5dxzyo] (score 1, diepte 0) Wanna have an unprotected toe when a big ass box slips out of your grip and the corner falls on that toe? Cause that box falling regardless of how protected your toes are.
[k5dyb0b] (score 1, diepte 0) You will be fine.  Just wear your comfortable shoes.

They will want your help more than they want you to go home (if they say anything at all).
[k5e3goh] (score 1, diepte 0) Here’s the deal. Management is watching who follows the rules. A new hire that doesn’t follow expectations doesn’t look good. It doesn’t matter what you see others doing. We do not announce to everyone when we are following contract obligations for discipline protocol when dealing with infractions. Most importantly, if you already have a problem with following dress code, it likely means you will have issues with the strict methods expected to be maintained for your safety. UPS is no joke when it comes to standards expected. If you want to work past peak, do everything as expected. Good luck.
[k5hv7i5] (score 1, diepte 1 OP) I don’t even think I got hired. I came to orientation they took my Id said we were the first class hired and to expect an email within a few days. Then I got an email 20 months later saying they want to cancel my orientation for today (. I had just left it ). Mentioned package handler (I’m not a package handler I’m a driver helper ) and said they would email me when my background check comes back about a start date.  Super confusing.
[k5euwpv] (score 1, diepte 0) this is to protect Y O U, and anything that may fall on your feet. you can get boots that have comfy insoles. or even they sell hard toed shoes. 
shit doesn’t feel good if it falls on ur feet. 🤷🏻‍♀️
[k5f4liw] (score 1, diepte 0) I delivered in brooks before, and decided to go back to hiking boots. Brooks don't provide any ankle support which after stepping down from the truck a few times you'll realize is incredibly nice to have. Also, i average about 16k-20k steps per day depending on the route and the brooks lasted maybe 2 months before the outer fabric started disintegrating, while my boots can take me to 5 or 6 months. They're not designed for the abuse you'll be putting them through, brushing up on cardboard and scraping them on various surfaces. Great running/walking shoes for sure, but get yourself some decent boots. There's a reason the senior guys aren't running around in sneakers.
[k5ya1vs] (score 1, diepte 0) I'm a driver now and I'll tell ya sketchers makes some comfortable ass work shoes
[k60z5j5] (score 1, diepte 1 OP) Which ones there’s a million pairs
[k5bmtve] (score 0, diepte 3 OP) I just read in another thread it’s up to the driver. And another person said the drivers don’t care , I have black brooks shoes which are extremely supportive and they have dark navy accents. I’m just gonna wear them til they tell me different. Ima seasonal helper and I don’t wanan invest 150$ on decent black work boots for a 3 month job
[k5c5f3e] (score -1, diepte 3 OP) I live in Houston. We don’t have ice usually
[k5bn32u] (score -2, diepte 5 OP) Isn’t it over in January ? Maybe. 2? However long it is
[k5bn0hh] (score -3, diepte 3 OP) I’m not gonna last cuz I’m trying to plan to make my feet and legs more reliable ? How’s that make any sense
[k5blzyr] (score -7, diepte 1 OP) Maybe people who don’t just run packages up to houses and work in warehouse ? Why can’t I wear supportive shoes of my own ?

=== THREAD 1oarzu2 ===
SUBREDDIT: r/flightattendants
DATUM: 2025-10-19  SCORE: 38  REACTIES: 34
TITEL: Come, stoke the fire and rest your feet.
POST (source_id=post):
yall, what is going on. like being a “flight attendant” was always seemingly a glamorous job with high pay and stellar benefits.

however as of late, it feels as if that sentiment is completely gone, it’s burnt out and dead. i mean flying as of late SUCKS, between the shitty trips that i’m almost certain a lot of our companies are using AI make these hotdog water rotations but also these passengers, and sometimes crew (seldom ever). but jesus every boarding, there’s 101 fires to put out, and then we take off and someone’s mad at something, or agitated, or something stupid. it’s chaos, it’s disheartening to have to think everyday it’s the same shit, like I would think at some point it gets better, and yes i’ve had ANGELS in my flights but my god when someone sucks they SUCK. 

plus being attached to a company that like will not back you up for SHIT also sucks, like these company emails i’m sure we all get that say, “best place to work at” WHO ARE YOU ASKING BC ITS NOT ME


anyways convoluted post sorry. i’m asking, how have you guys been feeling? i want opinions from people who’ve flown 50+ years and also ppl who only flew 2 days, how do you feel? how do you get by? are you struggling? do you need help?

i feel like flying in our modern times is gruesome.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nkbiar0] (score 59, diepte 0) It was only glamorous to those who are not part of our workgroup
[nkc3s2e] (score 26, diepte 0) This has been going on for a while now lol, it's not new. Flying ceases to be glamorous around 2019.  The thing is, this isn't isolated to just being a flight attendant, look around . So many careers are experiencing the same thing we are high burnout and unhappiness. Yet, the ones calling the shots are making a killing. This is bigger than our work group . I can't wait until people wake up...
[nkbsmte] (score 20, diepte 0) 25 years here and I agree. It’s not fun anymore. The passengers are angry, upset, rude more so than ever. Don’t get me wrong, I also have some wonderful, kind passengers. But in general compared to even 10 years ago, they are just pissed off. The pairings are super productive for the company. And I get that from a business point of view. I’m fortunate to be senior enough to hold nice two day trips with one long leg each day but under 15 years and you are working your ass off. The pay still sucks and if I didn’t have a partner that makes good money I’d be screwed. 
Compared to when I started in 2000, it’s just not nearly as much fun. It’s a bummer. I’m riding it out until retirement in 20 years though so I try to make the best of it. 
There a DEFINITELY way worse jobs I could be doing. I love not taking my work home with me. I leave that shot on the jet bridge. Bad passenger? Bad crew member? Byeeeee, I’ll never see you (or make sure to avoid you) again!
Also, I do still love my layovers for the most part. It’s what keeps me here. 
Try to stay positive and enjoy some of those nice layovers.
[nkbn9j5] (score 17, diepte 0) So you work for Daddy D right lol
[nkbu1lk] (score 15, diepte 0) Idk I just show up and do my job. It was never glamorous or fun. What customer service job is 😂 I've been in customer services roles for 12 years now and flying for 8.
[nkd3yrd] (score 13, diepte 0) Two words: Corporate greed at the expense of the FAs and passengers

I am exhausted, but I still make this job work for me because the flexibility is unmatched. The most important thing you can do for yourself is the leave work at work. Don't let the job consume you and become your whole personality.
[nkbjevr] (score 11, diepte 1 OP) that part, and like ppl still think from the outside it’s all pretty

which in turn allows companies to fire whoever they want and hire anyone who would turn a blind eye or still have stars in their eyes
[nke72fz] (score 9, diepte 0) It's hard out here for a bitch. I love, *love* the job but the passengers are getting shittier and shittier. I've been flying for 9 years and have 18 more to go before retirement AT LEAST. And the idea of doing this every weekend for the next 18 years is extremely daunting and I'm a little freaked out. But really every job I've ever had has been shitty somehow so I really can't imagine doing anything else. Especially since the benefits are excellent and I never finished college. But, I'm tired boss.
[nkbiq06] (score 8, diepte 1) Can confirm
[nkegsa1] (score 8, diepte 1) https://preview.redd.it/sedtojvat5wf1.jpeg?width=1170&format=pjpg&auto=webp&s=af1b2169f30eeb5e1062306bb285eb1c630f937c

It’s a race to the bottom, sad to say.  I googled flights from my airport to San Francisco and see the price is $44 *round trip*!  That is absurdly cheap - so you no longer have the cost of a ticket screening out anyone.

I’m not saying poor people are ill-behaved, rich folks can be the worst!, But when anyone can buy a ticket, they do and we now travel in a cabin full of “people you would see at the DMV” instead of “people you would see at the country club” - which includes all the various and sundry social differences you can imagine.

You all are rock stars.  Most of us are grateful for you and all you do.
[nke7cw3] (score 7, diepte 3) Nurses are insanely underpaid.
[nkbmvab] (score 6, diepte 0) “Seemingly” is the operative word here. No senior FA has ever described being an FA in the glory days of flying as high paying lol.
[nkbokp6] (score 6, diepte 0) This is not occurring to me.
[nkbvg5t] (score 6, diepte 0) Unfortunately, our society has made it to where all the people-customer oriented jobs suck. The grass is always greener on the other side. I try to hold onto my happiness when pax or gate agents give us gifts. I know a SAHM isn't a "career" that is positive with the masses, especially in this hyper political world, that would be my choice if I didn't have this one.
[nke75wr] (score 6, diepte 1) Fuck a SAHM I wanna be a trophy wife. 🤣
[nkd20ef] (score 6, diepte 0) Sounds like you need a crew rest. I cut my hours down a bunch, made some lifestyle choices (less rent), and boy, the job is completely more chill for me now. And that is simply because I'm there less.
[nke4rr8] (score 6, diepte 1) Any job that is primarily worked by women (“pink collar”) has generally never been high paying
[nkbw6mq] (score 5, diepte 1 OP) no but i mean in general, media portrays our line of work as having shots off of some guy in tahiti bc our layover has us there lol

def not the pay
[nkbwkd5] (score 5, diepte 2) Because the media and the general public have a skewed idea of what it means to be a flight attendant.
[nkbwmzd] (score 5, diepte 1 OP) lmfao
[nkd610y] (score 5, diepte 0) Also, was it ever a high paying job? As far as I can remember and it’s far, AFA has always been fighting for more money. Benefits, particularly flying, and glamour have always been the top selling points for this unthankful job. And I agree, the passengers (or customers) have changed for worse. Unbelievable what I read now.
[nkls904] (score 4, diepte 2) since when did flying become a classist thing? this is lowkey ignorant to say.
[nke2ukt] (score 4, diepte 0) Honestly I stick to small plane domestic flying (less than 3 hours per flight) and cut down my hours and I’ve been content lately. I can be glamorous on my own time.
[nkiqcz6] (score 4, diepte 0) The job has changed because it had to. 

It had to change due to capitalists and profits and shareholders being first. 

The real changes happened with the modernization of computers that could cram as much flying into a 13 hour day as humanly possible, with long sits, longer days, and little to no rest. Push the machine til it breaks. There's 200,000 applicants that will certainly take your spot. "Don't like it? There's the Door" Something you heard a lot at the Globe Training Center. 

The Personality of the Flight Attendant also changed. Today it is full of people who judge themselves solely by their outside. Faces of Botox, Bodies of Ozempic, and always ready to snap a pic for the 'gram on that 10 hour layover in Puerto Rico, lying, that they are 'living their best life' on no sleep, poverty, and starvation. It's one giant rouse to sell a fantasy. 

Does a few select seniors get those long Narita's or Taiwan or Cape Town? Yep. But even at 100 hours a month, you might not crack 100k after 13 years of hard work and dedication. You probably will, but you might not. A good salary, sure. A great salary? Not in San Diego or San Francisco. 

But I tell myself every flight, I am lucky to be here. I am lucky to have a good job. I almost never break a sweat and I rarely deal with a manager. 99% of the time I am serving diet cokes with a smile. Still loving it.
[nkbuj50] (score 3, diepte 0) You think it’s a glamorous job?
[nkf0w34] (score 3, diepte 2) Great idea
[nkcsirs] (score 3, diepte 0) I don’t feel this way because I just come to work, do my thing, put out the fires and go home to focus on what I really love to do. This job can work well if you have a life outside of work. 

We need to be paid more but when I work with FA’s who say they spend money on door dash every single night and uber to and from work I really have to stop and question maybe the problem isn’t just the company. Maybe society is becoming too accustomed to convenience. Unfortunately, convenience always has a price and it’s an expensive one - one that being a new FA can’t cover.
[nkehxz8] (score 3, diepte 1 OP) i do :(

but honestly seeing some comments here makes me feel a little less alone in my struggles

so thank you guys :(
[nkr5kwe] (score 3, diepte 0) This is the most accurate post I’ve seen in a long while. This place has become a JOB. And only a place to get a check these days. All of the entire fun has been sucked out of it.
[nkpkyy5] (score 2, diepte 0) I’ll be honest, I’ve been flying for about four months and I don’t understand all the negative sentiment around the role. I’m Newark based, have to commute, and at 🌐, the major airline with the lowest pay and worst reserve rules. Being an FA isn’t even my dream job, I’m just here to scope out the lifestyle before starting flight school, as being a pilot is my real dream. And honestly, I’ve loved it so far. It’s an easy job, great perks, and you have lots of opportunities to take advantage of your layovers. Sure, there’s annoying passengers, long days where you aren’t getting paid for more than half your time, and shitty pairings, but in just four months, I’ve also gotten to see some incredible places and work with amazing people. And like I said, I’m at the airline that’s probably the worst of the majors in terms of being new, and on top of that, I commute. No issues for me. This job really is what you make of it… and a crappy attitude certainly doesn’t help. I honestly think people just love to complain. I knew EXACTLY what I signed up for and there have been absolutely ZERO surprises for me. The people who complain either didn’t know what they signed up for or don’t realize how this job compares to other. I come from a corporate background and this job blows that out of the water- way more flexibility and chances to do cool things. I’d encourage anyone who’s feeling negative toward this job to really think about the alternatives. In this job, you have great schedule flexibility, awesome perks, and you’re never taking the stress of the job home with you. Good luck finding that somewhere else. I know this job isn’t for everybody but I really just don’t understand all the negativity… as someone who has it pretty tough right now as a new hire, and where this isn’t even my dream job, I’ve still really enjoyed it.
[nkpfogn] (score 1, diepte 2) Sounds like you're your problem.
[nkbwgq4] (score 1, diepte 1 OP) no i never did, im just making that a note because when you’re outside looking in, everything looks great, when you get in here it’s a bit rough to deal with such nasty people. especially since my job is mostly to get you from point A to point B safely and ready to act in emergencies
[nkbwzcc] (score 1, diepte 2) It’s a terrible job. It pays crap. You have to deal with all kinds of rude and stupid people. It takes years and years to get seniority. I wouldn’t want it.  

I appreciate the work they do but it’s not for me. Was it better in the past? Maybe. Maybe not. 

I would think you take the job because you want the benefits. It certainly isn’t about the pay.
[nkcon1m] (score 1, diepte 3) What do you consider good pay then if you think this is bad? I dont know any place that pays 6 figures with as much time off and travel this job provides.
[nkzgba7] (score 1, diepte 1 OP) great perspective and i appreciate you both accepting this shit sucks but being optimistic
[nkq4o16] (score 1, diepte 0) That’s airlines in America for you 🤷🏼‍♀️ I feel sorry for you guys
[nkcrl3t] (score 0, diepte 5) Ok, so you are saying every FA qualifies for a job just like this one? I highly doubt it.
[nkcq3a8] (score 0, diepte 3) I agree, the job itself is not great. It's mundane , asking people what they want to drink or eat. Doing this multiple times a day with barely any sleep. The flexibility is *chefs kiss* that's why so many of us stay .
[nkcszyl] (score -1, diepte 6) No. I’m not. I’m saying that there are jobs like that. Hard to find though.
[nkcr2hs] (score -2, diepte 4) While I won’t go into specifics I will say this. I know a guy who makes over $200k a year. Works 6am-230pm M-F. He gets 4 weeks PTO, 13 Holidays / personal days, and if he works a Saturday he gets a three weekend the next week. Plus he gets a vehicle allowance, cell phone allowance, a iPad and work computer. He also gets his lunch paid one to two times a week and same for breakfast. He travels a lot. If he travels for work he gets tax free per diem. They also give him company clothes. Shirts, jackets, vests, hats. They have company outings and parties a few times a year. There is a bar in the office
[nke5dyg] (score -2, diepte 2) Nurses earn well?

