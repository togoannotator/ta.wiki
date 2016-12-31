```
This website is free and open to all users and there is no login requirement.

TogoAnnotator: a system of recommending gene product names to make annotation more efficient
Yasunori Yamamoto (yy@dbcls.rois.ac.jp)*1, Takatomo Fujisawa (tf@nig.ac.jp)*2, Yasukazu Nakamura (yn@nig.ac.jp)*2
*1 Database Center for Life Science, Joint Support-Center for Data Science Research, Research Organization of Information and Systems
*2 Center for Information Biology, National Institute of Genetics, Research Organization of Information and Systems, Yata, Mishima 411-8540, Japan
The authors wish it to be known that the first two authors should be regarded as joint first authors.
Website name: TogoAnnotator
Website address: http://togoannotator.dbcls.jp/
Keywords: Genome annotation, Text Processing, Semantic Web

TogoAnnotator aims at assisting human annotators to refine gene product names submitted from third parties and
store them to databases such as DNA Data Bank of Japan (DDBJ).
TogoAnnotator accepts a single or multiple gene product names and outputs recommended names for each with some annotations
which would be helpful for human annotators.
TogoAnnotator uses a given dictionary to look up recommended product names. This dictionary has a list of pairs of a
product name to be refined and its recommended (i.e., refined) name, and it is developed by us with some working annotators
to fit their purposes. We call the former “before name” and the latter “after name”, respectively. TogoAnnotator 
first looks up an after name to see whether the input product name is already a recommended name or not.
If this look-up fails, then, it looks for a before name to exactly match an inputted product name. If there’s one, it returns its 
corresponding recommended name. If no names are found, TogoAnnotator uses an approximate match method which
uses character based cosine distance of bi-grams. In addition, TogoAnnotator has dictionaries of enzymes, 
gene symbols, locus names, and protein family names. They are extracted from public databases such as UniProt, and 
those matched to input names are attributed to the output names so that annotators can easily determine the 
preference of the TogoAnnotator’s output.

The server has been running about one month and more than 100 inputs have been used to test our service. 
TogoAnnotator has been used by annotators at DDBJ for testing, the number of them is around five.
```