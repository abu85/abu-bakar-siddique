---
layout: single
title: "From bottlenecks to a shared roadmap: what Sweden's metabarcoding community asked for"
date: 2026-12-10
categories: Exploration
tags: [eDNA, metabarcoding, biomonitoring, Sweden, SMN, data standards]
---

# From bottlenecks to a shared roadmap: what Sweden's metabarcoding community asked for

*Reflections from a group discussion at the Swedish Metabarcoding Network (SMN) meeting, December 2026*

DNA metabarcoding and environmental DNA (eDNA) have moved from proof of concept to methods that national programmes are seriously considering. In Sweden, the Swedish Environmental Protection Agency (Naturvårdsverket) funded eight research projects on DNA methods for environmental monitoring, sharing about SEK 38 million, with work running into 2022–2023 [1]. In March 2026 the **Swedish Metabarcoding Network (SMN)** launched to bring together researchers and data producers working with eDNA and metabarcoding, with a focus on making processed data reusable through the SBDI ASV portal and GBIF [2, 3]. SMN is funded by SciLifeLab, and its partners include SBDI, GBIF Sweden, NRM, SLU, KTH, Station Linné and NorBAF [3].

At the network's meeting, participants were asked three questions: *What are our problems? What help do we need? What do we want to see in the future?* Ideas went on the whiteboard and everyone voted with dots. The vote counts below are approximate, read from photos of the board. They show what was on people's minds in the room, not a formal survey.

For each point I have checked what already exists and given a rough status as of December 2026:

- ✅ **Largely addressed:** solutions exist and are in use; the job is mainly to spread them.
- 🟡 **Partly addressed:** progress has been made, but important gaps remain.
- 🔴 **Needs attention:** little dedicated work exists, especially in a Swedish context.

---

## 1. Problems

### Poor reference databases (top issue, about 8 votes plus a "+1") 🟡

This was by far the most-voted problem, and the literature supports the concern. A European gap analysis of barcode libraries for aquatic monitoring found very uneven coverage. Freshwater fish and vascular plants were well covered, but only about 22% of marine invertebrates on the ERMS list and about 15% of diatoms had at least one barcode. For freshwater fish, coverage of the 12S marker often used in eDNA was much lower than for COI (about 36% in MitoFish) [4]. The same study flagged two less obvious problems: many records sit only in private BOLD projects, and a large share of public Diptera barcodes (59%) were identified by matching to other sequences ("reverse taxonomy") rather than by morphology [4]. More recent case studies keep finding the same thing. In a 2025 annelid study, only about a quarter of regional checklist species had barcodes, and 43% of the relevant BOLD BINs had taxonomic ambiguities [5].

**What exists:** Curated, regularly updated databases now cover most markers in use. These include BOLD (now v5) for COI [6], MIDORI2 for metazoan mitochondrial genes [7], SILVA for rRNA [8], PR2 for protist 18S [9] and UNITE for fungal ITS [10]. Sweden contributed to Biodiversity Genomics Europe (BGE, 2022 to February 2026), which scaled up barcoding of museum specimens and started a pan-European reference library through iBOL Europe [11]. Nationally, the Naturvårdsverket programme funded reference library projects for Swedish annelids and for freshwater diatoms and invertebrates (FRESHBAR) [1].

**Why it remains open:** Coverage is still patchy for exactly the groups that matter most for monitoring: microeukaryotes, marine invertebrates and many insect families. Naturvårdsverket's phytoplankton report found the method captured only about half of the genetic variation within a species, which makes closely related species hard to tell apart [12]. BGE has now ended, and the successor infrastructure is not yet in place [11]. A useful Swedish next step would be a gap analysis of the national species lists used in monitoring (for example the WFD indicator taxa, SIMS insects and soil fungi) against public reference data, followed by targeted barcoding of the missing species from museum collections.

### Sampling planning and unclear guidelines 🟡

These two problems are closely linked. Design choices such as replicates, volumes, seasons, negative controls and preservation shape what metabarcoding can detect. Zinger et al. argued that many studies lack the replication and controls needed for sound ecological conclusions [13].

**What exists:** A good deal more than many people realise:

- **A European standard for water sampling.** EN 17805:2023 covers sampling, capture and preservation of eDNA from water [14].
- **A Swedish practical guideline for aquatic eDNA.** The LifeDNAquatic report gives recommendations for handling and analysing aquatic eDNA in Swedish monitoring, based on field comparisons of preservation methods and seasons, mainly for fish [15].
- **Swedish verification studies.** These show that eDNA beats traditional methods for some species but not others, and that small, sedentary organisms shed less DNA, which raises the risk of false negatives [16]. The pike project recommends a 3–5 year pilot alongside standardised angling before national adoption [17].
- **Practical handbooks and frameworks.** DNAqua-Net's *Practical guide to DNA-based methods for biodiversity assessment* [18] and its roadmap for integrating DNA methods into aquatic monitoring by 2030 [19]. The eDNA validation scale offers a five-level framework for judging whether targeted assays are ready for routine use [20].
- **Swedish protocols for terrestrial bulk samples.** The FAVIS protocol for non-destructive metabarcoding of insect bulk samples was developed in the Swedish insect monitoring context [21].

**Why it remains open:** The guidance is scattered across reports, standards and papers, much of it is aquatic and fish-focused, and very little is a step-by-step design tool for a given habitat, taxon and question. Soil, sediment, air and bulk-sample work has far less standardised guidance. This connects directly to the community's "protocol keys" and "guidelines" visions below.

### Ecological interpretation of data 🟡

Turning ASV tables into ecological statements is hard. Read counts are only loosely related to abundance or biomass, detection is imperfect, and pipeline choices change results. A comparison of 16S pipelines found that different tools gave substantially different genus-level results on the same environmental data [22]. A meta-analysis of 215 datasets found that metabarcoding gives richness estimates similar to traditional methods, with close agreement for fish. For plankton, microphytobenthos and macroinvertebrates, however, the two often detect different taxa, so they work best as complements [23].

**What exists:** Swedish controlled experiments show that, for a single target species, eDNA concentration can track biomass well (R² of about 0.74–0.87 for pike in tanks and mesocosms), but field relationships are noisier and depend on temperature and water body size [17]. Naturvårdsverket's report on reproducible eDNA analysis identifies reproducibility as a requirement for long national time series [24].

**Why it remains open:** Methods exist, such as occupancy models, spike-ins and calibration, but there is little shared practice. SMN already lists synthetic COI spike-ins for standardisation among its protocols [3], which is a good place to start. Interpretation for community-level indices used in assessment (for example WFD status classes) remains a research frontier.

### Lack of stable funding (about 1 vote) 🔴

There is not much literature to cite here, but the pattern is clear from the projects themselves. The Naturvårdsverket DNA programme consisted of fixed-term research grants [1], and BGE was a time-limited EU project [11]. SMN itself is funded by SciLifeLab [3]. Long-term operational funding for DNA-based monitoring, as opposed to method development, depends on agencies including these methods in their regular monitoring programmes. SMN lists several programmes that already use metabarcoding, including the Swedish Forest Soil Inventory, freshwater diatom monitoring and the Swedish Insect Monitoring Scheme (SIMS, running until 2027) [3]. Those programmes are the strongest argument for stable funding.

### Network for sample collection 🟡

SMN has partly met this need simply by existing: it connects data producers, labs and monitoring programmes and is surveying who produces metabarcoding data [3]. European initiatives such as EMO BON and ARMS-MBON, which Swedish partners take part in [3], show how coordinated, standardised sampling networks can work. A national network for opportunistic or shared sampling (for example piggybacking on existing monitoring field visits) does not appear to exist yet.

### Limited general knowledge and popularity of eDNA 🔴

eDNA is well known among researchers but less so among managers, consultants and the public. Swedish reports for Naturvårdsverket are published in Swedish and are a good starting point for practitioners [15–17], but there is little Swedish outreach material for non-specialists. Citizen science eDNA projects elsewhere in Europe show that public involvement can raise awareness, and this could be a low-cost SMN activity.

---

## 2. Help Requests

### Education and capacity building for data standards (about 3 votes) 🟡

The standards now exist, and the community needs help using them. The GBIF guide *Publishing DNA-derived data through biodiversity data platforms*, co-written with Swedish authors, defines how to map ASV tables and metadata to Darwin Core and MIxS [25]. In 2025 the FAIRe checklist was published. It combines MIxS, Darwin Core and new eDNA-specific terms into one metadata checklist with templates [26]. GBIF's Metabarcoding Data Toolkit (MDT) helps convert and publish datasets [27].

In Sweden, the **SBDI ASV portal** [28] lets researchers publish curated ASVs linked to ENA records. Published data become available through GBIF with a DOI and are re-annotated as reference databases improve [2, 3]. NBIS offers free data-stewardship support for ENA submission and ASV portal upload [3]. SMN has run ASV portal and nf-core/ampliseq workshops during 2026 [3].

**Gap:** Tools and support are in place. What is missing is routine training, especially for people who generate data but do not see themselves as "data people", and incentives such as journal or funder requirements to deposit processed data and not only raw reads.

### Centralisation of resources and protocols (+2) 🟡

SMN's website already gathers tutorials, protocols on protocols.io (FAVIS v2, bulk homogenisation, synthetic COI spike-ins), monitoring programme links and a member publication list [3]. That is a strong seed. The next step is curation: an indexed, versioned collection organised by sample type and target group, with links to the standards and reports above.

### Network for help and recommendations, discussion forums and an interest hub (about 1 + 1 + 2 votes, plus a "+1") 🟡

SMN now offers an email list, a newsletter, LinkedIn and in-person events [3]. I found no real-time discussion forum such as Slack or Discord on its website. Several participants asked for exactly this, so a moderated chat workspace or forum with topic channels (sampling, lab, bioinformatics, data publishing, monitoring) is a quick win. It would also cover the "interest hub for exchanging experiences".

### Lobbying NGI to support other sequencing machines (about 2 votes) 🟡

A fact check is useful here. NGI already lists Illumina, Element Biosciences (AVITI), PacBio (Revio) and Oxford Nanopore platforms [29]. A MiSeq i100 Plus is available both as a service and through NGI OpenLab [30]. NGI also offers Illumina amplicon indexing at a fixed per-plate price, but users have to do the first PCR and the quality control themselves [31]. The underlying need is therefore probably less about instruments and more about **metabarcoding-friendly services**, such as long-read amplicon barcoding, support for small batches, or full lab workflows from extract to library. A coordinated SMN request listing concrete service needs, with sample volumes, would be more effective than a general request for "more machines".

### Providing organismal data 🔴

Reference libraries and the validation of DNA results both depend on vouchered, expertly identified specimens and parallel traditional surveys. The gap analysis literature stresses that the quality of identifications behind reference sequences is a weak point [4, 5]. Better links between taxonomic expertise (museums, the Swedish Taxonomy Initiative, ArtDatabanken) and DNA projects remain an open coordination task.

---

## 3. Future Visions

### Collaboration through protocols and communication (about 6 votes) 🟡

This was the most-voted vision and the reason SMN exists. Shared protocols make datasets comparable, which is the precondition for national-scale synthesis. SMN's partner programmes (SIMS, the soil inventories, diatom and port monitoring) provide real cases where harmonised protocols would pay off directly [3].

### Producing guidelines to advance Sweden's biomonitoring (about 5 votes) 🔴

Sweden has good individual reports [12, 15–17, 24] and access to European standards and roadmaps [14, 18, 19]. What is missing is a **national, cross-taxon guidance document** that agencies can refer to when commissioning DNA-based monitoring. The DNAqua-Net roadmap sets 2030 as the target for operational DNA-based aquatic biomonitoring in Europe and lists "guidelines and standards for best practice" as one of six key objectives [19]. SMN, together with agencies, SBDI and SLU's monitoring programmes, is well placed to coordinate a Swedish counterpart.

### Creating protocol keys (about 2 votes) and a sampling resource database (about 2 votes) 🔴

The idea is a decision-tree "key", like an identification key, that guides users from their question, habitat and target group to a recommended sampling, lab and bioinformatics protocol, linked to a database of sampling resources. I found no Swedish tool like this. The validation scale for targeted assays [20] and the DNAqua-Net practical guide [18] give the logic and content such a key could build on.

### Workshops on analysis and a PhD course on testing protocols (about 1 vote) 🟡

Training exists but is scattered. SMN ran nf-core/ampliseq and SBDI data workshops in 2026, and its first in-person meeting included a hands-on workshop [3]. BGE listed training courses [3, 11], and nf-core/ampliseq is a well-documented, reproducible pipeline [22]. A recurring national PhD course, for example through a research school or SciLifeLab, that pairs wet-lab protocol testing (mock communities, spike-ins, controls) with analysis would serve both visions.

### A larger community project 🟡

A joint national project could pull these threads together. One example would be a coordinated, multi-site metabarcoding campaign using shared protocols, published openly through the ASV portal, that also delivers a reference library gap analysis and a set of protocol keys. It would answer the reference database problem, show that shared protocols work, and give the guidelines a real-world test.

---

## Summary table

| Topic | Approx. votes | Status (Dec 2026) | Key resources |
|---|---|---|---|
| Poor reference databases | ~8 (+1) | 🟡 Partly | [4–11] |
| Sampling planning / unclear guidelines | – | 🟡 Partly | [13–21] |
| Ecological interpretation | – | 🟡 Partly | [17, 22–24] |
| Stable funding | ~1 | 🔴 Needs attention | [1, 3, 11] |
| Sample collection network | – | 🟡 Partly | [3] |
| Public awareness of eDNA | – | 🔴 Needs attention | – |
| Data standards training | ~3 | 🟡 Partly | [25–28] |
| Centralised resources and protocols | (+2) | 🟡 Partly | [3] |
| Help network / forum / interest hub | ~4 (+1) | 🟡 Partly | [3] |
| NGI platform support | ~2 | 🟡 Partly | [29–31] |
| Organismal data | – | 🔴 Needs attention | [4, 5] |
| Collaboration through protocols | ~6 | 🟡 Partly | [3] |
| National biomonitoring guidelines | ~5 | 🔴 Needs attention | [14, 18, 19] |
| Protocol keys / sampling resource database | ~2 / ~2 | 🔴 Needs attention | [18, 20] |
| Analysis workshops / PhD course | – / ~1 | 🟡 Partly | [3, 22] |

The message from the room was consistent: the science is mature enough, and the bottlenecks are now **reference data, shared practice and coordination**. Most of those are things a network like SMN can directly influence.

---

## References

1. Naturvårdsverket. *DNA methods in environmental monitoring* (research programme page, eight projects, about SEK 38 million). https://www.naturvardsverket.se/en/international/research/the-environmental-research-fund/research-efforts-nature/dna-methods-in-environmental-monitoring/
2. SBDI (2026). *Swedish Metabarcoding Network launched to mobilize eDNA data*, 25 March 2026. https://biodiversitydata.se/news/2026/swedish-metabarcoding-network-launched-to-mobilize-edna-data/
3. Swedish Metabarcoding Network (SMN). Website, accessed December 2026. https://metabarcoding.se/
4. Weigand, H., Beermann, A. J., Čiampor, F., et al. (2019). DNA barcode reference libraries for the monitoring of aquatic biota in Europe: Gap-analysis and recommendations for future work. *Science of the Total Environment*, 678, 499–524. https://doi.org/10.1016/j.scitotenv.2019.04.247
5. Teixeira, M. A. L., Aylagas, E., Pearman, J. K., & Carvalho, S. (2025). Gaps and data ambiguities in DNA reference libraries: A limiting factor for molecular-based biodiversity assessments using annelids as a case study. *Ecology and Evolution*. https://doi.org/10.1002/ece3.71544
6. BOLD Systems v5. https://boldsystems.org/ ; Ratnasingham, S., & Hebert, P. D. N. (2007). BOLD: The Barcode of Life Data System. *Molecular Ecology Notes*, 7, 355–364. https://doi.org/10.1111/j.1471-8286.2007.01678.x
7. Leray, M., Knowlton, N., & Machida, R. J. (2022). MIDORI2: A collection of quality controlled, preformatted, and regularly updated reference databases for taxonomic assignment of eukaryotic mitochondrial sequences. *Environmental DNA*, 4(4), 894–907. https://doi.org/10.1002/edn3.303
8. Quast, C., Pruesse, E., Yilmaz, P., et al. (2013). The SILVA ribosomal RNA gene database project: improved data processing and web-based tools. *Nucleic Acids Research*, 41(D1), D590–D596. https://doi.org/10.1093/nar/gks1219
9. Guillou, L., Bachar, D., Audic, S., Bass, D., et al. (2013). The Protist Ribosomal Reference database (PR2): a catalog of unicellular eukaryote small sub-unit rRNA sequences with curated taxonomy. *Nucleic Acids Research*, 41(D1), D597–D604. https://doi.org/10.1093/nar/gks1160
10. Abarenkov, K., Nilsson, R. H., Larsson, K.-H., et al. (2024). The UNITE database for molecular identification and taxonomic communication of fungi and other eukaryotes: sequences, taxa and classifications reconsidered. *Nucleic Acids Research*, 52(D1), D791–D797. https://doi.org/10.1093/nar/gkad1039
11. CORDIS (European Commission). *Accelerating the inventory of life on Earth through genomics*. Results summary for Biodiversity Genomics Europe (BGE), project 101059492, 2022–2026. https://cordis.europa.eu/article/id/464161-accelerating-the-inventory-of-life-on-earth-through-genomics
12. Andersson, A., Karlson, B., Andersson, A. F., et al. (2024). *DNA-streckkodning av marina växtplankton*. Naturvårdsverket. ISBN 978-91-620-7143-1. https://www.naturvardsverket.se/publikationer/7100/978-91-620-7143-1/
13. Zinger, L., Bonin, A., Alsos, I. G., et al. (2019). DNA metabarcoding: Need for robust experimental designs to draw sound ecological conclusions. *Molecular Ecology*, 28(8), 1857–1862. https://doi.org/10.1111/mec.15060
14. CEN (2023). EN 17805:2023 *Water quality – Sampling, capture and preservation of environmental DNA from water*. (DIN EN 17805 listing: https://www.dinmedia.de/en/standard/din-en-17805/364986382)
15. Hellström, M., Andersson-Li, M., Birgersson, V., et al. (2023). *LifeDNAquatic: Riktlinjer för optimal hantering och analys av akvatiskt eDNA som verktyg inom svensk miljöövervakning*. Naturvårdsverket. ISBN 978-91-620-7106-6. https://www.naturvardsverket.se/publikationer/7100/978-91-620-7106-6/
16. Sundberg, P., Obst, M., & Panova, M. (2024). *DNA-baserad övervakning av arter i akvatisk miljö: verifiering och tillämpning*. Naturvårdsverket. ISBN 978-91-620-7157-8. https://www.naturvardsverket.se/publikationer/7100/978-91-620-7157-8/
17. Vasemägi, A., Karlsson, E., Ogonowski, M., Sundblad, G., Sundin, J., & Bohman, P. (2024). *Utveckling av eDNA som metod för övervakning av gädda*. Naturvårdsverket Rapport 7154. ISBN 978-91-620-7154-7. https://pub.epsilon.slu.se/id/document/20431955
18. Bruce, K., Blackman, R., Bourlat, S. J., Hellström, A. M., et al. (2021). *A practical guide to DNA-based methods for biodiversity assessment*. Advanced Books, Pensoft. https://doi.org/10.3897/ab.e68634
19. Blancher, P., Lefrançois, E., Rimet, F., Vasselon, V., et al. (2022). A strategy for successful integration of DNA-based methods in aquatic monitoring. *Metabarcoding and Metagenomics*, 6, 215–226. https://doi.org/10.3897/mbmg.6.85652
20. Thalinger, B., Deiner, K., Harper, L. R., et al. (2021). A validation scale to determine the readiness of environmental DNA assays for routine species monitoring. *Environmental DNA*. https://doi.org/10.1002/edn3.189
21. Iwaszkiewicz-Eggebrecht, E., Łukasik, P., Buczek, M., et al. (2023). FAVIS: Fast and versatile protocol for non-destructive metabarcoding of bulk insect samples. *PLoS ONE*, 18(7), e0286272. https://doi.org/10.1371/journal.pone.0286272
22. Straub, D., Blackwell, N., Langarica-Fuentes, A., Peltzer, A., Nahnsen, S., & Kleindienst, S. (2020). Interpretations of environmental microbial community studies are biased by the selected 16S rRNA (gene) amplicon sequencing pipeline. *Frontiers in Microbiology*, 11, 550420. https://doi.org/10.3389/fmicb.2020.550420 (origin of nf-core/ampliseq: https://nf-co.re/ampliseq)
23. Keck, F., Blackman, R. C., Bossart, R., et al. (2022). Meta-analysis shows both congruence and complementarity of DNA and eDNA metabarcoding to traditional methods for biological community assessment. *Molecular Ecology*, 31(6), 1820–1835. https://doi.org/10.1111/mec.16364
24. Töpel, M., & Pinder, M. (2022). *Reproducerbar analys av miljö-DNA i nationella övervakningsprogram*. Naturvårdsverket. ISBN 978-91-620-7084-7. https://www.naturvardsverket.se/publikationer/7000/978-91-620-7084-7/
25. Andersson, A. F., Bissett, A., Finstad, A. G., et al. (2020). *Publishing DNA-derived data through biodiversity data platforms*, v1.0. GBIF Secretariat. https://doi.org/10.35035/doc-vf1a-nr22 (living version: https://docs.gbif.org/publishing-dna-derived-data/)
26. Takahashi, M., Frøslev, T. G., Paupério, J., et al. (2025). A metadata checklist and data formatting guidelines to make eDNA FAIR (Findable, Accessible, Interoperable and Reusable). *Environmental DNA*, 7(3), e70100. https://doi.org/10.1002/edn3.70100
27. GBIF. *Metabarcoding Data Programme and Metabarcoding Data Toolkit*. https://www.gbif.org/metabarcoding
28. Prager, M., Lundin, D., Ronquist, F., & Andersson, A. F. (2023). ASV portal: an interface to DNA-based biodiversity data in the Living Atlas. *BMC Bioinformatics*, 24, 6. https://doi.org/10.1186/s12859-022-05120-z (portal: https://asv-portal.biodiversitydata.se/)
29. NGI Sweden (SciLifeLab). *Technologies*. https://ngisweden.scilifelab.se/technologies
30. NGI Sweden. *MiSeq i100 Plus*. https://ngisweden.scilifelab.se/technologies/illumina/miseq/
31. NGI Sweden. *Illumina amplicon indexing*. https://ngisweden.scilifelab.se/methods/illumina-amplicon-sequencing/

---

*Vote counts are approximate and were read from whiteboard photos. Status ratings are the author's assessment from the sources above, as of December 2026.*
