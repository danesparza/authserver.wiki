What would it look like to switch to AWS style JSON based policies?  Would they be reasonably easy to parse?  Could I leverage BoltDB instead of using a SQL backend then?

	• It looks like https://github.com/ory/ladon is a library that allows constructing and evaluating these types of policies.  8/30/2018 2:27 PM - Smoke tested.  This looks pretty nice.  
	• If I were to switch to this -- what would the new system look like:
		○ Still a management UI and a service layer for Oauth token issuance / validation
		○ We would need to have an admin user / password (and support other admins) BUT … would we still need to have user/resource/role management?  OR would you setup policies in the UI and validate through the service somehow?  
		○ Wouldn't the bulk of the system be policy management via the UI (and really it's just a JSON text editor and validator?  Maybe this: https://github.com/AndrewRedican/react-json-editor-ajrm) and then policy validation through the service.  A service client would pass the following to be checked:
			§ Subject - This is like an IAM user (in IAM, policies are 'attached' to users -- here, it looks like users are 'attached' to policies)
			§ Resource - Just like IAM resources
			§ Action - Just like IAM actions
			§ Any additional context like 'owner' or 'clientIP'
	• Perhaps I could implement a provider based on BoltDB or (even better) Badger here? https://github.com/ory/ladon-community/tree/master/manager 
		○ Possible to keep track of policy versions & version history?

I think it might make sense to include many concepts of ladon in an auth server.  Looking at the source for the rule matcher here: https://github.com/ory/ladon/blob/c8529de55e78cd277d21e81078b3e01a1b0fb889/ladon.go#L63-L122 it looks like it might be easy to 'include and extend' these ideas so they include the following concepts from AWS IAM:

	• Users - Same as I've got already.  These would include management UI credentials, service/app credentials from other apps, and potentially users from other applications
		○ Amazon includes 'account settings' which govern things like minimum password requirements and other password policies which might be useful to include as well.
		○ Amazon also includes MFA options to protect account access.  It sounds like this might be easy to include with projects like https://github.com/pquerna/otp
	• Groups - are groups of users.  This would allow users to be grouped and permissions assigned at the group level.  User groups can also be put into groups.  This would also allow for future extensibility:  We could integrate with LDAP to pull AD users /groups into user groups in the system.  This might make rule matching a bit more complicated, but I think the extra complexity will be worth the flexibility tradeoff.
	• Policies - These are IAM style policy documents.  (Taken shamelessly from here: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html )  They wrap up the following concepts:
		○ Resources - The things in a system that users would need permissions to
		○ Actions - the interactions users have with those resources
		○ Effects - the permissive effects of a policy (whether to allow or deny an action on a resource)
		○ Condition - additional information to take into account when evaluating the policy.  For example: Only apply a policy when the remote ip is within a certain range, etc
	When there is a conflict between multiple policy effects, deny always wins.
	• Roles - are essentially 'groups' of policies.  They wrap up multiple policies and can be attached to users or groups.  Again, this will make policy matching a bit more complicated, but this can provide management flexibility that is very valuable.

Tasks to prove this out:
	• Might be good to start with providing a BoltDB adapter for ladon.  If nothing else, this would provide with the community with another backend.  It could also help me understand how warden works and how lookups can be achieved when introducing something like Groups or Roles (which could involve nested lookups)
	• If I haven't figured it out yet, we should probably come up with a set of basic requirements for User/Group searching (including nested searches) and come up with a proof of concept to prove out the ideas.  Ideally, this proof of concept should use BoltDB as a backing store.  I may need to use something like ql in the end.

Because both Bolt and Badger support prefix-scans, here are some schema ideas: 
Policy_xxx_Name: The policy name here
Policy_xxx_Users: (Comma seperated list of userids)

User_xxx_Policies: (Comma seperated list of policy ids)
User_xxx_Name: 

BoltDB prefix scans: https://github.com/boltdb/bolt#prefix-scans
Badger prefix scans: https://github.com/dgraph-io/badger#prefix-scans

Use cases using new AWS IAM policies

Admin user login
	1. Lookup admin user in user table/bucket using username
		○ In ql, this is a simple select statement
		○ In BoltDB /Badger it depends on how we structure the data.  Using an index table/bucket concept, we could have username (key) map to userid (value).  Using something like Badger (were we don't have buckets) we could store a record with the key in the format User_xxx_ID where 'xxx' is the username -- the value is the userid it points to.
	2. Get policies for the user and see if they allow for the appropriate effects on the system resources/actions.
		○ In ql this is a select statement to get all policies, then using something like ladon to see if the policies allow the desired behavior.

In BoltDB/Badger this is a lookup of all policies attached to the user (using the User_xxx_policies key name and then the Policy_xxx_Data), then using something like ladon to see if the policies allow the desired behavior.