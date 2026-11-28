# Outdoor event planner: a five-agent flow

> Part of [Product name]'s portfolio by [Your name]. Built in Activepieces. **Exported with personal details removed.** The flow is switched off.

**What it does:** [One line, for example: plans a 3-hour outdoor CSR event for 40 people in the next 10 days from live weather, air-quality and holiday data, and saves a draft for a person to send.]

![The flow in Activepieces](flow-canvas.png)

## The team

| Step | Name | Kind | Job |
|---|---|---|---|
| 1 | Trigger: your city | Web form | A person asks for a plan |
| 2 | Place lookup and settings | Code | City to map point and time zone; holds the rule sheet |
| 3 | Orchestrator | AI | Writes the brief every specialist works from |
| 4 to 6 | Fetch weather, air quality, holidays | Code | Public data, passed on untouched |
| 7 to 9 | Weather, air-quality and holiday agents | AI | One fixed handoff card each, one line per date |
| 10 | Planner | AI | Applies the rules in priority order to the cards only |
| 11 | Save draft (not sent) | Gmail | Saves a draft. A person reads it and decides |

## Design rules

1. One job per agent.
2. A fixed handoff card, with no free-text notes field, so hidden instructions in the data have nowhere to ride.
3. Every number carries its source.
4. NOT AVAILABLE beats a guess.
5. A person sends: the flow only ever saves a draft.

## What I would change

[One line: the CP6 change you tested in Block 3, what you predicted, and what happened.]

## To import it

In Activepieces, import the .json file as a new flow. Add your own Gmail connection to step 11, put your own address in To, and check that **Save as Draft is on**. Data: Open-Meteo (free for non-commercial use, data CC BY 4.0) and Nager.Date. Services can change.
