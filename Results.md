## Results

### Text-Fabric data module
The primary result form is a
[module of text-fabric data features](https://github.com/ETCBC/valence/tree/master/tf/4b)
that can be used alongside the
[text-fabric version of the Hebrew Text Database 4b](https://github.com/ETCBC/text-fabric-data-legacy/tree/master/hebrew/etcbc4b).
We show in a [tutorial notebook](https://github.com/ETCBC/valence/blob/master/notebooks/senses.ipynb) how you can make use of this data.

### Tutorial notebook
We have written a
[senses notebook](https://github.com/ETCBC/valence/blob/master/notebooks/senses.ipynb)
showing how the new text-fabric data module can be used.
In the notebook we generate graphic sense profiles for the ten most common verbs.

### SHEBANQ bulk annotations
Secondly, we show the results in 
[SHEBANQ](https://shebanq.ancient-data.org/hebrew/note?version=4b&id=Mnx2YWxlbmNl&tp=txt_tb1&nget=v),
the website of the ETCBC that exposes its Hebrew Text Database in such a way
that users can query it, save their queries, add manual annotations and even upload bulks of generated annotations.
This last thing is exactly what we do: the valence results are visible in SHEBANQ in notes view, so that every outcome can be viewed in context.

#### Note on persistency
The link above is a persistent link to the *valence* annotation set on SHEBANQ.

However, the annotations themselves are still subject to change, because the underlying work of encoding, correction and enrichment is
ongoing. 

#### Annotation usage in SHEBANQ
Here is a bit of explanation of how these annotations appear on SHEBANQ.

Users of SHEBANQ can add their own notes to the text. 
Some of them can also bulk upload large sets of nodes.

##### Notes overview page
All notes show up on the [notes page](https://shebanq.ancient-data.org/hebrew/notes).

![valence](Images/valnotes.png)

By checking note sets you *mute* them, so they do not show up among the lines.
If you want to concentrate on the valence notes, mute all other note sets.

##### Viewing notes
In order to view the notes of a note set, click on its name.
You then go to pages with all verses that have a note of this set attached. 

![images](Images/notesview.png)

##### Commenting on notes
If you are logged in, you can add remarks in free text. Just start typing in one of the new note boxes.
Hint: use the keyword `val_note` for your manual notes to valence, then other users can see all relevant information about valence together.

By clicking on the status symbol you can cycle through different display styles and colors for your note.
Do not forget to save when you are done!

See also the SHEBANQ help on notes:
[general](https://shebanq.ancient-data.org/help#notes)
[notes view](https://shebanq.ancient-data.org/help#notes_style)
[working with notes](https://shebanq.ancient-data.org/help#working_with_notes)

In order to see the actual notes, you may have to click the comment icons next to the verse number.
If you click the comment icon that sits above all verses, notes are fetched for all verses on that page.

##### Exporting notes
You can also export the notes as csv, or view them in a chart.

However, if you want to download the complete valence note set as csv, you can also get the source
of those notes, just before they were bulk-imported in SHEBANQ.
There are [here on Github](https://github.com/ETCBC/valence/tree/master/annotations).
