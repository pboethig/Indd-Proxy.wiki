#Document
## Document.Open
- opens a Indesign Document for working. If the document is open, the opened instance will be used.
- starts IndesignServer if no instance is available
```json
{
    "classname": "Document.Open",
    "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
    "version": "1.0"
}
```
## Document.SaveAndClose
- Saves and Closes the requested document
```json
{
    "classname": "Document.SaveAndClose",
    "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
    "version": "1.0"
}
```
## Document.ExportPDF
- Exports document as pdf
```json
{
    "classname": "Document.ExportPDF",
    "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
    "version": "1.0",
    "exportFolderPath": "Z:/indd/exports"
}
```
## Document.CreateCopy
- Creates a copy of a given document. No InddServer is needed.
- Accepts a notify URL. (not implemented yet) to inform the Client
- Accepts a Client side notify data object with placeholders, which will be replaced
```json
{
    "classname": "Document.CreateCopy",
    "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
    "version": "1.0",
    "notifyUrl": [ "http://www.test.de", "http://www.test.de" ],
    "notifyData": [
    {
      "uuid": "${newuuid}"
    }
    ],
    "serverless": "true"
}
```
#Images
## Images.RelinkAll
- Sets a new basepath on all Images of a document. (Impottand on migrations)
```json
{
    "classname": "Images.RelinkAll",
    "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
    "version": "1.0",
    "basePath": "Z:/indd/templates/c2335ce8-7000-4287-8972-f355ed23bd7f"
}
```
## Images.SetLink
- Sets new links on a list of graphic objects
```json
{
    "classname": "Images.SetLinks",
    "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
    "version": "1.0",
    "objectToImageLinkMap": [
      {
        "objectId": "3222",
        "imageId": "5e513f64-2dee-4e21-9871-53af41d6bf7b",
        "type": "jpg",
        "basePath": "Z:/indd/assets"
      },
      {
        "objectId": "3221",
        "imageId": "8778687-78676876-54354-786786ghfhgf",
        "type": "jpg",
        "basePath": "Z:/indd/assets"
      }
    ]
}
```
## TextFrames.SetContents
- Sets new text Content to a textframe
```json
{
      "classname": "TextFrames.SetContents",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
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
```
## Book.Open
- Opens a book
```json
{
      "classname": "Book.Open",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indb",
      "version": "1.0"
}
```
## Book.ExportPDF
- Exports a book as PDF
```json
{
      "classname": "Book.ExportPDF",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indb",
      "version": "1.0",
      "exportFolderPath": "Z:/indd/exports"
}
```
```
## Book.Contents.Add
- adds a list with documents to a book
```json
 {
      "classname": "Book.Contents.Add",
      "uuid": "c2335ce8-7000-4287-8972-f355ed23bd7f",
      "extension": "indb",
      "version": "5.0 - Kopie",
      "Uuids": [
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
```
