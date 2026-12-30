# Public repository checklist

- [ ] Confirm the original synthetic dataset's license permits redistribution of data embedded in the `.pbix`. If not established, publish the screenshots and README first; omit `powerbi/*.pbix` pending confirmation.
- [ ] Review **File → Options and settings → Data source settings** in Power BI Desktop. Ensure no private server names, personal information or connection strings are disclosed. The report references a local MySQL source, so refresh on other computers requires configuration.
- [ ] Open the report in Power BI Desktop and check all three pages, visuals, and slicers.
- [ ] Confirm Jan 2023–Dec 2025 results: 50,753 orders, 104.75M net sales, 58.58M gross profit, 55.92% gross margin, 391 flagged products and 10.12M associated sales.
- [ ] Label data as synthetic and preserve its historical date range.
- [ ] Do not publish raw data extracts, credentials or secrets.
- [ ] Capture a valid report screenshot for the GitHub README.
- [ ] Distinguish the completed Power BI analytics project from the in-progress AI-assisted web DSS.
