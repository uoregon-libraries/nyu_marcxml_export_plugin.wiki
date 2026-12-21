changes
- leader use i in pos 18
- cf 001 is the oclc num
- cf 003 "OCoLC"
- cf 008 user time, yymmdd

- df 040 sf order: abecd
- df 100 include sf 0 only if valid source: lcnaf or lcsh
- df 245 print creator unless creator is unpublished
- df 33x if subjects includes terms, see backend/map_33x.json for list
- df 5xx if resource not published, only print 506 (access restriction) and 520 (abstract) notes
  - else others and 555 Finding aid available
- df 6xx include sf 0 only if valid source: lcnaf or lcsh
- df 6xx if ind2==7 include sf 2 but only if valid source: aat, lctgm, lcdgt
- df 7xx include sf 0 only if valid source: lcnaf or lcsh
- df 856 if resource published: Connect to the online finding aid msgs
  - else: Notice of Interest msg
