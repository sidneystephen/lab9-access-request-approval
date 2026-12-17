# Lab 9: Access Request and Approval

In this lab I'm learning how access requests work in Authentik. I let a user ask for access, decided if they should get it and for how long, and caught a request that should not be approved. Then I made a policy so the system catches it next time.

The steps to do this again are in my [RUNBOOK.md](RUNBOOK.md).

## My request log

An auditor will ask who asked for what, why, who decided, and when. I kept this log for the first round of requests on 12/16/2026. The reasons and notes are copied word for word.

| Request | Who asked and why | Decision, by whom, and the note | Requested | Decided | Access ends |
|---|---|---|---|---|---|
| **Vendor Manager** | Priya Shah: "Setting up three new suppliers for the Q4 office move. Ticket FIN-1042" | Approved by akadmin: "Approved for supplier setup, FIN-1042. Time-boxed to 30 minutes." | 6:25 PM | 6:35 PM | 30 minutes after approval |
| **Payment Approval** | Priya Shah: "Covering payment approvals while my manager is on leave this week." | Denied by akadmin: "Segregation of duties conflict. The requester holds the Vendor Manager role until today's grant ends. Route payment approvals to the backup approver instead." | 6:52 PM | 7:00 PM | Never granted |
| **Payment Approval, after I made the policy** | Couldn't be requested | Blocked by `sod-vendor-vs-payment` | - | - | - |

Authentik deleted its own copy of the Vendor Manager request when the access ended, so it helps to keep a log.

## My separation of duties (SoD) rule

Separation of duties means one person shouldn't be able to do both parts of something risky.

| Section | My lab |
|---|---|
| **The rule** | One person can't have Vendor Manager and Payment Approval at the same time. |
| **The risk** | They could create a supplier and then approve the payments to it, and nobody else would check. |
| **How a reviewer catches it** (detective control) | Before I picked a status, I looked at what Priya already had and what one person could do with both. I denied it and wrote why in the note. The event log shows the denial. |
| **How the system stops it** (preventive control) | I made a policy called `sod-vendor-vs-payment` and added it to the Finance Access rule on Payment Approval. I had to remove the Finance group from there, because only one of them has to match. Priya is in Finance, so she still would have been able to ask. |
| **Limits I found** | 1. After Priya's 30 minutes ended, she could request both applications again. 2. The policy only checks if she already has Vendor Manager, so it wouldn't catch two requests made at the same time. I didn't test the second one. |
| **Exceptions** | akadmin is the only reviewer in my lab, so akadmin would have to approve it. It would last 30 minutes at most. |
| **Where I built it** | In a personal lab environment, not in production. |

## 1. Build the request process

First I set up who can ask, who decides, and how long access lasts.

I went to Request Rules. There's nothing here yet.

![Empty Request Rules page](images/photo-01.png)

I created a rule called Finance Access. It needs 1 reviewer to approve a request.

![New request rule](images/photo-02.png)

The rule is created, but it doesn't have a reviewer yet.

![Finance Access with no bindings](images/photo-03.png)

### Add a reviewer

To add a reviewer I chose Bind a user. Binding just means attaching something to the rule.

![Bind a user](images/photo-04.png)

I picked akadmin.

![Binding akadmin](images/photo-05.png)

Akadmin is now the reviewer.

![akadmin bound to the rule](images/photo-06.png)

### Vendor Manager

We have two applications. I will now make it so that both apps are requestable.

![Two applications](images/photo-07.png)

I started with Vendor Manager. It has no request rules yet.

![Vendor Manager with no request rules](images/photo-08.png)

I already made the Finance Access rule, so I chose Bind existing rule.

![Bind existing rule](images/photo-09.png)

Here I set the time limits. A request goes away after 1 hour if nobody answers it, and approved access lasts 30 minutes at most.

![Pending expiry and maximum granted expiry](images/photo-10.png)

The rule is now on Vendor Manager.

![Finance Access on Vendor Manager](images/photo-11.png)

Next I need to say who can request it. Nobody is added yet.

![No requesters bound](images/photo-12.png)

This time I chose Bind a group, because I want a whole team and not just one user.

![Bind a group](images/photo-13.png)

I picked the Finance group.

![Binding the Finance group](images/photo-14.png)

Now only the Finance staff can request the Vendor Manager application.

![Finance bound on Vendor Manager](images/photo-15.png)

### Payment Approval

Now I'll do the same thing for the Payment Approval application.

![Payment Approval with no request rules](images/photo-16.png)

I used the same rule and the same time limits.

![Same limits on Payment Approval](images/photo-17.png)

The rule is now on Payment Approval.

![Finance Access on Payment Approval](images/photo-18.png)

I chose Bind a group again.

![Bind a group](images/photo-19.png)

I picked Finance again.

![Binding the Finance group](images/photo-20.png)

The binding has been created for the Payment Approval application.

![Finance bound on Payment Approval](images/photo-21.png)

### Ask for a reason

I will now add a Business Reason prompt, so people have to say why they need access. I went to Flows. A flow is the set of steps a user goes through.

![Flows page](images/photo-22.png)

I opened the Request access flow. It doesn't ask the user for anything yet.

![Request access flow](images/photo-23.png)

I went to the Stage Bindings tab. A stage is one step in the flow, and there are none here.

![No stages bound](images/photo-24.png)

I chose Bind existing stage.

![Bind existing stage](images/photo-25.png)

I picked business-reason and set the order to 10.

![Binding business-reason](images/photo-26.png)

Now the flow will ask for a business reason.

![business-reason bound to the flow](images/photo-27.png)

So far I have created a binding for both applications that only allows Finance staff to request access. Both have a 30 minute maximum.

## 2. Ask for access, as Priya

The request starts with the person who needs access. In this lab that's Priya.

I found Priya in the user list. She hasn't logged in yet.

![Priya in the user list](images/photo-28.png)

I'll set a password for Priya so I can log in as her.

![Priya's page with Set password](images/photo-29.png)

This is where I typed the new password.

![Setting the password](images/photo-30.png)

Priya's password has been set.

![Last password change](images/photo-31.png)

### Make the request: the user side

I'm logged in as Priya now. She doesn't have any applications yet.

![Priya's empty dashboard](images/photo-32.png)

Under Discover, she can see the two applications she can request.

![Requestable applications](images/photo-33.png)

After I chose Vendor Manager, I was redirected to the request access page. This is the prompt I added earlier.

![Business reason prompt](images/photo-34.png)

I provided a business reason.

![Business reason filled in](images/photo-35.png)

Then I was redirected back to the applications page. It's still empty because the request hasn't been approved.

![Dashboard still empty](images/photo-36.png)

Now it shows the request is pending, with the option to cancel it.

![Vendor Manager pending](images/photo-37.png)

## 3. Review it and approve it: the admin side

It's important to read the reason before picking approve or deny.

I switched over to akadmin, since that's the reviewer.

![akadmin's dashboard](images/photo-38.png)

Priya's request is waiting for me under For My Review.

![Request waiting for review](images/photo-39.png)

After clicking Review, I can see her business reason and choose to approve or deny.

![Reviewing the Vendor Manager request](images/photo-40.png)

I put my reason in the note and approved it. The request is gone from the list now.

![Nothing to review](images/photo-41.png)

Switching back to the user side, Priya's dashboard now displays the Vendor Manager application.

![Vendor Manager on Priya's dashboard](images/photo-42.png)

Her request from 6:25 PM now shows as active.

![Vendor Manager active](images/photo-43.png)

## 4. Spot the conflict

Some requests are fine on their own but wrong together.

Priya still has Vendor Manager. Now I'm requesting access to Payment Approval too.

![Requesting Payment Approval](images/photo-44.png)

For the reason, I said she's covering payment approvals while her manager is on leave.

![Business reason for Payment Approval](images/photo-45.png)

Now she has one request that's active and one that's pending.

![One active and one pending](images/photo-46.png)

I switched back to the admin side to review it.

![Payment Approval waiting for review](images/photo-47.png)

Before I picked a status, I asked myself 2 questions. What does Priya already have? And what could one person do with both? If one person can create suppliers and also approve payments, that goes against separation of duties. So I denied it and put the reason in the note.

![Denying the request with a note](images/photo-48.png)

In Priya's account, the My Requests tab shows that the request was denied.

![Payment Approval denied](images/photo-49.png)

But Payment Approval still shows up for her, so she could request it again. Let's fix that!

![Payment Approval still requestable](images/photo-50.png)

## 5. Make the system enforce it

I can't count on every reviewer to remember this rule, so I want the system to check it for me.

I went to Policies to create a new one.

![Policies page](images/photo-51.png)

I chose Expression Policy, which uses a bit of Python code to check something. Which was provided in the lab.

![Expression Policy](images/photo-52.png)

I named it sod-vendor-vs-payment. The code says Finance staff can request Payment Approval, unless they can already set up vendors.

![The policy and its expression](images/photo-53.png)

The policy is created, but there's a warning that it's not assigned. It won't do anything until I add it to the application.

![Policy is not assigned](images/photo-54.png)

### Add the policy to Payment Approval

I went back to the Payment Approval request rule. Right now it only has the Finance group.

![Finance binding on Payment Approval](images/photo-55.png)

I chose Bind an existing policy, since I just made it.

![Bind an existing policy](images/photo-56.png)

I picked sod-vendor-vs-payment.

![Binding the policy](images/photo-57.png)

Now both are there, but only one has to match. Priya is in Finance, so she would still get through. I selected the Finance binding to delete it.

![Finance binding selected for deletion](images/photo-58.png)

This only deletes the binding. It doesn't delete the Finance group or my policy.

![Confirming the deletion](images/photo-59.png)

Now my policy is the only one left.

![Only the SoD policy is bound](images/photo-60.png)

I went back to Priya's account to check. Payment Approval is gone, so she can't request it while she has Vendor Manager.

![Only Vendor Manager is requestable](images/photo-61.png)

## 6. Watch it end, then check the record

Temporary access is only temporary if something ends it, so I checked that it really ended.

Vendor Manager is gone from Priya's dashboard.

![Dashboard empty after access ended](images/photo-62.png)

Vendor Manager is gone from My Requests too. All that's left is a Payment Approval request from 8:32 PM that was denied.

![My Requests without Vendor Manager](images/photo-63.png)

It's the same on the admin side. The Vendor Manager request isn't listed anymore.

![Access Requests without Vendor Manager](images/photo-64.png)

The event log still has it though. It shows who made each request, who decided, and when. I covered my IP address and location in these photos.

![Requests and decisions in the event log](images/photo-65.png)

This one is a later approval by akadmin at 7:57 PM.

![Access request approved event](images/photo-66.png)

This is the first approval. It shows the status change from created to approved, and the note I wrote.

![Approval note in the event log](images/photo-67.png)

Both applications display again once Priya's 30 minute time box expires. So my policy only blocks her while she has Vendor Manager. That's one of the limits I found.

![Both applications requestable again](images/photo-68.png)
