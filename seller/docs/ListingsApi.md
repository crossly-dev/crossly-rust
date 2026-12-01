# \ListingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_ai_detection_dispute**](ListingsApi.md#create_ai_detection_dispute) | **POST** /v1/ai-detections/{id}/dispute | Dispute an AI-image detection on your photo (sends it to Crossly review).
[**create_event**](ListingsApi.md#create_event) | **POST** /v1/events | Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.
[**create_event_publish**](ListingsApi.md#create_event_publish) | **POST** /v1/events/{id}/publish | Publish an event: its page goes live, and with notifyFollowers your followers are told once.
[**create_listing**](ListingsApi.md#create_listing) | **POST** /v1/listings | Create a listing and fan out crosspost jobs across platforms.
[**create_listing_bulk**](ListingsApi.md#create_listing_bulk) | **POST** /v1/listings/bulk | Create up to 50 listings in one call, with a result per item.
[**create_listing_bulk_attach_show**](ListingsApi.md#create_listing_bulk_attach_show) | **POST** /v1/listings/bulk-attach-show | Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).
[**create_listing_bulk_automation**](ListingsApi.md#create_listing_bulk_automation) | **POST** /v1/listings/bulk-automation | Run a one-click bulk automation (offers, share, relist, price drop) on a selection.
[**create_listing_bulk_automation_preview**](ListingsApi.md#create_listing_bulk_automation_preview) | **POST** /v1/listings/bulk-automation/preview | Preview a one-click bulk automation: which listings are eligible and why the others are skipped.
[**create_listing_bulk_check_status**](ListingsApi.md#create_listing_bulk_check_status) | **POST** /v1/listings/bulk-check-status | Check listing status on platforms
[**create_listing_bulk_crosspost**](ListingsApi.md#create_listing_bulk_crosspost) | **POST** /v1/listings/bulk-crosspost | Bulk crosspost (no delist phase)
[**create_listing_bulk_crosspost_preflight**](ListingsApi.md#create_listing_bulk_crosspost_preflight) | **POST** /v1/listings/bulk-crosspost/preflight | Preflight a bulk crosspost: which marketplaces can take the selection
[**create_listing_bulk_delete**](ListingsApi.md#create_listing_bulk_delete) | **POST** /v1/listings/bulk-delete | Bulk archive + delist
[**create_listing_bulk_delist**](ListingsApi.md#create_listing_bulk_delist) | **POST** /v1/listings/bulk-delist | Bulk delist from platforms
[**create_listing_bulk_delist_preview**](ListingsApi.md#create_listing_bulk_delist_preview) | **POST** /v1/listings/bulk-delist-preview | Preview which marketplaces a delist would touch
[**create_listing_bulk_duplicate**](ListingsApi.md#create_listing_bulk_duplicate) | **POST** /v1/listings/bulk-duplicate | One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.
[**create_listing_bulk_hard_delete**](ListingsApi.md#create_listing_bulk_hard_delete) | **POST** /v1/listings/bulk-hard-delete | Permanently delete listings (live ones need allowLive)
[**create_listing_bulk_relist**](ListingsApi.md#create_listing_bulk_relist) | **POST** /v1/listings/bulk-relist | Bulk relist across platforms
[**create_listing_bulk_update**](ListingsApi.md#create_listing_bulk_update) | **POST** /v1/listings/bulk-update | Bulk update listing fields
[**create_listing_bulk_update_preview**](ListingsApi.md#create_listing_bulk_update_preview) | **POST** /v1/listings/bulk-update/preview | Preview a bulk listing field update
[**create_listing_by_id**](ListingsApi.md#create_listing_by_id) | **POST** /v1/listings/by-ids | Fetch hydrated listings by ID
[**create_listing_change_set_revert**](ListingsApi.md#create_listing_change_set_revert) | **POST** /v1/listings/change-sets/{id}/revert | Undo a change set.
[**create_listing_check_duplicate**](ListingsApi.md#create_listing_check_duplicate) | **POST** /v1/listings/check-duplicates | Check whether the seller already owns something matching this title/photo, and what to do about it.
[**create_listing_combine**](ListingsApi.md#create_listing_combine) | **POST** /v1/listings/combine | Combine duplicate listings into one: sums their stock, delists and archives the rest.
[**create_listing_csv_export**](ListingsApi.md#create_listing_csv_export) | **POST** /v1/listings/csv/export | Export listings as CSV: the listings list query as `filter`, or `listingIds`, with `columns` [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).
[**create_listing_csv_import_commit**](ListingsApi.md#create_listing_csv_import_commit) | **POST** /v1/listings/csv/import/commit | Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.
[**create_listing_csv_import_validate**](ListingsApi.md#create_listing_csv_import_validate) | **POST** /v1/listings/csv/import/validate | Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.
[**create_listing_delist_outcome_retry**](ListingsApi.md#create_listing_delist_outcome_retry) | **POST** /v1/listings/delist-outcomes/{id}/retry | Retry a sale's failed delist on one marketplace.
[**create_listing_discrepancy_resolve**](ListingsApi.md#create_listing_discrepancy_resolve) | **POST** /v1/listings/{id}/discrepancies/{discrepancyId}/resolve | Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.
[**create_listing_duplicate**](ListingsApi.md#create_listing_duplicate) | **POST** /v1/listings/{id}/duplicate | Copy a listing into 1-50 new drafts titled like the original (no \"[COPY]\" suffix; `duplicatedFromId` links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).
[**create_listing_import_by_url**](ListingsApi.md#create_listing_import_by_url) | **POST** /v1/listings/{id}/import-by-url | Attach a real platform listing to this listing by pasting its live URL.
[**create_listing_issue_dismiss**](ListingsApi.md#create_listing_issue_dismiss) | **POST** /v1/listings/issues/{key}/dismiss | Dismiss a listing issue for 7 or 30 days, or for good.
[**create_listing_issue_fix**](ListingsApi.md#create_listing_issue_fix) | **POST** /v1/listings/issues/{key}/fix | Run a listing issue's one-click fix.
[**create_listing_magic_fill**](ListingsApi.md#create_listing_magic_fill) | **POST** /v1/listings/{id}/magic-fill | Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.
[**create_listing_marketplace_fit**](ListingsApi.md#create_listing_marketplace_fit) | **POST** /v1/listings/marketplace-fit | Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.
[**create_listing_merge**](ListingsApi.md#create_listing_merge) | **POST** /v1/listings/merge | Merge the same item listed on different marketplaces into one listing; all stay live.
[**create_listing_photo_cleanup**](ListingsApi.md#create_listing_photo_cleanup) | **POST** /v1/listings/photos/cleanup | Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan's monthly photo edits (failed photos are free). Returns a jobId to poll.
[**create_listing_photo_variant_revert**](ListingsApi.md#create_listing_photo_variant_revert) | **POST** /v1/listings/photos/variants/{variantId}/revert | Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).
[**create_listing_proposal**](ListingsApi.md#create_listing_proposal) | **POST** /v1/listings/proposals | Propose listing changes for review.
[**create_listing_proposal_apply**](ListingsApi.md#create_listing_proposal_apply) | **POST** /v1/listings/proposals/{id}/apply | Approve proposed changes.
[**create_listing_proposal_regenerate**](ListingsApi.md#create_listing_proposal_regenerate) | **POST** /v1/listings/proposals/{id}/regenerate | Rewrite proposed changes with a new instruction.
[**create_listing_proposal_reject**](ListingsApi.md#create_listing_proposal_reject) | **POST** /v1/listings/proposals/{id}/reject | Reject proposed changes.
[**create_listing_publish_task_discard**](ListingsApi.md#create_listing_publish_task_discard) | **POST** /v1/listings/publish-tasks/{id}/discard | Discard a failed publish task.
[**create_listing_publish_task_retry**](ListingsApi.md#create_listing_publish_task_retry) | **POST** /v1/listings/publish-tasks/retry | Retry failed publish tasks.
[**create_listing_revision_restore**](ListingsApi.md#create_listing_revision_restore) | **POST** /v1/listings/{id}/revisions/{revisionId}/restore | Restore a listing to an earlier version.
[**create_listing_schedule**](ListingsApi.md#create_listing_schedule) | **POST** /v1/listings/schedule | Schedule a publish, delist or relist of listings for a time, or on a drip over days.
[**create_listing_search_parse**](ListingsApi.md#create_listing_search_parse) | **POST** /v1/listings/search/parse | Turn a request in words (\"sold Nike over $50 this month\") into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in `dropped`.
[**create_listing_tag_bulk**](ListingsApi.md#create_listing_tag_bulk) | **POST** /v1/listings/tags/bulk | Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). `dryRun` reports what would change.
[**create_listing_tag_rename**](ListingsApi.md#create_listing_tag_rename) | **POST** /v1/listings/tags/rename | Rename a tag on every listing; merges into `to` when it already exists.
[**create_listing_unschedule**](ListingsApi.md#create_listing_unschedule) | **POST** /v1/listings/{id}/unschedule | Take a listing off the scheduled queue.
[**create_listing_word_check**](ListingsApi.md#create_listing_word_check) | **POST** /v1/listings/word-check | Check a listing's words against the store's word alerts.
[**create_listing_word_rule**](ListingsApi.md#create_listing_word_rule) | **POST** /v1/listing-word-rules | Add a word alert to the store.
[**create_live_destination**](ListingsApi.md#create_live_destination) | **POST** /v1/live/destinations | Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.
[**create_live_destination_test**](ListingsApi.md#create_live_destination_test) | **POST** /v1/live/destinations/{id}/test | Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.
[**create_live_stream**](ListingsApi.md#create_live_stream) | **POST** /v1/live-streams | Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); `fromVault` names those that ship from your Crossly vault.
[**create_live_stream_clip**](ListingsApi.md#create_live_stream_clip) | **POST** /v1/live-streams/{id}/clips | Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.
[**create_live_stream_connection**](ListingsApi.md#create_live_stream_connection) | **POST** /v1/live-streams/{id}/connection | The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured=false (with a reason) when the deployment has no streaming provider.
[**create_live_stream_connection_rotate**](ListingsApi.md#create_live_stream_connection_rotate) | **POST** /v1/live-streams/{id}/connection/rotate | Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.
[**create_live_stream_end**](ListingsApi.md#create_live_stream_end) | **POST** /v1/live-streams/{id}/end | End the show. Idempotent.
[**create_live_stream_next_lineup**](ListingsApi.md#create_live_stream_next_lineup) | **POST** /v1/live-streams/next/lineup | Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.
[**create_live_stream_pin_launch**](ListingsApi.md#create_live_stream_pin_launch) | **POST** /v1/live-streams/{id}/pin-launch | Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns `{ ok }`.
[**create_live_stream_start**](ListingsApi.md#create_live_stream_start) | **POST** /v1/live-streams/{id}/start | Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.
[**create_passport**](ListingsApi.md#create_passport) | **POST** /v1/passports | Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).
[**create_passport_draft**](ListingsApi.md#create_passport_draft) | **POST** /v1/passports/drafts | Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.
[**create_passport_draft_activate**](ListingsApi.md#create_passport_draft_activate) | **POST** /v1/passports/drafts/{id}/activate | Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.
[**create_passport_draft_capture_link**](ListingsApi.md#create_passport_draft_capture_link) | **POST** /v1/passports/drafts/{id}/capture-link | A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.
[**create_passport_print**](ListingsApi.md#create_passport_print) | **POST** /v1/passports/print | Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.
[**create_passport_revoke**](ListingsApi.md#create_passport_revoke) | **POST** /v1/passports/{id}/revoke | Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.
[**create_passport_tag**](ListingsApi.md#create_passport_tag) | **POST** /v1/passports/{id}/tag | Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.
[**create_rental_bulk_rentable**](ListingsApi.md#create_rental_bulk_rentable) | **POST** /v1/rentals/bulk-rentable | Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).
[**create_shop_limit_request**](ListingsApi.md#create_shop_limit_request) | **POST** /v1/shop-limits/requests | Ask for a higher Crossly Shop selling limit.
[**create_story**](ListingsApi.md#create_story) | **POST** /v1/stories | Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.
[**create_variation_group**](ListingsApi.md#create_variation_group) | **POST** /v1/variation-groups | Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\"buy any 3\").
[**create_variation_group_generate**](ListingsApi.md#create_variation_group_generate) | **POST** /v1/variation-groups/generate | Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.
[**create_variation_group_generate_matrix**](ListingsApi.md#create_variation_group_generate_matrix) | **POST** /v1/variation-groups/generate-matrix | Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.
[**create_variation_group_publish**](ListingsApi.md#create_variation_group_publish) | **POST** /v1/variation-groups/{id}/publish | Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.
[**create_video_studio_finalize**](ListingsApi.md#create_video_studio_finalize) | **POST** /v1/video-studio/finalize | Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing's video.
[**create_video_studio_upload_url**](ListingsApi.md#create_video_studio_upload_url) | **POST** /v1/video-studio/upload-url | Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.
[**delete_event**](ListingsApi.md#delete_event) | **DELETE** /v1/events/{id} | Delete a draft, or cancel a published event (its page then says it was called off).
[**delete_listing**](ListingsApi.md#delete_listing) | **DELETE** /v1/listings/{id} | Delist a listing (optionally narrowed to specific platforms via ?platforms=).
[**delete_listing_tag**](ListingsApi.md#delete_listing_tag) | **DELETE** /v1/listings/tags/{tag} | Remove a tag (any case) from every listing.
[**delete_listing_word_rule**](ListingsApi.md#delete_listing_word_rule) | **DELETE** /v1/listing-word-rules/{id} | Remove a word alert.
[**delete_live_clip**](ListingsApi.md#delete_live_clip) | **DELETE** /v1/live-clips/{clipId} | Take a clip down.
[**delete_live_destination**](ListingsApi.md#delete_live_destination) | **DELETE** /v1/live/destinations/{id} | Remove a simulcast destination. Refused while a live show is sending to it.
[**delete_live_stream_pin_launch**](ListingsApi.md#delete_live_stream_pin_launch) | **DELETE** /v1/live-streams/{id}/pin-launch | Unpin the launch from your live show. Returns `{ ok }`.
[**delete_rental_offer**](ListingsApi.md#delete_rental_offer) | **DELETE** /v1/rentals/offers/{platformListingId} | Stop offering a listing for rent (existing bookings stand).
[**delete_story**](ListingsApi.md#delete_story) | **DELETE** /v1/stories/{id} | Take one story slide down before it expires.
[**delete_variation_group**](ListingsApi.md#delete_variation_group) | **DELETE** /v1/variation-groups/{id} | Dissolve a group. Its options stay as ordinary listings.
[**get_event**](ListingsApi.md#get_event) | **GET** /v1/events/{id} | One of your events.
[**get_event_analytic**](ListingsApi.md#get_event_analytic) | **GET** /v1/events/{id}/analytics | Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).
[**get_listing**](ListingsApi.md#get_listing) | **GET** /v1/listings/{id} | Get one listing with its platform rows.
[**get_listing_change_set**](ListingsApi.md#get_listing_change_set) | **GET** /v1/listings/change-sets/{id} | Get a change set with its revisions.
[**get_listing_csv_column**](ListingsApi.md#get_listing_csv_column) | **GET** /v1/listings/csv/columns | The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.
[**get_listing_default**](ListingsApi.md#get_listing_default) | **GET** /v1/listing-defaults | Get the store's listing defaults.
[**get_listing_facet**](ListingsApi.md#get_listing_facet) | **GET** /v1/listings/facets | Distinct brands + categories across listings + inventory.
[**get_listing_photo_cleanup**](ListingsApi.md#get_listing_photo_cleanup) | **GET** /v1/listings/photos/cleanup/{jobId} | A photo cleanup's progress and every photo it replaced (sourceUrl → url, with the variant id to revert).
[**get_listing_proposal**](ListingsApi.md#get_listing_proposal) | **GET** /v1/listings/proposals/{id} | Get a proposal with its items.
[**get_listing_readiness**](ListingsApi.md#get_listing_readiness) | **GET** /v1/listings/{id}/readiness | Check whether a listing has everything each marketplace requires before publishing.
[**get_listing_sku_exist**](ListingsApi.md#get_listing_sku_exist) | **GET** /v1/listings/sku-exists | Check whether a SKU is already used by one of this user's items.
[**get_listing_word_rule**](ListingsApi.md#get_listing_word_rule) | **GET** /v1/listing-word-rules | List the store's word alerts.
[**get_live_destination**](ListingsApi.md#get_live_destination) | **GET** /v1/live/destinations | The store's simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported=false when this deployment's video provider cannot re-broadcast.
[**get_live_setting**](ListingsApi.md#get_live_setting) | **GET** /v1/live-settings | The store's live-show defaults: the control room's preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool's starting entry rule (follow | comment + keyword | tip) and winner count.
[**get_live_show_upcoming**](ListingsApi.md#get_live_show_upcoming) | **GET** /v1/live/shows/upcoming | Your shows that can still take listings (scheduled or live), soonest first. include=whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).
[**get_live_stream_analytic**](ListingsApi.md#get_live_stream_analytic) | **GET** /v1/live-streams/{id}/analytics | A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.
[**get_live_stream_destination**](ListingsApi.md#get_live_stream_destination) | **GET** /v1/live-streams/{id}/destinations | Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly's chat and checkout.
[**get_live_stream_promote**](ListingsApi.md#get_live_stream_promote) | **GET** /v1/live-streams/{id}/promote | A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).
[**get_live_stream_promote_setting**](ListingsApi.md#get_live_stream_promote_setting) | **GET** /v1/live-streams/promote-settings | Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).
[**get_live_stream_recap**](ListingsApi.md#get_live_stream_recap) | **GET** /v1/live-streams/{id}/recap | The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.
[**get_passport**](ListingsApi.md#get_passport) | **GET** /v1/passports/{id} | One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.
[**get_passport_draft**](ListingsApi.md#get_passport_draft) | **GET** /v1/passports/drafts/{id} | A passport draft and its passports (photos, serial, tag and label state of each).
[**get_passport_print**](ListingsApi.md#get_passport_print) | **GET** /v1/passports/print/{jobId} | Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.
[**get_pricing_setting**](ListingsApi.md#get_pricing_setting) | **GET** /v1/pricing/settings | Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.
[**get_pricing_sold_comp**](ListingsApi.md#get_pricing_sold_comp) | **GET** /v1/pricing/sold-comps | What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.
[**get_rental_policy**](ListingsApi.md#get_rental_policy) | **GET** /v1/rentals/policy | The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.
[**get_rental_setting**](ListingsApi.md#get_rental_setting) | **GET** /v1/rentals/settings | The store’s rental defaults (every item inherits them) and its payout timing.
[**get_shop_limit**](ListingsApi.md#get_shop_limit) | **GET** /v1/shop-limits | Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.
[**get_stockx_catalog**](ListingsApi.md#get_stockx_catalog) | **GET** /v1/stockx/catalog | Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.
[**get_stockx_catalog_variant_market_data**](ListingsApi.md#get_stockx_catalog_variant_market_data) | **GET** /v1/stockx/catalog/{productId}/variants/{variantId}/market-data | Lowest ask, highest bid and suggested prices for one StockX size.
[**get_story_analytic**](ListingsApi.md#get_story_analytic) | **GET** /v1/stories/{id}/analytics | One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.
[**list_calendar**](ListingsApi.md#list_calendar) | **GET** /v1/calendar | Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.
[**list_event_attendees**](ListingsApi.md#list_event_attendees) | **GET** /v1/events/{id}/attendees | Who RSVPd: display name, avatar, going or interested, and when. No contact details.
[**list_events**](ListingsApi.md#list_events) | **GET** /v1/events | Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.
[**list_listing_ai_detections**](ListingsApi.md#list_listing_ai_detections) | **GET** /v1/listings/{id}/ai-detections | Crossly's AI-image detections for a listing's photos.
[**list_listing_change_sets**](ListingsApi.md#list_listing_change_sets) | **GET** /v1/listings/change-sets | List change sets (edits that can be undone).
[**list_listing_delist_outcomes**](ListingsApi.md#list_listing_delist_outcomes) | **GET** /v1/listings/delist-outcomes | List delist outcomes: per sale, what happened on every other marketplace.
[**list_listing_discrepancies**](ListingsApi.md#list_listing_discrepancies) | **GET** /v1/listings/{id}/discrepancies | List detected marketplace-drift discrepancies for a listing.
[**list_listing_ids**](ListingsApi.md#list_listing_ids) | **GET** /v1/listings/ids | Filter listings → return matching id list (no pagination).
[**list_listing_issues**](ListingsApi.md#list_listing_issues) | **GET** /v1/listings/issues | List listing issues: what needs attention across the inventory, each with a one-click fix.
[**list_listing_proposals**](ListingsApi.md#list_listing_proposals) | **GET** /v1/listings/proposals | List proposed listing changes.
[**list_listing_publish_tasks**](ListingsApi.md#list_listing_publish_tasks) | **GET** /v1/listings/publish-tasks | List publish tasks (the Publishing queue).
[**list_listing_revisions**](ListingsApi.md#list_listing_revisions) | **GET** /v1/listings/{id}/revisions | List a listing's revisions.
[**list_listing_scheduled**](ListingsApi.md#list_listing_scheduled) | **GET** /v1/listings/scheduled | List the scheduled queue: every publish, delist and relist booked in a window, soonest first.
[**list_listing_tag_suggest**](ListingsApi.md#list_listing_tag_suggest) | **GET** /v1/listings/tags/suggest | Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); `known` = you already use the tag.
[**list_listing_tags**](ListingsApi.md#list_listing_tags) | **GET** /v1/listings/tags | Your listing tags with how many listings carry each, most used first (case-insensitive; `q` filters).
[**list_listings**](ListingsApi.md#list_listings) | **GET** /v1/listings | List active platform listings.
[**list_live_stream_clips**](ListingsApi.md#list_live_stream_clips) | **GET** /v1/live-streams/{id}/clips | The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.
[**list_live_streams**](ListingsApi.md#list_live_streams) | **GET** /v1/live-streams | Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.
[**list_passport_events**](ListingsApi.md#list_passport_events) | **GET** /v1/passports/{id}/events | A passport’s event history, newest first (never a buyer or a price).
[**list_passport_print_targets**](ListingsApi.md#list_passport_print_targets) | **GET** /v1/passports/print-targets | Your printer agents (online, printers, default) and the passport label templates each can print.
[**list_passports**](ListingsApi.md#list_passports) | **GET** /v1/passports | Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.
[**list_rental_offers**](ListingsApi.md#list_rental_offers) | **GET** /v1/rentals/offers | What you offer for rent. Each offer carries `policy`: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with `returnPolicyOverride` when the offer writes its own return text.
[**list_stockx_catalog_variants**](ListingsApi.md#list_stockx_catalog_variants) | **GET** /v1/stockx/catalog/{productId}/variants | List the sizes (variants) of a StockX catalog product.
[**list_stories**](ListingsApi.md#list_stories) | **GET** /v1/stories | Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.
[**list_story_auto**](ListingsApi.md#list_story_auto) | **GET** /v1/stories/auto | Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.
[**update_event**](ListingsApi.md#update_event) | **PATCH** /v1/events/{id} | Edit an event. Omitted fields are unchanged; null clears.
[**update_hotspot**](ListingsApi.md#update_hotspot) | **PUT** /v1/hotspots | Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.
[**update_listing**](ListingsApi.md#update_listing) | **PATCH** /v1/listings/{id} | Edit a listing and fan out update jobs to existing platform listings.
[**update_listing_assignee**](ListingsApi.md#update_listing_assignee) | **PATCH** /v1/listings/assignee | Assign many listings to a teammate, round robin across several, or unassign them (null).
[**update_listing_assignee_by_id**](ListingsApi.md#update_listing_assignee_by_id) | **PATCH** /v1/listings/{id}/assignee | Assign one listing to a teammate, or unassign it (null).
[**update_listing_csv_preset**](ListingsApi.md#update_listing_csv_preset) | **PUT** /v1/listings/csv/presets | Replace the store's saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).
[**update_listing_custom**](ListingsApi.md#update_listing_custom) | **PUT** /v1/listings/{id}/customs | Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.
[**update_listing_default**](ListingsApi.md#update_listing_default) | **PUT** /v1/listing-defaults | Update the store's listing defaults.
[**update_listing_platform_listing**](ListingsApi.md#update_listing_platform_listing) | **PATCH** /v1/listings/{id}/platform-listings/{plId} | Set one marketplace copy's price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy's own currency.
[**update_listing_word_rule**](ListingsApi.md#update_listing_word_rule) | **PATCH** /v1/listing-word-rules/{id} | Change a word alert.
[**update_live_destination**](ListingsApi.md#update_live_destination) | **PATCH** /v1/live/destinations/{id} | Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).
[**update_live_setting**](ListingsApi.md#update_live_setting) | **PUT** /v1/live-settings | Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.
[**update_live_stream**](ListingsApi.md#update_live_stream) | **PATCH** /v1/live-streams/{id} | Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).
[**update_live_stream_destination**](ListingsApi.md#update_live_stream_destination) | **PUT** /v1/live-streams/{id}/destinations | Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.
[**update_live_stream_lineup**](ListingsApi.md#update_live_stream_lineup) | **PUT** /v1/live-streams/{id}/lineup | Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. `fromVault` names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted = every item keeps its source): when one sells the vault ships it, you never pack it.
[**update_live_stream_promote**](ListingsApi.md#update_live_stream_promote) | **PUT** /v1/live-streams/{id}/promote | Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.
[**update_live_stream_promote_setting**](ListingsApi.md#update_live_stream_promote_setting) | **PUT** /v1/live-streams/promote-settings | Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.
[**update_passport**](ListingsApi.md#update_passport) | **PATCH** /v1/passports/{id} | Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).
[**update_passport_draft**](ListingsApi.md#update_passport_draft) | **PATCH** /v1/passports/drafts/{id} | Move a draft to a step, pick its label template, add items or remove draft passports.
[**update_pricing_setting**](ListingsApi.md#update_pricing_setting) | **PUT** /v1/pricing/settings | Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.
[**update_rental_offer**](ListingsApi.md#update_rental_offer) | **PUT** /v1/rentals/offers/{platformListingId} | Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.
[**update_rental_setting**](ListingsApi.md#update_rental_setting) | **PUT** /v1/rentals/settings | Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).
[**update_story_auto**](ListingsApi.md#update_story_auto) | **PUT** /v1/stories/auto/{kind} | Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.
[**update_variation_group**](ListingsApi.md#update_variation_group) | **PATCH** /v1/variation-groups/{id} | Retitle a group, rename its axis, or change a group's purchase rule (written into every member's description).



## create_ai_detection_dispute

> crate::models::CreateAiDetectionDisputeResponse create_ai_detection_dispute(id)
Dispute an AI-image detection on your photo (sends it to Crossly review).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateAiDetectionDisputeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_event

> crate::models::EventResponse create_event(create_event_request)
Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_event_request** | **CreateEventRequest** |  | [required] |

### Return type

**crate::models::EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_event_publish

> crate::models::EventResponse create_event_publish(id)
Publish an event: its page goes live, and with notifyFollowers your followers are told once.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing

> crate::models::CreateListingResponse create_listing(create_listing_request)
Create a listing and fan out crosspost jobs across platforms.

Listing fields go in `data`. Channel apps can also send `categoryId` (GET /v1/categories/search), `itemSpecifics` (validated against GET /v1/categories/:id/aspects; `warnings` lists soft problems), `condition`, `brand`, per-marketplace `overrides` and `policies` (preset ids from GET /v1/policies), folded in the way the web form does: an override replaces the master value on that marketplace, anything derived only fills blanks.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_request** | **CreateListingRequest** |  | [required] |

### Return type

**crate::models::CreateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk

> crate::models::CreateListingBulkResponse create_listing_bulk(create_listing_bulk_request)
Create up to 50 listings in one call, with a result per item.

Each item is a POST /v1/listings body plus a required `clientReferenceId` (your id for it). Items run in order and independently: `data[i].status` is `created`, `existing` (that reference was already used — the listing is returned, nothing is created) or `error` with the code the single route would give. `error` means no listing exists for the item. A listing that was saved but could not be sent to a platform (e.g. no weight) is `created`, with that platform in `skipped` (reason, code, details). `meta` counts each. Retrying a batch only creates what is missing.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_request** | **CreateListingBulkRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_attach_show

> crate::models::CreateListingBulkAttachShowResponse create_listing_bulk_attach_show()
Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateListingBulkAttachShowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_automation

> crate::models::CreateListingBulkAutomationResponse create_listing_bulk_automation()
Run a one-click bulk automation (offers, share, relist, price drop) on a selection.

Body `{ verb, listingIds, params, filters? }`. `verb`: `offer_likers` (params `{ percent | amountCents, base?: \"current\" | \"original\", shippingDiscount?, message?, platforms? }`: a private offer to likers, and to eBay watchers; each marketplace's minimum discount, cooldown and per-listing count apply, and no offer goes below the seller's offer floor or break-even), `share` (`{ platforms? }`), `relist` (`{ platforms?, minAgeDays? }`) or `price_drop` (`{ percent | amountCents, floorCents?, platforms? }`). Up to 500 listings. Each listing comes back with `eligible`, the `platforms` it runs on and why any copy was `skipped`; `skippedWhy` counts the reasons. Starts one workflow run per kind of step (listed in `runs`, visible in the seller's Automation run history); the automation guardrails and plan limits apply to every step.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateListingBulkAutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_automation_preview

> crate::models::CreateAiExtractReceiptResponse create_listing_bulk_automation_preview()
Preview a one-click bulk automation: which listings are eligible and why the others are skipped.

Body `{ verb, listingIds, params, filters? }`. `verb`: `offer_likers` (params `{ percent | amountCents, base?: \"current\" | \"original\", shippingDiscount?, message?, platforms? }`: a private offer to likers, and to eBay watchers; each marketplace's minimum discount, cooldown and per-listing count apply, and no offer goes below the seller's offer floor or break-even), `share` (`{ platforms? }`), `relist` (`{ platforms?, minAgeDays? }`) or `price_drop` (`{ percent | amountCents, floorCents?, platforms? }`). Up to 500 listings. Each listing comes back with `eligible`, the `platforms` it runs on and why any copy was `skipped`; `skippedWhy` counts the reasons. Changes nothing.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateAiExtractReceiptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_check_status

> crate::models::CreateListingBulkDeleteResponse create_listing_bulk_check_status(create_listing_bulk_delete_request)
Check listing status on platforms

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_crosspost

> crate::models::CreateListingBulkCrosspostResponse create_listing_bulk_crosspost(create_listing_bulk_crosspost_request)
Bulk crosspost (no delist phase)

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_crosspost_request** | **CreateListingBulkCrosspostRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkCrosspostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_crosspost_preflight

> crate::models::CreateListingBulkCrosspostPreflightResponse create_listing_bulk_crosspost_preflight(create_listing_bulk_crosspost_preflight_request)
Preflight a bulk crosspost: which marketplaces can take the selection

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_crosspost_preflight_request** | **CreateListingBulkCrosspostPreflightRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkCrosspostPreflightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_delete

> crate::models::CreateListingBulkDeleteResponse create_listing_bulk_delete(create_listing_bulk_delete_request)
Bulk archive + delist

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_delist

> crate::models::CreateListingBulkDeleteResponse create_listing_bulk_delist(create_listing_bulk_delete_request)
Bulk delist from platforms

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_delist_preview

> crate::models::CreateListingBulkDelistPreviewResponse create_listing_bulk_delist_preview(create_listing_bulk_delete_request)
Preview which marketplaces a delist would touch

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkDelistPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_duplicate

> crate::models::CreateListingBulkDuplicateResponse create_listing_bulk_duplicate(create_listing_bulk_duplicate_request)
One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_duplicate_request** | **CreateListingBulkDuplicateRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_hard_delete

> crate::models::CreateListingBulkHardDeleteResponse create_listing_bulk_hard_delete(create_listing_bulk_delete_request)
Permanently delete listings (live ones need allowLive)

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_delete_request** | **CreateListingBulkDeleteRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkHardDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_relist

> crate::models::CreateListingBulkDeleteResponse create_listing_bulk_relist(create_listing_bulk_relist_request)
Bulk relist across platforms

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_relist_request** | **CreateListingBulkRelistRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_update

> crate::models::CreateListingBulkUpdateResponse create_listing_bulk_update(create_listing_bulk_update_request)
Bulk update listing fields

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_update_request** | **CreateListingBulkUpdateRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkUpdateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_bulk_update_preview

> crate::models::CreateListingBulkUpdatePreviewResponse create_listing_bulk_update_preview(create_listing_bulk_update_preview_request)
Preview a bulk listing field update

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_bulk_update_preview_request** | **CreateListingBulkUpdatePreviewRequest** |  | [required] |

### Return type

**crate::models::CreateListingBulkUpdatePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_by_id

> crate::models::CreateListingByIdResponse create_listing_by_id(create_listing_by_id_request)
Fetch hydrated listings by ID

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_by_id_request** | **CreateListingByIdRequest** |  | [required] |

### Return type

**crate::models::CreateListingByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_change_set_revert

> crate::models::CreateListingChangeSetRevertResponse create_listing_change_set_revert(id)
Undo a change set.

Puts every listing of the change set back to its old values and pushes them to the marketplaces. Returns `changeSetId` (the undo, itself undoable), `reverted`, `skipped` ([{ listingId, field }]) and `bulkJobId`. 409 `change_set_already_reverted` when it was undone already; 400 `change_set_nothing_to_revert` when every field was edited again since, `change_set_revert_too_large` over 100 listings for fields other than title / description / price.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_check_duplicate

> crate::models::CreateListingCheckDuplicateResponse create_listing_check_duplicate(create_listing_check_duplicate_request)
Check whether the seller already owns something matching this title/photo, and what to do about it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_check_duplicate_request** | Option<**CreateListingCheckDuplicateRequest**> |  |  |

### Return type

**crate::models::CreateListingCheckDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_combine

> crate::models::CreateListingCombineResponse create_listing_combine(create_listing_merge_request)
Combine duplicate listings into one: sums their stock, delists and archives the rest.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_merge_request** | **CreateListingMergeRequest** |  | [required] |

### Return type

**crate::models::CreateListingCombineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_csv_export

> String create_listing_csv_export()
Export listings as CSV: the listings list query as `filter`, or `listingIds`, with `columns` [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).

### Parameters

This endpoint does not need any parameter.

### Return type

**String**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/csv, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_csv_import_commit

> crate::models::CreateListingCsvImportCommitResponse create_listing_csv_import_commit(create_listing_csv_import_commit_request)
Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_csv_import_commit_request** | **CreateListingCsvImportCommitRequest** |  | [required] |

### Return type

**crate::models::CreateListingCsvImportCommitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_csv_import_validate

> crate::models::CreateListingCsvImportValidateResponse create_listing_csv_import_validate(create_listing_csv_import_commit_request)
Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_csv_import_commit_request** | **CreateListingCsvImportCommitRequest** |  | [required] |

### Return type

**crate::models::CreateListingCsvImportValidateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_delist_outcome_retry

> crate::models::CreateListingDelistOutcomeRetryResponse create_listing_delist_outcome_retry(id, create_listing_delist_outcome_retry_request)
Retry a sale's failed delist on one marketplace.

Returns { saleId, platform, code, message }: `pending` when the delist was sent again, `already_delisted` when the listing is no longer live there. 404 `not_found` without that outcome; 409 `conflict` when it did not fail.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_listing_delist_outcome_retry_request** | **CreateListingDelistOutcomeRetryRequest** |  | [required] |

### Return type

**crate::models::CreateListingDelistOutcomeRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_discrepancy_resolve

> crate::models::CreateListingDiscrepancyResolveResponse create_listing_discrepancy_resolve(id, discrepancy_id, create_listing_discrepancy_resolve_request)
Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**discrepancy_id** | **String** |  | [required] |
**create_listing_discrepancy_resolve_request** | **CreateListingDiscrepancyResolveRequest** |  | [required] |

### Return type

**crate::models::CreateListingDiscrepancyResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_duplicate

> crate::models::CreateListingDuplicateResponse create_listing_duplicate(id, create_listing_duplicate_request)
Copy a listing into 1-50 new drafts titled like the original (no \"[COPY]\" suffix; `duplicatedFromId` links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_listing_duplicate_request** | **CreateListingDuplicateRequest** |  | [required] |

### Return type

**crate::models::CreateListingDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_import_by_url

> crate::models::CreateListingImportByUrlResponse create_listing_import_by_url(id, create_listing_import_by_url_request)
Attach a real platform listing to this listing by pasting its live URL.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_listing_import_by_url_request** | **CreateListingImportByUrlRequest** |  | [required] |

### Return type

**crate::models::CreateListingImportByUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_issue_dismiss

> crate::models::CreateListingIssueDismissResponse create_listing_issue_dismiss(key, create_listing_issue_dismiss_request)
Dismiss a listing issue for 7 or 30 days, or for good.

Returns { key, until } (until null = for good). The issue leaves the queue while it lasts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**key** | **String** | The issue key (from GET /api/v1/listings/issues). | [required] |
**create_listing_issue_dismiss_request** | **CreateListingIssueDismissRequest** |  | [required] |

### Return type

**crate::models::CreateListingIssueDismissResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_issue_fix

> crate::models::CreateListingIssueFixResponse create_listing_issue_fix(key)
Run a listing issue's one-click fix.

delist (sold_but_live, partially_delisted), push_quantity, apply_price (the suggested price), retry_publish, check_status or link_inventory. Returns { key, verb, status, message, bulkJobId }: status `queued` (sent to the marketplace), `done` or `cleared` (nothing left to fix). 400 `manual_fix` for add_sku.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**key** | **String** | The issue key (from GET /api/v1/listings/issues). | [required] |

### Return type

**crate::models::CreateListingIssueFixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_magic_fill

> crate::models::CreateListingMagicFillResponse create_listing_magic_fill(id, create_listing_magic_fill_request)
Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_listing_magic_fill_request** | **CreateListingMagicFillRequest** |  | [required] |

### Return type

**crate::models::CreateListingMagicFillResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_marketplace_fit

> crate::models::CreateListingMarketplaceFitResponse create_listing_marketplace_fit(create_listing_marketplace_fit_request)
Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.

Pass `listingIds` (up to 200), or describe the item with `categoryId` (master category), `brand` and `price` (major units); `platforms` narrows the marketplaces (default: every one you are connected to). Each row: `listPriceCents` (per-platform override, else your price rules), `feeCents` and `feeSource` (schedule | history | flat), `estNetCents`, your `medianDaysToSell` and 30-day `sellThrough` there over the last 365 days for that category/brand, `sampleSize`, `estimated` (the segment had fewer than 5 sales there, so your overall figures were used), `score`, `recommended` (top 3) and a plain-words `reason`. Best first. A listingIds set with none of yours is a 404.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_marketplace_fit_request** | **CreateListingMarketplaceFitRequest** |  | [required] |

### Return type

**crate::models::CreateListingMarketplaceFitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_merge

> crate::models::CreateListingMergeResponse create_listing_merge(create_listing_merge_request)
Merge the same item listed on different marketplaces into one listing; all stay live.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_merge_request** | **CreateListingMergeRequest** |  | [required] |

### Return type

**crate::models::CreateListingMergeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_photo_cleanup

> crate::models::CreateListingPhotoCleanupResponse create_listing_photo_cleanup(create_listing_photo_cleanup_request)
Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan's monthly photo edits (failed photos are free). Returns a jobId to poll.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_photo_cleanup_request** | **CreateListingPhotoCleanupRequest** |  | [required] |

### Return type

**crate::models::CreateListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_photo_variant_revert

> crate::models::CreateListingPhotoVariantRevertResponse create_listing_photo_variant_revert(variant_id)
Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**variant_id** | **String** |  | [required] |

### Return type

**crate::models::CreateListingPhotoVariantRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_proposal

> crate::models::ListingProposalResponse create_listing_proposal(create_listing_proposal_request)
Propose listing changes for review.

Exactly one of: `{ listingIds, generate: { fields: [title, description, specifics, tags], instructions? } }` (the AI writes each listing in the background: 202 with `status: generating`, poll GET /:id), `{ items: [{ listingId, field, after }] }` (fields: title, description, price, condition, brand, size, colors, tags) or `{ rows }` (a bulk-update rows body with \"set\" ops only). Values equal to the listing's are dropped; ones the store's automation guardrails stop are `blocked` with a `reason`. 400 `ai_key_required` without a usable AI key, `proposal_not_stageable` for an op that is not a \"set\".

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_proposal_request** | Option<**CreateListingProposalRequest**> |  |  |

### Return type

**crate::models::ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_proposal_apply

> crate::models::CreateListingProposalApplyResponse create_listing_proposal_apply(id, create_listing_proposal_apply_request)
Approve proposed changes.

Writes the chosen pending items (`itemIds`, or `all: true`) to the listings and pushes them to the marketplaces. An item whose listing changed since it was proposed, or that the guardrails stop, is `blocked` instead. Returns `proposal`, `applied`, `blocked`, `failed` and `changeSetId` (undo it with POST /v1/listings/change-sets/:id/revert). 409 `proposal_not_ready` while the AI is still writing it; 400 `proposal_nothing_pending` when none of the items sent is still pending.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_listing_proposal_apply_request** | Option<**CreateListingProposalApplyRequest**> |  |  |

### Return type

**crate::models::CreateListingProposalApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_proposal_regenerate

> crate::models::ListingProposalResponse create_listing_proposal_regenerate(id, create_listing_proposal_regenerate_request)
Rewrite proposed changes with a new instruction.

The AI writes the chosen pending items (`itemIds`; none = every pending one, at most 25 listings) again following `instructions`. Each counts as one AI enhancement. 409 `proposal_not_ready` while the AI is still writing it; 400 `proposal_nothing_pending` when none of the items sent is still pending.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_listing_proposal_regenerate_request** | Option<**CreateListingProposalRegenerateRequest**> |  |  |

### Return type

**crate::models::ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_proposal_reject

> crate::models::ListingProposalResponse create_listing_proposal_reject(id, create_inventory_csv_export_request)
Reject proposed changes.

Rejects the chosen pending items (`itemIds`; none = every pending item). Nothing is written. 409 `proposal_not_ready` while the AI is still writing it; 400 `proposal_nothing_pending` when none of the items sent is still pending.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_inventory_csv_export_request** | Option<**CreateInventoryCsvExportRequest**> |  |  |

### Return type

**crate::models::ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_publish_task_discard

> crate::models::CreateListingPublishTaskDiscardResponse create_listing_publish_task_discard(id)
Discard a failed publish task.

Moves a failed task to `done` as `discarded`; nothing is sent to the marketplace. 404 for a task that is not yours; 409 for one that is not failed or was already retried or discarded.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateListingPublishTaskDiscardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_publish_task_retry

> crate::models::CreateListingPublishTaskRetryResponse create_listing_publish_task_retry(create_listing_publish_task_retry_request)
Retry failed publish tasks.

Body `{ taskIds: uuid[] (1-200), confirmOverFreeQuota? }`. Returns `{ retried: [{ taskId, bulkJobId }], skipped: [{ taskId, reason }] }`: a task that is not failed, already live on the marketplace, or refused by a plan or marketplace limit is skipped with the reason, never an error for the whole call.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_publish_task_retry_request** | **CreateListingPublishTaskRetryRequest** |  | [required] |

### Return type

**crate::models::CreateListingPublishTaskRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_revision_restore

> crate::models::CreateListingChangeSetRevertResponse create_listing_revision_restore(id, revision_id)
Restore a listing to an earlier version.

Puts the listing back to how it was before that revision: every field it or a later revision changed. 400 `revision_nothing_to_restore` when the listing already matches.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**revision_id** | **String** |  | [required] |

### Return type

**crate::models::CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_schedule

> crate::models::CreateListingScheduleResponse create_listing_schedule(create_listing_schedule_request)
Schedule a publish, delist or relist of listings for a time, or on a drip over days.

`verb` publish (default), delist or relist. mode `at`: every listing at `at`. mode `drip`: `perDay` a day from `startAt`, or spread across `times` (\"HH:MM\" in `tz`) each day. publish: `platforms` = where to publish (omitted = keep the ones booked); new marketplaces pass the plan, the monthly crosspost cap and the fee check (`confirmOverFreeQuota`). delist / relist: `platforms` omitted = every marketplace it is live on. Booking a listing again moves it. Returns { verb, scheduled, skipped[], firstAt, lastAt, days, message }.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_schedule_request** | **CreateListingScheduleRequest** |  | [required] |

### Return type

**crate::models::CreateListingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_search_parse

> crate::models::CreateListingSearchParseResponse create_listing_search_parse(create_listing_search_parse_request)
Turn a request in words (\"sold Nike over $50 this month\") into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in `dropped`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_search_parse_request** | **CreateListingSearchParseRequest** |  | [required] |

### Return type

**crate::models::CreateListingSearchParseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_tag_bulk

> crate::models::CreateListingTagBulkResponse create_listing_tag_bulk(create_listing_tag_bulk_request)
Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). `dryRun` reports what would change.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_tag_bulk_request** | **CreateListingTagBulkRequest** |  | [required] |

### Return type

**crate::models::CreateListingTagBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_tag_rename

> crate::models::CreateListingTagRenameResponse create_listing_tag_rename(create_listing_tag_rename_request)
Rename a tag on every listing; merges into `to` when it already exists.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_listing_tag_rename_request** | **CreateListingTagRenameRequest** |  | [required] |

### Return type

**crate::models::CreateListingTagRenameResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_unschedule

> crate::models::CreateListingUnscheduleResponse create_listing_unschedule(id, create_listing_unschedule_request)
Take a listing off the scheduled queue.

Clears its scheduled publish (a draft stays a draft) and cancels its pending delist / relist. `verb` or `actionId` clears only that booking. Returns { listingId, cleared, message }.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_listing_unschedule_request** | **CreateListingUnscheduleRequest** |  | [required] |

### Return type

**crate::models::CreateListingUnscheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_word_check

> crate::models::CreateListingWordCheckResponse create_listing_word_check()
Check a listing's words against the store's word alerts.

Body: { title?, description?, tags?, brand?, platforms? (marketplace ids; omitted = only the rules that apply everywhere, reported as \"all\"), overrides? ({ <platform>: { title?, description?, tags?, brand? } }, checked instead for that marketplace) }. Returns `blocked` (marketplaces a block hit stops) and `results` [{ platform, blocked, reason, hits: [{ ruleId, pattern, match, field, tagIndex?, start, end, severity, note }] }]. Nothing is saved.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateListingWordCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_listing_word_rule

> crate::models::CreateListingWordRuleResponse create_listing_word_rule()
Add a word alert to the store.

Body: { platform? (a marketplace id or \"all\", default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] = all), severity? (warn | block: a block hit stops that marketplace's publish), note?, enabled? }. A regex that matches empty text or nests repeats is a 400. Returns the rule.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_destination

> crate::models::LiveDestinationResponse create_live_destination(create_live_destination_request)
Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_live_destination_request** | Option<**CreateLiveDestinationRequest**> |  |  |

### Return type

**crate::models::LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_destination_test

> crate::models::LiveDestinationResponse create_live_destination_test(id)
Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream

> crate::models::LiveStreamResponse create_live_stream(create_live_stream_request)
Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); `fromVault` names those that ship from your Crossly vault.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_live_stream_request** | **CreateLiveStreamRequest** |  | [required] |

### Return type

**crate::models::LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream_clip

> crate::models::CreateLiveStreamClipResponse create_live_stream_clip(id, create_live_stream_clip_request)
Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_live_stream_clip_request** | Option<**CreateLiveStreamClipRequest**> |  |  |

### Return type

**crate::models::CreateLiveStreamClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream_connection

> crate::models::CreateLiveStreamConnectionResponse create_live_stream_connection(id)
The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured=false (with a reason) when the deployment has no streaming provider.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream_connection_rotate

> crate::models::CreateLiveStreamConnectionResponse create_live_stream_connection_rotate(id)
Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream_end

> crate::models::LiveStreamResponse create_live_stream_end(id)
End the show. Idempotent.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream_next_lineup

> crate::models::CreateLiveStreamNextLineupResponse create_live_stream_next_lineup(create_live_stream_next_lineup_request)
Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_live_stream_next_lineup_request** | **CreateLiveStreamNextLineupRequest** |  | [required] |

### Return type

**crate::models::CreateLiveStreamNextLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream_pin_launch

> crate::models::OkResponse create_live_stream_pin_launch(id)
Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns `{ ok }`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_live_stream_start

> crate::models::LiveStreamResponse create_live_stream_start(id)
Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_passport

> crate::models::PassportResponse create_passport(create_passport_request)
Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_passport_request** | **CreatePassportRequest** |  | [required] |

### Return type

**crate::models::PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_passport_draft

> crate::models::PassportDraftResponse create_passport_draft(create_passport_draft_request)
Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_passport_draft_request** | Option<**CreatePassportDraftRequest**> |  |  |

### Return type

**crate::models::PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_passport_draft_activate

> crate::models::PassportDraftResponse create_passport_draft_activate(id)
Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_passport_draft_capture_link

> crate::models::CreatePassportDraftCaptureLinkResponse create_passport_draft_capture_link(id)
A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreatePassportDraftCaptureLinkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_passport_print

> crate::models::CreatePassportPrintResponse create_passport_print(create_passport_print_request)
Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_passport_print_request** | Option<**CreatePassportPrintRequest**> |  |  |

### Return type

**crate::models::CreatePassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_passport_revoke

> crate::models::PassportResponse create_passport_revoke(id)
Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_passport_tag

> crate::models::PassportResponse create_passport_tag(id, create_passport_tag_request)
Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_passport_tag_request** | **CreatePassportTagRequest** |  | [required] |

### Return type

**crate::models::PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_rental_bulk_rentable

> crate::models::CreateRentalBulkRentableResponse create_rental_bulk_rentable(create_rental_bulk_rentable_request)
Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_rental_bulk_rentable_request** | **CreateRentalBulkRentableRequest** |  | [required] |

### Return type

**crate::models::CreateRentalBulkRentableResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_shop_limit_request

> crate::models::CreateShopLimitRequestResponse create_shop_limit_request(create_shop_limit_request_request)
Ask for a higher Crossly Shop selling limit.

One pending request at a time (409 otherwise). Approved on the spot when your last 90 days are clean (no auto-cancelled orders, disputes lost or chargebacks lost) and every number asked is at most twice your current limit; otherwise Crossly staff review it. `valueCents` is US cents.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_shop_limit_request_request** | **CreateShopLimitRequestRequest** |  | [required] |

### Return type

**crate::models::CreateShopLimitRequestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_story

> crate::models::CreateStoryResponse create_story(create_story_request)
Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_story_request** | **CreateStoryRequest** |  | [required] |

### Return type

**crate::models::CreateStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_variation_group

> crate::models::CreateVariationGroupResponse create_variation_group(create_variation_group_request)
Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\"buy any 3\").

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_variation_group_request** | **CreateVariationGroupRequest** |  | [required] |

### Return type

**crate::models::CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_variation_group_generate

> crate::models::CreateVariationGroupGenerateResponse create_variation_group_generate(create_variation_group_generate_request)
Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_variation_group_generate_request** | **CreateVariationGroupGenerateRequest** |  | [required] |

### Return type

**crate::models::CreateVariationGroupGenerateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_variation_group_generate_matrix

> crate::models::CreateVariationGroupGenerateMatrixResponse create_variation_group_generate_matrix(create_variation_group_generate_matrix_request)
Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_variation_group_generate_matrix_request** | **CreateVariationGroupGenerateMatrixRequest** |  | [required] |

### Return type

**crate::models::CreateVariationGroupGenerateMatrixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_variation_group_publish

> crate::models::CreateVariationGroupPublishResponse create_variation_group_publish(id, create_variation_group_publish_request)
Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_variation_group_publish_request** | **CreateVariationGroupPublishRequest** |  | [required] |

### Return type

**crate::models::CreateVariationGroupPublishResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_video_studio_finalize

> crate::models::CreateVideoStudioFinalizeResponse create_video_studio_finalize(create_video_studio_finalize_request)
Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing's video.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_video_studio_finalize_request** | Option<**CreateVideoStudioFinalizeRequest**> |  |  |

### Return type

**crate::models::CreateVideoStudioFinalizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_video_studio_upload_url

> crate::models::CreateVideoStudioUploadUrlResponse create_video_studio_upload_url()
Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateVideoStudioUploadUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_event

> crate::models::DeleteEventResponse delete_event(id)
Delete a draft, or cancel a published event (its page then says it was called off).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteEventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_listing

> crate::models::DeleteListingResponse delete_listing(id, platforms, platform_listing_ids)
Delist a listing (optionally narrowed to specific platforms via ?platforms=).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**platforms** | Option<**String**> | Comma-separated platform slugs to limit the delist fan-out. |  |
**platform_listing_ids** | Option<**String**> | Comma-separated platform listing ids — end only those copies (e.g. one eBay site's copy). |  |

### Return type

**crate::models::DeleteListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_listing_tag

> crate::models::UpdatedResponse delete_listing_tag(tag)
Remove a tag (any case) from every listing.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**tag** | **String** |  | [required] |

### Return type

**crate::models::UpdatedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_listing_word_rule

> crate::models::DeleteListingWordRuleResponse delete_listing_word_rule(id)
Remove a word alert.

Removes the store's own rule (`deleted: true`). For a built-in it removes the store's changes, so Crossly's version applies again (`deleted: false`, `rule`).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_live_clip

> crate::models::DeleteLiveClipResponse delete_live_clip(clip_id)
Take a clip down.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**clip_id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_live_destination

> crate::models::DeleteStoryResponse delete_live_destination(id)
Remove a simulcast destination. Refused while a live show is sending to it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_live_stream_pin_launch

> crate::models::OkResponse delete_live_stream_pin_launch(id)
Unpin the launch from your live show. Returns `{ ok }`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_rental_offer

> crate::models::DeleteLiveClipResponse delete_rental_offer(platform_listing_id)
Stop offering a listing for rent (existing bookings stand).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform_listing_id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_story

> crate::models::DeleteStoryResponse delete_story(id)
Take one story slide down before it expires.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_variation_group

> crate::models::DeleteLiveClipResponse delete_variation_group(id)
Dissolve a group. Its options stay as ordinary listings.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_event

> crate::models::EventResponse get_event(id)
One of your events.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_event_analytic

> crate::models::GetEventAnalyticResponse get_event_analytic(id)
Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetEventAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing

> crate::models::GetListingResponse get_listing(id)
Get one listing with its platform rows.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_change_set

> crate::models::GetListingChangeSetResponse get_listing_change_set(id)
Get a change set with its revisions.

The change set and up to 200 of its revisions, each with its field `diff` ({ field: { from, to } }).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetListingChangeSetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_csv_column

> crate::models::GetListingCsvColumnResponse get_listing_csv_column()
The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetListingCsvColumnResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_default

> crate::models::GetListingDefaultResponse get_listing_default()
Get the store's listing defaults.

`ai` ({ tone: neutral | friendly | professional | humorous, length: standard | concise, `fillOptionalFields`, `instructions` { title, description, condition }, `templates` [{ id, name, prompt }] }), `descriptionFooter` (appended to every published description), `marketplaceFooters` (a marketplace's own footer, instead of the store's), `defaultMarketplaces` (where a new listing starts; [] = every listable one), `photoFit` (marketplace id → crop | pad_white | pad_black: how its photos are fitted to its frame on publish; absent = as uploaded), `staleAfterDays`, `requireSku` and `version`.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_facet

> crate::models::GetListingFacetResponse get_listing_facet()
Distinct brands + categories across listings + inventory.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetListingFacetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_photo_cleanup

> crate::models::GetListingPhotoCleanupResponse get_listing_photo_cleanup(job_id)
A photo cleanup's progress and every photo it replaced (sourceUrl → url, with the variant id to revert).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**job_id** | **String** |  | [required] |

### Return type

**crate::models::GetListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_proposal

> crate::models::ListingProposalResponse get_listing_proposal(id)
Get a proposal with its items.

Every item: the listing, the `field`, `before` (its value when proposed) and `after` (the proposed value), `status` and, when blocked or failed, the `reason`. Poll it while `status` is `generating`.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_readiness

> crate::models::GetListingReadinessResponse get_listing_readiness(id, platforms)
Check whether a listing has everything each marketplace requires before publishing.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**platforms** | Option<**String**> | Comma-separated platform ids. |  |

### Return type

**crate::models::GetListingReadinessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_sku_exist

> crate::models::GetListingSkuExistResponse get_listing_sku_exist(sku)
Check whether a SKU is already used by one of this user's items.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sku** | **String** |  | [required] |

### Return type

**crate::models::GetListingSkuExistResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_listing_word_rule

> crate::models::GetListingWordRuleResponse get_listing_word_rule()
List the store's word alerts.

`rules`: [{ id, platform (a marketplace id or \"all\"), pattern, match (word | regex), fields ([] = title, description, tags and brand), severity (warn | block), note, enabled, builtIn }]. Crossly's built-ins come first with id `default:<key>`; a block-severity hit stops that marketplace's publish.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_destination

> crate::models::GetLiveDestinationResponse get_live_destination()
The store's simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported=false when this deployment's video provider cannot re-broadcast.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetLiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_setting

> crate::models::GetLiveSettingResponse get_live_setting()
The store's live-show defaults: the control room's preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool's starting entry rule (follow | comment + keyword | tip) and winner count.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_show_upcoming

> crate::models::GetLiveShowUpcomingResponse get_live_show_upcoming(include)
Your shows that can still take listings (scheduled or live), soonest first. include=whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**include** | Option<**String**> |  |  |

### Return type

**crate::models::GetLiveShowUpcomingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_stream_analytic

> crate::models::GetLiveStreamAnalyticResponse get_live_stream_analytic(id)
A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetLiveStreamAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_stream_destination

> crate::models::GetLiveStreamDestinationResponse get_live_stream_destination(id)
Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly's chat and checkout.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_stream_promote

> crate::models::GetLiveStreamPromoteResponse get_live_stream_promote(id)
A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_stream_promote_setting

> crate::models::GetLiveStreamPromoteSettingResponse get_live_stream_promote_setting()
Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_live_stream_recap

> crate::models::GetLiveStreamRecapResponse get_live_stream_recap(id)
The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetLiveStreamRecapResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_passport

> crate::models::GetPassportResponse get_passport(id)
One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetPassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_passport_draft

> crate::models::PassportDraftResponse get_passport_draft(id)
A passport draft and its passports (photos, serial, tag and label state of each).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_passport_print

> crate::models::GetPassportPrintResponse get_passport_print(job_id)
Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**job_id** | **String** |  | [required] |

### Return type

**crate::models::GetPassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_pricing_setting

> crate::models::GetPricingSettingResponse get_pricing_setting()
Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_pricing_sold_comp

> crate::models::GetPricingSoldCompResponse get_pricing_sold_comp(market_sku_id, condition, listing_id)
What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**market_sku_id** | Option<**String**> |  |  |
**condition** | Option<**String**> |  |  |
**listing_id** | Option<**String**> |  |  |

### Return type

**crate::models::GetPricingSoldCompResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_rental_policy

> crate::models::GetRentalPolicyResponse get_rental_policy(listing_id)
The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**listing_id** | Option<**String**> |  |  |

### Return type

**crate::models::GetRentalPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_rental_setting

> crate::models::GetRentalSettingResponse get_rental_setting()
The store’s rental defaults (every item inherits them) and its payout timing.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_shop_limit

> crate::models::GetShopLimitResponse get_shop_limit()
Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.

Per seller account, shared by all your stores. Counts live + scheduled Crossly Shop listings once each; value is the US-dollar shop price x quantity (an auction at max(start, reserve, buy-now)). Drafts, sold/ended listings and Trade Block posts are not counted, and selling frees space at once. `unlimited` is true for sandbox sellers.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetShopLimitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_stockx_catalog

> crate::models::GetStockxCatalogResponse get_stockx_catalog(q, page, page_size)
Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | **String** |  | [required] |
**page** | Option<**i32**> |  |  |
**page_size** | Option<**i32**> |  |  |

### Return type

**crate::models::GetStockxCatalogResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_stockx_catalog_variant_market_data

> crate::models::GetStockxCatalogVariantMarketDataResponse get_stockx_catalog_variant_market_data(product_id, variant_id, currency)
Lowest ask, highest bid and suggested prices for one StockX size.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** |  | [required] |
**variant_id** | **String** |  | [required] |
**currency** | Option<**String**> |  |  |

### Return type

**crate::models::GetStockxCatalogVariantMarketDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_story_analytic

> crate::models::GetStoryAnalyticResponse get_story_analytic(id)
One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetStoryAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_calendar

> crate::models::ListCalendarResponse list_calendar(from, to, kinds)
Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.

Soonest first. Each entry: `kind`, `source` (the exact feature, e.g. brand_drop or auction), `title`, `startsAt` / `endsAt` (ISO 8601; an all-day entry runs 00:00Z to 00:00Z the day after its last), `href` (the dashboard page that manages it) and `conflict` with `conflicts[]` ({ id, reason }) when it clashes with another entry: a drop during a live show, a timed sale while you are on vacation. Default window: a week back to 60 days ahead; at most 186 days. `meta.partial` is true when a source could not be read.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**from** | Option<**String**> | Start: YYYY-MM-DD or an ISO 8601 date-time. |  |
**to** | Option<**String**> | End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time. |  |
**kinds** | Option<**String**> | Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end. Default: every kind. |  |

### Return type

**crate::models::ListCalendarResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_event_attendees

> crate::models::ListEventAttendeesResponse list_event_attendees(id)
Who RSVPd: display name, avatar, going or interested, and when. No contact details.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListEventAttendeesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_events

> crate::models::ListEventsResponse list_events()
Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_ai_detections

> crate::models::ListListingAiDetectionsResponse list_listing_ai_detections(id)
Crossly's AI-image detections for a listing's photos.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListListingAiDetectionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_change_sets

> crate::models::ListListingChangeSetsResponse list_listing_change_sets(limit, before, source)
List change sets (edits that can be undone).

Every action that changed listings: `source` (editor, bulk_edit, grid, ai_improve, repricer, workflow, api, mcp, restore, revert), `rowCount` listings, the `fields` it touched, who made it (`actor.kind`: user, member, workflow, ai, api, mcp, system), `revertedAt` once undone and a `sample` of its listings. Filter with `source`. Kept 90 days. Newest first, keyset-paged: pass `meta.nextBefore` as `before` for the next page; absent on the last page.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**limit** | Option<**f32**> |  |  |
**before** | Option<**String**> |  |  |
**source** | Option<**String**> |  |  |

### Return type

**crate::models::ListListingChangeSetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_delist_outcomes

> crate::models::ListListingDelistOutcomesResponse list_listing_delist_outcomes(from, status, listing_id, page, limit)
List delist outcomes: per sale, what happened on every other marketplace.

Sales newest first, the last 60 days by default (`from` reaches further, up to 90). Each row: `saleId`, `listingId`, `listingTitle`, `soldOn`, `detectedAt`, `qtySold`, `qtyRemaining` and `outcomes[]` ({ platform, accountSlot, code, at, error, attempt }), code one of delisted, delisted_after_offer_cancel, qty_decremented, not_listed, already_delisted, disabled_by_policy, failed_connection, failed_unexpected, pending. `status` narrows to sales with a failed outcome, one still pending, or all settled (done). Retry a failed one with POST /api/v1/listings/delist-outcomes/:saleId/retry.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**from** | Option<**String**> | Only sales from this time on (ISO date or date-time). |  |
**status** | Option<**String**> |  |  |
**listing_id** | Option<**String**> | Only this listing's sales. |  |
**page** | Option<**i32**> |  |  |
**limit** | Option<**i32**> |  |  |

### Return type

**crate::models::ListListingDelistOutcomesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_discrepancies

> crate::models::ListListingDiscrepanciesResponse list_listing_discrepancies(id)
List detected marketplace-drift discrepancies for a listing.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListListingDiscrepanciesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_ids

> crate::models::ListListingIdsResponse list_listing_ids()
Filter listings → return matching id list (no pagination).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListListingIdsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_issues

> crate::models::ListListingIssuesResponse list_listing_issues(_type, listing_id, page, limit)
List listing issues: what needs attention across the inventory, each with a one-click fix.

Open (not dismissed) issues, most severe first. Each: `key`, `type` (one of sold_but_live, partially_delisted, qty_mismatch, price_drift, missing_sku, publish_failed, stale_sync, unlinked_live), `severity`, `listingId`, `listingTitle`, `platform`, `accountSlot`, `reason`, `fix` ({ verb, label }), and for qty_mismatch `listedQuantity` / `expectedQuantity`, for price_drift `listedPrice` / `suggestedPrice` / `currency`. `meta.counts` holds the open issues per type whatever `type` filter is on. Fix one with POST /api/v1/listings/issues/:key/fix, set one aside with POST /api/v1/listings/issues/:key/dismiss.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**_type** | Option<**String**> |  |  |
**listing_id** | Option<**String**> | Only this listing's issues. |  |
**page** | Option<**i32**> |  |  |
**limit** | Option<**i32**> |  |  |

### Return type

**crate::models::ListListingIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_proposals

> crate::models::ListListingProposalsResponse list_listing_proposals(status, source, limit, before)
List proposed listing changes.

Proposals waiting for review or already reviewed: `source` (ai_bulk, mcp, workflow, manual, api), `status` (generating, open, closed, failed), item `counts` by status (pending, applied, rejected, blocked, failed) and `listingCount`. Filter with `status` (open, closed, all) and `source`. Newest first, keyset-paged: pass `meta.nextBefore` as `before` for the next page.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> |  |  |
**source** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |
**before** | Option<**String**> |  |  |

### Return type

**crate::models::ListListingProposalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_publish_tasks

> crate::models::ListListingPublishTasksResponse list_listing_publish_tasks(state, limit, cursor, platform, listing_id)
List publish tasks (the Publishing queue).

One row per listing × marketplace of a crosspost, update, delist or relist job in the last 30 days, newest first. `state`: `active` (default), `failed` or `done`. Optional `platform`, `listingId`. Keyset paging: pass `meta.nextCursor` back as `cursor`. `meta.counts` holds the total per state. Retry failed tasks with POST /v1/listings/publish-tasks/retry.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**state** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |
**cursor** | Option<**String**> |  |  |
**platform** | Option<**String**> |  |  |
**listing_id** | Option<**String**> |  |  |

### Return type

**crate::models::ListListingPublishTasksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_revisions

> crate::models::ListListingRevisionsResponse list_listing_revisions(id, limit, before)
List a listing's revisions.

Each revision: `diff` ({ field: { from, to } } over title, description, price, quantity, condition, brand, size, color, tags, sku, images, category), the change set it belongs to (`changeSetId`, `source`, `label`), who made it (`actor`) and `revertedAt` when that change set was undone. Newest first, keyset-paged: pass `meta.nextBefore` as `before` for the next page; absent on the last page.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**limit** | Option<**f32**> |  |  |
**before** | Option<**String**> |  |  |

### Return type

**crate::models::ListListingRevisionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_scheduled

> crate::models::ListListingScheduledResponse list_listing_scheduled(from, to, verb)
List the scheduled queue: every publish, delist and relist booked in a window, soonest first.

Each entry: `key`, `listingId`, `title`, `imageUrl`, `listingStatus`, `verb` (publish, delist or relist), `platforms` (null = every marketplace the listing is live on when it fires), `runAt` and `actionId` (the delist / relist booking; null for a publish). Default window: now to 31 days on, at most 62 days. `meta` holds the window. Book or move with POST /api/v1/listings/schedule, clear with POST /api/v1/listings/:id/unschedule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**from** | Option<**String**> |  |  |
**to** | Option<**String**> |  |  |
**verb** | Option<**String**> |  |  |

### Return type

**crate::models::ListListingScheduledResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_tag_suggest

> crate::models::ListListingTagSuggestResponse list_listing_tag_suggest(listing_id)
Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); `known` = you already use the tag.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**listing_id** | **String** |  | [required] |

### Return type

**crate::models::ListListingTagSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listing_tags

> crate::models::ListListingTagsResponse list_listing_tags(q, limit)
Your listing tags with how many listings carry each, most used first (case-insensitive; `q` filters).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**limit** | Option<**i32**> |  |  |

### Return type

**crate::models::ListListingTagsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_listings

> crate::models::ListListingsResponse list_listings(page, limit, platform, status, sku, updated_since, kind, tag, still_live, assignee, sort_by, sort_order, listed_days_min, listed_days_max, no_price_change_days, engagement_min)
List active platform listings.

Each row carries `pricing`: `avgAsking` (average price across its active marketplace rows, per-platform overrides and price rules applied) and `avgSale` (average price per unit sold, refunds netted), each `{ amount, currency, count }` or null. Never averaged across currencies.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page** | Option<**i32**> |  |  |[default to 1]
**limit** | Option<**i32**> |  |  |[default to 25]
**platform** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**sku** | Option<**String**> | Exact SKU match: look up the row a supplier product maps to. |  |
**updated_since** | Option<**String**> | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. |  |
**kind** | Option<**String**> | Physical goods or Web3 assets (NFT listings). Omit for both. |  |
**tag** | Option<**Vec<String>**> | Only listings carrying ANY of these tags (case-insensitive): repeat `tag` or comma-separate. |  |
**still_live** | Option<**bool**> | Only listings still active on at least one marketplace. With status=sold: sold items still buyable somewhere (a delist failed, is pending or never ran). |  |
**assignee** | Option<**String**> | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id. |  |
**sort_by** | Option<**String**> | Order (default created_at). health = quality score (asc = worst first); days_listed = days since first listed (desc = stalest first); last_price_change = when the price last changed (asc = longest unchanged); likes / watchers / views = current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first). |  |
**sort_order** | Option<**String**> | Default desc. |  |
**listed_days_min** | Option<**i32**> | Listed at least this many days. |  |
**listed_days_max** | Option<**i32**> | Listed at most this many days. |  |
**no_price_change_days** | Option<**i32**> | The price has not changed for at least this many days. |  |
**engagement_min** | Option<**i32**> | At least this many likes + watchers across the listing's marketplaces. |  |

### Return type

**crate::models::ListListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_live_stream_clips

> crate::models::ListLiveStreamClipsResponse list_live_stream_clips(id)
The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListLiveStreamClipsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_live_streams

> crate::models::ListLiveStreamsResponse list_live_streams()
Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListLiveStreamsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_passport_events

> crate::models::ListPassportEventsResponse list_passport_events(id)
A passport’s event history, newest first (never a buyer or a price).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListPassportEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_passport_print_targets

> crate::models::ListPassportPrintTargetsResponse list_passport_print_targets()
Your printer agents (online, printers, default) and the passport label templates each can print.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListPassportPrintTargetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_passports

> crate::models::ListPassportsResponse list_passports(q, status, custody, tag, printed, item_id, platform_listing_id, cursor, limit)
Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |
**status** | Option<**String**> |  |  |
**custody** | Option<**String**> |  |  |
**tag** | Option<**String**> |  |  |
**printed** | Option<**String**> |  |  |
**item_id** | Option<**String**> |  |  |
**platform_listing_id** | Option<**String**> |  |  |
**cursor** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |

### Return type

**crate::models::ListPassportsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_rental_offers

> crate::models::ListRentalOffersResponse list_rental_offers()
What you offer for rent. Each offer carries `policy`: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with `returnPolicyOverride` when the offer writes its own return text.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListRentalOffersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_stockx_catalog_variants

> crate::models::ListStockxCatalogVariantsResponse list_stockx_catalog_variants(product_id)
List the sizes (variants) of a StockX catalog product.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**product_id** | **String** |  | [required] |

### Return type

**crate::models::ListStockxCatalogVariantsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_stories

> crate::models::ListStoriesResponse list_stories()
Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListStoriesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_story_auto

> crate::models::ListStoryAutoResponse list_story_auto()
Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_event

> crate::models::EventResponse update_event(id, update_event_request)
Edit an event. Omitted fields are unchanged; null clears.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_event_request** | **UpdateEventRequest** |  | [required] |

### Return type

**crate::models::EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_hotspot

> crate::models::UpdateHotspotResponse update_hotspot(update_hotspot_request)
Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_hotspot_request** | **UpdateHotspotRequest** |  | [required] |

### Return type

**crate::models::UpdateHotspotResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing

> crate::models::UpdateListingResponse update_listing(id, update_listing_request)
Edit a listing and fan out update jobs to existing platform listings.

The fields to change go in `changes` (a sparse object, e.g. `{ \"changes\": { \"price\": 24.99 } }`). `data` is accepted as an alias of `changes` (the name create and bulk create use); sending both is a 400. Omit `platforms` to push the edit everywhere the listing is live.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_listing_request** | **UpdateListingRequest** |  | [required] |

### Return type

**crate::models::UpdateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_assignee

> crate::models::UpdateOrderAssigneeResponse update_listing_assignee()
Assign many listings to a teammate, round robin across several, or unassign them (null).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::UpdateOrderAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_assignee_by_id

> crate::models::UpdateOrderAssigneeByIdResponse update_listing_assignee_by_id(id)
Assign one listing to a teammate, or unassign it (null).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::UpdateOrderAssigneeByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_csv_preset

> crate::models::UpdateListingCsvPresetResponse update_listing_csv_preset()
Replace the store's saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::UpdateListingCsvPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_custom

> crate::models::UpdateListingCustomResponse update_listing_custom(id, update_listing_custom_request)
Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_listing_custom_request** | **UpdateListingCustomRequest** |  | [required] |

### Return type

**crate::models::UpdateListingCustomResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_default

> crate::models::UpdateListingDefaultResponse update_listing_default()
Update the store's listing defaults.

Only the fields sent change. `ai` merges one level deep (`{ ai: { tone: \"friendly\" } }` keeps the rest); `ai.templates` (at most 10, each { id?, name, prompt }; a template without an id gets one), `marketplaceFooters`, `defaultMarketplaces` and `photoFit` (marketplace id → none | crop | pad_white | pad_black) replace the whole list or map. Unknown keys are a 400. Send `expectedVersion` to refuse a save over a newer one (409). Returns the listing defaults.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::UpdateListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_platform_listing

> crate::models::UpdateListingPlatformListingResponse update_listing_platform_listing(id, pl_id, update_listing_platform_listing_request)
Set one marketplace copy's price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy's own currency.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**pl_id** | **String** |  | [required] |
**update_listing_platform_listing_request** | **UpdateListingPlatformListingRequest** |  | [required] |

### Return type

**crate::models::UpdateListingPlatformListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_listing_word_rule

> crate::models::CreateListingWordRuleResponse update_listing_word_rule(id)
Change a word alert.

Only the fields sent change ({ platform? (a marketplace id or \"all\", default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] = all), severity? (warn | block: a block hit stops that marketplace's publish), note?, enabled? }). A built-in (`default:<key>`) takes only `enabled` and `severity`. Returns the rule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_live_destination

> crate::models::LiveDestinationResponse update_live_destination(id, update_live_destination_request)
Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_live_destination_request** | Option<**UpdateLiveDestinationRequest**> |  |  |

### Return type

**crate::models::LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_live_setting

> crate::models::GetLiveSettingResponse update_live_setting(update_live_setting_request)
Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_live_setting_request** | Option<**UpdateLiveSettingRequest**> |  |  |

### Return type

**crate::models::GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_live_stream

> crate::models::LiveStreamResponse update_live_stream(id, update_live_stream_request)
Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_live_stream_request** | Option<**UpdateLiveStreamRequest**> |  |  |

### Return type

**crate::models::LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_live_stream_destination

> crate::models::GetLiveStreamDestinationResponse update_live_stream_destination(id, update_live_stream_destination_request)
Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_live_stream_destination_request** | Option<**UpdateLiveStreamDestinationRequest**> |  |  |

### Return type

**crate::models::GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_live_stream_lineup

> crate::models::UpdateLiveStreamLineupResponse update_live_stream_lineup(id, update_live_stream_lineup_request)
Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. `fromVault` names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted = every item keeps its source): when one sells the vault ships it, you never pack it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_live_stream_lineup_request** | **UpdateLiveStreamLineupRequest** |  | [required] |

### Return type

**crate::models::UpdateLiveStreamLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_live_stream_promote

> crate::models::GetLiveStreamPromoteResponse update_live_stream_promote(id, update_live_stream_promote_request)
Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_live_stream_promote_request** | Option<**UpdateLiveStreamPromoteRequest**> |  |  |

### Return type

**crate::models::GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_live_stream_promote_setting

> crate::models::GetLiveStreamPromoteSettingResponse update_live_stream_promote_setting(update_live_stream_promote_setting_request)
Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_live_stream_promote_setting_request** | Option<**UpdateLiveStreamPromoteSettingRequest**> |  |  |

### Return type

**crate::models::GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_passport

> crate::models::UpdatePassportResponse update_passport(id, update_passport_request)
Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_passport_request** | Option<**UpdatePassportRequest**> |  |  |

### Return type

**crate::models::UpdatePassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_passport_draft

> crate::models::PassportDraftResponse update_passport_draft(id, update_passport_draft_request)
Move a draft to a step, pick its label template, add items or remove draft passports.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_passport_draft_request** | Option<**UpdatePassportDraftRequest**> |  |  |

### Return type

**crate::models::PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_pricing_setting

> crate::models::GetPricingSettingResponse update_pricing_setting(update_pricing_setting_request)
Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_pricing_setting_request** | **UpdatePricingSettingRequest** |  | [required] |

### Return type

**crate::models::GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_rental_offer

> crate::models::UpdateRentalOfferResponse update_rental_offer(platform_listing_id, update_rental_offer_request)
Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform_listing_id** | **String** |  | [required] |
**update_rental_offer_request** | **UpdateRentalOfferRequest** |  | [required] |

### Return type

**crate::models::UpdateRentalOfferResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_rental_setting

> crate::models::GetRentalSettingResponse update_rental_setting(update_rental_setting_request)
Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_rental_setting_request** | Option<**UpdateRentalSettingRequest**> |  |  |

### Return type

**crate::models::GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_story_auto

> crate::models::UpdateStoryAutoResponse update_story_auto(kind, enabled_request)
Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**kind** | **String** |  | [required] |
**enabled_request** | **EnabledRequest** |  | [required] |

### Return type

**crate::models::UpdateStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_variation_group

> crate::models::CreateVariationGroupResponse update_variation_group(id, update_variation_group_request)
Retitle a group, rename its axis, or change a group's purchase rule (written into every member's description).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_variation_group_request** | Option<**UpdateVariationGroupRequest**> |  |  |

### Return type

**crate::models::CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

