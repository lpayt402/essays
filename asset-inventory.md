# It’s 10:00 PM. A critical vulnerability just dropped. Do you know where your assets are?

An urgent vulnerability advisory reminds me of those old television announcements asking parents where their children were.

The security version is a little less catchy, admittedly. But when an urgent advisory comes out, somebody has to answer it. We know about the application. We know about the production servers. Somebody remembers a test environment, and there might be another copy bundled into a product nobody normally thinks of as running that software.

An auditor might be satisfied that an inventory exists. The person trying to scope an emergency patch has a few more questions.

I don't think this requires a perfect inventory. I do think it requires being honest about what your inventory can actually tell you.

“We patched everything we found” is a reasonable statement. “We found everything that needed patching” takes a little more evidence.

## The product name is only the beginning

The July 2025 SharePoint attacks are a good example. If your answer was “yes, we use SharePoint,” you still had some work to do. Microsoft's guidance for CVE-2025-53770 and CVE-2025-53771 concerned on-premises SharePoint Server, not SharePoint Online. And administrators had more to do than install updates. Microsoft's guidance also called for rotating machine keys and restarting IIS.

That means finding the actual servers, knowing who can work on them, and following through on the whole response.

PAN-OS had a similar scoping wrinkle with CVE-2024-3400 in April 2024. Exploitation was already occurring when it was disclosed. The software version and configured features mattered, and the vendor subsequently clarified its exposure guidance. Even if you'd checked the advisory early, you had a reason to go back.

I'm not suggesting bad inventories caused either of those attacks. I'm saying that “we have the product” and “we understand our exposure” are quite different answers.

## Who can do something about it?

A record that says a server exists is useful. A record that leads you to the person responsible for the service is much more useful at ten o'clock at night.

There are usually a few different responsibilities involved. Someone runs the infrastructure. Someone owns the application. Someone understands what breaks if you restart it. A vendor may control the component you need to update.

If those relationships have to be reconstructed during the response, the patch can be available while the organization is still figuring out who is supposed to touch what.

This is the part of security I spend a lot of time thinking about: making the process work. Everybody can agree that a patch is important. That doesn't tell the application owner how to get downtime approved or the infrastructure team whether it's safe to restart a service.

Business criticality belongs in that conversation, too. A critical service may need urgent protection and a carefully managed change. You still have to weigh exposure, active exploitation, mitigations, and the cost of taking it down. I wouldn't want to make those decisions from a hostname and a severity score.

## How would we find the one we missed?

This is the question I would want to ask after a response went well.

Not because the team did a bad job. A successful response is worth recognizing. But the systems that appeared in the search are the systems we know how to find. What about the others?

I'd start by comparing what we have. Does endpoint management agree with the inventory? Do the cloud accounts? What do deployment records and vulnerability scans show? I'd ask the people running the services, too. A mismatch doesn't necessarily mean something is wrong, but it's worth understanding.

For software packaged inside another product, that might mean checking the vendor's advisory instead of assuming your normal software inventory will identify the dependency.

For a retired service, it might mean confirming that “retired” describes the running system, not just the project status.

And after the change, it means checking the result. An update job completing is evidence of an action. Whether the affected service is actually running the fixed version may need its own check. In an actively exploited vulnerability, determining whether compromise already occurred is another question altogether.

## Make the next response less uncertain

If a response exposes a gap in the inventory, I'd want to keep that work open after the emergency is over. Fix the record, yes, but also ask why the system wasn't showing up.

Maybe a team built a new environment and the discovery process never caught up. Maybe the contact left six months ago. Maybe the change process needs one more check before somebody closes the ticket. Those changes are not especially exciting. They are useful the next time somebody asks whether we are affected.

None of this prevents a zero-day. I don't expect an inventory to make uncertainty disappear. I do expect it to give the response team something more dependable than memory, and a way to explain what they still haven't been able to verify.

At 10:00 PM, that is a much better place to start than “I think we have a spreadsheet somewhere.”

## Sources

- [Microsoft: SharePoint customer guidance, July 2025](https://www.microsoft.com/en-us/msrc/blog/2025/07/customer-guidance-for-sharepoint-vulnerability-cve-2025-53770)

- [Palo Alto Networks: CVE-2024-3400 advisory, April 2024](https://security.paloaltonetworks.com/CVE-2024-3400)
