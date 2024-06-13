```mermaid
flowchart LR
clientApp(client archive app)-->|LOGIN|supabase.users[(supabase.users)]-->prismic[(prismic.clientPage)]-->clientApp(client archive app)-->|SUBMIT|supabase.submissions[(supabase submissions)]

```

## Supabase:
* 4 tables: Users, Companies, Design Submissions, *Auth Users<br>
--Auth Users not public facing - only used for user login
* Every User entry is associated to a Companies entry
* Steps:
* * Create a Supabase user login with an email address
* * Create a Companies entry for the company if one does not already exist
* * Create a Users entry for the email address, and tie it to a Companies entry ID.  Give the Users entry a unique "handle" - typically the Company name with hyphens instead of spaces and no special characters (i.e. write out "and" instead of using an ampersand).  If the company has multiple locations with different users, include the location as part of the Company entry (home-depot-los-angeles).
<br><br>

## Prismic:
* Holds Design Archive and Catalog groups of entries that are displayed to the user on login
<br><br>

## Clients App:
* Lives on clients.andersonsupply.com - has two main features:
** Design Archive - displays a gallery of all prior designs that users can make selections from and send in via submission.  This is used to let ABDS team know which out of commision designs have interest in being re-used again.
** Catalogs - displays a gallery of all of the available PDFs for the Client.
<br><br>

## Catalogs:
1. Client visits App at 'clients.andersonsupply.com'
2. Client logs in with their provided email and password credentials
3. App checks the Supabase Users database to validate their sign in info, and picks up their Prismic handle
4. App sends the Prismic Handle to Prismic to fetch the corresponding Catalogs Page, with associate Catalog Units
5. App loads the Client Catalogs Page using the data fetched from Prismic
<br><br>
## Design Archive:
1. Client visits App at 'clients.andersonsupply.com'
2. Client logs in with their provided email and password credentials
3. App checks the Supabase Users database to validate their sign in info, and picks up their Prismic Page Slug
4. App sends the Prismic Page Slug to Prismic to fetch the Client Archive Page associated with it
5. App loads the Client Archive Page using the data fetched from Prismic
6. Client makes selections of their designs in the app
7. Client proceeds to input their info and notes
8. Client submits their selection and info
9. App posts the submission to a table in Supabase