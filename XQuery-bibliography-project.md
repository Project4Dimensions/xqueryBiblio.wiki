The xqueryBiblio repository holds code designed for the eXist-db NoSQL application platform.

It hosts an XQuery bibliography app for the Serra da Capivara, Piauí,  Brazil. The interface allows you to create new entries and search by  author surname, year and title.

The biblio-pt.xar package is in Portuguese. An English biblio-en.xar package is underway. There are 36 sample entries.

The article “Behind a ‘NoSQL’ approach (…)” documents the  venture ([a]). The article is follows below.

## Reference

Jaffe, Ludwig, Mila Simões de Abreu, Cris Buco, and Maxim Jaffe. 2014.
“Behind a ‘NoSQL’ approach in the development of a bibliography ‘captabase’ for rupestrian imagery.”
*Altar Ibi* 1: 143–150.
[http://issuu.com/fbaul/docs/alteribi1/143][0].

[a]: http://issuu.com/fbaul/docs/alteribi1/143


The article is reproduced below.

# Behind a ‘NoSQL’ approach in the development of a bibliography ‘captabase’ for rupestrian imagery


Ludwig Jaffe, Mila Simões de Abreu, Cris Buco, Maxim Jaffe

Este artigo revela os principais componentes que estão por trás de uma aplicação web para um  ‘captabase’ bibliográfico, bem como fornecer informações sobre os termos estranhos e outras palavras incomuns

This paper discloses key components that lie behind a web application for a bibliographic ‘captabase’, as well as providing information about strange terms and other unusual words.

Palavras-chave: ‘NoSQL’, bibliografia, ‘capta’, ‘captabase’, rupestre, imagens
Keywords: ‘NoSQL’, bibliography, ‘capta’, ‘captabase’, rupestrian, imagery

The I Congress on “Global Heritage Management” (24–25 February 2014, Auditório do Instituto Federal de Educação, Ciência e Tecnologia do Piauí, São Raimundo Nonato, Piauí, Brazil), provided an opportunity to present a web application entitled “Bibliografia da Serra da Capivara”. This paper discloses an array of  constituent components that lie behind this bibliography ‘captabase’, as well as providing information about strange terms and other unusual words.

## Words and meaning

>‘When I use a word,’ Humpty Dumpty said, in rather a scornful tone, ‘it means just what I choose it to mean—neither more nor less.’
>— Lewis Carroll, *Through the Looking Glass, and What Alice Found There* (1872)
(CARROLL 1917, 99)

## What is NoSQL?

SQL is an acronym for Structured Query Language (GENNICK 2010), a programming language for managing information held in a ‘Relational Database Management System’ (RDBMS) (CODD 1970). In 1998, Carlo Strozzi coined the somewhat provocative term, NoSQL (HAUGEN 2010). Over a decade later, in June 2009, Johan Oskarsson and Eric Evans reused the NoSQL term (EVANS 2009, ROE 2012) to refer to the rapidly multiplying number of distributed, non-relational systems that generally do not conform to the four features of traditional relational database systems: atomicity, consistency, isolation, durability (ACID) (CHAPPLE 2014). Strozzi quips that the new NoSQL movement should have been called ‘NoREL’ (STROZZI 2010).

## About capta

>“Not data but capta.”
>— Christopher Chippindale

The word ‘capta’ was possibly first coined in 1991 when Christopher Chippindale argued the correctness of that word in an editorial of *Antiquity* (CHIPPINDALE 1991, 442).

The word was adopted or re-coined by Peter Checkland and Sue Holwell in the book, *Information, Systems and Information Systems: Making Sense of the Field* (CHECKLAND and HOLWELL 1997). For Checkland and Holwell, data represents all those masses of facts, observations and concepts that exist in the universe. Once data are captured as part of an information system, a conversation or any kind of interaction, they become capta.

In 2000, Chippindale returns to the the defense of the term in an article of *American Antiquity*, Capta and Data: On the True Nature of Archaeological Information (CHIPPINDALE 2000):

>“(…) they are practically never given to us by the archaeological record. They are actually capta, things that we have ventured forth in search of and captured (…)

## Rupestrian advocacy

In 1989, members of the Cooperativa Archeologica «Le Orme dell’Uomo» advocated the term “rupestrian archaeology” to describe an archaeological approach to such material (FOSSATI 1997).

Dictionary definitions show this use of the word, rupestrian, to be appropriate (Rupestrian 2014):

>Of art) done on rock or cave walls.
>late 18th century: from modern Latin rupestris ‘found on rocks’ (from Latin *rupes* ‘rock’)

## Why imagery?

Why the word, imagery? Dialog with indigenous people in North America found that they were uncomfortable with the word “art” as a description for the creations of their ancestors, preferring the word imagery (DEAN 2006, 10–11).

>The use of the word art is something I have a particular beef about, and this comes directly from the folks that I work with. The tribal elders in the region where I live in the Pacific Northwest asked me not to use that term, because they find it offensive. That is the case elsewhere, although dislike of the term is not universal. Personally, I am uncomfortable with the word art for this type of work and use the term imagery instead, partly in deference to my elders but also because my work has taught me that there is something else here.
>— J. Claire Dean

## Tables and trees

Established relational models have rigid table-like structures. So-called ‘document-oriented’ frameworks tend to be tree-like or hierarchical and better suited to semi-structured information. Consequently, methods for querying and retrieving information from such systems differ from those requiring a relational approach.

## XML and JSON

Two widely adopted standard formats or encodings characterize semi-structured information: XML (Extensible Markup Language) (HAROLD and MEANS 2004) and JSON (JavaScript Object Notation) (CROCKFORD 2008).

<personname>
    <firstname>Aziz</firstname>
    <surname>Ab’Saber</surname>
</personname>

*A fragment of XML*

{
  "personname": {
    "firstname": "Aziz",
    "surname": "Ab’Saber"
  }
}

*A fragment of JSON*

## Before XML and JSON

Long before XML, at IBM (International Business Machines), Charles Goldfarb, Edward Mosher and Raymond Lorie developed GML (Generalized Markup Language), an acronym Goldfarb invented by using their surname initials (ANDERSON 2001). Goldfarb acknowledges the credit due to William Tunnicliffe’s inspiration presentation about the separation of information content of documents from their format (GOLDFARB 1997). A descendant of GML emerged, a complex specification called SGML (Standard Generalized Markup Language). SGML was the starting point for a simpler implementation, HTML (HyperText Markup Language). In the summer of 1991, while working at CERN (formerly, Conseil Européen pour la Recherche Nucléaire), Tim Berners-Lee released the first web server, which disseminated specifications of HTML (BERNERS-LEE 1998).

## Why XML

Developers soon found the much welcomed simplicity of HTML rather limiting, so leading to XML and XHTML (Extensible HyperText Markup Language) (ROBBINS 2010). Like SGML, XML allows for the separation of presentation and content. Besides its suitability for automated processing, XML is relatively readable by humans when neatly indented. This is can be vital when automated or proprietary systems fail to retrieve required information. As always, whatever systems are in use, it is prudent to make backups, saving or exporting the capta as XML formatted text.

## Querying XML

Just as SQL was designed for relational structures, SGML had DSSSL (Document Style Semantics and Specification Language) and XML has several: XPath (XML Path Language) and XPointer (XML Pointer Language) (SIMPSON 2002), XSLT (Extensible Stylesheet Language Transformations) (TIDWELL 2008) and XQuery (WALMSLEY 2007).

## XSLT and XForms

The author presented proof of concept applications deploying XSLT and XForms (XML Forms) at meetings of the British Rock Art Group, one talk entitled “Databases Without Databases for the World of Rock Art” (JAFFE 2007), the other, “Captabases without Captabases for Rupestrian Imagery” (JAFFE 2010). XForms is another member of the XML family that has methods to parse XML documents, update chosen elements and insert new ones (DUBINKO 2003).

## XQuery

The XQuery language is designed so that queries are concise and easily understood; the language includes methods for updating XML documents and inserting new nodes. Implementations such as eXist-db (EXIST-DB 2014) provide further tools to create new documents and the integrated web server delivers the means to present results of the queries.

## DocBook

There are numerous XML schemes. Rather than reinventing the wheel with  yet another markup arrangement, efforts focused on finding an established well-documented project that best suited the development aims. DocBook was a good match (WALSH 2010) as it has a plethora of open source tools to transform DocBook XML to other formats such as PDF and HTML using the tools like the Velocity DocBook framework (D’ABREO 2007).

## Bibliography of the Serra da Capivara, Piauí, Brazil

Studies on a ‘NoSQL’ approach in the development of a bibliography ‘captabase’ for rupestrian imagery has been quietly advancing for several years, but last year an opportunity arose to create a working implementation. The project tested two of the most promising possibilities: BaseX (BASEX 2014) and eXist-db . Despite its features and compact distribution size, BaseX seemed unstable, so eXist-db became the development platform.

Initial content consisted of a bibliography written in a LibreOffice ODT file compiled by two researchers, Cristiane Andrade Buco and Mila Simões de Abreu. Entries were formatted in a slightly modified Chicago Manual of Style (CMOS) author-date style (UNIVERSITY OF CHICAGO PRESS STAFF 2010). There was much duplicated information,  so Maxim Simões de Abreu Jaffe cut this to an essential list of author(s)-date entries and used the regular expressions (STUBBLEBINE 2007) integrated in search and replace function of LibreOffice to semi-automatically transform entries to DocBook XML. This he saved as plain text and transformed it using an XSLT (Extensible Stylesheet Language Transformations) style sheet to 799 separate files, ready for upload to the eXist-db web application entitled “Bibliografia da Serra da Capivara”.

## References

ANDERSON, Tim. 2001.
The XML Revolution. An interview with Charles Goldfarb.
*The XML Handbook.* 4 April 2014.
[http://www.xmlhandbook.com/press/anderson.htm][1].

[1]: http://www.xmlhandbook.com/press/anderson.htm

BASEX. 2014.
*BaseX | The XML Database.* 11 May.
[http://basex.org/][2].

[2]: http://basex.org/

BERNERS-LEE, Tim. 1998.
The World Wide Web: A very short personal history. *People of the W3C*. 7 May.
[http://www.w3.org/People/Berners-Lee/ShortHistory.html][3].

[3]: http://www.w3.org/People/Berners-Lee/ShortHistory.html


CARROLL, Lewis. 1917.
*Through the Looking Glass, and What Alice Found There.*
232p, 99. Chicago: Rand McNally.
[https://ia600309.us.archive.org/17/items/throughlookinggl00carr7/throughlookinggl00carr7.pdf][4].

[4]: https://ia600309.us.archive.org/17/items/throughlookinggl00carr7/throughlookinggl00carr7.pdf

CHAPPLE, Mike. 2014.
*The ACID Model. About Databases.* 12 May.
[http://databases.about.com/od/specificproducts/a/acid.htm][5].

[5]: http://databases.about.com/od/specificproducts/a/acid.htm

CHECKLAND, Peter, and Sue HOLWELL. 1997.
*Information, Systems and Information Systems: Making Sense of the Field.*
278p. Chichester: John Wiley.

CHIPPINDALE, Christopher. 1991.
Editorial. *Antiquity*, 65 (248): 439–446.

CHIPPINDALE, Christopher. 2000.
Capta and Data: On the True Nature of Archaeological Information.
*American Antiquity*,  65 (4):605–612.

CODD, E. F. 1970.
A Relational Model of Data for Large Shared Data Banks.
*Communications of the ACM*, 13 (6):377–387.
[http://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf][6].

[6]: http://www.seas.upenn.edu/~zives/03f/cis550/codd.pdf

CROCKFORD, Douglas. 2008.
*JSON. JavaScript: The Good Parts.* 172p, 136–145.
Sebastopol: O’Reilly Media.

D’ABREO, Lara. 2007.
DocBook: Write Once, Read Anywhere Documentation.
*Java Zone*. 7 September.
[http://www.devx.com/Java/Article/35301][7].

[7]: http://www.devx.com/Java/Article/35301

DEAN, J. Claire. 2006.
Preserving a Worldwide Heritage: A Discussion about Rock Art Conservation.
*Conservation Perspectives, The GCI Newsletter*, 21 (3):10–15.
[http://www.getty.edu/conservation/publications_resources/newsletters/pdf/v21n3.pdf][8].

[8]: http://www.getty.edu/conservation/publications_resources/newsletters/pdf/v21n3.pdf

DUBINKO, Micah. 2003.
*XForms Essentials.* 240p.
Sebastopol: O’Reilly Media.

EVANS, Eric. 2009.
NOSQL 2009.
*Eric Evans’ Weblog*. 12 May.
[http://blog.sym-link.com/2009/05/12/nosql_2009.html][9].

[9]: http://blog.sym-link.com/2009/05/12/nosql_2009.html

EXIST-DB. 2014.
eXist-db Open Source Native XML Database. 11 May.
[http://exist-db.org/exist/apps/homepage/index.html][10].

[10]: http://exist-db.org/exist/apps/homepage/index.html

FOSSATI, Angelo. 1997.
Rupestrian Archaeology.
*Tracce – Online rock art bulletin*, 6. 8 January.
[http://www.rupestre.net/tracce/?p=1161][11].

[11]: http://www.rupestre.net/tracce/?p=1161

GENNICK, Jonathan. 2010.
*SQL Pocket Guide.*
3rd ed. 206p. Sebastopol: O’Reilly Media.

GOLDFARB, Charles F. 1996.
The Roots of SGML - A Personal Recollection.
*Charles F. Goldfarb’s SGML Source Home Page*. 4 April, 2014.
[http://www.sgmlsource.com/history/roots.htm][12].

[12]: http://www.sgmlsource.com/history/roots.htm

HAROLD, Elliotte Rusty, and W. Scott MEANS. 2004.
*XML in a Nutshell.*
714p. Sebastopol: O’Reilly Media.

HAUGEN, Knut. 2010.
A Brief History of NoSQL.
*All About the Code*. 16 March.
[http://blog.knuthaugen.no/2010/03/a-brief-history-of-nosql.html][13].

[13]: http://blog.knuthaugen.no/2010/03/a-brief-history-of-nosql.html

JAFFE, Ludwig. 2007.
*Databases Without Databases for the World of Rock Art.*
Conference of the British Rock Art Group, entitled, World of Rock Art, May 5–6.
University of Cambridge McDonald Institute for Archaeological Research, Cambridge, UK.

JAFFE, Ludwig. 2010.
*Captabases without Captabases for Rupestrian Imagery.*
Meeting of the British Rock Art Group, May 8.
University of Cambridge McDonald Institute for Archaeological Research, Cambridge, UK.

Rupestrian. 2014.
*Oxford Dictionaries.*
Oxford: Oxford University Press. 11 May.
[http://www.oxforddictionaries.com/us/definition/english/rupestrian][14].

[14]: http://www.oxforddictionaries.com/us/definition/english/rupestrian

ROBBINS, Jennifer Niederst. 2010.
*HTML & XHTML Pocket Reference.* 192p.
Sebastopol: O’Reilly Media.

ROE, Charles. 2012.
NoSQL or NoREL? A Short Account of Taxonomic Development.
*Learn Data Management at DATAVERSITY*. 15 February.
[http://www.dataversity.net/nosql-or-norel-a-short-account-of-taxonomic-development/][15].

[15]: http://www.dataversity.net/nosql-or-norel-a-short-account-of-taxonomic-development/

SIMPSON, John E. 2002.
*XPath and XPointer: Locating Content in XML Documents.* 210p.
Sebastopol: O’Reilly Media.

STROZZI, Carlo. 2010.
NoSQL. A Relational Database Management System.
*NoSQL Relational Database Management System*. 4 April, 2014.
[http://www.strozzi.it/cgi-bin/CSA/tw7/I/en_US/NoSQL/][16].

[16]: http://www.strozzi.it/cgi-bin/CSA/tw7/I/en_US/NoSQL/

STUBBLEBINE, Tony. 2007.
*Regular Expression Pocket Reference*. 128p.
Sebastopol: O’Reilly Media.

TIDWELL, Doug. 2008.
*XSLT, Second Edition.* 990p.
Sebastopol: O’Reilly Media.

UNIVERSITY OF CHICAGO PRESS STAFF. 2010.
*The Chicago Manual of Style, 16th edition.*
Chicago: Chicago University Press.

WALMSLEY, Priscilla. 2007.
*XQuery.* 512p.
Sebastopol: O’Reilly Media.

WALSH, Norman. 2010.
*DocBook 5: The Definitive Guide.* 552p.
Sebastopol: O’Reilly Media.
