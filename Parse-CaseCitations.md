## Case Citations parser (parseCaseCitations.js)

This case finds additional citations for a known case.

    Search through all cases and all citations
    Find all double citations in the full text of each case eg R v Smith [2012] NZHC 1234, [2012] 2 NZLR 123.
    Check to see if first part of match [2012] NZHC 1234 already exists in database
    If so, add second part of match to case_citation database with the same case id / file key as first one
