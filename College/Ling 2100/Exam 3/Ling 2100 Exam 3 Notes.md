---
tags:
---

# LING 2100 — Exam 3 Notes
### Acquisition → Sociolinguistics → Language Families → Endangered Languages → Text as Data

> [!abstract] How to use
> Read in order: how kids get a language, how it varies across people, how it changes over centuries, how languages die, and how computers learn it from text. Covers decks 9–13, including the image-only slides. Deck 14 (wrap-up) is only awards and a survey. No practice exam this time, so no ⚠️ items or answer key. Earlier: [[Ling 2100 Exam 1 Notes]], [[Ling 2100 Exam 2 Notes]]. Quick version: [[Ling 2100 Exam 3 Review]] · Practice: [[Ling 2100 Exam 3 Practice]].

## Table of Contents
- [[#Unit 9 — Language Acquisition]]
- [[#Unit 10 — Sociolinguistics]]
- [[#Unit 11 — Language Families and Language Change]]
- [[#Unit 12 — Endangered Languages]]
- [[#Unit 13 — Text as Data]]

---

# Unit 9 — Language Acquisition

**Language acquisition** = how children come to know their first language (**L1**).

**L2** = any language learned after the first.

## Stages of language development

| Age | Stage | Example |
|---|---|---|
| 6–8 months | **Babbling** (and cooing): V or CV syllables | *ahh, uhh* |
| 9–18 months | **Single words**, all content words | *cake, dog* |
| 18–24 months | **Two-word utterances**, sometimes only parents understand | *all gone, more milk, my turn*; Glass's son calls smoothies *me* |
| 24–30 months | **Telegraphic sentences**: content words, no function words (like a pay-per-word telegram) | *Mommy go fix the roof* |
| 30+ months | more grammar, **function words** appear | *If I don't sleep, I get sparkles* |

## What kids have to learn

### Sounds
- **Making and perceiving sounds** takes oral motor skills, also used for eating (speech therapists help with eating too).
- **Babbling is practice**:
  - vowels and stops come first, then fricatives and consonant clusters
  - **CV** syllables (*ma, da*) are easier than **CVC**
- **Perception precedes production**: a child who says *fis* rejects the adult's "Your *fis*?" ("No, my fis!!") and accepts only "Your *fish*?"
- **Word segmentation** = finding where words begin and end: "He's **hicking up**" (*hiccup* heard as verb + particle, like *throw up*).
- **Stress**: unstressed first syllables get dropped (*banana* → *nana*, *granola* → *nola*, *Memorial Park* → "the Morial Park").

### Words
First words name **immediate, visible things** (*mama/dada, milk, ball, dog*). Mistakes reveal how meanings are built:

| Mistake | Definition | Examples |
|---|---|---|
| **Overextension** | word used for **too broad** a category | *kitty* for dogs too; *uh-oh* for intentional mishaps too |
| **Underextension** | **too narrow**; hard to observe, since the child just doesn't use the word | *kitty* only for the family cat; given almonds and pistachios: "I don't want nuts, just pistachios" |

- Kids guess meanings from context: after hearing "You're gaslighting us!" (she'd pinched her brother, then blamed him), Glass's daughter later complained about her car seat, "You're gaslighting me!" (taking it to mean roughly "doing something I don't like").
- **Abstract meanings** are harder: *big, small, give*.
- **Function words come later** (pronouns, prepositions, *the, all, every*). Pronouns are hard because they shift with the speaker:
  - Mom: "Do you want me to hold you?" → child: "**Hold you!**" (meaning *me*)
  - reaching for the spoon: "**Baby help!**" (her name instead of *I*)

### Morphology
**Wug test** (Jean Berko Gleason) = showing a child a made-up creature: "This is a wug. Now there are two of them. There are two ___." → *wugs*. For past tense: "Today I will wug; yesterday I ___."

**Nonce word** = a made-up word. The child can't have memorized it, so a right answer proves they know a **general rule**.

English past tense comes in four kinds:
- **regular** *-ed*, with three **allomorphs** (sound variants):
  - /t/ *walked*
  - /d/ *doodled*
  - /əd/ *sounded*
- **suppletive**: *be/was, go/went*
- **ablaut**: *sing/sang, come/came, choose/chose, eat/ate*
- no change: *hit/hit*

**Overregularization** = applying the regular rule to an irregular word (*I choosed, I eated, I hitted it*).

**U-shaped learning curve** = the pattern overregularization makes: correct memorized form → "regress" to the rule-based error → correct again once the exceptions are learned. Regular verbs (*talk/talked*) stay correct throughout.

```tikz
\definecolor{cblu}{RGB}{31,90,200}
\definecolor{cred}{RGB}{200,40,40}
\definecolor{cgrn}{RGB}{30,130,60}
\begin{document}
\begin{tikzpicture}[font=\normalsize]
\draw[->,thick] (0,0) -- (11,0) node[below left] {age};
\draw[->,thick] (0,0) -- (0,5.6) node[above] {proportion correct (irregular verbs)};
\draw[cblu,very thick] (0.4,4.4) .. controls (2,0.9) and (3.8,0.6) .. (5.4,2.4) .. controls (6.6,3.8) and (8,4.4) .. (10.5,4.5);
\fill[cblu] (0.4,4.4) circle (2.5pt);
\fill[cblu] (3.1,1.35) circle (2.5pt);
\fill[cblu] (9.2,4.47) circle (2.5pt);
\node[align=center,font=\small] at (1.9,5) {1. memorized\\\emph{went}};
\node[align=center,font=\small,text=cred] at (3.1,0.6) {2. learned the rule, overapplies it: \emph{goed}};
\node[align=center,font=\small,text=cgrn] at (9.2,5.1) {3. learned the exceptions:\\\emph{went} again};
\end{tikzpicture}
\end{document}
```

### Syntax
- One-word → two-word → productive: "Mama!" → "Baby help!" → "You're gaslighting me."
- "***Where he is going?***" isn't imitation (no adult says it): the child is building rules, fronting the wh-word but not yet doing subject–auxiliary inversion.

### The world, and how language is used in it
**Physical world:**
- people; living vs. non-living things; cars; solids vs. liquids
- **object permanence** = knowing things still exist when out of sight
- cause/effect, gravity, light switches, light/shadow
- hunger, thirst, sickness, fatigue, danger, pain
- seasons, weather, hot/cold; time; plenty vs. scarcity; what humans can and can't control

**Social world:**
- family, friends, strangers, nice vs. less-nice people
- institutions: schools, daycares, stores, playgrounds, doctors
- ownership, property, money
- **theory of mind** = understanding that others have their own beliefs, wants, and emotions
- **joint attention** = two people attending to the same thing, each knowing the other is. Often set up by **pointing**: babies understand pointing; chimps understand it but don't really use it; dogs apparently don't understand it.

**Language use:**
- **turn-taking**
- **adjacency pairs** = paired turns, like question → answer
- establishing joint attention
- **requests/commands**: "milk! Mommy get up!"
- **sharing information**
- **reasoning about alternative utterances**: why say X instead of Y? (Gricean reasoning from Exam 2)

## How researchers study child language

| Method | How | Examples |
|---|---|---|
| **Infant experiments** | infants **suck a pacifier harder** or **turn their heads** when interested | head-turn booth: infant on caregiver's lap, speakers on each side, experimenter behind a viewing hole / camera |
| **Older-kid experiments** | games, wug test, acting out scenarios with a puppet | Jasbi 2018: child hears *elephant / cat / cat and dog / cat or dog* and picks a card, testing what *and/or* mean to kids |
| **Observation** | **parent diaries**; online databases | **CHILDES** (child-speech transcripts; now login-only); **Wordbank** (Stanford; vocabulary data) |
| **Computational modeling** | can a neural network learn from child-sized input? Does it show a U-curve, kid-like errors? | Warstadt et al. 2019 |

## Child-directed speech
**Child-directed speech** (CDS, "motherese," "baby talk") = the way adults talk to young children. In most industrialized societies (the most studied!) it:
- grabs **joint attention**: "Hey!! Look!"
- is **slower**, with **higher pitch** and **more pitch variability**
- uses **repetition** and **shorter sentences**
- uses **diminutives** and **animal sounds**: "Look at the doggy! Woof!"
- narrates the **here and now**
- uses **names instead of pronouns**: "Mommy is changing Gordon's shorts now!"

It's like a child-directed Manner Maxim: aim to be understood.

The **Kaluli** (Papua New Guinea) reportedly use little CDS. Kids may learn by **eavesdropping** on adult talk, or the mother "**speaks for**" the baby in a high voice.

## Big debates

### Acquisition vs. learning
- **Eric Lenneberg**: learning language is like learning to **walk**, not like learning to read, ride a bike, or dance ballet (reading isn't innate).
- *Acquire* suggests **activating an innate capacity**.
- *Learn* suggests **conscious, effortful study**.
- Which word fits an L2 is debatable.

### Nature vs. nurture

| Position | Claim |
|---|---|
| **Strong: Universal Grammar** (Chomsky) | humans learn language and cats don't, so humans come with **innate biases and/or knowledge** for language (which ones? many claims mixed together) |
| **Weaker** | **some cognitive biases** get kids started; the rest is nurture. Kids are innately **social**, see the world as **individuals and events**, and assume words name **wholes** |

**Gavagai problem** (Quine) = how a learner knows what a new word picks out. Someone points at a hopping white rabbit and says "Gavagai!" It could mean its ears, white rabbits, hopping rabbits, or a rabbit-stage; the whole-object bias makes you assume **the whole rabbit**.

### Poverty of the stimulus
**Poverty of the stimulus** (Chomsky): kids **get too little input** to learn complex syntax (which needs generalization), so grammatical rules must be **innate**.
- **Negative feedback** = correcting a child's grammatical errors. Chomsky cited its absence (without studying kids).
- Parents rarely correct **explicitly** but do **reformulate**: "Uh-oh fall down!" → "Uh-oh, you **fell** down!" (Do kids hear that as negative feedback?)
- Key case, **complex wh-questions** from *The dog that is brown is barking*:
  - ✓ *Why is the dog that is brown ___ barking?* (the main clause's *is* moves)
  - ✗ \**Why is the dog that ___ brown is barking?* (the first *is* moves)
  - Kids never make the second error, though "move the first *is*" is the simpler rule. They seem to know questions follow **structure** (constituents), not linear order, without enough evidence to learn it.

### Critical Period Hypothesis
**Critical Period Hypothesis** (Montessori, Lenneberg) = the idea that you must acquire your L1 **before puberty** to fully succeed. It's unethical to test, but some cases have happened.

**Home sign** = a gesture system a deaf child invents to communicate with a hearing family.

**Pidgin** = a simplified contact language with no native speakers.

| Case | What happened | Caveat |
|---|---|---|
| **Genie** | abused, neglected; rescued at **14**; never beyond **formulaic utterances** | confounds (the abuse) |
| **Isabelle** | isolated with a mute mother, used home sign; rescued at **7**, caught up | had some input, wasn't abused |
| **Nicaraguan Sign Language** (Judy Kegl) | 1980s Deaf boarding school: **older kids (~12)** made a **pidgin** from home signs; **younger kids (5–6)** turned it into a **full language** | supports **innateness** and the **critical period** (older kids learned it less well) |

Open questions: how does the critical period bear on nature vs. nurture? Does it apply to L2 learning?

### The "thirty million word gap"
**SES** = socio-economic status (income, education, occupation).

The gap claim is very controversial.

**Hart and Risley 1995** (*Meaningful Differences in the Everyday Experience of Young American Children*; child psychologists in the "War on Poverty") claimed rich kids hear **30 million more words** than poor kids before school:
- **42 families**, 4 economic levels, **1 hour/month for 2.5 years** (30 hours each, 1,260 total)
- input ~**600** word tokens/hour (low end) vs. ~**2,200** (high end)
- vocabulary at age 3 (word types produced): **525** (welfare) vs. **1,116** (high SES)
- low-SES kids reportedly heard more **discouragement** and commands ("negative reinforcement")
- high-SES kids heard more **encouragement**/praise and abstract "what do you think?" questions, perhaps preparing them for classroom talk
- but how much to praise is a **values** question: might rich parents raise entitled, argumentative kids? Sociologist **Annette Lareau** compares parenting styles across SES.

```tikz
\definecolor{cblu}{RGB}{31,90,200}
\definecolor{corg}{RGB}{220,110,20}
\definecolor{cgry}{RGB}{130,130,130}
\begin{document}
\begin{tikzpicture}[font=\normalsize, x=0.36cm, y=0.005cm]
\draw[->,thick] (10,0) -- (37.5,0);
\node at (24,-130) {age (months)};
\draw[->,thick] (10,0) -- (10,1300) node[above] {cumulative vocabulary (words)};
\foreach \y in {200,400,600,800,1000,1200} {\draw (9.7,\y) -- (10.3,\y); \node[left,font=\small] at (9.7,\y) {\y};}
\foreach \x in {12,18,24,30,36} {\draw (\x,-15) -- (\x,15); \node[below,font=\small] at (\x,-15) {\x};}
\draw[cblu,very thick,dashed] plot[smooth] coordinates {(12,5) (14,15) (16,40) (18,75) (20,140) (22,300) (24,440) (26,560) (28,660) (30,780) (32,880) (34,1000) (36,1116)};
\draw[corg,very thick] plot[smooth] coordinates {(14,0) (16,20) (18,50) (20,100) (22,150) (24,230) (26,290) (28,360) (30,480) (32,560) (34,650) (36,750)};
\draw[cgry,very thick] plot[smooth] coordinates {(14,0) (16,30) (18,70) (20,110) (22,140) (24,190) (26,240) (28,290) (30,360) (32,420) (34,480) (36,525)};
\node[right,text=cblu,align=left,font=\small] at (36.3,1116) {high SES\\(professional): 1,116};
\node[right,text=corg,align=left,font=\small] at (36.3,750) {middle/lower SES\\(working class)};
\node[right,text=cgry,align=left,font=\small] at (36.3,500) {on welfare: 525};
\end{tikzpicture}
\end{document}
```

The **Wordbank** chart (thousands of kids) shows a smaller version: kids of caregivers with only primary/some secondary education produce fewer words by 30 months; other education groups cluster together.

**LENA** = a word-counting device ("a talk pedometer," "a Fitbit for conversation").

**Influence:**
- 12,000+ citations
- motivated the federally funded **Head Start** early-education program
- pediatricians, nurses, and educators now tell parents to "talk/read to your kids"
- pediatrician **Dana Suskind** (UChicago, Thirty Million Words Initiative) coaches families to talk more using LENA

| Criticism of... | Problem |
|---|---|
| "**Thirty million**" | a LENA replication with **49,765 hours** found ~**4 million** |
| "**Words**" | which count? Overheard (siblings, adults), TV, radio, YouTube? Which language? (Word counts differ in isolating vs. polysynthetic languages!) |
| "**Gap**" | frames rich kids as the norm and poor families as "the problem": **victim-blaming**? Maybe schools or society are the problem |

Higher-income kids may hear more tokens and produce more types, but how much, is it a problem, and **whose**? Is shaming parents unethical, or is not intervening?

## Bilingual language acquisition
Many kids grow up bilingual because:
- the **society** is multilingual (Hong Kong, India, Nigeria)
- the **parents** speak different languages (cross-cultural marriage)
- the family speaks a different language from **wider society** (immigrants)

**Heritage speaker** = someone who grew up with the family's language at home but is dominant in society's language. They may not feel confident reading, writing, or using academic language in the heritage language.

**Unbalanced bilingual** = a bilingual who is much stronger in one language (like most heritage speakers).

**Benefits** of bilingualism: cognitive, social, cultural. Monolingual adults often wish they'd learned their family's language (to talk to relatives, connect with or travel to the heritage country). But young kids may **prefer society's language** ("Why don't my parents talk like my friends at school?"), and teens value fitting in with peers.

**The myth**: some US parents skip the heritage language, fearing their kids won't learn English. In fact:
- bilingual kids know the **same total number of words** as monolinguals, **split across two languages**
- so each language is a bit lower, but within the normal monolingual range
- they **catch up in both** with enough exposure
- unbalanced bilinguals approach monolinguals in their stronger language

**Code-switching** = going back and forth between languages within one conversation, or even one sentence.
- It's sometimes taken as a sign of not knowing either language well (a prescriptive idea of language "purity").
- But bilinguals **know which language is which**: they use each with the people who understand it (Manner Maxim).
- In these examples, the English words are school things the child learned in English:

| ¿Sabes | mi | school bus | no | tiene | un | stop sign? |
|---|---|---|---|---|---|---|
| know.2SG | my | school bus | NEG | has | a | stop sign |
| do you know | my | school bus | doesn't | have | a | stop sign? |

| Hoy, | yo | era | line leader | en | mi | escuela |
|---|---|---|---|---|---|---|
| today | 1SG | was | line leader | in | my | school |
| today | I | was | line leader | at | my | school |

(2SG = 2nd person singular, NEG = negation, 1SG = 1st person singular.)

## Second language acquisition
Should it be "learning"? Is there a critical period?

| | L1 baby | L2 in a classroom | L2 as an immigrant |
|---|---|---|---|
| Incentive | strongest: needs it for everything | a grade | strong: work, daily life |
| Practice | all day, every day | a few hours a week | a lot, by necessity |
| Learns first | spoken here-and-now words | vocabulary lists, written forms | what daily life needs |
| Already knows | nothing to transfer | an L1, literacy, world knowledge | an L1, world knowledge |
| "Success" | everyone (in speaking/listening) | highly variable | highly variable |

(What if an adult studied an L2 all day for 2 years, like a baby?)

**Cognates** = words in different languages that come from the same ancestral word (*coffee/café*; *father* / Latin *pater*).

**Transfer** = using what you already know when learning an L2.
- helpful: cognates, literacy, world knowledge
- unhelpful: L1 patterns that don't match, like French vs. English **adjective–noun order**

**ACTFL scale** (American Council on the Teaching of Foreign Languages) = a common measure of L2 success. Each level has low/mid/high:
- **Novice**: isolated words, memorized phrases, simple sentences on familiar topics
- **Intermediate**: short social interactions, asking and answering questions, strings of sentences
- **Advanced**: narrate and describe in past, present, future; abstract discussion; opinions and hypotheses

Even a **5 on an AP** exam may be only "low intermediate." Some people can barely check into a hotel after years of school; others write books and teach college courses in their L2.

---

# Unit 10 — Sociolinguistics

**Sociolinguistics** = the study of **social variation** in language: different people talk differently, and one person talks differently across contexts.

**Variety** = a neutral term for any language or dialect.

**Synchronic variation** = differences across speakers at one time. It's a **snapshot of diachronic change** (change over time): some people keep the older form while others pioneer the newer one.

**Intraspeaker variation** = differences **within one** speaker across contexts, audiences, and goals (casual chat vs. a job interview).

Sociolinguists ask:
- **how** people vary (measurable) and **why** (much harder to measure)
- how the way someone talks affects how they're **perceived**
- why people change language
- what **attitudes and policies** follow: which variety is used in schools, courts, politics, and NLP tools?

| | **Standardized** variety | **Minoritized** variety |
|---|---|---|
| Seen as | "correct," prestigious | "incorrect," "lazy" |
| Why | spoken by people **with power** | spoken by people **with less power** |

**Covert prestige** = the appeal a minoritized variety can still have: sounding cool, unpretentious, friendly.

## Labov 1963: Martha's Vineyard
**William Labov** (1927–2024), the "**father of variationist sociolinguistics**":
- studied chemistry and English at Harvard and worked as a chemist until 34, then did linguistics at Columbia, bringing chemistry's love of **empirical measurement**
- resisted the term *sociolinguistics*, since he thought no linguistics could succeed without being social
- worked on dialects, sound change, SES, African American English, the cup/mug study, narratives, and education; fought racism against African American English in schools
- master's thesis: "**The Social Motivation of a Sound Change**" (*Word*, 1963), 3,500+ citations

**The island**, Martha's Vineyard (off Massachusetts):
1. home first to the **Wampanoag** Native Americans
2. then a fishing/whaling hub for working-class White "old-time Yankees"
3. then a **tourist destination** where rich summer people bought homes, displacing fishermen. Old families feared being pushed out as the Native Americans had been.

**Lexical set** = a capitalized keyword (PRICE, MOUTH) that stands for every word with that vowel.

**Formants** = resonances of the vocal tract. The first two, **F1** and **F2**, track a vowel's height and backness.

**The data:**
- interviews with **69 Vineyarders**
- the variable: the diphthongs /aɪ/ and /aʊ/, i.e. the **PRICE** and **MOUTH** vowels
- ~3,500 tokens of /aɪ/ and ~1,500 of /aʊ/, coded by ear as centralized or not
- validated by measuring F1 and F2 on 80 tokens from 7 speakers
- phonetic context controlled (voicing of the following sound)

**Centralization** = moving the first part of the diphthong toward the middle of the mouth: [əɪ, əʊ] ("pru-ice," "mu-oth").

**Findings**: centralization was strongest among:
- people aged **31–45**
- **fishermen**
- people from **up-Island** (the less touristy part)
- people who **want to stay** and resist the tourists

Centralization is an **older** form, yet it was **stronger in young fishermen** than old ones. Tourism workers and people wanting to move to the mainland used the mainstream pronunciation.

**Index** = to point to or signal a social meaning. The centralized diphthong indexes **orientation toward the island**, so sound change (and resistance to it) is **socially motivated** and must be read through local history.

## The sociolinguistic variable
**Sociolinguistic variable** = "**two ways of saying the same thing**," counted to form the **dependent variable** (the outcome predicted). It comes in two kinds:
- **Categorical variable** = one with separate variants that you count, like yes/no: measured as a **percentage**.
- **Continuous variable** = one that lies along a number line, like a vowel's formant values in Hz.

| Variable | Kind | Type | Measure |
|---|---|---|---|
| (ING): *runnin'* (alveolar [n]) vs. *running* (velar [ŋ]) | **categorical** | phonological | % alveolar |
| *don't have any* vs. *don't have no* | categorical | grammatical | % double negation |
| PRICE/MOUTH onset frontness | **continuous** | phonetic | F2 |
| TRAP height/frontness | continuous | phonetic | F2 − F1 ("vowel diagonal") |

For (ING), the spelling makes *runnin'* look like it "dropped" something, but nothing is dropped: it's just a different nasal.

**Variationist sociolinguistics** = the quantitative study of variation: predicting a linguistic dependent variable from social and linguistic **independent variables** (predictors). In Labov's study:
- dependent variable: PRICE/MOUTH centralization
- social independent variable: fishing vs. tourism work
- linguistic independent variable (a control): voicing of the following sound

## Eckert's "Three Waves of Variation Study" (2012)
**Ethnography** = studying a community by spending a long time inside it.

**Penelope Eckert** (b. 1942):
- PhD Columbia 1978, advised by Labov; now Professor Emerita at Stanford
- linked variationist sociolinguistics with sociology, anthropology, and ethnography
- studies language as a symbolic resource, gender, adolescence, schools

Her "Three Waves" paper (2,000+ citations) sorts studies by their **key independent variable**:

| Wave | Independent variable | Examples |
|---|---|---|
| **First** | **demographic** categories: gender, ethnicity, age, region, SES | Southern accent by age and gender; AAE; Labov's (ING) by class |
| **Second** | the **community's own groupings**, maybe illegible to outsiders | Martha's Vineyard fishermen vs. tourist-oriented; Jocks and Burnouts |
| **Third** | **audience, context, goals, persona**: **intraspeaker variation** | Podesva's "Heath"; Jeong's Hollywood archetypes |

Third-wave terms:

**Indexical field** = the cluster of related social meanings one form can point to.

**Enregistered style** = a bundle of features a community recognizes as a named way of talking.

**Persona** = a recognizable social type that a speaker performs.

## First wave sociolinguistics

### Age
**Apparent time** = studying change by comparing generations at one moment: older people keep the older form, younger people use the newer one.

Glass's data: in Georgia, **Boomers sound more Southern than Gen Z**. Her vowel plots of two White women:
- **born 1949 (Tucker)**: FACE and DRESS overlap (FACE lowered, DRESS raised: the Southern pattern); TRAP is fairly high
- **born 2000 (Savannah)**: FACE is high and front near FLEECE; DRESS and TRAP are lower and backer; LOT and THOUGHT overlap completely

### Gender
- **Women often lead language changes.**
- Glass's data: **men sound more Southern**. The accent is fading, and **women are dropping it faster** (women's TRAP and DRESS are lower and backer).

### Ethnicity: African American English
**Ethnolect** = a variety associated with an ethnic group. The best studied is **African American English** (AAE).

| Level | Feature | Example |
|---|---|---|
| Phonology | **consonant-cluster reduction** | *dess* for *desks* |
| Phonology | **non-rhoticity** (no /r/ after a vowel) | *brotha* |
| Phonology | **th-stopping**: /d/ for /ð/ | *dat* for *that* |
| Vowels | higher/fronter KIT, DRESS, TRAP; backer GOOSE, GOAT; **monophthongized** PRIZE (one vowel) | *prize* as [praːz] |
| Lexicon | words that become "cool" in the mainstream | *ratchet, chill, crib* (house), *bae, slay, on fleek* |
| Grammar | **multiple negation**; *ain't* | *ain't got no problems* |
| Grammar | **null copula** (no *is/are*) | *she in school* |
| Grammar | **habitual *be*** (regularly) | *she be in school* |
| Grammar | **past *bin*** (long ago) | *we bin knew that* = we've known it a long time |
| Grammar | ***finna*** (*fixin' to*): future | *I finna get off the bus* |

Glass's Georgia Tech vowel plots by ethnicity show the vowel pattern: Black speakers' KIT, DRESS, TRAP sit higher; GOOSE and GOAT further back.

**Social evaluation:**
- Some AAE features are stigmatized as "wrong" because AAE's speakers historically **lacked the social power** to declare their usage "correct." "Wrong" is a **subjective judgment**, not a fact.
- AAE features can also carry covert prestige.
- Speakers use AAE features to different degrees, intersecting with gender, SES/occupation, region, and context, and may **code-switch** depending on who they're talking to.

### Region
**Regional variation** = differences in how people talk depending on where they're from.

**Merger** = two sounds that used to be different becoming one, so pairs of words sound the same (LOT/THOUGHT merged: *cot* = *caught*).

| Shift | Status | Changes |
|---|---|---|
| **Northern Cities Shift** | receding | TRAP, LOT raise/front |
| **Southern Vowel Shift** | receding | DRESS, TRAP raise/front; FACE lowers/backs; PRIZE monophthongizes |
| **Low-Back Merger Shift** ("California vowel shift") | **spreading** | LOT/THOUGHT merge; DRESS, TRAP lower/back |

The slide's map (Phonological Atlas of North America) shows the **PIN/PEN merger** (/ɪ/ = /ɛ/ before nasals), concentrated in the **South**.

### Socio-economic status
Labov: **upper-class variants are used more by everyone with more attention to speech**, and lower-class variants more in casual speech. All classes shift the same way, by different amounts.

```tikz
\definecolor{cred}{RGB}{200,40,40}
\definecolor{corg}{RGB}{220,110,20}
\definecolor{cgrn}{RGB}{30,130,60}
\definecolor{cblu}{RGB}{31,90,200}
\begin{document}
\begin{tikzpicture}[font=\normalsize, y=0.05cm]
\draw[->,thick] (0,0) -- (9.4,0);
\draw[->,thick] (0,0) -- (0,108) node[above] {\% alveolar \emph{-in'}};
\foreach \y in {20,40,60,80,100} {\draw (-0.1,\y) -- (0.1,\y); \node[left,font=\small] at (-0.1,\y) {\y};}
\foreach \x/\l in {3/casual,5.8/careful,8.6/reading} \node[below] at (\x,0) {\l};
\node at (5.8,-14) {less $\to$ more attention to speech};
\draw[cred,very thick] (3,80) -- (5.8,55) -- (8.6,22);
\draw[corg,very thick] (3,47) -- (5.8,33) -- (8.6,11);
\draw[cgrn,very thick] (3,34) -- (5.8,22) -- (8.6,2);
\draw[cblu,very thick] (3,10) -- (5.8,8) -- (8.6,0);
\foreach \x/\y in {3/80,5.8/55,8.6/22} \fill[cred] (\x,\y) circle (2.5pt);
\foreach \x/\y in {3/47,5.8/33,8.6/11} \fill[corg] (\x,\y) circle (2.5pt);
\foreach \x/\y in {3/34,5.8/22,8.6/2} \fill[cgrn] (\x,\y) circle (2.5pt);
\foreach \x/\y in {3/10,5.8/8,8.6/0} \fill[cblu] (\x,\y) circle (2.5pt);
\node[left,text=cred,font=\small] at (2.8,80) {lower class};
\node[left,text=corg,font=\small] at (2.8,47) {working class};
\node[left,text=cgrn,font=\small] at (2.8,34) {lower middle};
\node[left,text=cblu,font=\small] at (2.8,10) {upper middle};
\end{tikzpicture}
\end{document}
```

(Labov et al. 2011.) Since everyone belongs to all these categories at once, a key question is how they interact.

## Second wave sociolinguistics: Jocks and Burnouts
**Eckert (1990)**: ethnography of a mostly White Detroit-suburb high school in the 1980s.

| | Jocks | Burnouts |
|---|---|---|
| School | appreciate it; activities, sports | reject its authority; no extracurriculars |
| Orientation | college, middle class | **Detroit**; blue-collar auto jobs |
| Speech | more standard | more **multiple negation** and **Northern Cities Shift** features (strong in Detroit; "local" ties = working class) |

The **school itself maintains** the division and antagonizes the Burnouts.

**Semiotic resources** = things that carry social meaning. Clothing (preppy pastels vs. denim and leather) and language keep the groups apart.

## Third wave sociolinguistics
**Podesva (2011), "Heath"**: one gay doctor recorded in 3 contexts:
- at work
- on the phone with his dad
- at a barbecue with LGBT friends, where he used **falsetto**, **high pitch**, and **high pitch variability**: a "**diva**" style

He doesn't "sound gay" all the time; he **performs** a gay-diva persona in that context. The same person speaks differently across contexts to perform different (gendered) identities.

**Jeong (2017), Old Hollywood feminine archetypes.** Voice qualities:
- **Breathy voice** = air leaking through loosely closed vocal folds
- **Modal voice** = ordinary voicing
- **Creaky voice** = low, irregular vibration ("vocal fry")

Pitch is measured in **Hz** (cycles per second).

| Archetype | Pitch | Voice quality | Pitch variability | Example (mean pitch) |
|---|---|---|---|---|
| **Dumb Blonde** | high | breathy | high | Marilyn Monroe, *Gentlemen Prefer Blondes* (1953): 292 Hz |
| **Femme Fatale** | low | breathy | low (monotone) | Barbara Stanwyck, *Double Indemnity* (1944): 273 Hz |
| **Screwball Heroine** | low | modal to creaky | high | Katharine Hepburn, *Adam's Rib* (1949): 232 Hz |

```tikz
\definecolor{cred}{RGB}{200,40,40}
\definecolor{cblu}{RGB}{31,90,200}
\definecolor{cpur}{RGB}{140,50,170}
\begin{document}
\begin{tikzpicture}[font=\small]
\draw[very thick,cred] (0,1.55) circle (2.6cm);
\draw[very thick,cblu] (-1.5,-1) circle (2.6cm);
\draw[very thick,cpur] (1.5,-1) circle (2.6cm);
\node[text=cred,font=\large\bfseries] at (0,4.55) {Femme Fatale};
\node[text=cblu,font=\large\bfseries] at (-3.2,-4.1) {Screwball Heroine};
\node[text=cpur,font=\large\bfseries] at (3.2,-4.1) {Dumb Blonde};
\node[align=center] at (0,2.7) {monotone\\(low pitch variability)};
\node[align=center] at (-1.55,0.55) {low\\pitch};
\node[align=center] at (1.55,0.55) {breathy\\voice};
\node[align=center] at (0,-1.6) {high pitch\\variability};
\node[align=center] at (-2.6,-1.6) {modal to\\creaky voice};
\node[align=center] at (2.6,-1.6) {high\\pitch};
\end{tikzpicture}
\end{document}
```

Each archetype is an enregistered style with its own indexical field:
- **low pitch** iconically **subverts the gender norm** (women's voices are expected to be higher)
- **breathy voice** suggests **sultriness**
- **high pitch variability** shows **heightened emotion** and/or echoes a **curvy** physique
- **low pitch variability** suggests **emotional steeliness**, like film noir's straight lines

**Personas today**: Tech Bro, Finance Bro, Gym Bro, Girl Boss, granola/MAHA Mom/Trad Wife, incel (earlier: Hipster, Tumblrina, Party Girl, Emo Kid).

**Exonym** = a name outsiders use for a group, which its members wouldn't use for themselves. Many persona names are exonyms.

---

# Unit 11 — Language Families and Language Change

**Language family** = a group of languages argued to share a **common ancestor**.

**Proto-language** = the ancestor of a language family, reconstructed from its descendants (it usually wasn't written down).

**Systematic sound change** = a sound change that applies across the board, to every word with that sound in that position (e.g. "voiceless stops → voiceless fricatives"). That's why related languages show regular correspondences, not just a few lookalikes.

Evidence for a family:
- **compare sounds** in same-meaning words (in IPA or spelling?)
- **reconstruct** a proto-language plus the systematic sound changes that explain the data
- **compare grammar**, today and in old texts (Chaucer's *Canterbury Tales*)
- **archaeology**, **genetics** (but people don't always speak their genetic ancestors' language)

Shared ancestry shows up as **cognates** (defined in Unit 9), like *father* / Latin *pater*.

## Grimm's Law
The **Brothers Grimm** traveled around Europe collecting fairy tales, comparing versions to infer a common ancestor and the changes along the way. They did the same for sounds.

**Grimm's Law** = the sound changes from Proto-Indo-European (preserved in **Romance**) to the **Germanic** branch:
- **voiced stops → voiceless stops**
- **voiceless stops → fricatives**

| Change | French (Romance) | English (Germanic) |
|---|---|---|
| [p] → [f] | *pour, père, pied, poisson* | *for, father, foot, fish* |
| [g] → [k] → [(h)(w)] | *guerre, canine, quoi* | *war, hound, what* |
| [d] → [t] | *dix* | *ten* |
| [t] → [θ] | *trois* | *three* |

English has *f* and *th* where other Indo-European languages keep *p* and *t*:

| English | Greek | Latin | Sanskrit |
|---|---|---|---|
| *father* | *pater* | *pater* | *pita* |
| *brother* | *phrater* | *frater* | *bhratar* |
| *foot* | *poda* | *pedem* | *pada* |
| *three* | *tris* | *tres* | *trí* |

## Swadesh lists
**Borrowing** = taking a word from another language (a **loanword**): English *coffee*, *café*, *mutton*.

**Swadesh list** (after Morris Swadesh) = a list of basic words that are **easy to elicit** and **unlikely to be borrowed** (body parts, numbers, family members).
- usually in spelling, not IPA, assuming spelling is roughly phonetic
- *coffee* would be a bad item: it spread **with the drink**, so similar forms show borrowing, not shared ancestry
- relatedness shows in **regular sound correspondences** across many words (*p : f* again and again), not one or two lookalikes

## Proto-Indo-European
**Proto-Indo-European** (PIE) = the **extinct** ancestor of the Indo-European family, **reconstructed** from its descendants and historical records.

**Asterisk** (\*) = the mark for a reconstructed, never-written form: \**méh₂tēr* "mother." (Different from the syntax \*, which means ungrammatical.)

**When and who:**
- spoken in the **Neolithic** (when farming and animal domestication began), 12,000–4,000 BCE
- probably by the **Kurgan cultures**: distinctive **burial pits** (*kurgans*), horses, oxen, **wheels** (slide: a clay wagon toy from the Ancient Near East, ~3000 BCE)
- the slide's map shows spread from the **steppe** (Yamnaya culture, 5th–4th millennium BCE):
  - Anatolian splits off first (~4,000 BCE)
  - then west (Corded Ware, Bell Beaker)
  - south to Greece
  - east to Iran and India (Vedic culture)

**Discovery:**
- **Sir William Jones (1786)**, a British judge in Bangladesh, learned **Sanskrit**. Its verb roots and grammar matched Latin and Greek too well for chance, so he argued all three share a source that may no longer exist.
- This inspired **Darwin's *Origin of Species*** (1859): ancestry inferred from present-day similarities, with "mutations" (sound changes) along the branches of a tree.

| Word | PIE | Latin → Romance | Germanic | Other branches |
|---|---|---|---|---|
| *hundred* | \**ḱm̥tóm* | *centum* → *cien, cent, cento, cem* | \**hundaradą* → *hundred, Hundert, honderd* (k → h: Grimm's Law) | Greek *hekatón*; Irish *céad*, Welsh *cant*; Russian/Polish *sto*; Lithuanian *šimtas*; Hindi *sau*, Persian *sad* |
| *mother* | \**méh₂tēr* | *māter* → *madre, mère, mãe* | \**mōdēr* → *mother, Mutter, moeder, mor* | Greek *mētēr*; Irish *máthair*; Russian *mat'*; Sanskrit *mātṛ*; Persian *mādar*; Armenian *mayr* |

- Finnish *sata*, Hungarian *száz* ("hundred") are **loanwords** from Indo-Iranian; those languages are **Uralic**.
- *Mama*-like words were excluded: they likely come from **baby talk** in unrelated languages, so they don't prove ancestry.

The Indo-European tree (sketch at least ten languages):

```tikz
\definecolor{cblu}{RGB}{31,90,200}
\definecolor{cgrn}{RGB}{30,130,60}
\begin{document}
\begin{tikzpicture}[font=\normalsize, level distance=1.9cm,
  br/.style={text=cblu,font=\bfseries},
  lg/.style={text=cgrn,align=center,font=\itshape},
  edge from parent/.style={draw,thick},
  level 1/.style={sibling distance=2.55cm},
  level 2/.style={sibling distance=2.55cm}]
\node[font=\large\bfseries] {Proto-Indo-European}
  child {node[br] {Germanic} child {node[lg,anchor=north] {English\\German\\Dutch\\Swedish\\Norwegian}}}
  child {node[br,align=center] {Italic\\(Latin)} child {node[lg,anchor=north,align=center] {\textnormal{Romance:}\\French\\Spanish\\Portuguese\\Italian\\Catalan}}}
  child {node[br] {Celtic} child {node[lg,anchor=north] {Irish\\Welsh\\Breton\\Scottish\\Gaelic}}}
  child {node[br] {Hellenic} child {node[lg,anchor=north] {Greek}}}
  child {node[br] {Albanian}}
  child {node[br] {Armenian}}
  child {node[br,align=center] {Balto-\\Slavic} child {node[lg,anchor=north] {Russian\\Polish\\Ukrainian\\Czech\\Lithuanian}}}
  child {node[br,align=center] {Indo-\\Iranian} child {node[lg,anchor=north] {Sanskrit\\Hindi\\Bengali\\Marathi\\Persian}}};
\end{tikzpicture}
\end{document}
```

## Some language families

| Family | Example languages |
|---|---|
| **Indo-European** | see the tree (the slide's single-language branches: Albanian, Armenian, Greek) |
| **Sino-Tibetan** | Mandarin, Cantonese, Burmese, Tibetan, Hokkien, Hakka, Jingpo |
| **Austro-Asiatic** | Vietnamese, Khmer, Mon |
| **Austronesian** | Tagalog, Ilocano, Hawaiian, Malagasy, Samoan, Maori |
| **Afro-Asiatic** | Arabic, Hebrew, Berber, Hausa, Amharic |
| **Kra-Dai** | Thai, Lao |
| **Niger-Congo** (or Atlantic-Congo?) | Yoruba, Igbo, Wolof, Zulu, Swahili |
| **Dravidian** | Tamil, Kannada, Telugu, Malayalam |
| **Turkic** | Turkish, Uzbek, Kazakh, Chuvash, Uyghur |
| **Kartvelian** | Georgian, Mingrelian |
| **Uralic** | Finnish, Estonian, Hungarian, Sami |
| **Eskaleut** | Greenlandic, Yupik |

**Language isolate** = a language with no known relatives (any cousins are lost to history):
- **Basque** (northern Spain), **Ainu** (Japan), **Burushaski** (Pakistan)
- **Japanese** and **Korean**, but only if Okinawan and Jeju count as "dialects" of them
- endangered **Washo**; extinct **Sumerian**, **Etruscan**

Largest families by speakers (Wikipedia table on the slide):

| Family | Languages | Speakers |
|---|---|---|
| Indo-European | 448 | 3.2 billion |
| Sino-Tibetan | 453 | 1.4 billion |
| Niger-Congo (proposed) | 1,524 | 520 million |
| Afro-Asiatic | 366 | 499 million |
| Austronesian | 1,223 | 326 million |
| Dravidian | 84 | 253 million |
| Turkic | 35 | 180 million |
| Japonic | 12 | 129 million |

(The class's language presentations were mostly Indo-European, especially Romance.)

## Changes in the history of English
**Grammatical change** = a change in a language's morphology or syntax, as opposed to its sounds or word meanings (Jespersen's Cycle, below, is another).

**Case marking** = changing a noun's form to show its role in the sentence (subject, object, possessor), like *he* / *him* / *his*.

English lost a lot of its old morphology:
- **case marking** (survives only on pronouns and possessive *'s*)
- the informal 2nd-person ***thou*** (other Romance and Germanic languages keep one: French *tu*, German *du*)
- the **dual** pronoun ***wit*** "we two"
- **vowel change for tense** (survives in ablaut verbs: *swim/swam*)
- the **-en plural** (survives in *oxen, children*), as *-s* spread

It also went through the **Great Vowel Shift**.

**Norman Conquest (1066)**: French speakers conquered Germanic-speaking England (slide: the Bayeux Tapestry). English got lots of **Latinate vocabulary** from French, which became the "fancier" words. The animal in the field is English; the meat on the table is French:

| Native English | From French |
|---|---|
| *house* | *mansion* |
| *big* | *large* |
| *build* | *construct* |
| *gift* | *present* |
| *sheep* | *mutton* (French *mouton* = sheep) |
| *cow* | *beef* |

## Jespersen's Cycle
**Jespersen's Cycle** (Otto Jespersen, Danish, 1917) = a repeating pattern in how languages mark **negation**: the negator **weakens**, gets **reinforced by an extra word**, the extra word becomes the real negator, and the cycle starts over. Competing pressures:
- **mark negation clearly** (it's important!)
- make language **shorter and more efficient**
- put negation **early** (before the verb)

English stage 1, Old English (one negator before the verb):

| ic | ne | geseah |
|---|---|---|
| 1SG | NEG | see |
| I | not | see |

Stage 2, Middle English (second negator after the verb):

| I | ne | ysauȝ | nauȝt |
|---|---|---|---|
| 1SG | NEG | see | nothing |
| I | not | see | not |

Stage 3, Early Modern English (*ne* gone; one negator again): *I see not.*

Stage 4, today (do-support puts the negator before the main verb again): *I do not see / I don't see.*

French stage I, Old French:

| jeo | ne | dis |
|---|---|---|
| 1SG | NEG | say |
| I | not | say |

Stage II, standard French (both obligatory):

| je | ne | dis | pas |
|---|---|---|---|
| 1SG | NEG | say | NEG |
| I | not | say | not |

Stage III, colloquial French (*ne* dropped):

| je | dis | pas |
|---|---|---|
| 1SG | say | NEG |
| I | say | not |

## Semantic change
**Semantic change** = a change in what a word means over time.

| Type | Definition | Example |
|---|---|---|
| **Broadening** | meaning widens | *holiday*: "holy day" → any day off |
| **Narrowing** | meaning narrows | *meat*: "food" (*sweetmeat*) → animal flesh |
| **Bleaching** | meaning weakens | *awesome*: "full of awe" → "great" |
| **Pejoration** | meaning worsens (words for women often do!) | *mistress*: head of a household → woman in an affair; Old English *stincan* "smell (good or bad)" → *stink* |
| **Amelioration** | meaning improves | *terrific, wicked* |
| **Euphemism treadmill** | a polite word turns negative, so a new one is needed (marginalized groups, taboos) | *homeless → experiencing homelessness → unhoused*; *janitor → custodian → Building Services*; *privy → latrine/washroom, water closet → toilet → bathroom → restroom* |
| **Grammaticalization** | content word → **function word**, often with **phonetic reduction** | *will* "want" → future; *gonna* (movement) → future; ongoing **semi-modals** *have to, need to, have got to* |
| Bleaching + grammaticalization | both | *very*: "true" → intensifier |
| **Concrete → abstract** | via metaphor | *grasp* an object → an idea; *glowing* lamp → recommendation |
| **Subjectification** | comes to express **speaker attitude** | *while* "during" → "although" |
| Idiosyncratic | no general pattern | *gay*: "happy" → "same-sex attracted" |

The treadmill in Google Ngram (1800–2020): *privy* peaks ~1810 and fades, *toilet* peaks ~1920, *bathroom* soars after 2000, *restroom* and *washroom* stay small.

---

# Unit 12 — Endangered Languages

## How many languages are there?
**About 7,000** (Ethnologue), but counting is hard:
- language vs. dialect is **subjective**: "A language is a dialect with an army and a navy" (Max Weinreich)
- **mutual intelligibility** = whether speakers can understand each other; a somewhat objective test
- the number is **in flux**: languages die, and new ones are born

**Creole** = a full native language that grew out of language contact (often from a pidgin).

New languages are born by:
- **divergence** = one language splitting into two (North vs. South Korean; Brazilian vs. European Portuguese)
- **creolization** = a new creole forming (Singlish)

## Power-law vs. non-power-law distributions
**Power-law distribution** = a long-tail distribution: a few items are huge, then values plunge and flatten into a long tail of many small ones (frequency ∝ ~1/rank). Not a bell curve.

**Zipf's Frequency Law** (from [[Ling 2100 Exam 2 Notes|Exam 2]]) = word frequency follows a power law: a few very frequent words (function words), very many rare ones (content words), as in the Brown Corpus.

**Number of speakers per language** follows a power law too: a few giants, then thousands of small languages.

```tikz
\definecolor{corg}{RGB}{220,110,20}
\begin{document}
\begin{tikzpicture}[font=\small, x=0.0065cm, y=0.42cm]
\foreach \i/\l/\v in {1/English/1348,2/Mandarin/1120,3/Hindi/600,4/Spanish/543,5/Standard Arabic/274,6/Bengali/268,7/French/267,8/Russian/258,9/Portuguese/258,10/Urdu/230,11/Indonesian/199,12/German/135,13/Japanese/126}
  {\fill[corg] (0,-\i-0.35) rectangle (\v,-\i+0.35); \node[left] at (0,-\i) {\l}; \node[right] at (\v,-\i) {\v};}
\node[left,font=\small\itshape] at (0,-14.3) {\dots\ thousands more};
\draw[->,thick] (0,-15) -- (1500,-15) node[below left] {total speakers (millions)};
\draw[thick] (0,-15) -- (0,-0.3);
\end{tikzpicture}
\end{document}
```

**Not** power laws (these are bell-shaped):
- **word length** of Brown Corpus types (peak at 7)
- **token word length** in novels (*Alice in Wonderland, Huckleberry Finn, Pride and Prejudice, Ulysses, Beowulf*; peak ~3 letters)
- **human height** (overlapping bell curves for women and men)

## EGIDS: how vital is a language?
Key questions:
- are **kids learning it**, in stable numbers?
- is it used (in writing) for **education, media, culture, trade, politics**, and at what scale?

**EGIDS** (Expanded Graded Intergenerational Disruption Scale) = a scale of language vitality, from most to least vital:

| Level | Meaning | Example |
|---|---|---|
| **International** | between nations: trade, knowledge, policy | English, Spanish, French, Arabic |
| **National** | national education, work, media, government | Japanese, Turkish |
| **Provincial** | the same within a major region | Catalan |
| **Wider communication** | work and media across a region, no official status | West African Pidgin, Javanese(?) |
| **Educational** | vigorous, standardized, literature sustained by schools | Quechua (Peru), Yiddish (New York, Israel)(?) |
| **Developing** | vigorous; standard literature used by some, not yet sustainable | Frisian (Netherlands), Welsh |
| **Vigorous** | **all generations** face-to-face, sustainable, mostly unwritten | Burushaski (Pakistan) |
| **Threatened** | all generations, but **losing users** | Chuvash (Russia) |
| **Shifting** | parents' generation uses it but **doesn't pass it on** | Hawaiian (some revitalization) |
| **Moribund** | only **grandparents** and older speak it | Tofa (Siberia) |
| **Nearly extinct** | only grandparents, with **little chance to use it** | Washo (Lake Tahoe), Ainu (Japan) |
| **Dormant** | **symbolic** heritage use only (a mealtime prayer nobody understands; like many immigrant families' grandparent language) | Manx, Cornish, Pomo (California) |
| **Extinct** | unused, and **no ethnic identity** tied to it | Powhatan (Virginia), Etruscan |

## Why languages become endangered or die
**Language shift** = a community switching to another language and not passing its own on.

| Cause | Examples |
|---|---|
| **Speakers die, are displaced or murdered**: disaster, disease, war, forced displacement, **genocide** | **Powhatan** (extinct) and many Indigenous American languages; **Yiddish** (borderline vulnerable): 85% of Holocaust victims spoke it |
| **Speakers discouraged or prevented**: marginalization, colonization, power imbalance, "just a dialect" stigma | **Navajo** boarding schools (1800s–1970s) required English; **Welsh, Irish, Scots** under powerful English-speaking settlers; **Okinawan** shifting to Japanese, the language of school, business, media |
| **Speakers incentivized to shift** (how different from the row above?) | **immigration**, **urbanization** (speak the place's language); powerful newcomers (colonization?); **intermarriage** (an L1+L2 speaker and an L2-only spouse raise L2 kids) |

**Lost** when a language dies:
- ties to **heritage** and elders
- group cohesion and status
- **stories, songs, beliefs, traditions, knowledge**
- **linguistic diversity**, for science and heritage

**Is it a problem?**
- Genocide, repression, and colonialism clearly are.
- Immigration, urbanization, intermarriage? Sad, maybe "natural" (as many tragedies are), but whether and how to prevent it is complicated, like **endangered species**.
- And new languages are born (Singlish; North vs. South Korean).

## What people can do
- **Everyone**: oppose genocide, violence, repression, colonialism; advocate cultural rights.
- **Communities**: speak it to kids, teach appreciation, create media in it.
- **Governments**: give it recognized status (education, signage, documents, medical care); encourage learning it as an L2; protect the community.
- **Linguists**:
  - **correct myths** ("it's an illogical/ugly/outdated dialect," "kids can only learn one language well": both false), but don't tell parents what to speak
  - **parallel corpus** = the same text in two languages
  - **document** the language with communities: grammars, songs, texts, video, storybooks, teaching materials, archives, writing systems, parallel corpora
  - **theoretical research**, e.g. **Ryan Bochnak** on **Washo**: it has no comparative or superlative forms, so "this pinecone is bigger" is "This pinecone is big; that one is not big."

## Language revitalization
**Revitalization** = communities (with governments and linguists) expanding a language's status and use, through:
- **signage**, documents, place names (Irish, Basque, Welsh street signs)
- **schools** (Maori language nests, below)
- **materials** (Duolingo **Navajo**)
- **books, media, movies**

What counts as success?

**Hebrew**, the clearest success, was **resurrected**:
- written while spoken (the Tanakh, ~6th century BCE)
- then **died out as a spoken language**, as Jews spoke local Jewish varieties (**Yiddish, Ladino, Judeo-Greek, Jewish Malayalam**)
- but survived **in writing and prayer**; its alphabet also wrote Yiddish (slide: a Yiddish Crisco cookbook)
- the **Zionist movement** (1800s–1900s) revived it with schools and social pressure
- now Israel's **official language** (signs in Hebrew, Arabic, English)
- names were Hebraized: PM **David Ben-Gurion** was born Grün (German "green")

**Maori**, a "success"?
- Colonized by English speakers, claimed for the British Empire in **1840**; after WWII, Maori moved to **cities** and learned English to get ahead; children were **punished** for speaking Maori at school.
- **Maori Language Act 1987**, from late-20th-century diversity, Indigenous-rights, and anti-colonial movements: **official status**, the right to use it in courts, a promotion commission.
- **Language nests** = Maori preschools (from the 1980s), which also employ Maori women as teachers.
- Bilingual signs and place names; White (Pakeha) New Zealanders use Maori phrases as national identity.
- PM **Jacinda Ardern** named her daughter (2018) **Neve Te Aroha** (*Te Aroha*: a town; *aroha* = "love," cognate with Hawaiian *aloha*) and wants her bilingual. Disney's *Moana* and *Encanto* have Maori versions.
- **2018 census**: 4% (186,000 people) can "talk about everyday things" in Maori, vs. ~20% ethnically Maori. Success? Future?

---

# Unit 13 — Text as Data

**Text as data** = a **bottom-up, data-driven**, cross-disciplinary approach that mines huge **written digital corpora** (books, news, Wikipedia, tweets), instead of building theory and representations (phonemes, trees, entailments, maxims), mostly of speech.

## Fields that use text as data

| Field | Study | Finding |
|---|---|---|
| **Digital humanities** (computational study of literature and culture) | Underwood, Bamman & Lee 2018: guess a character's gender from "X smiled" | men **grin, chuckle**; women **smile, laugh**. Accuracy falls ~75% (1800s) → ~65% (2000): **fiction is less gender-stereotyped** |
| **Computational social science** (studying society through data) | Demszky et al. 2019: tweets on 21 **mass shootings**; party labeled from **who the tweeter follows** | different topics (Republicans: investigation, shooter's identity; Democrats: laws & policy, solidarity). Democrats call shooters of color "**crazy**" and White shooters "**terrorists**"; Republicans the reverse |
| **Corpus linguistics** (text to study language itself) | Futrell, Mahowald & Gibson 2015, with **Universal Dependencies** | in all **37 languages**, dependencies are **shorter than random** |
| Corpus linguistics | Potts, "On the negativity of negation" | ***not*** is **more frequent in bad reviews** (IMDB: falls steadily from 1 to 10 stars) |
| Computational social science | Freedman & Jurafsky 2011, potato chip ads | **expensive** bags use **more negation** |

**Why is negation negative?** It's used in **dispreferred** moves: rejecting, disagreeing, less-informative claims. That would be surprising if negation were purely logical.

**Potato chips**: expensive bags use negation to set themselves apart:
- *no fake colors... **no** wiping your greasy chip hands on your jeans* (popchips)
- ***never** fried, **never** baked*
- *we **don't** wash out the natural potato flavor*

This fits Pierre **Bourdieu**'s idea that **refined taste is distaste for others' (poorer people's) taste**. Other differences:
- cheap bags stress **tradition, history, location** ("freshness of the islands")
- expensive bags stress **health** ("no trans fat"), **naturalness, ingredients**

**Annotations** = labels added on top of text, often judgments not obvious from it (tweeter's party, shooter's ethnicity, dependency structure), made by **humans** (grad students, Mechanical Turk) or **systems trained** on human labels.

## Word meanings as vectors
Knowing a word means knowing:
- what it **refers to**
- how to **use** it in a sentence (*I have a dog*) and what it contributes
- its **hypernyms** (broader terms: *dogs are animals*) and **hyponyms** (narrower terms: *poodles are dogs*)
- **related words** (*bark, cat, walk*)
- its **formality** (*doggie*)
- its **sentiment** (*win* is positive)

**The problem for computers:**
- to a computer, *dog* is just a **string** (a dictionary is just longer strings)
- text is **categorical**, but computers excel with **numbers** (order, plotting, math), far more than people can hold in mind

**Vector** = an ordered list of numbers: a point or arrow in space.

**Cosine similarity** = how closely two vectors point the same way (1 = same direction, 0 = unrelated).

**Word vector** (word embedding) = a word's meaning as a vector, built so that words used in similar ways get similar vectors.

**Nearest neighbors** = the words whose vectors are most similar (highest cosine similarity) to a given word's: *dog*'s are words like *puppy, cat*.

**Old idea 1: RGB colors** (1800s light and photography research): cosine similarity shows **purple is closer to violet than to green**.

| Color | R | G | B |
|---|---|---|---|
| red | 255 | 0 | 0 |
| yellow | 255 | 255 | 0 |
| green | 0 | 255 | 0 |
| purple | 128 | 0 | 128 |
| violet | 127 | 0 | 255 |

**Old idea 2: Osgood et al. 1957.** Annotators rate words on three scales:
- **valence** = pleasantness
- **arousal** = intensity
- **dominance** = control

So words have **emotional** as well as denotational meaning.

**Sentiment analysis** = automatically detecting the emotional valence of text (for business and research); it builds on valence ratings.

| Word | Valence | Arousal | Dominance |
|---|---|---|---|
| *win* | 0.9 | 0.7 | 0.8 |
| *compete* | 0.6 | 0.7 | 0.8 |
| *lose* | 0.1 | 0.5 | 0.2 |

Length-3 vectors are about a human's limit; computers handle **any length**. But longer vectors of what?
- **J.R. Firth** (British corpus linguist, 1890–1960): "**You shall know a word by the company it keeps**": words with similar meanings appear in similar contexts.
- In Reddit comments, *dog* and *cat* appear near *cute*, and *election* near *American*.

**Word-by-context matrix** (word-context matrix) = a table counting how often each word appears near each context word. Each word's column is its vector:

| Context word | *dog* | *cat* | *election* |
|---|---|---|---|
| *cute* | 2 | 2 | 0 |
| *American* | 1 | 0 | 2 |

```tikz
\usetikzlibrary{arrows.meta}
\definecolor{cblu}{RGB}{31,90,200}
\definecolor{cgry}{RGB}{170,170,170}
\begin{document}
\begin{tikzpicture}[font=\normalsize, scale=1.6]
\draw[cgry] (0,0) grid (3,3);
\draw[->,thick] (0,0) -- (3.3,0) node[right] {\emph{American}};
\draw[->,thick] (0,0) -- (0,3.3) node[above] {\emph{cute}};
\draw[-{Stealth[length=3mm]},very thick,cblu] (0,0) -- (0,2) node[left] {\emph{cat} (0, 2)};
\draw[-{Stealth[length=3mm]},very thick,cblu] (0,0) -- (1,2) node[above right] {\emph{dog} (1, 2)};
\draw[-{Stealth[length=3mm]},very thick,cblu] (0,0) -- (2,0) node[above] {\emph{election} (2, 0)};
\end{tikzpicture}
\end{document}
```

Real matrices are **massive** (vocabulary × vocabulary), so they're compressed into shorter vectors:
- **Word2Vec** learns vectors by **guessing a word from its collocational context** (surrounding words)
- **GloVe** learns them from the **probability of two words being neighbors**
- you can build your own or download **pre-trained** vectors from huge corpora (demos: projector.tensorflow.org, epsilon-it.utu.fi/wv_demo)

**Uses:**
- **Semantic change** (Hamilton et al. 2016, Corpus of Historical American English): **frequent words change more slowly; polysemous words change faster.**

| Word | Nearest neighbors, then | Nearest neighbors, 1990s |
|---|---|---|
| *gay* | 1900s: *cheerful, frolicsome, witty* | *homosexual, lesbian, bisexual* |
| *broadcast* | 1850s: *sow, seed, scatter* (1900s: *newspapers, circulated*) | *television, radio* |
| *awful* | 1850s: *majestic, solemn, awe* | *terrible, horrible, weird* |

- **Input to machine learning**: a model already "knows" *pills* ≈ *medicine*; labels come **from the data itself**, no annotators needed.

**Problem: polysemy.** One vector per **type** blends different senses:
- *mouse* the animal: *a dying mouse on the floor*; *the dorm had a mouse problem*
- *mouse* the device: *move the mouse pointer*; *use a mouse and play it like a first-person shooter*

The fix: represent **tokens in context**.

## Language models
**Language model** = a model that predicts words from context. Its training tasks aren't useful in themselves, but they force it to distill a lot about language. In both kinds below, the labels come straight from the corpus.

### Masked language models
Example: **BERT** (Devlin et al., Google).
- **Masked-word prediction** = blanking out **15%** of words and filling them in: *One of the most ___ recognised animal symbols... the lion has ___ extensively...*
- **Bidirectional** = seeing the words on **both** sides of the blank.
- **Next-sentence prediction** = a second task: did two sentences really appear together? (*the lion inhabits grasslands* + *It is usually more diurnal...* vs. + *shellfish are not actually fish*)
- **Pre-training** = this general training, done first.
- **Fine-tuning** = extra task-specific training afterward, for **downstream tasks** (spam, hate speech, sentiment). Like push-ups and squat jumps preparing you for many sports.

### Generative language models
Examples: ChatGPT, Llama, Gemini.
- Training: predict the **next word from the left context**, **update the weights** to favor the actual word, and move on. There's no second task; just train on as much data as possible.
- **Teacher forcing** = predicting word *i*+1 from the **actual** word *i*, not the model's own guess.
- **Alignment** = training with **human feedback** to be **helpful, honest, harmless**, not just to produce plausible internet text.

The human-feedback figure (Ouyang et al. 2022) has three steps:
1. humans write example answers, and the model is fine-tuned on them
2. humans **rank** model answers to train a **reward model**
3. the model is optimized against the reward model with reinforcement learning

## Humans vs. computers

| | Humans | Computers |
|---|---|---|
| Amount of text | small | massive |
| Approach | qualitative | quantitative |
| Words refer to... | things **outside language** | **nothing outside** the text |
| Result | a **mental picture** the author intended | a **statistical picture** of co-occurrence the author didn't intend |

## Ethics
- Whose text is this? How are **privacy** and **authorship** respected?
- Whose text is **missing**?
- Text exists because **people made it**: don't lose sight of them, or of those left out.
