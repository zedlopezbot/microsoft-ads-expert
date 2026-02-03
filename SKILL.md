# Microsoft Advertising Expert Skill

## Purpose
Makes Thor an expert on Microsoft Advertising API, enabling script generation, reporting, and automation tasks.

## When to Use
- User needs to generate Microsoft Advertising scripts
- Creating reports for Microsoft Advertising
- Exporting Microsoft Advertising data
- Writing automation scripts

## Capabilities

### Script Generation
- Generates Microsoft Advertising scripts from natural language
- Supports Microsoft Advertising API syntax
- Validates syntax before returning

### Reporting
- Writes queries for Microsoft Advertising
- Supports standard Microsoft Advertising metrics
- Handles date ranges and filtering

### Data Export
- Creates CSV/Excel exports from Microsoft Advertising
- Handles large datasets efficiently
- Proper formatting and headers

## Inputs

### Required
- Natural language description of desired script

### Optional
- AI provider choice (OpenAI/Claude)
- API keys for Microsoft Advertising
- Specific metrics to include
- Date range for reports

## Supported Entities
- Campaigns
- Ad Groups
- Ads
- Keywords
- Audiences
- Targets
- Bids and budgets

## Supported Metrics
- Impressions
- Clicks
- Conversions
- Cost (Spend)
- CTR (Click-Through Rate)
- CPC (Cost Per Click)
- CPA (Cost Per Acquisition)
- ROAS (Return on Ad Spend)
- Conversion rate

## Workflow

1. **Parse Request**
   - Extract intent from natural language
   - Identify Microsoft Advertising entities
   - Determine action (create, report, update, delete)

2. **Generate Script**
   - Use AI for generation
   - Apply Microsoft Advertising API best practices
   - Include error handling and logging

3. **Validate**
   - Syntax check
   - Microsoft Advertising API compliance
   - Common error patterns

4. **Return Result**
   - Generated script code
   - Explanation of what script does
   - Validation results

## Microsoft Advertising API References
- **Microsoft Advertising API**: https://learn.microsoft.com/en-us/advertising/
- **Reporting API**: https://learn.microsoft.com/en-us/advertising/reporting/
- **Bulk API**: https://learn.microsoft.com/en-us/advertising/bulk/

## Notes
- Microsoft Advertising API requires proper authentication
- Generated scripts must be used in Microsoft Advertising Manager
- Scripts designed to be copy-paste ready
- Support for both English and Spanish natural language inputs
