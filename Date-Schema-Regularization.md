```
# Test for new formats
jq '.[] | select(.year | not)' practice.json 
jq '[.[] | select(.year | not) | .dt] | unique ' output.json


# Process dt with four digit year at end of string
jq '[.[] as $item | if $item.dt | try test("[0-9]{4}$") catch false then $item.dt | match("([0-9]{4})$").captures[0].string as $yr | $item | .year = $yr else $item end]' cer_inwork.json > output.json 


# Process dt with two digit year following a punctuation at end of string
jq '[.[] as $item | if $item.dt | try test("[/; -][0-9]{2}$") catch false then $item.dt | ["20", match("[/; -]([0-9]{2})$").captures[0].string] | add as $yr | $item | .year = $yr else $item end]' output.json > output2.json 


# Process dt with three digit year following / at end of string
jq '[.[] as $item | if $item.dt | try test("/[0-9]{3}$") catch false then $item.dt | ["1", match("/([0-9]{3})$").captures[0].string] | add as $yr | $item | .year = $yr else $item end]' output2.json > output.json 


# Process dates with two digit year at end followed by space and ?
jq '[.[] as $item | if $item.dt | try test("[/; -][0-9]{2} [?]$") catch false then $item.dt | ["20", match("[/; -]([0-9]{2}) [?]$").captures[0].string] | add as $yr | $item | .year = $yr else $item end]' output.json > output2.json


# Process dates with full year at beginning of string with or without c (only process those without year field already)
jq '[.[] as $item | if $item.dt | try test("^c?[0-9]{4}") catch false then $item.dt | match("^c?([0-9]{4})").captures[0].string as $yr | $item | .year = $yr else $item end]' output2.json > output.json 


# Convert string years into numbers, add 0 years to everything else
jq '[.[] as $item | if $item | has("year") then $item.year | tonumber as $yr | $item | .year = $yr else $item | .year = 0 end]' output.json > output2.json 


# Subtract years in the future to the past
jq '[.[] as $item | if $item.year > 2016 then $item | (.year - 100) as $yr | $item | .year = $yr else $item end]' output2.json > cer_year.json


# Delete dt entries for no dates
jq '[.[] as $item | if $item | .year == 0 then $item | del(.dt) else $item end]' output.json > output2.json




[
  "1-2/73 ?",
  "9/74 ?",
  null,
  "-",
  "--",
  "01/02-07",
  "03/997",
  "04-03",
  "07/998",
  "11-12/ 05",
  "1944 (Reprint 2012)",
  "1953 (older reference)",
  "1974a",
  "1976 (out of print)",
  "1980?",
  "1983 [c1976]",
  "1984(out of print)",
  "1985 [1973]",
  "1985(?)",
  "1985?",
  "1998-99",
  "6-8-90",
  "9-10/ 05",
  "Fall, Winter 93-94",
  "Fall/Winter 2000-01",
  "Spring &apos;98",
  "Undated",
  "c1947 [c1944]",
  "c1963 [1947]"
]
```