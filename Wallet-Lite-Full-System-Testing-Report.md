# System Testing Report

###### DO NOT FEED THIS TO AN AI TO GENERATE YOUR REPORT.

## 1. Test Plan

### 1.1 Authentication and Registration

| Choice 1 | Choice 2 | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| Valid login credentials | Valid account | Account credentials are available. | User authenticated successfully. | 200 |
| Missing or invalid authentication data | Required field missing or invalid credential | Base URL and API key are configured. | Request rejected with the relevant validation/authentication error. | As recorded in the test cases |
| Valid registration data | Valid customer, agent, or merchant role | Base URL and API key are configured. | Account registered successfully. | 201 |
| Registration data with validation error | Invalid role, PIN, duplicate email/phone, short password, or invalid phone | Base URL and API key are configured. | Request rejected with the relevant validation error. | As recorded in the test cases |

### 1.2 Wallet and Transaction Operations

| Operation | Preconditions | Expected Response | Expected Status |
|---|---|---|---|
| Retrieve wallet and wallet statement | Authenticated eligible account | Wallet or ledger information returned. | As recorded in the test cases |
| Retrieve transactions, transaction details, or timeline | Authenticated account with applicable access | Matching transaction information returned, or an appropriate authorization/not-found error. | As recorded in the test cases |
| Cash-in, cash-out, send money, merchant payment, and refund | Required account roles, authentication, balance, and transaction data are available. | Transaction processed or rejected with the recorded validation response. | As recorded in the test cases |
| Payment request operations | Authenticated customer and applicable payment request data | Payment request created, retrieved, or rejected with the recorded response. | As recorded in the test cases |

### 1.3 KYC and Dispute Operations

| Operation | Preconditions | Expected Response | Expected Status |
|---|---|---|---|
| Submit and review KYC | Customer or admin account as applicable | KYC submission or review result returned. | As recorded in the test cases |
| Create and resolve disputes | Applicable merchant payment and authenticated customer/admin | Dispute created, reviewed, or resolved according to its state. | As recorded in the test cases |

---

## 2. Test Cases

The following index lists the Test IDs found in the supplied testing evidence. The complete original test evidence—including preconditions, steps, expected and actual results, request IDs, transaction IDs, and verdicts—is retained in the detailed evidence section below. Where the source did not provide a field, no value has been invented.

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| `b1a70d` | Test Case 1: Health Check | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `86d98f` | Test Case 2: Admin Login | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `2db1cf` | Test Case 3: Get Me | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `65e50c` | Test Case 4: Get Me - Missing Token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `90bb98` | Test Case 5: Login - Wrong Password | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `0ca48f` | Test Case 6: Login - Missing Password | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `5d74d8` | Test Case 7: Login - Missing Email | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `7b009e` | Test Case 8: Register New Customer | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `0e03cd` | Test Case 9: Register Customer with Missing Password | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `9f2ba7` | Test Case 12: Registration with Invalid Role | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `93aaec` | Test Case 13: Registration with Invalid PIN | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `06204a` | Test Case 14: Registration with Duplicate Email | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c080bd` | Test Case 15: Registration with Duplicate Phone Number | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c8a5ef` | Test Case 16: Successful Agent Registration | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `0a7fc9` | Test Case 17: Successful Merchant Registration | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `61801e` | Test Case 18: Successful Customer PIN Change | `POST /me/pin` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `e1d3f8` | Test Case 19: Change PIN with Incorrect Current PIN | `POST /me/pin` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d93bd9` | Test Case 20: Change PIN Using Same Current and New PIN | `POST /me/pin` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f98b89` | Test Case 21: Change PIN (Invalid New PIN Length) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `ff8b65` | Test Case 22: Change PIN (Missing New PIN) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `ae52ea` | Test Case 23: Change PIN (Missing Current PIN) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `72a2d810` | Test Case 24: Get Customer Wallet | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `9f3774` | Test Case 25: Get Customer Wallet (Missing Token) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f2c789` | Test Case 26: Get Wallet (Admin Account) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `0c17c6` | Test Case 28: Get Customer Wallet Statement (Missing Token) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `5c4e38` | - Request ID: 7631e081-7aa9-44e4-8e3d-b0e7555c4e38 | `GET /transactions` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3bd55` | - Error: Missing token | `GET /transactions?sort_by=invalid` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b51c33` | Test Case 32: Get Customer Transactions (Invalid Sort Parameter) | `GET /transactions?sort_by=invalid` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `e19a38` | Test Case 37: Load Agent Float | `POST /admin/agents/:id/float` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `a1064a` | Test Case 38: Login Agent | `POST /auth/login` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `bf6a55` | Test Case 39: Agent Cash-in | `POST /transactions/cash-in` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b8d89e` | Test Case 40: Get Transaction by ID | `GET /transactions/:id` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b413f8` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `33759ee9` | Error	Transaction not found | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `7db4f3` | Error	Transaction not found | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `52841ea4` | Request	43 - Login Merchant | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b4cb93` | Request	43 - Login Merchant | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `1c5627` | Test Case 48: Get Transaction Timeline (Not Found) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `9ba495d9` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `9a13e5` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f994ce60` | Error	filter_field and filter_value must be provided together | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `8f9e41` | Error	filter_field and filter_value must be provided together | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `ba2f67c6` | Error	Admin accounts do not have a wallet | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `1fce4c` | Error	Admin accounts do not have a wallet | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `a156e2cb` | Monthly Usage	0 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `12f4a2` | Monthly Usage	0 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `df2f23` | Request	58 - Get Customer Wallet (Invalid Token) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `2031c965` | Max Balance	null | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c81918` | Max Balance	null | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `62ffe5b3` | Max Balance	null | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `2b7136` | Max Balance	null | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `716758` | Actual Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d9ea3dd4` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `988f20` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `ef4cda9f` | Error	filter_field and filter_value must be provided together | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f45fcc` | Error	filter_field and filter_value must be provided together | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `15b9a6b2` | Timeline Events	1 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `47e634` | Timeline Events	1 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d497c953` | Timeline Events	1 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `398572` | Timeline Events	1 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `eee0ab96` | Timeline Events	1 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `8909f` | Timeline Events	1 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `fcaaf4c1` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `80d131` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `da6a8c` | Actual Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `484f7101` | Error	Transaction not found | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c20e72` | Error	Transaction not found | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `6cf06509` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c18c21` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `8b922ca9` | Actual Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `cbff37cf` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `18adf8` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `261127` | Actual Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `96575e12` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `18aeff` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `5bbb0508` | Error	filter_field and filter_value must be provided together | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d141c6` | Error	filter_field and filter_value must be provided together | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `6b87ff2d` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `2aea4f` | Error	sort_by must be asc or desc | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `ee41b914` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3ad3c5` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `593227e6` | Request	106 - Get Transaction by ID (Valid Customer Access) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c20f2f` | Request	106 - Get Transaction by ID (Valid Customer Access) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `98b39916` | Request	107 - Get Transaction by ID (Valid Agent Access) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `7c8a5b` | Request	107 - Get Transaction by ID (Valid Agent Access) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `a1214493` | Request	108 - Get Transaction by ID (Admin Account) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `519591` | Request	108 - Get Transaction by ID (Admin Account) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `cccf8e2b` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `71f854` | Error	Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `5e5f5696` | Actual Error	Invalid token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `a8147e` | Actual Error	Invalid token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `04885673` | Request	 - Customer Merchant Payment (Valid Data) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `7cde4e` | Request	 - Customer Merchant Payment (Valid Data) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d3737b87` | Fee Returned	250 poisha (৳2.50) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `68e6182a` | Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c41ed9` | Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `0657c9c7` | Remaining Refundable Amount	25000 poisha | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b2b8bd` | Remaining Refundable Amount	25000 poisha | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b30e5b29` | Request	119 - Refund Merchant Payment (Remaining Amount) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `bc25f212` | Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b835a5` | Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `254b3c1c` | Timeline Refund Events	2 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `419021` | Timeline Refund Events	2 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `823061` | Error Message	Refund amount exceeds the refundable balance | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `909681` | Agent  Credit	10,700 poisha = ৳107 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `a53502` | Script Tests	2/2 Passed | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `382663` | Script Tests	2/2 Passed | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `6091d7` | Error	agentPhone, amount and pin are required | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d3462` | Error	agentPhone, amount and pin are required | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3f4241` | Error	amount must be a positive integer (poisha) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `755a96` | Error	Agent not found | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f8a78c` | Error	Cash-out target must be an agent account | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `77dddb` | Error	Incorrect PIN | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b48c10` | Error	amount must be at least 1000 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `e983fb` | Error	Insufficient balance | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d8a5eb` | KYC Status	unverified | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `2629f5` | - Agent Balance: 421,900 poisha | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `58b9f2` | Create Payment Request | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `be82f7` | Transaction ID	null | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d410c7` | - Payer: Bob | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `90c906` | Actual Result: Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `fd7ea4` | - Error: Payment request not found | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3d4e56` | - Test Case ID: fd7ea4 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `efe1d8` | Get Payment Requests with Invalid Sort | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `a6c399` | Test Case: Get Payment Requests Filtered by Amount | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `e5fb6c` | Test Case: Create New Payment Request | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `21fba2` | Test Case: Verify New Payment Request Details | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f4e9caad` | Test Case	Missing Amount | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `5a3c42` | Test Case	Missing Amount | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `588af2` | Actual Response	payerPhone and amount are required | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `46d1c612` | Actual Response	payerPhone and amount are required | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3aa50a` | Invalid Expiry Time | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `bac536` | Long Note Validation | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `9050ea` | Payment Request with Excessive Expiry | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `56fb11` | Request Name	Send Money - Valid Transaction | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `01e354` | Actual Fee	500 poisha | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `a81041` | Test Name	Send Money Below Minimum Amount | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `73a116` | Test Name	Send Money to Own Account | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `de91aa` | Test Name	Send Money to Agent Account | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f43a0cfa` | Test Name	Send Money to Agent Account | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `182b44` | Test Name	Send Money with Long Reference | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `2d6a38` | - Total Debit: 1500 poisha (15) | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3d14ff` | - Response: Per-transaction limit exceeded | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `8c5a81` | KYC Status: 200 0k | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3e4e2d` | - KYC Status: submitted | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b35755` | - Response: Missing token | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `b85e98` | - Response: nidNumber must be 10, 13 or 17 digits | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `d7d680` | - Response: dateOfBirth must be a valid date in YYYY-MM-DD format | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `e5b58b` | - Reviewed At: 2026-12-14T14:52:25.432Z | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `0e0854` | - Account Tier: FULL | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c098d6` | - Response: Transaction has already been fully refunded | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `44972e` | - Rejection Reason: NID photo unreadable | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c46100` | - Tier: BASIC | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `4d844430` | Transaction Type	merchant_payment | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `4d2128` | Refunded Amount	0 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `f36205` | Refunded Amount	0 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `aeb20d33` | Admin Review Dispute | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `127a3e` | Refunded Amount	0 | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `3d1495f9` | Resolution Note	Partial refund approved | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c7835af9` | Refund Transaction ID	3d1495f9-ce13-4fee-bd02-f8bba4493fda | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `931fa823` | Resolution Note	Partial refund approved | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `168336` | Resolution Note	Partial refund approved | `Not specified in supplied record` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `ecf9c2` | Parent Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e | `GET /wallet` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `1fcdcf` | Parent Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e | `GET /wallet` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `64b2b6` | - Verdict: PASS | `GET /wallet` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `c802a1` | Dispute Owner	Mina | `GET /disputes/:id` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `189db3` | Only customer accounts can submit KYC | `POST /kyc` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `4866ca` | KYC Under-18 Validation | `POST /kyc` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `34b677` | Duplicate NID Validation | `POST /kyc` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `54f9ec` | Endpoint	POST /kyc | `POST /kyc` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `34509f` | Response: KYC is already verified | `POST /kyc` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `5723cd` | Change PIN With Invalid New PIN | `POST /me/pin` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `1f5f20` | Change PIN With Missing Fields | `POST /me/pin` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `00705a` | Change PIN Same as Current PIN | `POST /me/pin` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `7fc035` | Registration with Password Below Minimum Length | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |
| `5ea447` | Register Customer with Invalid Phone Number | `POST /auth/register` | See full source evidence below. | See full source evidence below. | See full source evidence below. | See full source evidence below. | See source evidence below. |

### 2.1 Complete Test Execution Evidence

The following is the complete content of the supplied testing report, retained so that no recorded test result or evidence is silently omitted.

<details>
<summary>Full Testing Report Source Content</summary>

Test Case 1: Health Check

 Test ID: b1a70d
 Short Title: Health Check
re-condition:Postman environment is configured with valid Base URL and API key.
Steps: Send a GET request to `/_internal/health`.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Verdict: Pass

 Test Case 2: Admin Login

Test ID: 86d98f
Short Title: Admin Login with Valid Credentials
Pre-condition: Valid Admin credentials are available.
Steps: Send a POST request to `/auth/login` with valid Admin email and password.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Verdict: Pass

Test Case 3: Get Me

Test ID: 2db1cf
Short Title: Get Logged-in User Information
Pre-condition: Admin is successfully logged in and JWT token is available.
Steps: Send a GET request to `/me` with a valid Bearer token.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Verdict: Pass

Test Case 4: Get Me - Missing Token

Test ID: 65e50c
Short Title: Access User Information Without Token
Pre-condition: Valid Base URL and API key are configured.
Steps: Send a GET request to `/me` without an Authorization header.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Verdict: Pass

Test Case 5: Login - Wrong Password

Test ID: 90bb98
Short Title: Login with Wrong Password
Pre-condition: Admin email is available.
Steps: Send a POST request to `/auth/login` with the correct email and an incorrect password.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Verdict: Pass

Test Case 6: Login - Missing Password

Test ID: 0ca48f
Short Title: Login Without Password
Pre-condition: Admin email is available.
Steps: Send a POST request to `/auth/login` without the password field.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Verdict: Pass

Test Case 7: Login - Missing Email

Test ID:5d74d8
Short Title: Login Without Email
Pre-condition: Admin password is available.
Steps: Send a POST request to `/auth/login` without the email field.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Verdict: Pass
Test Case 8: Register New Customer

Test ID: 7b009e
Short Title: Register Customer with Valid Information
Pre-condition: Valid Base URL and API key are configured in Postman.
Steps: Send a POST request to `/auth/register` with valid name, unique email, valid phone number, password, PIN and customer role.
Expected Status Code:201 Created
Actual Status Code: 201 Created
Expected Result: A new customer account is created successfully.
Actual Result: Customer Mina Rahman was created with active status and unverified KYC status.
Verdict: Pass
Test Case 9: Register Customer with Missing Password

Test ID: 0e03cd
Short Title: Registration with Missing Password
Pre-condition: Valid Base URL and API key are configured in Postman.
Steps: Send a POST request to `/auth/register` without providing the password field.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the registration request and return a missing required fields error.
Actual Result: The API returned the expected error message: `name, email, phone, password, pin and role are required`.
Verdict: Pass
 Test Case 12: Registration with Invalid Role

Test ID: 9f2ba7
Short Title: Register User with Invalid Role
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `Register User (Invalid Role)` request.
  2. Select `POST /auth/register`.
  3. Provide valid name, unique email, phone number, password and PIN.
  4. Set the role to `admin`.
  5. Send the request.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the registration because `admin` is not an allowed registration role.
Actual Result: The API returned the error message: `role must be one of customer, agent, merchant`.
Verdict: Pass
Test Case 13: Registration with Invalid PIN

Test ID: 93aaec
Short Title: Register Customer with Invalid PIN
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `Register Customer (Invalid PIN)` request.
  2. Select `POST /auth/register`.
  3. Provide valid name, unique email, phone number and password.
  4. Enter a 4-digit PIN: `1234`.
  5. Set the role to `customer`.
  6. Send the request.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the registration because the PIN must contain exactly 5 digits.
Actual Result: The API returned `PIN must be exactly 5 digits`.
Verdict:Pass
Test Case 14: Registration with Duplicate Email

Test ID:06204a
Short Title: Register Customer with Existing Email
Pre-conditions: A customer account with email `mina20261210@example.com` already exists.
Steps:
  1. Open the `Register Customer (Duplicate Email)` request.
  2. Select `POST /auth/register`.
  3. Enter the previously registered email.
  4. Provide a new valid phone number and other valid registration details.
  5. Send the request.
Expected Status Code: 409 Conflict
Actual Status Code: 409 Conflict
Expected Result: The API should reject registration because the email is already registered.
Actual Result:The API returned `Email already in use`.
Verdict:Pass

Test Case 15: Registration with Duplicate Phone Number

Test ID: `c080bd`
Short Title: Register Customer with Existing Phone Number
Pre-conditions: A customer account with phone number `01987654621` already exists.
Steps:
  1. Open the `14 - Register Customer (Duplicate Phone)` request.
  2. Select `POST /auth/register`.
  3. Enter a new unique email address.
  4. Enter the previously registered phone number.
  5. Provide valid name, password, PIN and role.
  6. Send the request.
Expected Status Code: 409 Conflict
Actual Status Code: 409 Conflict
Expected Result: The API should reject registration because the phone number is already registered.
Actual Result: The API returned `Phone already in use`.
Verdict: Pass
 Test Case 16: Successful Agent Registration

Test ID: `c8a5ef`
Short Title: Register Agent with Valid Data
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `15 - Register Agent (Valid Data)` request.
  2. Select `POST /auth/register`.
  3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.
  4. Set the role to `agent`.
  5. Send the request.
Expected Status Code: 201 Created
Actual Status Code: 201 Created
Expected Result: The API should successfully register a new agent account.
Actual Result: The API created the agent account and returned role `agent`, status `active` and KYC status `unverified`.
Verdict: Pass


 Test Case 17: Successful Merchant Registration

Test ID: `0a7fc9`
Short Title: Register Merchant with Valid Data
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `16 - Register Merchant (Valid Data)` request.
  2. Select `POST /auth/register`.
  3. Provide a valid name, unique email, valid phone number, password and 5-digit PIN.
  4. Set the role to `merchant`.
  5. Send the request.
Expected Status Code: 201 Created
Actual Status Code: 201 Created
Expected Result:The API should successfully register a new merchant account.
Actual Result:The API created the merchant account and returned role `merchant`, status `active` and KYC status `unverified`.
Verdict: Pass
 Test Case 18: Successful Customer PIN Change

Test ID:61801e
Short Title: Change Customer PIN with Valid Credentials
Pre-conditions: Customer account exists, customer is logged in, and a valid JWT token is configured.
Steps:
  1. Open the ` Change Customer PIN` request.
  2. Select `POST /me/pin`.
  3. Set Authorization type to Bearer Token.
  4. Provide the customer's JWT token.
  5. Enter the correct current PIN: `12345`.
  6. Enter a new 5-digit PIN: `54321`.
  7. Send the request.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Expected Result: The API should successfully change the customer's PIN and return `{"status":"pin changed"}`.
Actual Result: The API returned `{"status":"pin changed"}`.
Verdict: Pass

  Test Case 19: Change PIN with Incorrect Current PIN

Test ID: `e1d3f8`
Short Title: Change PIN Using Incorrect Current PIN
Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`.
- Steps:
  1. Open the `19 - Change PIN (Incorrect Current PIN)` request.
  2. Select `POST /me/pin`.
  3. Set Authorization type to Bearer Token.
  4. Provide the customer's JWT token.
  5. Enter an incorrect current PIN: `11111`.
  6. Enter a new PIN: `67890`.
  7. Send the request.
Expected Status Code:401 Unauthorized
Actual Status Code: 401 Unauthorized
Expected Result: The API should reject the PIN change request because the current PIN is incorrect.
Actual Result: The API returned `Incorrect PIN`.
Verdict: Pass
 Test Case 20: Change PIN Using Same Current and New PIN

Test ID: `d93bd9`
Short Title: Change PIN with Same Current and New PIN
Pre-conditions: Customer is logged in with a valid JWT token. The current PIN is `54321`.
Steps:
  1. Open the `20 - Change PIN (Same Current and New PIN)` request.
  2. Select `POST /me/pin`.
  3. Set Authorization type to Bearer Token.
  4. Provide the customer's JWT token.
  5. Enter the current PIN: `54321`.
  6. Enter the same value as the new PIN: `54321`.
  7. Send the request.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the request because the new PIN must be different from the current PIN.
Actual Result: The API returned `New PIN must be different from the current PIN`.
Verdict: Pass
### Test Case 21: Change PIN (Invalid New PIN Length)
Test Case ID:	f98b89
Expected Status:	400
Actual Status:	400
Expected Result	PIN must be exactly 5 digits
Actual Result	PIN must be exactly 5 digits
Verdict	:PASS

Test Case 22: Change PIN (Missing New PIN)
Test Case ID	ff8b65
Test Title	Change PIN (Missing New PIN)
Expected Status Code	400
Actual Status Code	400
Expected Result	currentPin and newPin are required
Actual Result	currentPin and newPin are required
Verdict	PASS

Test Case 23: Change PIN (Missing Current PIN)
Test Case ID	ae52ea
Test Title	Change PIN (Missing Current PIN)
Expected Status Code	400
Actual Status Code	400
Expected Result	currentPin and newPin are required
Actual Result	currentPin and newPin are required
Verdict	PASS

 
Test Case 24: Get Customer Wallet
Test Case ID:72a2d810
Short Title: Retrieve Customer Wallet Details
Pre-conditions:
 Customer is registered.
Customer is logged in with a valid authentication token.
Steps:
1. Send a GET request to `/wallet`.
2. Include the customer Bearer token in the Authorization header.
3. Include the `X-STQA-Key` header.
4. Send the request.
Expected Status Code: 200 OK
Actual Status Code: 200 OK
Expected Result:
API should successfully return the customer's wallet balance, tier, KYC status, transaction limits, and usage information.
Actual Result:
API successfully returned the customer's wallet information.
- Balance: 0 poisha
- Tier: BASIC
- KYC Status: unverified
- Per Transaction Limit: 500000 poisha
- Daily Limit: 1000000 poisha
- Monthly Limit: 3000000 poisha
- Maximum Balance: 2500000 poisha
- Daily Used: 0 poisha
- Monthly Used: 0 poisha
Verdict: PASS


Test Case 25: Get Customer Wallet (Missing Token)
Test Case ID: 9f3774
Short Title: Retrieve Customer Wallet Without Authentication
Pre-conditions:
- Customer account is registered.
- No Bearer Token is provided.
Steps:
1. Send a GET request to `/wallet`.
2. Set Authorization to No Auth.
3. Include the `X-STQA-Key` header.
4. Send the request.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Expected Result:
API should reject the request and return the error message `Missing token`.
Actual Result:
API returned `Missing token` because no authentication token was provided.
Verdict:PASS


 Test Case 26: Get Wallet (Admin Account)
 Test Case ID:f2c789
Short Title: Access Wallet Using Admin Account
Pre-conditions:
- Admin account is available in the test environment.
- Admin is logged in with a valid authentication token.
Steps:
1. Send a GET request to `/wallet`.
2. Set Authorization to Bearer Token.
3. Provide the Admin authentication token (`{{authToken}}`).
4. Include the `X-STQA-Key` header.
5. Send the request.
Expected Status Code: 403 Forbidden
Actual Status Code: 403 Forbidden
Expected Result:
API should reject the Admin account's wallet request and return `Admin accounts do not have a wallet`.
Actual Result:
API returned `Admin accounts do not have a wallet` with HTTP status 403.
Verdict:PASS


Test Case 27: Get Customer Wallet Statement
Short Title: Retrieve Customer Wallet Statement

Pre-conditions:
- Customer is registered.
- Customer is logged in with a valid authentication token.
Steps:
1. Send a GET request to `/wallet/statement`.
2. Include the customer Bearer token in the Authorization header.
3. Include the `X-STQA-Key` header.
4. Send the request.

Expected Status Code: 200 OK
Actual Status Code: 200 OK
Expected Result:
API should successfully return the customer's wallet ledger entries in an array.
Actual Resul
API returned an empty array (`[]`) with HTTP status 200 OK because no wallet transactions had been recorded.
Verdict: PASS


### Test Case 28: Get Customer Wallet Statement (Missing Token)
Test Case ID: 0c17c6
Short Title: Retrieve Customer Wallet Statement Without Authentication
Pre-conditions:
- Customer account is registered.
- No Bearer Token is provided.
Steps:
1. Send a GET request to `/wallet/statement`.
2. Set Authorization to No Auth.
3. Include the `X-STQA-Key` header.
4. Send the request.
Expected Status Code: 401 Unauthorized
Actual Status Code: 401 Unauthorized
Expected Result:
API should reject the request and return the error message `Missing token`.
Actual Result:
API returned `Missing token` because no authentication token was provided.
Verdict: PASS


Test Case 29: Get Wallet Statement (Admin Account)
- Expected Status: 403 Forbidden
- Actual Status: 403 Forbidden
- Error: Admin accounts do not have a wallet
- Request ID: 7631e081-7aa9-44e4-8e3d-b0e7555c4e38
- Test Case ID: 5c4e38
- Verdict: PASS


### Test Case 30: Get Customer Transactions
Endpoint: GET /transactions
Pre-condition: Customer must be logged in with a valid JWT token.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Send a GET request to `/transactions`.
3. Check the response status and response body.
Expected Status Code:200 OK
Actual Status Code: 200 OK
Expected Result: The API should return an array containing the transactions in which the customer is involved.
Actual Result: The API returned an empty array `[]` because no transactions were available for this customer.
Verdict:PASS


 Request: 31 - Get Customer Transactions (Missing Token)
- Expected Status: 401 Unauthorized
- Actual Status: 401 Unauthorized
- Error: Missing token
- Test Case ID: 3bd55
- Verdict: PASS


### Test Case 32: Get Customer Transactions (Invalid Sort Parameter)
Test Case ID: b51c33
Endpoint: GET /transactions?sort_by=invalid
Pre-condition: Customer must be logged in with a valid JWT token.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Set the query parameter `sort_by` to `invalid`.
3. Send a GET request to `/transactions`.
4. Check the response status and error message.
Expected Status Code: 400 Bad Request
Actual Status Code: 400 Bad Request
Expected Result: The API should reject the invalid sort parameter and return an appropriate error message.
Actual Result:The API returned `"sort_by must be asc or desc"`.
Verdict: PASS



### Test Case 34: Get Customer Transactions (Valid Sort Parameter)
Endpoint: GET /transactions?sort_by=asc
Pre-condition:** Customer must be logged in with a valid JWT token.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Set the query parameter `sort_by` to `asc`.
3. Send a GET request to `/transactions`.
4. Check the response status and response body.
Expected Status Code:200 OK
Actual Status Code: 200 OK
Expected Result: The API should return the customer's transaction list sorted in ascending order.
Actual Result: The API returned an empty array `[]`. No transactions were available for this customer.
Verdict: PASS


Request: 35 - Get Customer Transactions (Valid Filter Field)
- Parameter: filter_field=type, filter_value=send
- Expected Status: 200 OK
- Actual Status: 200 OK
- Response: []
- Test Results: 3/3 Passed
- Verdict: PASS


- Request: 36 - Get Transactions (Admin Account)
- Expected Status: 200 OK
- Actual Status: 200 OK
- Response: []
- Test Results: 3/3 Passed
- Verdict: PASS




### Test Case 37: Load Agent Float
Test Case ID: e19a38
Endpoint: POST /admin/agents/:id/float
Pre-condition:Admin must be logged in, and the target agent must be registered.
Steps:
1. Set the Admin JWT token in the Authorization header.
2. Provide the registered Agent ID in the endpoint URL.
3. Set the amount to 500000 poisha.
4. Send a POST request to load the agent's float.
5. Check the response status and transaction details.
Expected Status Code: 201 Created
Actual Status Code:201 Created
Expected Result:The API should create a float_load transaction and credit the agent's wallet.
Actual Result:The API created a completed float_load transaction for 500000 poisha.
Transaction ID: a3b68fb9-5ddd-47d8-ad57-bcc76c3108ab
Request ID:df5753a1-b681-4845-888f-b9937ee19a38
Verdict: PASS 


### Test Case 38: Login Agent
Test Case ID: a1064a
Endpoint: POST /auth/login
Pre-condition:Agent must be registered with valid login credentials.
Steps:
1. Provide the registered agent email and password.
2. Send a POST request to `/auth/login`.
3. Check the response status and token.
Expected Status Code:200 OK
Expected Result:The API should authenticate the agent and return a JWT token.
Actual Result: The API successfully authenticated the agent and returned a JWT token.
Request ID: 9f878609-065a-46dc-823b-0d4a3aa1064a
verdict: PASS 


### Test Case 39: Agent Cash-in
Test Case ID:bf6a55
Endpoint:POST /transactions/cash-in
Pre-condition:Agent must be logged in with a valid JWT token and have sufficient float balance. Customer must be registered.
Steps:
1. Set the Agent JWT token in the Authorization header.
2. Provide the registered customer's phone number.
3. Enter the amount as 100000 poisha.
4. Enter the agent's valid PIN.
5. Provide an Idempotency-Key header.
6. Send a POST request to `/transactions/cash-in`.
Expected Status Code:201 Created
Actual Status Code:201 Created
Expected Result:The API should create a completed cash-in transaction, debit the agent's wallet, credit the customer's wallet, and calculate the agent commission.
Actual Result: The API created a completed cash-in transaction for 100000 poisha. The agent received a commission of 500 poisha.
transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a
Request ID:84341b44-e7cf-4c0b-b7bc-af6fe5bf6a55
Verdict:PASS



### Test Case 40: Get Transaction by ID
Test Case ID:b8d89e
Endpoint: GET /transactions/:id
Pre-condition: Customer must be logged in, and the transaction must exist and involve that customer.
Steps:
1. Set the Customer JWT token in the Authorization header.
2. Provide the valid Transaction ID in the URL.
3. Send a GET request to `/transactions/:id`.
4. Check the transaction details, ledger entries, and timeline.
Expected Status Code: 200 OK
Actual Status Code:200 OK
Expected Result: The API should return the full transaction object with ledger entries visible to the requester and a chronological timeline.
Actual Result: The API returned the completed cash-in transaction with one customer ledger entry and one timeline event.
Transaction ID:1ce520c1-906f-4c61-ac82-203fc0a1bf2a
Request ID:84d8342-bd6f-49ce-bd3f-df19f4b8d89e
Verdict:PASS 



Request	Get Transaction by ID (Missing Token)
Expected Status	401
Actual Status	401
Error	Missing token
Test Case ID b413f8
Verdict	PASS
Request ID: cd0b6d11-9a38-460a-838c-15d2e7b413f8



Folder	- Wallet
Request	 - Get Transaction by ID (Not Found)
Expected Status	404
Actual Status	404
Error	Transaction not found
Request ID	33759ee9-36dd-4c34-9f5c-f309a77db4f3
Test Case ID 7db4f3
Verdict	PASS

Folder	02 - Authentication
Request	43 - Login Merchant
Expected Status	200
Actual Status	200
Request ID	52841ea4-61d3-4f9c-b94a-2e3f47b4cb93
Test Case ID b4cb93
Token Variable	merchantToken


Folder	03 - Wallet
Request	47 - Get Transaction Timeline (Admin Account)
Expected Status	200
Actual Status	200 OK
Response	Timeline array
Event	completed
Test Results	Passed
Verdict	PASS


Test Case 48: Get Transaction Timeline (Not Found)
Test Case ID:1c5627
Pre-condition:Customer is logged in with a valid token.
Steps:
1. Send a GET request to `/transactions/00000000-0000-0000-0000-000000000000/timeline`.
2. Include the customer Bearer token and X-STQA-Key header.
Expected Status Code:404
Actual Status Code:404
Expected Result: Transaction not found error.
Actual Result:Transaction not found.
Verdict:PASS


Folder	03 - Wallet
Request	49 - Get Wallet Statement (Filter by Transaction ID)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Direction	credit
Amount	100000 poisha
Test Results	3/3 Passed
Verdict	PASS


Request	Get Wallet Statement (Valid Sort Parameter)
Expected Status	200
Actual Response	Ledger Entry Array
Sorting	Ascending (asc)
Verdict	200 OK 


Folder	03 - Wallet
Request	52 - Get Wallet Statement (Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	9ba495d9-95c3-4d57-88f5-70ae0d9a13e5
Test Case ID 	9a13e5
Test Results	2/2 Passed
Verdict	PASS


Folder	03 - Wallet
Request	53 - Get Wallet Statement (Missing Filter Value)
Expected Status	400
Actual Status	400 Bad Request
Error	filter_field and filter_value must be provided together
Request ID	f994ce60-e2a0-444b-8bfe-0b19178f9e41
Test Case ID 8f9e41
Test Results	2/2 Passed
Verdict	PASS


Folder	03 - Wallet
Request	54 - Get Wallet Statement (Descending Sort)
Expected Status	200
Actual Status	Response Array
Sort Parameter	desc
Verdict	Status 200 ok 


older	03 - Wallet
Request	55 - Get Wallet Statement (Invalid Filter Value)
Expected Status	200
Expected Response	Empty Array []
Verdict	PASS


Folder	03 - Wallet
Request	56 - Get Wallet Statement (Admin Account)
Expected Status	403
Actual Status	403 Forbidden
Error	Admin accounts do not have a wallet
Request ID	ba2f67c6-c0db-4e31-a70b-d2e7f81fce4c
Test Case ID 	1fce4c
Test Results	2/2 Passed
Verdict	PASS


Field	Result
Folder	03 - Wallet
Request	57 - Get Customer Wallet (After Cash-in)
Expected Status	200
Actual Status	200 OK
Customer Balance	100000 poisha
Tier	BASIC
KYC Status	unverified
Daily Usage	0
Monthly Usage	0
Request ID	a156e2cb-68b2-4ce7-ae28-5a16eb12f4a2
Test Case ID 12f4a2
Verdict pass

Field	Result
Folder	03 - Wallet
Request	58 - Get Customer Wallet (Invalid Token)
Expected Status	401
Actual Status	401
Test Results	Passed
Verdict	PASS
id df2f23


Folder	03 - Wallet
Request	59 - Get Agent Wallet
Expected Status	200
Actual Status	200 OK
Agent Balance	400500 poisha 
Tier	BASIC
KYC Status	unverified
Max Balance	null
Request ID	2031c965-15d1-4d33-9546-f7fbebc81918
Test Case ID c81918
Verdict	PASS


Request	60 - Get Merchant Wallet
Expected Status	200
Actual Status	200 OK
Merchant Balance	0 poisha 
Tier	BASIC
KYC Status	unverified
Max Balance	null
Request ID	62ffe5b3-41f3-4f22-9c96-351e712b7136
Test Case ID 2b7136
Test Results	Passed
Verdict	PASS

Field	Result
Folder	03 - Wallet
Request	61 - Get Wallet Statement (Agent Account)
Expected Status	200
Actual Status	200 
Ledger Entries	3
Test Results	3/3 Passed



Request	62 - Get Wallet Statement (Merchant Account)
Expected Status	200
Actual Status	200 OK
Response	[]
Test Results	3/3 Passed
Verdict	PASS


Folder	03 - Wallet
Request	63 - Get Wallet Statement (Invalid Token)
Expected Status	401
Actual Status	401
Actual Error	Missing token
Request ID	716758
Test Results	2/2 Passed
Verdict	Inconclusive


Request	64 - Get Customer Transactions (After Cash-in)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Transaction Status	completed
Amount	100000 poisha 
Fee	0
Agent Commission	500 poisha 
Test Results	Passed
Verdict	PASS



Request	65 - Get Agent Transactions
Expected Status	200
Actual Status	200 OK
Total Transactions	2
Cash-in	100000 poisha
Float Load	500000 poisha
Agent Commission	500 poisha
Test Results	Passed
Verdict	PASS


Request	66 - Get Merchant Transactions
Expected Status	200
Actual Status	200 OK
Response	Empty Array []
Test Results	3/3 Passed
Verdict	PASS



Request	67 - Get Transactions (Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	d9ea3dd4-562d-4fda-8c9f-99688f798f20
Test Case ID 988f20
Test Results	2/2 Passed
Verdict	PASS



Request	68 - Get Transactions (Missing Filter Value)
Expected Status	400
Actual Status	400 Bad Request
Error	filter_field and filter_value must be provided together
Request ID	ef4cda9f-ae41-4bf3-98bc-af6151f45fcc
Test Case ID  f45fcc
Test Results	2/2 Passed
Verdict	PASS



Field	Result
Folder	03 - Wallet
Request	69 - Get Transactions (Valid Filter Field)
Expected Status	200
Actual Response	Transaction Array
Transaction Type	cash_in
Transaction Amount	100000 poisha 
Transaction Status	completed
Verdict	PASS



Request	70 - Get Transactions (Valid Descending Sort)
Expected Status	200
Actual Status	200
Response	Transaction Array
Sort Parameter	desc
Test Results pass



Request	71 - Get Transactions (Valid Ascending Sort)
Expected Status	200
Actual Status	200 OK
Sort Parameter	asc
Transaction Type	cash_in
Transaction Status	completed
Test Results	Passed
Verdict	PASS



Request	73 - Get Transactions (Valid Filter by Amount)
Expected Status	200
Actual Status	200 OK
Filter Field	amount
Filter Value	100000 poisha
Transaction Type	cash_in
Test Results	3/3 Passed
Verdict	PASS



Request	74 - Get Transaction by ID (Customer Account)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Transaction Status	completed
Amount	100000 poisha 
Ledger Entries	1
Timeline Events	1
Request ID	15b9a6b2-7337-4e45-ae8a-fd63c247e634
Test Case ID 47e634
Verdict	PASS

Request	75 - Get Transaction by ID (Agent Account)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Amount	100000 poisha
Agent Debit	100000 poisha
Agent Commission	500 poisha
Ledger Entries	2
Timeline Events	1
Request ID	d497c953-5221-468c-95da-eaa29d398572
Test Case ID  398572
Verdict	PASS



Request	77 - Get Transaction by ID (Admin Account)
Expected Status	200
Actual Status	200 OK
Transaction Type	cash_in
Transaction Status	completed
Amount	100000 poisha (৳1,000)
Ledger Entries	4
Timeline Events	1
Request ID	eee0ab96-d4e9-4ebf-8718-d1bc1588909f
Test Case ID  8909f
Test Results	Passed
Verdict	PASS


Request	78 - Get Transaction Timeline (Agent Account)
Expected Status	200
Actual Status	200 OK
Timeline Events	1
Event	completed
Actor Role	agent
Test Results	3/3 
Verdict	PASS


Field	Result
Folder	03 - Wallet
Request	80 - Get Transaction Timeline (Admin Account)
Expected Status	200
Actual Status	200 OK
Timeline Events	1
Event	completed
Actor Role	agent
Test Results	3/3 Passed
Verdict	PASS


Request	81 - Get Transaction Timeline (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	fcaaf4c1-a478-46a2-b30f-9175b880d131
Test Case ID 	80d131
Test Results	Passed
Verdict	PASS


Request	82 - Get Transaction Timeline (Invalid Token)
Expected Status	401
Actual Status	401
Actual Error	Missing token
Request ID	da6a8c
Test Results	2/2 Passed
Verdict	Inconclusive


Request	83 - Get Transaction Timeline (Not Found)
Expected Status	404
Actual Status	404 Not Found
Error	Transaction not found
Request ID	484f7101-01f2-4951-8884-ea0b04c20e72
Test Case ID 	c20e72
Test Results	2/2 Passed
Verdict	PASS


Request	84 - Get Transactions (Filter by Status)
Expected Status	200
Actual Status	200 OK
Filter Field	status
Filter Value	completed
Verdict	PASS


Request	85 - Get Transaction by ID (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	6cf06509-d8ec-4a5e-a068-01aae7c18c21
Test Case ID  c18c21
Test Results	2/2 Passed
Verdict	PASS


Request	86 - Get Transaction by ID (Invalid Token)
Expected Status	401
Actual Status	401
Actual Error	Missing token
Request ID	8b922ca9-e487-44c9-9fcb-c89661acbef5
Test Results	2/2 Passed
Verdict	Inconclusive


Request	87 - Get Transactions (Admin Account, Filter by Status)
Expected Status	200
Actual Status	200 OK
Filter Field	status
Filter Value	completed
Total Transactions	2
Test Results	Passed
Verdict	PASS

Request	89 - Get Transactions (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	cbff37cf-43d8-4bec-9117-dfe3c18adf8e
Test Case ID  18adf8
Test Results	2/2 Passed
Verdict	PASS


Request	90 - Get Transactions (Invalid Token)
Expected Status	401
Actual Status	401 Unauthorized
Actual Error	Missing token
Request ID	261127
Test Results	2/2 Passed
Verdict	Inconclusive


Request	91 - Get Transactions (Agent Account, Filter by Status)
Expected Status	200
Actual Response	2 transactions
Transaction 1	cash_in – 100000 poisha
Transaction 2	float_load – 500000 poisha
Filter	status=completed
Verdict	Test Results 3/3

Field	Result
Folder	03 - Wallet
Request	92 - Get Transactions (Agent Account, Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	96575e12-ce93-4347-8efe-b9b87418aeff
Test Case ID 	18aeff
Test Results	2/2 Passed
Verdict	PASS


Request	94 - Get Transactions (Agent Account, Valid Sort Parameter)
Expected Status	200
Actual Status	200 OK
Sort Parameter	asc
First Transaction	float_load
Second Transaction	cash_in
Test Results	Passed
Verdict	PASS


Request	95 - Get Transactions (Agent Account, Missing Filter Value)
Expected Status	400
Actual Status	400 Bad Request
Error	filter_field and filter_value must be provided together
Request ID	5bbb0508-f202-4a21-9ab5-665809d141c6
Test Case ID 	d141c6
Test Results	2/2 Passed
Verdict	PASS


Field	Result
Folder	03 - Wallet
Request	96 - Get Transactions (Agent Account, Valid Filter Field)
Expected Status	200
Actual Status	200 OK
Filter Field	type
Filter Value	cash_in
Returned Transactions	1
Transaction Type	cash_in
Verdict	PASS


Request	97 - Get Transactions (Merchant Account)
Expected Status	200
Actual Status	200 OK
Test Results	3/3 Passed
Verdict	PASS


Request	98 - Get Transactions (Merchant Account, Filter by Status)
Expected Status	200
Actual Status	200 OK
Filter	status=completed
Response	Empty Array []
Test Results	3/3 Passed
Verdict	PASS


Request	99 - Get Transactions (Merchant Account, Invalid Sort Parameter)
Expected Status	400
Actual Status	400 Bad Request
Error	sort_by must be asc or desc
Request ID	6b87ff2d-dff5-4dac-831a-2283522aea4f
Test Case ID 	 2aea4f
Verdict	PASS


Request	101 - Get Transactions (Merchant Account, Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	ee41b914-f6bc-4ca5-a53d-acb1413ad3c5
Test Case ID  3ad3c5
Test Results	2/2 Passed
Verdict	PASS


Request	102 - Get Transactions (Merchant Account, Valid Sort Parameter)
Expected Status	200
Actual Status	200 OK
Sort Parameter	asc
Response	Empty Array []
Test Results	3/3 Passed
Verdict	PASS


Request	104 - Get Transactions (Merchant Account, Valid Filter Field)
Expected Status	200
Actual Status	200 OK
Filter	type=cash_in
Response	[]
Test Results	3/3 Passed
Verdict	PASS


Request	106 - Get Transaction by ID (Valid Customer Access)
Expected Status	200
Actual Status	200 OK
Request ID	593227e6-24ff-4ca7-a148-ce10f8c20f2f
Test Case ID 	c20f2f
Verdict	PASS


Request	107 - Get Transaction by ID (Valid Agent Access)
Expected Status	200
Actual Status	200 OK
Request ID	98b39916-9e55-4275-bb23-61174b7c8a5b
Test Case ID 	7c8a5b
Test Results	3/3 Passed
Verdict	PASS


Request	108 - Get Transaction by ID (Admin Account)
Expected Status	200
Actual Status	200 OK
Request ID	a1214493-ac0b-4b11-b3a5-36a3f7519591
Test Case ID 	519591
Test Results	3/3 Passed
Ledger Entries	4
Verdict	PASS


Request	 - Get Transaction Timeline (Valid Customer Access)
Expected Status	200
Actual Status	200 OK
Timeline Event	completed
Actor Role	agent
Test Results	3/3 Passed
Verdict	PASS

Request	 - Get Transaction Timeline (Valid Agent Access)
Expected Status	200
Actual Status	200 OK
Timeline Event	completed
Actor Role	agent
Test Results	3/3 Passed
Verdict	PASS


Request	- Get Transaction Timeline (Admin Account)
Expected Status	200
Actual Status	200 OK
Timeline Event	completed
Actor Role	agent
Test Results	Passed
Verdict	PASS


Request	 - Get Transaction Timeline (Missing Token)
Expected Status	401
Actual Status	401 Unauthorized
Error	Missing token
Request ID	cccf8e2b-d806-4c54-8e9f-ccc8071f854f
Test Case ID 	71f854
Test Results	2/2 Passed
Verdict	PASS


Request	 Get Transaction Timeline (Invalid Token)
Expected Status	401
Actual Status	401 Unauthorized
Expected Error	Invalid token
Actual Error	Invalid token
Request ID	5e5f5696-edaf-4a4b-936d-c2b4f0a8147e
Test Case ID 	a8147e
Test Results	2/2 Passed
Verdict	PASS

Request	 - Customer Merchant Payment (Valid Data)
Expected Status	201
Actual Status	201 Created
Request ID	04885673-5678-4eb9-80c9-53036d7cde4e
Test Case ID 	7cde4e
Verdict	PASS


Request	117 - Refund Merchant Payment (Partial Refund)
HTTP Status	201 Created
Transaction Type	refund
Transaction Status	completed
Refund Amount	৳250
Fee Returned	250 poisha (৳2.50)
Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5
Request ID	68e6182a-be29-452c-8ba5-f960c7c41ed9
Test Case ID 	c41ed9
Verdict	PASS


Request	118 - Verify Original Transaction After Refund
Expected Status	200
Actual Status	200 OK
Original Transaction	d3737b87-70f2-41af-843f-68f1f6b22bf5
Original Amount	50000 poisha
Refunded Amount	25000 poisha
Remaining Refundable Amount	25000 poisha
Request ID	0657c9c7-ee9a-45c5-91e9-cf47b0b2b8bd
Test Case ID 	b2b8bd


Request	119 - Refund Merchant Payment (Remaining Amount)
Transaction ID	b30e5b29-515a-4797-a691-61ca59c19408
Type	refund
Status	completed
Refund Amount	25000 poisha (৳250)
Fee Returned	250 poisha (৳2.50)
Parent Transaction ID	d3737b87-70f2-41af-843f-68f1f6b22bf5
Request ID	bc25f212-0edb-4f06-bd9b-353f98b835a5
Test Case ID	b835a5


Request	120 - Verify Original Transaction After Full Refund
HTTP Status	200 OK
Original Amount	50000 poisha (৳500)
First Refund	25000 poisha
Second Refund	25000 poisha
Total Refunded	50000 poisha (৳500)
Timeline Refund Events	2
Request ID	254b3c1c-81a6-479d-a9c2-648c72419021
Test Case ID 	419021


Request  Refund Merchant Payment (Exceeding Refund Limit)
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Error Message	Refund amount exceeds the refundable balance
Verdict	PASS
Test Case ID	823061


Customer Cash-out (Valid Data)
HTTP Status	201 Created
Transaction Type	cash_out
Transaction Status	completed
Amount	10,000 poisha = ৳100
Customer Fee	1,000 poisha = ৳10
Agent Commission	700 poisha = ৳7
Customer  Debit	11,000 poisha = ৳110
Agent  Credit	10,700 poisha = ৳107
Verdict	PASS
Test Case ID: 909681


Cash-out (Missing Token)
Expected Status	401
Actual Status	401
Error Message	Missing token
Script Tests	2/2 Passed
Verdict	PASS
id a53502



Request	124 - Cash-out (Wrong Role - Agent)
Expected Status	403
Actual Status	403
Error	Only customer accounts can cash out
Script Tests	2/2 Passed
Verdict	PASS
Test Case ID	382663


Request	125 - Cash-out (Missing Agent Phone)
Expected Status	400
Actual Status	400
Error	agentPhone, amount and pin are required
Script Tests	2/2 Passed
Verdict	PASS


Cash-out (Missing Amount)-
Expected Status	400
Actual Status	400
Error	agentPhone, amount and pin are required
Verdict	PASS
Test Case ID	6091d7


Cash-out (Missing PIN)
Expected Status	400
Actual Status	400
Error	agentPhone, amount and pin are required
Test Case ID	d3462
Verdict	PASS
Request ID: 8d3462



Cash-out (Non-integer Amount)
Amount	10000.5
Expected Status	400
Actual Status	400
Error	amount must be a positive integer (poisha)
Test Case ID	3f4241
Verdict	PASS


Expected Status	404
Actual Status	404
Error	Agent not found
Verdict	PASS
Test Case ID	755a96


Cash-out (Target is Not an Agent)
Expected Status	400
Actual Status	400
Error	Cash-out target must be an agent account
Test Case ID	f8a78c


Cash-out (Invalid PIN)
Expected Status	401
Actual Status	401
Error	Incorrect PIN
Test Case ID 77dddb
Verdict	PASS


Cash-out (Below Minimum Amount)
Amount	999 poisha
Expected Status	400
Actual Status	400
Error	amount must be at least 1000
Test Case ID	b48c10
Script Tests	2/2 Passed
Verdict	PASS


Cash-out (Insufficient Balance)
Expected Status	400
Actual Status	400
Error	Insufficient balance
Test Case ID	e983fb
Verdict	PASS


Verify Customer Wallet Balance
HTTP Status	200
Customer Balance	88,500 poisha = ৳885
Daily Used	10,000 poisha
Monthly Used	60,000 poisha
Tier	BASIC
KYC Status	unverified
Test Case ID	d8a5eb


Verify Cash-out Transaction Details
- Transaction ID:74cef9
- Type: cash_out
- Status: completed
- Amount: 10,000 poisha (100)
- Fee: 1,000 poisha (10)
- Agent Commission: 700 poisha (7)



Verify Agent Wallet After Duplicate Cash-out
- HTTP Status: 200 OK
- Agent Balance: 421,900 poisha 
- Test Case ID: 2629f5



Create Payment Request
Request ID	58b9f2
Requester	Mina Rahman
Payer	Bob Rahman
Amount	5,000 poisha (৳50)
Status	pending
Note	null
Transaction ID	null


Verify Payment Request Details
Requester	Mina
Payer	Bob
Amount	5,000 poisha (50)
Status	pending
Transaction ID	null
Test Case ID	be82f7


Get Payment Requests List
- Payment Request ID: a6c399
- Amount: 5,000 poisha (৳50)
- Status: 200 0k
- Requester: Mina
- Payer: Bob


Test Case ID: d410c7
Test Title: Get Payment Requests Without Token
Expected Status: 401
Actual Status: 401
Actual Result: Missing token
Verdict: PASS


Test Case ID: 90c906
Test Title: Get Payment Request Details Without Token
Expected Status: 401
Actual Status: 401
Actual Result: Missing token
Verdict: PASS


Non-Existing Payment Request
- Error: Payment request not found
- Test Case ID: fd7ea4

Test Case ID: 3d4e56
Test Title: Verify Payment Request Details
Expected Status: 200
Actual Status: 200
Actual Result: Payment request details returned successfully.
Verdict: PASS


Get Payment Requests with Invalid Sort
Test Case ID: efe1d8
Test Title: Get Payment Requests with Invalid Sort
Expected Status: 400
Actual Status: 400
Actual Result: sort_by must be asc or desc
Verdict: PASS


### Test Case: Get Payment Requests Filtered by Invalid Status

- Pre-condition: Customer is authenticated.
- Steps: Send GET request with filter_field=status and filter_value=invalid.
- Expected Status Code: Not specified in API documentation.
- Actual Status Code: 200
- Actual Result: Empty array returned.
- Verdict: Observation (requires specification review).


### Test Case: Get Payment Requests Filtered by Amount

- Test Case ID: a6c399
- Pre-condition: Customer is authenticated.
- Steps: Send GET request with filter_field=amount and filter_value=5000.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request with amount 5000 was returned. Its current status was expired.
- Verdict: PASS


### Test Case: Get Payment Requests Filtered by Requester ID

- Test Case ID: a6c399
- Pre-condition: Customer Mina is authenticated.
- Steps: Send GET request with filter_field=requesterId and Mina's requester ID.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request belonging to the specified requester was returned.
- Verdict: PASS

### Test Case: Get Payment Requests Filtered by Payer ID

- Test Case ID: a6c399
- Pre-condition: Customer Mina is authenticated.
- Steps: Send GET request with filter_field=payerId and Bob's payer ID.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request associated with the specified payer was returned.
- Verdict: PASS


### Test Case: Create New Payment Request

- Test Case ID: e5fb6c
- Pre-condition: Mina is authenticated as a customer; Bob is a registered customer.
- Steps: Send POST request to `/payment-requests` with payerPhone, amount, expiresInMinutes, and note.
- Expected Status Code: 201
- Actual Status Code: 201
- Actual Result: Payment request created successfully with pending status.
- Verdict: PASS


### Test Case: Verify New Payment Request Details

- Test Case ID: 21fba2
- Pre-condition: Mina is authenticated and the payment request exists.
- Steps: Send GET request to `/payment-requests/9533f186-0a6e-423e-bbac-922ec69ca07f`.
- Expected Status Code: 200
- Actual Status Code: 200
- Actual Result: Payment request details returned successfully with pending status and amount 5000.
- Verdict: PASS


Test Case	Missing Amount
Request ID	f4e9caad-d0f4-4b22-ac25-993dd5a3c42a
Test ID	5a3c42
Expected Status	400 Bad Request
Actual Response	payerPhone and amount are required


Field	Result
Test ID	588af2
Request ID	46d1c612-3070-475c-9519-cac66d588af2
Test Name	Create Payment Request Below Minimum Amount
Input	amount = 999 poisha
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	amount must be at least 1000
Verdict	PASS


Invalid Expiry Time
Test ID	3aa50a
Input	expiresInMinutes = 4
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	expiresInMinutes must be an integer between 5 and 1440
Verdict	PASS

Long Note Validation
Test ID	bac536
Input	Note length over 100 characters
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	note must be at most 100 characters
Verdict	PASS


Payment Request with Excessive Expiry
Field	Result
Test ID	9050ea
Input	expiresInMinutes = 1441
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	expiresInMinutes must be an integer between 5 and 1440
Verdict	PASS

Field	Result
Request Name	Send Money - Valid Transaction
Test ID	56fb11
Sender	Mina
Recipient	Bob
Amount	1000 poisha
Actual Fee	500 poisha
Expected Status	201 Created
Actual Status	201 Created

Field	Result
Test ID	01e354
Input	recipientPhone missing
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	recipientPhone, amount and pin are required
Verdict	PASS



Test Name	Send Money Below Minimum Amount
Test ID	a81041
Input	amount = 999 poisha
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	amount must be at least 1000
Verdict	PASS

Test Name	Send Money to Own Account
Test ID	73a116
Input	 phone number
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	Cannot send money to yourself
Verdict	PASS


Test Name	Send Money to Agent Account
Test ID	de91aa
Request ID	f43a0cfa-bc7f-4f45-856d-7a6395de91aa
Recipient	Agent Imran
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	Recipient must be a customer account
Verdict	PASS


Test Name	Send Money with Long Reference
Test ID	182b44
Input	Reference over 100 characters
Expected Status	400 Bad Request
Actual Status	400 Bad Request
Response	reference must be at most 100 characters
Verdict	PASS


### TC-SM-011: Send Money with Invalid Authentication Token
- Expected Status Code: 401
- Actual Status Code: 401
- Verdict: PASS



Verify Send Money Transaction Details
- Type: send
- Status: completed
- Amount: 1000 poisha (10)
- Fee: 500 poisha (5)
- Total Debit: 1500 poisha (15)
- Test ID: 2d6a38


Send Money Exceeding Transaction Limit
- Expected Status: 400 Bad Request
- Actual Status: 400 Bad Request
- Response: Per-transaction limit exceeded
- Test ID: 3d14ff

Submit KYC Application
- Actual Status: 201 Created
 KYC Status: 200 0k
- Test ID: 8c5a81

TC-KYC-002 Verify KYC Submission Status
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: submitted
- Test ID: 3e4e2d


TC-KYC-003  Submit KYC Without Authentication
- Expected Status: 401 Unauthorized
- Actual Status: 401 Unauthorized
- Response: Missing token
- Test ID: b35755 

TC-KYC-004 – Submit KYC with Invalid NID
- Expected Status: 400 Bad Request
- Actual Status: 400 Bad Request
- Response: nidNumber must be 10, 13 or 17 digits
- Test ID: b85e98

C-KYC-005 – Submit KYC with Invalid Date of Birth
- Expected Status: 400 Bad Request
- Actual Status: 400 Bad Request
- Response: dateOfBirth must be a valid date in YYYY-MM-DD format
- Test ID: d7d680


TC-KYC-006 – Admin Get All KYC Submissions
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: submitted
- KYC Submission ID: e0951f
- Verdict: PASS



TC-KYC-007 – Admin Approve KYC
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: verified
- Reviewed At: 2026-12-14T14:52:25.432Z
- Test ID: e5b58b


TC-KYC-008 – Verify Customer KYC After Approval
- Expected Status: 200 OK
- Actual Status: 200 OK
- KYC Status: verified
- Account Tier: FULL
- Test ID: 0e0854


TC-DIS-002 – Create Dispute for Fully Refunded Payment
- Expected Status: 409 Conflict
- Actual Status: 409 Conflict
- Response: Transaction has already been fully refunded
- Test ID: c098d6


TC-KYC-011 – Admin Reject Bob KYC
- Expected Status: 200 OK
- Actual Status: 200 OK
- Customer: Bob Rahman
- KYC Status: rejected
- Rejection Reason: NID photo unreadable
- Test ID: 44972e


TC-KYC-012 – Verify Bob Rejected KYC
- Expected Status: 200 OK
- Actual Status: 200 OK
- Customer: Bob Rahman
- KYC Status: rejected
- Tier: BASIC
- Test ID: c46100


Merchant Payment Successful
Field	Actual Result
Status	201 Created
Transaction Type	merchant_payment
Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e
Amount	5,000 poisha (৳50)
Merchant Fee	50 poisha
Refunded Amount	0
Test ID	4d2128


Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e
Reason	not_received
Status	opened
Refunded Amount	0
Test ID: f36205



- Dispute ID: aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
- Transaction ID: 4d844430-7158-43f1-88ab-2d6286bffc3e
- Reason: not_received
- Status: opened
- Refunded Amount: 0



Admin Review Dispute
Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
Previous Status	opened
Current Status	under_review
Refunded Amount	0
Request ID	127a3e



Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
Status	refunded
Refunded Amount	2000 poisha (৳20)
Resolution Note	Partial refund approved
Refund Transaction ID	3d1495f9-ce13-4fee-bd02-f8bba4493fda
Request ID	c7835af9-565a-48b3-8a13-03dee1514d07



Field	Actual Result
Dispute ID	aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd
Status	refunded
Refunded Amount	2000 poisha (৳20)
Resolution Note	Partial refund approved
Request ID	931fa823-33ab-461c-9d56-1c60816e8336
Test ID	168336


Field	Actual Result
Transaction ID	3d1495f9-ce13-4fee-bd02-f8bba4493fda
Type	refund
Status	completed
From	Merchant Sabbir
To	Customer Mina
Refund Amount	2000 poisha (৳20)
Fee	0
Parent Transaction ID	4d844430-7158-43f1-88ab-2d6286bffc3e
Request ID	ecf9c2


Test Case ID: 1fcdcf
Test Case Title: Verify Wallet Balance After Partial Refund
- Module: Wallet
- Method: GET
- Endpoint: /wallet
- Step
  1. Customer token 
  2. GET /wallet request
- Actual Result: API 200 OK
- Verdict: PASS


test ID	64b2b6
Endpoint	GET /disputes/:id
User	Bob
Dispute Owner	Mina
Expected Status	403
Actual Status	403
Verdict	PASS


Test ID	c802a1
Endpoint	POST /kyc
Role	Merchant
Expected Status	403
Actual Status	403
Verdict	PASS
Response:
Only customer accounts can submit KYC


Test ID	189db3
Endpoint	POST /kyc
Missing Field	dateOfBirth
Expected Status	400
Actual Status	400
Verdict	PASS
Response:
fullName, nidNumber and dateOfBirth are required


KYC Under-18 Validation
Test ID	4866ca
Endpoint	POST /kyc
Date of Birth	2015-05-20
Expected Status	400
Actual Status	400
Verdict	PASS
Response: You must be at least 18 years old



Duplicate NID Validation
Test ID	34b677
Endpoint	POST /kyc
Expected Status	409
Actual Status	409
Verdict	PASS



Test ID	54f9ec
Endpoint	POST /kyc
Expected Status	409
Actual Status	409
Verdict	PASS
Response: KYC is already verified


Test ID	34509f
Endpoint	POST /kyc
Expected Status	400
Actual Status	400
Verdict	PASS
Response:
You must be at least 18 years old


Change PIN With Invalid New PIN
Field	Result
Test ID	5723cd
Endpoint	POST /me/pin
Expected Status	400
Actual Status	400
Verdict	PASS
Response: PIN must be exactly 5 digits

Change PIN With Missing Fields
Test ID	1f5f20
Endpoint	POST /me/pin
Expected Status	400
Actual Status	400
Verdict	PASS


Change PIN Same as Current PIN
Test ID	00705a
Endpoint	POST /me/pin
Expected Status	400
Actual Status	400
Verdict	PASS
Response: New PIN must be different from the current PIN

</details>

---

## 3. Defect Reports

The following defect evidence is retained from the supplied defect report. Duplicate descriptions and related observations are preserved as recorded; observations marked inconclusive are not reclassified as confirmed defects.

### 3.1 Defect and Failed Test Summary

| Test / Defect ID | Short Title | Endpoint | Expected | Actual | Verdict |
|---|---|---|---|---|---|
| `7fc035` | Registration with Password Below Minimum Length | `POST /auth/register` | 400 Bad Request | 201 Created | Fail |
| `5ea447` | Register Customer with Invalid Phone Number | `POST /auth/register` | 400 Bad Request | 201 Created | Fail |
| `bb796` | Unauthorized Merchant Can View Another User's Transaction | `GET /transactions/:id` | 403 Forbidden | 200 OK; transaction details exposed | Fail |
| `73b1fe` | Internal Server Error for Customer Transaction Timeline | `GET /transactions/:id/timeline` | 200 OK | 500 Internal Server Error | Fail |
| `23bfdf` | Invalid Wallet Statement Filter Field | `GET /wallet/statement` | 400 Bad Request | 500 Internal Server Error | Fail |
| `856540` | Transactions Invalid Filter Field | `GET /transactions` | 400 | 500 | Fail |
| `d6f292` | Merchant Transaction Detail Access | `GET /transactions/:id` | 403 | 200 OK | Fail |
| `c73298` | Admin Transactions Invalid Filter Field | `GET /transactions` | 400 | 500 | Fail |
| `cebaa2` | Agent Transactions Invalid Filter Field | `GET /transactions` | 400 | 500 | Fail |
| `752494` | Merchant Transactions Invalid Filter Field | `GET /transactions` | 400 | 500 | Fail |
| `268dc8` | Unauthorized Merchant Transaction Access | `GET /transactions/:id` | 403 | 200 OK | Fail |
| `3b3ccf` | Cash-out with Zero Amount | Cash-out endpoint | 400 Bad Request | 500 Internal Server Error | Fail |
| `722a3da` | Cash-out with Negative Amount | Cash-out endpoint | Not fully specified in defect excerpt | Not fully specified in defect excerpt | Recorded in source |
| `dd87c5` | Duplicate Cash-out Transaction with Same Idempotency-Key | Cash-out endpoint | Original response returned; no duplicate transaction | New transaction created and amount/fee deducted again | Fail |
| `a33423` | Payment Requests Invalid Filter Field | Payment requests endpoint | 400 | 500 | Fail |
| `9d1f9e` | Payment Request with Zero Amount | Payment requests endpoint | 400 Bad Request | 500 Internal Server Error | Fail |
| `3b2c5a` | Payment Request with Negative Amount | Payment requests endpoint | 400 Bad Request | 500 Internal Server Error | Fail |
| `282e68` | Send Money with Zero Amount | Send-money endpoint | 400 Bad Request | 500 Internal Server Error | Fail |
| `875c6b` | Send Money with Negative Amount | Send-money endpoint | 400 Bad Request | 500 Internal Server Error | Fail |
| `caf97e` | Send Money Idempotency Failure | Send-money endpoint | Same key returns original transaction | New transaction created | Fail |
| `DEF-WAL-01` | Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund | Wallet / Wallet Statement | Wallet balance equals latest ledger balance | 71450 poisha vs 69450 poisha; difference 2000 poisha | Reproduced |
| `833bc5` | Dispute Can Be Rejected After It Has Already Been Refunded | `POST /admin/disputes/:id/resolve` | 409 Conflict | 200 OK; status changed from refunded to rejected | Fail |
| `bdce2e` | Intermittent Error Retrieving a Rejected Dispute | `GET /disputes/:id` | 200 OK | First 500; retry 200 | Inconclusive |

### 3.2 Full Defect Evidence

The full supplied defect report is retained below, including reproduction steps, severity labels, request IDs, transaction IDs, evidence, impact notes, and the intermittent observation.

<details>
<summary>Full Defect Report Source Content</summary>

Test Case 10: Register Customer with Short Password

test ID: 7fc035
Short Title: Registration with Password Below Minimum Length
Pre-condition: Valid Base URL and API key are configured in Postman.
Steps: Send a POST request to `/auth/register` with a 5-character password.
Expected Status Code: 400 Bad Request
Actual Status Code: 201 Created
Expected Result: The API should reject the registration request because the password contains fewer than 6 characters.
Actual Result: The API successfully created a customer account with a 5-character password.
Verdict: Fail

 Test Case 11: Registration with Invalid Phone Number

Test ID: 5ea447
Short Title: Register Customer with Invalid Phone Number
Pre-conditions: Valid Base URL and STQA API key are configured in Postman.
Steps:
  1. Open the `10 - Register Customer (Invalid Phone)` request.
  2. Select `POST /auth/register`.
  3. Provide valid name, unique email, password, and PIN.
  4. Enter an invalid phone number: `02123456789`.
  5. Set the role to `customer`.
  6. Send the request.

Expected Status Code: 400 Bad Request
Actual Status Code: 201 Created
Expected Result: The API should reject the registration request because the phone number does not follow the documented Bangladeshi mobile number format.
Actual Result: The API accepted the invalid phone number and returned `201 Created`, indicating successful customer registration.
Verdict: Fail



### Defect ID: bb796

Title:Unauthorized Merchant Can View Another User's Transaction
Steps to Reproduce:
1. Login using a Merchant account.
2. Save the merchant token.
3. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a`.
4. Check the response status and transaction details.
Expected Result:
The API should return `403 Forbidden` because the merchant is neither the sender nor the receiver of the transaction.
Actual Result:
The API returned `200 OK` and exposed the transaction details, including transaction type, amount, sender ID, receiver ID, and timeline.
Related Test Case: 44
Verdict:FAIL


Unauthorized Timeline Access
Affected Endpoint:`GET /transactions/:id/timeline`
Expected Result:The API should return `403 Forbidden` when an unauthorized user requests another user's transaction timeline.
Actual Result: The API returned `200 OK` and exposed the transaction timeline, including event, actor ID, actor role, and timestamp.
Related Test Case: 45
Verdict:FAIL


Defect ID: 73b1fe
Title:Internal Server Error When Customer Requests Transaction Timeline
Affected Endpoint:`GET /transactions/:id/timeline`
Steps to Reproduce:
1. Login using the Customer account that received the transaction.
2. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a/timeline`.
3. Check the response.
Expected Result:
The API should return `200 OK` with the transaction timeline.
Actual Result:
The API returned `500 Internal Server Error`.
Verdict:FAIL


Defect ID: 23bfdf
Title: Internal Server Error for Invalid Wallet Statement Filter Field
Severity: Medium
Affected Endpoint:`GET /wallet/statement`
Steps to Reproduce:
1. Login using a valid Customer account.
2. Send a GET request to `/wallet/statement`.
3. Set `filter_field=invalidField`.
4. Set `filter_value=test`.
5. Check the response.
Expected Result:
The API should return `400 Bad Request` for an invalid filter field.
Actual Result:
The API returned `500 Internal Server Error`.
Related Test Case:50
Verdict:FAIL



Request	72 - Get Transactions (Invalid Filter Field)
Expected Status	400
Actual Status	500
Expected	Invalid filter field error
Actual	Internal server error
Request ID	e09f42e0-2fd0-4e3b-b51b-d52ee5856540
Test Case ID 	856540
Test Results	1/2 Passed
Verdict	FAIL




Request	76 - Get Transaction by ID (Merchant Account)
Expected Status	403
Actual Status	200 OK
Expected	Permission denied
Actual	Transaction details returned
Ledger Entries	Empty array
Timeline	1 event
Request ID	156b60e8-534c-4b21-8acf-569589d6f292
Test Case ID  d6f292
Test Results	0/2



Request	79 - Get Transaction Timeline (Merchant Account)
Expected Status	403
Actual Status	200 OK
Actual Response	Timeline returned
Test Results	0/2
Verdict	FAIL


Request	88 - Get Transactions (Admin Account, Invalid Filter Field)
Expected Status	400
Actual Status	500
Actual Error	Internal server error
Request ID	1e3721ad-ca43-469d-96c6-436d52c73298
Test Case ID 	c73298
Test Results	1/2 Passed
Verdict	FAIL



Request	93 - Get Transactions (Agent Account, Invalid Filter Field)
Expected Status	400
Actual Status	500
Actual Error	Internal server error
Request ID	09093b32-a9f0-4586-ab75-fd9b4fcebaa2
Test Case ID 	cebaa2
Test Results	1/2 Passed
Verdict	FAIL


Request	100 - Get Transactions (Merchant Account, Invalid Filter Field)
Expected Status	400
Actual Status	500
Actual Error	Internal server error
Request ID	b89d9e02-0d35-4698-9132-b2d08c752494
Test Case ID 	752494
Test Results	1/2 Passed
Verdict	FAIL


Request	105 - Get Transaction by ID (Unauthorized Merchant Access)
Expected Status	403
Actual Status	200 OK
Expected Result	Access denied
Actual Result	Transaction details returned
Request ID	9c738e87-6a8e-4de8-9323-151106268dc8
Test Case ID 	268dc8
Test Results	0/2 Passed
Verdict	FAIL


Request	109 - Get Transaction Timeline (Unauthorized Merchant Access)
Expected Status	403
Actual Status	200 OK
Actual Result	Transaction Timeline returned
Test Results	0/2 Passed
Verdict	FAIL


- Test Case ID: 3b3ccf
- Defect Title: Cash-out API returns 500 for zero amount.
- Severity: Medium
- Expected: 400 Bad Request
- Actual: 500 Internal Server Error



Cash-out (Negative Amount)
Test Case ID: 722a3da



Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key
Test Case ID: dd87c5
Request ID: 6a788d45-b3c6-48f9-b4ca-28b774dd87c5
Steps to Reproduce:
1. Login as a customer.
2. Send a valid Cash-out request using Idempotency-Key cashout-customer-002.
3. Note the original transaction ID.
4. Send the same request again using the same Idempotency-Key.
5. Observe the response and ledger entries.
Expected Result: The API should return the original transaction response without creating another transaction or deducting additional money.
Actual Result: The API created a new Cash-out transaction with a different transaction ID and deducted the amount and fee again.
Verdict: FAIL




DEF-06: Duplicate Cash-out Transaction Created
Severity: High
Test Case No.: dd87c5
Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key
Steps to Reproduce:
1. Login as a customer.
2. Send a valid Cash-out request with Idempotency-Key `cashout-customer-002`.
3. Note the original transaction ID.
4. Send the same request again using the same Idempotency-Key.
5. Compare the response and wallet ledger entries.
*Expected:
The API should return the original transaction response. No additional transaction or wallet deduction should occur.
Actual:
The API created a new transaction with ID `94906c18-d0d1-4ee2-8287-a2f70d2c14d2` instead of returning the original transaction ID `bf2131c1-7493-4794-9c0b-d57f10174de5`.
An additional 10,000 poisha cash-out amount and 1,000 poisha fee were deducted from the customer wallet.
Verdict: FAIL



Test Case ID: a33423
Test Title: Get Payment Requests with Invalid Filter Field
Expected Status: 400
Actual Status: 500
Actual Result: Internal server error
Verdict: FAIL


### Test Case: Get Payment Requests Filtered by Status
- Pre-condition: Customer is authenticated.
- Steps: Send GET request to `/payment-requests?filter_field=status&filter_value=pending`.
- Expected Status Code: 200
- Actual Status Code: 200 
- Actual Result: Payment request with pending status was returned.
- Verdict: PASS 


create Payment Request with Invalid Amount
Test ID	9d1f9e
Input	amount = 0
Expected	400 Bad Request
Actual	500 Internal Server Error
Verdict	FAIL


Create Payment Request with Negative Amount
Test ID	3b2c5a
Input	amount = -1000
Expected	400 Bad Request
Actual	500 Internal Server Error
Verdict	FAIL


Test Name	Send Money with Zero Amount
Test ID	282e68
Input	amount = 0
Expected	400 Bad Request
Actual	500 Internal Server Error
Verdict	FAIL

Test Name	Send Money with Negative Amount
Test ID	875c6b
Input	amount = -1000
Expected	400 Bad Request
Actual	500 Internal Server Error
Verdict	FAIL

### DEF-SM: Send Money Idempotency Failure
- Severity: High
- Test Case:caf97e
- Expected Result: Repeated requests with the same Idempotency-Key should return the original transaction without creating a duplicate.
- Actual Result: A new transaction was created with a different transaction ID, causing duplicate money movement.



Defect Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund
Field	Details
Module	Wallet / Wallet Statement
Severity	High (proposed)
Related Test Cases	Request 26 and Request 27
Wallet API Balance	71450 poisha
Statement Ledger Balance	69450 poisha
Difference	2000 poisha
Evidence:
- Wallet requestId: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf
- Refund transaction ID: 3d1495f9-ce13-4fee-bd02-f8bba4493fda
- Refund ledger entry ID: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2


Defect ID: DEF-WAL-01

Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund
- Severity: High (proposed)
- Module: Wallet / Wallet Statement
- Expected: Wallet balance and latest ledger balance are same
- Actual: Wallet balance 71450, but ledger balance 69450।
- Difference: 2000 poisha।
- Recheck Result: Issue reproduced.
Evidence:
- First wallet request: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf
- Recheck wallet request: a90de4c0-b290-482a-81ba-74b46f9e9995
- Refund transaction: 3d1495f9-ce13-4fee-bd02-f8bba4493fda
- Ledger entry: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2



Field	Result
Expected Status	409
Actual Status	200
Previous Status	refunded
Current Status	rejected
Refunded Amount	2000
Request ID	5726848a-745e-4652-b190-d18a73833bc5
Test ID	38a33bc5

### DEF-01: Dispute Can Be Rejected After It Has Already Been Refunded

**Module:** Disputes  
**Endpoint:** `POST /admin/disputes/:id/resolve`  
**Severity:** High (Proposed)  
**Test Case ID:** `833bc5`

**Precondition:**
- A customer dispute was successfully created.
- Admin moved the dispute from `opened` to `under_review`.
- Admin successfully resolved the dispute with a partial refund.

**Steps to Reproduce:**
1. Create a dispute for a completed merchant payment.
2. Admin reviews the dispute.
3. Admin resolves it using `decision: "refund"` with amount `2000`.
4. Verify that the dispute status becomes `refunded`.
5. Send another resolve request for the same dispute using `decision: "reject"`.

**Expected Result:**

The API should reject the second resolution attempt with `409 Conflict`, because the dispute has already reached a final state (`refunded`).

**Actual Result:**

The API returned `200 OK` and changed the dispute status from `refunded` to `rejected`.

The refunded amount remained `2000` poisha.

**Evidence:**
- Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`
- Refund Transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda`
- Reject Request ID: `5726848a-745e-4652-b190-d18a73833bc5`
- Test Case ID: `833bc5`

**Verdict:** FAIL

**Impact:** A dispute that has already been financially resolved can be assigned a conflicting final status. This may create inconsistency between dispute records and refund records.



### OBS-02: Intermittent 500 Internal Server Error When Retrieving a Rejected Dispute

**Module:** Disputes  
**Endpoint:** `GET /disputes/:id`  
**Severity:** Not Assigned — Requires Further Investigation  
**Test Case ID:** `bdce2e`

**Precondition:**
- A dispute was created and successfully refunded.
- The same dispute was subsequently changed to `rejected` by another admin resolution request.

**Steps to Reproduce:**
1. Open the dispute details using the customer's token.
2. Observe the API response.
3. Retry the same GET request with the same URL and authorization.

**Expected Result:**

The API should return `200 OK` with the current dispute details and status.

**Actual Result:**

- First attempt returned `500 Internal Server Error`.
- Error message: `Internal server error`.
- Retry returned `200 OK`.
- The returned dispute status was `rejected`.

**Evidence:**
- Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd`
- First Request ID: `bc549996-0a5d-4aac-b371-741339bdce2e`
- Test Case ID: `bdce2e`
- Retry Result: `200 OK`

**Verdict:** Inconclusive — Intermittent error observed.

**Impact:** The API temporarily failed to retrieve an existing dispute. Further repeated testing and server-side log investigation are needed before classifying this as a confirmed defect.

**Note:** Keep this observation separate from DEF-01. The retry succeeded, so a persistent GET failure has not been established.

</details>

---

# Wallet-Lite Defect Report — Full Table Format

| Original Line No. | Original Content |
|---:|---|
| 1 | Test Case 10: Register Customer with Short Password |
| 3 | test ID: 7fc035 |
| 4 | Short Title: Registration with Password Below Minimum Length |
| 5 | Pre-condition: Valid Base URL and API key are configured in Postman. |
| 6 | Steps: Send a POST request to `/auth/register` with a 5-character password. |
| 7 | Expected Status Code: 400 Bad Request |
| 8 | Actual Status Code: 201 Created |
| 9 | Expected Result: The API should reject the registration request because the password contains fewer than 6 characters. |
| 10 | Actual Result: The API successfully created a customer account with a 5-character password. |
| 11 | Verdict: Fail |
| 13 |  Test Case 11: Registration with Invalid Phone Number |
| 15 | Test ID: 5ea447 |
| 16 | Short Title: Register Customer with Invalid Phone Number |
| 17 | Pre-conditions: Valid Base URL and STQA API key are configured in Postman. |
| 18 | Steps: |
| 19 |   1. Open the `10 - Register Customer (Invalid Phone)` request. |
| 20 |   2. Select `POST /auth/register`. |
| 21 |   3. Provide valid name, unique email, password, and PIN. |
| 22 |   4. Enter an invalid phone number: `02123456789`. |
| 23 |   5. Set the role to `customer`. |
| 24 |   6. Send the request. |
| 26 | Expected Status Code: 400 Bad Request |
| 27 | Actual Status Code: 201 Created |
| 28 | Expected Result: The API should reject the registration request because the phone number does not follow the documented Bangladeshi mobile number format. |
| 29 | Actual Result: The API accepted the invalid phone number and returned `201 Created`, indicating successful customer registration. |
| 30 | Verdict: Fail |
| 34 | ### Defect ID: bb796 |
| 36 | Title:Unauthorized Merchant Can View Another User's Transaction |
| 37 | Steps to Reproduce: |
| 38 | 1. Login using a Merchant account. |
| 39 | 2. Save the merchant token. |
| 40 | 3. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a`. |
| 41 | 4. Check the response status and transaction details. |
| 42 | Expected Result: |
| 43 | The API should return `403 Forbidden` because the merchant is neither the sender nor the receiver of the transaction. |
| 44 | Actual Result: |
| 45 | The API returned `200 OK` and exposed the transaction details, including transaction type, amount, sender ID, receiver ID, and timeline. |
| 46 | Related Test Case: 44 |
| 47 | Verdict:FAIL |
| 50 | Unauthorized Timeline Access |
| 51 | Affected Endpoint:`GET /transactions/:id/timeline` |
| 52 | Expected Result:The API should return `403 Forbidden` when an unauthorized user requests another user's transaction timeline. |
| 53 | Actual Result: The API returned `200 OK` and exposed the transaction timeline, including event, actor ID, actor role, and timestamp. |
| 54 | Related Test Case: 45 |
| 55 | Verdict:FAIL |
| 58 | Defect ID: 73b1fe |
| 59 | Title:Internal Server Error When Customer Requests Transaction Timeline |
| 60 | Affected Endpoint:`GET /transactions/:id/timeline` |
| 61 | Steps to Reproduce: |
| 62 | 1. Login using the Customer account that received the transaction. |
| 63 | 2. Send a GET request to `/transactions/1ce520c1-906f-4c61-ac82-203fc0a1bf2a/timeline`. |
| 64 | 3. Check the response. |
| 65 | Expected Result: |
| 66 | The API should return `200 OK` with the transaction timeline. |
| 67 | Actual Result: |
| 68 | The API returned `500 Internal Server Error`. |
| 69 | Verdict:FAIL |
| 72 | Defect ID: 23bfdf |
| 73 | Title: Internal Server Error for Invalid Wallet Statement Filter Field |
| 74 | Severity: Medium |
| 75 | Affected Endpoint:`GET /wallet/statement` |
| 76 | Steps to Reproduce: |
| 77 | 1. Login using a valid Customer account. |
| 78 | 2. Send a GET request to `/wallet/statement`. |
| 79 | 3. Set `filter_field=invalidField`. |
| 80 | 4. Set `filter_value=test`. |
| 81 | 5. Check the response. |
| 82 | Expected Result: |
| 83 | The API should return `400 Bad Request` for an invalid filter field. |
| 84 | Actual Result: |
| 85 | The API returned `500 Internal Server Error`. |
| 86 | Related Test Case:50 |
| 87 | Verdict:FAIL |
| 91 | Request	72 - Get Transactions (Invalid Filter Field) |
| 92 | Expected Status	400 |
| 93 | Actual Status	500 |
| 94 | Expected	Invalid filter field error |
| 95 | Actual	Internal server error |
| 96 | Request ID	e09f42e0-2fd0-4e3b-b51b-d52ee5856540 |
| 97 | Test Case ID 	856540 |
| 98 | Test Results	1/2 Passed |
| 99 | Verdict	FAIL |
| 104 | Request	76 - Get Transaction by ID (Merchant Account) |
| 105 | Expected Status	403 |
| 106 | Actual Status	200 OK |
| 107 | Expected	Permission denied |
| 108 | Actual	Transaction details returned |
| 109 | Ledger Entries	Empty array |
| 110 | Timeline	1 event |
| 111 | Request ID	156b60e8-534c-4b21-8acf-569589d6f292 |
| 112 | Test Case ID  d6f292 |
| 113 | Test Results	0/2 |
| 117 | Request	79 - Get Transaction Timeline (Merchant Account) |
| 118 | Expected Status	403 |
| 119 | Actual Status	200 OK |
| 120 | Actual Response	Timeline returned |
| 121 | Test Results	0/2 |
| 122 | Verdict	FAIL |
| 125 | Request	88 - Get Transactions (Admin Account, Invalid Filter Field) |
| 126 | Expected Status	400 |
| 127 | Actual Status	500 |
| 128 | Actual Error	Internal server error |
| 129 | Request ID	1e3721ad-ca43-469d-96c6-436d52c73298 |
| 130 | Test Case ID 	c73298 |
| 131 | Test Results	1/2 Passed |
| 132 | Verdict	FAIL |
| 136 | Request	93 - Get Transactions (Agent Account, Invalid Filter Field) |
| 137 | Expected Status	400 |
| 138 | Actual Status	500 |
| 139 | Actual Error	Internal server error |
| 140 | Request ID	09093b32-a9f0-4586-ab75-fd9b4fcebaa2 |
| 141 | Test Case ID 	cebaa2 |
| 142 | Test Results	1/2 Passed |
| 143 | Verdict	FAIL |
| 146 | Request	100 - Get Transactions (Merchant Account, Invalid Filter Field) |
| 147 | Expected Status	400 |
| 148 | Actual Status	500 |
| 149 | Actual Error	Internal server error |
| 150 | Request ID	b89d9e02-0d35-4698-9132-b2d08c752494 |
| 151 | Test Case ID 	752494 |
| 152 | Test Results	1/2 Passed |
| 153 | Verdict	FAIL |
| 156 | Request	105 - Get Transaction by ID (Unauthorized Merchant Access) |
| 157 | Expected Status	403 |
| 158 | Actual Status	200 OK |
| 159 | Expected Result	Access denied |
| 160 | Actual Result	Transaction details returned |
| 161 | Request ID	9c738e87-6a8e-4de8-9323-151106268dc8 |
| 162 | Test Case ID 	268dc8 |
| 163 | Test Results	0/2 Passed |
| 164 | Verdict	FAIL |
| 167 | Request	109 - Get Transaction Timeline (Unauthorized Merchant Access) |
| 168 | Expected Status	403 |
| 169 | Actual Status	200 OK |
| 170 | Actual Result	Transaction Timeline returned |
| 171 | Test Results	0/2 Passed |
| 172 | Verdict	FAIL |
| 175 | - Test Case ID: 3b3ccf |
| 176 | - Defect Title: Cash-out API returns 500 for zero amount. |
| 177 | - Severity: Medium |
| 178 | - Expected: 400 Bad Request |
| 179 | - Actual: 500 Internal Server Error |
| 183 | Cash-out (Negative Amount) |
| 184 | Test Case ID: 722a3da |
| 188 | Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key |
| 189 | Test Case ID: dd87c5 |
| 190 | Request ID: 6a788d45-b3c6-48f9-b4ca-28b774dd87c5 |
| 191 | Steps to Reproduce: |
| 192 | 1. Login as a customer. |
| 193 | 2. Send a valid Cash-out request using Idempotency-Key cashout-customer-002. |
| 194 | 3. Note the original transaction ID. |
| 195 | 4. Send the same request again using the same Idempotency-Key. |
| 196 | 5. Observe the response and ledger entries. |
| 197 | Expected Result: The API should return the original transaction response without creating another transaction or deducting additional money. |
| 198 | Actual Result: The API created a new Cash-out transaction with a different transaction ID and deducted the amount and fee again. |
| 199 | Verdict: FAIL |
| 204 | DEF-06: Duplicate Cash-out Transaction Created |
| 205 | Severity: High |
| 206 | Test Case No.: dd87c5 |
| 207 | Title: Duplicate Cash-out Transaction Created When Reusing the Same Idempotency-Key |
| 208 | Steps to Reproduce: |
| 209 | 1. Login as a customer. |
| 210 | 2. Send a valid Cash-out request with Idempotency-Key `cashout-customer-002`. |
| 211 | 3. Note the original transaction ID. |
| 212 | 4. Send the same request again using the same Idempotency-Key. |
| 213 | 5. Compare the response and wallet ledger entries. |
| 214 | *Expected: |
| 215 | The API should return the original transaction response. No additional transaction or wallet deduction should occur. |
| 216 | Actual: |
| 217 | The API created a new transaction with ID `94906c18-d0d1-4ee2-8287-a2f70d2c14d2` instead of returning the original transaction ID `bf2131c1-7493-4794-9c0b-d57f10174de5`. |
| 218 | An additional 10,000 poisha cash-out amount and 1,000 poisha fee were deducted from the customer wallet. |
| 219 | Verdict: FAIL |
| 223 | Test Case ID: a33423 |
| 224 | Test Title: Get Payment Requests with Invalid Filter Field |
| 225 | Expected Status: 400 |
| 226 | Actual Status: 500 |
| 227 | Actual Result: Internal server error |
| 228 | Verdict: FAIL |
| 231 | ### Test Case: Get Payment Requests Filtered by Status |
| 232 | - Pre-condition: Customer is authenticated. |
| 233 | - Steps: Send GET request to `/payment-requests?filter_field=status&filter_value=pending`. |
| 234 | - Expected Status Code: 200 |
| 235 | - Actual Status Code: 200  |
| 236 | - Actual Result: Payment request with pending status was returned. |
| 237 | - Verdict: PASS  |
| 240 | create Payment Request with Invalid Amount |
| 241 | Test ID	9d1f9e |
| 242 | Input	amount = 0 |
| 243 | Expected	400 Bad Request |
| 244 | Actual	500 Internal Server Error |
| 245 | Verdict	FAIL |
| 248 | Create Payment Request with Negative Amount |
| 249 | Test ID	3b2c5a |
| 250 | Input	amount = -1000 |
| 251 | Expected	400 Bad Request |
| 252 | Actual	500 Internal Server Error |
| 253 | Verdict	FAIL |
| 256 | Test Name	Send Money with Zero Amount |
| 257 | Test ID	282e68 |
| 258 | Input	amount = 0 |
| 259 | Expected	400 Bad Request |
| 260 | Actual	500 Internal Server Error |
| 261 | Verdict	FAIL |
| 263 | Test Name	Send Money with Negative Amount |
| 264 | Test ID	875c6b |
| 265 | Input	amount = -1000 |
| 266 | Expected	400 Bad Request |
| 267 | Actual	500 Internal Server Error |
| 268 | Verdict	FAIL |
| 270 | ### DEF-SM: Send Money Idempotency Failure |
| 271 | - Severity: High |
| 272 | - Test Case:caf97e |
| 273 | - Expected Result: Repeated requests with the same Idempotency-Key should return the original transaction without creating a duplicate. |
| 274 | - Actual Result: A new transaction was created with a different transaction ID, causing duplicate money movement. |
| 278 | Defect Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund |
| 279 | Field	Details |
| 280 | Module	Wallet / Wallet Statement |
| 281 | Severity	High (proposed) |
| 282 | Related Test Cases	Request 26 and Request 27 |
| 283 | Wallet API Balance	71450 poisha |
| 284 | Statement Ledger Balance	69450 poisha |
| 285 | Difference	2000 poisha |
| 286 | Evidence: |
| 287 | - Wallet requestId: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf |
| 288 | - Refund transaction ID: 3d1495f9-ce13-4fee-bd02-f8bba4493fda |
| 289 | - Refund ledger entry ID: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2 |
| 292 | Defect ID: DEF-WAL-01 |
| 294 | Title: Wallet Balance Does Not Match Latest Ledger Balance After Partial Refund |
| 295 | - Severity: High (proposed) |
| 296 | - Module: Wallet / Wallet Statement |
| 297 | - Expected: Wallet balance and latest ledger balance are same |
| 298 | - Actual: Wallet balance 71450, but ledger balance 69450। |
| 299 | - Difference: 2000 poisha। |
| 300 | - Recheck Result: Issue reproduced. |
| 301 | Evidence: |
| 302 | - First wallet request: a08ffe24-cd82-4d4a-89d3-3962e91fcdcf |
| 303 | - Recheck wallet request: a90de4c0-b290-482a-81ba-74b46f9e9995 |
| 304 | - Refund transaction: 3d1495f9-ce13-4fee-bd02-f8bba4493fda |
| 305 | - Ledger entry: a2ea58a7-888a-4c17-a9ca-07275f1b9cb2 |
| 309 | Field	Result |
| 310 | Expected Status	409 |
| 311 | Actual Status	200 |
| 312 | Previous Status	refunded |
| 313 | Current Status	rejected |
| 314 | Refunded Amount	2000 |
| 315 | Request ID	5726848a-745e-4652-b190-d18a73833bc5 |
| 316 | Test ID	38a33bc5 |
| 318 | ### DEF-01: Dispute Can Be Rejected After It Has Already Been Refunded |
| 320 | **Module:** Disputes   |
| 321 | **Endpoint:** `POST /admin/disputes/:id/resolve`   |
| 322 | **Severity:** High (Proposed)   |
| 323 | **Test Case ID:** `833bc5` |
| 325 | **Precondition:** |
| 326 | - A customer dispute was successfully created. |
| 327 | - Admin moved the dispute from `opened` to `under_review`. |
| 328 | - Admin successfully resolved the dispute with a partial refund. |
| 330 | **Steps to Reproduce:** |
| 331 | 1. Create a dispute for a completed merchant payment. |
| 332 | 2. Admin reviews the dispute. |
| 333 | 3. Admin resolves it using `decision: "refund"` with amount `2000`. |
| 334 | 4. Verify that the dispute status becomes `refunded`. |
| 335 | 5. Send another resolve request for the same dispute using `decision: "reject"`. |
| 337 | **Expected Result:** |
| 339 | The API should reject the second resolution attempt with `409 Conflict`, because the dispute has already reached a final state (`refunded`). |
| 341 | **Actual Result:** |
| 343 | The API returned `200 OK` and changed the dispute status from `refunded` to `rejected`. |
| 345 | The refunded amount remained `2000` poisha. |
| 347 | **Evidence:** |
| 348 | - Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd` |
| 349 | - Refund Transaction ID: `3d1495f9-ce13-4fee-bd02-f8bba4493fda` |
| 350 | - Reject Request ID: `5726848a-745e-4652-b190-d18a73833bc5` |
| 351 | - Test Case ID: `833bc5` |
| 353 | **Verdict:** FAIL |
| 355 | **Impact:** A dispute that has already been financially resolved can be assigned a conflicting final status. This may create inconsistency between dispute records and refund records. |
| 359 | ### OBS-02: Intermittent 500 Internal Server Error When Retrieving a Rejected Dispute |
| 361 | **Module:** Disputes   |
| 362 | **Endpoint:** `GET /disputes/:id`   |
| 363 | **Severity:** Not Assigned — Requires Further Investigation   |
| 364 | **Test Case ID:** `bdce2e` |
| 366 | **Precondition:** |
| 367 | - A dispute was created and successfully refunded. |
| 368 | - The same dispute was subsequently changed to `rejected` by another admin resolution request. |
| 370 | **Steps to Reproduce:** |
| 371 | 1. Open the dispute details using the customer's token. |
| 372 | 2. Observe the API response. |
| 373 | 3. Retry the same GET request with the same URL and authorization. |
| 375 | **Expected Result:** |
| 377 | The API should return `200 OK` with the current dispute details and status. |
| 379 | **Actual Result:** |
| 381 | - First attempt returned `500 Internal Server Error`. |
| 382 | - Error message: `Internal server error`. |
| 383 | - Retry returned `200 OK`. |
| 384 | - The returned dispute status was `rejected`. |
| 386 | **Evidence:** |
| 387 | - Dispute ID: `aeb20d33-a8ac-490c-9c39-f7dcbdf2bafd` |
| 388 | - First Request ID: `bc549996-0a5d-4aac-b371-741339bdce2e` |
| 389 | - Test Case ID: `bdce2e` |
| 390 | - Retry Result: `200 OK` |
| 392 | **Verdict:** Inconclusive — Intermittent error observed. |
| 394 | **Impact:** The API temporarily failed to retrieve an existing dispute. Further repeated testing and server-side log investigation are needed before classifying this as a confirmed defect. |
| 396 | **Note:** Keep this observation separate from DEF-01. The retry succeeded, so a persistent GET failure has not been established. |




