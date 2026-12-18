# Label-batch batch_0314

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
Schrijf het resultaat naar `batch_0314.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 92ggba, 1wjrnrg, vs9jos, 1ldrgn4).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 92ggba ===
SUBREDDIT: r/AskDocs
DATUM: 2018-07-27  SCORE: 1  REACTIES: 0
TITEL: Few different things
POST (source_id=post):
23 year old white male, 5'8, 205.

1st: Every once in a while a very sudden tense feeling in my chest mainly on left side. Sometimes increasing "pressure" every breath. If you just inhale deeply there is almost a pop and it goes away. This has happened throughout my life, more often as a kid and maybe once every 6 months or less now. Through all my googling when i freak out afterwards the only thing i could find was precordial catch syndrome. 

2nd: Every once in a while a sudden change in hearing in my left ear. Noise gets muffled from that side and a slight ringing starts, lasts maybe 15 to 25 seconds and goes away. Only left ear. Happens often maybe a few times a month. Only thing i can think of is some kind of pressure change in the sinuses but i dont experience it for elevation change aka "ears popping". Its a little different.

3rd: When i wake up in the morning my left foot feels very "tight" and kinda painful, "limp" around maybe 15 to 20 minutes and then it calms down, centralized right in front of the heel. Ice baths every once in a while and rolling feet on lacrosse balls help alot. I am on my feet anywhere from 40 to 70 hours per week exclusively standing almost all day.
Googling leads to plantar fasciitis and am considering a sleeve or sock from copper compression to help.

4th: Slight swelling on tip of penis after masturbating, mainly just inside the "opening". No change in duration or intensity or how many times. Only thing im thinking might have an effect is losing weight and the skin stretching more putting undue stress out there. No pain or numbness or anything to scream at me there is a problem. Am a virgin so it shouldnt be an std... Increase in exposure to damp environment as I have been working at a greenhouse and its hot as balls.  Will probably be going to the doctor soon for this one as it makes me the most uncomfortable.

Anyway those are my ailments at the moment let me know what you think. Thanks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):

=== THREAD 1wjrnrg ===
SUBREDDIT: r/skeptic
DATUM: 2026-09-18  SCORE: 462  REACTIES: 160
TITEL: Nobody Is Poisoning You From 35,000 Feet
POST (source_id=post):
Chemtrails aren't real. What people are seeing are contrails — ice clouds formed by aircraft, nothing more sinister than physics. According to NASA, contrails, “are a type of ice cloud, formed by aircraft as water vapor condenses around small dust particles, which provide the vapor with sufficient energy to freeze.”

Chemtrails is the theory that the government is secretly poisoning the population from the sky. The Secretary of Health and Human Services — not a fringe blogger, the actual head of the agency responsible for public health — just announced he's looking into it, claiming his department was, "looking at chemtrails and the impact of emissions from aircraft and those potential impacts on health."

The research is abundantly clear:

>There have been revelations over the decades of governments undertaking in secret without the informed consent of the population. It is reasonable that ordinary citizens should want questions answered concerning health, climate change, and pollution. While we understand that many of the fears underlying SLAP theories may be legitimate, the evidence as evaluated here does not point to a secret atmospheric spraying program.

Every piece of evidence points to it being an ordinary phenomenon. Contrails genuinely do warm the planet, in a small but measurable way, and that's settled science with ongoing refinement of the exact number. Again, it has nothing to do with human health or that the government is trying to poison the people.

Who will pay for this, you ask? The taxpayer. There is no real health question, RFK is chasing conspiracies because his audience already believes it. I thought MAGA doesn’t trust experts? Now they suddenly trust research when it comes from a loyalist to Trump? RFK was already wrong about measles. Now the country's top health official has decided chemtrails deserve federal funding and measles doesn't.

[nasa.gov/wp-content/upl…](https://www.nasa.gov/wp-content/uploads/2023/06/contrails-k-12.pdf)

[iopscience.iop.org/arti…](https://iopscience.iop.org/article/10.1088/1748-9326/11/8/084011)

[weather.gov/fgz/cloudsc…](https://www.weather.gov/fgz/cloudscontrails)

[acp.copernicus.org/arti…](https://acp.copernicus.org/articles/24/9219/2024/)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pakxnwe] (score 108, diepte 0) Chemtrails have always been the wildest conspiracy to me. Have they never flown in a plane and seen contrails forming out the window? What airport do these chemtrail planes take off from, presumably with tanks carrying the evil toxins? Why put in all that effort to spray stuff? I saw people during the last gov shutdown comment about how clear their skies were (definitely not the case where I live) and claim they were breathing better. Do they think all planes are chemtrail planes or just some and how do they tell? You’d think someone could go up in a private plane and sample the trails to prove it was evil chemicals.
[pakvqqc] (score 98, diepte 0) Third decade of the 21st century, and…

1. Earth is flat

2. The Apollo landings were a hoax

3. 9/11 was an inside job

4. Vaccines are poison and-or a gummint plot to inject everyone with microchips

5. Aliens are visiting Earth, abducting people, and may have infiltrated world governments

6. Vapor trails are, against a century's worth of gathered photographic evidence, a novel plot by Our Alien Overlords to kill us all

Training in critical thinking is something that must be introduced to all levels of education. And while we're at it, maybe it's time for active moderation to be forced on every corner of the internet.
[paky0fb] (score 44, diepte 1) I'd heard a lot of people got sucked into QAnon because of the "Fall of the Cabal" videos, so I tried to watch them. And the introductory level conspiracy they started with was chemtrails. I had to stop watching because the stupid levels were too high.

They really do pull in people with zero critical thinking skills, because if they use chemtrails as the opener, they're filtering out anyone with common sense. Cults do something similar: basically anyone who's too clued in is not the mark they are looking for so they hit you with some nonsense pretty quickly to laser focus in on vulnerable people.
[pal2erf] (score 43, diepte 1) The one thing that I think kind of gives the conspiracy legs is that we also do crop dusting and cloud seeding, so there exist some planes with tanks of chemicals that get sprayed out the back, and then pictures of those get circulated with misinformation about what they are actually doing.
[palbt6o] (score 40, diepte 2) Fun fact: Kurt Vonnegut’s brother was one of the pioneering scientists who developed cloud seeding. His research inspired Ice 9 in Cat’s Cradle.
[pal8f9e] (score 30, diepte 0) Among the (many) reasons it's stupid, my favorite is this:

Do you really think Trevor, the underpaid baggage handler is going to keep his mouth shut about the secret chemicals getting loaded in?

Logistically, this conspiracy is a nightmare.  Every pilot who would need to be in on it, every truck driver, whatever factory makes the stuff, all of it.  And *somehow* not a single credible source, not even a single half credible one.  Hundreds, Thousands of people in on the conspiracy, and not *one* spilled the beans.  Really?
[pal0h7g] (score 22, diepte 1) Honestly, I think the rise in conspiratorial thinking is directly caused by the dismantling of education.  When you don't understand basic concepts and you don't know how to vet sources or think critically, it's a lot easier to fall into a conspiracy theory.  It doesn't help that it flatters the part of us that wants to feel smart and in the know.
[pal0pvg] (score 20, diepte 0) All the pilots, all the mechanics, all the people that build the plane, they all keep silent.  No pictures, no diagrams, no sample of the liquid they are spraying.  A million or so people are in on the conspiracy, and nobody talks.  Very believable.
[paldhix] (score 16, diepte 1) Yes, cloud seeding exists. What’s your point?
[pal7tkm] (score 15, diepte 2) It goes way back. Even in 90s when I started school, on the holidays I had found a scientific book that taught me scientific method. I went to school and was like I've found the holy grail - finally I can test the thoughts I have, as previously I was going crazy not knowing what to believe.

Absolutely nobody gave the tiniest shit. It became really really clear over the years that either they had extreme confidence that what they wanted to believe is right, or did not care at all.

The teaching critical thinking in schools is the thing I said we need to do then, but nobody else cares. Scientific method was a few hours in 5th grade or something like that. It's just really human nature not to care about the real world.
[pal950r] (score 15, diepte 1) Wouldn’t car exhaust emissions be a better delivery system? Plus we can’t trust big gas. It also has the added bonus of having an equal amount of evidence as chemtrails.
[pakwl57] (score 14, diepte 0) It's just another logic-fail conspiracy.

Where do they store all the liquid supposedly needed to spray such quantities? It's the kind of thing which would require a specialised aircraft with such cargo capacity.

Are they poisoning people indiscriminately? You can't exactly target anything effectively, what with thermals and wind. Surely a member of the crew would have friends or family somewhere along a flight path and you're trying to tell me they spray chemicals over where their loved ones could be residing.

I had my friend, mainly his fiancée arguing there was a chemtrail plane in the sky, when I pulled up a Flight Tracker app and confirmed it was a passenger flight bound for Belgium. She ended up crying because she got proved so wrong. There's no hope with certain people.
[pale1wd] (score 11, diepte 2) Knowing it would happen (and even knowing it would happen and deliberately letting it happen to achieve some other political goal) isn’t the same thing as being an inside job.

Just from a sheer logistics standpoint, the amount of people that need to be actively involved in the conspiracy of letting it happen is likely one or two orders of magnitude less than an inside job.

Which isn’t me saying it was known ahead of time. Just that the 9/11 inside job conspiracy theorists are making claims a lot wilder than that particular one.
[pammq47] (score 10, diepte 3) He was an active poster on Usenet. I used to have interesting discussions with him about meteorology.
[pal2su2] (score 9, diepte 3) That would definitely help, but it can't stop there.  Children also need to be taught a full grounding in basic concepts, from scientific to civic, and, most importantly, literacy.  Just an understanding of very basic science would unravel many conspiracy theories.
[pam5j5q] (score 9, diepte 3) Even if it works as intended, it wouldn't really generate any additional rain, but rather force it to happen earlier in a different location.
[pal1epb] (score 8, diepte 2) Indeed. I toyed with writing that critical thinking needs to be *re*\-introduced to education. It used to be a feature, increasingly, from (US) grades 7 on up. Then legislators got involved, privatization arose, and *all kinds* of children are getting left behind.
[pam2f8y] (score 8, diepte 2) Fun fact - cloud seeding has never actually proven to do anything.  It’s basically a modern rain dance.
[pal873q] (score 8, diepte 0) some ideas are so just plain stupid that even taking time to refute them grants them more credibility than it deserves.
[palow7h] (score 7, diepte 1) Need to work 5G into some of these.
[paloaa9] (score 7, diepte 3) That is a fun fact, thanks for sharing!
[pal35lx] (score 7, diepte 0) Chemtrails were the bullshit that got my dad in the deep end of bullshit. I argued with him about it so much and he always retreated, but never relented. 

After years of arguing with him about it and not getting anywhere, I went on a trip to the Czech Republic and while I was there, I went on a tour and walked through a Jewish synagogue and the large cemetery behind it. There was a souvenir vendor there and when we stopped for a second to look at his things,  he tried talking to me about chemtrails and I almost fucking lost it.
[pal4jl2] (score 7, diepte 0) Physics: A liberal plot?
[palqnqs] (score 7, diepte 1) I look to the gas attack in Japan by the Aum Shinrikyo cult. 

Here you have a conspiratorial cult run by paranoid crazies with deep pockets. They have access to contemporary arms markets and they decide to gas civilians, not in the open air but an enclosed public subway. 

If I recall correctly, their scheme was foiled by their inability to get sufficient concentration of the murder gas to build up in a space that is essentially a thimble to the ocean that is our atmosphere. 

With that concerted failure in mind, what quantity of any nefarious  chemical would you need just to attack a rural ghost town? Staggering amounts, apparently.
[pama1nr] (score 6, diepte 4) That could have value - rain that happens over somewhere having a drought would be better than rain that happens over the ocean (like most of it does) - but there's simply no solid evidence it works at all.

The companies doing it typically claim that that's because the testing was done in "the wrong conditions" and it works in the right conditions, but they don't articulate the right conditions well and haven't shown test data proving that it works when they do it, so it feels like "the right conditions" are when it works.
[palc3nh] (score 6, diepte 1) Yeah the logistics of an operation that they think exists are mind boggling.
[pal0j6d] (score 6, diepte 0) >According to NASA... 

Ah yes, NASA, a source that conspiracy theorists famously trust.
[pan496y] (score 6, diepte 0) This nonsense is decades old. My airline pilot father lived in a rural area, and used to love to screw with the local conspiracy theorists. He constantly made offhand comments about how  he was late because the "government chemical truck" hadn't filled up his airplane. It was really funny at the time, now not so much.
[pam3yd4] (score 5, diepte 1) I don't understand what the motive is supposed to be.

Like... do evil, rich, and powerful people just... *not* need to breathe air?
[pamuoon] (score 5, diepte 2) Rich people have the "antidote" to the chemtrails that are meant to make us docile and easily controlled.
[pan9qda] (score 5, diepte 4) I'm sorry, you're expecting logic in your conspiracy?
[pal4m0b] (score 5, diepte 0) Chemtrails is one of the stupidest for me. Have these people never seen water vapor form out of car exhaust on a cold day?
[pal815y] (score 5, diepte 0) metabunk.org, a forum for skeptics, has a massive collection of debunks of various chemtrail claims
[pangbnm] (score 5, diepte 3) When someone drives a diesel car and they finish their journey. What do you think happens to that unburned diesel? 

Secondly, do you really think the money grubbing elites would be dumping good, expensive jet fuel on food?
[pammcx3] (score 5, diepte 0) Aircraft produce harmful chemical trails, but not the "tin foil hat" variety.

Air travel produces about 4% of the human-induced global warming.
[pamoj1t] (score 4, diepte 2) > Ill die on that hill.

Crisis actor.
[palj5px] (score 4, diepte 2) I think more to do with the internet, TBH. Education was never that great (globally or nationally in the US). In some areas it was pretty sound but mostly not. 

The national enquirer and news of the world sold. 

But now, they find each other online and validate each other, and spread it - including many people spreading it for money. 

I’ve been in what would normally be a sane sub, on a topic that drew in people from all over, and downvoted for citing - with support - facts counter to whatever the local mass beliefs on a topic are. Repeatedly. 

Seeing other people openly supporting beliefs that one *likes* is more powerful persuasion than factual information, unfortunately.
[palb4at] (score 4, diepte 2) Some people took the movie Firefly way too seriously.
[pal4ztj] (score 4, diepte 1) 3 people can not keep a secret unless 2 of them are dead.

Same response to the whole moon landing hoax - if we had tried, Soviet Union would have jumped all over it as publically as possibe
[pal8eiv] (score 4, diepte 0) Secretary of Health and Human Sacrifice. FTFY
[palezsk] (score 4, diepte 2) Some research asserts that inner-city violence took a deep dive in the 1990's after lead was removed from gasoline in the 1970's because the kids growing up 'clean' were not brain-damaged.

So, yeah.
[palgge0] (score 4, diepte 3) My point in a round about way is that if someone brings up chemtrails they are probably too far gone to reason with; so instead of trying to reason with them, counter with an equally ridiculous claim that they may try to debunk and ask why that logic doesn’t work on chemtrails.
[pann0oq] (score 4, diepte 7) Which is kind of different to what you seemed to be implying. Forgive me but my interpretation and your lack of challenges to my responses; Led me to believe that you thought unburned fuel was being deliberately dumped in the form of chemtrails. My mistake.

Yeah, atmospheric pollutants are a big problem, no lie. I just don't see that value in conflating it with the Chemtrail movement.
[palfjur] (score 4, diepte 0) Me: Exists in a global economy that requires perpetual growth.  
Them: The rich people controlling the global economy want to stop the growth with sky chemicals!
[paohhe2] (score 4, diepte 1) Cloud seeding by specific for-purpose planes is entirely different from a vast conspiracy of chemicals spread by commercial aircraft for nefarious reasons.
[papezs2] (score 4, diepte 0) Many large scale conspiracies tend to fall flat when faced with three rather mundane words; *Logistics supply chain*.
[pakymdk] (score 3, diepte 2) Common sense or even a lick of awareness.
[pasopos] (score 3, diepte 2) Someone left DVD copies of “Loose Change” (9/11 truther doc) under my windshield wiper at a Whole Foods in Los Angeles in the 2000’s.  I looked around and they left a lot of them on other cars.

Seems like someone figured out early on that there were ~~suckers~~ alternative thinkers in the wellness loving progressive crowd too.  To be fair, this was in Glendale, where there is a giant Armenian MAGA loving population too.
[pavsyl7] (score 3, diepte 3) I'm a massive Bush critic, and back closer to the time I sometimes accepted that conspiracy theory. 

But back in reality Condi Rice was repeatedly warned that Al Qaeda were planning to attack the US. However, the Bush Administration was not pre-warned or pre-aware of the actual attack. We can retrospectively see the intelligence failures but they were never going to put those apparently unlinked pieces of information together and figure out the plan in advance.
[pama1ky] (score 3, diepte 1) Most of them start with believing in fictitious deities, so they don't really start from a good place, critical thinking wise.
[panp5ta] (score 3, diepte 1) The VP of the US thinks the aliens are demons, and says it publicly.
[pasnbth] (score 3, diepte 1) I don’t know about that last line, but amen to the rest.

Instead of active moderation, I read and comment in these conspiracy subs.  It’s helped me understand conspiracy theories better and… this is the hard part… work on effectively communicating skeptical, logical, rational viewpoints.  Though I’m being generous to myself in saying “effectively”.

Much of the time you’re pissing in the wind, but I do think it’s important to have some voices in these echo chambers that politely counter the fact-free free for alls.  I see a good handful of other skeptics and sane people doing the same.  

Encouraging example:  there’s a distinct shift in UFO subs since the halcyon days around the release of Age of Disclosure through to the Trump administration’s “tranche drops”.  Much of that community feels let down and has caught on to the grift and are vocal about it.
[palyum3] (score 3, diepte 1) maga: contrails disappear, chem trails don't!😂🙄
[palfabc] (score 3, diepte 1) Right - my response has always included some bit about - "If this is true, then why don't you or someone with the capability do an air quality check and examine it for these brain-controlling chemicals you keep going on about." Certainly, in 2026, one could send up a simple rocket or other sampling device and bring it back down and check it?

Nah, that's too easy.

I have noticed that people do conflate cloud-seeding with their chemtrail conspiracy mongering though. It definitely (to them) brings it into the realm of the real, even though it's not based in any truth whatsoever.
[paorbta] (score 3, diepte 5) Some governments seeding clouds from time to time is an open fact. These require specialized planes and systems. Whether or not cloud seeding is good and/or healthy is a completely reasonable question. 

The idea that governments are secretly adding chemical spraying systems to commercial planes at scale is implausible in the extreme.
[paovkwc] (score 3, diepte 7) Do you think contrails are exhaust?
(136 reacties met lagere score weggelaten)

=== THREAD vs9jos ===
SUBREDDIT: r/skeptic
DATUM: 2022-07-05  SCORE: 0  REACTIES: 111
TITEL: Peer-reviewed paper on UAPs. 80k feet to sea level in 0.79 sec
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iezz786] (score 12, diepte 0) Which is more likely: cognitive biases and bad data led real scientists down a rabbit hole. Or some super tech has shown up. 

This is a description of an observation and even the authors note that it doesn't evidence aliens. "We don't know" does not mean "it is aliens".
[iezzyxi] (score 12, diepte 2) Why do you think any ufo is from a source other than earth or meteor like events? So far, every ufo that has been identified has been mundane in origin.
[iezzqy7] (score 10, diepte 3) Elizondo is a fraud. He has claimed to have led a federal program, but provides no evidence and isn't in databases of federal employees. 

https://theintercept.com/2019/06/01/ufo-unidentified-history-channel-luis-elizondo-pentagon/

As for folks saying stuff "is not of this world". That's a finding with no evidence. We need a craft or bodies before we can even consider that possibility.
[iezzye2] (score 10, diepte 3) Once again, no thanks.

You do realize that literally anybody can make and post youtube videos and that are essentially no rules taht mandate that they have to be accurate and truthful, don't you?

Youtube?

Is that really the best that you can do?
[if041mi] (score 10, diepte 4) >Every ufo has been identified. Our if the 144 ufo cases the gov has identified 1.

What are you even trying to say?
[if009ax] (score 9, diepte 3) That's it?


Really?


If I started posting about all of the people who have claimed over the decades to have seen Elvis shopping in Walmart, would you believe those accounts prove that he is still alive?
[if0f360] (score 8, diepte 6) Right. Not all ufos have been identified.

Now. Of the few that have been identified over the years: how many were aliens or tech that was uncovered by the ufo observations?
[if02dgm] (score 8, diepte 2) The problem with calling it a UFO is that youre making an exraordinary claim that it is "flying" and that it's an object. This is why we've moved on to calling them UAP's. It's something interesting that we don't know what it is.
[iezz1f1] (score 7, diepte 1) > Personally I believe ufos are allot of things but some are truly out of this world.

Why? What do you base that opinion upon?
[if02zx9] (score 7, diepte 5) So all it takes is for a Top Gun graduate to tell you Elvis is alive, and you’ll believe it.

No more to see here, folks.
[if0nr9i] (score 7, diepte 7) > What? A top gun pilot is trained to identify flying objects.

They're trained to identify known planes. They're trained to find threats. They're actually worse than laymen as witnesses.

https://www.nbcnews.com/id/wbna38852385
[if0fijc] (score 6, diepte 5) His position in the AATIP was questioned by The Intercept and challenged by Pentagon officials, with spokesperson Christopher Sherwood saying "Mr. Elizondo had no responsibilities with regard to the AATIP program while he worked in OUSDI [the Office of Under Secretary of Defense for Intelligence], up until the time he resigned effective 10/4/2017."[7]

Directly from his Wikipedia page and they include the source I mentioned earlier.
[if0ibla] (score 6, diepte 8) You are assuming the technology exists. What if the observations are glitches or misunderstood info? That's way more likely than super tech.
[if0mr0b] (score 6, diepte 10) They don't need to fail. It can be an error or something else. My point is that you can't remove the U from UAP through the process of elimination.
[if007dl] (score 6, diepte 0) The current UFO hysteria will burn out just like the other ones that this article helpfully cites.  There will be no aliens yet again for so many reasons.
[if03w90] (score 5, diepte 7) Please present verified testimonials from those top gun pilots in which they stated that those phenomena constituted credible evidence of extraterrestrials visiting the Earth
[if22nky] (score 5, diepte 14) I have no idea what you're talking about, but "50 plus kids" could just be wrong. Or there were no "50 plus kids" and your source is a lie. You didn't even show a source.

Yet again, where is the *evidence* for *aliens?* Did those pilots see what they can prove were aliens with empirical evidence?
[if01j9z] (score 5, diepte 2) What's to worry is that time and money will be wasted. It would not take much money to fund scientists who would be able to actually prove things out. Each UFO enthusiast is one less person demanding a scientific approach to finding life in the galaxy.
[if0t6yv] (score 5, diepte 0) What a colossal waste of time. All that analysis and nonsense examining optical anomalies. 

Without evidence that what was seen corresponded to a physical device it means nothing. Nothing.

Really. Enough mods. Please have some mercy on us and ban this topic.
[if3yh5n] (score 4, diepte 7) What a convincing argument. I rebut with "uh huh he is!"
[if02tlf] (score 4, diepte 5) All I see from you are BS claims without a shred of solid evidence to support them
[if0a26h] (score 4, diepte 15) So just an argument from ignorance fallacy?
[if2gzlp] (score 4, diepte 9) > Airline pilots are not the same as top gun polite 

Read that article I linked. It discusses airline pilots as well.

> plus these things will be seen by multiple radar eyes and cameras. So multiple sensors.

Will be? Again mate, could you link me to the Full Disclosure google calendar you're on? The one I was invited to is way more boring.
[if23dt8] (score 4, diepte 16) Again, if the source is just eyewitnesses, that is [not to be relied on.](https://www.scientificamerican.com/article/do-the-eyes-have-it/)

It is not good evidence. You do not have good evidence. You have hearsay.
[if0focj] (score 4, diepte 3) That's honestly the first good argument I've heard for using uap. A mirage isn't an object, but it definitely messes with the senses and can be hard to make sense of.
[if08m6v] (score 3, diepte 7) I have repeatedly asked
[if0am4c] (score 3, diepte 9) Why would I watch some random video when you cannot provide a minimal synopsis?


Besides, I'll bet that it's your youtube channel and you are merely trying to generate clicks
[if08d3y] (score 3, diepte 9) Once again...


Verifiable sources please
[if043mv] (score 3, diepte 7) > A top gun pilot is trained to identify flying objects.

That’s not the same as saying they can identify anything in the air with 100% accuracy, all the time. The best-trained *anything* can still make mistakes.
[if05jni] (score 3, diepte 9) If it made "impossible" maneuvers, that’s just more evidence that it wasn’t what they thought it was. If you think you’re looking at an aircraft but it’s actually sunlight reflecting off the ocean, it can seem to do some pretty wild things. (Not saying that’s what it was; just illustrating my point.)

And yes, four people making a mistake at the same time might seem unlikely, but it’s infinitely more likely than something completely impossible. If they were talking to each other while making their observations, they may have been priming each other’s expectations and making things even worse.
[if0751n] (score 3, diepte 11) Are you saying it’s impossible that that’s what happened? Or that it’s so unlikely that the only explanation that makes sense is something impossible?

In how many cases was a UAP captured on multiple sensors at once? Honest question.
[if08nhk] (score 3, diepte 13) You don’t know, but you do know. I hope you’ll make up your mind someday.
[if0e5fk] (score 3, diepte 17) Yawn...


Where is your inevitable self-promoting youtube link?
[if0afl5] (score 3, diepte 15) > Oh wow the radar on both jets must have glitched out and on the boat probably the same happened. And the video probably bug. Well that explains it.

This argument was made in bad faith, then?
[if21zzb] (score 3, diepte 10) Again, we work on evidence here, not beliefs. Your evidence is wanting.
[if22gyn] (score 3, diepte 12) You are changing the subject. You literally said that this is what you BELIEVE, not what you know based on evidence. Your so-called evidence of aliens is blurry videos and testimonials (eyewitness testimony is highly flawed) from people who could very well be lying.

There is no science in saying aliens are involved. None. That's just your religious beliefs.
[if265i3] (score 3, diepte 20) [You need to read and understand why this shows children make things up that aren't true.](https://en.wikipedia.org/wiki/Satanic_panic)
[if48mp0] (score 2, diepte 9) What's the provenance of this form? I'm hesitant to believe a random Dropbox file link. Send me a .gov database entry howabout?

Likewise, is this saying elizondo worked as a government Co tractor or directly for the federal government? Those are different things.
[if4ix77] (score 2, diepte 11) Here is a great summary that breaks down aatip and elizondo. Long story short, elizondo overstated his credentials.

https://skeptoid.com/episodes/4621
[if4ua45] (score 2, diepte 13) Are...are you elizondo?
[ifdkfgc] (score 2, diepte 11) The "unusual sighting" at the start of that video has [an incredibly mundane explanation](https://www.youtube.com/watch?v=-r2oaQWmqkk), as do all "UAPs" that have been properly studied.

That makes it highly likely that all the others are mundane as well.
[if1z4sn] (score 2, diepte 8) We work on evidence here, not beliefs. This is r/skeptic, not r/religion.
[if23m90] (score 2, diepte 18) Please quote specifically where the kids say it was aliens and how they *knew* it was aliens. Timestamp, please.
[if22plp] (score 2, diepte 14) You do like source and evidence-free claims, don't you?
[if23ahh] (score 2, diepte 16) More source-free claims.
[if23e68] (score 2, diepte 18) What document above where? I see nothing about Russians or Romans.
[if23og5] (score 2, diepte 20) Please show the timestamp where that supposed sighting shows an alien.
[if240k0] (score 2, diepte 22) Where *specifically* does a child say they saw an alien? Timestamp.
[if23yqg] (score 2, diepte 20) No historians quoted or sources in either article. No evidence aliens were involved.
[if261de] (score 2, diepte 22) I don't know.

"I don't know" does not mean "aliens."
[ifdjsfd] (score 2, diepte 2) > These things vat caught with multiple sensors it's 100% real.

Extraordinary claims require extraordinary evidence. 

This isn't extraordinary evidence. Nothing in that paper seems particularly convincing, to be honest, and every UAP that has been positively identified has proven to be mundane.
[if4g3o4] (score 1, diepte 10) I'm not sure where the document came from, so don't believe it. It's labeled a leak. 

But you wrote earlier that Lue isn't in some database of federal employees, what database did you search?

And it's not a question that Lue was a federal employee, that hasn't been disputed. I'm curious which part of Lue's story do you believe is not true?
[if0awi3] (score 1, diepte 10 OP) https://youtu.be/ygB4EZ7ggig
[ifipcxg] (score 1, diepte 13) No, the pilots are idiots and Mick is absolutely correct. He even gave another response that you clearly haven't seen.

Beyond that though, even if Mick's results aren't conclusive, even just the existence of a scenario that matches up with the data makes it overwhelmingly likely to be mundane.

[The evidence is pretty damn conclusive that he's right though](https://youtu.be/qsEjV8DdSbs).

As for your other question? No, that wouldn't be mundane *if it could be conclusively proven that a physical object actually was there and had followed that trajectory in the first place*. However, radar is far from infallible, as are radar operators, and the evidence in your linked article is weak at best.

Again, extraordinary claims require extraordinary evidence, and all you've got is the military equivalent of a blurry video of something that looks Bigfoot - shaped walking through a clearing.
[ifiqk5r] (score 1, diepte 14 OP) mick literally said in an interview a few days ago he did not know what David favor and his crew saw. He could not explain it. https://www.youtube.com/watch?v=dwcjpmVOmqc&t=0s
[ifiqn6r] (score 1, diepte 15) Did you watch the video?

Gimbal is easily explained.

(And I'm not sitting through 150 minutes of an interview about something as clearly nonsensical as this. Give me a timestamp if you want me to listen to something specific)
[if0azbz] (score 1, diepte 10 OP) There is allot in the document I shared from this post. If you really want more info read it.
[if04c8y] (score 1, diepte 8 OP) So all of them made a mistake there where 4 of them. And it made manouvers they say are impossible.
[if06jw2] (score 1, diepte 10 OP) Oh wow the radar on both jets must have glitched out and on the boat probably the same happened. And the video probably bug. Well that explains it.
[if083cs] (score 1, diepte 12 OP) I don't know I don't have that data the government does but I do know some of these incid have been captured by many sensors.
[if09y3a] (score 1, diepte 14 OP) We only have some data. The rest is just my beliefs what other credible people have said.
[if0bbdp] (score 1, diepte 16 OP) https://youtu.be/8aJOTFHBLKY I have loads of videos if your interested.
[if06z1p] (score 1, diepte 10 OP) Look man at the end if the day the data will speak. If its nothing special then that's it we move on. If its China where going to war if its aliens we will become earthlings. Time will tell.
[if22bzp] (score 1, diepte 11 OP) I don't think you know what science is. the intellectual and practical activity encompassing the systematic study of the structure and behaviour of the physical and natural world through observation and experiment. Is that not what we are doing with the ufo phenomenon. So how is it not science?
[if22k4t] (score 1, diepte 13 OP) 50 plus kids are lying? Come One man plus why whould 4 top gun pilots be lying and at the same time all the radar stations where also lying?
[if23ab6] (score 1, diepte 15 OP) Ok I will share the video the source is literally the kids but ok. Give me one second I will find it.
[if23hk0] (score 1, diepte 17 OP) https://www.reddit.com/r/Documentaries/comments/v5ij7c/ariel_phenomenon_2022_an_extraordinary_event_with/?utm_medium=android_app&utm_source=share
[if243z0] (score 1, diepte 19 OP) 6:30 they call them beings/ aliens.
[if22n3i] (score 1, diepte 13 OP) Those kids said it was a alien. Plus this same event also took place in Australia. Even some teachers saw it. And they describe the excact same event.
[if237wt] (score 1, diepte 15 OP) Oh i do and I have many sources and evidence. Like the Russian who said a ufo turned on there nukes in the cold war for 7 seconds. Or the Romans who stated they where followed by something they could only describe as a flying shield. And they knew what meteors where. To me it all indicates that its probably aliens. Iam ok with being wrong but I just don't see any other explantion. You tell me what can go from orbit to sea level in 0.79 seconds. I het you did not even read the document which is peer reviewed btw about uaps.
[if23boq] (score 1, diepte 17 OP) It's literally in the document above lol
[if23jgi] (score 1, diepte 19 OP) I will provide. In the document it talks about the 80k feet to sea level ufo. But I will share the other sources.
[if23l0r] (score 1, diepte 19 OP) https://youtu.be/K9qymBYXSe8
On the Russians.
[if23xrn] (score 1, diepte 21 OP) That's with the ariel school ufo that's what I said.
[if244ga] (score 1, diepte 23 OP) 6:30
[if23w5y] (score 1, diepte 19 OP) Here are the two roman sources. https://yesterday.uktv.co.uk/blogs/article/6-ufo-sightings-long-ago/

https://www.romeandart.eu/en/art-ufo-rome.html
[if2475i] (score 1, diepte 21 OP) So who was it then. we could fly in roman times? But you are correct however I said I believed it was aliens because of the ariel school encounter.
[if03ou6] (score 0, diepte 6 OP) You refuse to even look at my evidence so I know enough. And if you want me to show more Solid evidence for some of my claims please ask.
[if0a1k5] (score 0, diepte 8 OP) Are you serious? Have you watched the video yes or no?
[if0b298] (score 0, diepte 10 OP) Keep coming with excuses man.
(31 reacties met lagere score weggelaten)

=== THREAD 1ldrgn4 ===
SUBREDDIT: r/skeptic
DATUM: 2025-06-17  SCORE: 2334  REACTIES: 67
TITEL: Tucker Carlson Admits Fox News Is 'Propaganda' Aimed at Knocking 'Elderly Viewers Off Their Feet'
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[myae9z5] (score 248, diepte 0) This is just like Elon calling Trump a pedophile - we all knew it except the people who need to hear it, and those won't hear it, even when it's said out loud and clear.
[myai20j] (score 89, diepte 1) We're in an era now where the problem has gotten deeper than that. 


Even if you could tell this directly to the people who need to hear it, and even if they heard it and truly believed it, they would still *choose* to watch it because what they WANT is to be fed propaganda that knocks them off their feet.


They know on some level there is an objective reality that is fundamentally different than the world that exists in their own minds, but they are simply not interested in objective reality, because it's boring and tedious and hard.


What they want is to intentionally burrow as deep into their echo-chamber as possible and just stay there for the rest of their lives.


For old people it's Fox News, for young people it's TikTok, but either way it's a growing social problem in the western world.
[myafz60] (score 67, diepte 0) Those turning on Trump are simply pissed the scam left them behind. Trumps agenda is destruction.  All he leaves is broken people and debt.  This damn cult.
[myaikhe] (score 61, diepte 2) The issue isn't that people are getting misinformed, the issue is that people are forming identities around politics and if facts don't match their identity, they'll reject the facts.
[myahkoa] (score 34, diepte 0) No shit, Tucker!  


You were leading the charge, jackass.
[myahht0] (score 30, diepte 0) guy who scams people tells them that the place he was key figure at for years was scamming them. but what he is selling now is def not a scam.
[myahu9q] (score 28, diepte 0) “Human Turd Admits He was Enriching Himself for Years by Hosing Seniors With Propaganda Designed to Exploit Their Waning Faculties, Effectively Destroying His Own Country for Profit.”
[myb7p6x] (score 19, diepte 3) Precisely. Rationality (and critical thinking) require you to occasionally do the difficult and disconcerting work of altering your worldview to fit objective fact. The current approach of Conservatives is to alter (or deny) the facts to accommodate their worldview.
[myauwmi] (score 18, diepte 2) Hate feels good, and it's a steady source of different groups to hate. 

>The horrible thing about the Two Minutes Hate was not that one was obliged to act a part, but, on the contrary, that it was impossible to avoid joining in. Within thirty seconds any pretense was always unnecessary. A hideous ecstasy of fear and vindictiveness, a desire to kill, to torture, to smash faces in with a sledge-hammer, seemed to flow through the whole group of people like an electric current, turning one even against one’s will into a grimacing, screaming lunatic. And yet the rage that one felt was an abstract, undirected emotion which could be switched from one object to another like the flame of a blowlamp. Thus, at one moment Winston’s hatred was not turned against Goldstein at all, but, on the contrary, against Big Brother, the Party, and the Thought Police; and at such moments his heart went out to the lonely, derided heretic on the screen, sole guardian of truth and sanity in a world of lies. And yet the very next instant he was at one with the people about him, and all that was said of Goldstein seemed to him to be true. At those moments his secret loathing of Big Brother changed into adoration, and Big Brother seemed to tower up, an invincible, fearless protector, standing like a rock…

-1984 George Orwell.
[myav6of] (score 17, diepte 1) That's it right there.  
"I either want less corruption or more of a chance to participate in it."  The disgruntled are made due to the latter.  Carlson is speaking out only because he's now off the gravy train.  If Fox took him back tomorrow he'd completely recant.
[myaothw] (score 16, diepte 0) From noted political journalism source, the Internet Movie Database, itself sourced from noted political journalism source, Just Jared. 

Evidently, besides the primary source of the Steve Bannon interview, the first reportage here came from the *The Irish Star*, whose article is considerably more extensive:

The Irish Star 2025-06-16: [Tucker Carlson blasts Trump and Fox News for pushing Israeli 'propaganda' to sway elderly into war](https://www.irishstar.com/news/us-news/tucker-carlson-blasts-trump-fox-35403012)
[myaul5o] (score 12, diepte 1) Tuckers text from Dominion defamation case discovery https://imgur.com/gallery/SP6vveE

  More from discovery in Dominion vs FOX Defamation trial https://imgur.com/gallery/ySgZ3Tm
[myb10pa] (score 12, diepte 0) Fuck Tucker Carlson.  He was more than happy to “knock elderly off their feet” and lie to the American people in the name of a paycheck.  Did not matter to him how much damage he did to this country.
[myav9qs] (score 10, diepte 1) He's totes telling the truth this time.  For reals!
[myai8e0] (score 10, diepte 0) Pot meet kettle
[myc35vl] (score 8, diepte 1) Tucker literally testified in a congressional hearing that no one with a sane mind watches fox news and believes it's real.

The right doesn't care.
[mybg3p0] (score 8, diepte 2) Same thing as Elon.  He only cares about Trump and Epstein as long as they're fighting.  Got no problem hanging out with a rapist until it's not going his way.
[myajdq3] (score 7, diepte 0) everyone knows its a lie, but people love a magic show as long as they're entertained
[mybjzeo] (score 7, diepte 1) Carlson and his Production team have *always* considered their viewers to be marks and morons. They likened trying to cover the election to, and I quote: 

>...negotiating with terrorists, but especially dumb ones. Cousin fucking types not saudi royalty.”
[myb8tpy] (score 7, diepte 0) They do it to non-elderly viewers as well.  Fucking fascists
[mybzcow] (score 6, diepte 3) The weird thing is that it doesn't actually makes you feel all that good. It's always fear combined with stress and paranoia.

But it makes you addicted all the same, since your brain classifies all this intentionally outrageous and unsettling information as an existential threat which might require a violent response and thus needs to be closely observed constantly.
[myau3zo] (score 6, diepte 1) Yep, my 80-something mom wont ever hear this and even if she did, she would say its sour grapes from him. They are all lost.
[mybsf1u] (score 6, diepte 1) The fairness doctrine was repealed a decade before.
[mybyjpj] (score 5, diepte 2) Gotta say, 20 years ago I wouldn't have expected fucking facebook and Twitter to be the things that would utterly destroy our civil societies.
[myawvnv] (score 5, diepte 2) Whoever is playing this game needs to lay off the malevolence ideology.  That's all I'm saying.
[myauj3m] (score 5, diepte 0) Tucker is like a shitty magician, showing you the secrets to his smoke and mirrors, and sleight of hand. “So Fox news has just been scaring grandpa while stroking his ego this whole time? Say it ain’t so!”
[myb2h8z] (score 5, diepte 0) As a MAGA he should know what I’m going to say. Carlson is just a disgruntled former employee. He’s striking out out of anger at his former employer.
[myb8j1s] (score 4, diepte 4) I'm starting to think people would choose identity over fact.

It's the same reason why people would rather just use a different type of oil instead of eating vegetables.
[myaohse] (score 4, diepte 0) “If you want proof. Here is 20 years of clips from my show. See. They’re lying on purpose!”
[myd6o18] (score 3, diepte 2) Life sucks. May as well live in a fantasy of combat, hate and warfare. A story where you are the hero.
[myajhhf] (score 3, diepte 0) The people who actually need to hear this will either not hear it or not believe it.
[myajmeq] (score 3, diepte 0) *"And if they asked me back I'd recant all this confessional shit in a heartbeat."*
[myapafs] (score 3, diepte 0) https://preview.redd.it/59b0t4cuti7f1.png?width=1200&format=png&auto=webp&s=be815e3a99d26f80db9bd98f4a20e7d7ca350297
[mybdyfn] (score 3, diepte 0) 55 TO DEAD FOX NEWS

“I created a TV network for people 55 to dead.  It’s for guys who sit on their couch with the remote all day and night.  And they don’t want to see anyone like you” [liberal female reporter] looking directly at me. I wasn’t sure whether he meant a liberal, or a brunette newswoman in a dark pantsuit. “They don’t want to see you—they don’t even want to know that you exist!”

•	⁠Roger Ailes

That seemed a condescending way to talk about his audience—not to mention, much of the Republican base—but it was fascinating anyway.  And he was obliging them: he’d created a world where women were blonde and wore short tight skirts while men were in charge.  Articulate, principled, and complicated liberals—especially women—didn’t exist.

https://www.thenation.com/article/archive/my-only-meeting-with-roger-ailes/tnamp/
[mybfi9c] (score 3, diepte 0) Semi related point, I watch a lot of Fox news because they play it in my gym. One of the really specific things about that channel is that almost all of their commercials are infomercials targeted towards seniors. Like, commemorative coins, gold and silver sales, things like mypillow. Seriously like 8 out of 10 commercials is someone selling something for 5 easy payments of $19.99.

South Park had a great episode about this.
[mycacua] (score 3, diepte 3) But I thought before 96 Americans didn't have partisan media?
[myd4le2] (score 3, diepte 5) It's not possible that the Simpsons writers came up with those jokes?
[mybwv9a] (score 3, diepte 0) File under duh...
[mye4zjk] (score 3, diepte 0) Fox News admitted this in court
[myg637o] (score 3, diepte 0) Problem is, those elderly viewers will never believe the reality of the situation.
[myaklkz] (score 2, diepte 0) Tucker is just trying to regain some visibility in the chaos.
[myar9p1] (score 2, diepte 0) r/noshitsherlock
[myauejz] (score 2, diepte 0) In other news, water is wet.
[myg27hp] (score 2, diepte 1) “Penn and Teller Say Magic Isn’t Real”
[myg1uuf] (score 2, diepte 7) Sure, but does that mean the writers didn't come up with those jokes themselves and instead Newscorp intentionally laced the show with those jokes?
[myg8t04] (score 2, diepte 5) Cause people can't dislike Fox News based on what fox news says and does?
[mybqf88] (score 2, diepte 0) Tucker just went from Staff to Freelance propagandist
[myc1o88] (score 2, diepte 0) FAKE NEWS! 

/s
[myc9fvq] (score 2, diepte 0) I am elderly and I guarantee I don't watch it. I even try to avoid the Fox affiliates. About the only thing I watch on Fox is sports.
[mycl3n4] (score 2, diepte 0) And the best part is my parents won’t believe it because Fox News will spin it as anti trump and anti patriotic
[mydjap2] (score 2, diepte 0) Hi, all media is propaganda.
[mydqp13] (score 2, diepte 0) I knew a once close friend was lost to me when he started sending me Tucker Carlson clips. Fuck Tucker Carlson.
[myer801] (score 2, diepte 0) "...and I was perfectly fine with that before they pissed me off!"
[mz2ulgy] (score 1, diepte 3) Nailed it. Social Media did steer our world this way by elevating voices of people who had nothing positive and cooperative(both at the exact same time) to say.
[myf81yk] (score 1, diepte 2) It's outrage-addiction, and they're junkies waiting for their next fix.
[mys92m9] (score 1, diepte 2) Psychologically we have to remember we're using technology that consumes us 24/7 our phones, computers our cars at the gas pump on the train... it is non-stop advertising forget the news forget the World b u y the product be the product.. and what's happening after Decades of this now cuz this in my mind starts in the mid 80s this is a Reagan Legacy or a Reagan Era Legacy he certainly was in operating by himself but that same group the Tea Party now m a g a has always existed have always been there cold water taps into this Nixon tapped into this and we see the corporatization steadily of the People's Party Lyndon B Johnson was not a civil rights advocate he played one on TV. It started as soon as the New Deal started this is an 80 year slide and what's odd about that? There is a noted cycle that happens in 80 year increments. There's a lot to unpack here I don't think we've got time. Guardian reporting this morning us considering using nuclear weapons in Iran Tick Tock people
[mz2uzgm] (score 1, diepte 3) We will be at nuclear war by end of next week at current rate.
[mz2v5rf] (score 1, diepte 2) He admits every MAGA is insane.
[mz2w2i5] (score 1, diepte 1) They need to realize the scammer is the only person who benefits from a scam ever. You can never grab a peice off of the scammers bag and if you beleive you will your most definately the most scammed. 

You will have nothing and be miserable while deserving it. 

All of the right wing beleivers world wide got scammed and will be under the thumb of the godless with their weapon Palantir. 

Palantir needs dismantled, burned down, all it's codes deleted. Everyone attached tried as traitors and getting their punishment. Everyone who wants to be free should be striving to end Palantir.
[myalkwu] (score 1, diepte 0) Too bad none of the people that watch Fox care. And if they do start caring, they'll just say that it's a democrat psyop or some shit.
[myasnsx] (score 1, diepte 0) Its funny how quickly republicans are at turning on their own. 😂😂😂
[mybze3p] (score 1, diepte 0) I go back and forth on this. I cannot wait for Trump to be out of office, but he is our devil we know. I feel like the last week or so there has been way more rumors of dissent in the White House and loyal followers.

I’m starting to wonder if the Heritage Foundation/Peter Thiel are starting to realize that Trump staying in office is hurting the chances of their plans more than helping so they’re starting to manipulate the process of getting him out. JD Vance also has been very quiet too and you know he’s loyal them to rather than Trump. 

The other part of me wonders if they would wait until after midterms because then there’s the chance Vance can be President for a decade, which would great for them and disastrous for the country and the world. Maybe they always planned that because of his age and mental decline, but it’s getting worse so they have to change course.
[myc2aig] (score 1, diepte 0) Fox News is A Fascist Propaganda Network. A Game show for the MAGA cult
[myk1i7v] (score 1, diepte 0) Tucker also said water is wet. Oh and the pope is Catholic.
[mymnmkm] (score 1, diepte 0) It isn’t just “elderly viewers” whose minds are poisoned by Fox No-News propaganda. Plenty of younger people gobble it up like it’s Christmas dinner. 

And this is one time when Cucker Tarlson slipped up and told a truth. Who even knew it was possible?
[mywgmvm] (score 1, diepte 0) Which he was more than happy to propagate, until he got fired.
[mz5dmyg] (score 1, diepte 0) Tucker was the primary beneficiary of this situation for YEARS.  His writer's room at FOX cost $100 million per year-100% of what Tucker said on FOX was scripted by that writer's room, which is why he's failed so miserably since leaving FOX to become a Russian State broadcaster-the guy is a dummy, has a terrible personality, and just sucks.
[mz99ssv] (score 1, diepte 0) Many elders weren't able to filter propaganda even before cognitive decline finished them off. (I'm old too and so go we all if we exist long enough.)

Arguing with them just makes enemies because politics is a religion like football.
[mybg72a] (score 0, diepte 0) All mainstream corporate media in the US is propaganda, not just FOX.

Before 1996, Americans didn't have partisan media. When Clinton dumped the regulations, it allowed the major media giants the ability to take over the media.

CNN = Warner, ABC = Disney, NBC was GE, CBS = Viacom. Newscorp owns FOX who started the network in 96.

All these companies work together. FOX panders to old right wing people while the other networks tend to pander to younger left leaning people. At an executive level, they all work together though.
[myc7l6o] (score 0, diepte 2) That was in 87 which allowed the media to turn partisan. That was step 1.

Step 2 was in 96 with the telecommunications act which allowed the media to be divided and concentrated.

https://en.wikipedia.org/wiki/Telecommunications_Act_of_1996
[mydqvc6] (score -1, diepte 6) Every show has to be cleared by their parent company and you might be underestimating how influential the Simpsons was in it's prime.
[mycd2eo] (score -2, diepte 4) They didn't really. They ditched the Fairness Doctrine but that didn't automatically turn the media partisan. 

Newscorp didn't start FOX News until 96. Before that, FOX entertainment was putting out shows like Married With Children and Simpsons which were aimed at left leaning youth viewer demographics.

Newscorp intentionally made people hate FOX News by lacing shows like Simpsons full of jokes making fun of FOX News.

https://youtu.be/Z2cdDFSWAPQ?si=3jSAItb0XJRdEEhV
[myal80k] (score -4, diepte 0) Who gives a single shit?

