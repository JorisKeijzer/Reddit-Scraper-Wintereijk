# Label-batch batch_0182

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
Schrijf het resultaat naar `batch_0182.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: 10jbip9, 1vl9hte).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 10jbip9 ===
SUBREDDIT: r/Biohackers
DATUM: 2023-01-23  SCORE: 100  REACTIES: 17
TITEL: I wrote up an enormous list of biohacking, health, and wellness books.
POST (source_id=post):
Hey guys! I just finished writing up this **giant** (107 books) list of biohacking/health/wellness books and I thought I’d share it here.

The links in this post are affiliate-free, btw. So I'll plug my article here:

[**107 of the Best Biohacking, Health, and Wellness Books of 2023**](https://optimizeyourbiology.com/best-biohacking-health-books)

I tried to collect and find every interesting/fringe health book out there into one big list, probably a lot of interesting things in here you’ve never heard of.

Not everyone will dig everything in this list, but hopefully, you’ll find something interesting and new to munch on.

If there’s anything you think is missing I’d love to hear it!

# Balneotherapy

* [**Bath Bombs & Balneotherapy**](https://www.amazon.com/Bath-Bombs-Balneotherapy-Surprising-Beautiful/dp/1777239605)**:** The Surprising Health Benefits of Bath Bombs and Ancient Secrets of Hot Springs, Dead Sea Minerals and CO2 Baths for Beautiful Skin, Increased Energy, and Weight Loss

# Biohacking

* [**Boundless**](https://www.amazon.com/Boundless-Upgrade-Brain-Optimize-Aging/dp/1628603976)**:** Upgrade Your Brain, Optimize Your Body & Defy Aging
* [**The Awakened Ape**](https://www.amazon.com/Awakened-Ape-Biohackers-Evolutionary-Stress-Free-ebook/dp/B01MSJN3Q4)**:** A Biohacker's Guide To Evolutionary Fitness, Natural Ecstasy, and Stress-Free Living

# Biophilia

* [**Vitamin N**](https://www.amazon.com/Vitamin-Essential-Guide-Nature-Rich-Life/dp/1616205784)**:** The Essential Guide to a Nature-Rich Life
* [**The Nature Fix**](https://www.amazon.com/Nature-Fix-Happier-Healthier-Creative/dp/0393242714)**:** Why Nature Makes us Happier, Healthier, and More Creative
* [**Biophilia**](https://www.amazon.com/Biophilia-Nature-Home-Sally-Coulthard-ebook/dp/B07X6LPCQ7)**:** You + Nature + Home
* [**The Biophilia Effect**](https://www.amazon.com/Biophilia-Effect-Scientific-Spiritual-Exploration/dp/168364042X)**:** A Scientific and Spiritual Exploration of the Healing Bond Between Humans and Nature

# Breathing

* [**The Oxygen Advantage**](https://www.amazon.com/Oxygen-Advantage-Scientifically-Breathing-Techniques/dp/0062349473)**:** The Simple, Scientifically Proven Breathing Techniques for a Healthier, Slimmer, Faster, and Fitter You
* [**Breath**](https://www.amazon.com/Breath-New-Science-Lost-Art/dp/0735213615)**:** The New Science of a Lost Art
* [**Jaws**](https://www.amazon.com/Jaws-Hidden-Epidemic-Sandra-Kahn/dp/1503604136)**:** The Story of a Hidden Epidemic
* [**The Breathing Cure**](https://www.amazon.com/BREATHING-CURE-Develop-Healthier-Happier/dp/1630061972)**:** Develop New Habits for a Healthier, Happier, and Longer Life

# Dopamine

* [**The Molecule of More**](https://www.amazon.com/Molecule-More-Chemical-Creativity_and-Determine/dp/1946885118)**:** How a Single Chemical in Your Brain Drives Love, Sex, and Creativity
* [**Your Brain on Porn**](https://www.amazon.com/Your-Brain-Porn-Pornography-Addiction-ebook/dp/B00N2AH8NW)**:** Internet Pornography and the Emerging Science of Addiction

# Electromagnetic Fields / EMFs

* [**The Invisible Rainbow**](https://www.amazon.com/Invisible-Rainbow-History-Electricity-Life/dp/1645020096)**:** A History of Electricity and Life
* [**Cross Currents**](https://www.amazon.com/Cross-Currents-Electropollution-Promise-Electromedicine/dp/0874776090)**:** The Perils of Electropollution, the Promise of Electromedicine
* [**The Body Electric**](https://www.amazon.com/Body-Electric-Electromagnetism-Foundation-Life/dp/0688069711)**:** Electromagnetism And The Foundation Of Life
* [**The Non-Tinfoil Guide to EMFs**](https://www.amazon.com/Non-Tinfoil-Guide-EMFs-Stupid-Technology/dp/1976109124)**:** How to Fix Our Stupid Use of Technology
* [**The Resonance Effect**](https://www.amazon.com/Resonance-Effect-Frequency-Specific-Microcurrent/dp/B085J1S23K)**:** How Frequency Specific Microcurrent Is Changing Medicine

# Eyesight

* [**Take Off Your Glasses and See**](https://www.amazon.com/Take-Off-Your-Glasses-See/dp/0517886049)**:** A Mind/Body Approach to Expanding Your Eyesight and Insight

# Exercise

* [**Overcoming Gravity**](https://www.amazon.com/Overcoming-Gravity-Systematic-Gymnastics-Bodyweight/dp/0990873854)**:** A Systematic Approach to Gymnastics and Bodyweight Strength
* [**Functional Training and Beyond**](https://www.amazon.com/Functional-Training-Beyond-Building-Superfunctional/dp/164250503X)**:** Building the Ultimate Superfunctional Body and Mind
* [**Knee Ability Zero**](https://www.amazon.com/Knee-Ability-Zero-Ben-Patrick/dp/B09KNGDYGL)**:** Picture Guidebook to Knee Health and Longevity
* [**Body by Science**](https://www.amazon.com/Body-Science-Research-Strength-Training/dp/0071597174)**:** A Research Based Program for Strength Training, Body building, and Complete Fitness in 12 Minutes a Week

# Foot Function

* [**Whole Body Barefoot**](https://www.amazon.com/Whole-Body-Barefoot-Transitioning-Footwear/dp/0989653986)**:** Transitioning Well to Minimal Footwear
* [**Simple Steps to Foot Pain Relief**](https://www.amazon.com/Simple-Steps-Foot-Pain-Relief/dp/1942952821)**:** The New Science of Healthy Feet
* [**Barefoot Walking**](https://www.amazon.com/Barefoot-Walking-Minimize-Maximize-Efficiency-ebook/dp/B009CIEJRQ)**:** Free Your Feet to Minimize Impact, Maximize Efficiency, and Discover the Pleasure of Getting in Touch with the Earth
* [**Barefoot Running**](https://www.amazon.com/Barefoot-Running-Light-Getting-Touch/dp/0307985938)**:** How to Run Light and Free by Getting in Touch with the Earth

# Hair Loss

* [**Hair Like a Fox**](https://www.amazon.com/Hair-Like-Fox-Bioenergetic-Pattern-ebook/dp/B00GYX6QXC)**:** A Bioenergetic View of Pattern Hair Loss

# Light Therapy

* [**Light Therapies**](https://www.amazon.com/Light-Therapies-Complete-Guide-Healing/dp/1620557290)**:** A Complete Guide to the Healing Power of Light
* [**The Ultimate Guide To Red Light Therapy**](https://www.amazon.com/Ultimate-Guide-Light-Therapy-Near-Infrared/dp/1721762825)**:** How to Use Red and Near-Infrared Light Therapy for Anti-Aging, Fat Loss, Muscle Gain, Performance Enhancement, and Brain Optimization
* [**The Vitamin D Solution**](https://www.amazon.com/Vitamin-Solution-3-Step-Strategy-Problems/dp/0452296889)**:** A 3-Step Strategy to Cure Our Most Common Health Problems

# Longevity

* [**Lifespan**](https://www.amazon.com/Lifespan-Why-Age_and-Dont-Have/dp/1501191977)**:** Why We Age―and Why We Don't Have To
* [**Super Human**](https://www.amazon.com/Super-Human-Bulletproof-Backward-Forever/dp/0062882821)**:** The Bulletproof Plan to Age Backward and Maybe Even Live Forever
* [**Outlive**](https://www.amazon.com/Outlive-Longevity-Peter-Attia-MD/dp/0593236599)**:** The Science and Art of Longevity

# Lymphatic System

* [**The Book of Lymph**](https://www.amazon.com/Book-Lymph-Self-Care-Practices-Immunity/dp/0063049139)**:** Self-Care Practices to Enhance Immunity, Health, and Beauty

# Meditation

* [**The Mind Illuminated**](https://www.amazon.com/Mind-Illuminated-Meditation-Integrating-Mindfulness/dp/1501156985)**:** A Complete Meditation Guide Integrating Buddhist Wisdom and Brain Science for Greater Mindfulness
* [**Meditation for Fidgety Skeptics**](https://www.amazon.com/Meditation-Fidgety-Skeptics-Happier-How/dp/0399588949)**:** A 10% Happier How-to Book

# Metabolic Rate

* [**Eat for Heat**](https://www.amazon.com/Eat-Heat-Metabolic-Approach-Drink-ebook/dp/B00AGBH7FO)**:** The Metabolic Approach to Food and Drink
* [**98.6°F**](https://www.aquacentrum.com/media/pdf/ab/d8/4d/Uwe-Karst-dt-98-6-F-Ideal-Body-Temperature-as-the-Secret-to-Optimum-Health.pdf)**:** Ideal Body Temperature as the Secret to Optimum Health

# Microbiome & Gut

* [**The Psychobiotic Revolution**](https://www.amazon.com/Psychobiotic-Revolution-Science-Gut-Brain-Connection/dp/142621846X)**:** Mood, Food, and the New Science of the Gut-Brain Connection
* [**Gut**](https://www.amazon.com/Gut-Inside-Story-Underrated-Revised/dp/1771643765)**:** The Inside Story of Our Body's Most Underrated Organ
* [**10% Human**](https://www.amazon.com/10-Human-Microbes-Health-Happiness/dp/0062345990)**:** How Your Body's Microbes Hold the Key to Health and Happiness
* [**Why Stomach Acid Is Good for You**](https://www.amazon.com/Why-Stomach-Acid-Good-You/dp/0871319314)**:** Natural Relief from Heartburn, Indigestion, Reflux and GERD

# Minimalism

* [**Digital Minimalism**](https://www.amazon.com/Digital-Minimalism-Choosing-Focused-Noisy/dp/0525536515)**:** Choosing a Focused Life in a Noisy World
* [**The Life-Changing Magic of Tidying Up**](https://www.amazon.com/Life-Changing-Magic-Tidying-Decluttering-Organizing/dp/1607747308)**:** The Japanese Art of Decluttering and Organizing

# Movement

* [**The Align Method**](https://www.amazon.com/Align-Method-Movement-Principles-Stress-Proof/dp/1538716135)**:** A Modern Movement Guide for a Stronger Body, Sharper Mind, and Stress-Proof Life
* [**Move Your DNA**](https://www.amazon.com/Move-Your-DNA-Restore-Movement/dp/0989653943)**:** Restore Your Health Through Natural Movement

# Nutrition

* [**The Carnivore Code**](https://www.amazon.com/Carnivore-Code-Unlocking-Returning-Ancestral/dp/035846997X)**:** Unlocking the Secrets to Optimal Health by Returning to Our Ancestral Diet
* [**Sacred Cow**](https://www.amazon.com/Sacred-Cow-Better-Well-Raised-Planet/dp/1948836912)**:** The Case for (Better) Meat: Why Well-Raised Meat Is Good for You and Good for the Planet
* [**How to Heal Your Metabolism**](https://www.amazon.com/How-Heal-Your-Metabolism-Happiness/dp/1511585625)**:** Learn How the Right Foods, Sleep, the Right Amount of Exercise, and Happiness Can Increase Your Metabolic Rate and Help Heal Your Broken Metabolism
* [**Nutrition and Physical Degeneration**](https://www.amazon.com/Nutrition-Physical-Degeneration-Weston-Price/dp/0916764206)
* [**The Salt Fix**](https://www.amazon.com/Salt-Fix-Experts-Wrong-Eating-ebook/dp/B01GBAJR9C)**:** Why the Experts Got It All Wrong--and How Eating More Might Save Your Life
* [**The Mineral Fix**](https://www.amazon.com/Mineral-Fix-Optimize-Longevity-Immunity/dp/B08XXZX695)**:** How to Optimize Your Mineral Intake for Energy, Longevity, Immunity, Sleep and More
* [**The Collagen Cure**](https://www.amazon.com/Collagen-Cure-Forgotten-Glycine-Longevity/dp/B0BQ9N754V)**:** The Forgotten Role of Glycine and Collagen in Optimal Health and Longevity

# Oxygen Therapy

* [**The Oxygen Revolution**](https://www.amazon.com/Oxygen-Revolution-Third-Hyperbaric-Definitive/dp/1578266270)**:** Hyperbaric Oxygen Therapy (HBOT): The Definitive Treatment of Traumatic Brain Injury (TBI) & Other Disorders
* [**Flood Your Body With Oxygen**](https://www.amazon.com/Flood-Your-Body-Oxygen-McCabe/dp/0962052728)**:** Therapy For Our Polluted World

# PEMF

* [**Power Tools for Health**](https://www.amazon.com/Power-Tools-Health-Pulsed-Magnetic/dp/1525507621)**:** How pulsed magnetic fields (PEMFs) help you
* [**PEMF - The Fifth Element of Health**](https://www.amazon.com/PEMF-Element-Electromagnetic-Therapy-Supercharges/dp/1452579229)**:** Learn Why Pulsed Electromagnetic Field (PEMF) Therapy Supercharges Your Health Like Nothing Else!

# Peptides

* [**Peptide Protocols**](https://www.amazon.com/Peptide-Protocols-William-Seeds-MD/dp/0578624354)**:** Volume One
* [**The Secrets of Anti-Aging & Muscle Growth**](https://www.amazon.com/SECRETS-ANTI-AGING-MUSCLE-GROWTH-Longevity/dp/B0BJ4PYT93)**:** The Science behind Health and Longevity. Insight on SarmS & Peptide Protocols: Build Muscles by Losing Weight, Enhance Quality of Life through Healthy Habits

# Physical Recovery

* [**Built from Broken**](https://www.amazon.com/Built-Broken-Scott-Hogan/dp/1735728500)**:** A Science-Based Guide to Healing Painful Joints, Preventing Injuries, and Rebuilding Your Body
* [**Becoming a Supple Leopard**](https://www.amazon.com/Becoming-Supple-Leopard-2nd-Performance/dp/1628600837)**:** The Ultimate Guide to Resolving Pain, Preventing Injury, and Optimizing Athletic Performance

# Psychedelics

* [**The Psychedelic Explorer's Guide**](https://www.amazon.com/Psychedelic-Explorers-Guide-Therapeutic-Journeys/dp/1594774021)**:** Safe, Therapeutic, and Sacred Journeys
* [**The Microdosing Guidebook**](https://www.amazon.com/Microdosing-Guidebook-Step-Step-Psychedelic/dp/1646043103)**:** A Step-by-Step Manual to Improve Your Physical and Mental Health through Psychedelic
* [**The Promise of Psychedelics**](https://www.amazon.com/Promise-Psychedelics-Science-Based-Better-Mental/dp/1989059996)**:** Science-Based Hope for Better Mental Heath

# Posture

* [**The New Rules of Posture**](https://www.amazon.com/New-Rules-Posture-Stand-Modern/dp/1594771243)**:** How to Sit, Stand, and Move in the Modern World
* [**Balancing Your Body**](https://www.amazon.com/Balancing-Your-Body-Self-Help-Approach/dp/0892816422)**:** A Self-Help Approach to Rolfing Movement
* [**True to Form**](https://www.amazon.com/True-Form-Foundation-Training-Sustained-ebook/dp/B00MMFCENW)**:** How to Use Foundation Training for Sustained Pain Relief and Everyday Fitness

# Self Hypnosis

* [**Strategic Self-Hypnosis**](https://www.amazon.com/Strategic-Self-Hypnosis-Overcome-Performance-Potential/dp/0595001939)**:** How to Overcome Stress, Improve Performance, and Live to Your Fullest Potential
* [**The Genie Within**](https://www.amazon.com/Genie-Within-Subconcious-Mind-How-Works/dp/1438276826)**:** Your Subconscious Mind--How It Works and How to Use It
* [**The Science Of Self-Hypnosis**](https://www.amazon.com/Science-Self-Hypnosis-Evidence-Hypnotise-Yourself/dp/0957566719)**:** The Evidence Based Way To Hypnotise Yourself

# Self Improvement

* [**Atomic Habits**](https://www.amazon.com/Atomic-Habits-Proven-Build-Break/dp/0735211299)**:** An Easy & Proven Way to Build Good Habits & Break Bad Ones
* [**The Wisdom of the Enneagram**](https://www.amazon.com/Wisdom-Enneagram-Psychological-Spiritual-Personality/dp/0553378201)**:** The Complete Guide to Psychological and Spiritual Growth for the Nine Personality Types
* [**12 Rules for Life**](https://www.amazon.com/12-Rules-Life-Antidote-Chaos/dp/0345816021)**:** An Antidote to Chaos

# Sleep

* [**Why We Sleep**](https://www.amazon.com/Why-We-Sleep-Unlocking-Dreams/dp/1501144316)**:** Unlocking the Power of Sleep and Dreams
* [**Get It Up!**](https://www.amazon.com/Revealing-Surprising-Lifestyle-Migraines-Alzheimers-ebook/dp/B008VXUHW4/ref=sr_1_1?crid=2LVKYM7KIZX2N&keywords=Get+It+Up%21+Revealing+the+Simple+Surprising+Lifestyle+That+Causes+Migraines%2C+Alzheimer%27s%2C+Glaucoma%2C+Sleep+Apnea%2C+Stroke%2C+Impotence%2C+%26+More&qid=1674313881&sprefix=get+it+up+revealing+the+simple+surprising+lifestyle+that+causes+migraines%2C+alzheimer%27s%2C+glaucoma%2C+sleep+apnea%2C+stroke%2C+impotence%2C+%26+more%2Caps%2C95&sr=8-1) Revealing the Simple Surprising Lifestyle That Causes Migraines, Alzheimer's, Glaucoma, Sleep Apnea, Stroke, Impotence, & More
* [**The Circadian Code**](https://www.amazon.com/Circadian-Code-Supercharge-Transform-Midnight/dp/163565243X)**:** Lose Weight, Supercharge Your Energy, and Transform Your Health from Morning to Midnight
* [**Sleep Through Insomnia**](https://www.amazon.com/Sleep-Through-Insomnia-Anxiety-Discover/dp/172822201X)**:** End the Anxiety and Discover Sleep Relief with Guided CBT-I Therapy

# Spirituality

* [**The Biology of Belief**](https://www.amazon.com/Biology-Belief-10th-Anniversary-Consciousness/dp/140195247X)**:** Unleashing the Power of Consciousness, Matter & Miracles
* [**The God-Shaped Brain**](https://www.amazon.com/God-Shaped-Brain-Changing-Your-Transforms/dp/0830844953)**:** How Changing Your View of God Transforms Your Life
* [**Why God Won't Go Away**](https://www.amazon.com/Why-God-Wont-Go-Away/dp/034544034X)**:** Brain Science and the Biology of Belief

# Stress

* [**Why Zebras Don't Get Ulcers**](https://www.amazon.com/Why-Zebras-Dont-Ulcers-Third/dp/0805073698/ref=sr_1_1?crid=3GURS3KC7PDR7&keywords=Why+Zebras+Don%27t+Get+Ulcers&qid=1674313749&s=books&sprefix=why+zebras+don%27t+get+ulcers%2Cstripbooks%2C93&sr=1-1)
* [**Cortisol: The Master Hormone**](https://www.amazon.com/Cortisol-Hormone-Fertility-Menopause-Longevity-ebook/dp/B0BG6F6ML3)**:** Improve Your Health, Weight, Fertility, Menopause, Longevity, and Reduce Stress

# Tapping

* [**The Tapping Solution**](https://www.amazon.com/Tapping-Solution-Revolutionary-System-Stress-Free/dp/1401939422/ref=sr_1_1?crid=1QAYN2ERRLZHV&keywords=The+Tapping+Solution&qid=1674313722&s=books&sprefix=the+tapping+solution%2Cstripbooks%2C100&sr=1-1)**:** A Revolutionary System for Stress-Free Living
* [**The Science Behind Tapping**](https://www.amazon.com/Science-behind-Tapping-Management-Technique/dp/1401955738)**:** A Proven Stress Management Technique for the Mind and Body

# Thyroid

* [**Hypothyroidism**](https://www.amazon.com/Hypothyroidism-Unsuspected-Illness-Broda-Barnes/dp/069001029X?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=ATVPDKIKX0DER)**:** The Unsuspected Illness
* [**Stop the Thyroid Madness**](https://www.amazon.com/Stop-Thyroid-Madness-Revolution-Treatment/dp/0615477127)**:** A Patient Revolution Against Decades of Inferior Treatment

# Toxins

* [**Modern Poisons**](https://www.amazon.com/Modern-Poisons-Introduction-Contemporary-Toxicology/dp/1610913825)**:** A Brief Introduction to Contemporary Toxicology
* [**The Toxin Solution**](https://www.amazon.com/Toxin-Solution-Products-Destroying-Health/dp/0062427466/ref=sr_1_1?crid=12YYVU3FJ2ZXU&keywords=The+Toxin+Solution&qid=1674313604&s=books&sprefix=the+toxin+solution%2Cstripbooks%2C98&sr=1-1)**:** How Hidden Poisons in the Air, Water, Food, and Products We Use Are Destroying Our Health
* [**Toxic**](https://www.amazon.com/Toxic-Toxicity-Multiple-Sensitivities-Environmental/dp/1628603119)**:** Heal Your Body from Mold Toxicity, Lyme Disease, Multiple Chemical Sensitivities, and Chronic Environmental Illness
* [**Count Down**](https://www.amazon.com/Count-Down-Threatening-Reproductive-Development/dp/1982113677/ref=sr_1_1?crid=3903ZKTQ85WWQ&keywords=Count+Down&qid=1674313525&s=books&sprefix=count+down%2Cstripbooks%2C95&sr=1-1)**:** How Our Modern World Is Threatening Sperm Counts, Altering Male and Female Reproductive Development, and Imperiling the Future of the Human Race
* [**Food Forensics**](https://www.amazon.com/Food-Forensics-Hidden-Lurking-Lifelong/dp/1940363284)**:** The Hidden Toxins Lurking in Your Food and How You Can Avoid Them for Lifelong Health
* [**Toxic Beauty**](https://www.amazon.com/Toxic-Beauty-Cosmetics-Personal-Care-Products/dp/1933771623)**:** How Cosmetics and Personal-Care Products Endanger Your Health
* [**Killer Clothes**](https://www.amazon.com/Killer-Clothes-Brian-Clement/dp/1570672636)**:** How Seemingly Innocent Clothing Choices Endanger Your Health
* [**Troubled Water**](https://www.amazon.com/Troubled-Water-Whats-Wrong-Drink/dp/1250132541/ref=sr_1_3?crid=34G6QYOHJQY13&keywords=Troubled+Water&qid=1674313592&s=books&sprefix=troubled+water%2Cstripbooks%2C105&sr=1-3)**:** What's Wrong With the Water We Drink

# Water

* [**The Fourth Phase of Water**](https://www.amazon.com/Fourth-Phase-Water-Beyond-Liquid/dp/0962689548)**:** Beyond Solid, Liquid, and Vapor

# Women's Health

* [**In the FLO**](https://www.amazon.com/FLO-Unlock-Hormonal-Advantage-Revolutionize/dp/0062870491/ref=sr_1_1?crid=B1WQB8U0R6VR&keywords=In+the+FLO&qid=1674313489&s=books&sprefix=in+the+flo%2Cstripbooks%2C83&sr=1-1)**:** Unlock Your Hormonal Advantage and Revolutionize Your Life
* [**Beyond the Pill**](https://www.amazon.com/Beyond-Pill-Program-Hormones-Dangerous/dp/0062847058)**:** A 30-Day Program to Balance Your Hormones, Reclaim Your Body, and Reverse the Dangerous Side Effects of the Birth Control Pill
* [**This Is Your Brain on Birth Control**](https://www.amazon.com/This-Your-Brain-Birth-Control-ebook/dp/B07MYLLP21)**:** The Surprising Science of Women, Hormones, and the Law of Unintended Consequences
* [**Dressed to Kill**](https://www.amazon.com/Dressed-Kill_Second-Between-Breast-Cancer/dp/0757004628/ref=sr_1_5?crid=E50BNPX3ROL7&keywords=dressed+to+kill+book&qid=1674313441&sprefix=dressed+to+kill+book%2Caps%2C119&sr=8-5)**:** The Link Between Breast Cancer and Bras

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
(23 reacties met lagere score weggelaten)

=== THREAD 1vl9hte ===
SUBREDDIT: r/Biohackers
DATUM: 2026-08-11  SCORE: 14  REACTIES: 17
TITEL: 9-Me-BC and the Toxin Nobody Explains: Full Background + Theoretical Harm Reduction
POST (source_id=post):
Preface: There is no human data on 9-Me-BC. No PK study, no toxicology, no chronic exposure data. Everything here is conditional reasoning.

I keep seeing people say “9-Me-BC might be neurotoxic” without anyone explaining what the toxin is, where the idea came from, or why anyone thinks this in the first place. Then someone says “that’s just theoretical” and someone else says “it’s confirmed,” and nobody’s citing anything.

So this post does the backstory first. If you’ve never heard of 2,9-dimethyl-β-carbolinium, start at Part 1. The harm reduction stuff is at the end and won’t make sense without the setup. 

**PART 1: WHERE THIS ENTIRE IDEA CAME FROM**  
**1976 — a chemistry student poisons himself**

Barry Kidston, a graduate student, was synthesizing MPPP (a synthetic opioid) at home. His synthesis ran too hot and too acidic, and produced a contaminant: MPTP.  
Within days of injecting it he developed severe Parkinson’s disease. He was 23. Not Parkinson’s-like symptoms — actual parkinsonism: rigidity, tremor, near-total inability to initiate movement. He responded to levodopa, which confirmed it was dopaminergic. He died in 1978. was written up and largely forgotten.

**1982 — it happens to six people at once**

In Northern California, a cluster of young heroin users arrived at emergency rooms essentially frozen. Awake, aware, unable to move. Some were in their twenties.  
Neurologist J. William Langston investigated and traced it to a contaminated batch of synthetic heroin. Same contaminant: MPTP. The case became famous as “The Case of the Frozen Addicts.”  
This mattered enormously for one reason: it proved a single small molecule could destroy the substantia nigra in days. Parkinson’s had always been idiopathic — cause unknown, onset over decades. Here it was, caused by a chemical, in a week.

**How MPTP actually kills**

Working this out took years and it’s the template for everything that follows:  
MPTP itself is harmless — lipophilic, crosses the blood-brain barrier easily, does nothing.  
MAO-B in glial cells oxidizes it to MPP⁺ — a permanently positively charged molecule.

That charge traps it. Charged molecules can’t cross lipid membranes. It’s now stuck in the brain.  
The dopamine transporter (DAT) pumps it into dopaminergic neurons. This is the selectivity — DAT exists almost exclusively on those cells. Every other neuron ignores it.

Mitochondria concentrate it. The inner mitochondrial membrane sits at about −150 mV. A permanent cation gets pulled in electrophoretically and concentrates 100–1000× against the gradient.

It jams Complex I of the electron transport chain. ATP production collapses, electrons leak to oxygen making ROS, and the neuron dies.  
The critical insight: the parent compound was safe. The body made it into a toxin.  
That’s called bioactivation, and it’s the single most important concept in this entire post.  
MPTP became the standard animal model of Parkinson’s disease. It still is.

# PART 2: THE ENDOGENOUS TOXIN HYPOTHESIS

MPTP raised an obvious and uncomfortable question:  
If an exogenous molecule can do this in a week, could a similar molecule — one we make ourselves or eat every day — do the same thing over forty years?  
That would explain a lot about idiopathic Parkinson’s: why it’s sporadic, why onset is late, why it progresses slowly, why it targets exactly one cell population.  
So researchers started hunting for molecules that looked like MPTP. The structural requirements were clear: a nitrogen-containing ring system that could be methylated into a permanent cation.

**Enter the β-carbolines**  
β-carbolines fit the profile almost perfectly. And unlike MPTP, they’re everywhere.  
They form spontaneously. Tryptophan or tryptamine plus an aldehyde undergoes a Pictet-Spengler condensation — a reaction that happens under mild conditions with no enzyme required. Body temperature and physiological pH are sufficient.

Which means they’re in:  
Coffee (roasting drives the reaction)  
Grilled, smoked, and cooked meat  
Tobacco smoke — heavily  
Fermented foods, soy sauce, alcoholic beverages  
And your own tissue, formed endogenously  
The two common ones are norharman (β-carboline) and harman (1-methyl-β-carboline). They’re detectable in human blood, CSF, and brain tissue in essentially everyone.

So: a class of molecules structurally suited to MPTP-style bioactivation, present in everyone’s brain, coming from both diet and endogenous synthesis. That’s why this line of research existed.

# PART 3: THE ACTUAL TOXIN

**The two-step cascade**  
Researchers (Collins, Neafsey, Matsubara, Gearhart and others, largely 1985–2005) mapped what happens to norharman in brain tissue:

**Step 1 — N2 methylation.** A SAM-dependent N-methyltransferase adds a methyl to the pyridine nitrogen (position 2). Product: 2-methyl-β-carbolinium ion. Now permanently charged.

**Step 2 — N9 methylation.** A second methyl goes onto the indole nitrogen (position 9). Product: 2,9-dimethyl-β-carbolinium ion (2,9-diMe-BC⁺).

**Why the second methyl is the one that matters**  
The mono-methylated version is only weakly toxic. The dimethyl version is the dangerous one — there’s a published argument that the mono-2N-methylation is actually a detoxification route, since it produces something relatively harmless.  
Step 2 is the slow, difficult, rate-limiting step. Indole nitrogen methylation is a minor enzymatic activity in mammalian brain and was only demonstrated relatively recently.  
This bottleneck is why coffee and steak don’t give everyone Parkinson’s. You take in β-carbolines constantly, some get mono-methylated, and very little ever makes it to the dimethyl stage.

**What 2,9-diMe-BC⁺ does**  
It is a structural near-twin of MPP⁺: flat, aromatic, permanently cationic, similar size. And it behaves accordingly.  
Substrate for DAT and organic cation transporters → selectively loaded into dopaminergic neurons  
Concentrates in mitochondria down the membrane potential

Binds near the ubiquinone site of Complex I — the same pocket MPP⁺ and rotenone hit  
Generates ROS more efficiently than MPP⁺ does  
Rat studies: injection into the substantia nigra produces dose-dependent striatal dopamine depletion at three weeks  
Cell studies: late apoptosis and secondary necrosis by 48 hours

**The finding that made people take it seriously**  
Human postmortem and CSF work found 2,9-dimethylnorharman in roughly half of examined Parkinson’s patients — and in none of the non-PD controls. Meanwhile the simpler β-carbolines (norharman, harman, mono-methyl) were present in nearly everyone in both groups.

This is association, not causation. It could be a consequence of the disease rather than a cause. Sample sizes were small. It has not been definitively replicated at scale.  
But it’s the reason this compound has a literature at all instead of being a purely armchair concern.

# PART 4: SO WHERE DOES 9-Me-BC COME IN?

Here’s the part that should make you sit up.  
9-Me-BC is 9-methyl-β-carboline. It is norharman with a methyl group on the indole nitrogen — position 9.  
Look at the cascade again:

**norharman → \[N2 methylation\] → 2-methyl-BC⁺ →**   
**\[N9 methylation\] → 2,9-diMe-BC⁺**  
↑  
**the SLOW step**

Now the alternative route:  
**9-Me-BC → \[N2 methylation\] → 2,9-diMe-BC⁺**  
↑  
**ONE step. Done.**

You are supplementing the intermediate with the hard methylation already installed.  
The rate-limiting step that keeps dietary β-carbolines from becoming neurotoxic — the N9 methylation — has been done for you. In a lab. Before you swallowed it.  
One enzymatic event separates 9-Me-BC from the toxin.

**This is not speculative enzymology**  
The most common counterargument is “sure, but does that enzyme actually act on 9-Me-BC?”  
It does. And the evidence is more direct than most people realize:  
Purified PNMT (the enzyme that methylates norepinephrine into epinephrine) catalyzes 2N-methylation of 9-methylnorharman. The selective PNMT inhibitor LY134046 blocks it with an IC50 of 1.9 µM.  
Brain β-carboline-2-N-methyltransferase uses 9-methylnorharman as its canonical assay substrate. Km ≈ 75 µM, Vmax ≈ 48 pmol/h/mg protein.  
NNMT also has β-carboline 2N-methyltransferase activity (Km \~90 µM for norharman).  
The enzyme is inhibited by zinc and increased two-fold by iron or manganese.  
9-Me-BC isn’t a hypothetical substrate for this reaction. It’s the reference compound researchers use to measure the enzyme.

# PART 5: THE CHEMISTRY ARGUMENTS PEOPLE GET WRONG

**“It’s already methylated, it can’t be methylated again”**  
The molecule has two nitrogens and they are chemically opposite.

**N9 (indole-type):** lone pair is inside the aromatic sextet, contributing to aromaticity. Not basic, not nucleophilic. Methylating it changes almost nothing — removes an H-bond donor, adds lipophilicity (which is why 9-Me-BC crosses the BBB well).

**N2 (pyridine-type):** lone pair sits in an sp² orbital in the ring plane, outside the π system. Basic (pKaH \~7), nucleophilic, fully available.  
The methyl is on the wrong nitrogen. N2 is completely untouched, and N2 is the reactive one.

**“MAO-B has to oxidize it first, so MAO-B inhibitors protect you”**  
No. This is borrowed from MPTP and doesn’t transfer.  
MPTP is a tetrahydropyridine — partially saturated. It genuinely requires oxidation to aromatize into MPP⁺.  
9-Me-BC is already fully aromatic. Add a methyl to the pyridine nitrogen of an aromatic ring and you get a quaternary ammonium cation instantly. No oxidation, no MAO-B, no second enzyme.  
The methylation alone creates the toxin. There is no oxidation step to block.

**“The rodent studies showed MORE dopamine neurons, so it’s protective”**  
This is a fair point and it’s the strongest argument on the other side. It’s genuinely true.  
The counterargument: those studies ran 7 days in vivo or 48 hours in culture. If the neuroprotective parent compound acts fast and the toxin accumulates slowly, a short study shows net benefit while a long exposure shows net harm. The two aren’t contradictory — they’re different timescales.  
Nobody has run the long study. That’s the actual state of the evidence.

# PART 6: CORRECTING A CLAIM THAT GETS REPEATED CONSTANTLY

“The toxin is trapped in your neurons forever.” This is overstated and I want to fix it, because it makes the risk seem unmanageable when it isn’t.  
The cation can’t diffuse out of mitochondria — that part’s true. But real clearance exists:  
Mitophagy — PINK1/parkin tag depolarized mitochondria for degradation; the cation goes with them  
Slow leak as the membrane potential collapses (the block partially undoes its own trapping)  
OCT/MATE efflux at the blood-brain barrier once it’s extracellular  
MPP⁺ tissue half-life in rodents runs days.  
What’s permanent is the damage, not the molecule.

**And this changes the whole risk model**  
Because it means the mechanism is a threshold, not a smooth accumulation:

**Below threshold:** the neuron clears damaged mitochondria via mitophagy, PGC-1α drives biogenesis of replacements, the cell rebuilds. Full recovery, days to weeks.

**Above threshold:** the cell dies. Permanent, no regeneration.  
There is no in-between state where a surviving neuron carries 3% permanent damage forward.  
This is the mechanistic reason cycling works. It’s not vague caution — off-periods give sub-threshold cells time to complete mitophagy and reset to baseline. Continuous dosing denies them that window and lets stress compound toward threshold.

**Scale, for perspective**  
You have roughly 400,000–600,000 dopaminergic neurons in the substantia nigra. Normal aging removes about 5–10% per decade. Symptoms don’t appear until \~60% loss.  
That’s a large buffer. The concern with chronic use isn’t falling off a cliff — it’s quietly spending reserve you’d rather still have at 70.

# PART 7: HOW BAD IS THIS ACTUALLY? (honest magnitude)

Since we all eat β-carbolines anyway, the fair question is how much this changes things.  
**Dose:** a grilled steak delivers roughly 1–10 µg of β-carbolines. 20 mg of 9-Me-BC is 20,000 µg. That’s **2,000–20,000× per exposure.**  
**Position in the pathway:** you’re also skipping the rate-limiting step.

Combined, effective toxin production is plausibly **10³–10⁵× a steak habit.**

**But — and this matters — 10,000× a negligible quantity can still be small.** The conversion kinetics are genuinely slow (pmol/h, with Km far above achievable brain concentrations). The cation can’t cross the BBB, so peripheral conversion is largely irrelevant to your neurons. Only intracerebral methylation counts, and brain PNMT is sparse.

That multiplier is why the question deserves respect. It is not proof the compound is dangerous. It’s precisely why this stays open rather than settled.

**PART 8: RISK ESTIMATES**

Reasoned estimates, not measured values. Use them to rank priorities.

**Question**  
Conversion happens at all in humans  
\~90%  
Reaches neurotoxic levels — 8–12 week cycle  
\~5%  
Reaches neurotoxic levels — 6 months continuous  
\~15%  
Reaches neurotoxic levels — 3+ years continuous  
\~35–45%  
Cation traps in mitochondria (if formed)  
\~97%  
DAT-mediated dopaminergic selectivity  
\~80%  
Complex I inhibition (if formed)  
\~95%  
UVA photosensitization is a real property  
\~70%  
…clinically relevant with sun protection  
\~5%

**Max risk reduction from any supplement stack**  
**\~30–45%**

**That last row is the one to internalize. No stack gets you to 90%. Cycling beats all of it combined.**

# PART 9: THE PROTOCOL

Two goals: **reduce toxin formation** (upstream) and **buffer the energy crisis** (downstream).  
**Reduce formation**

***Creatine, 3–5 g/day*** — best single item. Guanidinoacetate methylation is the body’s largest SAM consumer; exogenous creatine downregulates AGAT and spares the methyl pool systemically. Less SAM = less substrate for the methyltransferase. Separately, phosphocreatine buffers ATP when Complex I output drops. Hits both ends, no downside.

**Niacinamide, 250–500 mg/day.** Two mechanisms: it competitively occupies NNMT (its native substrate), and every nicotinamide methylation burns SAM to produce SAH — which inhibits NNMT (IC50 0.6 µM) and brain β-carboline-2NMT directly. Flush niacin also drains methyl capacity — that’s why niacin raises homocysteine — but nicotinamide is the direct competitive substrate, so it’s the better tool here. Caveat: both raise homocysteine, and you can’t fix that normally, because the standard correction (folate/B12/betaine) is exactly the methyl loading you’re avoiding. Baseline homocysteine, recheck at 8–12 weeks; over \~12 µmol/L, drop the B3 rather than adding methyl donors.

**Zinc 15–25 mg + copper 1–2 mg.** Direct enzyme inhibition is probably weak in practice (free intracellular zinc is buffered to picomolar). The real value is indirect: zinc blunts iron and manganese absorption. Avoiding those two matters far more than the zinc itself — they double enzyme activity.

**Buffer the energy crisis**

**Methylene blue, 1–3 mg — mechanistically the most targeted item in this entire post.** It acts as an alternative electron carrier, accepting electrons and delivering them to cytochrome c, bypassing a Complex I block entirely. That is exactly the lesion. It’s why methylene blue shows neuroprotection in MPTP models. Nothing else routes around the actual mechanism.  
Three hard cautions: (1) It is a potent MAO-A inhibitor, nanomolar IC50 — Gillman/Ramsay demonstrated this in vitro, the FDA issued a 2011 safety communication, and there are 14+ published serotonin toxicity case reports, one fatal. 9-Me-BC also inhibits MAO-A. Best practice: run methylene blue on the off-cycle, not alongside. Same benefit, zero stacking. (2) G6PD deficiency → hemolysis. Screen first. (3) Pharmaceutical grade only — aquarium grade carries heavy metal contamination.

**Ubiquinol 100–200 mg with fat.** Feeds electrons in at the Q junction, downstream of the block.

**Melatonin 1–3 mg nightly.** Concentrates in mitochondria, preserves Complex I. Best performer across MPTP rodent models.

**NAC** [**600–1200**](tel:600-1200) **mg.** Glutathione precursor. The cation generates ROS efficiently. No interaction with the methylation pathway.

**Photoprotection**  
β-carbolines absorb strongly in UVA with high triplet yields. The triplet either pulls an electron off guanine (→ 8-oxo-dG) or transfers energy to O₂ (→ singlet oxygen), and the sensitizer regenerates each cycle.  
Broad spectrum matters more than the SPF number — SPF measures UVB and this is a UVA pathway. Zinc oxide or avobenzone. Sleeves, avoid midday, UV400 sunglasses.  
Perspective: most photo damage repairs within 24–48 hours. With reasonable protection this is minor relative to the sun you already get.

# PART 10: THE AVOID LIST — MORE IMPORTANT THAN THE STACK

**Methyl donors (push the reaction forward):** TMG/betaine · methylfolate · methyl-B12 · SAMe · high-dose choline

**Metal cofactors (double enzyme activity):**   
iron · manganese  
Do not deliberately restrict folate or B12 to lower SAM. Homocysteine is neurotoxic and vascular-toxic in its own right — that’s trading a speculative risk for a documented one. Just skip the methylated supplement forms.  
Audit your multivitamin and pre-workout. Most contain iron, manganese, TMG, and methylfolate. That one check is worth more than half the stack above.

**The acute risk nobody discusses**

9-Me-BC inhibits MAO-A. Everything else in this post plays out over years. This one can hurt you today.  
Avoid: SSRIs, SNRIs, TCAs, tramadol, DXM, triptans, St. John’s Wort, MDMA, stimulants.  
Watch tyramine (aged cheese, cured meat, heavy fermented foods).

Warning signs — agitation, sweating, tremor, muscle rigidity, fever, racing heart. That’s an ER visit, not a forum post.

# PART 11: WHAT ACTUALLY MATTERS, RANKED

Dose × duration. 8–12 week cycles, equal off-periods. Worth an order of magnitude more than the entire stack.  
Cut iron and manganese. Doubles enzyme activity. Free to fix.

Creatine. Both mechanisms, no downside.  
Lowest effective dose. Reports cluster low. More is not better.

Methylene blue on the off-cycle.  
Everything else.

# PART 12: THE HONEST CASE AGAINST ALL OF THIS

**Reasons this may be overblown:**  
Rodent studies show increased dopaminergic markers, not decreased  
Real positive data exists: TH upregulation, neurite outgrowth, anti-inflammatory effects, restoration in MPP⁺-lesioned rats

Conversion kinetics are genuinely slow, with Km far above achievable brain levels  
The cation can’t cross the BBB — peripheral conversion doesn’t reach your neurons  
It may well be net positive. “Causes some damage but more repair” is not a stupid position.

**Reasons to take it seriously anyway:**  
2,9-dimethylnorharman appeared in \~half of examined PD patients and zero controls  
Every rodent study is short; the concern is specifically about durations nobody tested

You lose 60–70% of nigral neurons before any symptom appears — no early warning, no regeneration  
The part no supplement fixes: this is gray-market material with no COA and no third-party assay. In a compound where the toxic species differs from the parent by one methyl group, synthesis impurities are not a trivial concern. A certificate of analysis is worth more than half this stack.

**TL;DR**  
The toxin is 2,9-dimethyl-β-carbolinium, an MPP⁺ analog — MPP⁺ being what caused instant Parkinson’s in the 1982 “frozen addicts” cases.  
Dietary β-carbolines (coffee, grilled meat, smoke) can reach it too, but the N9 methylation is a slow bottleneck that mostly protects you.

9-Me-BC is that intermediate with the bottleneck step pre-installed. One enzymatic event from the toxin.  
The enzyme is real and measured — 9-Me-BC is literally the reference substrate used to assay it.  
It is NOT “trapped forever.” Damage is threshold-based, so cycling works mechanistically, not just as caution theater.

Stack ceiling \~30–45%. Cycling beats all of it.  
Best items: creatine, methylene blue (off-cycle), ubiquinol, melatonin, NAC, niacinamide.  
Cutting iron, manganese, and TMG matters more than anything you add.

The MAO-A interaction is the thing most likely to actually send you to an ER this month.  
If you have real pharmacology background and I’ve gotten something wrong, correct it with a citation. That’s the point of posting this.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
(17 reacties met lagere score weggelaten)

