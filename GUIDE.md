# Setup Guide: Building a WhatsApp Sales Assistant

Meta changes its dashboard labels from time to time. If a button name differs, look for the closest match.

## 1. Before you start

- A Facebook account and a Meta business portfolio
- A phone number for the business that can receive an SMS or call (a test number is provided for development)
- n8n reachable over public HTTPS
- Airtable and Google AI Studio accounts

## 2. Create the Meta app

1. Go to https://developers.facebook.com/apps and register as a developer.
2. Click **Create App**, enter the app name and email.
3. Choose the WhatsApp use case.
4. Select or create a business portfolio and finish.
5. Open **API Setup** and connect a WhatsApp Business Account.
6. Note the **Phone Number ID** and **WhatsApp Business Account ID**.
7. Add your own number as a test recipient and send the sample message.

The token shown on this page is temporary and is only suitable for testing.

## 3. Permissions

| Permission | Why it is needed |
|---|---|
| `whatsapp_business_messaging` | Send and receive messages and media |
| `whatsapp_business_management` | Manage the business account, numbers and templates |
| `business_management` | Access business portfolio assets |

For your own business, you get these by selecting them when generating a system user token (next step). If your app will serve other businesses, you need Advanced Access through **App Review**, along with business verification.

## 4. Generate a permanent token

1. Open **Meta Business Settings** > **Users** > **System users**.
2. Click **Add** and create a system user with the Admin role.
3. Click **Assign Assets**. Select your app and enable **Manage app** (full control). Also assign your WhatsApp Business Account with full control.
4. Click **Generate token** and select your app.
5. Choose the expiry period.
6. Select the three permissions listed above.
7. Copy the token immediately and store it safely. It is shown only once.

## 5. Prepare Airtable

Create a base with two tables.

**product**: `Product_ID`, `Title`, `Size`, `Gender`, `Condition`, `Starting_Price`, `Minimum_Price`, `Status` (Available or Sold), `Main_Image`, `Extra_Images`, `Video` (the last three are attachment fields)

**Conversations**: `Customer_Phone`, `Human_Takeover` (checkbox)

Create a personal access token at https://airtable.com/create/tokens with `data.records:read`, `data.records:write` and `schema.bases:read`, limited to this base. The base ID (starts with `app`) and table IDs (start with `tbl`) appear in the browser address bar.

## 6. Configure n8n

1. Import both files from `workflows/`.
2. Create credentials for Airtable and Google Gemini and select them in the nodes.
3. Replace the placeholders:

| Placeholder | Value |
|---|---|
| `YOUR_WHATSAPP_ACCESS_TOKEN` | System user token |
| `YOUR_PHONE_NUMBER_ID` | From API Setup |
| `YOUR_AIRTABLE_BASE_ID` | Airtable base ID |
| `YOUR_PRODUCT_TABLE_ID` | Products table ID |
| `YOUR_CONVERSATIONS_TABLE_ID` | Conversations table ID |
| `YOUR_..._WORKFLOW_ID` | Pick the workflow from the list in each tool node |

It is safer to store the token in an n8n **Header Auth** credential (name `Authorization`, value `Bearer <token>`) than to type it into each HTTP node.

4. Create the two missing sub-workflows:
   - **Close Sale** receives `product_id`, `agreed_price`, `customer_name`, `city`, `delivery_address`, `customer_phone`. It should save the order and mark the product Sold. The imported node has trailing spaces in some input names, so re-map the inputs after selecting your workflow.
   - **Human Takeover** receives `customer_phone`, `customer_name`. It should tick `Human_Takeover` and notify the owner.

## 7. Connect the webhook

Meta first verifies your address with a GET request. The main workflow only handles POST, so add verification:

1. Add a second **Webhook** node: method `GET`, path `whatsapp`, respond using a **Respond to Webhook** node.
2. Add an **If** node that checks `{{ $json.query['hub.verify_token'] }}` equals a secret word you choose.
3. On the true branch, add **Respond to Webhook** with response type Text and body `{{ $json.query['hub.challenge'] }}`.
4. Activate the workflow and copy the **Production URL**.
5. In the Meta app, open **WhatsApp** > **Configuration**. Enter the URL and your verify token, then click **Verify and save**.
6. Under webhook fields, subscribe to **messages**.

## 8. Test

1. Activate both workflows.
2. Send a text message from your test recipient number.
3. Ask for a size, then pictures, then send a voice note.
4. Check the n8n **Executions** tab for errors.

## 9. Going live

- Add and verify your real business number.
- Add a payment method and check Meta's current WhatsApp pricing.
- Publish the app (switch it to Live mode).
- Free-form replies are allowed only within 24 hours of the customer's last message. After that, use an approved message template.
- Follow the WhatsApp Business Messaging Policy.
- Validate the `X-Hub-Signature-256` header using your App Secret so that others cannot send fake requests to your webhook.

## Common problems

| Problem | Check |
|---|---|
| Webhook verification fails | Workflow is active, Production URL used, verify token matches |
| No messages arrive | `messages` field subscribed, app subscribed to the business account |
| Error 401 | Token expired or missing permissions |
| Message not delivered on test number | Recipient added to the allowed list |
