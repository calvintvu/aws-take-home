## Authentication and Authorization

- Authentication = Identity
- Authorization = Permission

## Identity Groups

- Customer App A
  - App A Tenant
  - Can self-service
  - Can reach
  - Can reach Commercial + GovCloud
- Customer App B
  - App B Tenant
  - Can self-service
  - Can reach Commercial + GovCloud
- Supplier App
  - Supplier App Tenant
  - Users must be approved
  - Can reach GovCloud
- Internal Apps
  - Single Sign-On
  - Onboarded by IT/HR
  - Can reach Commercial + GovCloud

## ITAR Authorization

- Only authorized US persons or people covered by an export license can view ITAR data
- Upon approval, an admin can set a flag such as `itar_authorized` in our database
- GovCloud backend checks for a user's ITAR authorization on every ITAR request

## Frontend Apps

Generally try to avoid building your own authentication/authorization service due to significant engineering overhead.

We can use an authentication vendor for users to be able to login. This service should also handle credentials such that we do not have to store it ourselves, assuming the vendor is also compliant in terms of security. We can also store metadata such as usernames and display names in our database to render on the frontend. Identity data is not ITAR technical data, so external vendors should be ok.

We should also use an authorization vendor to handle user permissions within our app. An authorization vendor should essentially boil down to a policy spreadsheet that specifies what actions a user can perform (i.e. can they read a resource?). This will allow our app to give fine-grained access to resources within the app.

When a user logs in, the frontend redirects the user to the app's identity provider login page. Once a user is authenticated, whenever a user makes a request within the app, the backend will also make a request to our authorization vendor and check if the user can perform the action they just activated. Avoid leaking any ITAR metadata in these requests and use generic IDs.

## User Flow

1. The user logs in and gets in memory token
2. Frontend sends that token with every request to the backend (`Authorization: Bearer`)
3. The backend checks token
4. Browser enforces CORs and denies request if allow list does not include frontend's domain (i.e. `app.example.com` calling `api.gov.example.com`)

## Securing Communication

- Frontend to backend: HTTPS + bearer token + CORS (for multiple backends across different domains)
- Backend to AWS services: EKS Pod Identity
- GovCloud to commercial: the mutual TLS certificate from `architecture.md`

### Cloud (developer access)

- Developers sign in with `aws sso login` through IAM Identity Center, which gives temporary credentials for a permission set in a specific account.
- Each partition has its own Identity Center instance, both connected to the company's workforce identity provider, so developers keep a single login (i.e. Google Workspace)
- Permission sets are assigned per environment account: `PowerUser` vs `Admin`
- GovCloud accounts are only assigned to a US-persons group, so developers outside it cannot see or access GovCloud at all.
