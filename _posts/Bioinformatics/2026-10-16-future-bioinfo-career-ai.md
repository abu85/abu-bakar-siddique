# Future-Proofing a Bioinformatics Career in the Age of AI

*A research-oriented roadmap for the next 5–15 years, calibrated to Abu Bakar Siddique's CV (September 2026)*

Oct 22, 2026 · @Abu Bakar Siddique

## The short answer

After ML, learn transformers properly, then use and evaluate biological foundation models, then build verified agents on top of real pipelines. Do not skip evaluation: it is the skill the field is shortest of.

The evidence in 2026 points one way. Big models are arriving fast (Evo 2, AlphaGenome), but independent benchmarks keep finding that simple, well-chosen baselines match them on many routine tasks. Agents now chain whole analyses, yet still fail to execute a specified plan reliably from raw data. The scarce person is the one who can tell which result to trust.

Three rules run through this roadmap:

- **Rigor over hype.** Every model you use gets compared with a simple baseline on your own data.
- **Verification over autonomy.** Automate what can be checked automatically; keep judgement human.
- **Biology as the moat.** Tooling changes every 18 months; a deep question in a real biological domain does not.

Each skill is labelled **Essential**, **Optional** or **Emerging**. Dates and versions are as of October 2026; re-check tool versions before committing to them.

### Calibrated to your CV

You are not a "traditional bioinformatician" starting from zero. You already own three of the five pillars this roadmap asks for: domain biology, workflow engineering and statistics. The gap is narrow and specific: deep learning, transformers, ML-style evaluation and agents.

| Area | Where you are (from your CV) | What it means for this roadmap |
| --- | --- | --- |
| Domain biology | PhD in molecular ecology; fungal ITS metabarcoding methods (*Fungal Ecology* 2016, *Applied Sciences* 2022); 34-year airborne eDNA archive (*Nature Communications* 2025); plant virology and mycoviruses; wet-lab library prep | Your moat already exists. Build AI on fungi, eDNA and plant–pathogen systems, not on human clinical data |
| Workflow engineering and HPC | Nextflow and nf-core (rnaseq, mag, ampliseq, metatdenovo, bacass), Snakemake, Apptainer, NAISS (UPPMAX, Dardel, HPC2N); you teach these | Skip the basics. Your nf-core fluency is the ideal substrate for verified agents |
| Statistics | GLMM, GAM, compositional data analysis, PERMANOVA, ordination, networks | Strong. Extend it to ML evaluation: leakage, calibration, benchmark design |
| Classical ML | scikit-learn; completed ML for life sciences | Foundation in place |
| Deep learning, GPUs, PyTorch | Not on your CV | **Main gap.** Months 1–6 |
| LLMs and agents | Not on your CV | **Second gap.** Months 7–9 |
| Delivery and teaching | 40 SLUBI projects for 120+ researchers; 6 graduate courses | A ready-made source of real tasks for your agent benchmark, and a channel to teach what you learn |

**Two constraints shape the plan.**

- **Time.** A full-time SLUBI role plus founding Swedish Bioinformatics Hub leaves little slack. Budget 6–8 hours a week and stretch the 12 months to 15–18, or fold phases into SLUBI work where your manager agrees.
- **SLU versus SBH.** Your SLUBI job is bioinformatics consulting, which is exactly what SBH would sell. Assign every portfolio project to one side before you start: SLU work on NAISS under SLU rules, SBH work on SBH's own compute and repositories. Your company registration guide (§8) covers why this matters for IP and secondary-employment rules.

## 1. What to learn after machine learning

Learn in this order: deep learning in PyTorch, transformers, biological foundation models, evaluation, then agents. Two skills not on your list belong near the top: rigorous evaluation and production-grade software engineering.

| Rank | Skill | Label | Your starting point | Why it matters for bioinformatics | First concrete target for you |
| --- | --- | --- | --- | --- | --- |
| 1 | Advanced deep learning (PyTorch, CNNs, attention, training at scale) | Essential | Gap | Every modern sequence, image and omics model is built and fine-tuned in PyTorch | Train a CNN that assigns fungal ITS sequences to genus from UNITE, with a held-out-genus split |
| 2 | Transformers and LLM internals (tokenisation, attention, pretraining objectives, fine-tuning, LoRA) | Essential | Gap | DNA, protein and single-cell models all reuse this machinery; tokenisation choices change results | Implement a small transformer; fine-tune one with LoRA on ITS |
| 3 | Model evaluation and benchmarking (baselines, leakage, splits, calibration) | Essential | Partial: strong statistics, new to ML-specific pitfalls | Independent benchmarks often find simple baselines match large models; spotting this is a career-defining skill | Re-test MycoAI against SINTAX and dnabarcoder on your own aspen or beech ITS data |
| 4 | Biological language models (protein, DNA, RNA, single-cell) | Essential | Gap | Protein LMs already annotate proteins homology misses; DNA LMs give zero-shot variant scores | Embed MAG proteins with ESM-2 and compare with your eggNOG-mapper annotations |
| 5 | Software engineering for science (Git, testing, Nextflow/Snakemake, containers, HPC/cloud) | Essential | **Strong — you teach it** | Agents and models are only useful wired into reproducible pipelines | Only add GPU scheduling and model serving; wrap one model as an nf-core module |
| 6 | Agentic AI (tool use, MCP, planning, verification loops) | Essential by 2028; learn now | Gap, but ideal substrate (nf-core) | Agents now run multi-step analyses; the bottleneck is verifying them | An agent that runs nf-core/ampliseq and checks itself against a mock community |
| 7 | Generative AI (diffusion, flow matching, VAEs, autoregressive design) | Optional for you | Gap | Core for protein and sequence design; marginal for ecology and routine NGS | Concepts only, unless you move into design |
| 8 | Multimodal AI (sequence + expression + image + environment) | Emerging, high value | Partial: you already joined eDNA with weather and land-use data | Environmental omics increasingly combines sequence, climate and remote-sensing data | Add satellite or weather covariates to an eDNA model |
| 9 | Explainable AI and causal inference (attribution, SAEs, causal graphs) | Essential for your research | Partial: GLMM and db-RDA experience | Ecology reviewers ask for drivers, not just predictions | Run attribution on your ITS model; test drivers of eDNA trends with causal methods |
| 10 | Knowledge graphs and graph neural networks | Optional | Partial: ecological network analysis | Useful for host–pathogen and trait graphs; crowded field | Defer to year 2 |
| 11 | Reinforcement learning | Skip for now | Gap | Mainly used for sequence design and agent training | Concepts only |
| 12 | AI-driven systems biology (virtual cells, mechanistic + ML hybrids) | Emerging, low fit for you | Gap | Mostly human single-cell perturbation data, far from your domain | Follow, do not invest |

**Mathematics to refresh alongside:** linear algebra (embeddings, attention), probability and Bayesian statistics (calibration, uncertainty), and basic information theory (likelihood, perplexity). You do not need graduate-level measure theory.

## 2. The future of bioinformatics in the AI era

Over 5 years, AI changes how analysis is done; over 10, what questions are affordable; over 15, possibly who does the science. Only the first is near-certain. The table separates evidence from projection.

| Technology | Status, Oct 2026 | Evidence today | 5 years (2031) | 10 years (2036) | 15 years (2041) |
| --- | --- | --- | --- | --- | --- |
| AI agents running bioinformatics workflows | Emerging | Best agent scored 52.2% on BixBench in Feb 2026, up from 17% for 2025 models ([Phylo](https://phylo.bio/blog/evaluating-ai-agents-in-biology)); study-scale runs still unreliable ([BixBench3](https://advances.edisonscientific.com/research/bixbench3-benchmarking-study-scale-computational-biology/)) | Routine for standard pipelines (RNA-seq, variant calling) under human review | Most analysis drafted by agents; humans set design and sign off | Plausibly end-to-end for well-specified studies |
| Sequence foundation models (DNA, RNA, protein) | Established for protein; emerging for DNA | Evo 2: 9T bases, 1M-token context, published in Nature 2026 ([Evo 2](https://github.com/Chunde/evo2)); DNA models often matched by simpler supervised models ([DART-Eval](https://arxiv.org/abs/2412.05430)) | Standard feature extractors; hybrid self-supervised + functional-data models win | Design of regulatory elements and small genomes becomes routine engineering | Speculative: whole-genome design for non-model organisms |
| Regulatory variant interpretation (sequence-to-function) | Established for human and mouse | AlphaGenome: 1 Mb input, best or equal in 25 of 26 variant-effect evaluations ([Nature](https://pubmed.ncbi.nlm.nih.gov/41606153/)) | Default in clinical-research variant pipelines | Extended across species and tissues | Personal regulatory-genome interpretation at birth |
| Virtual cells (perturbation prediction) | Emerging, unproven | Linear baselines match five foundation models on perturbation tasks ([VCBench](https://www.biorxiv.org/content/10.64898/2026.06.18.733146.full.pdf)); 2026 Virtual Cell Challenge tests zero-shot prediction in unseen cell lines ([Arc](https://runtimewire.com/article/arc-institute-2026-virtual-cell-challenge-zero-shot)) | First reliable in-distribution predictors; used to prioritise CRISPR screens | Useful out-of-distribution prediction for common cell types | Speculative: tissue-level simulation |
| Digital twins of organs and patients | Speculative (beyond narrow physiology models) | Mostly mechanistic models of single organs; little multi-omics grounding | Narrow twins for specific diseases (cardiac, oncology dosing) | Patient-level twins for trial design | Speculative |
| AI drug discovery | Established in discovery; unproven at approval | First AI-discovered target and molecule entered Phase III in July 2026 ([Insilico](https://insilico.com/news/0x2bab4j81-insilico-medicine-earns-second-consecuti?amp=true)); AI drugs show Phase 2 failure rates like conventional ones ([IntuitionLabs](https://intuitionlabs.ai/articles/ai-discovered-drugs-clinical-trials-2026)) | First approvals likely; AI standard in target ID and chemistry | Faster cycles, but clinical biology remains the bottleneck | Depends on whether biology models generalise |
| Multi-omics foundation models | Emerging | Single-cell models underperform simple baselines zero-shot ([Genome Biology](https://ora.ox.ac.uk/objects/uuid:014a1035-7f2a-4c31-a680-6809eeb575a3)) | Useful for transfer to rare cell types and new cohorts | Joint genotype-to-phenotype models in large biobanks | Speculative |
| Autonomous scientific discovery | Emerging (narrow) | Agents excel at broad exploration; experts still needed for method choice | Closed-loop robotic labs for narrow optimisation tasks | Agent-generated hypotheses validated at scale | Speculative |
| AGI / ASI in biology | Speculative | No accepted definition or benchmark | Unknown | Unknown | Unknown |

**What this means for you.** Data generation, experimental validation and evaluation stay human-led throughout the credible part of this table. Plan around them. If AGI arrives, someone still has to decide which biological question matters and whether an answer is real.

## 3. Agentic AI for bioinformaticians

A useful bioinformatics agent is a language model that plans, calls tested tools, and is checked by a verifier before a human signs off. The model is the least important part; the tools, the sandbox and the verifier decide whether its output can be trusted.

&#91;embedded content: verified bioinformatics agent · 7 components, 1 loop\]

Failed verification loops back to the planner; only verified, human-approved results reach the report, and every step is logged.

### The stack to learn

| Layer | What to use | Why |
| --- | --- | --- |
| Languages | Python first; R for Bioconductor; Bash; Nextflow DSL2 | Agents write and call code in these; Nextflow is the execution backbone for NGS |
| Model access | Frontier APIs (Anthropic, OpenAI) plus open-weight models served with vLLM or SGLang | Open weights matter for GDPR-bound human data that cannot leave your infrastructure |
| Agent frameworks | Claude Agent SDK, OpenAI Agents SDK, LangGraph, smolagents or PydanticAI | Learn one deeply; the concepts (tool loop, state, handoffs) transfer |
| Tool protocol | Model Context Protocol (MCP) | One standard way to expose pipelines, databases and files to any agent |
| Domain agents to study | [Biomni](https://github.com/snap-stanford/Biomni) (Apache 2.0, MCP support, \~11 GB data lake, its own RL-trained Biomni-R0 model); FutureHouse's BixBench agent | Read their tool registries and failure cases before building your own |
| Execution | Docker or Apptainer, nf-core modules, sandboxed Jupyter kernels | Agents must never run untested code on real data outside a sandbox |
| Knowledge access | NCBI E-utilities and Datasets, Ensembl REST, UniProt REST, Europe PMC; a vector store (FAISS or pgvector) | Retrieval with citations beats model recall for biology facts |
| Evaluation and tracing | BixBench, LAB-Bench, Biomni-Eval1; your own mock-data tests; tracing with OpenTelemetry-based tools or MLflow | You cannot improve an agent you cannot replay |

### Design rules that separate good agents from demos

1. **Wrap tools, not prompts.** Each tool is a tested function with typed inputs, such as `run_nfcore(pipeline, samplesheet, params)`. The agent chooses; the tool does the work reproducibly.
2. **Verify by execution.** Every analysis first runs on data with a known answer: a mock community, spike-ins, simulated reads or a held-out published result.
3. **Log provenance.** Record model name and version, prompts, tool versions, parameters and container hashes for every run.
4. **Gate judgement.** The agent proposes thresholds, normalisations and statistical tests; a human approves them before results are reported.
5. **Measure, then trust.** Keep a private benchmark of 20 to 50 tasks from your own work and re-run it on every model or prompt change.

### What agents can and cannot do today

They are good at configuring and debugging pipelines, converting metadata, retrieving and summarising literature, and running the same data many ways for sensitivity analysis. They are weak at long plans from raw data and at domain judgement: frontier agents still struggled to execute a specified plan reliably at study scale, with data size, analysis depth and domain expertise as the limits ([BixBench3](https://advances.edisonscientific.com/research/bixbench3-benchmarking-study-scale-computational-biology/)). Benchmarks themselves are imperfect: evaluators found flawed reference answers in BixBench ([Phylo](https://phylo.bio/blog/evaluating-ai-agents-in-biology)).

## 4. Skills that make you hard to replace

The durable value sits where three things meet: a deep biological domain, the ability to judge whether a computational result is true, and the engineering to make it reproducible. Anything that is only one of these is exposed.

### Which tasks automate first

| Task | Automation exposure by 2030 | Why |
| --- | --- | --- |
| Running standard pipelines (RNA-seq, variant calling, amplicon) | Very high | Well specified, containerised, checkable by execution |
| Writing glue code, plots, format conversion | Very high | Agents already do this well and errors show immediately |
| Literature summaries and methods drafting | High | Retrieval-based agents are strong; humans check citations |
| Parameter tuning on standard data | High | Search over settings is what agents and AutoML do best |
| Choosing the analysis design and statistics for a new question | Medium-low | Requires judgement about biology, confounders and data generation |
| Diagnosing why results look wrong (batch effects, contamination, leakage) | Low | Needs knowledge of how the wet lab and instrument actually behaved |
| Designing the experiment and the validation | Low | Couples biology, cost and statistics; outcome only known later |
| Accountability: signing off results for clinic, regulator, client | Very low | Legal and ethical responsibility stays with people |

**What this means for your current job.** Much of SLUBI's routine load sits in the top four rows: running nf-core pipelines, drop-in troubleshooting, glue code and methods drafting. That work will shrink. Your bottom four rows — consulting on design before sampling, reading QC failures as wet-lab problems, signing off results — will not. The safest move is to be the person who builds and verifies the agents that automate the top rows.

### The combination to build

| Pillar | What "deep enough" looks like | Where you are |
| --- | --- | --- |
| Biology | One domain where you can read a result and say "that cannot be right" | **Done:** fungal ecology, ITS methods, airborne eDNA, plant virology |
| Statistics and evaluation | Design of experiments, mixed models, multiple testing, calibration, data leakage, benchmark design | Mostly done; add ML leakage, calibration and benchmark design |
| Mathematics | Linear algebra, probability, optimisation at the level needed to read model papers critically | Refresh linear algebra and optimisation for deep learning |
| AI engineering | Fine-tune and serve a foundation model; build and evaluate an agent; profile GPU cost | **The gap.** Phases 1–3 |
| Research craft | Formulate a falsifiable question, write it up, get it reviewed | Done: 18 peer-reviewed papers, 6 first or sole author |
| Domain regulation and ethics | GDPR for genetic data, ethical review, clinical validation (IVDR), model provenance reporting | Partial: SRA/ENA/Zenodo stewardship; GDPR and ethics needed for SBH human-data work |

### Roles that are growing

- **AI evaluation scientist (bio).** Builds benchmarks and baselines; decides which model claims hold. Short supply, high demand. *Good fit: your statistics plus mock-community wet-lab background.*
- **Bio foundation-model engineer.** Pretrains, fine-tunes and serves sequence and cell models, mainly in AI labs and large pharma.
- **Agentic workflow engineer.** Turns pipelines into verified agent tools; sits between platform teams and scientists. *Best fit: nf-core plus teaching.*
- **AI lead in a research infrastructure** (SLUBI, NBIS, SciLifeLab). Brings verified agents and models to hundreds of research groups. *Natural next step from your current role.*
- **Lab-in-the-loop computational scientist.** Designs active-learning cycles between models and automated experiments.
- **Clinical and regulatory bioinformatician.** Validates AI tools for diagnostic use; signs off results. *Low fit today.*
- **Domain-specialist computational biologist.** Owns a biological question and uses AI as the instrument; the most robust long-term role. *Your eDNA biosurveillance line fits here.*

## 5. The 12-month roadmap

Plan for 6 to 8 hours a week, which stretches the plan to roughly 15–18 months alongside SLUBI and SBH, and do not move to the next phase until you pass its gate. Each phase ends in a public GitHub capstone; together they become the portfolio in section 7.

**Compute.** For SLU-side learning projects, apply for a NAISS GPU allocation (Alvis is the NAISS system built for AI work; check the current call). Do not use NAISS or SLUBI resources for SBH work: use the company's own cloud account. Every practice project below uses your own domain data instead of generic human examples.

### Months 1–3: Deep learning and transformer foundations

| Item | Content |
| --- | --- |
| Concepts | Backpropagation and optimisers; CNNs and dilated convolutions for sequence; attention and transformers; tokenisation; pretraining objectives (masked, autoregressive); fine-tuning, LoRA; regularisation, data leakage, train/validation/test splits by chromosome or homology |
| Code | PyTorch, PyTorch Lightning, Hugging Face Transformers and PEFT, Weights & Biases or MLflow, GPU basics on Google Colab, Kaggle or your HPC |
| Resources (free) | *Dive into Deep Learning* (d2l.ai); fast.ai Practical Deep Learning; Andrej Karpathy's *Neural Networks: Zero to Hero* (build a GPT); Stanford CS224N lectures; Simon Prince, *Understanding Deep Learning* (free PDF); Hugging Face LLM Course |
| Papers | Vaswani et al. 2017, *Attention Is All You Need*; Zhou & Troyanskaya 2015, DeepSEA; Hu et al. 2021, LoRA; Avsec et al. 2021, Enformer |
| Practice projects | Genus-level ITS classifier on UNITE (k-mer logistic regression, then a CNN) with a held-out-genus split; a character-level transformer trained on fungal ITS; LoRA fine-tune of a small DNA model on the same task |
| Outcome | You can implement, train and debug a transformer, and design a leakage-free genomic split |
| **Capstone** | **"From CNN to transformer"**: fungal ITS classification solved three ways (k-mer logistic regression, CNN, fine-tuned DNA LM) and compared with SINTAX, with attribution maps and a README; this becomes the seed of Project 1 |
| Gate | Your simple baseline is in the results table and you can explain why each model wins or loses |

### Months 4–6: Biological foundation models and generative AI

| Item | Content |
| --- | --- |
| Concepts | Protein, DNA and single-cell foundation models; embeddings vs zero-shot likelihood scoring; sequence-to-function models; diffusion and flow matching; guided generation; interpretability with sparse autoencoders; benchmark design and baselines |
| Code | ESM-2 via `fair-esm` or Hugging Face; Evo 2 (open weights); AlphaGenome API; MycoAI and dnabarcoder; eggNOG-mapper and Foldseek as annotation baselines; NVIDIA BioNeMo for fine-tuning at scale |
| Resources (free) | MIT *Deep Learning in Life Sciences* course materials; Hugging Face model cards and tutorials for ESM and Nucleotide Transformer; Stanford CS236 (deep generative models) lectures; Evo 2 and AlphaGenome example notebooks |
| Papers | Lin et al. 2023 (ESM-2, *Science*); Brixi et al. 2026 (Evo 2, *Nature*); Avsec et al. 2026 (AlphaGenome, *Nature*); Romeijn et al. 2024 (MycoAI); Martínez-Redondo et al. 2025 (FANTASIA, protein-LM annotation); Kedzierska et al. 2025 (zero-shot limits, *Genome Biology*); Patel et al. DART-Eval (NeurIPS 2024) |
| Practice projects | Annotate proteins from public environmental MAGs with ESM-2 embeddings plus nearest-neighbour GO transfer, against your eggNOG-mapper baseline; use Evo 2 embeddings to flag exons on one of your Earth BioGenome fungal assemblies and compare with your existing annotation; re-run MycoAI against SINTAX on your own published ITS datasets |
| Outcome | You can use, fine-tune and critically benchmark a foundation model on a real dataset |
| **Capstone** | **"Does the foundation model help?"**: a reproducible benchmark of two foundation models against two simple baselines on one task in your domain, with pre-registered metrics |
| Gate | Results reproduce from a single command in a container |

### Months 7–9: Agentic AI and autonomous bioinformatics

| Item | Content |
| --- | --- |
| Concepts | Tool-use loop (ReAct); planning and decomposition; memory and state; MCP; sandboxing; retrieval-augmented generation with citations; verification by execution; agent evaluation and tracing; cost and latency control |
| Code | One agent framework (Claude Agent SDK, OpenAI Agents SDK or LangGraph); MCP Python SDK; Nextflow and nf-core; Docker or Apptainer; FastAPI; pytest |
| Resources (free) | Anthropic, *Building effective agents* (2024 essay); Hugging Face Agents Course; MCP documentation and example servers; LangChain Academy (LangGraph); the Biomni repository and its tool registry |
| Papers | Yao et al. 2023 (ReAct); Huang et al. 2025 (Biomni); Mitchener et al. 2025 (BixBench); Zhou et al. 2025, *Streamline automated biomedical discoveries with agentic bioinformatics* (*Briefings in Bioinformatics*); Dip et al. 2026, LLM agents survey (*Briefings in Bioinformatics* bbag110) |
| Practice projects | MCP server exposing NCBI, Ensembl and UniProt lookups; an agent that configures and launches nf-core/ampliseq or nf-core/rnaseq from a plain-language request, using your SLUBI course exercises as test cases; a literature agent that returns only cited claims |
| Outcome | You can build an agent that runs a real pipeline, checks itself on known-answer data and logs full provenance |
| **Capstone** | **Verified pipeline agent** (Project 3 in section 7): runs an nf-core pipeline, validates against a mock or simulated dataset, and produces a methods section and provenance report |
| Gate | The agent passes your private 20-task benchmark at a measured rate, and you can show its three most common failures |

### Months 10–12: Research project and specialisation

Pick one track and go deep; breadth is already done.

| Track | Focus | Key papers to start from | Capstone |
| --- | --- | --- | --- |
| A. Foundation models | Domain-adapted pretraining for an under-served marker or organism | BarcodeBERT (Millan Arias et al. 2026); Evo 2; DART-Eval | Pretrain or continue-pretrain a model on your domain's sequences and beat a strong baseline |
| B. Agents | Verified agentic analysis for one data type | BixBench3 (2026); Biomni; Johri et al. 2026 (autonomous vs copilot agents) | An open, benchmarked agent with a published evaluation set |
| C. Environmental multi-omics and forecasting | Metagenome–metatranscriptome integration, or forecasting from airborne eDNA time series | Sullivan et al. 2025 (airborne eDNA, Nature Communications); MOFA+; compositional data analysis literature | Project 4 or 5 in section 7, written up as a paper |

**Recommended for you:** Track A first, because the ITS model builds directly on your PhD methods and has no direct competitor. Turn the phase-3 agent (Track B) into the second paper, and keep Track C as your long-term research line.

**Outcome:** a preprint-quality write-up, a public repository, and one talk or poster. **Gate:** someone outside your group reproduces one figure from your repository.

## 6. Research directions and career paths

The strongest directions combine high demand with a verification problem that AI cannot solve alone. Scores are my judgement on a 1–5 scale; rank is the sum of the five value criteria, with difficulty shown separately (5 = hardest).

| Rank | Direction | Significance | Career demand | Novelty | Industry relevance | Long-term potential | Value total (/25) | Difficulty |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Verified agentic bioinformatics and lab-in-the-loop systems | 4 | 5 | 5 | 5 | 5 | 24 | 3 |
| 2 | Regulatory and coding variant-effect prediction for clinical genomics | 5 | 5 | 3 | 5 | 5 | 23 | 4 |
| 3 | Virtual cells: perturbation-response prediction | 5 | 4 | 5 | 4 | 5 | 23 | 5 |
| 4 | Evaluation science: benchmarks and baselines for bio AI | 4 | 5 | 4 | 5 | 5 | 23 | 3 |
| 5 | Generative protein and sequence design (with biosecurity screening) | 5 | 4 | 4 | 5 | 4 | 22 | 5 |
| 6 | Spatial and multimodal omics integration (image + expression + sequence) | 4 | 4 | 4 | 4 | 5 | 21 | 4 |
| 7 | Interpretability of biological foundation models as a discovery tool | 4 | 3 | 5 | 3 | 5 | 20 | 4 |
| 8 | Causal genotype-to-phenotype modelling in biobanks | 5 | 3 | 4 | 4 | 4 | 20 | 5 |
| 9 | Microbial dark matter: reference-free metagenome and enzyme annotation | 4 | 3 | 4 | 4 | 4 | 19 | 3 |
| 10 | Foundation models for biodiversity and eDNA (fungi, plants, non-model taxa) | 4 | 2 | 5 | 2 | 4 | 17 | 3 |

**Re-ranked for your profile.** The generic ranking favours directions 2 and 3, but you have no human clinical-genetics or single-cell record, so they would mean starting over. Directions 9 and 10 score lowest on demand, but they are the least crowded and sit on your publication record. Your personal shortlist:

1. **Direction 10, extended to airborne eDNA biosurveillance:** forecasting fungal pathogen and pest arrivals from long eDNA time series. It builds on your 34-year archive work and has very little competition.
2. **Direction 1 applied to amplicon and metagenomics pipelines:** verified agents on nf-core/ampliseq and nf-core/mag, which you already run and teach.
3. **Direction 9:** protein-LM annotation of environmental MAGs and metatranscriptomes, where your binning and functional-profiling experience gives you the baselines.

Direction 4 (evaluation) runs through all three and is what makes them publishable and sellable.

### Career paths by sector

| Sector | Typical roles | What they hire for | Strongest portfolio signal | Fit for you |
| --- | --- | --- | --- | --- |
| Research infrastructure (SLUBI, NBIS, SciLifeLab, ELIXIR) | AI lead, senior bioinformatician, platform scientist | Breadth, teaching, reproducible pipelines that hundreds of groups can use | A verified agent or model in production use across many projects | **High:** the shortest step from your current role |
| Computational biology startups and consultancies | Founder, technical lead, consulting scientist | Trust, reproducibility, client communication, compliance | Verified pipelines and agents with provenance clients can audit | **High:** this is the SBH route |
| Academia | Postdoc, staff scientist, group leader in computational biology | A research question you own; publications; methods others adopt | A first-author method paper with a public, reproducible tool | Medium-high: needs 2–3 new first-author papers in the AI + eDNA line |
| Biotech (incl. agri- and environmental biotech) | Computational biologist, ML scientist, platform engineer | Breadth and shipping speed; comfort with messy data | An end-to-end project from raw data to decision, deployed | Medium: plant pathology and microbiome firms fit best |
| Pharma | Computational biology, target discovery, translational bioinformatics, clinical data science | Domain depth (oncology, immunology), regulatory awareness, multi-omics | Multi-omics integration with clinical endpoints and honest validation | Low today: no human clinical record |
| AI research labs | Research scientist or engineer, bio foundation models; evaluation | Strong ML engineering, scale, benchmark design | A trained or fine-tuned model with a rigorous benchmark | Low-medium: possible later via evaluation work |
| Clinical and public health | Clinical bioinformatician, genomic medicine scientist; also environmental and plant-health surveillance agencies | Validation, accreditation, accountability | A validated workflow with documented performance | Medium for biosurveillance agencies; low for clinical genetics |

## 7. Five portfolio projects

Each project takes 8 to 14 weeks at your pace, uses public or already-deposited data, and carries a simple baseline so the result means something. Projects 1 and 2 use foundation models, 3 is agentic, 4 is multi-omics, and 5 is your airborne eDNA research line. All five sit in fungal, microbial and environmental omics, where your record is.

### Project 1: An ITS-pretrained fungal barcode language model

| Item | Detail |
| --- | --- |
| Objective | Fill a gap your ITS review identified, building on your ITS library-protocol papers: no self-supervised barcode model exists for fungal ITS. Test whether domain pretraining beats generic DNA models and k-mer classifiers on novel taxa |
| Datasets | UNITE 10.0 and INSDC fungal ITS for pretraining; held-out-genus splits; public fungal mock communities plus your own published aspen and beech ITS datasets for evaluation |
| Stack | PyTorch, Hugging Face Transformers, a BarcodeBERT-style masked LM, single-nucleotide or k-mer tokenisation, Weights & Biases |
| Stages | 1. Curate and deduplicate; split by genus to prevent leakage. 2. Pretrain a small model (10–50M parameters). 3. Fine-tune for taxonomy. 4. Compare with SINTAX, dnabarcoder and MycoAI. 5. Analyse failure on unseen taxa |
| Metrics | Per-rank F1; calibration (expected calibration error); over-classification rate on taxa absent from training; sequences per second |
| Challenges | Identical ITS across species caps accuracy; noisy INSDC labels; GPU budget |
| Deliverables | Model weights on Hugging Face, benchmark code, a preprint on whether domain pretraining helps for ITS |

### Project 2: Protein language models for environmental dark matter

| Item | Detail |
| --- | --- |
| Objective | Measure how much protein-LM annotation adds beyond eggNOG-mapper for genes in environmental MAGs and metatranscriptomes, and how often it is right |
| Datasets | Public environmental MAGs and metatranscriptomes from ENA or MGnify, or your own deposited leaf-litter and airborne eDNA data; Swiss-Prot proteins held out below 30–40% identity as a truth set |
| Stack | ESM-2 or ESM C embeddings, embedding-similarity transfer in the style of [FANTASIA](https://doaj.org/article/291f74d607be4a1a9eaedefec6d5b585), eggNOG-mapper and Foldseek as baselines, nf-core/mag upstream |
| Stages | 1. Build MAGs or reuse deposited ones. 2. Annotate with eggNOG-mapper. 3. Annotate with protein-LM embeddings. 4. Validate on the held-out Swiss-Prot set. 5. Report what fraction of previously unannotated genes gains a reliable label |
| Metrics | Annotation coverage gain; precision and recall of GO and EC terms on the held-out set; calibration of similarity scores |
| Challenges | Plausible-looking false annotations; no ground truth for truly novel proteins; GPU time for millions of proteins |
| Deliverables | An nf-core-style module that adds protein-LM annotation to nf-core/mag outputs, plus a benchmark write-up |

### Project 3: A verified agent for nf-core pipelines

| Item | Detail |
| --- | --- |
| Objective | Build an agent that turns a plain-language request into a correct, reproducible nf-core/ampliseq or nf-core/mag run, and refuses to report results that fail verification |
| Datasets | nf-core test profiles; mock communities (bacterial and fungal) with known composition; simulated reads (e.g. InSilicoSeq) with planted variants |
| Stack | Claude Agent SDK or LangGraph, an MCP server wrapping Nextflow and reference databases, Apptainer, pytest, OpenTelemetry tracing |
| Stages | 1. Wrap 5–8 tools with typed inputs. 2. Add the known-answer verifier. 3. Build a 30-task benchmark from real requests. 4. Add a human approval gate for analysis choices. 5. Red-team with ambiguous and wrong requests |
| Metrics | Task success rate; mock-community precision and recall; rate of unsafe actions caught; cost and time per run; byte-identical reruns |
| Challenges | Long-running jobs and timeouts; agents silently accepting defaults; keeping the benchmark free of leakage into prompts |
| Deliverables | Open-source agent, the benchmark set, a provenance-report template, and a demo video |

### Project 4: Metagenome–metatranscriptome integration

| Item | Detail |
| --- | --- |
| Objective | Separate which community members are present from which are active, and test whether a deep integration model beats compositional baselines |
| Datasets | Paired metagenome and metatranscriptome studies from ENA (bioreactor, soil or leaf litter), processed with your nf-core/mag and nf-core/metatdenovo setup |
| Stack | nf-core/mag, nf-core/metatdenovo, CLR-transformed baselines, MOFA+, a multimodal VAE in PyTorch, R (vegan, phyloseq) |
| Stages | 1. Process both layers through nf-core. 2. Baseline: CLR, per-taxon expression-to-abundance ratios, PERMANOVA. 3. MOFA+. 4. Multimodal VAE. 5. Test on held-out samples and a second study |
| Metrics | Held-out reconstruction error; stability of factors across seeds; agreement with known activity markers; transfer to a second dataset |
| Challenges | Compositionality; small sample sizes; very different sequencing depth between layers |
| Deliverables | A reproducible Nextflow workflow, a new module for your multi-omics PhD course, and a methods paper |

### Project 5: Airborne eDNA forecasting for plant-pathogen early warning

| Item | Detail |
| --- | --- |
| Objective | Forecast the seasonal arrival and abundance of selected fungal pathogens from airborne eDNA and weather, and find how many weeks ahead a warning stays useful |
| Datasets | Airborne eDNA time series from the SweBITS archive behind Sullivan et al. 2025 (check deposition and access terms); SMHI open weather data; land-use records |
| Stack | R (mgcv GAMs, lme4); Python gradient boosting; a small temporal deep model in PyTorch; compositional transforms |
| Stages | 1. Choose target taxa and define outbreak onset. 2. Baselines: seasonal climatology and a GAM. 3. Gradient boosting with lagged weather. 4. Temporal deep model. 5. Rolling-origin backtest by year |
| Metrics | Skill versus seasonal climatology; onset-detection AUC at 1, 2 and 4 weeks' lead time; calibration of predicted probabilities |
| Challenges | Read counts are not abundances; protocol changes across 34 years; non-stationary climate; few outbreak events to learn from |
| Deliverables | A forecasting paper, an open model, and a prototype early-warning dashboard for plant-health agencies |

## 8. Final strategic recommendation

**What would I learn immediately after ML?** Transformers, by building one from scratch in PyTorch, then fine-tuning a small DNA model on fungal ITS classification with SINTAX beside it as the baseline. That single project teaches deep learning, LLM mechanics and evaluation at once.

**Deep learning, LLMs, generative AI or agentic AI first?** In that order, but quickly: deep learning and transformer internals (3 months), then biological LLMs, then agents. Generative AI is optional unless you move into design. Agents built without understanding the models underneath produce fluent, unverifiable results.

**AI engineer with biology, or computational biologist specialising in AI?** The computational biologist specialising in AI. AI engineering skills commoditise as tools improve; owning a biological question and knowing when a result is wrong does not. Aim for 60% biology-and-statistics depth, 40% AI engineering, and be good enough at the engineering to ship.

**For you specifically:** you are already the computational biologist. Add enough AI engineering to become the person, at SLUBI and in SBH, who decides which AI tools can be trusted on environmental and plant omics data.

**The three strongest long-term technologies:**

1. **Verified agentic systems** coupled to pipelines and, later, automated labs. Demand is rising fastest and trust is the bottleneck.
2. **Sequence-to-function and variant-effect models**, the hybrid of self-supervised and functional-genomics supervision. They have the clearest path into clinical and industrial use.
3. **Perturbation models (virtual cells)**. Unproven today, but the largest payoff if they generalise, with public challenges to prove it.

For your profile, swap number 3 for **forecasting from long eDNA time series**: the same payoff logic, on your own data, with far less competition.

**What to avoid spending too much time on:**

- Prompt-engineering tricks and framework-of-the-month tutorials; they age in months.
- Training very large models from scratch without a cluster or a specific scientific question.
- Collecting certificates instead of shipping projects.
- AGI and ASI speculation beyond a working awareness.
- Deep reinforcement learning theory, unless you move into protein design or agent training.
- Re-implementing tools that already exist (aligners, variant callers) rather than evaluating and integrating them.

For you, add one more: human clinical genetics and single-cell foundation models. Both are large, crowded fields far from your record; follow them, but do not build your plan on them.

**How to prepare for capabilities that do not exist yet:**

- **Invest in what compounds:** mathematics, statistics, biology and experimental design outlast every model generation.
- **Become the person who evaluates.** Every new capability needs someone who can design the test that shows whether it works on real biology.
- **Own data and questions, not tools.** Proprietary or well-curated datasets and hard questions keep value when tools become free.
- **Build modular systems.** Wrap models behind clean interfaces so you can swap in next year's model in a day.
- **Run a quarterly review.** Re-benchmark your workflows against the newest models every three months; adopt what wins on your data, ignore what wins only on press releases.

## Sources and further reading

Status claims in sections 2, 3 and 5 rest on the sources below, checked in October 2026. Course and paper names in section 5 are standard references; confirm current editions before starting.

**Models and benchmarks**

- [Evo 2 repository and Nature paper](https://github.com/Chunde/evo2) — Brixi et al. 2026
- [AlphaGenome, Nature 2026](https://pubmed.ncbi.nlm.nih.gov/41606153/) — Avsec et al.
- [DART-Eval benchmark of DNA language models](https://arxiv.org/abs/2412.05430) — Patel et al., NeurIPS 2024
- [Zero-shot limits of single-cell foundation models](https://ora.ox.ac.uk/objects/uuid:014a1035-7f2a-4c31-a680-6809eeb575a3) — Kedzierska et al., Genome Biology 2025
- [VCBench: multi-dimensional benchmark for single-cell foundation models](https://www.biorxiv.org/content/10.64898/2026.06.18.733146.full.pdf) — bioRxiv 2026
- [Arc Virtual Cell Challenge 2026](https://runtimewire.com/article/arc-institute-2026-virtual-cell-challenge-zero-shot)

**Agents**

- [Biomni repository](https://github.com/snap-stanford/Biomni) — Stanford SNAP, Apache 2.0
- [BixBench paper](https://arxiv.org/abs/2503.00096v1) — Mitchener et al. 2025
- [Evaluating AI agents in biology (BixBench results, Feb 2026)](https://phylo.bio/blog/evaluating-ai-agents-in-biology) — Phylo
- [BixBench3: study-scale computational biology](https://advances.edisonscientific.com/research/bixbench3-benchmarking-study-scale-computational-biology/) — Edison Scientific, Aug 2026
- [LLM agents across genomics, proteomics and biomedicine](https://pubmed.ncbi.nlm.nih.gov/41883029/) — Dip et al., Briefings in Bioinformatics 2026

**AI drug discovery**

- [Insilico: rentosertib enters Phase III](https://insilico.com/news/0x2bab4j81-insilico-medicine-earns-second-consecuti?amp=true) — Aug 2026
- [AI-discovered drugs in clinical trials, 2026 survey](https://intuitionlabs.ai/articles/ai-discovered-drugs-clinical-trials-2026) — IntuitionLabs

**Your record and domain sources**

- [Abu Bakar Siddique — CV, September 2026](https://abu85.github.io/abu-bakar-siddique/assets/html/Abu_Bakar_Siddique_CV_2026-09-01.html)
- [FANTASIA: protein language models for the dark proteome](https://doaj.org/article/291f74d607be4a1a9eaedefec6d5b585) — Martínez-Redondo et al., Communications Biology 2025
- [Airborne eDNA captures three decades of ecosystem biodiversity](https://doi.org/10.1038/s41467-025-67676-7) — Sullivan et al., Nature Communications 2025

**Free learning resources named in section 5:** Dive into Deep Learning (d2l.ai); fast.ai Practical Deep Learning; Karpathy, Neural Networks: Zero to Hero; Stanford CS224N and CS236 lectures; Prince, Understanding Deep Learning; Hugging Face LLM and Agents courses; MIT Deep Learning in Life Sciences; Anthropic, Building effective agents; Model Context Protocol documentation; LangChain Academy.
