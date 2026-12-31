# VoIP Network Readiness Assessment

A structured assessment design for checking bandwidth, latency, jitter, packet loss, QoS, firewall rules, and endpoints before a VoIP phone system goes live.

## Overview

A VoIP system can be configured perfectly and still sound poor if the network underneath it is not ready. This design sets out a repeatable readiness assessment that runs before deployment. It measures the internet connection under realistic load, checks latency, jitter, and packet loss to the voice provider, reviews router and firewall settings that commonly break SIP traffic, and confirms that switches, cabling, and endpoints can support voice traffic with priority. The output is a simple readiness report with pass, fix, and risk items, so problems are handled before the first client call depends on the system.

## Structure

- `README.md` explains the system, the workflow, and the implementation notes.
- `docs/architecture.md` maps the components, data fields, and design decisions.
- `docs/security.md` covers access, data handling, and safe configuration.
- `workflows/readiness-assessment-flow.md` gives the step by step logic, including checks and stop conditions.

## Workflow

1. Record the site basics: number of users, expected simultaneous calls, internet provider, connection type, and the voice provider or PBX location.
2. Measure download and upload bandwidth at busy times, not only in quiet periods, and compare it with the call volume the site expects.
3. Test latency, jitter, and packet loss toward the voice provider over a sustained period, and note the worst values, not only the averages.
4. Review the router and firewall: SIP ALG setting, NAT type, port forwarding or registration approach, and any inspection features that rewrite SIP headers.
5. Check the local network: switch quality of service settings, VLAN plan for voice where the site size justifies it, cabling condition, and power over Ethernet capacity for desk phones.
6. Confirm endpoints: phone models, firmware level, headset quality for softphone users, and registration behaviour through the site firewall.
7. Run test calls in both directions at busy times, including a queue or IVR path if the site will use one, and log audio quality observations.
8. Produce the readiness report with pass, fix before go live, and monitor after go live items, each with an owner and a clear next action.

## Implementation notes

- Use example planning figures only and confirm real codec bandwidth with the chosen provider, since G.711, G.729, and Opus have very different profiles.
- Schedule tests during the site busy hour. A clean result at midnight says little about call quality at 10am on a Monday.
- Where the router supports it, prioritise voice traffic with QoS rules based on the voice VLAN or provider addresses, and document every rule added.
- Keep a simple results sheet per site: date, time, bandwidth, latency, jitter, packet loss, test call outcome, and actions taken.
- If the connection cannot support the expected call volume, say so before deployment and agree an upgrade, a second connection, or a reduced call plan.
- Repeat a short version of the assessment after go live and after any major network change, such as a new router or provider.

## Security considerations

- Never publish real SIP credentials, trunk secrets, public IP addresses, or firewall rule exports in assessment documents. Use placeholders such as {{sip_username}} and {{provider_host}}.
- Store completed assessment reports with access limited to the people who manage the phone system and the site network.
- Change default passwords on phones, switches, and routers found during the assessment, and record that it was done without recording the new passwords.
- Disable unused services and open ports discovered during the review, and note each change in the report.
- Use encrypted signalling and media where the provider and endpoints support it, and flag any leg of the call path that stays unencrypted.
- Treat network diagrams as sensitive. Share them only with the site owner and the engineers who need them.

## About John Adetoye

John Adetoye works in Marketing & CRM Automation | Business Growth Systems, helping coaches, consultants, and business owners turn attention into clients through connected follow up systems, CRM automation, and clear client journeys.

Portfolio: https://www.behance.net/arieldigital2024
