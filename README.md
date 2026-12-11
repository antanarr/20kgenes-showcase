# 20K Genes

**[20kgenes.com](https://20kgenes.com)** · whole-genome reports written for patients and the clinicians they share them with

I designed and built 20K Genes, from the variant-calling pipeline and report engine through the website, customer accounts, staff tools and payments. The source is private because it runs a live service. This page explains how it works and what I measured.

![20K Genes home page](images/home.png)

## What it does

A customer uploads a whole-genome file they already have and receives reports grouped by topic: inherited health, cancer risk, carrier status, heart and circulation, medicines and anesthesia, traits and ancestry. Each finding states what was found, or what was checked and not found, links to the ClinVar record and the relevant GeneReviews chapter, and has a scientific-details view with the chromosome position, reference genome and DNA letters behind it. There's also a one-page Clinician Summary and a Medication Passport, written to hand to a doctor or pharmacist.

The $99 analysis of an existing genome went live with Stripe checkout on December 9, 2026.

![Sample report showing a Factor V Leiden finding](images/sample-report.png)

## How it fits together

```mermaid
flowchart TD
  subgraph Customer
    Site[Public site<br/>catalog, sample report, Ask Gene]
    Account[Customer account]
  end
  subgraph Cloud["Google Cloud"]
    App[Account app<br/>Next.js + PostgreSQL]
    Store[(Private genome storage)]
    Worker[Analysis worker<br/>Cloud Run job]
  end
  subgraph Engine["Analysis engine (Python)"]
    Import[Import and normalize<br/>HTSlib, BCFtools]
    Evidence[Evidence join<br/>ClinVar, ClinGen, gnomAD, Ensembl]
    Reports[Report builders<br/>1,674 report definitions]
  end
  Stripe[Stripe Checkout] --> App
  Account --> App
  App -->|verified upload| Store --> Worker
  Worker --> Import --> Evidence --> Reports
  Reports -->|held for staff release| App
  App -->|release email, PDF, HTML or JSON| Account
```

**The analysis engine** is about 560,000 lines of Python with 312 test files. Each call file is streamed into a read-only, SHA-256-addressed archive, and the importer verifies the reference genome against contig lengths, declared assembly and the REF alleles themselves before anything is indexed. BCFtools splits multiallelic sites and left-aligns indels, while each normalized allele keeps a pointer to its original row so genotype, depth and quality fields stay traceable. ClinVar, ClinGen, gnomAD and Ensembl annotations are pinned to dated snapshots, so a report can always say which version of the evidence it used.

**The report catalog** has 1,674 report definitions. Each one either produces a result or is withheld with a stated reason, such as a polygenic score that needs more sites than the file covers, or a report that needs read-level data, HLA typing or a different genome build. The $99 analysis runs a 997-report scope. Against the public HG002 genome, the hosted worker produced 852 reports and 7 summaries, withheld 138 with a reason for each, and matched the local run, in about 15 minutes.

**The account app** is Next.js and TypeScript on PostgreSQL. Customers sign in with a one-time email code, passkeys or an authenticator, follow orders, read versioned reports and download them as PDF, HTML or JSON. Staff sign in separately with an authenticator, work an order queue and release finished reports. Only the owner can take a released report offline or publish a correction. Every correction keeps both versions and records who published it, and every order change lands in an audit trail.

**Ask Gene**, the support chat on the website, screens out urgent and sensitive health questions before anything reaches the model, then answers questions about the service only from reviewed answers and guide links. A staff tool drafts support replies from approved paragraphs, and staff review each one before it goes out.

![Report catalog browsed by topic](images/report-topics.png)

## Variant-calling benchmark

I ran DeepVariant 1.10 (the native Apple Silicon port, WGS model) on the public HG003 whole genome (Illumina NovaSeq, 35× coverage) on a single Apple M3 Max, then scored the calls independently with RTG Tools against the Genome in a Bottle v4.2.1 truth set across 2.53 billion confident autosomal bases.

| Scope | Precision | Recall |
| --- | ---: | ---: |
| Confident autosomes, all variants | 99.84% | 99.38% |
| Confident autosomes, SNVs | 99.85% | 99.38% |
| Confident autosomes, indels | 99.76% | 99.41% |
| Confident difficult regions, all variants | 99.46% | 97.64% |

Calling and indexing took 2 hours 8 minutes. Before calling, the runner verifies the publisher's checksum and the BAM's sequence dictionary against the pinned GRCh38 reference.

## Decisions worth explaining

- **Withhold rather than guess.** A report the data can't support says why it's withheld. A weaker result is never dressed up as a finding.
- **Pinned evidence.** Every report records which ClinVar and ClinGen release it used, so a later reclassification can be traced and the report revised.
- **Humans release results.** Reports are generated automatically but released by a person, and a correction is published as a new version while the old one stays on record.
- **Plain language with the science one click away.** The overview is written for the customer. The scientific details are written for their clinician.

## Stack

Python, HTSlib, BCFtools, DeepVariant, RTG Tools, SQLite · TypeScript, Next.js, PostgreSQL · Google Cloud Run · Stripe · ClinVar, ClinGen, gnomAD, Ensembl, ENCODE, CPIC

---

Built by [Anthony Anarr, DMSc, PA](https://github.com/antanarr)
