Welcome to the UiPath-Professional-Specialized-AI wiki!

`Types of Data Extractors`
1. Regex Extractor (Structured)
2. Form Extractor (Mostly Structured)
3. Form AI (Mostly Structured)
4. ML Extractor (Semi-structured)

***

`Model-based versus Rule-based extraction`

**Model-based extraction (template-less approach) | Rule-based extraction (template-based approach)**

> Relies on ML models. | Relies on rules or templates.

> Processes less structured documents with varying layouts, such as invoices or receipts. | Processes documents in a fixed format for structured data like forms or licenses.

> Understands a wide range of document types/layouts. | Has high accuracy for already known documents.

> Requires pre-trained ML models with further retraining capabilities. | Requires extra costs for the addition of templates or rules and ongoing maintenance.

> Is flexible to handle new document types. | Is unable to work on unknown documents.
***

`How can you use the UiPath Document Understanding out-of-the-box models?`
* Out-of-the-box UiPath models can be used as such, deployed immediately. They can also be trained to become custom ML extractors.

***

`What is the minimum number of sample documents required for retraining a UiPath out-of-the-box ML model?`
* 30

***

`Steps involved in gathering requirements `
1. Understanding the goals of the automation project.
2. Getting sample documents.
3. Identifying the fields which need to be extracted.(
The data types of the fields for labeling)
4. Deciding the approach.

**** 
**Which of the following aspects matter in the requirement gathering?**

* The types of documents to process

* The different layouts of the document type

* The data types of the fields


**** 
`What is the best outcome of the requirement gathering?`

* A taxonomy of the document, with the fields to be extracted.


**** 
### Recap: UiPath AI Center
![image](https://html.cdn.contentraven.com/crcloud/crscorm/uploads/uipath_lms_11218/encryptedfile/581650/v2.0/scormcontent/assets/st4XzlidcqOM61f6_8ZAUtnimYKzDKMc8.jpg)

**** 
`Creating ML models in AI Center`
1. Upload your ML model
2. Use an out-of-the-box package from UiPath
3. Import an ML package

**** 
`Project entities`  

The Projects view contains three types of entities: 
* Document types.

* Extractors
> When creating a Document type, one may choose between two different extraction methods: Forms AI and Semi-structured AI.

* Classifiers
> Naturally, any given classifier must be trained on at least two document types.


**** 
### Document Manager

* Import and manage documents for labeling.    

* Define and configure fields to be extracted.  

* Pre-label documents using an existing model.  

* Export documents in the right format for training.  

***

`Setting up Document Manager`  

 You need to configure the following four settings:
* The OCR engine to use for digitizing documents

* The fields that need to be annotated and extracted
> There are three main types of fields that you can configure, which are:
> column
> regular
> classification

* The predefined field schema to use (optional)
* The model to use for pre-labeling (optional)
Pre-labeling requires the ML model to be publicly available via a URL. 
> Setting up pre-labeling
> * To use the pre-labeling feature, you must name your fields the same as in the schema that the pre-labeling model uses.
> * To do so, you just need to import a predefined schema into Document Manager. 
> * To set up pre-labeling, in Document Manager, navigate to settings and click the Pre-labeling tab.

`Important note:` As per the latest product advances, the pre-labeling feature doesn't consume AI units unless it involves a hybrid environment where the model used resides in a different environment than the Document Manager instance (for example, cloud vs on-premises).

> Pre-labeling doesn't consume AI units, unless it involves a hybrid environment.

> Pre-labeling is an optional step, while labeling is mandatory
**** 
`Which three of the following are the main types of fields to be configured while using Document Manager?`
* Column fields
* Classification fields
* Regular fields


**** **** 
**** **** 
**** **** 
*** **** 
**** **** 
**** **** 













