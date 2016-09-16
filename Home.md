
# teamleader.api Module
> Teamleader API Wrapper class



## Data
- `amount = 100` 
- `base_url = 'https://www.teamlea...` 

## teamleader.api.Teamleader Objects



##### `__init__(self, api_group, api_secret)` 



##### `add_company(self, name, email=None, vat_code=None, telephone=None, country=None, zipcode=None, city=None, street=None, number=None, website=None, description=None, account_manager_id=None, local_business_number=None, business_type=None, language=None, tags=[], payment_term=None, automerge_by_name=False, automerge_by_email=False, automerge_by_vat_code=False, custom_fields={})` 

> Adding a company to Teamleader.
> 
>         Args:
>             name: string
>             email: string
>             vat_code: string
>             telephone: string
>             country: string: country code according to ISO 3166-1 alpha-2. For Belgium: "BE"
>             zipcode: string
>             city: string
>             street: string
>             number: string
>             website: string
>             description: string
>             account_manager_id: ID: id of the user.
>             local_business_number: string containing the local business number (KVK in the Netherlands)
>             business_type: string containing the company type (eg NV, BVBA,..)
>             language: string: language code according to ISO 639-1. For Dutch: "NL"
>             tags: list of tags. Existing tags will be reused, other tags will be automatically created
>                 for you.
>             payment_term: 0D / 7D / 10D / 15D / 21D / 30D / 45D / 60D / 30DEM / 60DEM / 90DEM. Default: 30D
>             automerge_by_name: True/False If this flag is set to True, Teamleader will merge this info
>                 into an existing company with the same name, if it finds any.
>             automerge_by_email: True/False If this flag is set to True, Teamleader will merge this info
>                 into an existing company with the same email address, if it finds any.
>             automerge_by_vat_code: True/False If this flag is set to True, Teamleader will merge this info
>                 into an existing company with the same VAT code, if it finds any.
>             custom_fields: dict with keys the IDs of your custom fields and values the value to be set.
> 
>         Returns:
>             ID of the contact that was added.



##### `add_contact(self, forename, surname, email, salutation=None, telephone=None, gsm=None, website=None, country=None, zipcode=None, city=None, street=None, number=None, language=None, gender=None, date_of_birth=None, description=None, newsletter=None, tags=[], automerge_by_name=False, automerge_by_email=False, custom_fields={}, tracking=None, tracking_long=None)` 

> Adding a contact to Teamleader.
> 
>         Args:
>             forename: string
>             surname: string
>             email: string
>             salutation: string
>             telephone: string
>             gsm: string
>             website: string
>             country: string: country code according to ISO 3166-1 alpha-2. For Belgium: "BE"
>             zipcode: string
>             city: string
>             street: string
>             number: string
>             language: string: language code according to ISO 639-1. For Dutch: "NL"
>             gender: M/F/U
>             date_of_birth: datetime.date object
>             description: background information on the contact
>             newsletter: True/False
>             tags: list of tags. Existing tags will be reused, other tags will be
>                 automatically created for you.
>             automerge_by_name: True/False If this flag is set to True, Teamleader will merge this
>                 info into an existing contact with the same forename and surname, if it finds any.
>             automerge_by_email: True/False If this flag is set to True, Teamleader will merge this
>                 info into an existing contact with the same email address, if it finds any.
>             custom_fields: dict with keys the IDs of your custom fields and values the value to be set.
>             tracking string: title of the activity
>             tracking_long string: description of the activity
> 
>         Returns:
>             ID of the contact that was added.



##### `delete_company(self, company_id)` 

> Deleting a company.
> 
>         Args:
>             company_id: integer: ID of the company



##### `delete_contact(self, contact_id)` 

> Deleting a contact.
> 
>         Args:
>             contact_id: integer: ID of the contact



##### `get_business_types(self, country)` 

> Getting all possible business types for a country.
> 
>         Args:
>             country: country code according to ISO 3166-1 alpha-2. For Belgium: "BE"
> 
>         Returns:
>             List of names of business types (legal structures) a company can have
>             within a certain country.



##### `get_companies(self, query=None, modified_since=None, filter_by_tag=None, segment_id=None, selected_customfields=[])` 

> Searching Teamleader companies.
> 
>         Args:
>             query: string: a search string. Teamleader will try to match each part of the
>                 string to the company name and email address.
>             modified_since: integer: Unix timestamp. Teamleader will only return companies that
>                 have been added or modified since that timestamp.
>             filter_by_tag: string: Company tag. Teamleader will only return companies that
>                 have the tag.
>             segment_id: integer: The ID of a segment created for companies. Teamleader will
>                 only return companies that have been filtered out by the segment settings.
>             selected_customfields: list of the IDs of the custom fields you wish to select
>                 (max 10).
> 
>         Returns:
>             Iterator over the companies found.



##### `get_company(self, company_id)` 

> Fetching company information.
> 
>         Args:
>             company_id: integer: ID of the company
> 
>         Returns:
>             Dictionary with company details.



##### `get_contact(self, contact_id)` 

> Fetching contact information.
> 
>         Args:
>             contact_id: integer: ID of the contact
> 
>         Returns:
>             Dictionary with contact details.



##### `get_contacts(self, query=None, modified_since=None, filter_by_tag=None, segment_id=None, selected_customfields=[])` 

> Searching Teamleader contacts.
> 
>         Args:
>             query: string: a search string. Teamleader will try to match each part of the
>                 string to the forename, surname, company name and email address.
>             modified_since: integer: Unix timestamp. Teamleader will only return contacts that
>                 have been added or modified since that timestamp.
>             filter_by_tag: string: Company tag. Teamleader will only return companies that
>                 have the tag.
>             segment_id: integer: The ID of a segment created for contacts. Teamleader will
>                 only return contacts that have been filtered out by the segment settings.
>             selected_customfields: list of the IDs of the custom fields you wish to select
>                 (max 10).
> 
>         Returns:
>             Iterator over the contacts found.



##### `get_contacts_by_company(self, company_id)` 

> Getting all contacts related to a company.
> 
>         Args:
>             company_id: integer: the ID of the company
> 
>         Returns:
>             Iterator over the contacts found.



##### `get_departments(self)` 

> Getting all departments.
> 
>         Returns:
>             List of dicts containing ID's and names of all departments in your account.



##### `get_segments(self, object_type)` 

> Getting segments.
> 
>         Args:
>             object_type: pick one option - crm_companies, crm_contacts, crm_todos,
>                 crm_callbacks, crm_meetings, inv_invoices, inv_creditnotes, pro_projects,
>                 sale_sales or ticket_tickets.
> 
>         Returns:
>             List of dicts containing ID's and names of relevant segments in your account.



##### `get_tags(self)` 

> Getting all tags.
> 
>         Returns:
>             List of dicts containing ID's and names of all tags in your account.



##### `get_users(self, show_inactive_users=False)` 

> Getting all users.
> 
>         Args:
>             show_inactive_users: 0/1 If this flag is set to 1, Teamleader will
>                 return also return inactive users
> 
>         Returns:
>             List of dicts containing ID's and real names of all users.



##### `link_contact_company(self, contact_id, company_id, function=None)` 

> Deleting a contact.
> 
>         Args:
>             contact_id: integer: ID of the contact
>             company_id: integer: ID of the company
>             function: string: the job title the contact holds at the company (eg: HR manager)



##### `unlink_contact_company(self, contact_id, company_id)` 

> Deleting a contact.
> 
>         Args:
>             contact_id: integer: ID of the contact
>             company_id: integer: ID of the company



##### `update_company(self, company_id, track_changes=True, name=None, email=None, vat_code=None, telephone=None, country=None, zipcode=None, city=None, street=None, number=None, website=None, description=None, account_manager_id=None, local_business_number=None, business_type=None, language=None, payment_term=None, tags=[], del_tags=[], custom_fields={})` 

> Updating company information.
> 
>         Args:
>             company_id: integer: ID of the company
>             track_changes: True/False: if set to True, all changes are logged and visible to users
>                 in the web-interface
>             name: string
>             email: string
>             vat_code: string
>             telephone: string
>             country: string: country code according to ISO 3166-1 alpha-2. For Belgium: "BE"
>             zipcode: string
>             city: string
>             street: string
>             number: string
>             website: string
>             description: string
>             account_manager_id: ID: id of the user.
>             local_business_number: string containing the local business number (KVK in the Netherlands)
>             business_type: string containing the company type (eg NV, BVBA,..)
>             language: string: language code according to ISO 639-1. For Dutch: "NL"
>             payment_term: 0D / 7D / 10D / 15D / 21D / 30D / 45D / 60D / 30DEM / 60DEM / 90DEM. Default: 30D
>             tags: list of tags. Existing tags will be reused, other tags will be automatically created
>                 for you.
>             del_tags: list of tags to remove.
>             custom_fields: dict with keys the IDs of your custom fields and values the value to be set.



##### `update_contact(self, contact_id, track_changes=True, forename=None, surname=None, email=None, telephone=None, gsm=None, website=None, country=None, zipcode=None, city=None, street=None, number=None, language=None, gender=None, date_of_birth=None, description=None, tags=[], del_tags=[], custom_fields={}, linked_company_ids=None)` 

> Updating contact information.
> 
>         Args:
>             contact_id: integer: ID of the contact
>             track_changes: True/False: if set to True, all changes are logged and visible to users
>                 in the web-interfae
>             forename: string
>             surname: string
>             email: string
>             telephone: string
>             gsm: string
>             website: string
>             country: string: country code according to ISO 3166-1 alpha-2. For Belgium: "BE"
>             zipcode: string
>             city: string
>             street: string
>             number: string
>             language: string: language code according to ISO 639-1. For Dutch: "NL"
>             gender: M/F/U
>             date_of_birth: datetime.date object
>             description: background information on the contact
>             newsletter: True/False
>             tags: list of tags to add. Existing tags will be reused, other tags will be
>                 automatically created for you.
>             del_tags: list of tags to remove.
>             custom_fields: dict with keys the IDs of your custom fields and values the value to be set.


