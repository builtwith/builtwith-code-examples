# BuiltWith Lists API

Get lists of websites using a specific technology, with support for filtering, metadata, and automatic pagination. For example, set `TECH=Shopify`, `BUSINESS_MODEL=B2B`, and `META=yes` in the example environment. The script follows `NextOffset` through empty pages until `END`.

## Prerequisites

- A **BuiltWith API key** — get one at [https://api.builtwith.com](https://api.builtwith.com)
- **Node.js** v14+ or **Python** 3.8+

## Setup — Node.js

1. Install dependencies:

   ```bash
   cd nodejs
   npm install
   ```

2. Copy the example environment file and fill in your key:

   ```bash
   cp .env.example .env
   ```

3. Edit `.env` with your values:

   ```
   BUILTWITH_API_KEY=your-api-key-here
   TECH=Shopify
   OTHERTECHS=Google-Analytics,Meta-Pixel
   REVENUE=100000|GT
   SPEND=100|GTE
   ```

4. Run:

   ```bash
   npm start
   ```

## Setup — Python

1. Install dependencies:

   ```bash
   cd python
   pip install -r requirements.txt
   ```

2. Copy the example environment file and fill in your key:

   ```bash
   cp .env.example .env
   ```

3. Edit `.env` with your values:

   ```
   BUILTWITH_API_KEY=your-api-key-here
   TECH=Shopify
   OTHERTECHS=Google-Analytics,Meta-Pixel
   REVENUE=100000|GT
   SPEND=100|GTE
   ```

4. Run:

   ```bash
   python main.py
   ```

Both scripts automatically page through all results using the `NextOffset` value returned by the API.

## Configuration

| Variable | Required | Description |
|---|---|---|
| `BUILTWITH_API_KEY` | Yes | Your BuiltWith API key |
| `TECH` | Yes | Technology name to search for — use dashes for spaces (default: `Shopify`) |
| `OTHERTECHS` | No | Comma-separated technology names that each result must also use, max 16 (e.g. `Google-Analytics,Meta-Pixel`) |
| `META` | No | Set to `yes` to include meta data (names, titles, social links, addresses, emails, phone numbers, traffic ranks) |
| `COUNTRY` | No | Filter by country TLD/address — ISO 3166-1 alpha-2, comma-separated (e.g. `AU,NZ`). Use `UK` not `GB` |
| `SINCE` | No | Only return sites live since a date or relative time (e.g. `2024-01-20`, `30 Days Ago`, `Last January`) |
| `SPEND` | No | Monthly technology spend filter using `number|operator` (e.g. `100|GT`) |
| `REVENUE` | No | Estimated ecommerce sales revenue filter (e.g. `100000|GT`) |
| `SKU` | No | Product count filter (e.g. `1000|GTE`) |
| `EMPLOYEES` | No | Employee count filter (e.g. `50|GTE`) |
| `FOLLOWERS`, `SITEMAP`, `PAGERANK`, `BWRANK`, `TRANCO`, `MAJESTIC`, `BWS`, `AIM`, `AIO`, `AIR`, `AIV` | No | Additional numeric attribute filters |
| `ECOMMERCE_CATEGORY`, `PRIMARY_BUSINESS`, `BUSINESS_MODEL`, `TARGET_CUSTOMER`, `CUSTOMER_SIZE` | No | Named classification filters |
| `ALL` | No | Set to `yes` to include historical (non-live) sites. Cannot be used with `SINCE` |
| `OFFSET` | No | Resume from a specific page — use the `NextOffset` value from a previous response |

Numeric filters accept `number|operator`, where operator is `EQ`, `LT`, `LTE`, `GT`, or `GTE`. If the operator is omitted, `GTE` is used. Attribute filters are combined with AND.

Use a single ecommerce category ID. For the four business filters, separate values with commas to match any value within a filter. A site must match every filter you supply. The public `ECOMMERCE_CATEGORIES=yes` and `PRIMARY_BUSINESSES=yes` lookups return `Id` and `Name` pairs on the Lists JSON and XML endpoints.

With `META=yes`, each result can include `PrimaryBusiness`, ranked `BusinessModel`, `TargetCustomer`, and `CustomerSize` values, the ecommerce category name, AI scores, BuiltWith rank, sitemap count, and company registration numbers. Fields without data can be omitted.

## Pagination

The API returns results in pages. Each response includes a `NextOffset` value:

- If `NextOffset` contains a token string, there are more results available
- If `NextOffset` is `END`, you have reached the last page

Both examples handle pagination automatically, fetching all pages until `NextOffset` is `END`.

## API Reference

- **Endpoint**: `https://api.builtwith.com/lists14/api.json`
- **Method**: GET
- **Parameters**: `KEY`, `TECH`, `OTHERTECHS`, `META`, `COUNTRY`, `OFFSET`, `SINCE`, `ALL`, `SPEND`, `REVENUE`, `SKU`, `FOLLOWERS`, `EMPLOYEES`, `SITEMAP`, `PAGERANK`, `BWRANK`, `TRANCO`, `MAJESTIC`, `BWS`, `AIM`, `AIO`, `AIR`, `AIV`, `ECOMMERCE_CATEGORY`, `PRIMARY_BUSINESS`, `BUSINESS_MODEL`, `TARGET_CUSTOMER`, `CUSTOMER_SIZE`
