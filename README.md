# Tim Keen

I co-founded [Maestro](https://maestrogtm.com/). We run LinkedIn and Meta ads for B2B companies.

## Where did the numbers go wrong?

Here are three checks you can run with sample data before you open a client account.

**The demo page loads, but you can’t tell which ad sent the visitor.** Open [Redirect Timing](https://maestrogtm.com/redirect-timing/) and follow the sample click. The first redirect keeps the creative label. The second drops `utm_content`. The [JMeter test](https://github.com/timkeeeeeen/maestro-redirect-timing/tree/main/examples/jmeter) shows how to catch that before launch.

**Salesforce timed out. Should you send the lead again?** The [Lead Audit example](https://github.com/timkeeeeeen/maestro-lead-audit) has four attempts, three form responses and two Salesforce records. Match the response ID to the saved lead before you retry. Here’s [how to trace a LinkedIn lead in Salesforce](https://maestrogtm.com/salesforce-linkedin-ads-integration/).

**Three rows each show a $24,000 win. How much did you close?** In the [sample revenue report](https://maestrogtm.com/linkedin-revenue-attribution-report/), all three rows share one opportunity ID. Count $24,000 once. The same company has a separate $16,000 win, so the total is $40,000. [Opportunity Check](https://github.com/timkeeeeeen/maestro-opportunity-check) runs the calculation locally.
