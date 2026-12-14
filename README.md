# DeepDNA MCP server

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI agents cited pharmacogenomic and gene-variant lookups, so answers can quote CPIC and DPWG guidance and its sources. This repository also holds a [local package](#read-a-raw-dna-file-on-your-own-computer) that reads a raw DNA file on the user's own computer; nothing from the file is sent to DeepDNA, but what the package reports becomes part of the conversation with the AI model.

```text
https://deepdna.ai/mcp
```

Streamable HTTP, stateless, no API key, no account. Listed in the official MCP registry as `ai.deepdna/knowledge`.

> Educational information only, not medical advice. The server reports what curated sources and guidelines say about a gene, a variant or a drug–gene pair. It does not diagnose, prescribe or recommend a dose.

## Tools

| Tool | What it returns |
|---|---|
| `list_genes` | The genes in the knowledge base, with a one-line summary and category for each |
| `lookup_gene` | Everything curated about one gene: function, key variants with rsIDs, phenotypes, drug interactions, what a consumer genotyping array can and cannot tell you, and sources |
| `lookup_variant` | One variant by dbSNP rsID: gene, star-allele or common name, alleles on the plus strand of GRCh37, effect, frequency note and sources. Takes the rsID only, never a genotype |
| `lookup_drug_gene` | Guidance for a gene, optionally for one drug: guideline (CPIC or DPWG where one exists), summary, phenotype groups and sources |
| `check_medications` | Splits a list of generic drug names into drugs with a curated record (gene, and a `basis` field: CPIC or DPWG guideline, drug label, or primary literature) and drugs not covered. Needs no genotype |

All five tools are read-only.

Two prompts, `medication_review` and `explain_variant`, package the common questions for clients that show MCP prompts.

Coverage today is 28 genes. Pharmacogenes: CYP2C19, CYP2C9, CYP2D6, CYP3A5, CYP4F2, DPYD, TPMT, NUDT15, SLCO1B1, VKORC1, UGT1A1 and G6PD. Disease risk: HFE, APOE, BRCA1, F5, LPA, SERPINA1 and ADH1B. Nutrigenomics: MTHFR, COMT, CYP1A2, LCT and GC. Traits: ABCC11, ACTN3, HERC2 and CCL2. There are 84 curated drug–gene pairs across 16 of them: 73 rest on a CPIC or DPWG guideline, the others on a drug label or the primary literature; the `basis` field in `check_medications` says which (`guideline` is "drug label" when the record rests on an FDA label, and null when it rests on the primary literature). It is a small, reviewed set, not a mirror of PharmGKB/ClinPGx. Every record lists its sources. The `level` field in `lookup_drug_gene` is CPIC's level for the gene–drug pair, copied from the CPIC database: 76 pairs have one (5 marked provisional) and the other 8 are `null`; the [API docs](https://deepdna.ai/docs/#pgx) explain the scale.

## Connect

**Claude Code**

```bash
claude mcp add --transport http deepdna https://deepdna.ai/mcp
```

**Cursor** (`~/.cursor/mcp.json`) and other clients that use an `mcpServers` file:

```json
{
  "mcpServers": {
    "deepdna": { "type": "http", "url": "https://deepdna.ai/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "deepdna": { "type": "http", "url": "https://deepdna.ai/mcp" }
  }
}
```

**Claude Desktop and claude.ai:** add `https://deepdna.ai/mcp` as a custom connector.

**Gemini CLI** (installs the remote, read-only server `https://deepdna.ai/mcp` as an extension, not the local package; `gemini-extension.json` is in this repo):

```bash
gemini extensions install https://github.com/alfonsoguv/deepdna-mcp
```

## Try it without a client

```bash
curl -s https://deepdna.ai/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"lookup_drug_gene","arguments":{"gene":"CYP2C19","drug":"clopidogrel"}}}'
```

The answer carries the CPIC recommendation for clopidogrel by CYP2C19 metabolizer group, the sources it was written from, and the disclaimer. The same data is available as plain REST, documented in the [API docs](https://deepdna.ai/docs/) and the [OpenAPI spec](https://deepdna.ai/openapi.json):

```text
GET https://deepdna.ai/api/v1/pgx/CYP2C19/clopidogrel
GET https://deepdna.ai/api/v1/variants/rs4244285
```

## Read a raw DNA file on your own computer

The remote server takes no genotype: its tools have no field for one. For a raw DNA file there is a local package in this repository. It reads the file on the user's computer and reports what it shows at each position DeepDNA curates, with the cited records. Nothing from the file is sent to deepdna.ai: the package downloads the same public records for every user, and `lookup_drug_gene` sends only the gene and drug names. What `read_dna_file` returns (the letters and counts at the curated positions) becomes part of the conversation with the AI model your client uses, under that provider's terms.

**Claude Code** (needs [uv](https://docs.astral.sh/uv/); the package is on [PyPI](https://pypi.org/project/deepdna-mcp/)):

```bash
claude mcp add deepdna-local -- uvx deepdna-mcp@0.1.5
```

The [`plugin/`](plugin/) folder packages the same command as a Claude plugin, for Claude Code and for Cowork sessions on the user's computer.

Clients that use an `mcpServers` file (if the client cannot find `uvx`, put its full path, from `which uvx`, in `command`):

```json
{
  "mcpServers": {
    "deepdna-local": { "command": "uvx", "args": ["deepdna-mcp@0.1.5"] }
  }
}
```

| Tool | What it returns |
|---|---|
| `read_dna_file` | What a 23andMe, AncestryDNA or MyHeritage/FamilyTreeDNA export (.txt, .csv or .zip) shows at each curated position |
| `lookup_drug_gene` | Guidance for a gene, optionally for one drug, from the public API. Sends only the gene and drug names |

- Each position gets one of four states: `read`, `no_call`, `not_in_file`, or `unexpected_letters` (letters that fit neither the record nor its complement). A missing or unreadable position is unknown, never normal.
- For positions the record marks as `countable` (no phasing or other variants are needed to read them), it gives how many copies of the variant allele the file shows, with the record's text and sources.
- `genes` limits the answer to what the user asked about. Disease-risk genes (APOE, BRCA1, HFE, F5, LPA, SERPINA1, ADH1B, and any gene the catalog marks as disease risk) are read only when named in `genes`, so the user chooses what to learn.
- `sex` is needed only for some chromosome X positions (G6PD).
- It checks the file's strand first: at least three positions that are not A/T or C/G must agree, and none disagree. A/T and C/G positions, whose two letters look the same on either strand, are counted only on a confirmed strand.

A count at one position is not a metabolizer status, a diplotype, a diagnosis or a dose. The tools tell the model never to suggest starting, stopping or changing a medication: that stays with the prescriber. VCF files are not supported.

Try it with: *"My 23andMe file is at /Users/me/Downloads/genome.txt. What does it show at the CYP2C19 positions DeepDNA curates, and what do the sources say about clopidogrel?"* (on Windows, a path such as `C:\Users\me\Downloads\genome.txt`).

## What it is not

- **The remote server does not read DNA files.** DeepDNA does not parse DNA files on its servers; to read one, use the local package above. A remote lookup carries a gene symbol, an rsID or a drug name. Its tools have no genotype field, and an undeclared argument is refused and not used. The alleles it reports are on the plus strand of GRCh37, as 23andMe raw data reports them.
- **Neither server assigns a person a phenotype, a metabolizer status or a dose.** A drug–gene record can say what its guideline or label recommends for a phenotype group, dose adjustments included; that is the source's statement, not a result for anyone. Turning a genotype into a metabolizer status needs phasing and the other variants in the gene, which a single lookup or a chip file does not give. Tools such as PharmCAT do that from a VCF.
- **Remote usage is counted, people are not.** Each request to the remote server is counted (method, tool, the lookup label described below, whether there was an answer, the client's name and version, its user-agent, a country code). IP addresses, request bodies and medication lists are not stored. A value typed into a declared field is recorded only as a short lookup label: an rsID in the form rs123, a gene from a fixed list of known pharmacogenes, or a drug DeepDNA covers; anything else, whatever it is, is recorded as "(other)". Please don't type a personal genetic result into these fields. See the [privacy policy](https://deepdna.ai/privacy/). The local package's downloads are ordinary requests to the public API, with the user-agent `deepdna-mcp-local/<version>`.
- **A consumer chip is not a clinical test.** Arrays are reliable for common variants and much less so for rare ones; anything that could affect a health decision needs a validated test and a clinician.

## Links

- Docs: <https://deepdna.ai/docs/#mcp>
- Walkthrough with real outputs: <https://deepdna.ai/blog/pharmacogenomics-mcp-server/>
- Reading a 23andMe file with Claude using the local package, step by step: <https://deepdna.ai/blog/read-23andme-file-with-claude/>
- Worked example in Python, where your own code goes from a raw DNA file to CPIC phenotypes (neither server does this step): <https://deepdna.ai/blog/pharmacogenomics-raw-dna-python/>
- Examples: a runnable notebook of REST and MCP lookups, and eight teaching cases in Spanish, in [`examples/`](examples/)
- Terms: <https://deepdna.ai/terms/> · Privacy: <https://deepdna.ai/privacy/>

This repository holds the documentation and the local package; the remote server is hosted by DeepDNA. Questions and bug reports go in the issues; please don't post a raw DNA file, genotypes or medications there.

<sub>Written with AI assistance.</sub>

<!-- mcp-name: ai.deepdna/local -->
