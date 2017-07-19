# Recommendation
USFM 3 is the Ideal data format for Source Language Scripture Texts in D43 API

## Current standard formats
- CSV: from editors
- OSIS: for Greek/Hebrew Source texts
- USFM: for GL & OL Scripture

## Use CSV
### Notes:
- Don't use in tC
- Use for source files
- Use for editing team
### Pros:
- One format from beginning to end
- Preserves all content natively
- Easy to edit with Google Sheets, Excel, Open Office
- Easy to track changes
### Cons
- Not standard for Scripture interchange format
- Requires maintaining another format in API and apps
- Different ingestion format from other Scriptures
### Example Verse:
```csv
MID,ORDER,VERSE,WORD,UWORD,UMEDIEVAL,LEXEME,LEMMA,ULEMMA,SYN,MORPH,LEX,PUNC
BHP,1,010101,biblos,βιβλοσ,Βίβλος,9760,biblos,βίβλος,N.,....NFS,.,
BHP,2,010101,genesews,γενεσεωσ,γενέσεως,10780,genesis,γένεσις,N.,....GFS,.,
BHP,3,010101,=iu,ι̅υ̅,Ἰησοῦ,24240,ihsous,Ἰησοῦς,N.,....GMS,.,
BHP,4,010101,=cu,χ̅υ̅,χριστοῦ,55470,cristos,Χριστός,N.,....GMS,.,","
BHP,5,010101,uiou,υιου,υἱοῦ,52070,uios,υἱός,N.,....GMS,.,
BHP,6,010101,daueid,δαυειδ,Δαυεὶδ,11380,daueid,Δαυείδ,N.,....GMS,I,","
BHP,7,010101,uiou,υιου,υἱοῦ,52070,uios,υἱός,N.,....GMS,.,
BHP,8,010101,abraam,αβρααμ,Ἀβραάμ,110,abraam,Ἀβραάμ,N.,....GMS,I,.
```

## Use OSIS
### Notes:
- Only use for publishing
- Don't use in tC
- Use for 3rd parties
### Pros:
- Preserves all content natively
- Standard for Source Texts
### Cons:
- Not a standard we currently use
- Requires maintaining another format in API and apps
- Hard to edit
- Hard to track changes
### Example Verse:
```xml
<verse osisID="Matthew.1.1">
  <w lemma="βίβλος" strongs="G9760" morph="N./....NFS" >βιβλοσ</w>
  <w lemma="γένεσις" strongs="G10780" morph="N./....GFS" >γενεσεωσ</w>
  <w lemma="Ἰησοῦς" strongs="G24240" morph="N./....GMS" >ι̅υ̅</w>
  <w lemma="Χριστός" strongs="G55470" morph="N./....GMS" >χ̅υ̅</w>
  <w lemma="υἱός" strongs="G52070" morph="N./....GMS" >υιου</w>
  <w lemma="Δαυείδ" strongs="G11380" morph="N./....GMS" >δαυειδ</w>
  <w lemma="υἱός" strongs="G52070" morph="N./....GMS" >υιου</w>
  <w lemma="Ἀβραάμ" strongs="G110" morph="N./....GMS" >αβρααμ</w>
</verse>
```

## Use USFM 3
### Notes
- Use in tC and uW apps
- Maybe use for source files
- Maybe use for editing team
- May require converting morphology in editing to another standard
- Latest spec: https://ubsicap.github.io/usfm/attributes/index.html#user-defined-attributes
### Pros:
- Standard for GL & OL Scripture
- Mostly implemented in all uW apps
- Use dev time from other formats to focus on this one
- Maintain one format for all scripture
- Easy to track changes
- Maybe use for editing team
- Could be used as one format from editing to publishing
- Easy to create sample verse
### Cons:
- Doesn't natively support all data
- Requires user defined attributes, `x-myattr`, to preserve all data
- Recommended release spec 3 isn't officially finalized
### Example verse:
```usfm
\v 1
\v 1
\w βιβλοσ|lemma="βίβλος" strongs="G9760" x-morph="N./....NFS" x-lex="." \w
\w γενεσεωσ|lemma="γένεσις" strongs="G10780" x-morph="N./....GFS" x-lex="." \w
\w ι̅υ̅|lemma="Ἰησοῦς" strongs="G24240" x-morph="N./....GMS" x-lex="." \w
\w χ̅υ̅|lemma="Χριστός" strongs="G55470" x-morph="N./....GMS" x-lex="." \w,
\w υιου|lemma="υἱός" strongs="G52070" x-morph="N./....GMS" x-lex="." \w
\w δαυειδ|lemma="Δαυείδ" strongs="G11380" x-morph="N./....GMS" x-lex="I" \w,
\w υιου|lemma="υἱός" strongs="G52070" x-morph="N./....GMS" x-lex="." \w
\w αβρααμ|lemma="Ἀβραάμ" strongs="G110" x-morph="N./....GMS" x-lex="I" \w.
```
