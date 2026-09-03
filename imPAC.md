> [!WARNING]
> _These notes are from roughly April 2025, and may not reflect current product behavior!_

# Summary

> _In minutes, get unmatched visibility across assets and configuration. Then automate control with no-code policies, complete historical change tracking, and integrated context from your existing stack._

Reviewed [imPAC] while with [Rotas Security]. Appeared to be a less mature version of Prowler (_which admittedly I haven't gotten my hands on, but demo and docs and website maturity blew imPAC's away_). Had several bugs that would make it untrustworthy for prod at this time. Had potential for internal use, but not for using on client gigs.

The following notes are just the issues with it I ran into during POC.

## Opened Issues

(Received no email confirmation for these )

1. Send email confirmations for opened issues
1. Request for Google SSO
1. Autofocus the MFA window on login
1. Timezone in the weird clock in the top nav bar (Thinh said he opened this already)
1. Get rid of the clock
1. Minor Help feedback (Hover over says Report Issue, s/b Help; There are two distinct buttons with the same icon (?) but different functions [help vs tour]; Report a Bug s/b Report Issue)
1. Forward slash typed in dialog windows (like Report Issues) activates underlying Search feature
1. All false positives for Critical AWS-IAM-ROLE-TRUST-POLICY-WILDCARD
1. Action Required update impac.AWS role message even though up to date (Thinh wrote this down during call supposedly and I didn't report myself)
1. Open Documentation in a new tab or window
1. Change the Gear icon column header to "Actions"
1. Critical Violations widget on playbook dashboard is not clickable
1. Violations by Severity widget on playbook dashboard donut click thru does not filter table by Severity
1. Findings table Severity sort is applied to page instead of data set
1. Assets By Services tour goes from page 3 to 5 with no 4
1. Make dark mode setting save to the profile and not local storage.

### Plan to open still, just jotting down

1. View compliant things
1. Regions counts with global vs active
1. Add Role version to Action Required screen so I can think about it and also
1. add contact our support team email addy on Action Required screen
1. When I click Notifications, and there are no notifications, pop something up to say that cuz I keep thinking I missed the button. Better yet, overlay a count on the bell. If it looks too small, only do so up to 9, and then use something like a "+" for more than that or something creative I'm not a creative person I'm just an obnoxious af user.

<!-- Links -->
[imPAC]:          https://impac.io
[Rotas Security]: https://rotassecurity.com