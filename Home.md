<a name="top">

![fabric](Images/ValenceNTN.png)
![fabric](Images/tfSmall.png)

# Verbal valence
Here we explain the idea of using verbal valence for differentiating between verb meanings, and we show an implementation of that idea in software, using the ETCBC linguistic text database of the Hebrew Bible as source, and the website SHEBANQ as place to show results.

## Authors
Janet Dyk and Dirk Roorda

More ... [Authors](Authors)

## Idea and Discussion
The basic idea is simple, but there are a few challenges when implementing those.

Read more ... [Discussion](Discussion)

## References

Articles that contain a fuller exposition of the ideas behind the flow charts.

[References](References)

## Sources
Everything that is needed to reproduce the results is available as open source software and as open data.

Read more ... [Sources](Sources)

## Legend
Our program analyses the context of each verb occurrence.
The result of the analysis is a *label*, which codes the number and nature of the constituents found in the context.

We refer to those labels in the annotations we generate and in the flow charts we define.

Read more ... [Legend](Legend)

## Flowcharts
For some verbs we have concrete flowcharts, mapping the *label* to meanings.

See the *side bar* for a list of verbs with a flow chart.

## Results
The results of context analysis and flowchart are
stored as a bunch of features in a [text-fabric module](https://github.com/ETCBC/valence/tree/master/tf/4b).
See it in action in this [notebook](https://github.com/ETCBC/valence/blob/master/notebooks/senses.ipynb).

Moreover, the information is also converted to a set of
[annotations](https://shebanq.ancient-data.org/hebrew/note?version=4b&id=Mnx2YWxlbmNl&tp=txt_tb1&nget=v)
to the website
[SHEBANQ](https://shebanq.ancient-data.org)
hosted by
[DANS](https://dans.knaw.nl/en/front-page?set_language=en).

Read more ... [Results](Results)

