# Revelation Pets API integration and MCP server: connect Revelation Pets to ChatGPT, Claude and any AI agent

**Revelation Pets API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Revelation Pets account.** Revelation Pets has no official MCP server and no ChatGPT or Claude app; it has a read-only API in the Gold plan (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Revelation Pets account to any AI agent, so you ask in plain words and the AI helps you check vaccines before a stay, chase unpaid deposits, watch daycare credits, list boarders due an update and count free runs.

## What you can ask

> List bookings for the next 14 days where a pet has a vaccination that is expired or expires before check-out, with the owner and the vaccine. Draft a reminder for each. Send nothing yet.

> List bookings starting this week with an unpaid deposit or an outstanding balance, with the customer and amount, and draft a payment reminder for each.

> List customers with one or no daycare credit left, or credits that expire this month, with their last visit, and draft a renewal message for each.

> List dogs boarding today that have no activity note or photo for the owner yet, so the front desk knows who is still due an update.

> For the dates I give, show how many runs of each size are free, which bookings use peak rates and which days are full.

## What owners and managers of dog daycares, boarding kennels and catteries ask their AI to do in Revelation Pets

From owners and managers of dog daycares, boarding kennels and catteries' posts on Reddit, forums, review sites and the Revelation Pets help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Vaccine checks before a stay | "List bookings for the next 14 days where a pet has a vaccination that is expired or expires before check-out, with the owner and the vaccine. Draft a reminder for each. Send nothing yet." | Daily |
| Chasing unpaid balances and deposits | "List bookings starting this week with an unpaid deposit or an outstanding balance, with the customer and amount, and draft a payment reminder for each." | Daily |
| Daycare credit packs running out | "List customers with one or no daycare credit left, or credits that expire this month, with their last visit, and draft a renewal message for each." | Weekly |
| Daily updates for boarding owners | "List dogs boarding today that have no activity note or photo for the owner yet, so the front desk knows who is still due an update." | Daily |
| Checking free runs for the holiday peak | "For the dates I give, show how many runs of each size are free, which bookings use peak rates and which days are full." | When you ask |
| Top spenders and lost customers | "List my top 20 customers by spend in the last 12 months and customers who spent before but have not booked for 6 months, with their last booking." | Your own endpoint, called from a sheet or n8n |
| Payments for last month against QuickBooks | "Compare Revelation Pets payments for last month with the totals I paste from QuickBooks and list the days and bookings that differ." | Your own endpoint, called from a sheet or n8n |
| Tips per employee for payroll | "Run the tips report for the last pay period and show the total per employee, ready to copy into payroll." | Weekly |
| Review requests after a stay | "Which customers finished a stay in the last 7 days and have not been asked for a review? Draft the request with my Google review link." | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Revelation Pets API

Revelation Pets has an API for Gold plan subscribers with read-only calls for bookings, one booking, payments and customers (checked 27 Nov 2026). With Cotlet.dev you build your own Revelation Pets API: show your AI agent a job once in your signed-in Revelation Pets account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/revelationpets

Endpoints you can build in a few minutes (none of them exists until you build it):

- `expiring-vaccinations`: Pets with a vaccination that ends before the stay
- `unpaid-deposits`: Coming bookings with an unpaid deposit or an outstanding balance
- `daycare-credits-low`: Customers with one or no daycare credit left
- `top-spenders`: The top customers by spend in the last 12 months, and the ones who stopped booking

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/expiring-vaccinations`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Revelation Pets tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"revelationpets":{"command":"uvx","args":["revelationpets-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t revelationpets-mcp .
docker run -i --rm -e COTLET_API_KEY revelationpets-mcp
```

Tools: `revelationpets_guide`, `revelationpets_status`, `revelationpets_open`, `revelationpets_read`, `revelationpets_click`, `revelationpets_type`, `revelationpets_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install revelationpets-mcp        # or run it once: uvx revelationpets-mcp connect
revelationpets-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 revelationpets_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 revelationpets_agent.py status    # is Revelation Pets ready in your Cotlet.dev account
python3 revelationpets_agent.py guide     # Revelation Pets screens and sign-in link
python3 revelationpets_agent.py read      # open Revelation Pets, read the page, close the browser
python3 revelationpets_agent.py tools     # list Cotlet.dev tools
python3 revelationpets_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Revelation Pets

These are real jobs Revelation Pets users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Revelation Pets account.

### Vaccines and notes

#### Can ChatGPT or Claude check vaccines before a stay in Revelation Pets and draft a reminder for each owner?

Yes. Revelation Pets keeps vaccinations on each pet profile, and its API has no call for them. With Cotlet, your agent reads the pets booked in the next 14 days in your signed-in account, lists expired vaccines or ones ending before check-out and drafts a reminder per owner. Nothing is sent until you say yes.

Ask your agent: "List bookings in the next 14 days where a pet's vaccine is expired or ends before check-out, with owner and vaccine. Draft a reminder for each. Send nothing yet."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to post the pets to chase in Slack.

#### Can ChatGPT or Claude change vaccinations or notes in Revelation Pets?

Yes. Revelation Pets' API is read only, so it cannot write. With Cotlet, your agent works in the same pet profile screens you use and prepares each change to a vaccination record or a note. It shows you the list first. Nothing changes until you say yes.

Ask your agent: "Update the rabies date to the one on this vet record for Cooper and add a note about his medication. Show me the change first."

#### Can AI show which boarding dogs still have no activity note or photo for the owner today in Revelation Pets?

Yes. With Cotlet, ChatGPT or Claude reads the dogs boarding today in your signed-in Revelation Pets account, checks the activity page and pet notes, and lists the dogs with no note or photo yet so the front desk knows who is still due an update.

Ask your agent: "List dogs boarding today that have no activity note or photo for the owner yet, so the front desk knows who is still due an update."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it at 2 pm from n8n, Make or Zapier to message the front desk.

### Payments and credits

#### Can AI list bookings with an unpaid deposit or balance in Revelation Pets and draft a payment reminder for each?

Yes. Revelation Pets has an outstanding payments report and shows deposits on bookings. With Cotlet, your agent reads them in your signed-in account, lists bookings starting this week with the customer and amount and drafts a reminder for each. Nothing is sent and nothing is charged until you say yes.

Ask your agent: "List bookings starting this week with an unpaid deposit or an outstanding balance, with the customer and amount, and draft a payment reminder for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to fill a Google Sheet for the front desk.

#### Can AI find customers whose daycare credits are running out in Revelation Pets and draft a renewal message?

Yes. With Cotlet, ChatGPT or Claude reads each customer's daycare credits in your signed-in Revelation Pets account, lists those with one or no credit left or credits that expire this month, adds their last visit and drafts a renewal message. Nothing is sent until you say yes.

Ask your agent: "List customers with one or no daycare credit left, or credits that expire this month, with their last visit, and draft a renewal message for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to email it to the owner.

#### Can AI compare last month's Revelation Pets payments with my QuickBooks totals and show the days that differ?

Yes. Revelation Pets has a QuickBooks plugin, but it does not explain a gap. With Cotlet, your agent reads last month's payments in your signed-in account and compares them with the totals in QuickBooks, signed in in the same Cloud Browser, then lists the days and bookings that differ.

Ask your agent: "Compare Revelation Pets payments for last month with the totals I paste from QuickBooks and list the days and bookings that differ."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet that takes a month, and call it monthly from n8n, Make or a script.

#### Can AI run the tips report in Revelation Pets and give me the total per employee for payroll?

Yes. Revelation Pets has a Tips report. With Cotlet, ChatGPT or Claude runs it for your last pay period in your signed-in account and gives you the total per employee as a table you can copy into payroll.

Ask your agent: "Run the tips report for the last pay period and show the total per employee, ready to copy into payroll."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet that takes a pay period, and call it every other Friday from n8n, Make or Zapier.

### Runs and busy days

#### Can AI show how many runs of each size are free for the holiday peak in Revelation Pets?

Yes. Revelation Pets sets runs and peak rates in Account Settings. With Cotlet, ChatGPT or Claude reads the calendar for the dates you give in your signed-in account and shows free runs of each size, bookings on peak rates and days that are full. It only reads.

Ask your agent: "For the dates I give, show how many runs of each size are free, which bookings use peak rates and which days are full."

### Customers and reviews

#### Can AI list my top spenders and customers who stopped booking in Revelation Pets?

Yes. Revelation Pets' help offers an Excel workaround for a spending report. With Cotlet, your agent reads customers and bookings in your signed-in account, ranks the top 20 by spend over 12 months and lists those who spent before but have not booked for 6 months, with their last booking.

Ask your agent: "List my top 20 customers by spend in the last 12 months and customers who spent before but have not booked for 6 months, with their last booking."

As an API endpoint: Yes. Save the ranking as an endpoint in Cotlet and call it monthly from n8n, Make or a script to update a Google Sheet.

#### Can AI find customers who finished a stay and have not been asked for a review in Revelation Pets?

Yes. Revelation Pets can automate review requests through Settings, Reviews. With Cotlet, an automation checks daily in the cloud for customers who finished a stay in the last 7 days and were not asked, and sends the request with your Google link. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Which customers finished a stay in the last 7 days and have not been asked for a review? Draft the request with my Google review link."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

## Questions from Revelation Pets users

**Does Revelation Pets have an API?**

Revelation Pets has an API for Gold plan subscribers with read-only calls for bookings, one booking, payments and customers (checked 27 Nov 2026). With Cotlet.dev you build your own Revelation Pets API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/revelationpets

**How do I connect Revelation Pets to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Revelation Pets once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Revelation Pets API key.

**Is there a way to use Claude with Revelation Pets?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Revelation Pets account.

**Is there a Revelation Pets MCP server?**

Revelation Pets has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Revelation Pets account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Revelation Pets have an API or MCP server I can use for my business?**

Revelation Pets has a read-only API for Gold plan subscribers, with calls for bookings, one booking, payments and customers. It has no official MCP server (checked 27 Nov 2026). Cotlet.dev works in your Revelation Pets account in a browser, including the parts the API does not cover.

**Can ChatGPT or Claude change vaccinations or notes in Revelation Pets?**

The Revelation Pets API cannot write. Cotlet.dev works in the same screens you use, so it can prepare changes and apply them after your approval.

## Find it on

- [Revelation Pets on Cotlet.dev](https://cotlet.dev/integrations/mcp/revelationpets?utm_source=github&utm_medium=readme&utm_campaign=revelationpets&utm_content=find)
- [PyPI package revelationpets-mcp](https://pypi.org/project/revelationpets-mcp/)
- [Odel](https://odel.app/modules/cotlet/revelationpets)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/revelationpets/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/revelationpets?utm_source=github&utm_medium=readme&utm_campaign=revelationpets

Start free: https://cotlet.dev/signup?app=revelationpets&utm_source=github&utm_medium=readme&utm_campaign=revelationpets
