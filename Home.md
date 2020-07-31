The Icelandic Error Corpus contains a number of texts that have been annotated for errors, such as spelling and grammar errors. 

# Organization of the corpus

Each text is stored as an xml-file and the texts are split into directories by genre. There is one directory for student essays, one for online news, which is divided further according to years, and another one for Wikipedia articles. 

Amount of material:
* 176 student essays with 5024 revision spans and 6046 error codes.
* 2621 stories from online news with 12685 revision spans and 15329 error codes.
* 672 Wikipedia articles with 11327 revision spans and 15072 error codes.

A revision span represents one or more words which have been changed. One error code can be related to one or more revisions spans in some cases and a single revision span can also be tagged with more than one error code in some cases.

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

Here á revision contains an original version of the text as well as a corrected version. 
