# Brief
This proposal is to add an Admin DB that is used to maintain 
- instance configuration (existing ledgersmb.conf and some extras like port number)
- mapping of users to companies
- mapping of companies to instances

# Detail
This facilitates a variety of enhancements in UX and security
- One of the "target" features this would allow is 2 value login.
  - enter username
  - enter password
  - if user is only allowed 1 Company, auto select that company
  - if user is allowed multiple companies, present a dropdown list, radio button list, or button list/grid for company selection
We'd still allow company selection via URL param so bookmarks etc could be company specific for login.
- Another feature that I think is even more important for first time users is being able to auto redirect to setup.pl if there are no companies already defined
If doing that redirect it would be via a warning page explaining this is a first time setup thing and normally you need to use the setup url for admin
A completed and authenticated login is required first (after all we are authenticating against a role so we should be able to login without specifying a company db.
Once the login is authenticated then the admin db is queried for what companies are available to the authorised user


# Security Implications
- A completed and authenticated login is required first (after all we are authenticating against a role so we should be able to login without specifying a company db).
- Once the login is authed then the admin db is queried for what companies are available to the authorized user
- it's probably a case of all users get read access to it (admin db),  and admin users have write access
- Normal users probably need to be denied direct access to the db, and only have a limited number of stored procs that they can access. such as....
  - ListAvailableCompanies()
  - ChangePassword()
  - GetConfigValue(key)
  - 
- One public function should be available even with out authentication
  - GetInstanceConfig(instance, key)
  (provide access to "public" information such as what port an instance will run on.)

# Affected Workflows
I think these workflows would move to the admin DB.
- Post login (pre normal UI display so we can select an available company)
- User (Role) Creation, Deletion, Password Changes
- Instance level config retrieval (sysconfig.pm)
for this I'd think it just becomes an additional layer. ie: we first load defaults, then the admin db, then ledgersmb.conf then Environment variables
That results in sane overrides
- Instance level config setting
This is an all new layer. It's currently handled by manually editing 
  - ledgersmb.conf
  - systemd service file
  - other server specific files as a sysadmin may have created
- DB Creation
- DB Import# 

When importing existing DB's I'd expect setup.pl to handle setting some sane values for the admin DB
- user to company mapping can be obtained from the existing DB
- company to instance mapping would default to all companies in all instances unless manual config changes are made.

