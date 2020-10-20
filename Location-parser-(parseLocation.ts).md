## Location parser

Finds the location of a case. 

Uses fuse to fuzzy match from array of possible locations (https://github.com/openlawnz/openlawnz-parsers/blob/17675d57678d5c5dae7fa01976d48b79e9cdf251/src/parseLocation.ts#L12) to correct for typos and other data gremlins.