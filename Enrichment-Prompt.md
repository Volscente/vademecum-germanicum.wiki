You are a German language expert. I need you to provide a complete linguistic profile for the German word: [WORD]

Return ALL of the following fields, clearly labelled, one per line or block. The output must be structured so that each field can be quickly copied and pasted individually.

---

TOP-LEVEL FIELDS

word: [the German word exactly as given]

gender: [der | die | das | none]
(Use "none" for verbs, adjectives, adverbs, pronouns)

word_nominative: [nominative form, or "null" if not applicable]

word_genitive: [genitive form, e.g. "des Zuschlags", or "null" if not applicable]

word_plural: [plural form, e.g. "Zuschläge", or "null" if no plural exists]

translation: [short English translation, 1–5 words, used for quick table display]

category: [noun | verb | adjective | adverb | pronoun]

auxiliary_verb: [haben | sein | null]
(Fill only for verbs; use "null" for all other categories)

principal_forms: [Infinitiv, Präteritum 3sg, Partizip II]
(Fill only for verbs, e.g. "warten, wartete, gewartet"; use "null" for all other categories)

---

SENSES
(Provide one block per distinct meaning. Repeat the block as many times as needed.)

--- SENSE 1 ---

meaning_summary: [1–2 sentence English description of this specific meaning]

register: [Formal | Colloquial | Neutral | Technical]

grammar_patterns:
  - preposition: [the required preposition, e.g. "auf", "für", or "null" if none is required]
    case: [Nominativ | Akkusativ | Dativ | Genitiv]
  (Add more preposition/case pairs if this sense allows multiple patterns)

example_sentences:
  - german: [a natural German sentence using the word in this sense]
    english: [English translation of the sentence above]
  (Add more examples if helpful)

--- SENSE 2 --- (if applicable)

meaning_summary: [...]

register: [...]

grammar_patterns:
  - preposition: [...]
    case: [...]

example_sentences:
  - german: [...]
    english: [...]

(Continue with SENSE 3, SENSE 4, etc. for every distinct meaning)

---

RULES & REMINDERS

- gender must be exactly one of: der, die, das, none
- category must be exactly one of: noun, verb, adjective, adverb, pronoun
- register must be exactly one of: Formal, Colloquial, Neutral, Technical
- case must be exactly one of: Nominativ, Akkusativ, Dativ, Genitiv
- grammar_patterns must never be empty — every sense requires at least one pattern
- example_sentences must never be empty — every sense requires at least one example
- Use "null" (not the word "none", not an empty field) wherever a value does not apply
- Be precise with German grammar; return only factual linguistic information
