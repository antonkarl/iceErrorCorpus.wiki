The Icelandic Error Corpus contains a number of texts that have been annotated for errors, such as spelling and grammar errors. 

# Organization of the corpus

Each text is stored as an xml-file and the texts are split into directories by genre. There is one directory for student essays and another one for online news. 

Amount of material:
* X student essays with X revision spans and X error codes.
* Y stories from online news with Y revision spans and Y error codes.

A revision span represents one or more words which have been changed.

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
  <w>félagsskapur</w>```    

Here á revision contains an original version of the text as well as a corrected version. 
