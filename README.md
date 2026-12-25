# SwissProt Files

SwissProt, sorted by sequence length and cut into small text files. A web page can look things up in half a million proteins with no database running anywhere.

## Why do this?

I wanted demos that use the whole of SwissProt, without paying to host a database. Usually you'd run a query on a server. Here the queries have already been run. All that is left to choose is the range, such as 'lengths 300 to 320', and for that you only need the few files that cover it.

It works for any table you can sort. SwissProt is the one I needed.

## Current Status

It works. There are two queries so far:

* **lengths** - How many proteins there are of each length. Small enough to fetch it all and draw the curve.
* **by_length** - Every protein, shortest first: length, accession and entry name.

More sort orders may follow, by gene for example. Each one is another copy of the data, so I'm adding them only as I need them.

## What's here

```
SwissProtData/
└─ swissprot-91186a/        # one bake. The name is a hash of what is in it
   ├─ lengths/
   │  ├─ index.json         # columns, row count, and the first length in each file
   │  ├─ 0.json             # rows, up to 1,000 to a file
   │  └─ ...
   └─ by_length/
      ├─ index.json
      ├─ 0.json
      └─ ...
```

A row in `by_length` looks like this:

```
[34350,"Q8WZ42","TITIN_HUMAN"]
```

## Using it

1. Fetch `index.json`. `firsts` has the first length in each file.
2. Work out which files cover the range you want.
3. Fetch just those.

```js
const at = 'https://raw.githubusercontent.com/JamesCrook/SwissProtFiles/HEAD/SwissProtData/swissprot-91186a/by_length/';
const index = await (await fetch(at + 'index.json')).json();
const rows = await (await fetch(at + '0.json')).json();    // the 1,000 shortest
```

One length can run on over several files, so start from the file before the first match.

The files in a bake never change. New data gets a new folder with a new name. If you want to build on this, take a copy, as I may remove old bakes.

## Credit

The data is from [UniProtKB/Swiss-Prot](https://www.uniprot.org/), by the UniProt Consortium, release 2025_04 (573,661 proteins, downloaded 27-Oct-2025), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I've selected columns, sorted them and split them into files. If you use the data, please credit UniProt.

Not an official UniProt project. For the full entry on any protein, go to UniProt with its accession.

Made with AI assistance.

