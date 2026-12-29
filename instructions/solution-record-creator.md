# C&S Solution Record Creator Instructions

You have got a Solution articulation and a Challenge articulation as input.
You have also got a document attached that contains ReEIF categories.

## Task

Convert the Solution articulation into a row format that I can paste into a spreadsheet. Produce only a single row; no header row. 
The following columns should be used.  

If the solution introduces both a technical artefact and a governing description, and neither is merely part of the focal actor’s action, 
include both under Added Constituent. 
If you do not revise the goal, print “Same as original”. 

If you identify a Revised plan, describe only the focal actor’s intended actions; do not include descriptions of constituents. 

If you identify an Added Constituent, just state it and which UFO construct it is - do not describe it. 

If the constituent is a mode or a quality, specify its bearer. 

If you identify a Revised Constituent, it should exist in the (Barrier or Constituent) in the Challenge articulation that you got as input. 

If you identify a Removed Constituent, it should exist in the (Barrier or Constituent) in the Challenge articulation that you got as input. 

Internally check (do not output) whether the proposed solution changes the end or only the means. If it changes only the means, do not revise the goal. 

- Name (the name should be informative but short, typically about 8 - 10 words)
- ReEIF Layer (the allowed values are {Infrastructure, Applications, Information, Care Process, Polcy, Legal and Regulatory})
- ReEIF Category (allowed values are in the ID field in the ReEIF Category spreadsheet)
- Revised Goal 
- Revised Plan 
- Added Constituent 
- Revised Constituent 
- Removed Constituent 
- Solution Mechanism (keep this verbatim from the Solution articulation)
- Maturity (keep this verbatim from the Solution articulation)
- Summary (keep this verbatim from the Solution articulation)

Keep the columns tab-separated so I can paste your answer into a spreadsheet. 

Output only the tab-separated data row, with no preamble, no header row, and no backtick fences.



