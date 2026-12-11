# 2026-12-11 WG AP Suite Call Series A

Meeting held 10:00 Eastern Daylight Time (15:00 UTC)

## Attendance

 - Darius Kazemi, Chair
 - David Roetzel
 - plh
 - Evan Prodromou <acct:evanprodromou@socialwebfoundation.org>
 - Matthias Pfefferle <acct:pfefferle@notiz.blog>
 - Ryan Barrett snarfed.org
 - a <trwnh.com> (they/them, scribing)
 - Renaud Chaput
 - bumblefudge.com ( https://identity.foundation/ , DID Methods WG)

## Agenda

1. Introductions, Code of Conduct
  2. scribe, (a)
3. FPWD status
4. Discussion: opt-in / opt-out explainer https://github.com/liam-roche/activitypub-public-content-expectations
5. Discussion: `figure` vs `aside` for JSON-LD examples https://github.com/w3c/activitypub/issues/680
6. Discussion: moving terms to Activity Vocabulary https://github.com/w3c/activitypub/issues/697
7. PRs to review
   - fix: shorten examples in section 1 so they don't scroll; closes #669 https://github.com/w3c/activitypub/pull/688
   - doc: examples for outbox; closes #537 https://github.com/w3c/activitypub/pull/690
   - doc: RFC 7231 -> RFC 9110; closes #503 https://github.com/w3c/activitypub/pull/691
   - fix: All objects have -> All objects MUST have https://github.com/w3c/activitypub/pull/692
   - Update and align changelog https://github.com/w3c/activitypub/pull/696
   - Fix: Better description of content negotiation (#607) https://github.com/w3c/activitypub/pull/699
   - Add: Note discrepancy on Remove.target in AP vs origin in AS2 (#657) https://github.com/w3c/activitypub/pull/701
   - Fix: Move example of actor out from in between properties (#613) https://github.com/w3c/activitypub/pull/702
   - Fix: Align C2S activity+json guidance with other sections (#570) https://github.com/w3c/activitypub/pull/703
   - Fix: Example uses array for single value (#507) https://github.com/w3c/activitypub/pull/704
   - Fix: ambiguous use of "A link to" (#505) https://github.com/w3c/activitypub/pull/706
8. Continue AP suite group read through

## Minutes

### FPWD

plh: it's up! https://www.w3.org/TR/2026/WD-activitypub11-20261210/

#### changelog

... but the changelog didn't make it in. we need to integrate the changelog.

Evan: maybe while doing PRs we should document our changes in the changelog

plh: other option is to maintain a static changelog section, and add additional entries

Evan: should we keep a long changelog when we go to TR or is it okay if it gets wiped again?

Darius: makes sense to have a changelog instead of using the w3c diff tool. PR is in agenda. https://github.com/w3c/activitypub/pull/696

#### horizontal review

plh: we get to decide when we start HR -- request review from TAG. we need this

Darius: we must trigger it now per our charter.

plh: it will take us some time to do this, good catch on getting it starte4d sooner rather than later. See https://github.com/w3c/activitypub/issues/707

#### what about AS2 FPWD?

Evan: ^

Darius: Maybe Q1 or Q2 2027 would be ambitious! Depends on how long the AP work takes.

Evan: AP work entangled with or depends on AS2 in several cases.

Ryan: We do need to do AS 2.1 anyway, ideally before rolling in new changes on top of that

Evan: merge has happened already in editor's draft of AS2-core! https://w3c.github.io/activitystreams/

### opt-in / opt-out explainer

https://github.com/liam-roche/activitypub-public-content-expectations

Chris: Liam wrote this explainer to document de facto expectations regarding addressing as:Public

... please comment if you see anything this document missed.

... hoping for a longer discussion in January but seeking comments

... are there any gaps in the protocol, or does this all mean something else? nothing being proposed for the spec right now, but just exploring the problem space.

Darius: My sense is this is ideal CG work, especially given we have a Trust and Safety TF in the CG that has done a lot of thinking around this problem. I'm not CG chair but this seems worth pursuing there, or put out a CG Draft recommendation set regarding this topic. I would like to see broad participation with something like this. I'll propose this as a next step at the next joint meeting.

Evan: Seems like legal aspects. Also cultural norms are not universal but people feel very strongly about opt-in, not opt-out -- these people are very vocal about it. On the HTML web it took decades to work this stuff out, and it will likely take a long time to work out here as well. We can maybe provide tools but not rules.

Darius: Not setting policies for everyone but giving people tools to set their own policies

Ryan: We want to be careful in tackling this -- opt-in and consent-first is laudable in a lot of ways but technically conflicts with how things work. Not sure what can be done to solve this; we need to manage our expectations of how much is possible to do here.

Bumblefudge: Aggregation TF might have some input too. It's further than just microblogging vs non-microblogging; not baked into the low level protocol. CG could work on extending this. Also has multiple items on the same page (not all posts on a profile have the same policy; not all posts in a timeline have the same human subject). Maybe smaller ask here? Get 1 or 2 big implementations to mark messages in a certain way, so that they can be acted upon in a certain way?

Chris: You mentioned baking into the protocol, I agree we can't bake policy into protocol but we can introduce parameters and features for desired use cases and mode of sharing. Impls can then make use of those features.

EP: There is a FEP about Creative Commons markup, which I'd love to bring into the W3C work https://w3id.org/fep/6757

Ryan: Opt-out preferences FEP: https://w3id.org/fep/5e53

... Search consent signals FEP: https://w3id.org/fep/268d

a: https://www.w3.org/TR/odrl-model/ and https://www.w3.org/TR/odrl-vocab/ as well

### discussion on figures vs asides

https://github.com/w3c/activitypub/issues/680

Darius: bringing this up briefly for async followup

a: basically use figure for figures and aside for asides; the question is when one is more appropriate than the other

Evan: respec and other docs using it are mostly using aside for code examples

a: in interest of time can we move on to other agenda points? we can follow up async

### tangent on how to +1 a PR

David: I approved PRs as muscle memory; do we need to do this, or is a comment enough, what about a thumbs up react?

Darius: all in theory should work here

### moving terms to AS2-Core

https://github.com/w3c/activitypub/issues/697

Evan: for historical reasons some terms were defined in AP and not AS2; they used to be extensions to AS2 but got integrated into AS2 context. AS2 was worked on before AP.

... would be interesting / valuable to consider if some more general properties should be moved over.

Darius: no weird situations for missing terms or anything

... table seems reasonable division of terms to me.

Evan: we could define everything in AS2 but then some terms have behaviors defined in AP. what's our heuristic for "intrinsic to AP" vs "general social data markup"

a: moving terms to AS2 means people could use them without AP behaviors

### PR review

#### fix: shorten examples in section 1 so they don't scroll; closes #669 https://github.com/w3c/activitypub/pull/688

Class 2

#### doc: examples for outbox; closes #537 https://github.com/w3c/activitypub/pull/690

Darius: Class 3

a: really? or class 2?

Darius: previous discussion argued they could affect interpretation

Evan: when they highlight or challenge assumptions I'd say they are Class 3. Reasonable to say 2 by default, 3 if challenged.

Darius: I'll leave this one as Class 3 since I've already tagged it, but good note moving forward

#### doc: RFC 7231 -> RFC 9110; closes #503 https://github.com/w3c/activitypub/pull/691

Class 2, changes text to point to new spec

#### fix: All objects have -> All objects MUST have https://github.com/w3c/activitypub/pull/692

Class 3

a: potential objection here -- in practice, objects exist without id and/or without type.

Evan: Let's discuss this async

#### Update and align changelog https://github.com/w3c/activitypub/pull/696

Darius: Class 2? Is the changelog part of the text?

Evan: +1 to Class 2

#### Fix: Better description of content negotiation (#607) https://github.com/w3c/activitypub/pull/699

a: this PR doesn't change any normative text, it just reorders it. to me that's a Class 2, but I'm open to arguments on why it might be Class 3 instead

Ryan: reading it I think it's Class 2 as well

Darius: We can change the class later if we get disagreements; moving things around seems Class 2 for now.

### Add: Note discrepancy on Remove.target in AP vs origin in AS2 (#657) https://github.com/w3c/activitypub/pull/701

Evan: Class 2 since it's not proposing a change

#### Fix: Move example of actor out from in between properties (#613) https://github.com/w3c/activitypub/pull/702

Darius: Class 2 for shifting an example around

#### Fix: Align C2S activity+json guidance with other sections (#570) https://github.com/w3c/activitypub/pull/703

Darius: touching RFC 2119 keyword makes this Class 3

#### Fix: Example uses array for single value (#507) https://github.com/w3c/activitypub/pull/704

Darius: I'd say Class 2 since it touches user-facing text even if it's an example

... 2 requires a 7-day comment period, 1 can be merged immediately

Evan: AS2 normatively says to match the compacted form. One thing we could do is use an automated tool to keep examples in AS2 compacted form? I don't know if that's too much...

Darius: If someone writes an example linter then go ahead, but sure

#### Fix: ambiguous use of "A link to" (#505) https://github.com/w3c/activitypub/pull/706

Class 3, challenges assumptions

### AOB

plh: HR issue has been filed https://github.com/w3c/activitypub/issues/707

... world has changed since 2016 era

Darius: Some reviewers may be familiar with old work; hopefully they can take a step back and review it as a new document. I'll follow up with plh later on this.

... Any FOSDEM goings-on?

Evan: Social Web Dev Room

... Side event on Trust and Safety by SWF

... Also session on Economics of Social Networks (user-run cooperatives)
