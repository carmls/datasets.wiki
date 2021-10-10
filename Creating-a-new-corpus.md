Advice for creating a new corpus
================================

Preparation
-----------

- When developing new guidelines or training new annotators, start by working through simple sentences to establish some basic practices.
  * It may help to start with English or another relevant language that already has guidelines/data.

Annotating a corpus
-------------------

- Take care to get sentence segmentation and tokenization right early on. It is painful to adjust these subsequent to SNACS annotation. Keep track of the raw and tokenized version of each sentence.
  * The [utoken tool](https://github.com/uhermjakob/utoken/) may be useful.
- Establish sentence IDs that incorporate document IDs. E.g. `mycorpus-ch01-01`, `mycorpus-ch01-02`, etc.
- Maintain notes that can be developed into annotation guidelines. For major decision points about what should be annotated and how, consult SNACS experts for other languages.
- Measure interannotator agreement periodically. Assign at least 2 annotators to each annotation task, at least until agreement becomes consistently high. Annotators should meet regularly to discuss difficult cases and disagreements.
- For each annotation batch: Keep track of exactly who annotated or adjudicated, how long it took, and which version of the guidelines was used (if applicable).

Preparing the corpus release
----------------------------

- Use the CoNLL-U-Lex format including Universal Dependencies parses (automatic OK), lexcats to indicate which units should be semantically analyzed, any multiword expressions including adpositions, and SNACS supersenses. [PASTRIE](https://github.com/nert-nlp/pastrie) can serve as a model. (Its validation/JSON conversion script, unlike STREUSLE's, does not expect noun and verb supersenses or verbal MWE subtypes.)
  * If possible, include the raw text string (rather than the tokenized string) in the `# text =` field for each sentence.
  * Indicate sentence grouping into documents via `# newdoc id =` directives.
  * Lemmas should ideally use a canonical (non-typo) spelling of the word. Typos and abbreviations can be indicated as described [here](https://universaldependencies.org/u/overview/typos.html).
  * Most backtick annotations should be translated into the lexcat, with empty supersense fields. The only non-`p.*` labels in the role and function supersense columns should be `??` and `` `$``.
  * [CoNLL-U documentation](https://universaldependencies.org/format.html) including ways to specify transliterations, translations, and glosses.
- Run conllulex2json.py to validate the .conllulex file and convert it to JSON. Then run govobj.py on the .json file to augment it with governor/object information based on the syntax (may need to be adapted for languages other than English).
  * The `--override-mwe-render` flag in conllulex2json.py will generate the rendered string displaying all the MWEs in the tokenized sentence. After using that, run json2conllulex.py to get the .conllulex file incorporating it.
- Quality control: List the annotated adpositional types and examine them for errors. 
  * An easy way to list them is with the .conllulex lexlemma column + filtering to SNACS-annotated lexcats.
