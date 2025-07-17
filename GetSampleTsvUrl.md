*** GetSampleTsvUrl
Returns the URL address of the TSV file for the provided sample and a given pipeline and system version

*** Request URL:
https://analysis.geneyx.com/api/GetSampleTsvUrl

*** China Domain:
https://fa.shanyint.com/api/GetSampleTsvUrl

*** Action:
POST

*** Payload:
JSON Structure

*** Requirements 

|Category | Parameter          | 		Description     	|Required
|Auth     | ApiUserId          | 		The API user Id     |Yes
|         | ApiUserKey         | 		The API user key    |Yes
|Sample         | SampleSn| 		Sample ID, name given to the VCF file    |Yes
|Sample         | PipelineType| 		type of pipeline the sample was processed (e.g. SNV)    |Yes
|Sample         | VersionSetName| 		The version of the system the sample was processed with (e.g. v6.0)    |Yes

*** Example
#+BEGIN_Example
{
  "ApiUserId": "enter api user id",
  "ApiUserKey": "enter api user key",
  "SampleSn": "string",
  "VersionSetName": "string",
  "PipelineType": "string"
}
#+END_Example
*** Response
#+BEGIN_Example
{
    "Code": "success",
    "Data": "https://analysis-qa-files.geneyx.com:443/cache-vcfdataview/538efde3-f70a-4dea-b29b-b7ee2e90f98e/annotation-tsv/c8aaa29c-3cff-46de-adf2-cdfd3c62cf16.vs-198db845-89c4-4d0b-98b9-29eb6734a627/Snv/BLN-179-01.dragen_4_0_5.wes.grch37.20241215-093558.sample-data.cache.tsv.gz?skoid=06dc7936-cb4f-46b3-8589-8858e17a1b4d&sktid=c447f1e8-b1e5-490a-8331-4b559b9b3715&skt=2025-07-16T08%3A39%3A36Z&ske=2025-07-16T08%3A49%3A36Z&sks=b&skv=2025-05-05&sv=2025-05-05&se=2025-07-16T08%3A49%3A36Z&sr=b&sp=r&sig=nYVjawmdzy2KNRJzZiaJUBotoULhUAAc56Bzbm5gCGE%3D",
    "Info": null,
    "MoreInfo": null,
    "NeedEval": false
}
#+END_Example