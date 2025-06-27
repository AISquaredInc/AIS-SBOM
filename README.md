# AI Squared Platform - Software Bill of Materials (SBOM)

## Overview
This repository contains the Software Bill of Materials (SBOM) for the AI Squared platform (Multiwoven Enterprise Edition).

## Contents

### 1. `sbom-complete-v0.57.0.json`
- **Format**: CycloneDX JSON
- **Generated with**: Syft
- **Contains**: Complete dependency inventory for the entire platform
- **Total Components**: 21,329 (including all transitive dependencies)

### 2. `sbom-report.md`
- Summary report of the SBOM generation
- Component breakdown by module (Server, UI, Integrations)
- Direct vs. transitive dependency counts

### 3. `SBOM-Guidelines.md`
- Official SBOM distribution and usage guidelines
- Versioning policies
- Retention requirements
- Stakeholder distribution protocols

## Quick Stats
- **Total Components**: 21,329 (including all transitive dependencies)
- **Direct Dependencies**:
  - Server (Rails): 61 gems in Gemfile
  - UI (React): 96 production + 51 dev dependencies in package.json
  - Integrations: Ruby gem with its own dependency tree
- **Note**: Total includes shared dependencies, so individual component counts don't sum to the total

## 🔄 Maintenance Instructions for DevOps/Maintainers

### When to Update SBOM
Generate a new SBOM when:
- **Major/Minor releases** (e.g., v0.58.0, v0.59.0)
- **Security patches** that update dependencies (e.g., v0.57.1)
- **Significant dependency changes** in Gemfile or package.json

### Step-by-Step Update Process

1. **Install Syft** (if not already installed):
   ```bash
   # macOS
   brew install syft
   
   # Linux/Windows
   curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin
   ```

2. **Generate New SBOM**:
   ```bash
   # Navigate to the multiwoven-ee project root
   cd /path/to/multiwoven-ee
   
   # Generate SBOM with syft
   syft dir:. -o cyclonedx-json > sbom-complete-temp.json
   
   # Note: You'll see a warning about "no explicit name and version" - this is normal
   ```

3. **Prepare SBOM Files**:
   ```bash
   # Get the current version from release notes or git tags
   VERSION=$(git describe --tags --abbrev=0)  # e.g., v0.58.0
   
   # Copy to sbom repository with version
   cp sbom-complete-temp.json ../sbom/sbom-complete-${VERSION}.json
   
   # Clean up temp file
   rm sbom-complete-temp.json
   ```

4. **Update Report**:
   ```bash
   cd ../sbom
   
   # Create/Update the report
   echo "SBOM Generation Report for Multiwoven EE" > sbom-report.md
   echo "========================================" >> sbom-report.md
   echo "" >> sbom-report.md
   echo "Generated: $(date)" >> sbom-report.md
   echo "Tool: syft (CycloneDX JSON format)" >> sbom-report.md
   echo "Version: ${VERSION}" >> sbom-report.md
   echo "" >> sbom-report.md
   echo "## Component Statistics" >> sbom-report.md
   echo "Total components: $(grep -o '"name"' sbom-complete-${VERSION}.json | wc -l)" >> sbom-report.md
   ```

5. **Update README** (this file):
   - Update version references
   - Update statistics if significantly changed
   - Update generation date

6. **Commit and Tag**:
   ```bash
   git add .
   git commit -m "Update SBOM for version ${VERSION}"
   git tag ${VERSION}
   git push origin main --tags
   ```

### Automation (Recommended)
Consider adding this to your CI/CD pipeline:
```yaml
# Example GitHub Action
name: Generate SBOM
on:
  push:
    tags:
      - 'v*'
jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: anchore/sbom-action@v0
        with:
          path: ./
          format: cyclonedx-json
```

### Retention Policy
- Keep all SBOM files for minimum 24 months
- Archive older SBOMs to cold storage after 24 months
- Never delete SBOMs that are referenced in customer contracts

## Usage
1. For **vulnerability scanning**: Use `sbom-complete-v[VERSION].json` with your scanning tools
2. For **license compliance**: Import into your compliance management system
3. For **transparency reports**: Share this entire folder with stakeholders

## Distribution
Per the guidelines in `SBOM-Guidelines.md`:
- Store in secure, access-controlled locations
- Share via traceable methods with expiration controls
- Retain for minimum 24 months

## Support
For questions about this SBOM, please contact the security or compliance team.

---
*Last Updated: June 17, 2025*