*** AnnotateSample
Initiates the annotation process for provided sample (VCF file) 

*** URL:
https://analysis.geneyx.com/api/AnnotateSample

*** China Domain:
https://fa.shanyint.com/api/AnnotateSample

*** Action:
POST

*** Payload:
JSON Structure

*** Requirements 

|Category | Parameter          | 		Description     	|Required
|Auth     | ApiUserId          | 		The API user Id     |Yes
|         | ApiUserKey         | 		The API user key    |Yes
|Sample		|SampleSn			|		The sample serial ID/VCF name		|Yes

*** Example
#+BEGIN_Example
{
  "ApiUserId": "enter api user id",
  "ApiUserKey": "enter api user key",
  "SampleSn": "string"
}
#+END_Example
*** Response
#+BEGIN_Example
{
  "Code": "success",
  "Data": true,
  "Info": null,
  "MoreInfo": null,
  "NeedEval": false
}
#+END_Example