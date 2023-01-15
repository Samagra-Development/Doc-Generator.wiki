### Building a PDF

Requires the following - 
- [Mapping Config](https://docs.google.com/spreadsheets/d/1Cl5krGK1exAYzXGdfb1mwCAAzjAFL6atGC4PNK64jgQ/edit#gid=1045179773) (example - google sheet)
- [Template](https://docs.google.com/document/d/1eaZ-PUbmzYyftxxNR_Tg83ThDlbLjEjtfZD0TEdx__k) (example - Google Doc). 

This will generate a PDF that looks like [this]()

PDF Builder facilitates the following conversion,  

`Raw Data + Config + Template = PDF`

It has the following components
1. Server to ingest `Raw Data` from an external service
2. A Queue to process the above conversion sequentially (Currently a custom queue; We plan to move it to a Celery based things later)
3. A `base` interface that allows you to build `Plugins`. You can find the interface definition [here](https://github.com/Samagra-Development/PDF-Package/blob/015ad5155a08db917a14a6915844ecbf863487e0/src/pdfbase/internal.py#L17).
4. `Plugins` that concrete implementations of the the `base`. 

We have currently built the following Plugins
1. [Google Docs Plugin](https://github.com/Samagra-Development/PDF-Package/tree/master/src/plugin/google_doc_plugin) => Google Sheet + Google Docs Plugin
2. [ODK Plugin](https://github.com/Samagra-Development/PDF-Package/tree/master/src/plugin/odk_plugin) - Builds on 1 to add additional functionalities related to ODK.

Besides the core things, we also added the following functionalities to the system
- A `file-uploader` to push the files to Google Cloud Storage/S3/Minio and get public sharable links.
- A URL shortener to compress the above links to share and track usage.

### TODO
- Remove Polr and update the URL Shortner.
- New Plugin based on [OpenXML](https://github.com/python-openxml/python-docx).
- Create a new API to to push data to Priority Queue to directly generate PDF based on OpenXML plugin.

