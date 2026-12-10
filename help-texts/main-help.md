# Using the eHealth CS Toolbox Repository

Use the toolbox to find challenges in sharing and using health information, explore proposed solutions, or prepare new records from a research paper.

| What would you like to do? | Where to start |
| --- | --- |
| Find a challenge and its linked solutions | [Search][search] |
| Turn passages from a paper into records | [Extract][extract], then **Articulate** and **Review** |
| Find a paper to analyse | [Recent Papers][papers] |

You can choose the language model used for the AI-assisted steps on the [Home page][home].

## Extract

1. Upload the paper as a PDF under **Source**. Enter the **Number of challenges** you want the tool to look for and select **Extract**.
2. Read each challenge alongside its proposed solution and supporting quotations. Check that the paper describes the challenge and connects the proposed solution to it.
3. Select **Create records** for a tab-separated table you can paste into a spreadsheet, with one row per challenge–solution pair. When you feel confident, paste the records into the [Extracts spreadsheet][extracts]. Note that you also need to add a source ID in column A and a counter in column B.
4. To develop a pair further, take its summaries and quotations to **Articulate**.

**How many challenges should I request?** Start with two. If both describe essentially the same challenge in different words, run the extraction again with one. If they describe distinct challenges, try three. Stop increasing the number when another pass repeats an earlier challenge or the paper offers too little evidence for a separate one; this often occurs when the challenge is too general.

## Articulate

An *articulation* is a structured explanation of one challenge or solution. If you have generated a summary and a supporting quotation from the **Extract** function, you can use it here.

### [Articulate Challenge][art-ch]

Enter the **Challenge description** in your own words, paste the authors’ words into **Challenge quotation**, and select **Articulate without source**. 
If you have uploaded the **Challenge source**, you can also select **Articulate with source**- The result will appear in the **Challenge articulation**, and you may edit it as desired. 

When you are happy with the **Challenge articulation**, you can select **Create record** for a tab-separated table you can paste into a spreadsheet; you can use the default [Challenges spreadsheet][challenges]. Note that you also need to add a source ID in column A and a counter in column B. 

### [Articulate Solution][art-sol]

Enter the **Solution description** and **Solution quotation**, then paste the **Challenge articulation** for the challenge it addresses. Select **Articulate without source**. If you have uploaded the **Solution source**, you can also select **Articulate with source**- The result will appear in the **Solution articulation**, and you may edit it as desired. 

When you are happy with the **Solution articulation**, you can select **Create record** for a tab-separated table you can paste into a spreadsheet; you can use the default [Solutions spreadsheet][solutions]. Note that you also need to add a source ID in column A and a counter in column B. 

On either page, attach the source PDF and select **Validate** to check the articulation against the paper. You can edit the articulation and ask a follow-up question such as “Which passage supports this explanation, and which part have we inferred?”

## Review

1. In [Review Challenge][rev-ch], paste the challenge articulation. In [Review Solution][rev-sol], paste both the solution articulation and the challenge articulation it addresses.
2. Enter the **ReEIF layer** and **ReEIF category**. The layer identifies a broad area of interoperability, and the category narrows it down. For example, the medication-list challenge uses *Applications* as its layer and *Syntactic* as its category. The layers are described in the [Refined eHealth European Interoperability Framework][reeif].
3. Attach the source PDF if you want feedback on the evidence. Select **Give feedback** and revise the articulation. If the authors propose a solution, describe it as a proposal unless they also report its outcome. When you are satisfied, select **Create record** to produce a spreadsheet row for that challenge or solution.

## Search

Enter a word or phrase, or use the filters for layer, category, actor, barrier and constituent. A *constituent* is something involved in the situation, such as a person, a record system or a medication list. Where a challenge has linked solutions, the **Solutions** button shows their number.

**Try it.** Search for `medication list` and find **C003 — Medication list unavailable across care systems**. A home-care nurse needs the latest list, but the hospital and municipal systems do not reliably share updates. Select **Solutions (1)** to see **S003**, which proposes a shared medication-list service that both systems can read and update. The nurse’s goal stays the same, while the way the two systems share the list changes. The solution’s **Source** field marks it as *Fictitious*.

## Recent Papers

Enter a topic, choose among **Europe PMC**, **Crossref** and **arXiv**, and optionally set the publication years. Select **Search**, then **View paper** on a result. Once you have a PDF you want to analyse, you can use it in **Extract**.

## Other menu items

**Explore**, **Analyse**, **Visualise** and **Compare** currently open introductory pages. Use [Search][search] to browse cases and inspect linked solutions.

[challenges]: https://docs.google.com/spreadsheets/d/1kbLoRPkIJV-8q1wnVs1VVbML3YZclFOtKV-wKqJ4dGY/edit?usp=sharing
[home]: https://ehealth-interop-challenges-solutions.lovable.app/
[extract]: https://ehealth-interop-challenges-solutions.lovable.app/extract
[art-ch]: https://ehealth-interop-challenges-solutions.lovable.app/articulate/challenge
[art-sol]: https://ehealth-interop-challenges-solutions.lovable.app/articulate/solution
[rev-ch]: https://ehealth-interop-challenges-solutions.lovable.app/review/challenge
[rev-sol]: https://ehealth-interop-challenges-solutions.lovable.app/review/solution
[search]: https://ehealth-interop-challenges-solutions.lovable.app/search
[papers]: https://ehealth-interop-challenges-solutions.lovable.app/recent-papers
[reeif]: https://health.ec.europa.eu/document/download/84839361-c768-4ad5-b7ca-e46b2123fef2_en#page=10
[extracts]: https://docs.google.com/spreadsheets/d/1v9X_e6yiKQG08VFjRgRxLm3IBEk4Up3bwdMn8TQNv9o/edit?usp=sharing
[solutions]: https://docs.google.com/spreadsheets/d/1j7p2IVQAqJUUs8YU3PNGYBLYVukNfHxG5cVYhvW0OZs/edit?usp=sharing
