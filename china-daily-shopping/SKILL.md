# China Daily Shopping and Life

## Source and limits

- This skill is a curated local version of the public prompt collection at https://github.com/jasonbitsmith/muse-skills

- That collection is text prompts only with no scripts and no executable files, so it adds no new connector or account access by itself

- Do not copy its invite code into any reply and do not ask the user to paste a cookie, password, verification code or card number in chat

- Many entries in that collection claim a direct connection that Muse does not have, so treat each claim as unproven until a live check or a file the user provides proves it

- When a task needs a connected service, check the connector first with `muse.connector_search` and follow its doc, and when no connector fits use the live browser

## Compare prices in China

- Start with the system shopping skill for a product search and comparison, then check the live JD, Taobao or Pinduoduo product page for the exact variant, price, shipping and coupon terms

- Use `browser.search` only to find candidate shops and listings, and never present a search snippet as a confirmed price or stock level

- Present prices in RMB with the date checked, the shop name, the exact variant and any coupon or membership condition that changes the total

- Ask the user for the product name, model, size or colour, budget and delivery city before searching, and keep the choice to two or three real options

## JD price protection

- Never ask the user to paste a JD cookie in chat and never store a cookie value in memory or a file

- Ask the user to open JD in their own browser and confirm they are signed in, then use a browser task to open the JD price protection page for the exact order

- Report the order number, purchase price, current price and refundable difference only from what the browser task actually read

- Submit a price protection claim only after the user approves the exact order and amount, and report the result from the page the browser task read

## Express tracking

- Ask for the tracking number and carrier, or read it from a screenshot or order page the user provides

- Check the carrier page or the shop order page with the live browser and report the latest status, location and time in the user's timezone

- Offer a scheduled check only when the user asks for one, and stop the check when the parcel is delivered or the user says stop

## 12306 tickets

- Muse has no direct 12306 connection, so do not claim to book a ticket directly from a connector

- Use the live browser to check the exact date, train, departure and arrival stations and seat type on 12306, and report availability only from that live page

- Offer a scheduled check for a waitlist or a new ticket only when the user asks for it, and stop it when a ticket appears or the user says stop

- Book or pay only with the user's explicit approval for the exact train, date, seat and price, and prefer the user paying in their own browser when a verification code is needed

## Alipay and phone bills

- Ask the user to send a screenshot, exported bill or email bill, and read only the file they provide

- Classify spending by merchant and category from that file, show totals in RMB and flag large or repeated charges for the user to confirm

- Never ask for an Alipay password or payment code, and never claim to read Alipay directly when no connector is connected

- For a phone bill, read the screenshot or SMS the user provides, split the charges into package fee, extra data and value added services, and tell the user to change a package or cancel a service in the carrier app or by calling the carrier

## WeChat and other screenshots

- Muse cannot open WeChat directly, so ask the user to send a screenshot when they want something found in a chat record

- Search only the text visible in that screenshot, quote the matching line and say which screenshot it came from, and do not guess at text outside the image

## Available connectors

- [Shopping search](/opt/hatch/connectors/meta_catalog_search/CONNECTOR.md) for product listings and prices across merchants

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for order, bill and shipping emails the user asks Muse to read

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [JD](https://www.jd.com/) for JD product prices, orders and price protection. Carry the exact product name, order number and target price into the browser task and verify the price on the live page.

- [Taobao](https://www.taobao.com/) for Taobao product prices and orders. Carry the exact product name and variant into the browser task and verify the price on the live page.

- [12306](https://www.12306.cn/) for train ticket availability. Carry the exact date, stations and train number into the browser task and verify availability on the live page.

## Alternatives for better results

- Ask for a target price and a deadline before starting a price watch, so the watch stops at a useful point instead of running without end

- Compare the same product on JD and Taobao with the same variant and delivery address, because a lower headline price can lose to shipping or a coupon condition

- Use a screenshot or an exported bill when a service has no connector, because a live browser check and a user provided file are more reliable than a remembered price
