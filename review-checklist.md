# Comprehensive Tableau Dashboard Review Checklist

## 📊 **1. Data Quality & Accuracy**

### Data Source
- [ ] Data sources are properly connected and refresh successfully
- [ ] Data extracts are optimized and scheduled appropriately
- [ ] Data source filters are correctly applied
- [ ] Live vs. Extract connection choice is justified
- [ ] Data source credentials are properly configured
- [ ] Data blending/relationships are logically correct
- [ ] Custom SQL queries are optimized and validated

### Data Validation
- [ ] All calculations produce expected results
- [ ] Aggregations are mathematically correct
- [ ] Null values are handled appropriately
- [ ] Data types are correct for all fields
- [ ] Date fields are properly formatted and interpreted
- [ ] Numbers match source system reports
- [ ] Totals and subtotals are accurate
- [ ] Filters don't inadvertently exclude valid data
- [ ] Sample data verified against source systems

### Calculations & Logic
- [ ] All calculated fields have clear, descriptive names
- [ ] LOD (Level of Detail) expressions are necessary and correct
- [ ] Table calculations are applied at the correct scope
- [ ] Parameters have appropriate default values
- [ ] Calculations are commented/documented where complex
- [ ] No circular references exist
- [ ] Boolean logic is correctly structured
- [ ] Date calculations account for fiscal vs. calendar periods

---

## 🎨 **2. Design & Visual Best Practices**

### Layout & Structure
- [ ] Dashboard follows F-pattern or Z-pattern reading flow
- [ ] Most important visualizations are in top-left position
- [ ] Related charts are grouped logically
- [ ] White space is used effectively
- [ ] Dashboard fits standard screen resolutions without scrolling
- [ ] Responsive design works on different devices
- [ ] Consistent spacing between objects
- [ ] Grid layout is aligned properly

### Color & Aesthetics
- [ ] Color palette is consistent across all sheets
- [ ] Colors align with brand guidelines
- [ ] Sufficient contrast for accessibility (WCAG 2.1 AA minimum)
- [ ] Color is not the only differentiator (accessibility)
- [ ] No more than 6-7 colors used
- [ ] Colors have semantic meaning (red=bad, green=good)
- [ ] Colorblind-friendly palette selected
- [ ] Background color doesn't compete with data

### Chart Selection
- [ ] Chart types are appropriate for the data story
- [ ] No pie charts with more than 5 slices
- [ ] Bar charts used for comparisons
- [ ] Line charts used for trends over time
- [ ] 3D charts avoided (unless specifically required)
- [ ] Dual-axis charts are clearly labeled
- [ ] Scatter plots have appropriate density
- [ ] Maps are used only when geography is relevant

### Typography
- [ ] Font sizes are readable (minimum 10pt for body)
- [ ] Font family is consistent throughout
- [ ] Headers are larger than body text
- [ ] Text is aligned consistently
- [ ] No more than 2-3 font sizes used
- [ ] Bold/italic used sparingly for emphasis
- [ ] Text wrapping is appropriate

---

## 📈 **3. Interactivity & User Experience**

### Filters & Parameters
- [ ] Filters are placed logically (usually top or left)
- [ ] Filter types are appropriate (dropdown, slider, checkbox, etc.)
- [ ] Global filters apply to all relevant sheets
- [ ] Context filters are used when necessary for performance
- [ ] Filter actions are intuitive and clear
- [ ] Default filter selections make sense
- [ ] "Apply" button used for complex multi-select filters
- [ ] "Show All" option available where appropriate
- [ ] Cascading filters work correctly

### Actions
- [ ] Filter actions work as intended
- [ ] Highlight actions enhance understanding
- [ ] URL actions open correctly (same/new window as appropriate)
- [ ] Navigation actions function properly
- [ ] Parameter actions are intuitive
- [ ] Actions don't create unexpected behavior
- [ ] Hover actions provide useful context
- [ ] Actions are clearly indicated to users

### Tooltips
- [ ] Tooltips provide additional valuable context
- [ ] Tooltips are concise and readable
- [ ] Viz-in-tooltip is relevant and fast-loading
- [ ] Formatting is consistent across tooltips
- [ ] No redundant information in tooltips
- [ ] Units and formatting are clear
- [ ] Tooltips don't obscure important data

### Navigation
- [ ] Navigation is intuitive and consistent
- [ ] Breadcrumbs or back buttons available where needed
- [ ] Dashboard title clearly indicates purpose
- [ ] Sheet names are user-friendly (not default names)
- [ ] Drill-down paths are logical
- [ ] Users can easily reset to default view

---

## ⚡ **4. Performance Optimization**

### Query Performance
- [ ] Dashboard loads in under 10 seconds
- [ ] Extracts are used where appropriate
- [ ] Data source filters reduce data volume
- [ ] Aggregated extracts used for summary views
- [ ] Index fields are utilized appropriately
- [ ] Materialized calculations in extracts
- [ ] Custom SQL is optimized with proper indexing

### Visualization Performance
- [ ] No unnecessary marks (under 10,000 per view ideally)
- [ ] Quick filters set to "Only Relevant Values"
- [ ] Filters use dimensions, not measures when possible
- [ ] Context filters applied to improve performance
- [ ] Unnecessary sheets are hidden
- [ ] Background images are optimized/compressed
- [ ] Continuous fields used instead of discrete where appropriate

### Calculation Efficiency
- [ ] Calculations performed at data source level when possible
- [ ] FIXED LODs used instead of table calculations where beneficial
- [ ] Nested calculations minimized
- [ ] CASE statements optimized (most likely conditions first)
- [ ] String manipulation minimized
- [ ] Date parsing occurs in data source

### Dashboard Complexity
- [ ] Number of sheets on dashboard is reasonable (<15)
- [ ] Number of data sources is minimized
- [ ] Blending is avoided when joins can work
- [ ] Unnecessary calculated fields removed
- [ ] Unused fields hidden
- [ ] Performance Recording reviewed

---

## 📝 **5. Documentation & Metadata**

### Labels & Titles
- [ ] Dashboard has clear, descriptive title
- [ ] All charts have meaningful titles
- [ ] Axis labels are clear and include units
- [ ] Legend titles are descriptive
- [ ] Acronyms are spelled out or explained
- [ ] Data source attribution included
- [ ] Last refresh date/time displayed

### Instructions & Help
- [ ] Instructions provided for complex interactions
- [ ] Help text available where needed
- [ ] Definitions for business terms/metrics
- [ ] Data freshness/update frequency documented
- [ ] Known limitations disclosed
- [ ] Contact information for questions
- [ ] Version number or date included

### Metadata
- [ ] Workbook has description
- [ ] Sheets have descriptions
- [ ] Data sources have descriptions
- [ ] Tags applied for searchability
- [ ] Folder structure is logical
- [ ] Naming conventions are consistent
- [ ] Field aliases are user-friendly

---

## 🔒 **6. Security & Governance**

### Access Control
- [ ] Appropriate permissions set (view, edit, etc.)
- [ ] Row-level security applied if needed
- [ ] User filters configured correctly
- [ ] Sensitive data is masked/excluded
- [ ] Data source credentials are secure
- [ ] Sharing settings are appropriate
- [ ] External access reviewed

### Compliance
- [ ] PII/PHI data handling compliant with regulations
- [ ] Data retention policies followed
- [ ] Audit logging enabled where required
- [ ] Terms of use included if necessary
- [ ] Data classification labels applied
- [ ] Export capabilities restricted if needed

### Data Governance
- [ ] Certified data sources used when available
- [ ] Data lineage is traceable
- [ ] Standardized metrics used
- [ ] Follows organizational naming conventions
- [ ] Version control process followed
- [ ] Change log maintained

---

## 📱 **7. Responsiveness & Compatibility**

### Device Compatibility
- [ ] Desktop layout optimized
- [ ] Tablet layout tested and optimized
- [ ] Phone layout tested and optimized
- [ ] Device-specific layouts created if needed
- [ ] Touch interactions work properly
- [ ] Minimum size constraints set appropriately

### Browser Compatibility
- [ ] Tested in Chrome
- [ ] Tested in Firefox
- [ ] Tested in Safari
- [ ] Tested in Edge
- [ ] JavaScript-dependent features work
- [ ] Fonts render correctly across browsers

### Accessibility
- [ ] Keyboard navigation works
- [ ] Screen reader compatible
- [ ] Alt text provided for images
- [ ] Tab order is logical
- [ ] Color contrast meets WCAG standards
- [ ] Focus indicators visible
- [ ] No reliance on color alone for information

---

## 🎯 **8. Business Value & Analytics**

### Purpose & Audience
- [ ] Dashboard purpose is clearly defined
- [ ] Target audience identified and served
- [ ] Key questions are answered
- [ ] Insights are actionable
- [ ] Appropriate level of detail for audience
- [ ] Business context is provided
- [ ] KPIs align with business objectives

### Storytelling
- [ ] Data tells a clear story
- [ ] Visual hierarchy guides attention
- [ ] Insights are highlighted
- [ ] Trends are easily identified
- [ ] Comparisons are meaningful
- [ ] Context (benchmarks, targets) provided
- [ ] Call-to-action is clear

### Metrics & KPIs
- [ ] All metrics are clearly defined
- [ ] Calculation methodology is documented
- [ ] Industry-standard metrics used where applicable
- [ ] Leading and lagging indicators identified
- [ ] Targets/benchmarks included
- [ ] Variance analysis available
- [ ] Attribution/source clear for each metric

---

## 🧪 **9. Testing & Quality Assurance**

### Functional Testing
- [ ] All filters work correctly
- [ ] All actions function as designed
- [ ] Parameters change visualizations appropriately
- [ ] Navigation works end-to-end
- [ ] Drill-down/drill-up functions properly
- [ ] Export to PDF/PowerPoint works
- [ ] Email subscriptions deliver correctly

### Data Testing
- [ ] Spot-checked data against source systems
- [ ] Edge cases tested (nulls, zeros, extremes)
- [ ] Date ranges tested (YTD, QTD, etc.)
- [ ] Filter combinations tested
- [ ] Calculation results validated
- [ ] Aggregate totals match detail
- [ ] Historical data accuracy verified

### User Acceptance Testing
- [ ] Tested by representative end users
- [ ] Feedback incorporated
- [ ] Use cases validated
- [ ] Performance acceptable to users
- [ ] Meets stated requirements
- [ ] No critical issues outstanding

---

## 🚀 **10. Deployment & Maintenance**

### Pre-Deployment
- [ ] Development/QA environment tested
- [ ] Production data sources configured
- [ ] Deployment checklist completed
- [ ] Rollback plan exists
- [ ] Stakeholder sign-off obtained
- [ ] Communication plan ready
- [ ] Training materials prepared

### Post-Deployment
- [ ] Usage monitoring configured
- [ ] User feedback mechanism established
- [ ] Refresh schedule confirmed working
- [ ] Alerts configured for failures
- [ ] Support process defined
- [ ] Enhancement backlog created
- [ ] Success metrics defined

### Ongoing Maintenance
- [ ] Regular review schedule set
- [ ] Data source health monitored
- [ ] Performance reviewed periodically
- [ ] User feedback addressed
- [ ] Dashboard remains relevant
- [ ] Documentation kept current
- [ ] Deprecated dashboards archived

---

## 📋 **Review Sign-off**

| **Reviewer** | **Role** | **Date** | **Status** | **Notes** |
|--------------|----------|----------|------------|-----------|
|              | Dashboard Developer | | ☐ Approved ☐ Revisions Needed | |
|              | Business Owner | | ☐ Approved ☐ Revisions Needed | |
|              | Data Steward | | ☐ Approved ☐ Revisions Needed | |
|              | QA Analyst | | ☐ Approved ☐ Revisions Needed | |

---

## 🏆 **Best Practice Score**

**Calculate your dashboard score:**
- Count total checkboxes: _____
- Count checked items: _____
- Score: _____% 

**Rating Scale:**
- 95-100%: Excellent ⭐⭐⭐⭐⭐
- 85-94%: Very Good ⭐⭐⭐⭐
- 75-84%: Good ⭐⭐⭐
- 60-74%: Needs Improvement ⭐⭐
- Below 60%: Major Revisions Required ⭐

---

**Note:** Not all items apply to every dashboard. Use judgment to skip items that are not relevant to your specific use case, but document why they were skipped.
