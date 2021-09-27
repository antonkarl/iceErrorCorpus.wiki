The Icelandic Error Corpus contains a number of texts that have been annotated for errors, such as spelling and grammar errors. 

# Organization of the corpus

Each text is stored as an xml-file and the texts are split into directories by genre. There is one directory for student essays, one for online news, which is divided further according to years, and another one for Wikipedia articles. 

Amount of material:
* 158 student essays with 4,719 revision spans and 5,947 categorized error instances.
* 2,638 stories from online news with 15,982 revision spans and 19,535 categorized error instances.
* 881 Wikipedia articles with 20,217 revision spans and 26,709 categorized error instances.

A revision span represents one or more words which have been changed. One error code can be related to one or more revisions spans in some cases and a single revision span can also be tagged with more than one error code in some cases.

A test corpus is also included. It contains a part of the Icelandic Error Corpus but is separate to it, 367 texts in total.

Amount of material:
* 18 essays with 645 revision spans and 828 categorized error instances.
* 267 stories from online news 1,334 revision spans and 1,663 categorized error instances.
* 82 Wikipedia articles with 1,385 revision spans and 1,991 categorized error instances.


# File format

The file format is a variation of the TEI xml format with error annotations contained in revision tags:

```<s n="26"><br>  
  <w>Örfá</w><br>  
  <w>dæmi</w><br>  
  <w>sem</w>  
  <w>veita</w>  
  <w>mér</w>  
  <w>hamingju</w>  
  <revision id="20">  
    <original><w>er</w></original>  
    <corrected><w>eru</w></corrected>  
      <errors>  
        <error xtype="agreement" eid="0" />  
      </errors>   
  </revision>   
  <w>tónlist</w>  
  <c>,</c>  
  <w>góður</w>   
  <w>félagsskapur</w>`    

Here a revision contains an original version of the text as well as a corrected version. 
