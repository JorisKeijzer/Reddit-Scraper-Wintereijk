# Label-batch batch_0264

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
Schrijf het resultaat naar `batch_0264.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 6p7vjd, mp75f7, 1azwlbf, 1hayubp, s65smv).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 6p7vjd ===
SUBREDDIT: r/army
DATUM: 2017-07-24  SCORE: 1072  REACTIES: 54
TITEL: An American soldier gave me his strip after i patched his feet up during the Walk of the World, Neimegen, the Netherlands. This made my day since the Red Cross volunteers don't always get respected in the Netherlands
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dkn8gd5] (score 128, diepte 0) Thank you for volunteering and patching him up.

Is this the same as the International Four Day March? I'd love to do that someday.
[dknbbew] (score 111, diepte 3) Sorry.
Sincerely, a Dutch person who made a typo
[dknal00] (score 82, diepte 0) Having had a few of my buddies saved by blood transfusion, I assure you that your work does not go unnoticed nor unappreciated.
[dknajtw] (score 58, diepte 0) Hey if you PM me a mailing address I will send you one of my MEDCOM unit patches! I live in Germany so it shouldn't take long to get there. It looks like [this.](http://www.reforger.de/1330-2649-thickbox/us-army-medical-command-europe-patch.jpg) just as another thank you :) I have a million of them so it's no bother.
[dkn8isr] (score 43, diepte 1) Yes indeed, it's The four day march (de Neimeegse vierdaagse) i didn't know how it translated, but The walk of the world is The same thing :)
[dknangu] (score 32, diepte 1) Are you serious?! That would be awesome
[dknf9eb] (score 32, diepte 1) People usually identify the American Red Cross with blood donations, but fun fact..We also verify family emergencies at home when a soldier is deployed and work to get that soldier home. If we contact a CO they don't question the validity, they just try to get them home. The hotline is 1-877-272-7337. All American service members' family should know this number. I give my time to help and hope nobody has to call, but if they do we are here.
[dknctav] (score 23, diepte 1) We don't always get respected, because the Red Cross in The Netherlands is not as big as an organization as in America or Germany.

some people see us more as boyscouts, and that's a shame really.
[dkn929e] (score 22, diepte 0) I had a group off buddies train for and do that event years ago. I remember when they got back how dogged up their feet were from it. You're a great person for volunteering to help these people out. Good on you, redditor.
[dknggql] (score 19, diepte 3) I think it's the way you went about it. You sound like a jack ass with the FYI... Maybe next time you could say something to the effect of. In the future or explain that you are trying to help instead of coming across with the FYI. I always thought the FYI was an ass way of correcting someone, makes you or who ever sound bossy.
[dkng65j] (score 18, diepte 3) It's because you acted like an ass when correcting him. Don't do that next time and you will be fine.
[dkna74n] (score 14, diepte 0) The medic we need...thanks for the assist.
[dknh7t0] (score 12, diepte 2) They are volunteers.  That means they have their normal job too.

And, I know this is crazy, but I can respect anyone that does a good job for the sake of doing a good job.  It's a principle and character issue.  You won't get respect just "doing a job", but if you do it well and take pride in it, then I think you deserve at least a little respect since those folks are few and far between these days.
[dknbzws] (score 11, diepte 0) Why don't you folks get respected?
[dknesps] (score 11, diepte 0) "Red Cross volunteers don't always get respected in the Netherlands".
I call absolute bullshit. 

* a Dutch dude.
[dkncyx6] (score 9, diepte 1) Thank you for your kind words!
[dkngszl] (score 9, diepte 3) It's my vague understanding that most states have laws against selling body parts in order to reduce the incentive to create a black market for organs. Blood falls under body parts but I honestly don't remember how plasma doesn't.
[dknh1k1] (score 8, diepte 2) I could try and send one of unit patches as well if you'd like. Looks like [this](https://www.google.com/search?site=&tbm=isch&source=hp&ei=QhB2WbqcJ-rdgAa04pjoCA&q=173rd+patch&oq=&gs_l=mobile-gws-img.1.0.35i39k1l3.0.0.0.1612.2.1.1.0.0.0.0.0..0.0....0...1..64.mobile-gws-img..1.1.22.3.VTuDPxXIXZM#imgrc=VrHCoRD1WEHdpM:)
[dknhege] (score 8, diepte 2) Lack of recognition is not the same as lack of respect.
[dknceo3] (score 7, diepte 0) Waarom houden Nederlanders niet van de rode Kruis? 

Sincerely, a Dutch who ain't haten'.

P.S. Gaaf hoor!
[dkndu94] (score 7, diepte 0) This is amazing! I volunteer for the American Red Cross and we give so much and get so much love. Could you explain the dynamics of the Netherlands and why you wouldn't be respected please? I volunteer specifically with Service to the Armed Forces and this doesn't surprise me from an American soldier. We give real services, not just thoughtful gestures and it makes me sad that you don't always get that love back. 
[EDIT] Sorry, I just saw your answer below. We do what we do because we want to better ourselves and help where we can. I respect you especially knowing you don't always get back what you are giving.
[dknj9au] (score 6, diepte 4) Knees are for the weak.
[dknf059] (score 6, diepte 1) Hij lult uit z'n nek.
[dknjkqq] (score 5, diepte 4) I was always told they could pay for plasma because it's "compensating for the time", not for the actual body part. I used to sell plasma in college and that's what they always told me. 

Idk why they wouldn't do it for blood too, tbh. 

Edit: I looked it up and it's because plasma doesn't go directly into a person while blood does and they don't want people lying about blood borne diseases to get money
[dknj499] (score 4, diepte 3) Hey man how are your knees?
[dknh8xa] (score 4, diepte 2) Except it's not a 'job' they give up their own free time to volunteer and help people out.
[dkniyt2] (score 3, diepte 3) Idk. It's like you're the only one with O type blood, I'm O negative as well, so why should they incentivise you to give blood when others would do it for free? From what I was told, those bags of blood are ~$250 each. Personally, I would feel horrible if somebody died because they couldn't get the proper blood due to lack of funds for blood. 

Don't be so stingy with your blood! Others need it too!
[dkngtrq] (score 3, diepte 2) Look for the helpers

https://www.youtube.com/watch?v=-LGHtc_D328
[dkncv4u] (score 3, diepte 1) Thanks :)
[dknezp5] (score 3, diepte 1) Hey awesome another volunteer!
In the Netherlands when you are new to the Red Cross you mostly get to first-aid in small events, once you learn how the organization works you can start to do different things, like helping refugees or help when there is a national incident.

But because you are not a "real" doctor or a "real" medic, people often look down on you, and that's a shame really, because i love doing this, and i love helping people.
[dknglix] (score 3, diepte 2) People do see us as medics but although I have certs I work SAF (Service to the Armed Forces) mostly. I am in Ca. USA. I volunteer with many orgs and I find it staggering and rewarding to work with the Red Cross because the training is comprehensive, the medical just scratches the surface. In the US we are contacted by the first responders of house fires. We give cash cards to those families and this is all due to our donors. I believe we are 90-95% volunteer driven. I just got back from a briefing for soldiers, we had so many people tell us their stories of how the Red Cross helped them and their familes. We really do take that money and deliver services directly to people. People ask me if I do this without pay, I respond yes, please find out what we can do for you because we care. It is really good for your soul when you see someone realize that a stranger really does step up. Thank you for your post!! Go us!
[dkndwrq] (score 3, diepte 0) Pm me your address and I have an old name tapes that I will mail you. Would be cool to have someone that appreciates it.
[dkng0qh] (score 3, diepte 0) When I was based in Germany I always wanted to hit up the site of Operation Market Garden (one of which is Nijmegen) Never did though...
[dkngkx1] (score 3, diepte 0) thanks for helping him out, Europe was the shit when I was there.
[dkni1ws] (score 2, diepte 3) Best answer.. ask the person that calls. In my area SLO County Ca USA we don't even do blood drives because we have a blood bank and they do what they do well. People donate to them willingly so we focus on our fires, disasters, military services. I am a volunteer, we are 90-95% volunteers so any payment would take away from the time I give. That's kinda how I see it. I don't mean that to sound shitty. 10 years ago I would have wanted something more than orange juice to stick a needle in my arm. We do so much more than CPR and blood donations. This month I did soldier deployment briefings to make sure they know their families can contact us to get them home in case of an emergency, we will be going into homes to help install smoke alarms, in my area we have emergency sirens all over and we will be stationed to test them. I am a volunteer and I don't even get calls. 
Bottom line, the people that know what we do step up without incentive so we spend donor money on other services. If you are getting unwanted calls ask them to stop.
[dknkwfa] (score 2, diepte 2) Very ignorant comment. Red Cross is volunteer work, meaning while you sit at home playing video games Red Cross volunteers are helping people in need. That's why you should respect them.
[dknf19i] (score 2, diepte 1) That'd be awesome!
[dkng7ca] (score 2, diepte 0) Much thanks, we're all in this together (Life).
[dkni5m6] (score 2, diepte 0) I always wanted to do Neimegen while I was over there. Field exercises and deployments kept getting in the way.
[dkniv4z] (score 2, diepte 0) Marching in Neimegen is one of my best memories from my time being stationed in Europe.  Thanks for your support!
[dknji54] (score 2, diepte 0) But now that soldier is out of uniform!?!
[dknk3n6] (score 2, diepte 0) Meanwhile a SGM is chewing out a soldier for not having all name strips on.
[dknjyt2] (score 1, diepte 3) Reddit doesn't take kindly to being corrected/ others opinions/ being responsible
[dknmkse] (score 1, diepte 5) Lol they never did you good anyways
[dknfvx3] (score 1, diepte 2) Question, why does the Red Cross not pay blood donors? They call me non-stop for my O negative blood. If we are really in a state of emergency (with respect to blood supplies), why not try to incentivize donations more? 

Edit: you guys are right, I'm not doing shit at the moment, I can take the time to be a little bit unselfish.
[dknhpr8] (score 1, diepte 2) I mean I kind of try to respect everybody, even if this was their full time job i would be surprised to learn people don't respect them. I mean I even have respect for my trashmen. They do a great job. I respect that.
[dknk0hy] (score 1, diepte 2) Respect is not finite.... you can respect a Red Cross volunteer AND your mechanic. 

All human beings deserve respect (for the most part) unless they do something to loose it.
[dkopdaa] (score 1, diepte 2) A question was asked and I responded to it. You may not like it but this is how it is. Downvotes do not change the fact.
[dknk3vw] (score 1, diepte 0) What do you mean red cross volunteers aren't respected? That seems jarring for such a nice country.
[dknrlx8] (score 1, diepte 1) Because its bullshit.
[dknkp6z] (score 1, diepte 0) Nijmegen
[dknozro] (score 1, diepte 0) I dont like Red Cross because they sell the blood I donate. This isnt to say I dont appreciate the volunteers, thanks for all you do.
[dknfnvo] (score -12, diepte 1) Because they are doing a job just like any other person doing a job? What is different between someone patching up people, by own choice and education, or someone patching up a machine?

Same deal with army people. They arent specially respected over here because they are just doing their job! Why should they get more respect then someone else stressing out for their boss?
[dknb7ji] (score -18, diepte 2) Fyi, it's Nijmegen, not Neimegen.  

Sincerely, a dutch person.   

Edit: Damn, people really dislike a heads-up around here.

=== THREAD mp75f7 ===
SUBREDDIT: r/army
DATUM: 2021-04-12  SCORE: 39  REACTIES: 54
TITEL: How do you keep your feet warm during a FTX at night?
POST (source_id=post):
Every time we’re at the AA and I sleep in my litefighter tent, my feet are freezing. Any tips?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gu843ka] (score 97, diepte 0) let the bois suck on em ʘ‿ʘ
[gu82tp5] (score 77, diepte 0) Just double up with your Warrior companion.
[gu84ywr] (score 35, diepte 0) Free Gear socks. Winter Boot inserts. Pure hatred for my COC.
[gu86bh4] (score 35, diepte 0) Hot hands in the base of your sleep system
[gu85btl] (score 30, diepte 0) Willy Pete deployed at the foot of your fighting position
[gu86eno] (score 30, diepte 0) Pro tip for staying warm in general - putting the sleeping mat or a wooby on the cot makes a huge difference.
[gu85o9n] (score 20, diepte 1) Hatred is a wonderful warmer
[gu8sogo] (score 15, diepte 1) ( ͡° ͜ʖ ͡°)
[gu82e94] (score 14, diepte 0) Get one of those Zippo flameless handwarmers.

Absolute game changer!
[gu8qh3b] (score 14, diepte 1) You can apply the same principle by taking the slack out of your sleep system. Make sure your feet are all the way at the bottom. Any part of your sleep system that doesn't have your body in it is gonna get cold, and then that cold air will suck heat away from your feet.
[gu8oxz0] (score 14, diepte 0) Fresh socks, wrap your feet in a woobie, ground pad.

Make sure the rest of your body is warm as well. Some people sleep naked, I prefer to put on additional layers.

You may go to bed hot, but in a couple of hours the ground sucks all that heat out of you.
[gu89xos] (score 13, diepte 0) It sounds stupid, but stuffing some sort of clothing item (shirts, pants, jacket, whatever) to the bottom of the bag somehow always helps me.
[gu93xyj] (score 12, diepte 2) Gonna lift up your shirt and put my feet on your tummy...
[gu8grjm] (score 10, diepte 1) Amen, sleep like a baby every time
[gu9bojy] (score 10, diepte 1) You guys have cots?
[gu8flc2] (score 9, diepte 0) Pour water all over them
[gu8xy00] (score 8, diepte 1) My woobie or yours
[gu8nr85] (score 8, diepte 0) Might try being the little spoon with battle buddy?
[gu93tko] (score 7, diepte 1) Mopp gear is a great insulator also
[gu82qev] (score 5, diepte 1) was going to say this. obligatory double up on socks but bags insulate and help keep dry etc. just be cautious of moisture gathering haha.
[gu8v9ho] (score 5, diepte 1) *In Powers Booths' voice*

All of that hate is going to burn you up, kid.
[guapmwf] (score 5, diepte 2) I never took the naked sleeping as being warmer. I took it as, if you sweat into your clothes you'll be in a world of shit in the morning.
[gu9hblu] (score 4, diepte 3) What's wrong bby, need a foot rub
[guakovp] (score 4, diepte 4) You know I’m never gonna turn down a foot massage from battle-boo.
[guakuj8] (score 4, diepte 5) Awwwwww, I love it when you romantic
[gu8bh7f] (score 4, diepte 0) Keep your feet dry.  Keep them covered (socks).  Also, keep them off of the sides of the bag.  If your feet are clean, pile up your uniform stuff at the bottom and out your feet in the middle of the pile.
[gu97orr] (score 4, diepte 0) Ask the psg to suck on your toes
[gu82hxw] (score 3, diepte 0) Wrap them in ziplock bags. Tie them up real good so no cold air hits it
[gu8y3hh] (score 3, diepte 2) https://i.imgur.com/uhGbVRs.gif
[gu8w8jw] (score 3, diepte 1) Plus one on that hat water bottle trick. I sadly learned this toward the end of my career. Europe can wreak havoc on a old guy with poor circulation. Anyways, I bought a hiking propane stove couple years back and it always found its way with me to the field for just that purpose, to boil water before going to bed.
[guac56j] (score 3, diepte 1) What first world country do people usually suffer from cold feet because their tent isn’t keeping them warm?
[guai5c6] (score 3, diepte 1) Is that because of the "You'll stay warmer if you sleep naked" myth?
[gu9cdhl] (score 3, diepte 0) Sweat is the killer generally, so keep em dry. If you wear socks to sleep change them before hand so the socks are dry, otherwise sockless is better. Also as some have said keeping your feet off the inside of the bag by using clothing etc works well.

Another pro tip from a 48yo 11b: when you set up your sleeping position crack two hand warmers and throw one towards the foot of your bag, and one in the middle, then go about your normal routine.

Hand warmers produce heat via an oxidation process (they eat oxygen) so closed up in the bag even if it’s hours before you get to hit the rack they will slowly build heat and won’t die.

Come back to a nice warm bag, and enjoy.

Obviously doesn’t scale as a solution for more than a week or so unless you want a good portion of your ruck to just be hand warmers..
[gu9s8g1] (score 3, diepte 0) You and your battle should sleep feet to face and just put your respective feet in each other's taints. Warm and totally not gay.
[gu9vx8w] (score 3, diepte 0) Boil water, pour it in a nalgene, wrap in a shirt, chuck it in the bottom of your sleeping bag

You can do down to about 15F in a summer bag like this. If you don't have a JetBoil get one, it's worth it.
[gua7foi] (score 3, diepte 1) I came to say this.  Water bottles work as well with a water cooker.  It won't work all night but will get you started out warm for the night.  Obviously also, fresh socks.
[guc9m3q] (score 3, diepte 2) Give it another try with a big 32oz bottle, that keeps me almost sweating for 8hrs in the snow.  
  
 Socks are the biggest part though, cotton will kill ya.
[gu9pvd6] (score 2, diepte 1) Bonus is that stuff is warm to put on in the morning.
[gu9a57h] (score 2, diepte 0) If you feet are cold, put on your fleece hat...  Yes, sleep with your hat on
[gu9gty2] (score 2, diepte 0) I have a pair of booties that I wear when I sleep (see link below).  It like having separate sleeping bags for your feet.  Since I’ve bought them my feet have yet to be cold, even down to -20 degrees. They are light and can compress down inside your ruck.  

https://www.wiggys.com/footwear/booties/
[gue4okv] (score 1, diepte 3) If someone had said that to me forever ago, that would have been awesome... because at least that makes sense.
[gu93wa1] (score 1, diepte 0) Get transferred to Polk
[gu9hozv] (score 1, diepte 0) Sleep?  Keep humping, just two more clicks to go.
[gu9j350] (score 1, diepte 0) I sleep without socks. But if it’s way too cold for that, you need something to trap the heat but allow your body temperature to turn the sleeping bag and tent into a convection oven
[gu9m2hs] (score 1, diepte 0) Cut them off.  Problem solved!
[gua2i2l] (score 1, diepte 0) put both feet under ur thighs like sitting cris cross style
[guadums] (score 1, diepte 0) Boiling water in a thermos under the sleep system.
[gual9ya] (score 1, diepte 0) Cross your legs and keep your feet together. Keeps the blood in your femoral arteries insulated together and warmer blood gets to your feet.
[guatyia] (score 1, diepte 0) Jet boil & canteen you don’t mind getting warped. Boil water, pour in canteen. Before bedding down, throw it in your sleep system; game changer imo.
[guazafa] (score 1, diepte 0) Take off your pants and push them to the bottom of.your bag around your feet, could also wrap your woobie around your feet.
[gubzkhp] (score 1, diepte 0) If you have a cot under the litefighter, put something underneath so the wind isn’t flowing and wicking away your heat
[gud6ggk] (score 1, diepte 0) Hand warmers
[gumis83] (score 1, diepte 0) Real talk, make sure you're prepping your gear and adding too. Make sure you're putting the sleep system together (bag inside of bag inside of bivey) and actually buttoning/zipping everything up. If the filling in your bag is starting to separate like any bag that has been used for a while, go to CIF, explain the item is defective and trade for a newer one. Go buy a couple woobies to add to the interior for extra warmth. Go invest in a better sleeping pad that will actually keep you off the ground and an extra tarp to throw under that as well. Lastly if it gets really bad you can use whatever clothing and gear you have to help line the bag. You can easily get down towards 10 degrees with that setup and keep yourself warm. And just remember that any investment in personal gear is still and investment you can use for camping later that will keep you comfortable.
[gu8kvxd] (score -20, diepte 0) first....world.......problems

=== THREAD 1azwlbf ===
SUBREDDIT: r/walking
DATUM: 2024-02-25  SCORE: 6  REACTIES: 44
TITEL: I'm on my second week of walking 10k+ steps and am looking for any advice on how to you people walk so much without your feet hurting or getting blisters?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ks42k37] (score 9, diepte 0) You need to slowly build up to it and also have the right footwear - which isn't necessarily going to be running shoes. 

You'll get blisters if shoes are too tight. Or too loose - there's a goldilocks point. The type of socks used also matters here.

However, you'll find that people doing lots of steps are still getting blisters et al - you just adjust to it! And as you do walking more, you'll find it takes longer for the effects to be taken.
[ks45n0z] (score 6, diepte 2) You just doubled your goal. This is too aggressive approach.

if you are over-weighted such aggressive goals will create a (too) high stress on your body. I would reduce steps goal to 9K. For weigh loss it should be enough to be active and proper diet. Pushing yourself to extra miles is not an effective way - it  is way easier to eat less calories than burn them via exercise. 

All, is imho.

TBH, I'm surprised how often shoes topic is raised here. Never though that this is a big issue for such a usual activity like walking.
[ks45q9m] (score 5, diepte 2) My current walking shoes are made by Berghaus; Explorer FT Active GTXs. With those I've found I can walk for long distances without issue - think 30k+ steps - with my normal socks. The important thing is a lack of shifting of my foot when walking - as its that which contributes to blisters. So in terms of socks, you can get socks which encourage your feet to slip around & thus cause blisters.

I was looking for new walking shoes recently & it was a pain to find some which fitted me properly - they'd either be too tight in some areas or too loose at the heel so they'd end up slipping.
[ks4p8ij] (score 4, diepte 0) Switch shoes every walk day.  That will help immeasurably.   I use 3 pairs I rotate.
[ks5s8uq] (score 4, diepte 0) I walked through the blisters. And the loss of toenails. 

I don’t recommend it though.
[ks48ze7] (score 3, diepte 4) My usual things to check are:

* If I raise my heel - as if I'm taking a step - can I feel any shifting around my foot?
* With my foot on the ground, if I push my foot forward does my foot shift or does the shoe start to?
* On a downward incline, are my toes hitting the front of the shoe?

If any of those are true then the is going to cause blisters; how fast depends on how bad the slippage is
[ks4dk9r] (score 3, diepte 4) Barefoot running shoes have been a helpful option in my shoe rotation, especially because of the slippage with many other shoes
[ks4791b] (score 3, diepte 2) I'd second the opinion that the jump to double steps is going to be a lot. A few years ago I was very sedentary & quite overweight. I started adding a small amount of walking to my day - making half my commute from work being walking, only \~2 miles or so. After a while I started to add in similar walking in the morning - a key thing there is that there's a good gap between the sets of walking. Over time, I added in longer walks at the weekend. And I found the distances I could cope with increased. I added in going to the gym, added cardio, etc.

At the same, I followed a strict diet, making sure I was in calorific deficit with low carb intake. There's an old saying that 80% of a body is made in the kitchen.

For me, doing exercise means I have more calories to play with for eating food! Plus I find that walking acts like a type of moving meditation. Its mentally relaxing for me. Well, except when I'm walking through the parts of my city which are packed with tourists!
[ks4bhl3] (score 3, diepte 2) Invest in decent socks and get well fitted shoes. I do still get blisters but usually only after about 40k steps. When I wore regular socks I used to get them much more often. Check out Wrightsocks double layered socks as an example - but there's a ton of similar brands.

10k steps should not normally result in blisters - it means your foot is getting more friction than it should. This could be the way you walk but could also be your socks/shoes. The latter things are easier to modify so you can start there.
[ks4jztv] (score 3, diepte 0) Instead, I would increase my usual step amount by 1-2k a week until i got to 10k.
[ks4rvrr] (score 3, diepte 0) Good shoes, Brooks makes great shoes…
[ks526an] (score 3, diepte 4) Trying to hit the 5,000,000 mark this year, should hit the first million the first week of March.
[ks40s46] (score 2, diepte 0) Not sure about others, but it could make sense to start from simpler goals.

Is there any exact reason for 10k+ daily target?
[ks462ch] (score 2, diepte 3 OP) I have no issues sticking to eat and ive lost 40 pounds in past 3 months this month alone I lost 10 pounds so far I understand what your saying but it's not an issue I'm doing I just was wondering if there any way to treat or prevent the blisters on my feet
[ks4df2p] (score 2, diepte 4) sure!
[kt2b960] (score 2, diepte 4) As a stopgap, try lace locking for the heel.  Those two holes that are close together are for that exact thing.
[ks48dl9] (score 2, diepte 3 OP) I'm also on a calorie deficit and working out at the gym 6 days a week doing a 3 day split
[ks49ilf] (score 2, diepte 4) Cool! From experience, patience is the key - unfortunately there aren't any quick fixes here. Aim for a max of 1-2lb weight loss a week - so long as you're consistent, that'll add up. Did for me!

For cardio I prefer using an ellipitcal / crosstrainer - I can use it to push my heart rate in a way walking doesn't. Plus it means my joints - especially my knees - won't hate me, which they would if I tried running
[ks49v6e] (score 2, diepte 5 OP) Gotcha I was really big nearly 300 and have been eating alot of protein nearly 150 everyday and I've lost nearly 40 pounds in 3 months as I'm currently at 261 at 5'11 I'm sure I'll slow down soon thanks for the advice it really helps
[ks4bup0] (score 2, diepte 6) Go you! That's great!

From reading around, its reasonable to aim for \~1g protein per pound of bodyweight. I'm currently at \~170lb & try to get 170g-200g of protein a day, which may seem like a lot, but isn't that bad... although I eat a lot of chicken! I keep keep carbs below 200g /day which means I need to eat a lot of fat as well - which isn't bad if its from good sources, so lots of nuts, avocado, etc. When I do this I keep my saturated fats below 30g as well.

Thus my normal breakfast is porridge. Made with 60g porridge oats, 100g chopped up chicken breast, 10g unsweetened peanut butter, 10g maple syrup & 250ml unsweetend almond milk.
[ks4fw8p] (score 2, diepte 0) I always use double-shelled socks. Never have / never had a problem
[ks4knx0] (score 2, diepte 1 OP) Never heard of that but will check it out
[ks4m1vb] (score 2, diepte 2) 3 months is a lot of time to get used to that amount. Adding 4k all at once would be a lot for any feet. As for blister prevention, I apply moleskin on any spots that rub together or that my shoe rubs.
[ks50me5] (score 2, diepte 2) I have Nike running shoes, I walk 14k steps average daily in them.
[ks58e4r] (score 2, diepte 0) I am not walking 10k steps right now but 2 years ago I did every day for several months. I got a lot of blisters. my strategy is 

1) don't pop the blister, ESPECIALLY on the first day! If you must  pop it, wait a couple of days. it will hurt a lot less. 

2) change footwear once you get a blister to something that does't rub the same spot and keep wearing that until blister is healed.

3) if all of your footwear rubs the blister still, put a bandaid on it. There are new bandaids that kind of become their own blisters and those work really well. moleskin also works well. 

4) if all else fails, take a break until blisters heal. your feet will be tougher and you won't get the same blister again.
[ks5shqb] (score 2, diepte 1 OP) Damn I might have to stop for a few days then bc im walking through blisters and my feet only hurt afterwards
[ks8pzx9] (score 2, diepte 0) Leukotape!  I bought some Hoka Clifton 8s (9s?) first week of February and also started my walking journey and they killed me with blisters the first week, around my heels mostly.  I used Leukotape a lot the first week or two while breaking them in and also had to adjust sock thickness.  I also bought a bunch of Balega non-blister socks with my Hokas, two weeks in no issues.  It was rough the first two weeks with blisters but the tape helped and as others mentioned, it's just part of walking sometimes, I walked through the pain.  Don't pop the blisters or let the skin rub off around that area, it only delays recovery as I found out with my first one lol.

I can now do 20k steps a day, no blisters, you'll get there.
[ks8yxxk] (score 2, diepte 0) Take shorter walks, walk more frequently for less time
[ks8z6r7] (score 2, diepte 1) You’ll eventually develop calluses and then you can walk as long as you want
[ks4190h] (score 1, diepte 1 OP) For weight loss to increase my metabolism I did 6k steps every day for 3 months and 2 weeks ago I felt like I can do more so I increased my step goal to a minimum of 10k I use running shoes that are pretty comfortable like hoka, oncloud, and altra but after increasing my steps to 10k I noticed my further hurt more and I get two big blisters on my feet
[ks4dkj0] (score 1, diepte 5 OP) Thank you
[lkgtlob] (score 1, diepte 6) Fuck you cunt, you're a piece of shit narcissistic bitch who is posting his disgusting fat body and ugly penis all over reddit with the intent to break up marriages. Nobody will want you, fucking commit suicide bitch  
ugly fat nasty dick pedophil eworthlss loser
[ks4hgqo] (score 1, diepte 3) Hear you on the shoes (and wise perspective, for the long haul 👍). Maybe it has to do with our position when we walk. It’s a lot against gravity, especially if more sedentary as a culture these days. But imagine, with different shoes, we’re using different muscles and that pain travels all kinds of ways. (I have to rotate shoes sometimes, with joint disorder, but use largely barefoot.) This book RETHINK POSITION has some body position suggestions that might be relevant for folks. It’s either form or, as likely and also, the overexertion folks on every sub out there are doing in the Januaryness spiral of this time of new year.
[n7796zk] (score 1, diepte 3) tats a useless response, and unless youve walked 10K plus on the regular, ignorant as well. yes walking is usal but some of us struggle with foot pain and rubbing etc when we walk 5km plus. it's a big deal as it kinda ruins your day but my dog loves long walks and id like to do more.
[ks7aixx] (score 1, diepte 1) Marketing for podometers, Japanese marketing in that case. For Japanese 10 000 is a round number, they say "one man".  
Japanese people, especially older Japanese, are avid walkers and hikers.
[ks42zvt] (score 1, diepte 1 OP) I've been doing 6k steps every day for 3 months and decided to increase my steps to 10k+ 2 weeks ago and I use proper running shoes like hokas, oncloud, and altra but I ise regular socks idk if there are special socks I might to be wearing yes I do find my shoes are a bit loose around my ankles
[ks46bh5] (score 1, diepte 3 OP) That might be what's happening to me because I find my altra shoes are a bit too loose around my ankle
[ks4cq1q] (score 1, diepte 7 OP) That's awesome
[n76389b] (score 1, diepte 6) protein is dirty fule and gonna genetate ammonia and other fat  matabolites. all you'redoing is dehydrating your fatm and attracting cardiovacular disease and cancrrs.
[n7632l6] (score 1, diepte 4) juicing, celery juice, followed by a carrot and parsley, thern an apple and orange w/o ginger helped cut my snacking dramatically, and I just keep getting better. healthy lunch and dinner with garlic anf ginger tofu on a small bed of rice with avocado, tomato, capscium, cucumber salad is delicious and will help you drop those kilos.
[ks4derh] (score 1, diepte 2) SmartWool socks ;) Walking city Walker here and they’ve been a helpful option to have and last a long long long time
[ks45m0m] (score 1, diepte 0) Get better shoes
[ks45p78] (score 1, diepte 1 OP) I use proper running shoes my current pair are altra
[n777wlk] (score 1, diepte 1) Iwore some slippers in sligghtly too big shoes; they'relike moccasins without the bottom bit.. did the trick.. but what about 2 pairs of socks?
[ks4kt1j] (score 1, diepte 1 OP) Well I did 6k steps everyday for 3 months
[ks4uh4d] (score 1, diepte 1 OP) I'll give it a try
[ks4ul3e] (score 1, diepte 1 OP) Well I good walking/running shoes I have a pair of oncloud, hoka, and altra
[ks50tli] (score 1, diepte 3 OP) Crazy
[ks52mw5] (score 1, diepte 5 OP) Awesome that's nuts
[ks6j4yf] (score 1, diepte 0) I had the same issue not long ago, I bought some thicker socks and tied my shoes super tight, after that no problems
[ks8qadr] (score 1, diepte 1 OP) I learned I have friction blisters 😭
[kyvwigs] (score 1, diepte 0) you get used to it and your body adapts. I gmaverage 25 to 30k a day and feel fine now
[msgphar] (score 1, diepte 0) no blisters but callouses. Used to walk 10k steps a day around the house barefoot  and then i switched to flip flops which made things worst. I now wear shoes
[n763kj3] (score 0, diepte 7) that;s a very dangerous ;level of protein. your kidneys can't deal  with more than 30-35 grams of protein and excess will be stored as fat, and you'rejust dehydrating your fat and gonna get wrinkles and bad health complications, sooner or later. likely sooner. chicken is 20% fat as well. be kind to you and the planet go to whole food protein. even be careful with creatine levels in beans if you chug too many of those.
[n762r1e] (score 0, diepte 3) if you were sacrificing igh wquality carbs you could be a tofi. it'd not all carbs which are bad but refined carbs. think of your hrealth.

=== THREAD 1hayubp ===
SUBREDDIT: r/belgium
DATUM: 2024-12-10  SCORE: 56  REACTIES: 44
TITEL: Weet iemand hoe ik tegen mijn Waalse collega zeg dat de baas "met onze voeten speelt". "Jouer avec nos pieds" werkt niet.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m1c9emy] (score 144, diepte 0) Le chef nous prend pour des pannenkoeken
[m1casu5] (score 57, diepte 0) "Jouer avec nos pieds" werkt wel in het Frans (niet in "Frans-Frans" uit Parijs, maar wel in België).

Alternatief: "jouer avec nos couilles" (heel grof).
[m1c9j6g] (score 55, diepte 0) Tu veux lui dire en français?
J’ai l’impression que “il joue avec nos pieds“ fonctionne. Ça veut bien dire jouer avec nos nerfs on bien d’accord?
[m1c9o2f] (score 34, diepte 0) Le chef nous prend pour des idiots.
[m1cp2i4] (score 33, diepte 0) Van beleefd naar grof

"Il n'est pas sérieux"

"Il se moque un peu de nous"

"Il se fout de nous"

"Il se fout de nos gueules"

"Il joue avec nos couilles"
[m1c9l4w] (score 26, diepte 0) Is het handgebaar niet universeel? 

2 onzichtbare ballen in uw handen houden en dan afwisselend links en rechts omhoog en naar beneden doen?
[m1c9hah] (score 23, diepte 0) Il joue avec nos couilles.
[m1cachp] (score 21, diepte 0) sommige dingen werken niet in het Frans (pun intended)

hoe vaak ik al heb gezegd, in het Frans, dat er haar op mijn Frans staat maar in Wallonië heeft dat spreekwoord 0,0 betekenis.
[m1clxs1] (score 19, diepte 1) "se fout de nous" alors, car en effet "jour avec nos pieds" est du français correct
[m1cd1km] (score 19, diepte 0) I don’t know which part of Wallonia you are facing this problem.

I was raised in Hainaut/Brabant Wallon and migrated to Namur. It was always a valid saying in French everywhere I’ve been.
[m1c9qmz] (score 16, diepte 1) Ce sera des saucisses.
[m1cdoxh] (score 13, diepte 1) Nee tis eerder il casse les couilles. Kan mss wa verkeerd geschreven zijn.
[m1c9axy] (score 12, diepte 0) Il sen foutte de nos geulle
[m1cas0a] (score 12, diepte 2) 'Fijne Taartdag'
[m1cei4x] (score 12, diepte 0) Il rammelt avec notre kloten
[m1ca1gq] (score 11, diepte 1) Oui
[m1cb9bi] (score 10, diepte 2) Ca me sera saucisse !
[m1cb1t7] (score 9, diepte 1) da kan ook weergeven da ge een beslissing aant wikken en wegen zijt
[m1fhown] (score 9, diepte 1) Alternativement: 'Le boss nous encule à sec.'👍
[m1ccyyg] (score 7, diepte 0) Hahaha.  "Jouer avec nos pieds" is the right one.

But they are acting dumb and "jouer-ing avec votre pieds.

/s trust me bro
[m1eipcn] (score 7, diepte 2) Il nous prend pour des cons ou qoui
[m1cets5] (score 6, diepte 2) Ik was een grapje aan het maken. Il nous casse les couilles is zoals in het Engels 'busting my balls' gezegd wordt..
[m1c9ynj] (score 5, diepte 1) "Il se fout de nos/notre gueule", zou correcter zijn
[m1c9sn0] (score 3, diepte 1) Il s'en fout de nos gueules.
[m1d60vy] (score 3, diepte 2 OP) Is dat niet eerder "Het hangt m'n voeten uit"?
[m1djsv9] (score 3, diepte 2) Il me casse les couilles is: hij hangt men kloten uit (hij werkt op mijn zenuwen). Das nog iets anders.
[m1ceeth] (score 3, diepte 0) Jouer avec nos pieds is anders wel degelijk een uitdrukking. En anders probeer je eens "il nous prend pour des couillons"
[m1d6764] (score 3, diepte 1 OP) Danku!
[m1cg62e] (score 2, diepte 3) Ja op zich wel, maar komt het dichtst bij ze spelen er mee. Ie is lastig, ie rammelt er mee.
[m1cbafn] (score 2, diepte 2) Ja maar dan doe je toch platte handen? Geen ballen?
[m1cd5on] (score 2, diepte 3) zelfs met geronde handen. Alhoewel een enkele geronde hand wel u gebaar overbrengt
[m1cssr0] (score 2, diepte 1) In Liège I’ve heard it as well
[m1cdepw] (score 2, diepte 0) "Jouer avec nos couilles"eens proberen misschien?
[m1cn5yr] (score 2, diepte 0) Faire marcher quelqu'un is de uitdrukking
[m1d9f33] (score 2, diepte 0) "Il joue avec nos pieds" zeggen Walen ook hoor.
[m1dfcxn] (score 2, diepte 1 OP) Alors, je pense qu'il joue avec mes pieds
[m1cf480] (score 1, diepte 4) Ja maar voor de weegschaal gaat ge uw handen wat naast u plaatsen. Voor de ballen hou je die mooi voor uw en dichter bij elkaar
[m1jvn6u] (score 1, diepte 2) Il est cinglé çe connard
[m1k8iw4] (score 1, diepte 1) Oesje is dat grof ? 'k gebruik dat iedere dag. Zelfs in bijzijn van klanten.
[m1o2biz] (score 1, diepte 1) goh jouer avec nos couilles wordt echt wel heel vaak gezegd. Beetje de tijdsgeest zeker. Vroeger werd "putain" ook als iets ongeloofelijk grof ervaren. tegenwoordig: "putain putain !"
[m1ccst5] (score 0, diepte 0) lespes du patat
[m1fu7hv] (score 0, diepte 1) Bijna iets voor r/BELGICA
[m1ecnau] (score 0, diepte 0) Il joue avec nos couilles a cousin
[m1fxaw5] (score 0, diepte 0) Le chef nous prend pour des cons / le chef se fout de nos gueules
[m1ccxle] (score -5, diepte 0) "leer nederlands"

=== THREAD s65smv ===
SUBREDDIT: r/RunningShoeGeeks
DATUM: 2022-01-17  SCORE: 6  REACTIES: 44
TITEL: I hate running because everything hurts. Maybe I have the wrong shoes? Please help me love running with the right pair!
POST (source_id=post):
Hey geeks,

Fellow running geek here.

I'm a 40 year old male.  5'8" / 173cm.  145lb / 66kg.

I'm a bit duck footed in that my feet point a bit outward when I walk.

I run 10 km's twice a week in hot, humid, tropical weather in South East Asia during the evenings.  I run the 10km in just under 1 hour.

I absolutely HATE running because I always get painful blisters on the outside side of my big toes, and pain in my neck, shoulder, and back.  So much so that I call it a "torture run" every time I go running and it's not pleasant or pleasurable at all as I'm in pain for most the time, but I do it anyway to stay fit.

I've been running with **[Men's Nike Air VaporMax 2020 Flyknit size US 9.5](https://www.epapoutsia.gr/media/catalog/product/cache/image/650x650/0/0/0000207982802_01_rz.jpg)**.

Recently, I started thinking that maybe I have the wrong shoes and the blisters I get are making me overcompensate while running to minimize the pain which might be killing my form and leading to the neck, shoulder, and back pain while running.  

So I followed this shoe size to a tee (including using socks, subtracting 0.5cm, etc.):

http://www.sizecharter.com/clothing-fit-and-measurement/understanding-shoe-sizing


And my final measurements following all their guidelines is: **26.5cm x 10cm**

This seems to most closely equate to an alphanumeric size of: **9.5D**

However, a few days ago I bought **Nike ZoomX Vaporfly Next% 2 Men's Road Racing US 9.5 shoes** and they were way too tight and felt too small despite supposedly being the correct size for my feet.  Now I'm really confused!

I had also tried going to the local Nike store to get my foot measured and recommendations, but they don't do that and were completely useless, which is why I'm reaching out to you guys.

**Money is no object, so what would be the best shoes for my situation?**

I would love to love running!  Thanks!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ht1mpm5] (score 15, diepte 0) You could get new shoes but reading your post it really sounds like you need to work on your posture and correcting muscle imbalances to be able to run pain free rather than just get new shoes. Saying that though, the blisters can be caused by shoes that are too narrow but also shoes that are too big and allow your feet to slide around too much. Blisters on the inside of your toe are also likely to point to perhaps some excessive overpronation (overpronation by itself is not bad but excessive amounts can lead to injuries and/or blistering). That can be helped by doing exercises to strengthen your ankles/feet/glutes and hips which it sounds like you could benefit from anyway given you said you are "duck footed" which usually stems from hip/glute weakness/tightness. If money is no object then I would highly recommend seeing a podiatrist and/or physio who specialise in running and could assess your running form and give you exercises to help. That would 100% be a better use of money 😊.
[ht1n9zg] (score 11, diepte 0) The Vaporflys are absolutely not a training shoe. They are engineered for fast races and are not known to be in any way supportive or conducive to casual running or general fitness running. They are also quite narrow. These are definitely the wrong shoes for you. 

I always buy running shoes that are a size above my casual shoe size and usually they have about a thumb’s width of room between my toe and the end of the shoe. 

I’ll let everyone else throw you some shoe recommendations, but a steer clear of racing shoes. Look for something labelled as a ‘daily trainer’ and look for wide sizes or at least shoes with a wider toe box. Try looking into the brands Topo and Altra if you’re particularly wide between the toes. 

Good luck!
[ht1mjye] (score 10, diepte 0) Nike are generally narrow especially the mid foot in the Vaporfly. If you are a normal width you may need to go half a size up to get a good fit. 

Sadly running shoes are not consistent throughout brands and each style can vary.

The Air Vapormax is a lifestyle shoe and not for running.

Have you considered other brands like ASICS or Brooks that offer more forgiving fits?
[ht1nvw0] (score 6, diepte 2) The Brooks Ghost or Adrenaline is great for a beginner.

ASICS Nimbus Lite or Gel Nimbus are also solid.
[ht213pv] (score 6, diepte 4) vapormax isn’t a proper running shoe and is pretty normal that you are getting blisters, there is no lockup, your foot must be sliding and rubbing everywhere.

So any running shoe will help you and definitely running won’t be a nightmare. Just look for the proper size and a good heel lookup.

Rebels v2, novablast 2, Clifton 8 I.e. are good responsive versatile and enjoyable everyday shoe. If you need more cushion triumph 19, 1080v11 or invincible are good options too. IMO
[ht212w8] (score 6, diepte 0) Somebody has already probably said this, so if so, disregard this.


Do you live in a large-ish metropolitan area? If so, find a sports science center (most major universities will have one). It not, find a decent running coach. If neither of those work, a physio therapist who's hobby is running. Show them how you run. Listen to their suggestions in form (and shoes). Accept this will be a slow process as you develop form and strength. 



We are about the same age, but I was much larger than you when I first tried running. About 8 years ago, I tried running to lose weight and literally destroyed the meniscus in my left knee. At this point, my only options are to remove it (no pain, but I'm basically signing up for a knee replacement) or run with pain. I took the later, for now. It took me 5 years of weight training to strengthen and weight loss to get to the point where I could run again without pain. Get professional help now to avoid discomfort or injury down the road. 



There's tons of amazing shoes or there, but they aren't magic. I still periodically with with trainers or physio therapists. I'm not amazing, and probably never will be, but I'm in the top 25% of the few events I've entered, and I can actually enjoy running. 


Good luck!!!!
[ht1z98j] (score 4, diepte 1 OP) > The Vaporflys are absolutely not a training shoe.

That explains so much!

Thanks for the tips!
[ht1leq6] (score 3, diepte 0) You are my size, run with my speed, and run in my climate. I use Pegasus 37 and altra torin 5. The Pegasus are super comfy with 10 drop and the torins are also very comfy despite the 0 drop. They may seem an odd combo but I love them. I use the Pegasus for easier runs or when I’m feeling lazy and the torins for when I want to go fast or am in generally a good mood. Both are  9.5 and both fit perfectly; the Pegasus have a bit of a narrow toe box but it’s perfect after using. Good luck. :)
[ht21q2d] (score 3, diepte 4) This? https://www.epapoutsia.gr/media/catalog/product/cache/image/650x650/0/0/0000207982802_01_rz.jpg
[ht2l40m] (score 3, diepte 6) And you do sub 1hr 10k on that?  Just wait til you have something that is actually build for running.
[ht1yyc3] (score 3, diepte 0) If money is no object then start going to a physical therapist, your upper body issues need to be corrected for your overall health
[ht1nk3o] (score 2, diepte 1 OP) I'll consider ANY shoes for my situation!

I've literally had to stop running because of the blisters and other pain, so I'm desperate to find a new shoe that solves all those issues so I can start running again!

Any particular model from those brands?
[ht3qmfn] (score 2, diepte 3) Glycerin too no? Stability vs No stability
[ht238nc] (score 2, diepte 1 OP) > Do you live in a large-ish metropolitan area? 

Unfortunately I do not.  The local Nike store won't even measure my feet!

I'm glad to hear your efforts have led you to actually enjoy running!  I would kill for that feeling!  I'm hoping it's just the shoes in case because of the blisters, but if I get shoes that don't cause blisters and still get the other pains, then I won't have a choice but to find a physio that can help me fix the other issues like you mentioned.
[ht3vvvi] (score 2, diepte 2) Bummer! I don't really trust running store staff, and I really wouldn't put stock in what staff at a more general store, like a Nike store, would tell you anyway, even for something as simple as measuring your foot. It's not that I think that they are malicious (although I'm sure they are trying to sell you something), but they just don't have the breadth of experience to really help you. Even a local coach may help with form/strength issues and recommendations.
[ht3bwdp] (score 2, diepte 0) VaporMax is a nice looking shoe but poor for running. Anything would be a step up from those. Try ASICS they make a nice wide shoe. VaporMax went for $180 when I got my pair in white. So, if you are in the ball park for a similarly priced shoe go for a pair of the new nimbus 24 or nimbus lite. Might help with some of that neck pain. They are very well cushioned shoes with great energy return and are suitable as daily trainers.
[ht1z47s] (score 1, diepte 1 OP) Awesome, so you're like me!  The Nike online store says the Pegasus 37 are "sold out" and when I search for it I actually get the Pegasus 38.  Is that the new version of yours?

I'm not familiar with the Altra brand, so I'll check those out.

With both shoes, are you getting the correct size, or a bit bigger?  What about width, do you get the normal ones or do they have a wider version you get?

Thanks!
[ht256co] (score 1, diepte 2) I get the normal 9.5s. The 37s are the slightly older version and I’ve never even worn the 38s yet. The torins are new. The Pegasus are a bit on the thin side but there is no problem and the torins are a bit on the wide side, but again no issue. Both are very comfy and great and worth the investment.
[ht2xus1] (score 1, diepte 3 OP) Sounds good, thanks!  And to be clear, you are a 9.5**D** right?  Just want to make sure the width is right because I think that's what's causing me blisters!

Between the Pegasus and the Torins, if you had to pick one, which one would you pick?
[hu4nw0q] (score 1, diepte 3 OP) So I ended up getting the Nike Air Zoom Pegasus 38 FlyEase (DA6674-001) in US 9.5 and they are way too tight almost like they are at least 1 entire size too small.

I went with the FlyEase version because I hate it when my shoelaces come undone during a run.

Before buying these online, I went to the local Nike shop and tried a Pegasus 38 US 9.5 and it fit fine, but they didn't have this model so I couldn't try it beforehand.

I'm at a loss.  I was extremely precise with my foot measurements, so I am definitely a US 9.5 based on my exact measurements, so how can this shoe feel so damn tight despite being my exact size (and considering the regular Pegasus 38's in my size felt fine)?

What do you think I should do?  I'm a 9.5D.
[hu4wt51] (score 1, diepte 4) No idea, but this is why I never buy shoes online, too risky. I thought my Pegasus were too tight as I said but after using them they really weren’t. Are you sure they’re too tight and not simply need getting used to? Maybe you can exchange? I’m also 9.5 male and my torins and 37s are both regular 9.5 and fit fine, not sure if I have any useful advice outside of that, sorry.
[ht5l0h4] (score 1, diepte 4) Yes, I seem to have mixed them up. Glycerin is the 10mm drop version of the Ghost.
[ht1ypac] (score 1, diepte 1 OP) Could very well be, but first I want to see if the shoe fixes it because the blisters I get hurt like hell on every run and I have a feeling I'm adjusting my run to feel them less which is throwing me out of balance.  If I get a new shoe and I still get the other pains with no blister pain, then I'll definitely have to see a doc!  Thanks!
[ht1ztg8] (score 1, diepte 2) Vapormax or vaporfly?
[ht20896] (score 1, diepte 3 OP) > Vapormax or vaporfly?

I've been using the Men's Nike Air VaporMax 2020 Flyknit size US 9.5 which has been causing the blisters.
[ht22jar] (score 1, diepte 5 OP) Yes!
[ht2whpu] (score 1, diepte 7 OP) Damn, your comment got me excited!  Can a better shoe make that much of a difference in time?  I just want the blisters to stop!
[ht4a1cl] (score 1, diepte 8) You are gonna be able to run more frequently, longer, happier and why not faster. Beside shoes you need to get running socks too, something not cotton without noticeable sewings, don’t t get any sports brand bulk coz they suck. Actually blisters are normally more related to bad socks than to shoes.

No need to spend a lot of money, just go to a running shoe and let them help you with the sizing,  in case you can’t find one or you don’t trust them post a picture here and somebody will help you.

Honestly, this sub changed my running life, also broke my budget but that’s a different story xd
[ht2uml2] (score 1, diepte 0) Asics kayano, brooks ghost or glycerin, etc.

Nike epic react flyknit 2 should give you the lightness you want.
[ht4s521] (score 1, diepte 1) Which Asics shoes have wide version?
[ht3jb8q] (score 1, diepte 0) I'd pick something from Saucony or Hoka.
[ht520hg] (score 1, diepte 1 OP) I wear generic sports socks.  Which specific sock models do you recommend for 10km runs?
[ht3og53] (score 1, diepte 0) I’d just buy some Nike Pegasus 37s or 38s. They should work just fine for what you’re doing. Other options are Brooks Ghost 13 (or whatever the newest one is now), Hoka Clifton 8, Asics Novablast 2 for a super cushiony ride (I wouldn’t recommend because of the duck feet and muscle imbalance)
[hu4nq7b] (score 1, diepte 1 OP) So I ended up getting the Nike Air Zoom Pegasus 38 FlyEase (DA6674-001) in US 9.5 and they are way too tight almost like they are at least 1 entire size too small.

I went with the FlyEase version because I hate it when my shoelaces come undone during a run.

Before buying these online, I went to the local Nike shop and tried a Pegasus 38 US 9.5 and it fit fine, but they didn't have this model so I couldn't try it beforehand.

I'm at a loss.  I was extremely precise with my foot measurements, so I am definitely a US 9.5 based on my exact measurements, so how can this shoe feel so damn tight despite being my exact size?

What do you think I should do?  I'm a 9.5D.
[ht3r9ha] (score 1, diepte 0) If you have a local running shoe store (and I don’t mean the ones only selling big brand ones Nike Adidas etc), I would start there. They could help explain the different types of running shoes, have you run on a treadmill and see what your gait looks like, etc. With that said, like others mentioned if you are only going with shoe changes and are limited to your local Nike store, try Nike Pegasus (any number), Nike Vomero, Nike Invincible. The good thing about Nike is their return policy. Not sure where you’re located but in the USA they allow for returns for any reasons for 60 days even if used - do you could order a couple sizes 9, 9.5, 10 and different models to try out.
[hu4nxdt] (score 1, diepte 1 OP) So I ended up getting the Nike Air Zoom Pegasus 38 FlyEase (DA6674-001) in US 9.5 and they are way too tight almost like they are at least 1 entire size too small.

I went with the FlyEase version because I hate it when my shoelaces come undone during a run.

Before buying these online, I went to the local Nike shop and tried a Pegasus 38 US 9.5 and it fit fine, but they didn't have this model so I couldn't try it beforehand.

I'm at a loss.  I was extremely precise with my foot measurements, so I am definitely a US 9.5 based on my exact measurements, so how can this shoe feel so damn tight despite being my exact size (and considering the regular Pegasus 38's in my size felt fine)?

What do you think I should do?  I'm a 9.5D.
[hu5jvv1] (score 1, diepte 2) Different models like the fly ease version for differently - I would purchase online the exact models you tried on which fit well.
[ht3xrrh] (score 1, diepte 0) Remember shoe sizing varies from model to model. If you are at the running store, try on a few sizes. And make sure to leave between half to a full thumbs width at the front of the shoe.
[ht55y4y] (score 1, diepte 0) Shoes sound too narrow.  Shoe brands that tend NOT to run narrow: Saucony, New Balance, Altra.

Also, it is generally accepted that you are wearing the correct length shoe if you can fit the width of your thumbnail between the end of your longest toe and the end of your shoe.

I might also recommend doing some rowing or deltoid workouts in the gym if you're not already.  Working those muscles out seems to improve my posture without me even being conscious of it.
[ht5h1ul] (score 1, diepte 0) All the post seem like good advice, I liked the Asics Noosa TRI 13 for me, new balance also has wide shoes, the 1080 v11 seems good or the more v3
[ht5o53i] (score 1, diepte 0) U could also try UA Hovr Infinite 3, or Reebok floadride forever 3

Over the past few years, I've found UA hovr Runners and Reebok Floatrides runners to be my go to jack of all trade shoes, they r not the best at anything but i could use them for pretty much everything, run/gym/workout/daily wear.  They are pretty durable and get the job done without me going overboard on a pair dedicated runner from Nike, Hoka, NB,  Asics or Brooks.  I do own a pair of Nike epic react, it does feel great when i run with it, but lately i noticed that more often then not, i just slip my foot into the UA or Reebok and go go go. 

Also, Nike runners traditionally are more narrow then a lot of other shoes, and more often then not might you need to size up 1/2 a size to get a better fit.

Edit: If money is no object, you could start by trying other brands beside Nike for runners.  Different brands got different type of cushioning mid foam, some might feel similar, but they all got a different feel to them.   Just give them all a go and spin til you find one you really like.  Reebok got its floadride, Saucony got its everrun and pwrrun+, adidas got boost, 4D and lightstrike pro,  Newbalance got fuelcell and freshfoam,  Asics got its Flytefoam and gel, UA got its Hovr, and flow,  Diadora got blueshield, brooks got DNA, Nike got React, ZoomX, Zoom...  Well the list goes on,  If you get a chance, go hit up several bigger chain sportwear stores and try them all. 

&#x200B;

Vapormax is not a running shoe, it's a lifestyle shoe daily wear shoe.

Nike ZoomX Vaporfly Next% 2 is more of a race day shoe.

You are pretty much on both end of the extreme, from not a non-running shoe to an overkill for a daily beater runner.
[ht5q9co] (score 1, diepte 0) While I did not measure my feet like you did: I feel I’m having similar issues. Tried Altra, as they are supposed to have a wide toe box. - most terrible thing I’ve ever tried. 

Then I switched to New Balance FuelCell TC. Those have generally been great, have no pain in them. They are also a carbon plated shoe. I don’t quite get if you got Vaporflys or Vapormax now. Those Vaporflys are also carbon plated shoes. For me, I believe the carbon plate helped, as it reduces stress on the midfoot. The feet are having a lot less internal movements with those carbon plated shoes, as they are more stiff and twist less. I saw some people who were recovering from injuries on YouTube turning to carbon plated shoes for the exact same reason. 

So if you are very sensitive regarding to foot pain, trying those carbon plated shoes would be a recommendation. Now you have Vaporfly‘s(?), they are quite racy of course. And Nike tends to be narrow. So the New Balance TC are a bit wider, I also heard that the asics Metaspeed is quite a bit wider. See if you can order those with a good return policy somewhere so you can test them out on a run.
(2 reacties met lagere score weggelaten)

