# Listing Studio

Listing Studio helps jewellery sellers turn a shared SKU catalogue into Excel listing files for Meesho and Flipkart. Enter a product once, choose the seller accounts that carry it, and download a separate workbook for each account to upload to the marketplace.

## Prepare a listing

1. In **Ecommerce accounts**, add the seller accounts you want to list under.
2. In **Global SKUs**, create a product with its catalogue SKU and attributes. Add up to eight public HTTPS image URLs, with the primary image first. If a seller account uses a different SKU, add an account-specific mapping.
3. In **Bulk listing**, choose a marketplace, category, and template version. Select up to five active accounts and up to 50 product rows. Fill in shared values, then apply any account-specific mappings or field overrides.
4. Save the draft to resume later, or validate the rows and export. Each workbook keeps the source template's formatting, dropdowns, and guidance sheets. Use **Listing history** to download a previous export or retry a failed one.

## Marketplace support

| Marketplace | Seller accounts and SKU mappings | Bundled XLSX templates |
| --- | --- | --- |
| Meesho | Supported | Earring, mangalsutra, pendant, and ring, each in v1 and v2 |
| Flipkart | Supported | Earring, mangalsutra, pendant, and toe ring, each in v1 |
| Amazon | Supported | None available |

The Flipkart toe-ring workbook contains catalogue fields only. For all Flipkart exports, review the original workbook guidance for conditionally required fields before uploading.

## Run locally

Use Node.js 22.12 or later and pnpm 10.11.0. Run the commands from the repository root.

1. Install the workspace dependencies.

   ```sh
   pnpm install --frozen-lockfile
   ```

2. Create an empty PostgreSQL development database or Neon branch. Set the connection string, frontend origin, and two independent signing secrets in the terminal that will run the API. This PowerShell example generates secrets for the current session.

   ```powershell
   $env:DATABASE_URL = 'postgresql://USER:PASSWORD@HOST:5432/DATABASE'
   $env:CLIENT_URL = 'http://localhost:3000'
   $env:JWT_SECRET = node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
   $env:JWT_REFRESH_SECRET = node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
   ```

   To enable verification and password-reset emails, also set `EMAIL_HOST`, `EMAIL_USER`, `EMAIL_PASS`, and `EMAIL_FROM`. Set `EMAIL_PORT` if your SMTP provider uses a port other than 587.

3. Apply the checked-in Drizzle migration to the empty development database.

   ```sh
   pnpm --dir Backend exec drizzle-kit migrate
   ```

4. Start the API in the configured terminal and Vite in a second terminal.

   ```sh
   # Terminal 1
   node Backend/index.js
   ```

   ```sh
   # Terminal 2
   pnpm --dir Frontend dev
   ```

   Open [Listing Studio on localhost](http://localhost:3000). Vite forwards `/api` requests to Express on port 3001. To check that the API is reachable and has loaded its configuration, open the [health endpoint](http://localhost:3000/api/health).

## Development commands

| Command | Purpose |
| --- | --- |
| `pnpm test` | Run the Node.js test suite. The database integration test runs when `DATABASE_URL` is set. |
| `pnpm --dir Frontend lint` | Run ESLint on the frontend. |
| `pnpm build` | Type-check the frontend and build its production assets. |
| `pnpm worker:check` | Check the Cloudflare Worker bundle after building the frontend. |
| `pnpm templates:build` | Rebuild the template registry and embedded workbook data from the source spreadsheets. |

## Project layout and hosting

- [Frontend](./Frontend/) contains the React, TypeScript, and Vite application.
- [Backend](./Backend/) contains the Express API, PostgreSQL schema, Drizzle migrations, and workbook export code.
- [data](./data/) holds the source spreadsheets. [bulk-listing](./bulk-listing/) holds the generated schemas and workbook bytes used by the app.
- [tests](./tests/) covers workbook generation, export downloads, image URLs, authentication, and workspace operations.

In production, one Cloudflare Worker serves the frontend and API. Neon PostgreSQL stores workspace records and exported workbooks, so sellers can download their files again from history. For Worker configuration, runtime secrets, and deployment checks, see the [hosting guide](./HOSTING.md#hosting-step-by-step).
