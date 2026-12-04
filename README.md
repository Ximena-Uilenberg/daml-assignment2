# daml-assignment2

## Permission:
I was allowed to scrape Wikisource because robots.txt allows:

User-agent: * <br/>
Allow: /w/api.php?action=mobileview& <br/>
Allow: /w/load.php? <br/>
Allow: /api/rest_v1/?doc <br/>
Allow: /w/rest.php/site/v1/sitemap <br/>

Additionally, the [terms of use](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use) allow for the sharing and reusing their articles and other media under free and open licenses. Under the following requirements:

Responsibility — You take responsibility for your edits (since we only host your content). <br/>
Civility — You support a civil environment and do not harass other users. <br/>
Lawful Behavior — You do not violate copyright, post illegal content, or violate other applicable laws that follow human rights principles. <br/>
No Harm — You do not harm our technology infrastructure and you follow the policies for that infrastructure. <br/>
Terms of Use and Policies — You adhere to the below Terms of Use, to the [Universal Code of Conduct](https://foundation.wikimedia.org/wiki/Policy:Universal_Code_of_Conduct), and to the applicable community policies when you visit our websites or Projects or participate in our communities. <br/>

## Scraping:
I mostly scraped the wikisources page on [War Poetry](https://en.wikisource.org/wiki/Portal:War_poetry) and followed the poetry collections of some authors. 

The remaining problems with the texts are related to html code and the format of a poem is lost to the scraping since style wasn't something that cleaning the text would have solved with the current cleaning code comands.

## The annotation task:
The annotation tasks were to determine if the poems are in favor of war: "for", against war: "against", or a reflection of war-time: "reflection". This is interesting for these texts because they are poems about different wars in different periods of time which gives a variety of perspectives on sentiments around the topic. 

## The pilot:
The pilot showed that we had some confusions about the labels "reflection" and "for" which led me to clarify what was expected for each of them in a more detailed manner. I also had not written anything for unclear cases so I added more explanations on what to do when a poem fits in more than one label or when a label covers more than one description. 

## The main round:
The main round showed that the unclear cases where more helpful and that defining what fit into the label "reflection" was also necessary.

For example: In the main.csv file, p8 is a poem by Florence Earle Coates titled ["So War Has Begun"](https://en.wikisource.org/wiki/Poems_(Coates_1916)/Volume_I/%22So_War_Has_Begun%22). With the new guidlines I was able to determine this is a reflection of what war brings but it does not evoke enough sentiment in the "for" or "against" categories since it does not talk about the bravery or honor of battler and war, nor does it talk against the battles to come or the death that war brings.

## Disclaimer
I did not use AI tools for any of the parts of this assignment.

Andreea Niagu helped me in this assignment by annotating the pilot under guidelines_v1. 
