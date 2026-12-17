![Support & Real-time Chat — Conversations, messages, staff inbox and Reverb](assets/banners/support-and-realtime.png)

## Chat lifecycle

Visitor chat lives in `app/Livewire/Components/Layout/SupportChat.php`; staff workflow lives in `app/Livewire/Pages/Support/SupportInbox.php`.

| Stage                        | Implementation                                                               |
| ---------------------------- | ---------------------------------------------------------------------------- |
| Initialize                   | Session stores `chat_uuid` and `chat_owner_id`                               |
| Reconnect authenticated user | Finds latest non-staff message UUID for the user when no session UUID exists |
| Anonymous visitor            | Generates UUID and uses null user ID                                         |
| New chat                     | Generates new UUID, clears displayed messages and requests reload            |
| Send                         | Validates message up to 1,000 characters, creates message and broadcasts     |
| Receive                      | Reloads message by ID and current chat UUID                                  |
| Staff inbox                  | Loads conversation metadata and messages                                     |
| Assignment                   | Assigns current staff user and sets status open                              |
| Status                       | Allows open, pending, resolved, closed or spam                               |
| Reply                        | Creates staff message, assigns conversation to sender, resets unread count   |

Guest chat is session-based and does not require an account. Authenticated users can recover their most recent non-staff conversation; anonymous visitors without the original session cannot use that lookup.

`SupportInbox.php` synchronizes existing message groups into `support_conversations` on mount; staff can create conversations using a free-text recipient name. No email or push delivery mechanism is established for new staff conversations.

## Unread messages

The inbox increments `unread_count` for inactive conversations receiving non-staff messages; selecting a conversation resets it. Multiple staff clients may process the same event, so concurrent count accuracy needs review.

## Broadcasting

Laravel Reverb and Echo deliver chat events immediately through `ShouldBroadcastNow`. Staff channel authorization is in `routes/channels.php`.

> [!IMPORTANT]
> Chat confidentiality has not been established; do not enter sensitive personal or donor information in the demonstration chat.

```mermaid
sequenceDiagram
    participant V as Visitor
    participant C as SupportChat
    participant DB as Database
    participant R as Reverb
    participant I as SupportInbox
    participant S as Staff

    V->>C: Open chat
    C->>C: Resolve session UUID
    C->>DB: Load messages
    V->>C: Submit message
    C->>DB: Insert message
    C->>R: Broadcast chat and staff event
    R->>I: Role event
    I->>DB: Update conversation and unread count
    S->>I: Select conversation
    I->>DB: Reset unread count
    S->>I: Send reply
    I->>DB: Insert reply and update assignment
    I->>R: Broadcast message
    R->>C: Chat event
    C->>DB: Retrieve matching message
```

## Runtime configuration

| File                      | Purpose            |
| ------------------------- | ------------------ |
| `config/broadcasting.php` | Reverb connection  |
| `config/reverb.php`       | Server binding     |
| `resources/js/echo.js`    | Browser connection |

Both public and dashboard layouts mount chat. Hosted availability, TLS, origins and proxy behaviour must be checked in the actual deployment. See [Deployment](https://github.com/toon-van-berkel/WaterDefender/wiki/Deployment) and [Troubleshooting](https://github.com/toon-van-berkel/WaterDefender/wiki/Troubleshooting).

[Wiki home](https://github.com/toon-van-berkel/WaterDefender/wiki) · [Repository README](https://github.com/toon-van-berkel/WaterDefender#readme)
