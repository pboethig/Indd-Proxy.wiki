## Some general properties:

- ticketId = the id of the current json payload
- version = the the Version of the processed indd , indb document
- documentFolderPath = the path to the documentfolder. In most cases it is some like "Z:\\alongpath" where you have stored all your files (uuids)
- extension = the Extension of the document (indd, indb, idml, jpg)
- uuid = the filename of the document. In this case we are using real Guuid 

## Sampleticket 
- Ticket with one command to export an InDesignDocument as JSON
- Read the following wiki to get more info on the JSON Export command response: https://github.com/pboethig/Indd-Proxy/wiki/Understanding-JSON-Export
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "Document.ExportJSON",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "7.0",
      "exportFolderPath": "$root\\Tests\\Functional\\Fixures\\templates"
    }
  ]
}

```
## Responseobject 
- Each Ticket will be notified via webhook, if a property "urls" is defined in the ticket.Response object.
- You can request each public property of the ticketobject by simply add the path to the property in Response.AdditionalData
For instance, if you want to get the property "exportFilePath" from Document.ExportPdf commannd in the webhookresponse, you can add following json object in the Response object in the jsonticket. This will send you the property as key valuepair per http request to the defined URLs under Ticket.Response.urls

```json
   "additionalData": [
      {
        "classname": "Document.ExportPDF",
        "property": "exportFilePath"
      }
    ]
``` 


# Available Commands
# Document
## Document.Open
- opens an Indesign Document for working. If the document is open, the opened instance will be used.
- starts IndesignServer if no instance is available
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "Document.Open",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "1.0"
    }
  ]
}
```
## Document.SaveAndClose
- Saves and Closes the requested document
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "Document.SaveAndClose",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "1.0"
    }
  ]
}
```
## Document.ExportPDF
- Exports document as PDF
- in Response.AdditionalData you find paths and Infos to the exported files
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ],
    "additionalData": [
      {
        "classname": "Document.ExportPDF",
        "property": "exportFilePath"
      }
    ]
  },
  "commands": [
    {
      "classname": "Document.ExportPDF",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "1.0",
      "exportFolderPath": "$root\\Tests\\Functional\\Fixures\\exports"
    }
  ]
}
```
## Document.ExportHTMLFX
- Exports document as HTML with css, JavaScript. This is productionready. For instance to publish on contentportals.
- Not to use for email Newsletters, because of JavaScript.   
- in Response.AdditionalData you find paths and Infos to the exported files
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ],
    "additionalData": [
      {
        "classname": "Document.ExportHTMLFX",
        "property": "exportFilePath"
      },
      {
        "classname": "Document.ExportHTMLFX",
        "property": "exportWebResourcesPath"
      }
    ]
  },
  "commands": [
    {
      "classname": "Document.ExportHTMLFX",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "6.0",
      "exportFolderPath": "$root\\Tests\\Functional\\Fixures\\exports"
    }
  ]
}
```
## Document.ExportJSON
- Exports document JSON. This is for generating web frontends / Editor clients for a document. 
- in Response.AdditionalData you find paths and Infos to the exported files
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ],
    "additionalData": [
      {
        "classname": "Document.ExportJSON",
        "property": "json"
      }
    ]
  },
  "commands": [
    {
      "classname": "Document.ExportJSON",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "7.0",
      "exportFolderPath": "$root\\Tests\\Functional\\Fixures\\templates"
    }
  ]
}
```
## Document.CreateCopy
- Creates a copy of a given document. No InddServer is needed.
- Accepts a notify URL. (not implemented yet) to inform the Client
- Accepts a Client side notify data object with placeholders, which will be replaced
- in Response.AdditionalData you find paths and Infos to the exported files
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ],
    "additionalData": [
      {
        "classname": "Document.CreateCopy",
        "property": "targetUuid"
      },
      {
        "classname": "Document.CreateCopy",
        "property": "targetFolderPath"
      }
    ]
  },
  "commands": [
    {
      "classname": "Document.CreateCopy",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "1.0",
      "serverless": "true",
      "targetFolderPath": "$root\\Tests\\Functional\\Fixures\\Templates"
    }
  ]
}
```
# Graphics
## Graphics.RelinkAll
- Sets a new basepath on all Images of a document. (Impottand on migrations)
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "Graphics.RelinkAll",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "1.0",
      "basePath": "$root\\Tests\\Functional\\Fixures\\templates\\c2335ce8-7000-4287-8972-f355ed23bd7f"
    }
  ]
}
```
## Graphics.SetLink
- Sets new links on a list of graphic objects
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "Graphics.SetLinks",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "1.0",
      "objectToImageLinkMap": [
        {
          "objectId": "3222",
          "imageId": "5e513f64-2dee-4e21-9871-53af41d6bf7b",
          "type": "jpg",
          "basePath": "$root\\Tests\\Functional\\Fixures\\assets"
        },
        {
          "objectId": "3223",
          "imageId": "8778687-78676876-54354-786786ghfhgf",
          "type": "jpg",
          "basePath": "$root\\Tests\\Functional\\Fixures\\assets"
        }
      ]
    }
  ]
}
```
# TextFrames
## TextFrames.SetContents
- Sets new text Content to a textframe
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "TextFrames.SetContents",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indd",
      "version": "1.0",
      "frameIdToContentsMap": [
        {
          "frameId": "7256",
          "contents": "Here is a text"
        },
        {
          "frameId": "7233",
          "contents": "and here is another"
        }
      ]
    }
  ]
}
```
# Books
## Book.Open
- Opens a book
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "Book.Open",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indb",
      "version": "1.0"
    }
  ]
}
```
## Book.ExportPDF
- Exports a book as PDF
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ],
    "additionalData": [
      {
        "classname": "Book.ExportPDF",
        "property": "exportFilePath"
      }
    ]
  },
  "commands": [
    {
      "classname": "Book.ExportPDF",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indb",
      "version": "5.0 - Kopie",
      "exportFolderPath": "$root\\Tests\\Functional\\Fixures\\exports"
    }
  ]
}
```
## Book.Contents.Add
- adds a list with documents to a book
```json
 {
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ]
  },
  "commands": [
    {
      "classname": "BookContents.Add",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indb",
      "version": "5.0 - Kopie",
      "documentUuids": [
        {
          "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
          "extension": "indd",
          "version": "2.0"
        },
        {
          "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
          "extension": "indd",
          "version": "3.0"
        }
      ]
    }
  ]
}
```
## Book.ExportJSON
- Exports book and ist BookContents / Documents as JSON
```json
{
  "id": "213123-12312-3123-asdd-asdasdasdasd",
  "documentFolderPath": "$root\\Tests\\Functional\\Fixures\\templates",
  "response": {
    "ticketId": "213123-12312-3123-asdd-asdasdasdasd",
    "status": "open",
    "errors": [],
    "urls": [ "http://www.test-cors.org/", "http://www.test-cors.org/" ],
    "additionalData": [
      {
        "classname": "Book.ExportJSON",
        "property": "json"
      }
    ]
  },
  "commands": [
    {
      "classname": "Book.ExportJSON",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indb",
      "version": "8.0",
      "exportFolderPath": "$root\\Tests\\Functional\\Fixures\\templates"
    }
  ]
}
```
