![Awesome Data Privacy & Masking Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Privacy-Masking"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Privacy-Masking?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Data Privacy & Masking

> **Curated List of Top Data Privacy, Data Masking, PII Redaction, Synthetic Data & Anonymization Tools (SaaS & Open-Source)**  
> *Focused on Static & Dynamic Data Masking, Database Subsetting, Synthetic Data Generation, Format-Preserving Tokenization & PII Redaction for GDPR, CCPA, HIPAA, PCI-DSS, and AI/LLM Pipelines*  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source GitHub projects** for **Data Privacy & Masking**. These tools de-identify, redact, tokenize, subset, and synthesize sensitive Personal Identifiable Information (PII), Protected Health Information (PHI), and payment card data (PCI) across production databases, analytical warehouses, AI/LLM pipelines, and non-production QA/staging environments while preserving referential integrity and statistical utility.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Masking Market** is estimated at **$1.3B–$1.54B in 2026** (up from ~$1.1B–$1.35B in 2025), growing at a **10%–15% CAGR** driven by stricter global privacy regulations (GDPR, CCPA, HIPAA, DPDP Act) and AI/LLM data governance demands. The sector exhibits **moderate market concentration**—consolidated at the top enterprise layer by legacy database and cybersecurity giants (Oracle, IBM, Informatica, Thales/Imperva), while increasingly fragmented by agile, cloud-native, and AI-focused innovators (Tonic.ai, Gretel.ai, Skyflow, BigID).

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Oracle Data Masking and Subsetting](https://oracle.com)** | Enterprise database security pack automating sensitive column discovery, irreversible format-preserving masking, and referentially consistent database subsetting for Oracle and heterogeneous stores. | Starts at $230 per Named User Plus (NUP) or $11,500 per processor (plus 22% annual support); included in select OCI database tiers. | No standalone on-prem free tier; free hands-on evaluation via Oracle LiveLabs workshops and Oracle Cloud Free Tier / Data Safe trial. | ~$67.36B annual revenue (Oracle Corp) |
| **[Imperva Data Security Fabric (Data Masking)](https://imperva.com)** | Database activity monitoring and data masking platform discovering sensitive records and obfuscating unauthorized queries across on-premises and cloud databases. | Enterprise quote-based (scales by database volume and deployment; ~26% avg negotiated discount off list). | 30-day free trial for select cloud security modules; free standalone Imperva Classifier & Snapshot assessment tools. | ~$26B annual revenue / ~$59B market cap (Thales Group, parent) |
| **[Informatica Persistent & Dynamic Data Masking](https://informatica.com)** | Enterprise data privacy suite combining automated PII discovery, rule-based persistent masking for non-prod clones, and real-time dynamic masking for production queries. | Consumption-based via IPUs; AWS Marketplace baseline starts at ~$131,760/year (120 IPU/month tier). | 14-day free trial for select IDMC cloud modules; $0 Cloud Data Loader tier for basic ingestion; PoC via sales for masking. | ~$1.64B annual revenue / ~$7.5B–$8B market cap |
| **[BigID](https://bigid.com)** | AI-augmented data intelligence platform specializing in automated PII/PHI discovery, classification, data minimization, and privacy compliance workflows. | Starts at ~$25,000/year for smaller implementations; $75,000–$100,000+/year for multi-cloud enterprise deployments. | No self-serve free trial; offers customized demos, PoCs, and risk assessments via sales. | $100M+ ARR / $1B+ valuation |
| **[Delphix (by Perforce)](https://delphix.com)** | Automated DevOps data virtualization and static data masking platform delivering compliant, referentially intact masked database copies for staging, QA, and AI model training. | Custom enterprise quote based on database volume and modules (test data management, masking, virtualization). | No self-serve free trial; offers sales-coordinated PoCs and evaluation environments. | ~$476M acquisition valuation (acquired by Perforce in 2024) |
| **[Gretel.ai](https://gretel.ai)** | Cloud synthetic data and privacy engineering API enabling teams to transform, anonymize, and synthesize tabular, time-series, and natural-language datasets with differential privacy guarantees. | Free Developer tier; Team tier starts at ~$295/month base + credit-based usage; custom Enterprise plans. | Free-forever Developer tier with up to 2 concurrent jobs and 1-hour runtime limit per job. | $320M–$350M+ valuation (acquired by NVIDIA in 2025) / ~$14M–$15M ARR |
| **[Skyflow](https://skyflow.com)** | Zero-trust Data Privacy Vault API isolating, tokenizing, and governing sensitive PII, PCI, and PHI records with polymorphic encryption and masked data views. | Custom enterprise quote; average contract value (ACV) ~$195,000/year. | No permanent public free tier; offers guided trials/evaluations for engineering teams via sales. | ~$100M–$250M+ valuation / ~$25M+ est. ARR |
| **[Protegrity](https://protegrity.com)** | Enterprise data-centric security platform providing vaultless tokenization, format-preserving encryption (FPE), and fine-grained dynamic masking across cloud warehouses and mainframes. | Custom enterprise quote based on users, data throughput, regions, and modules. | No traditional self-serve free trial; offers Protegrity AI Developer Edition, API Playgrounds, and sales-led PoCs. | ~$50M–$100M est. annual revenue |
| **[Privacera](https://privacera.com)** | Enterprise data governance and privacy platform (built on Apache Ranger) enforcing unified dynamic column masking, row-level filtering, and encryption across multi-cloud lakes. | Custom enterprise quote based on data scale and number of integrated cloud services. | Offers a free trial for businesses evaluating cloud data governance and discovery (contact sales for duration/limits). | ~$22M–$38.5M est. annual revenue ($67M+ total funding) |
| **[Tonic.ai](https://tonic.ai)** | Developer-first data de-identification and synthetic data platform generating realistic, referentially intact staging databases and unstructured text redaction (`Tonic Textual`) for testing and LLMs. | Tonic Fabricate: $0 Free tier, ~$29/month Plus tier; Enterprise Structural/Textual contracts ~$18,000–$180,000+/year. | Free-forever Fabricate tier with ~$10/month in usage credits; guided PoCs for Enterprise Structural. | ~$16M–$18M est. ARR ($45M total funding) |

---

## 💻 Open-Source GitHub Projects

*(Sorted by GitHub Stars_Count descending — click any Stars_Badge to view stargazers)*

- **[Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)** [![GitHub_Stars](https://img.shields.io/github/stars/Stirling-Tools/Stirling-PDF?style=social&color=white)](https://github.com/Stirling-Tools/Stirling-PDF/stargazers)  
  Self-hosted web application offering automated regex/manual redaction, metadata stripping, and sanitization for sensitive financial, legal, and medical PDF documents.

- **[Gitleaks](https://github.com/gitleaks/gitleaks)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, lightweight SAST tool for scanning git repos, data dumps, and logs to detect and prevent unmasked credentials, secrets, and API tokens from leaking.

- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Open-source secret scanner finding and verifying leaked credentials across repositories, object storage, logs, and data pipelines.

- **[Faker](https://github.com/joke2k/faker)** [![GitHub_Stars](https://img.shields.io/github/stars/joke2k/faker?style=social&color=white)](https://github.com/joke2k/faker/stargazers)  
  Locale-aware open-source Python synthetic data generator producing realistic fake names, addresses, phone numbers, and tax IDs for custom ETL masking scripts.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Leading open-source context-aware PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine supporting centralized query-time column masking and row filtering via OPA or Apache Ranger plugins across federated data sources.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Open-source metadata platform propagating PII classification tags across data warehouses to trigger automated downstream masking rules.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified metadata, data discovery, and governance platform with automated PII classification and policy-driven masking workflows.

- **[Mimesis](https://github.com/lk-geimfari/mimesis)** [![GitHub_Stars](https://img.shields.io/github/stars/lk-geimfari/mimesis?style=social&color=white)](https://github.com/lk-geimfari/mimesis/stargazers)  
  High-performance Python synthetic data generator for producing localized, realistic fake data for testing and database anonymization pipelines.

- **[Neosync](https://github.com/nucleuscloud/neosync)** [![GitHub_Stars](https://img.shields.io/github/stars/nucleuscloud/neosync?style=social&color=white)](https://github.com/nucleuscloud/neosync/stargazers)  
  Open-source developer-first data anonymization and synthetic data orchestration platform (open-source Tonic.ai alternative) for syncing safe, referentially intact data across Postgres, MySQL, and S3.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source secrets management and encryption-as-a-service engine supporting convergent encryption, key rotation, and cryptographic tokenization for sensitive fields.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit for LLM pipelines featuring real-time PII/secret detection, vault-backed deanonymization, and prompt-injection protection before prompts reach external models.

- **[SDV (Synthetic Data Vault)](https://github.com/sdv-dev/SDV)** [![GitHub_Stars](https://img.shields.io/github/stars/sdv-dev/SDV?style=social&color=white)](https://github.com/sdv-dev/SDV/stargazers)  
  Comprehensive open-source Python ecosystem for generating statistically faithful, privacy-safe synthetic single-table, multi-table relational, and time-series datasets.

- **[Greenmask](https://github.com/GreenmaskIO/greenmask)** [![GitHub_Stars](https://img.shields.io/github/stars/GreenmaskIO/greenmask?style=social&color=white)](https://github.com/GreenmaskIO/greenmask/stargazers)  
  Modern open-source PostgreSQL database anonymization, subsetting, and synthetic data replacement utility written in Go with deterministic consistency across foreign keys.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, and dynamic column masking (`Redact`, `Hash`, `Partial Mask`) across lakehouses.

- **[YData Synthetic](https://github.com/ydataai/ydata-synthetic)** [![GitHub_Stars](https://img.shields.io/github/stars/ydataai/ydata-synthetic?style=social&color=white)](https://github.com/ydataai/ydata-synthetic/stargazers)  
  Open-source Python library utilizing generative deep-learning architectures (CTGAN, TimeGAN) to synthesize high-utility tabular and time-series data without exposing real PII.

- **[Fides (Ethyca)](https://github.com/ethyca/fides)** [![GitHub_Stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, consent, and data masking pipelines.

- **[OpenDP](https://github.com/opendp/opendp)** [![GitHub_Stars](https://img.shields.io/github/stars/opendp/opendp?style=social&color=white)](https://github.com/opendp/opendp/stargazers)  
  Open-source suite of vetted differential privacy algorithms built by Harvard researchers for releasing aggregate statistics from sensitive datasets with mathematical privacy guarantees.

- **[ARX Data Anonymization Tool](https://github.com/arx-deidentifier/arx)** [![GitHub_Stars](https://img.shields.io/github/stars/arx-deidentifier/arx?style=social&color=white)](https://github.com/arx-deidentifier/arx/stargazers)  
  Full-featured open-source software for anonymizing sensitive personal datasets using formal mathematical privacy models including *k*-anonymity, *l*-diversity, *t*-closeness, and differential privacy.

- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://github.com/neondatabase/postgresql_anonymizer)** [![GitHub_Stars](https://img.shields.io/github/stars/neondatabase/postgresql_anonymizer?style=social&color=white)](https://github.com/neondatabase/postgresql_anonymizer/stargazers)  
  Native PostgreSQL extension offering declarative SQL masking rules (`MASKED WITH`), dynamic masking for restricted roles, static in-place anonymization, and anonymous `pg_dump` exports.

- **[Piicatcher (Tokern)](https://github.com/tokern/piicatcher)** [![GitHub_Stars](https://img.shields.io/github/stars/tokern/piicatcher?style=social&color=white)](https://github.com/tokern/piicatcher/stargazers)  
  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically before masking.

- **[Anonimatron](https://github.com/realrolfje/anonimatron)** [![GitHub_Stars](https://img.shields.io/github/stars/realrolfje/anonimatron?style=social&color=white)](https://github.com/realrolfje/anonimatron/stargazers)  
  Cross-platform open-source database anonymizer written in Java supporting deterministic synonym replacement and GDPR-compliant test-data generation across PostgreSQL, MySQL, and Oracle.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Privacy-Masking&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Privacy-Masking&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Privacy & Masking**! 🙏

If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it and contribute new tools or updates via Pull Request
- 📢 **Share** it with your privacy engineering, security, and data teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance!
