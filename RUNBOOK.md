# RUNBOOK: Time-boxed access request with a separation of duties check

**What it does:** It lets Finance staff ask for an app, has a reviewer say yes or no, and ends the access after 30 minutes. It also stops someone who has Vendor Manager from requesting Payment Approval.

**When to run it:** In this lab I ran it for Priya. In a real company, I'd use it every time someone asks for a finance app. In my lab akadmin is the reviewer and has 1 hour to answer before the request goes away.

**Before you run it:** Read the business reason first. Then ask yourself 2 questions before you approve:

1. What does this person already have?
2. What could one person do with both?

If they could create suppliers and also approve payments, deny it and put the reason in the note.

**Run order:**

1. **Rule:** Create a request rule called `Finance Access` that needs 1 reviewer.
2. **Reviewer:** Add `akadmin` to the rule as the reviewer.
3. **App bindings:** Add the rule to Vendor Manager and Payment Approval. Set Pending expiry to `hours=1` and Maximum granted expiry to `minutes=30`.
4. **Requesters:** Open the rule on each application and add the `Finance` group.
5. **Reason prompt:** Add the `business-reason` stage to the Request access flow and set the order to 10.
6. **SoD policy:** Create the policy `sod-vendor-vs-payment` and add it to the rule on Payment Approval. Then delete the `Finance` binding there.

The rule goes first because everything else gets added to it or to the apps that use it. In step 6, don't forget to delete the Finance binding. Only one of them has to match, so if Finance stays, the policy won't stop anyone in Finance.

**How you know it worked:**

| Where to look | What you should see |
|---|---|
| Priya's My Requests tab, after she asks | Vendor Manager is pending |
| Priya's My Requests tab, after it's approved | Vendor Manager is active |
| Priya's dashboard, after it's approved | Vendor Manager shows up |
| Priya's Discover tab, while she has Vendor Manager | Payment Approval doesn't show up |
| Priya's dashboard, 30 minutes after it's approved | Vendor Manager is gone |

**If it goes wrong:** If someone approved a request that gave one person both apps:

1. Open Payment Approval > Policy / Group / User Bindings and delete Priya's binding.
2. Check that the app is gone from her dashboard.
3. Tell her manager and the security team.
