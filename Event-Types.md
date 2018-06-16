This page aims to give an overview about the use Event-Types in the Book-Shelf-Project.
The following *Event-Types* have been implemented in the *Book-Scenario*.

* NFCUnknownTagScan: _An tag has been scanned that is not registered with the GoodsTag platform yet._ => Used in fragment `Registration`.
* NFCUnmappedTagScan: _An tag has been scanned that is already registered with the GoodsTag platform but was not mapped to a product yet._ => Used in fragment `Prepare Book`.
* NFCUserScan: _An tag has been scanned which has been successfully mapped to an User on GoodsTag._
* NFCBookScan: _An tag has been scanned which has been successfully mapped to a Book on GoodsTag._
