# Channel Contracts

The channel contract layer is the core of TinyChannels. The v2 model keeps
provider I/O portable while preserving enough platform detail for OpenHuman to
route, thread, retry, and observe messages correctly. The exact wire contract
and migration inventory are in the [v2 specification](https://github.com/tinyhumansai/tinychannels/blob/main/docs/spec/contract-v2.md).

## Legacy Channel Trait

`src/traits.rs` defines the legacy direct-provider surface:

- `ChannelMessage` - received message with id, sender, reply target, content,
  channel id, timestamp, and optional thread id.
- `SendMessage` - outbound message with content, recipient, optional subject,
  optional thread id, and optional idempotency key.
- `Channel` - object-safe async provider trait with `send`, `listen`,
  `health_check`, typing indicators, reactions, draft updates, and proactive
  target support.
- `ChannelSendExt` - helper that builds a deterministic outbound intent
  idempotency key before delegating to legacy `send`.

This surface is intentionally still available so existing OpenHuman providers
can migrate incrementally.

## Normalized Inbound Envelope

`ChannelInboundEnvelope` is the normalized inbound contract. It includes:

- `channel` - `ChannelRef` with channel id and optional account id.
- `message_id` - provider message id.
- `conversation` - `ConversationRef` with kind, id, scope, parent, thread, and
  topic fields.
- `sender` - `SenderRef` with ids, name, bot flag, and roles.
- `parts` - ordered typed content such as text, image, video, audio, file,
  voice note, sticker, location, contact, buttons, poll, and native data.
- `text` - compatibility projection retained during migration.
- `access` - DM/group/mention authorization facts.
- `media` - compatibility projection of media references.
- `raw` - optional provider payload for diagnostics or adapter-specific needs.

Legacy helpers project between `ChannelMessage` and `ChannelInboundEnvelope`.
Telegram topic ids are kept distinct from generic thread ids when projecting
legacy `thread_ts` values.

## Normalized Outbound Intent

`ChannelOutboundIntent` is the logical outbound send request. Its ordered
`OutboundContentPart` values carry typed content and voice output; media must
not be encoded in `[IMAGE:]`, `[FILE:]`, or `[VOICE:]` text by v2 adapters. A
text part that literally contains those characters remains ordinary text.
Some legacy provider paths still use marker strings; removing those paths is
part of the unfinished provider migration.

The intent carries:

- `idempotency_key`
- `channel_id`
- `conversation_id`
- `reply_to_id`
- `thread_id`
- `durability`
- `payload`

Payload variants cover text, media, voice, files, polls, presentation blocks,
and native channel data. Legacy JSON send payloads are preserved as
`NativeChannelData` while still gaining deterministic idempotency keys.

## Receipts

`MessageReceipt` normalizes platform send results:

- primary platform message id
- all platform message ids produced by a logical send
- per-part receipts for split or multi-part messages
- thread and reply linkage
- edit and delete tokens
- raw source results

The receipt helpers accept heterogeneous provider results and extract stable
ids from message, chat, room, conversation, JID, and poll fields.

## Capabilities

`ChannelCapabilities` is the single v2 capability declaration for one
configured provider account. It includes:

- typed content support and limits, including separate inbound/outbound voice;
- event, addressing, action, text, delivery, and account facts;
- an extension map for provider-specific facts that have no portable field.

`ChannelStaticCapabilities` and `ChannelPresentationCapabilities` remain as
legacy projections from that descriptor. `DurableFinalDeliveryCapability`
describes durable-final support for text, media, polls, payloads, replies,
threads, reconciliation, hooks, batch sends, and commit timing. Do not treat
the legacy projections as additional provider declarations.

## Adapter Traits

New provider work can implement `ChannelAdapter` and optional extension traits
instead of growing the legacy `Channel` trait:

- base adapter: descriptor, ack policy, start, stop, send, status
- setup validation
- directory listing
- target resolution
- typing indicators
- reactions
- edit/delete
- streaming draft upsert

Adapters send normalized inbound envelopes into a `ChannelInboundSink` and
return normalized receipts from outbound sends.

The traits are available, but most built-in provider implementations have not
yet migrated from `Channel`. A provider is not v2-conformant solely because
these shared types exist; conformance must be demonstrated for every declared
capability.
