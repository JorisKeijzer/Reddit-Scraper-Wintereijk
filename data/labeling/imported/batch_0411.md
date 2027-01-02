# Label-batch batch_0411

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
Schrijf het resultaat naar `batch_0411.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: xgno21).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD xgno21 ===
SUBREDDIT: r/USPS
DATUM: 2022-09-17  SCORE: 1  REACTIES: 30
TITEL: Feet!!
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iosunlz] (score 7, diepte 0) Insoles. Even dr scholls help.  Nike makes black shoes in mens sizes, they are pretty good. If you can get anti fatigue mats upgrade to newer ones.  No breaks in the local is crazy, time to get that revisited in time for the next contract.
[iosx506] (score 6, diepte 0) Go to an orthopedic or specialist shoe store and get properly fitted for work shoes. I prefer SAS, but there are many other brands. The store I buy from is where most postal, UPS, FedEx workers get their shoes. 

Standing on your toes sounds like planter facetious. The right shoes will make a world of difference.
[iot4q7l] (score 3, diepte 5) The APWU requires that breaks be negotiated as an LMOU, none, except lunch, are included in the national agreement. This is because there are tons of different office types, many where hours are not conducive to a logical break structure. 

I mean, a simple example is split shifts, where do you put breaks if someone works 3 hours, leaves for 4 and then returns to work 5? Other crafts don't really have this issue, as their schedules are typically continuous stretches of time.
[iot3fdf] (score 3, diepte 0) Hoka One One is the answer.
[iotbcy6] (score 3, diepte 0) Not a USPS employee, but I work on my feet. Seconding insoles! Adding that an anti fatigue mat is also excellent if you are in the same spot a lot.
[iotkd5y] (score 3, diepte 0) skechers max cushioning have extra thick soles
[ioto187] (score 3, diepte 0) Ask them to buy those anti-fatigue mats for where you’re standing, they make a huge difference as well. They should be required, but I wouldn’t be surprised if they aren’t.
[iosv7rj] (score 2, diepte 1) No, you don't. Federal law has no stipulations requiring that employers give you breaks. They must be in the contract if you are to get them.
[iosxmvw] (score 2, diepte 2) Sounds like an office where managers were doing more work than they should have and got the clerk hours cut. 

You could also request one of the standing stools. I don’t really know what else to call it, the top of it looks kind of like a stool but it’s at an angle so that you kind of lean/stand on it. Might have to dig around in the storage closet to find one though.

I would definitely recommend getting some orthotics as well. I was having a serious issue with plantar fasciitis a few years ago, finally got to go see an orthopedist and got fitted for some. Even the ones you could buy off the shelf would be better than nothing I would imagine.
[iot1zyt] (score 2, diepte 4) Damn, that’s what I’m afraid of happening in many more places when they do this consolidation they’re planning now. I wonder if you could make the argument that you should be receiving higher level pay if you are the only one there running the post office?

Quick question on the breaks though, is there nowhere in any of the hand books or your contract where it specifies how many breaks you are supposed to get per day and how long will the breaks are? A quick Google search gave me a couple of things, but not exactly what I was looking for. I know we city carriers have it spelled out, just figured every craft would
[iot74h7] (score 2, diepte 6) Gotcha. When I was searching I found a couple of things that were talking about after two hours that they had to give clerks a 15 minute break, but that was in reference to clerks running the sorting machines at the plants… Couldn’t find anything that covered window clerks.
[iotbiyz] (score 2, diepte 6) GIVE ME A BREAK!   
Recent reports reveal that in some post offices management is preventing employees from taking a rest break which can be a violation of safety and health provisions. Some managers claim the contract does not provide for break times. These over zealous bosses claim that the rules only provide for mealtimes. In fact ELM 432.33 declares that except in emergency situations, an employee cannot be required to work more than 6 continuous hours without a meal or rest break of at least 1/2 hour. Too many bosses, in associate offices in particular, are prone to refusing to grant employees rest breaks between BT (Begin Time) to OL (Out Lunch). "Not so fast!", declares Regional Coordinator Omar Gonzalez. "Our CBA in the NTFT MOU (section 12) makes reference to a 3rd break. The PO 209 Retail Operations Handbook references scheduled breaks. Handbook PO 420 (Small Plant Best Practices) also references schedule breaks. The PO 413 (Platform Operations Handbook) references lunch & breaks" as does the MS-47 Handbook," said Omar. How Long Is A Scheduled Break? None of the Handbooks referenced above by the Coordinator specify a time period. The M-39 Handbook (Delivery Services) specifies two ten minute breaks for carriers. In some Post Offices a past practice of 15 minutes is established while some offices allow 10 minute breaks. Some Local Contracts (LMOUs) provide two hour intervals for breaks (e.g., BT, work two hours then a Break, work two more hours then take lunch, work two hours then take a second break— thus the reference in the CBA NTFT MOU of a 3rd break). The PO 409 suggests supervisors make evaluations during 2 hour windows for break/lunches.   
  
Can Management Deny Employees Breaks? If a manager denies a scheduled break or declares there is to be no break or changes the time allowed the impacted employees should challenge the issue by filing PS 1767 (Report of Hazard, Unsafe Condition, or Practice) , contacting the Union to investigate and determine the facts and possible grievance. Article 5 (Past Practice), Article 14 (Safety), Article 19 (Handbooks) may apply. Also, employees should not agree to stagger their breaks and/or combine them with a late lunch. "Employees do no one favors by forgoing their scheduled breaks or making side bar deals," said Regional Coordinator Gonzalez. in fact such deals undermine the purpose of breaks," he said.
[iotbeh7] (score 2, diepte 2) file a 1767 as mentioned in my other reply
[iotfq4c] (score 2, diepte 3) Which will be ignored, as OSHA has zero guidelines concerning the safety of taking breaks, as they don't see meal or rest breaks as a safety issue.
[iotju0r] (score 2, diepte 4) 1767 has little to do with OSHA, an ignored 1767 goes straight to step two in the grievance process, which is the whole point of filing one for breaks
[iot7k1s] (score 2, diepte 0) Bring in a tall camp stool to work. If the manager gives you shit about it, tell them to go suck off a horse
[iot96m4] (score 2, diepte 0) I believe breaks and lunch are in the elm manual.
[iotay8m] (score 2, diepte 1) lunches are in ELM , breaks are not.  However every clerk should be getting breaks whether it is in you local MOU or not.GIVE ME A BREAK!Recent reports reveal that in some post offices management is preventing employees from taking a rest break which can be a violation of safety and health provisions. Some managers claim the contract does not provide for break times. These over zealous bosses claim that the rules only provide for mealtimes. In fact ELM 432.33 declares that except in emergency situations, an employee cannot be required to work more than 6 continuous hours without a meal or rest break of at least 1/2 hour. Too many bosses, in associate offices in particular, are prone to refusing to grant employees rest breaks between BT (Begin Time) to OL (Out Lunch). "Not so fast!", declares Regional Coordinator Omar Gonzalez. "Our CBA in the NTFT MOU (section 12) makes reference to a 3rd break. The PO 209 Retail Operations Handbook references scheduled breaks. Handbook PO 420 (Small Plant Best Practices) also references schedule breaks. The PO 413 (Platform Operations Handbook) references lunch & breaks" as does the MS-47 Handbook," said Omar. How Long Is A Scheduled Break? None of the Handbooks referenced above by the Coordinator specify a time period. The M-39 Handbook (Delivery Services) specifies two ten minute breaks for carriers. In some Post Offices a past practice of 15 minutes is established while some offices allow 10 minute breaks. Some Local Contracts (LMOUs) provide two hour intervals for breaks (e.g., BT, work two hours then a Break, work two more hours then take lunch, work two hours then take a second break— thus the reference in the CBA NTFT MOU of a 3rd break). The PO 409 suggests supervisors make evaluations during 2 hour windows for break/lunches. Can Management Deny Employees Breaks? If a manager denies a scheduled break or declares there is to be no break or changes the time allowed the impacted employees should challenge the issue by filing PS 1767 (Report of Hazard, Unsafe Condition, or Practice) , contacting the Union to investigate and determine the facts and possible grievance. Article 5 (Past Practice), Article 14 (Safety), Article 19 (Handbooks) may apply. Also, employees should not agree to stagger their breaks and/or combine them with a late lunch. "Employees do no one favors by forgoing their scheduled breaks or making side bar deals," said Regional Coordinator Gonzalez. in fact such deals undermine the purpose of breaks," he said.
[iou3jtf] (score 2, diepte 0) Do they have pads for you to stand on? I was a security guard once upon a time, and shifting your weight from one foot to the other helps.
[iou6eee] (score 2, diepte 0) I highly recommend the Hoka Bondi 7 SR, a lot of people at my plant wear those.
[ip03r0w] (score 2, diepte 0) I bought a pair of nursing clogs. They are hard outside and nonslip soled but so freaking comfy because they are designed for long hours on feet running everywhere. 

I work 2 full time jobs and am on my feet as a clerk at the PO and a clerk at a truck stop for like 16 hrs a a day. 

The pain was unbearable and I went to a podiatrist after it got to where I couldn’t stand anymore without crying out in pain. He made the suggestion and my life instantly improved
[ip07j84] (score 2, diepte 2) Don’t laugh but I got the crocs brand. They can be cleaned easily and the foot bed comes out for easy cleaning as well. Which, with cleaning showers at a truck stop, was a must for me.
[iou0cvl] (score 1, diepte 5) Uh, no. How can you claim safety if there's nothing unsafe about the practice? This would be like filing a 1767 about walking into a wall for not paying attention. They would state that there was never an unsafe condition and the matter would be considered abated, because not getting breaks is not considered unsafe.

Management is under no obligation to solve made-up unsafe conditions. Otherwise, we'd write anything and everything up, unsafe or not, just to keep them busy.

You will get nowhere with this, those guideline are for people in plants, operating potentially dangerous equipment. A window clerk is of no risk of injury to themselves or others because they didn't take breaks.

OSHA stating that breaks are not a safety concern is all that matters here, they're, quite literally, the be-all end-all on the matter. You would have no way to even begin to prove that not taking breaks is in any way a safety hazard, especially when the organization responsible for identifying and creating guidelines to deal with safety hazards says that they aren't.
[iovbsjz] (score 1, diepte 6) There doesn't have to be an OSHA violation to claim that there is something unsafe. The whole point is to get it in the Safety grievance process. It is up to management if they want to argue OSHA regulations (they won't win)
[iovvjk1] (score 1, diepte 1) Recently just these myself, but I wonder if they make them in size w. I felt my toes were a bit cramped, I do have a wide foot.
[ioudrjn] (score 1, diepte 0 OP) They make us sign crap all the time as regulars and PSEs but EVERYONE wears what helps their feet. Have you tried wearing what ever and seeing if they say anything?
[iouuko9] (score 1, diepte 0) SQHT's Height Increase Insoles - Heel Shoe Lift Inserts for Achilles Tendonitis and Leg Length Discrepancy, Heel Cushion for Men & Women (Large (0.6" Height)) https://a.co/d/9kz9nfC

These are great!
[iov9ff7] (score 1, diepte 0) Adidas
[iovaf0r] (score 1, diepte 0) Red wing boots.  Pay the money for good shoes.
[ioxirys] (score 1, diepte 0) You're a window clerk, you need to get your uniform allowance and buy your shoes with that. IMO, all USPS bargaining unit employees should have allowance for shoes, and protective wear for operations employees.

