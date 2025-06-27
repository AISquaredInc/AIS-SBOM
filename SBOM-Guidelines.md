Introduction 

This document presents the Software Bill of Materials (SBOM) for AI Squared platform. The SBOM provides a complete inventory of the libraries, third-party components, and system packages used in the software. This ensures transparency, security, and compliance throughout the software lifecycle. 

 

SBOM Format Used – CycloneDX 

The SBOM provided here is in the CycloneDX format — a modern, lightweight, and industry-adopted standard created by OWASP. 

Why CycloneDX: 

Widely supported and machine-readable 

Supports JSON and XML formats 

Integrates with vulnerability scanners and compliance tools 

 https://cyclonedx.org 

 

Tool Used – Syft 

The SBOM was generated using Syft, a CLI tool maintained by Anchore that supports multiple programming languages and SBOM formats. 

Command used: 

syft dir:. -o cyclonedx-json > sbom.json 
 

Tool Reference: 
 https://github.com/anchore/syft 

Distribution and Usage Guidelines 

The following outlines the standardized process and policies for distributing the Software Bill of Materials (SBOM) for this application platform. 

Distribution Protocol 

The SBOM must be generated in CycloneDX JSON format (sbom.json) using the approved tooling (syft). 

The generated SBOM file shall be uploaded and stored in a secure, access-controlled location.  

Approved distribution channels include: 

AWS S3 (private buckets) 

Google Drive or equivalent (restricted access) 

Internal documentation portals or compliance systems 

For external parties (e.g., enterprise customers, audit partners), the SBOM must be shared through a traceable, access-logged method with explicit expiration or download control (e.g., signed URLs, expiring access links). 

 

intended Audience 

The SBOM shall be made available upon request or during onboarding/review cycles to the following stakeholder groups: 

Stakeholder 

Purpose 

Security Teams 

Automated scanning for known vulnerabilities (CVEs) 

Compliance Teams 

License audits and open-source policy enforcement 

Customers 

Fulfillment of software transparency and due diligence 

Sales/Product 

Documentation of secure and compliant software supply chain 

 

Accompanying Documentation 

The SBOM file may be paired with this document (SBOM Report) in .docx or .pdf format for non-technical recipients. 

Additional metadata (e.g., generation timestamp, application version, Git commit hash) should be recorded and optionally appended to the SBOM file or referenced in the accompanying documentation. 

Versioning and Lifecycle 

A new SBOM must be generated for every major and minor application release (e.g., v2.3.0, v2.4.0). 

In the event of a security patch or critical dependency update, a new SBOM must be created even for a patch version (e.g., v2.3.1). 

The SBOM filename should follow semantic version tagging convention: 

 

sbom-v<major>.<minor>.<patch>.json 
 

Example: sbom-v2.4.0.json 

All SBOMs must be retained for historical traceability for a minimum of 24 months from the release date or as dictated by customer/regulatory contract terms. 

 

 
