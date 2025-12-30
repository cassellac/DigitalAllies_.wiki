Notion Contact Form CMS Integration
Last updated on 10242025

Here’s a clean, reliable way to set up your Contact form backend so submissions sync into your “Forms Database” in Notion. I’m assuming “Firns” was a typo and you meant your page titled “Forms Database.”(https://www.notion.so/Forms-Database-295fc742b9f780729e3aec312ff1038d?pvs=21)

Recommended approach (simple, reliable, future‑proof)
Use a hosted form that can POST data to an automation bridge.
The automation creates a new item in your Notion Forms Database and maps each field.
Keep your Notion schema stable so mappings don’t break.
Below are three solid implementations, from no‑code to code‑light. Pick the one that best fits your stack.

Option A — Native Notion Form embedded on your Super site
Best for: Fastest setup, all‑Notion workflow

Create your Forms Database schema in Notion
Properties to include:
Name (title)
Email (email)
Message (text)
Source Page or UTM fields (text)
Consent / Opt‑in (checkbox)
Submitted At (date)
Keep property names stable to avoid remapping later.(https://www.notion.com/help/data-sources-and-linked-databases)
Build the form in Notion and connect it to your database
In Notion, use the form builder and map questions to your database properties.
Set “Anyone with the link can submit.”(https://docs.super.so/notion-forms)
Embed the Notion form on your Contact page in Super
Copy the form’s share link and paste it into your Contact page as an embed.
Publish in Super and test a submission.(https://docs.super.so/notion-forms)
Pros

Fast, no extra tools
Data lands directly in your Notion database
Considerations

Webhook/automation extras may be limited compared to third‑party form tools. If you want webhooks or payments on top of Notion forms, NoteForms shows what’s possible in that ecosystem.(https://noteforms.com/notion-form/how-to-integrate-webhooks-with-notion-form) You also recently received an email about NoteForms’ advanced features (payments, subforms, duplicate prevention) if you need them later.(https://mail.notion.so/inbox/1990633e59bc9d14)
Option B — Third‑party forms + no‑code automation (Zapier / Make / n8n)
Best for: More control, validations, spam protection, and extra routing

Keep the same Forms Database schema as above in Notion.(https://www.notion.com/help/data-sources-and-linked-databases)
Pick a form tool and embed it on the Contact page \
Examples commonly used with Notion:
Webflow forms with Zapier/Make pipelines (https://zapier.com/apps/notion/integrations/webflow/1330179/submit-webflow-forms-and-update-corresponding-notion-database-items)
Google Forms routed to Notion via Zapier (https://zapier.com/apps/google-forms/integrations/notion/1589989/update-notion-database-items-with-new-google-forms-form-responses)
Fillout, Jotform,[ forms.app](http://forms.app/), Elfsight, HeyForm, Tripetto, etc. All can send to Notion.(https://zapier.com/apps/fillout/integrations/notion/255618758/update-notion-database-items-with-new-submissions-from-fillout-forms)
Create the automation
Zapier example:
Trigger: New form submission
Action: Notion → “Create Data Source Item” or “Create Page,” map each form field to the corresponding Notion property.(https://zapier.com/apps/formsapp/integrations/notion/1214862/add-new-form-submissions-to-notion-as-database-items)
Make or n8n example:
Trigger: Webhook node receiving the form POST
Transform fields as needed
Action: Notion “Create Page” into your Forms Database.(https://n8n.io/workflows/5505-capture-website-form-submissions-to-notion-crm-database)
Test and harden
Submit test entries
Validate required fields, spam controls, and error handling
Lock down who can add new data sources to your DBs during API migration windows per Notion’s guidance (if you’re using integrations actively).(https://mail.notion.so/inbox/199365baa273ab23)
Pros

Flexible, resilient, easy to extend with notifications and tagging
Good spam protection and analytics
Considerations

Small monthly cost for form/automation tools
Option C — Custom serverless endpoint + Notion API
Best for: Full control, minimal recurring cost, developer‑friendly

Keep the same Forms Database schema in Notion.(https://www.notion.com/help/data-sources-and-linked-databases)
Create an internal Notion integration \
Generate a Notion Integration token and share the Forms Database with the integration.(https://developers.notion.com/docs/getting-started)
Build a lightweight POST endpoint
Host as a serverless function (Netlify/Cloudflare/Pages)
On POST, validate data, then call Notion’s API to create a page in the Forms Database.(https://www.netlify.com/blog/form-handling-nextjs-notion)
Point your Contact form at this endpoint
Use fetch/XHR or a static form backend that forwards to your function
Pros

Lowest ongoing cost
Maximum control over validation, spam checks, and custom logic
Considerations

Requires basic coding and deployment
Minimal “Forms Database” schema to use
Name: title
Email: email
Message: text
Consent: checkbox
Source Page: text
Submitted At: date
Optional

Status: status (New, Reviewed, Replied)
Tags: multi_select
UTM Campaign/Source/Medium: text
Quick decision guide
Want the fastest path all in Notion? Use Notion’s native forms embedded via Super.(https://docs.super.so/notion-forms)
Want better spam tools and conditional logic? Use a hosted form plus Zapier/Make/n8n to Notion.(https://zapier.com/apps/formsapp/integrations/notion/1214862/add-new-form-submissions-to-notion-as-database-items)
Want full control and low recurring cost? Use a custom serverless endpoint with the Notion API.(https://www.netlify.com/blog/form-handling-nextjs-notion)
If you tell me which route you prefer, I’ll outline the exact field mappings and the step‑by‑step for your stack, and we can lock in the schema before you wire it up.

Short answer: not reliably. Native Notion forms live inside Notion and are meant to be used on Notion-hosted pages or tools that can render Notion content. GitHub Pages can’t run server code and most browsers will block embedding Notion pages/forms in an external site due to framing headers. So on a static GitHub Pages site, a Notion-native form is not a dependable solution. Option C is the right call.(https://developers.notion.com/docs/getting-started)

Here’s the lean, proven setup for Option C on a static site

Create a Notion integration and share your Forms Database with it
Create an internal integration and grab the secret.
Share the “Forms Database” with that integration so it can create pages.(https://developers.notion.com/docs/getting-started)
Host a tiny POST endpoint on a serverless platform
Use Cloudflare Workers, Netlify Functions, Vercel Functions, or[ Fly.io](http://fly.io/).
GitHub Pages can’t host server functions, so you need one of the above to receive submissions and talk to the Notion AP (https://www.netlify.com/blog/form-handling-nextjs-notion)
Point your Contact form to that endpoint
Your HTML form action posts to[ https://your-endpoint.example/submit](https://your-endpoint.example/submit).
The function validates inputs, adds spam checks, and calls Notion “Create Page” with field mappings for your Forms Database.
Lock in a stable schema
Keep property names stable to avoid breakage when mapping request fields to Notion properties.
Security and reliability essentials

Never expose the Notion secret in the browser. Keep it only in your serverless environment variables.(https://developers.notion.com/docs/getting-started)
Add spam defenses: honeypot field, time-to-complete check, optional hCaptcha/Turnstile.
CORS: allow only your domain.
Graceful failure path with user-friendly message and logging.
If you want, I can provide:

A copy-paste Cloudflare Worker or Netlify Function that maps Name, Email, Message, Consent, Source Page, Submitted At into your “Forms Database”
The exact curl test and the HTML form snippet wired to that endpoint
Confirm which serverless you prefer (Cloudflare Workers, Netlify, or Vercel) and I’ll drop in the ready-to-deploy function plus your field mappings.

Great — here’s a ready-to-deploy Vercel setup for Option C.

1) Environment variables in Vercel
Add these in your Vercel project Settings → Environment Variables:

NOTION_TOKEN = your Notion Internal Integration secret
NOTION_DATABASE_ID = your Forms Database ID
ALLOWED_ORIGIN =[ https://yourdomain.com](https://yourdomain.com/)
Redeploy after saving.

2) API route: Next.js App Router (app/api/contact/route.ts)
If you’re using pages/api, I’ve included that version below too.

app/api/contact/route.ts


`const notionEndpoint = '&lt;https://api.notion.com/v1/pages>';`

`const dbId = process.env.NOTION_DATABASE_ID!;`

`const token = process.env.NOTION_TOKEN!;`

`const allowedOrigin = process.env.ALLOWED_ORIGIN!;`

`function isSpam(body: Record&lt;string, any>) {`

	`// Honeypot: trap should be empty`

	`if (body.trap && String(body.trap).trim() !== '') return true;`

	`// Simple length checks`

	`if ((body.message || '').length > 5000) return true;`

	`return false;`

`}`

`export async function OPTIONS() {`

	`return new NextResponse(null, {`

		`status: 204,`

		`headers: {`

			`'Access-Control-Allow-Origin': allowedOrigin,`

			`'Access-Control-Allow-Methods': 'POST, OPTIONS',`

			`'Access-Control-Allow-Headers': 'Content-Type',`

			`'Access-Control-Max-Age': '86400',`

		`},`

	`});`

`}`

`export async function POST(req: Request) {`

	`const origin = req.headers.get('origin') || '';`

	`if (!origin.startsWith(allowedOrigin)) {`

		`return new NextResponse('Forbidden', { status: 403 });`

	`}`

	`let data: any;`

	`try {`

		`data = await req.json();`

	`} catch {`

		`return NextResponse.json({ ok: false, error: 'Invalid JSON' }, { status: 400 });`

	`}`

	`// Basic validation`

	`const name = String([data.name](&lt;http://data.name>) || '').trim();`

	`const email = String([data.email](&lt;http://data.email>) || '').trim();`

	`const message = String(data.message || '').trim();`

	`const consent = Boolean(data.consent);`

	`const sourcePage = String(data.sourcePage || '').trim();`

	`const submittedAt = new Date().toISOString();`

	`if (!name || !email || !message) {`

		`return NextResponse.json({ ok: false, error: 'Missing required fields' }, { status: 422 });`

	`}`

	`if (isSpam(data)) {`

		`return NextResponse.json({ ok: true, spam: true });`

	`}`

	`// Notion create page`

	`const payload = {`

		`parent: { database_id: dbId },`

		`properties: {`

			`// Adjust property keys to match your Forms Database`

			`Name: { title: [{ text: { content: name } }] },`

			`Email: { email },`

			`Message: { rich_text: [{ text: { content: message.slice(0, 2000) } }] },`

			`Consent: { checkbox: consent },`

			`'Source Page': sourcePage ? { rich_text: [{ text: { content: sourcePage } }] } : undefined,`

			`'Submitted At': { date: { start: submittedAt } },`

			`Status: { status: { name: 'New' } }, // optional if you add a Status property`

		`},`

	`};`

	`const res = await fetch(notionEndpoint, {`

		`method: 'POST',`

		`headers: {`

			`Authorization: `Bearer ${token}`,`

			`'Content-Type': 'application/json',`

			`'Notion-Version': '2022-06-28',`

		`},`

		`body: JSON.stringify(payload),`

	`});`

	`if (!res.ok) {`

		`const text = await res.text();`

		`return NextResponse.json({ ok: false, error: 'Notion error', details: text }, { status: 502 });`

	`}`

	`return NextResponse.json({ ok: true });`

`}````

`Pages Router equivalent (pages/api/contact.ts)`

`import type { NextApiRequest, NextApiResponse } from 'next';`

`const notionEndpoint = '<[https://api.notion.com/v1/pages>](https://api.notion.com/v1/pages%3E)';`

`const dbId = process.env.NOTION_DATABASE_ID!;`

`const token = process.env.NOTION_TOKEN!;`

`const allowedOrigin = process.env.ALLOWED_ORIGIN!;`

`function isSpam(body: Record<string, any>) {`

`if (body.trap && String(body.trap).trim() !== '') return true;`

`if ((body.message || '').length > 5000) return true;`

`return false;`
`}`

`export default async function handler(req: NextApiRequest, res: NextApiResponse) {`

`if (req.method === 'OPTIONS') {`

	`res.setHeader('Access-Control-Allow-Origin', allowedOrigin);`

	`res.setHeader('Access-Control-Allow-Methods', 'POST, OPTIONS');`

	`res.setHeader('Access-Control-Allow-Headers', 'Content-Type');`

	`return res.status(204).end();`

`}`

`if (req.method !== 'POST') return res.status(405).end();`

`res.setHeader('Access-Control-Allow-Origin', allowedOrigin);`

`const origin = req.headers.origin || '';`

`if (!origin.startsWith(allowedOrigin)) return res.status(403).end('Forbidden');`

`let data: any = req.body;`

`if (typeof data === 'string') {`

	`try { data = JSON.parse(data); } catch { return res.status(400).json({ ok: false, error: 'Invalid JSON' }); }`

`}`

`const name = String([data.name](&lt;http://data.name>) || '').trim();`

`const email = String([data.email](&lt;http://data.email>) || '').trim();`

`const message = String(data.message || '').trim();`

`const consent = Boolean(data.consent);`

`const sourcePage = String(data.sourcePage || '').trim();`

`const submittedAt = new Date().toISOString();`

`if (!name || !email || !message) return res.status(422).json({ ok: false, error: 'Missing required fields' });`

`if (isSpam(data)) return res.status(200).json({ ok: true, spam: true });`

`const payload = {`

	`parent: { database_id: dbId },`

	`properties: {`

		`Name: { title: [{ text: { content: name } }] },`

		`Email: { email },`

		`Message: { rich_text: [{ text: { content: message.slice(0, 2000) } }] },`

		`Consent: { checkbox: consent },`

		`'Source Page': sourcePage ? { rich_text: [{ text: { content: sourcePage } }] } : undefined,`

		`'Submitted At': { date: { start: submittedAt } },`

		`Status: { status: { name: 'New' } },`

	`},`

`};`

`const r = await fetch(notionEndpoint, {`

	`method: 'POST',`

	`headers: {`

		`Authorization: `Bearer ${token}`,`

		`'Content-Type': 'application/json',`

		`'Notion-Version': '2022-06-28',`

	`},`

	`body: JSON.stringify(payload),`

`});`

`if (!r.ok) {`

	`const text = await r.text();`

	`return res.status(502).json({ ok: false, error: 'Notion error', details: text });`

`}`

`return res.status(200).json({ ok: true });`
`}`



`### **3) HTML for your GitHub Pages site**`

`<form id="contact" novalidate>`

`&lt;input type="text" name="name" placeholder="Your name" required />`

`&lt;input type="email" name="email" placeholder="Your email" required />`

`&lt;textarea name="message" placeholder="How can we help?" required>&lt;/textarea>`

`&lt;!-- honeypot: keep hidden with CSS -->`

`&lt;input type="text" name="trap" tabindex="-1" autocomplete="off" style="position:absolute;left:-9999px" />`

`&lt;label>`

	`&lt;input type="checkbox" name="consent" /> I agree to be contacted`

`&lt;/label>`

`&lt;button type="submit">Send&lt;/button>`

`&lt;p id="status" role="status" aria-live="polite">&lt;/p>`
`</form>`

`<script>`

`const endpoint = 'https://your-vercel-app.vercel.app/api/contact';`

`document.getElementById('contact').addEventListener('submit', async (e) => {`

`e.preventDefault();`

`const form = e.currentTarget;`

`const data = Object.fromEntries(new FormData(form).entries());`

`data.consent = !!data.consent;`

`data.sourcePage = location.href;`

`const res = await fetch(endpoint, {`

	`method: 'POST',`

	`headers: {'Content-Type':'application/json'},`

	`body: JSON.stringify(data)`

`});`

`const msg = document.getElementById('status');`

`if (res.ok) {`

	`const json = await res.json();`

	`msg.textContent = json.spam ? 'Thanks!' : 'Thanks—message sent.';`

	`form.reset();`

`} else {`

	`msg.textContent = 'Sorry, something went wrong. Please try again.';`

`}`
`});`

`</script>`



`### **4) Notion Forms Database schema**`

`Create these properties exactly as named:`



`* Name: title`
`* Email: email`
`* Message: text or rich_text`
`* Consent: checkbox`
`* Source Page: text or rich_text`
`* Submitted At: date`
`* Status: status with options New, Reviewed, Replied (optional)`

Share the database with your Notion integration.


### **5) Quick test**

Replace env vars locally and run:

[https://www.notion.so/digitalallies/296fc742b9f7804b84d1c0cc32b68c4c?source=copy_link#296fc742b9f780f0879af01c501f4dc7](https://your-vercel-app.vercel.app/api/contact)

[-H 'Origin: <https://yourdomain.com>' \](https://your-vercel-app.vercel.app/api/contact)

[-H 'Content-Type: application/json' \](https://your-vercel-app.vercel.app/api/contact)

[-d '{](https://your-vercel-app.vercel.app/api/contact)

["name":"Test User",](https://your-vercel-app.vercel.app/api/contact)

[ "email":"test@example.com",](https://your-vercel-app.vercel.app/api/contact)

["message":"Hello from cURL",](https://your-vercel-app.vercel.app/api/contact)

["consent": true,](https://your-vercel-app.vercel.app/api/contact)

["sourcePage":"<https://yourdomain.com/contact>",](https://your-vercel-app.vercel.app/api/contact)

["trap":""](https://your-vercel-app.vercel.app/api/contact)

[}'](https://your-vercel-app.vercel.app/api/contact)


Would you like me to:



* Generate a minimal repo structure you can copy into your project
* Or adjust the code to your exact property names if they differ from the above?

Absolutely. Here’s how the integration works end‑to‑end and how to set it up as a separate Vercel‑hosted repo that your GitHub Pages site can post to.


### **What this integration is doing**



* Your static site (GitHub Pages) submits contact data to a Vercel API route.
* That API route validates the payload, runs spam checks, and then calls the Notion API to create a new item in your Forms Database.
* This keeps your Notion secret and database ID on the server only, never exposed in the browser.(https://developers.notion.com/docs/getting-started)


### **High‑level architecture**



* Frontend: Static HTML/JS on GitHub Pages posts JSON to[ https://your-vercel-app.vercel.app/api/contact](https://your-vercel-app.vercel.app/api/contact)
* Backend: Vercel serverless function receives the POST, uses NOTION_TOKEN and NOTION_DATABASE_ID, and writes the row to Notion.
* Storage: Your Notion “Forms Database” receives each submission as a new page.


### **Repo layout (separate Vercel project)**

Use one of these, depending on Next.js router style. Either works fine.

App Router



* app/
    * api/
        * contact/
            * route.ts
* package.json
* tsconfig.json
* [README.md](http://README.md)

Pages Router



* pages/
    * api/
        * contact.ts
* package.json
* tsconfig.json
* [README.md](http://README.md)

Key points:



* route.ts or contact.ts holds the serverless endpoint logic I shared.
* No need to host a UI in this repo. It’s just your API.


### **Environment variables (set on Vercel)**



* NOTION_TOKEN: Your Notion internal integration secret
* NOTION_DATABASE_ID: Your Forms Database ID
* ALLOWED_ORIGIN: Your site origin (for CORS), for example[ https://digitalallies.net](https://digitalallies.net)

Notes:



* After creating the Notion integration, “Share” your Forms Database with that integration so it can write to it.(https://developers.notion.com/docs/getting-started)
* Database ID is the long ID in the database URL.


### **CORS and security**



* The API route checks the Origin header and only allows requests from ALLOWED_ORIGIN.
* Add a honeypot field and simple heuristics in the function to discard bots.
* Never put NOTION_TOKEN in client‑side code. Keep it only in Vercel env vars.(https://developers.notion.com/docs/getting-started)


### **Mapping to Notion**



* The endpoint maps fields like name, email, message, consent, sourcePage, submittedAt to properties:
    * Name → title
    * Email → email
    * Message → rich_text
    * Consent → checkbox
    * Source Page → rich_text or text
    * Submitted At → date
    * Status → status (optional)
* Adjust property names in the payload to match your exact property keys in the Forms Database.


### **Wiring from your GitHub Pages site**



* Your contact form JS uses fetch to POST JSON to the Vercel endpoint.
* Include a hidden “trap” input for the honeypot.
* Add sourcePage = location.href so you can see where the submit came from.


### **Testing checklist**



* curl: Send a sample POST with Origin set to your domain and verify a new page appears in Notion.
* Property mapping: If any property names differ, update the payload keys in the API route.
* Error handling: Confirm you return a friendly message on failure and log details in the serverless function.


### **Deployment flow**



1. Create the minimal API repo with the route.ts/contact.ts file and package.json. \

2. Push to GitHub and import into Vercel as a new project. \

3. Add NOTION_TOKEN, NOTION_DATABASE_ID, ALLOWED_ORIGIN in Vercel → Settings → Environment Variables. \

4. Deploy. Confirm the endpoint URL and test with curl or Postman. \

5. Update your GitHub Pages contact form JS to target the new endpoint. \


If you’d like, I can:



* Generate a minimal repository scaffold you can paste into a new repo
* Align the code to your exact property names in your Forms Database
* Provide a curl command tailored to your final Vercel URL and domain[text](url)