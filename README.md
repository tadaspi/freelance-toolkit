# Freelance Business Toolkit

Practical tools and templates for running a freelance business. No fluff, just things that work.

## Tools

### Hourly Rate Calculator
Figure out what you should actually charge. Most freelancers undercharge by 30-50% because they forget about taxes, expenses, and non-billable time.

**[Use the calculator →](https://hourly-rate-calculator.tp-business.workers.dev)**

Or calculate manually:
```
Required Revenue = (Desired Take-Home + Taxes + Expenses) / Billable Ratio
Hourly Rate = Required Revenue / Billable Hours Per Year
```

### Quick Rate Check

| Desired Take-Home | Actual Rate Needed |
|-------------------|-------------------|
| $50,000 | ~$65/hr |
| $75,000 | ~$90/hr |
| $100,000 | ~$120/hr |
| $150,000 | ~$175/hr |

*Assumes 30% taxes, $10k expenses, 1,200 billable hours/year*

## Templates

### Proposal Template (Markdown)
```markdown
## Understanding Your Need
[Mirror their exact problem in 1-2 sentences]

## The Solution
- [Outcome 1 they care about]
- [Outcome 2 they care about]
- [Outcome 3 they care about]

## Relevant Experience
[ONE similar project with specific result]

## Investment
Option A: [Scope] — $X
Option B: [Larger scope] — $Y

## Next Step
Reply "go" and I will send the contract today.
```

### Invoice Template
See `/templates/invoice.html` - simple HTML invoice you can customize.

### Contract Essentials Checklist
- [ ] Scope clearly defined (what IS and IS NOT included)
- [ ] Payment terms (50% upfront is standard)
- [ ] Revision limits (2-3 rounds typical)
- [ ] Kill fee (25-50% if they cancel mid-project)
- [ ] IP transfer clause (after final payment)
- [ ] Timeline with client dependencies noted

## Scripts

### Time Tracking Summary (Bash)
```bash
# If you track time in a CSV: date,project,hours,description
awk -F, '{sum[$2]+=$3} END {for(p in sum) print p": "sum[p]"h"}' time.csv | sort -t: -k2 -rn
```

### Invoice Number Generator
```bash
echo "INV-$(date +%Y%m%d)-$(printf %04d $((RANDOM % 10000)))"
```

## Common Mistakes

1. **Pricing by hour instead of value** - A logo that takes 2 hours but generates $100k in brand value isn't worth $100.

2. **No deposit** - Always get 25-50% upfront. Clients who refuse aren't worth having.

3. **Scope creep acceptance** - "Can you also just quickly..." costs you money. Respond: "Absolutely, I can add that for $X."

4. **Underestimating non-billable time** - Marketing, admin, invoicing, meetings eat 30-40% of your week.

## Resources

- [Hourly Rate Calculator](https://hourly-rate-calculator.tp-business.workers.dev) - Free, no signup
- [Contract Killer](https://gist.github.com/malarkey/4031110) - Plain English contract template
- [Bonsai](https://www.hellobonsai.com/) - All-in-one freelance management

## Contributing

PRs welcome. Keep it practical.

## License

MIT
