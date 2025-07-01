Manually adding references and sources from Access Database


### Necessary command line utilities:
* xml2json - https://github.com/hay/xml2json/blob/master/xml2json.py
* jq - https://stedolan.github.io/jq/


Note: this procedure uses pipes. Only the functional command is given, as applicable. It is assumed the user knows how to pipe a file into a command and output a new file. Commands which require a file as an argument show a placeholder.

## From Access to XML
1. Make a copy of the Access database
1. Match Access table with current contents of live database. Note maximum ID
1. Use [append query](https://support.microsoft.com/en-us/office/add-records-to-a-table-by-using-an-append-query-98a5bd66-2190-4243-9638-8ef649cf3596) to copy data from "New Data" table to CER table, selecting all relevant fields - exclude ID
1. Use query to delete old records
1. Export data from Access as XML. Ensure that entries have the correct IDs.

## From XML to JSON
1. Convert to unix line ending style

	`nano <dbfile.xml> -> ^O -> M-D -> Enter -> ^X`

1. Check for bad characters

	`xml2json.py -t xml2json <dbfile1>.xml --strip_text | less`

* If there are problems, xml2json will output: `cElementTree.ParseError: not well-formed (invalid token): line {n}, column {x}`

`vim <dbfile>.xml -> :<n> -> x(delete) -> ZZ`

(to find control characters `Ctrl-V Ctrl-{}`)

3. Delete unused fields (this can alternately be done in the Access export or key manipulation section)

	`sed -e '/^\s*<LOCATION>/d' -e '/^\s*<artid>/d' > <dbfile1>.xml`

1. Convert to JSON

	`xml2json.py -t xml2json <dbfile1>.xml --strip_text | jq '.dataroot.CER' > <dbfile>.json`

1. Make keys lower case

	`sed -e 's/\("[^"]*\)/\L\1/'`

## Data regularization		
### Clean up JSON file
1. Sort by id

	`jq 'sort_by(.id | tonumber)' > sorted.json`

1. Take only new refs (can also be done during Access export)

	`jq 'map(select(.id | tonumber > <current highest ID>))'`
		
### Key manipulations
1. Check for wayward keys

	`jq '[.[] | keys] | flatten | unique'`

1. Inspect said keys

	`jq 'map(select(any(. | keys | .[]; contains("<keyname>"))))'`

1. Determine max usage of key (optional)

	`jq 'map(select(any(. | keys | .[]; contains("<keyname>")))) | max_by(.id | tonumber)'`

1. Delete said keys

	`jq 'map(del(.<keyname>))`

1. Transfer date field to dt field

	`jq 'map({id, title, author, reference, page, dt: .date, abstract, source})'`
		
### Determine year
1. Determine date formats

	`jq '.[] | .dt' > dateFormats.txt`

|Regex | Examples |
|--- | --- |	
|'\d{4}' | 2014, Fall 2014, 2005 rev. ed. |
|'/\d{2,2}"$' | 12/28/15, 3-4/15 |
	
2. Transform date formats to years (leaves extra formats as strings)

	`sed -E 's/.*([[:digit:]]{4}).*/\1/' | sed -E 's/.*([[:digit:]]{2,2})"$/20\1/' > <years>.txt`

1. Check correctness

	`wc -l <dateFormats> -> wc -l <years>.txt`

1. Interleave years into reference objects and dmveletes string years as well as correcting centuries.

	`jq --slurpfile years <years>.txt '. as $refs | [range(<number of references>) | $refs[.] + {year: $years[.]} | if .year | type!="number" then del(.year) elif .year><current year> then .year=.year-100 else . end]'`

1. Find non-number year fields

	`jq 'map(select(.year | strings))'`

1. Manually delete non-number year fields

## Finally
1. Determine database statistics values to update 

Max ID

	`jq  'max_by(.id | tonumber) | .id | tonumber'`

Number of records

	`jq '. | length'`

Update database.json with correct parameters

2. Backup index

`tar cvfz FILENAME.tar.gz DIRECTORY/`
	
1. Post data

`(sudo) <solr>/bin/post -c [rad|source] <newdata>.json`


