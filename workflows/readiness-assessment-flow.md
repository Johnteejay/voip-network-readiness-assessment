# Readiness Assessment Flow

1. Record the site basics: number of users, expected simultaneous calls, internet provider, connection type, and the voice provider or PBX location.
2. Measure download and upload bandwidth at busy times, not only in quiet periods, and compare it with the call volume the site expects.
3. Test latency, jitter, and packet loss toward the voice provider over a sustained period, and note the worst values, not only the averages.
4. Review the router and firewall: SIP ALG setting, NAT type, port forwarding or registration approach, and any inspection features that rewrite SIP headers.
5. Check the local network: switch quality of service settings, VLAN plan for voice where the site size justifies it, cabling condition, and power over Ethernet capacity for desk phones.
6. Confirm endpoints: phone models, firmware level, headset quality for softphone users, and registration behaviour through the site firewall.
7. Run test calls in both directions at busy times, including a queue or IVR path if the site will use one, and log audio quality observations.
8. Produce the readiness report with pass, fix before go live, and monitor after go live items, each with an owner and a clear next action.

## Stop conditions

Stop and hand over to a person when the recorded status is unclear, when a client replies asking for help, or when a check fails twice in a row. Automation should make the next human step obvious, never hide a problem.
