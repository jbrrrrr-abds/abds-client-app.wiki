```mermaid
flowchart LR
clientApp(client archive app)-->|LOGIN|supabase.users[(supabase.users)]-->prismic[(prismic.clientPage)]-->clientApp(client archive app)-->|SUBMIT|supabase.submissions[(supabase submissions)]

```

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