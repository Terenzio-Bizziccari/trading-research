# Repository maintenance

## Scope and structure

Write catalog prose in English, preserving the original spelling of bibliographic titles, names, and venues. The root `README.md` is the category index. Keep categories and subcategories under `topics/`, with lowercase kebab-case path segments and a `README.md` for each category. That file is the authoritative list for the works assigned to the category and links to any subcategories. Keep one Markdown entry per work and one primary category per entry. Use tags for secondary topics.

Follow the same entry format, labels, source hierarchy, and PDF policy in both research repositories. Markdown is the only catalog source. Revisit structured data when a concrete need arises, such as recurring citation exports or filtering across categories. If that need arises, keep one authoritative source and generate other views from it. Add narrow validation or link-checking automation only when recurring maintenance justifies it. Treat metadata API results as leads that require source verification.

### Category boundaries

Use the [topic index](README.md) for current category descriptions. The examples below illustrate how to distinguish nearby topics. Keep them aligned with the taxonomy as it evolves.

- Put empirical studies of what happens in an order book in Market Microstructure. Put work on which order, quote, or execution policy to choose in Market Making and Execution.
- Put signal design and strategy evaluation in Quantitative Models and Strategies. Put work on arbitrage as a consequence of market design, price discrepancies, or price efficiency in Exchange Design and Market Efficiency.
- Put venue rules and incentive design in Exchange Design and Market Efficiency. Put matching engine implementation, feed handling, and latency engineering in Low-Latency Trading Systems. Use `hft`, `limit-order-book`, or `decentralized-exchange` as tags when they add a useful way to find the work.
- Use Retail Trading and Internalization for work centered on identifying retail order flow, measuring retail execution quality, or understanding internalization.
- Use this repository when a trading or market-design question drives the contribution, including applications of machine learning to trading. Use `machine-learning-research` when the main contribution is a general learning method or ML system.

## Dynamic Taxonomy Management

Treat the existing categories and directories as a starting point. Whenever processing `INBOX.md` or adding resources directly, evaluate how well the taxonomy fits the incoming works and the existing catalog.

### Classification principles

- Classify each resource by its primary scientific or technical contribution. Create a category for a relevant, sufficiently distinct research area when the existing taxonomy cannot represent it adequately. A single publication can justify a new category when the area has reasonable potential for future growth.
- Use tags for secondary topics and interdisciplinary connections. Keep each work in a single primary category.
- Use established academic and technical terminology. Preserve meaningful distinctions, keep nesting shallow, and avoid fragmenting related work.
- Include relevant adjacent and interdisciplinary research. Report genuinely out-of-scope resources as unresolved with a reason. Keep such items in the inbox when submitted there.

### Structural consistency

- Update the root `README.md`, all affected thematic indexes, and any affected category guidance in this file. Update internal links, directory references, and navigation to and from any subcategories.
- Preserve existing works, metadata, and descriptions during a reorganization. Compare the entries before and after the change to verify that no resource has been lost or duplicated.
- Keep established paths stable wherever practical to minimize broken external links. Follow the shared naming, Markdown formatting, and navigation conventions across both repositories. Let each taxonomy evolve with its own literature.

### Autonomous decision-making

Make justified taxonomy changes without asking for approval for each change. You may create categories and subcategories, rename or reorganize directories, split broad categories, merge overlapping categories, and move cataloged resources. Base each change on the collected literature and a concrete improvement to classification, discoverability, or long-term maintenance.

After each inbox-processing operation, include a section titled **Taxonomy Changes** in the summary. List changes and briefly explain why each was made. If the taxonomy stayed the same, write “No taxonomy changes.”

## Public repository

Treat repository files, including `INBOX.md`, as public once committed and shared. Keep credentials, private URLs, local file paths, confidential notes, and personal details unrelated to scholarly attribution out of commits, issues, and pull requests. If pending input or an unresolved note contains sensitive information, keep it local and tell the maintainer privately what needs attention. Check staged changes and outgoing commits for sensitive content, including access tokens in links.

The repository license covers only original content for which the repository owner holds the rights. Third-party publications and other materials remain under their own terms. Redistribute third-party material only when its license or rights-holder permission covers public redistribution of the exact material. Document the permission and required attribution. Use an authorized source link when the permission to redistribute is unclear.

## Intake and metadata

1. Accept titles, DOIs, repository IDs, web links, PDFs, or search results. Locate the original publication or deposit. Search by exact title and author names, then broaden the search if needed.
2. Verify the title, full author list and order, bibliographic year, venue or host series, resource type, and DOI against the publisher, official proceedings, or issuing institution. Consult the DOI registration record (such as Crossref or DataCite) when useful. For unpublished material, verify against the original deposit or issuing institution. Use the year attached to the version being cited and the venue's recommended citation when online and issue dates differ. Omit unverified optional fields. Report ambiguous matches and hold any entry whose identity cannot be confirmed.
3. Look for an authorized, freely accessible copy. Check candidate versions against the title, authors, abstract or contribution, and any explicit DOI, journal reference, or version relationship. Open the landing page and verify that any PDF is the full text of the matched work and is accessible without payment or sign-in. Prefer the version of record, then the accepted manuscript, then the verified preprint or working paper. Use an official host and label the exact version when known. A stable open landing page can be more durable than a direct download.
4. Check for duplicates across all category files and in the companion repository where available. Resolve DOI URLs, remove resolver prefixes, and compare DOIs case-insensitively. Compare base arXiv IDs without trailing version suffixes. Also compare normalized titles and author surnames. Treat matching titles as leads and confirm the authors and work. Different DOIs can represent versions of the same work, while a substantially extended paper with a distinct contribution can warrant its own entry. When a preprint is published, update the existing entry to the version of record and retain a useful verified open or identifier link to the earlier version. If the identity remains unclear, flag the ambiguity before merging.
5. Choose the category that best matches the main contribution and apply the [dynamic taxonomy rules](#dynamic-taxonomy-management). For work relevant to both repositories, place the entry where the contribution fits best. Use a cross-reference when helpful and the link works for the intended readers. Write an original, neutral description of the contribution in one or two sentences. Use only material you can verify, and keep claims within what you read.

## Processing the inbox

Process `INBOX.md` only when the user explicitly asks to process it. Apply the request to the named inboxes or items. Adding text to the inbox, opening the repository, or requesting another catalog update does not trigger processing.

1. Read the pending resources as free-form input. Accept bare or linked URLs, DOIs, titles, bibliographic references, and PDF paths. A single citation can span lines, and several references can describe the same work. Use context to group related information. Preserve ambiguous input for clarification. Resolve relative PDF paths from the repository root and use accessible absolute paths as provided. Use a PDF as evidence and follow the PDF archiving policy for any copy considered for inclusion.
2. Apply the intake, source and access, classification, entry-format, and duplicate-checking rules in this guide. Check against the existing catalog and against works already resolved in the same batch. A verified publication can be cataloged without a PDF link.
3. Remove a new item from the inbox once its catalog entry has been written and checked. Remove a duplicate once you have identified its existing catalog entry, including when you update that entry to a verified published version. If an item belongs in the companion repository and its catalog cannot be updated within the request, keep it in the inbox and explain where it belongs. Before saving, reread the inbox and apply changes only to inputs that still match what you processed.
4. Keep each unresolved item with its original input and a short English note beginning with `Unresolved —`. Give the concrete reason, such as an inaccessible PDF, multiple plausible title matches, or insufficient evidence to identify the work. On retry, update the existing note and remove it along with the item if resolved.
5. At the end of each run, report **Added**, **Duplicates**, and **Unresolved**, with counts and a list for each. Name the destination or existing category for added works and duplicates, mention any version updates, and give the reason for each unresolved item. Report zero for any empty group. Include the **Taxonomy Changes** section described in the taxonomy rules.

## Source and access policy

Use a hybrid policy. Give the entry one canonical landing link, with a separate access link when useful.

- **Paper link (the linked title).** Use the verified DOI for the cited version as `https://doi.org/<doi>` when available. Otherwise use the official publisher, proceedings, or issuing institution's landing page for a published work or report. For a standalone preprint or deposit, use the original stable repository record, such as an arXiv abstract page. An OpenAlex record can serve as the paper link when the underlying work is verified and no stable primary landing page or DOI is available. Link technical articles to the original publisher or author's permalink.
- **Discovery platforms.** Use arXiv and OpenAlex as the two default platforms. arXiv provides stable IDs, revision histories, and accessible text for deposited work, especially in computing and quantitative finance. OpenAlex provides broad bibliographic discovery and links to possible copies, including older literature. Verify OpenAlex matches, version labels, and license claims at the hosting source. Consult SSRN or RePEc for economics and finance, Semantic Scholar for discovery, and HAL or institutional archives for deposited copies when useful. Prefer a verified source or copy outside the default platforms whenever it is more authoritative or useful.
- **Open access link.** Link to a stable, lawful PDF when available, or to the host's public full-text landing page. Prefer scholarly publishers, official proceedings, recognized repositories, and author or institutional pages that are authorized to host the copy. Remove tracking parameters only when the cleaned URL works. Avoid session-dependent, expiring, and login-bound URLs. Use one useful access link and add a version or identifier link only when it serves a distinct purpose. Omit the PDF field if no stable public PDF is verified. Respect access controls and copyright notices.
- **Version identifiers.** Link an alternate arXiv record as `arXiv:<id>` when useful for identity or access, unless the same URL is already the title link. Use a versioned arXiv permalink if a particular revision is materially relevant. Use the DOI registered to the version being cited, and record a genuinely useful DOI for another version separately.

## PDF archiving

Keep PDF links by default. Vendor a PDF only when a specific preservation or offline-access benefit justifies the additional history and maintenance, and the exact file and version have a documented license or rights-holder permission that allows redistribution on GitHub. Free access, a private repository, and arXiv's non-exclusive distribution license alone do not establish redistribution permission. Check third-party material in the file and meet all attribution and license conditions. If rights are uncertain, keep a link.

Create `pdfs/<lower-kebab-case>.pdf` only when the archival copy meets these conditions. Alongside the catalog entry, record its local link, original source, exact version, license or permission reference, and required attribution. Keep one local copy per archived work. Assess the cost to repository history before adding binaries. Evaluate Git LFS only if justified by actual binary volume and after checking plan limits for file size, storage, and bandwidth.

## Entry format

Use one `###` heading per resource under `## Resources`. Keep entries newest year first, then alphabetically by title within the same year. Place entries without a verified year last. Use this template and omit every inapplicable or unverified component.

```markdown
### [Title](<canonical-paper-url>)

<Authors in source order> · <YYYY> · <Publication venue or host series>

- **Type:** <Resource type> · **Review:** <Review status> · **Format:** Survey
- **Access:** [PDF · <version>](<stable-public-pdf-url>)
- **Versions:** [arXiv:<id>](<arxiv-abstract-url>)
- **Code:** [Repository](<verified-code-url>)
- **Tags:** `<tag>`, `<tag>`

<One or two original sentences on the contribution.>
```

- **Title, DOI, and category.** The title link is the paper link. When it points to `doi.org`, that URL records the DOI. The category is determined by the containing directory.
- **Type.** Use `Journal article`, `Conference paper`, `Preprint`, `Working paper`, `Technical report`, `Thesis`, `Technical article`, `Book`, `Course notes`, or, when the scholarly publication format cannot be determined, `Research paper`. An invited talk or workshop presentation is insufficient evidence of publication in proceedings.
- **Review and format.** Add `Review: Peer-reviewed` only when verified for the published work or track. Use `Review: Not peer-reviewed` when verified and material. A preprint or working-paper designation describes the cited version. Add `Format: Survey` for surveys or review papers regardless of their publication type. This field describes the work's purpose and is independent of its review status.
- **Access and versions.** Use `PDF · version of record`, `PDF · accepted manuscript`, `PDF · preprint`, or `PDF · working paper` when confirmed. Use `PDF` when the identity is clear but the version is unspecified. If the public copy has only a stable landing page, use `Open copy` with the version when known. Keep earlier IDs or DOI links in `Versions` when they help identify or locate another version.
- **Code.** Check that the repository belongs to the authors, their institution, or the official project. Label a relevant independent implementation `Third-party implementation`.
- **Tags.** Use lowercase kebab-case and reuse existing terms. Choose a few specific terms that help readers find the work under secondary topics.

## Update and review

Remove the empty-category message when adding its first entry. Keep the root index in sync when categories are added, renamed, or removed. Before committing, review the changed Markdown and check relative navigation, resource URL targets, entry order, duplicate identifiers, and any license records. Retry questionable links in a browser before treating them as broken, since hosts may reject automated requests.

Keep each commit focused on a related batch of resources or one catalog change. Use descriptive English subjects such as `Add order book research papers` or `Update preprint links to published versions`. Summarize additions, version updates, duplicate merges, and unresolved items when handing back the change.

## Source documentation

- [arXiv API manual](https://info.arxiv.org/help/api/user-manual.html)
- [arXiv licenses](https://info.arxiv.org/help/license/index.html)
- [OpenAlex open access and version metadata](https://help.openalex.org/data/works/open-access/)
- [Crossref relationships](https://www.crossref.org/documentation/schema-library/markup-guide-metadata-segments/relationships/)
- [GitHub large file limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- [Git LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)
