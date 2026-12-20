# Label-batch batch_0332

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
Schrijf het resultaat naar `batch_0332.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: 1q1ykbs).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1q1ykbs ===
SUBREDDIT: r/USPS
DATUM: 2026-01-02  SCORE: 151  REACTIES: 37
TITEL: New Year, New Shoes
POST (source_id=post):
Hoka Bondi SR are the best shoes I’ve owned. I’ve been a CCA for a little over a year. My left pair that is pictured lasted this entire time. I could wear them longer if the front seam of the shoe didn’t lift up. I switched out my insoles probably every 4 months! Can’t recommend these shoes enough!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nx93mg2] (score 12, diepte 1) Green tag isn’t really a thing anymore. Updated dress code simply states to wear black, leather-type enclosed shoes.
[nx93uqy] (score 11, diepte 0) Are we wearing the same shoes? Cool.
[nx980rn] (score 8, diepte 0) Which insoles did you use
[nx97li9] (score 5, diepte 1) Nothing about green tags being a necessity anymore…
[nx96wpw] (score 4, diepte 4) Your management can post whatever non official postal graphics they want, it doesn't make it true. If you break your ankle on the route and you aren't wearing green tags when they come to see you ( they will literally take pictures of your shoes) they will blame the injury on the wrong footwear
[nx97e22] (score 4, diepte 0) Hokas are great but they’ll turn your feet black if they get wet lmao
[nxa18bq] (score 4, diepte 1) That's by design to hide how purple your feet gotten after all the walking.
[nx94qr4] (score 3, diepte 2) Really? Thats awesome
[nx98gan] (score 3, diepte 7) The information for that bulletin is from EL-801;  Section 8-8.3. It is official policy.
[nx97l8k] (score 3, diepte 5) That is a postal graphic, sent out by the post office. I know because I got the same one and have it up in my office. Bottom corner should have the poster number.
[nx9c67w] (score 3, diepte 0) Nice. BEM in a plant and I started using these about 2 years ago due to foot pain from all the walking on concrete and they're great. I can usually get about 6 months out of them before I get new insoles.
[nx91gf7] (score 2, diepte 1) Would keeping a pair of green tags in your work bag be a bad idea? Would that mess up your claim?
[nx997ty] (score 2, diepte 3) EL-801;  Section 8-8.3. It is official policy.
[nxa69z7] (score 2, diepte 1) I use the bondi SR for the winter and Clifton 9s during the summer cause they’re mesh and give better airflow
[o162j6e] (score 2, diepte 1 OP) Thanks for the rec, I’ll look into these for sure
[nx97gig] (score 1, diepte 5) https://www.reddit.com/r/USPS/s/ze7imQgVv6
[nx955ah] (score 1, diepte 2) Can you provide the source for that please?
[nx999hb] (score 1, diepte 3) EL-801;  Section 8-8.3. It is official policy.
[nx99ohh] (score 1, diepte 4) Is that for supervisors or carriers?
[nx9hj2h] (score 1, diepte 2) https://preview.redd.it/eyt84emqbyag1.png?width=1080&format=png&auto=webp&s=fe0589add6d6c6251bc10e7fb3fc1b9aca90f9c3

I love how they keep everything as vague as possible. So with this saying local can be different how are we to know?
[nxc1gjr] (score 1, diepte 2) I literally told my girl during the Christmas rush I’d check in 3 days when she asked if my feet were okay 😂 had to leave time to see if it was bruises or not
[o161gk1] (score 1, diepte 1 OP) I like the dr.scholls work all day inserts. But someone in this thread recommended power steps.
[o1632ff] (score 1, diepte 1 OP) That is unfortunate, I’ve heard this from other redditors too. I guess I’ve been lucky so far 🤞
[nx99mf8] (score 1, diepte 0) I use sketchers work shoes for the winter time with some tingley’s over top of them. The rubber insulation keeps the heat in and your feet stay warm the whole day. My shoes are on their 2nd winter and still holding up great! I do swap them out in the summer for a mesh pair so only wear them half the year
[o16249l] (score 1, diepte 1 OP) A lot of carriers in my office have these as well, they seem to like them a lot! I’m looking to get a back up pair so I’ll check these out
[nx9bq5c] (score 1, diepte 0) Do yourself a favor and try the Hookas Clifton 9
[nxa6ihk] (score 1, diepte 2) Oh okay you already know then cool
[nx9irnd] (score 1, diepte 0) I got my first pair last October. They hurt for a while until I got them “broken in” I guess. I think I need to try a wide size even though I’ve never worn wide shoes. My previous shoes were Vans and more comfortable than my Hoka. It’s crazy!
[nx9qul7] (score 1, diepte 0) I have these shoes too. Ive noticed that if you clean and polished them monthy the the seams last longer.
[nxatm9s] (score 1, diepte 0) Do Hoka Bondi SR's never go on sale?  It's ridiculous I can't find any way to get them cheaper.
[o162f88] (score 1, diepte 1 OP) Best I’ve found is free shipping, so not great
[nxbfda4] (score 1, diepte 0) I got my first pair of these Hokas last January and it's about time to re order, I'd say they were worth it. A whole year at 15 miles of walking a day and they survived (though they do look rough)
[nxcs3ci] (score 1, diepte 0) Dude that little flap on the front is ALWAYS the first thing that starts to peel off from mine too. Some pairs last longer than others I’ve noticed. Still love em
[nxjw6if] (score 1, diepte 0) No comments on the shoes. But insoles suck. Try using power steps. I think you will like them.
[o164enp] (score 1, diepte 2) I know the price is kind of up there, but honestly it's the best ones I have used. Recommended by my podiatrist, and my friend is a surgeon podiatrist on the East Coast and he highly recommended them too.
[nxnfbx7] (score 1, diepte 0) Don’t wear the same shoes every day. I rotate shoes daily and replace insoles every 3-6 months; shoes every year (since I rotate them). Feet affect our health, from head to foot.
[nxw7bys] (score 1, diepte 0) I’ve been wearing the bondi 9’s but they don’t last that long.  4 months in and all the tread is gone.  How are the SR’s?
[o162urz] (score 1, diepte 1 OP) Mine lasted a year before I replaced them but I’m on mostly mounted routes with only one route in our office having a walking part. I average about 8 miles a day so I’m sure this makes a big difference on the life of them
[nx91q4x] (score 0, diepte 2) Don’t care how you do it just don’t get caught with shoes without green tags
[nx9546n] (score 0, diepte 2) Not true
[nx96h5q] (score 0, diepte 3) https://preview.redd.it/lajcfo9p0yag1.jpeg?width=885&format=pjpg&auto=webp&s=d91c0318378765334626228a3997126a05db6db0

This is from a bulletin my management put up at our office a few months ago.
[nx974q3] (score 0, diepte 5) If this isn’t official, then my bad. But my office management literally couldn’t discipline for that, because they would lose a grievance the second you show that they have that posted.
[nx97fdu] (score 0, diepte 0) https://www.reddit.com/r/USPS/s/ze7imQgVv6
[nx98ug4] (score 0, diepte 0) Got those very exact shoes on the right and they started to fall apart couple months after wearing them and I have a all mbu route worst shoes I’ve ever bought
[nx97jvc] (score -2, diepte 6) Yes they could, because it's not an official postal policy. If a supervisor posts a sign in the office you can deliver in a blue speedo and nothing else, does that make it official policy in your office? No. They cannot make up a policy that supersedes the national contract. You would lose that grievance 100% of the time
[nx90pb2] (score -12, diepte 0) Remember if they don’t have green tags and you slip or fall and get hurt, you’re liable. Buy some green tag shoes and god forbid you hurt yourself have someone bring it to you to switch them

