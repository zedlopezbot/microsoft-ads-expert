# Microsoft Advertising Expert Skill

Makes Thor an expert on Microsoft Advertising API, enabling script generation, reporting, and automation using natural language.

## 🚀 Capabilities

### Script Generation
- **Microsoft Advertising Scripts** from natural language
- **AI Providers**: OpenAI GPT-4 and Anthropic Claude
- **Validation**: Syntax checking
- **Complex scenarios**: Nested loops, error handling, logging

### Reporting
- Generate performance reports
- Campaign and ad group metrics
- Keyword performance insights
- Conversion tracking data
- Time-based analytics

### Campaign Management
- Create, pause, enable, delete campaigns
- Bid adjustments and optimization
- Budget management
- Ad copy and creative management
- Keyword management (positive/negative)

### Automation Rules
- Performance-based bid adjustments
- Automatic campaign pausing
- Budget pacing alerts
- ROAS optimization
- Keyword bid automation

## 📝 Usage

### Generate Script with AI
```
"Generate a Microsoft Advertising script that pauses all campaigns
with less than 100 impressions in the last 7 days"
```

### Performance Report
```
"Create a performance report for all campaigns with clicks,
impressions, and conversions from the last 30 days"
```

### Bid Optimization
```
"Generate an automation script that increases bids by 25%
for keywords with a click-through rate above 4%"
```

### Keyword Management
```
"Create a script to add negative keywords to all campaigns
based on keywords with zero conversions and more than 500 impressions"
```

## 🎯 Supported Entities

- **Campaigns** (Search, Shopping, Audience)
- **Ad Groups**
- **Ads** (Expanded Text, Responsive Search, Dynamic)
- **Keywords** (Positive, Negative, Broad, Phrase, Exact)
- **Audiences** (Remarketing, In-Market, Custom)
- **Targeting** (Demographics, Location, Device)
- **Bids** (Manual, Enhanced CPC, Maximize Clicks)
- **Budgets** (Daily, Monthly, Shared)
- **Ad Extensions** (Sitelinks, Callouts, Structured Snippets)

## 📊 Supported Metrics

- **Engagement**: Impressions, Clicks, CTR, Engagement Rate
- **Cost Metrics**: Cost, CPC, CPM, Average CPC
- **Conversions**: Conversions, Cost Per Conversion, Conversion Rate
- **Revenue & ROI**: Revenue, ROAS, Average Order Value
- **Quality Metrics**: Quality Score, Expected CTR, Ad Relevance
- **Attribution**: First Click, Last Click, View-Through

## 🔄 Workflow

1. **Parse Request**
   - Extract intent from natural language
   - Identify entities (campaigns, keywords, ads)
   - Determine action (create, report, update, delete)

2. **Generate Script**
   - Use AI (OpenAI/Claude) for generation
   - Apply Microsoft Advertising API best practices
   - Include error handling and logging
   - Add comments for complex logic

3. **Validate**
   - Syntax checking
   - API compatibility
   - Common error patterns
   - Return validation status

4. **Return Result**
   - Generated script code
   - Explanation of what the script does
   - Validation results
   - Usage instructions

## ✅ Validation

### Syntax Checks
- Proper function structure
- Correct API usage (Microsoft Advertising API)
- Logging calls for debugging
- Error handling with try/catch
- Iterator patterns (.hasNext(), .next())

### API Compatibility
- Uses Microsoft Advertising API syntax
- Check for deprecated APIs
- Supported operations for latest API version

### Common Errors
- Missing function definition
- Undefined variables
- Empty logging calls
- Incorrect iterator usage
- Missing return statements

## 🔗 API References

- **Microsoft Advertising API**: https://learn.microsoft.com/en-us/advertising/guides/
- **Bulk Service**: https://learn.microsoft.com/en-us/advertising/bulk-service/
- **Reporting Service**: https://learn.microsoft.com/en-us/advertising/reporting-service/
- **Campaign Management**: https://learn.microsoft.com/en-us/advertising/campaign-management-service/

## 📝 Microsoft Advertising

The generated scripts are ready for:
https://about.ads.microsoft.com/

Paste directly into the bulk operations or use via Microsoft's automation tools.

## 🔐 Notes

- AI generation requires API keys (OpenAI or Claude)
- Generated scripts don't execute automatically - user must paste and run
- Scripts are designed to be copy-paste ready
- Error handling and logging included by default
- Natural language support for English and Spanish
- Microsoft Advertising API: Latest stable version

## 🛠️ Architecture

```
skills/microsoft-ads-expert/
├── SKILL.md                    # Skill documentation
```

## 🚀 Usage Examples

### Example 1: Performance Report
```
"Generate a script that creates a performance report
for all campaigns with metrics for impressions,
clicks, and conversions from the last 30 days"
```

### Example 2: Bid Optimization
```
"Create a script that increases bids by 20% for keywords
with a CTR above 3% and ROAS above 4"
```

### Example 3: Negative Keyword Automation
```
"Generate a script that adds negative keywords to campaigns
for keywords with zero conversions and more than 300 impressions"
```

### Example 4: Budget Alert
```
"Create a script that alerts when campaigns have spent
90% of their daily budget before 6 PM"
```

## 📄 License

Generated with ⚡ by Thor & Paco

## 🤝 Contributions

This skill uses AI generative to create unique scripts according to user needs,
not fixed templates. Each script is different and personalized.
