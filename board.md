# Plainboard

> Your board as plain text. Edit by hand, or open it in Plainboard.
> Machine-readable data is in the JSON block at the bottom — keep it when hand-editing.

## 🔴 Now — this week

- [ ] **Send the project proposal** `Work` `P0` `impact 3` `effort S` ⚡ — finish slide 4, email by 5pm
- [ ] **Book a dentist appointment** `Health` `P1` `impact 2` `effort S` ⚡
- [ ] **Reply to Sam about the weekend** `Personal` `P2` `impact 2` `effort S` ⚡ — pick a day

## 🚀 Ready — do next

- [ ] **Publish the landing page** `Work` `P1` `impact 3` `effort M` ⚡ — swap the hero copy, then deploy ([link](https://github.com/arjxn-py/plainboard))
  - 💬 (Mon, 09:14) hero copy still reads too jargon-y

## 🔄 In progress

- [ ] **Migrate the database** `Work` `P1` `impact 3` `effort L` — test on staging first

## 📥 Backlog & someday

- [ ] **Learn Rust — read the book** `Learning` `P3` `impact 2` `effort L`
- [ ] **Renew passport** `Admin` `P2` `impact 1` `effort M`

## ✅ Recently done

- Yesterday · Cleared the inbox to zero
- Mon · Shipped the weekly report

<!-- plainboard:v1 -->
```json
{
  "items": [
    { "id": "proposal", "section": "now", "tag": "now", "dom": "work", "title": "Send the project proposal", "pri": 0, "imp": 3, "eff": 1, "next": "finish slide 4, email by 5pm" },
    { "id": "dentist", "section": "now", "tag": "now", "dom": "health", "title": "Book a dentist appointment", "pri": 1, "imp": 2, "eff": 1 },
    { "id": "reply-sam", "section": "now", "tag": "inbox", "dom": "personal", "title": "Reply to Sam about the weekend", "pri": 2, "imp": 2, "eff": 1, "next": "pick a day" },
    { "id": "landing", "section": "ship", "tag": "ship", "dom": "work", "title": "Publish the landing page", "pri": 1, "imp": 3, "eff": 2, "next": "swap the hero copy, then deploy", "link": "https://github.com/arjxn-py/plainboard" },
    { "id": "db-migrate", "section": "flight", "tag": "review", "dom": "work", "title": "Migrate the database", "pri": 1, "imp": 3, "eff": 3, "next": "test on staging first" },
    { "id": "learn-rust", "section": "inbox", "tag": "idea", "dom": "learn", "title": "Learn Rust — read the book", "pri": 3, "imp": 2, "eff": 3 },
    { "id": "passport", "section": "inbox", "tag": "inbox", "dom": "admin", "title": "Renew passport", "pri": 2, "imp": 1, "eff": 2 }
  ],
  "shipped": [
    ["Yesterday", "Cleared the inbox to zero"],
    ["Mon", "Shipped the weekly report"]
  ],
  "state": {
    "done": {},
    "comments": {
      "landing": [ { "x": "hero copy still reads too jargon-y", "t": "Mon, 09:14" } ]
    }
  }
}
```
