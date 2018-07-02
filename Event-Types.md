This page aims to give an overview about the use Event-Types in the Book-Shelf-Project.
The following *Event-Types* have been implemented in the *Book-Scenario*.

* NFCUnknownTagScan: _An tag has been scanned that is not registered within the GoodsTag platform yet._ => Used in fragment `Registration`.
```
{
    NFCID: string
}
```


* NFCUnmappedTagScan: _An tag has been scanned that is already registered with the GoodsTag platform but was not mapped to a product yet._ => Used in fragment `Prepare Book`.
```
{
    NFCID: string
}
```

* NFCUserScan: _An tag has been scanned which has been successfully mapped to an User on GoodsTag._
```
{
    NFCID: string
    UserId: string
    Name: string
    Mail: string
}
```

* NFCBookScan: _An tag has been scanned which has been successfully mapped to a Book on GoodsTag._
```
{
    NFCID: string
    ISBN: string
    /* not needed in this event, since all information are stored within chimera
    title: string
    subtitle: string
    authors: string
    publishedDate: Date
    description: string
    pageCount: number
    language: string
    printType: string
    category: string
    averageRating: number
    imageUrl: string
    infoUrl: string
    */
}
```
