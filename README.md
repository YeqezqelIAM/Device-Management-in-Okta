<h1>Device Management in Okta </h1>
A quick look at how devices appear in Okta after users enroll with Okta Verify. Briefly shows
where administrators can view registered devices and introduces how Okta can help manage
trusted devices within an organization's identity and access management strategy. <br />
<h2>Environments and Technologies Used</h2>
- Okta
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Only my device is registered as an Administrator, but I can see that it's not a managed
device within the tenant.</h2>
<p>
<img width="773" height="268" alt="Screenshot 2026-06-25 171538" src="https://github.com/user-attachments/assets/29d66b56-5bb8-4a12-be95-d57bb31fe125" 
>


---

## Security objective and validation plan

**Okta device registration and trust.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Described administrator device registered but not managed. The public rendered README contains 1 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Distinguish registered, managed and compliant signals; add validation matrix.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Review registration and managed-device status separately with a test device.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
