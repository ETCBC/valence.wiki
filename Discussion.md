# Verbal Valence
Study of verbal valence patterns in Biblical Hebrew. Part of the SYNVAR project.

# Main idea

The meaning of verbs depends critically on the number and nature of the complements found in their neighbourhood.
It is possible to write a flowchart, that lists those meanings as a function of the patterns of complements.

Having a linguistic text database of the Hebrew Bible at our disposal, it is possible to implement those flowcharts 
into an algorithm and apply that algorithm to all verb occurrences in the Hebrew Bible.

# Complications

While the idea expressed above is simple, the execution of it meets a number of challenges.

## Data correction

The ETCBC data has been encoded by an ongoing effort of decades, during which principles of encoding and linguistic theories
were subject to change. This has led to several inconsistencies in the details of the encoding, in particular the assignment of
functions to phrases.

We have met this challenge by implementing a data correction workflow, where faulty phrase function assignments have been replaced
by better ones.

## Data enrichment
 
Moreover, the stance of the ETCBC encoders is objectivistic: a piece of markup is applied only when there
is objective, measured evidence to do so.
On the other hand, the traits needed by the flow charts to base decisions on, are often at a higher level of interpretation.
For example, the notion of *indirect object* is not present in the ETCBC encoding.

We have met this challenge by enriching the encoding with a bunch of higher level features, that we compute from the ensemble
of lower level features. We also have a workflow in place to manually adjust the outcome of this process.

However, the present results do not rely on manual enrichment, because the enrichment algorithm is still work in progress.
For now, we bet on improving the algorithm, rather than supplying manual enhancements.
In this stage, manual enhancements are counter productive, because checking manual enhancements after updates to the algorithm, is an
extra layer of complexity, especially when the vocabulary of the enrichments is in development as well.

## Target language dependency

When talking about the meanings of Hebrew verbs in English, the verbal valency patterns in the Enlish language interfere with those
in the Hebrew language. 
This hampers a clear organization of meanings of Hebrew verbs in their own terms, and may camouflage complexities in Hebrew meanings,
or complicate simple meaning structures.

We deal with this challenge by decoupling the valency patterns from the meanings. 
So, for each verb context, we annotate its valency pattern, categorize the relevant bits of context, and leave it there.
For selected verbs, we have an explicit map from valency patterns to meanings in English, a.k.a. the *flowchart*. 
For those verbs, we will insert a link to the flowchart of that verb.

