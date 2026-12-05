# rojuw FAQ

Frequently asked questions about rojuw, the TypeScript helper for key summary on JSON documents, with short direct answers.

**Does rojuw modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which TypeScript versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one document at a time where the format allows, so memory stays roughly flat.

**Why only key summary?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

