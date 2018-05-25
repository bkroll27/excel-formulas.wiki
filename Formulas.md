Welcome to the excel-formulas wiki!

Multi Criteria Lookup
{=INDEX(Sheet1!B:B,MATCH(WAP!A3 & WAP!AA1, Sheet1!A:A & Sheet!J:J,0))}

Notes:

Sheet1!B:B - Sheet and Field were raw data lives that needs to be pulled.
MATCH(WAP!A3 - Current worksheet and cell where first lookup criteria lives
& WAP!AA1 - Current worksheet and cell where 2nd lookup criteria lives
,Sheet1A:A - Sheet and field where first lookup criteria array exists
& Sheet1J:J - Sheet and field where 2nd lookup criteria array exists 
,0 - Provides an exact match

IMPORTANT: Upon entering formula, hold Ctrl+Shift+Enter to tell excel this is an array function. 

Example:

Sheet1B:B = Counts for USA Walmart sales.
WAP!A3 = USA 
WAP!AA1 = 2 (Walmart Site number)
Sheet1A:A = List of Countries
Sheet1J:J = List of Sites


=IF(ISBLANK(INDEX(AH:AH:,MATCH($A$2,$AF:$AF,0))),"",INDEX(AH:AH,MATCH($A2,$AF:$AF,0)))
first part checks if cell is blank, if its blank, it ignores 