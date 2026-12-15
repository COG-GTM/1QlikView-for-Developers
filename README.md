


# QlikView for Developers
This is the code repository for [QlikView for Developers](https://www.packtpub.com/big-data-and-business-intelligence/qlikview-developers?utm_source=github&utm_medium=repository&utm_campaign=9781786469847), published by [Packt](https://www.packtpub.com/?utm_source=github). It contains all the supporting project files necessary to work through the book from start to finish.
## About the Book
QlikView is one of the most flexible and powerful Business Intelligence platforms around. If you want to build data into your organization, build it around QlikView. Don't get caught in the gap between data and knowledge – find out how QlikView can help you unlock insights and data potential with ease.

Whether you're new to QlikView or want to get up to speed with the features and functionality of QlikView, this book starts at a basic level and delves more deeply to demonstrate how to make QlikView work for you, and make it meet the needs of your organization. Using a real-world use-case to highlight the extensive impact of effective business analytics, this book might well be your silver bullet for success.

A superb hands-on guide to get you started by exploring the fundamentals of QlikView before learning how to successfully implement it, technically and strategically. You'll learn valuable tips, tricks, and insightful information on loading different types of data into QlikView, and how to model it effectively.
## Instructions and Navigation
All of the code is organized into folders. Each folder starts with a number followed by the application name. For example, Chapter02.



The code will look like the following:
```
[Main Data]:
LOAD
...Field Names...
...Field Names...
...Field Names...
FROM
[..\Data Files\QVDs\Flight Data.QVD]
(qvd);
```

To use this book, you primarily need the QlikView Desktop software. With regards
to computer requirements, you will need a PC with at least Windows XP (or better),
2 GB of hard disk space, and 2 GB of RAM. A 64-bit machine is required if you
want to use QlikView 12 or a higher version, and is the recommended environment
for this book and QlikView development in general. If you prefer to use a 32-bit
machine, you can install QlikView 11 instead.
For best understanding, a general knowledge of BI and its terminology is required.
Basic understanding of databases and SQL is preferred, but not compulsory for this
book.

## Getting started

There is nothing to build: each chapter folder holds finished QlikView apps (`.qvw`) and the data they load.

### Prerequisites
* Windows with QlikView Desktop 12 or later (64-bit), or QlikView 11 (32-bit). The free Personal Edition is enough.
* To reload the apps that read `Data Files/MDBs/Dimension Tables.mdb` (Chapters 4, 6–9, 11–12): their scripts connect with the 32-bit `Microsoft.Jet.OLEDB.4.0` provider, so reload with QlikView 11 32-bit, or tick **Force 32 Bit** in the Edit Script dialog.

### Setup
Clone or download the whole repository and keep its folder layout. The load scripts use relative paths such as `..\Data Files\MDBs\Dimension Tables.mdb`, so the `ChapterNN` folders must stay next to `Data Files` and `QVD`.

### Usage
1. Open a workbook, for example `Chapter03/Solution_Chapter 3_Airline Operations.qvw`, in QlikView Desktop. It opens with its data already loaded.
2. To run the load script against the source files, use **File > Reload** (Ctrl+R). From Chapter 8 on, the airline scripts also expect include files (such as `config.qvs`) and folders from the book's common files bundle (see `README.txt`), and Chapters 13–15 still point at the author's original folder layout, so they only reload after you add those files or edit the paths.
3. To browse an app without QlikView, read the `.extracted.md` sidecar next to it (see below).

## Extracted `.qvw` sidecars (`*.extracted.md`)

The `.qvw` workbooks are proprietary QlikView binaries and are not directly readable or searchable in git. To make each app's structure browsable and indexable, every `.qvw` has a companion Markdown sidecar next to it named `<same-name>.extracted.md` (e.g. `Chapter11/Solution_Chapter 11_Airline Operations.extracted.md`).

Each sidecar mirrors the human-readable data-model and layout XML embedded in the binary, organized into sections:

* **Data Sources (lineage)** — every source the app loads from (QVD, CSV, Excel, MS Access/OLEDB, `INLINE`, `AUTOGENERATE`, `RESIDENT`), including any embedded `LOAD`/`SQL` fragments.
* **Tables** — each table with field/key counts, row counts, and an inferred role (fact / dimension / system).
* **Key fields** and **Fields by table** — the link fields and the full field list per table.
* **Variables** — user/expression variables (KPI formulas) plus reserved/config variables.
* **Chart objects & expressions** — each chart's caption, type, dimensions, and exact expression text.

Note: a QlikView 11 `.qvw` does not store the full reload script as one plaintext block, so the sidecar reconstructs content from the embedded data-model, lineage, variables, and chart expressions rather than reproducing the original script verbatim. The sidecars are generated artifacts — the `.qvw` files remain the source of truth.

## Related Products
* [QlikView for Developers Cookbook](https://www.packtpub.com/big-data-and-business-intelligence/qlikview-developers-cookbook?utm_source=github&utm_medium=repository&utm_campaign=9781782179733)

* [QlikView 11 for Developers](https://www.packtpub.com/big-data-and-business-intelligence/qlikview-11-developers?utm_source=github&utm_medium=repository&utm_campaign=9781849686068)

* [QlikView for Finance](https://www.packtpub.com/application-development/qlikview-finance?utm_source=github&utm_medium=repository&utm_campaign=9781784395742)
### Download a free PDF

 <i>If you have already purchased a print or Kindle version of this book, you can get a DRM-free PDF version at no cost.<br>Simply click on the link to claim your free PDF.</i>
<p align="center"> <a href="https://packt.link/free-ebook/9781786469847">https://packt.link/free-ebook/9781786469847 </a> </p>