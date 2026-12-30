# Restaurant Chatbot (Dialogflow ES)

A conversational chatbot for a restaurant ("Foodie Restaurant") built with **Google Dialogflow ES**. It answers common customer questions and collects table reservations through a guided, multi-turn conversation.

## Features

- Table reservation with guided slot filling (guests, date/time, name, phone number)
- Menu guidance by cuisine, with a follow-up offer to reserve a table
- Restaurant timings, delivery and takeaway information
- Prices and deals
- Friendly welcome responses and a helpful fallback message
- Supports Roman Urdu phrases such as "haan" and "Kitni price hai?"

## Tech Stack

| Component | Tool |
|---|---|
| NLU platform | Google Dialogflow ES |
| Language | English (with some Roman Urdu training phrases) |
| Time zone | Asia/Karachi |
| Fulfillment | Built-in responses (no webhook) |

## Intents

| Intent | Purpose |
|---|---|
| Welcome Intent / Default Welcome Intent | Greets the user and lists what the bot can do |
| Table Reservation | Collects number of guests and date/time |
| Guest Details (follow-up) | Collects name and phone number, confirms the request |
| Menu Guidance | Suggests food by cuisine and offers a table booking |
| Menu Guidance - yes | Moves the user into the reservation flow |
| Menu Guidance - yes - no | Cancels the booking politely |
| Restaurant Timing | Opening hours |
| Delivery Services | Delivery area, time and takeaway |
| Prices and Deals | Price ranges and deals |
| Default Fallback Intent | Handles unrecognised input |

**Custom entity:** `cuisine` (Pizza, Burger, BBQ, Desi, Dessert, Drinks) with synonyms such as "biryani", "tikka" and "ice cream".

## Conversation Flows

**Table booking**
`Book a table` -> bot asks guests and date/time -> bot asks name and phone -> confirmation

**Menu to booking**
`I want pizza` -> bot suggests the Pizza menu and offers a table -> `yes` -> guests and date/time -> name and phone -> confirmation

## Repository Structure

```
dialogflow-restaurant-bot/
|-- README.md
|-- .gitignore
|-- ResturantBot-import.zip   (ready to import into Dialogflow)
|-- screenshots/
`-- agent/
    |-- agent.json
    |-- package.json
    |-- intents/
    `-- entities/
```

## Setup (Import the Agent)

1. Open the [Dialogflow ES console](https://dialogflow.cloud.google.com/) and create a new agent (or open an existing one).
2. Go to **Agent settings (gear icon) -> Export and Import**.
3. Click **Restore from zip** and select `ResturantBot-import.zip`.
4. Type `RESTORE` to confirm, then test in the **Try it now** panel.

## Example Prompts

- "Hi"
- "Book a table for 4 tomorrow at 8 pm"
- "I want pizza" -> "yes"
- "What are your timings?"
- "Do you deliver?"
- "How much is a pizza?"

## Test Cases

| ID | Scenario | Input | Expected Response |
|---|---|---|---|
| TC-01 | Greeting | "Hello" | Welcome message listing available help |
| TC-02 | Full reservation in one message | "Table for 2 tomorrow at 8 pm" | Asks for name and phone number |
| TC-03 | Missing slots | "Book a table" | Bot asks "How many guests?" then date and time |
| TC-04 | Complete booking | Name and phone after TC-02 | Confirmation using the given name and phone |
| TC-05 | Menu to booking | "I want pizza", then "yes" | Pizza suggestion, then booking questions |
| TC-06 | Decline booking | "I feel like a burger", then "no" | Polite message that booking is cancelled |
| TC-07 | Timings | "When do you open?" | Open every day 12 pm to 12 am |
| TC-08 | Delivery | "Do you have takeaway?" | Delivery details and takeaway availability |
| TC-09 | Prices | "Kitni price hai?" | Price ranges for pizza, burgers and desi dishes |
| TC-10 | Unknown input | "What is the weather?" | Fallback message listing supported topics |

## Screenshots

**Intents list (with follow-up intents)**

![Intents list](screenshots/intents-list.png)

**Intent configuration (Prices and Deals)**

![Prices and Deals intent](screenshots/prices-deals-intent.png)

## Author

**Areesha Shabbir**, Software Engineering student, Minhaj University Lahore. Aspiring Software Quality Assurance engineer.
