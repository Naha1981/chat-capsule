# Christmas Portrait Studio — Conversation Archive

**Date:** 6 December 2026  
**Purpose:** Shareable project context for Instinct AI and Google Gemini.

> This is a structured archive of the conversation's decisions and instructions, not a verbatim export of the ChatGPT interface.

## 1. Business concept

Build a WhatsApp-first digital portrait business for the Christmas 2026 season, selling personalised AI-generated artwork to individuals, couples, families and pet owners. Digital delivery only at launch; printing and framing are excluded.

## 2. Product catalogue discussed

Initial proposed test prices (not verified market prices):
- Self-Hug Portrait — R149
- Pet Portrait / My Best Friend — R149
- Pet Parent / Me & My Pet — R199
- Couple Portrait — R199
- Family Portrait — R249 (initially up to three people)
- Pet Family — R249 (up to three pets)
- Forever in My Heart memorial portrait — R199

Pet-owner positioning: “Your pet isn't just a pet. They're family.” Also offer a gift voucher so a recipient can submit their own pet photograph later.

## 3. Self-Hug Portrait production concept

Use two reference images:
- Artistic reference: original image showing a person in colour being embraced by an oversized monochrome charcoal drawing of the same person.
- Identity reference: customer's photograph.

Generate a premium, photorealistic portrait:
- Customer in full colour in the foreground.
- Oversized monochrome charcoal/pencil drawing of the same person behind, gently embracing them.
- Warm beige plaster wall, natural soft lighting and realistic shadows.
- Preserve the customer's facial identity, skin tone, hairstyle and distinguishing features.
- Portrait orientation, 2:3 aspect ratio.
- No text, signature, logo or watermark in the original artwork; add any text separately if needed.

Quality checks: facial resemblance, correct number of subjects, natural hands/arms/paws, realistic proportions, convincing embrace and professional composition. Regenerate failed results. Human quality review before customer delivery.

## 4. Customer journey

1. Customer discovers the product on Facebook or Instagram.
2. Customer contacts the business through WhatsApp.
3. WhatsApp flow explains products/prices and collects customer details, product choice, photograph and processing consent.
4. Create a unique order ID.
5. Send Yoco payment link.
6. Verify payment from Yoco records (never rely on a screenshot).
7. Generate artwork.
8. Inspect quality and create watermarked preview.
9. Send preview to customer.
10. Record approval or revision request.
11. After approval, deliver clean high-resolution artwork through WhatsApp.
12. Record delivery and request a review.

Payment before production. Do not use customer images for marketing without separate permission. Keep images private and apply a clear retention/deletion policy.

## 5. Chosen automation stack and responsibilities

- **Buffer:** Schedule and publish approved Facebook and Instagram content.
- **Instinct AI:** Overall business operator, project manager, researcher, developer and exception handler. Can write code and build internal apps. Coordinates workflows and reports results.
- **Google Gemini Tasks:** Specialist worker for research, content generation, image generation/editing, image quality checks and Google Workspace tasks.
- **Google Apps Script:** Integration glue; checks authorised Gmail drafts, sends approved task messages, updates Sheets and runs scheduled checks.
- **Gmail:** Task handoff and reporting channel.
- **Zernio:** WhatsApp customer conversations, order intake, approved automated replies and order status messages.
- **Google Sheets:** Authoritative business register.
- **Google Drive:** Private storage for reference images, customer photos, generated artwork, previews and final files.
- **Yoco:** Payment collection and source of truth for payment status.

Avoid duplicating the same function across multiple tools.

## 6. Gemini → Gmail → Apps Script → Instinct bridge

Proposed sequence:
1. Gemini completes a task or creates an authorised task draft.
2. Draft subject uses a predictable format, e.g. `NahaLabs-TASK | ORDER-0001 | GENERATE-PORTRAIT`.
3. Apps Script checks Gmail drafts on a time-driven trigger (e.g. every five minutes).
4. Script validates the task type and checks that the task is authorised in Sheets.
5. Script sends the approved message to Instinct's dedicated email address and records dispatch to prevent duplicates.
6. Instinct performs the authorised task and emails a completion report, evidence and file links.
7. Sheets records the outcome.

Do not execute arbitrary instructions or code merely because they appear in an email. Use an allowlist of task types, unique task IDs, approval status, duplicate-dispatch protection and an activity log.

## 7. Google Sheets workbook

Create a workbook named **Christmas Portrait Studio — Business Control Centre**, with tabs:
- Dashboard
- Customers
- Orders
- Products
- Payments
- Production
- Marketing
- Prospects
- Task Queue
- Activity Log

Every order gets a unique ID such as `CPS-00001`. Suggested order statuses:
New enquiry → Photograph received → Payment requested → Payment verified → Generation in progress → Quality check → Preview sent → Customer approval → Final artwork delivered → Order completed.

## 8. Reusable operating workflows

### A. Daily marketing
Instinct plans campaign work and researches audiences; Gemini drafts captions and creates sample artwork; Sheets tracks content and approval; Buffer schedules approved Facebook/Instagram posts; Instinct checks publication status and reports issues.

### B. Customer and partner prospecting
Instinct researches relevant pet-owner communities, local pet shops, groomers, photographers, gift shops and animal organisations. Gemini drafts personalised outreach. Sheets tracks prospects, contact details, outreach, responses and follow-ups. Respect platform rules; no unsolicited mass messaging or unauthorised scraping.

### C. WhatsApp order intake
Zernio welcomes customers, explains products, collects order details and photographs, obtains processing consent, creates an order reference, updates Sheets and sends payment instructions.

### D. Payment
Use Yoco payment links. Verify payment in Yoco records before changing the order to PAID and triggering production. Later, a server-side Yoco Checkout API integration and verified webhooks can automate confirmation. Never expose Yoco secret keys in browser code.

### E. Artwork production
Gemini receives an authorised paid-order task, generates the actual image, performs initial checks and saves the file in Drive. Instinct verifies that the expected output exists and updates the order. A human reviews identity resemblance and quality before proof delivery.

### F. Proof, approval and delivery
Create a watermarked preview; send via Zernio; record approve/revision response; route revisions back to Gemini; deliver the clean high-resolution file only after approval; record delivery and request a review.

### G. Daily management
Instinct reports new leads, paid orders, gross revenue, outstanding payments, production backlog, approvals, deliveries, conversion rate, average order value, revisions and errors. Figures must come from Sheets and verified Yoco records.

## 9. Open-source tools considered

- **n8n:** Potential self-hosted workflow automation and integration engine. Add only when hosting and operational complexity justify it.
- **Postiz:** Potential self-hosted social publishing alternative to Buffer.
- **Mixpost:** Another social management option, but its free Lite version does not provide Instagram publishing.

Initial recommendation: start with Buffer, Sheets and Apps Script. Do not operate multiple social schedulers at once.

## 10. Autonomy and approval boundaries

Instinct may automatically research, draft marketing, update Sheets, handle approved routine WhatsApp replies, generate artwork for verified paid orders, prepare previews, publish pre-approved scheduled posts and report results.

Owner approval required for:
- Changing product prices.
- Spending money on advertising.
- Refunds.
- Changing Yoco payout details.
- New subscriptions or paid infrastructure.
- Material changes to customer-facing claims or policies.

Never delegate account passwords, OTPs, payout control or unrestricted financial authority. Never claim an action succeeded without evidence.

## 11. Build programme

**Phase 1 — Foundation:** Sheets control centre, Drive folders, product catalogue, Yoco payment links and Buffer accounts.

**Phase 2 — Customer automation:** Zernio WhatsApp intake, order references, photo/consent capture and payment instructions.

**Phase 3 — AI workers:** Gemini production tasks, Instinct operator instructions, Gmail-to-Instinct bridge, reporting and duplicate-dispatch protection.

**Phase 4 — End-to-end:** Verified Yoco payment events, paid-order image generation, quality review, preview/approval flow, final delivery and daily reporting.

## 12. End-to-end acceptance test

Prove one complete test order:
- Customer discovers the product on Instagram.
- Contacts the business on WhatsApp.
- Submits a photograph and consent.
- Pays through Yoco.
- Payment is independently verified.
- Gemini generates the actual artwork.
- Quality is reviewed.
- Customer receives and approves a preview.
- Final artwork is delivered.
- Every step is recorded in Sheets.

Only after this works reliably should the business increase automation or order volume.
