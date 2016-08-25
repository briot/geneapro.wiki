The long term goal is to make creating such reports easier (at least when
dealing with exporting such reports). A good inspiration is
[LifeLines](http://lifelines.sourceforge.net/). Although a
text based tool (and which cannot import my Gedcom file :-(), it is known
for its good scriptability. One of its drawback is that the scripting
language was designed 20 years ago, and is very low-level. Thanks to python,
we can have a much more user-friendly language.

Geneaprove will need to include a high-level API (ie hiding the database
model), and then we can have reports exporting *Books*, *Trees*,
*List of people*,...
