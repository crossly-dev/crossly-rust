# \BuyerApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_buyer_activity**](BuyerApi.md#create_buyer_activity) | **POST** /v1/buyer/activity | Report an item your user is looking at, and get our answer.
[**create_buyer_auction_bid**](BuyerApi.md#create_buyer_auction_bid) | **POST** /v1/buyer/auctions/{slug}/bids | Place a bid, optionally with a proxy maximum. A WINNING BID IS CHARGED AUTOMATICALLY.
[**create_buyer_auction_pay**](BuyerApi.md#create_buyer_auction_pay) | **POST** /v1/buyer/auctions/{slug}/pay | Pay for an auction you won whose automatic charge did not go through.
[**create_buyer_auction_retract**](BuyerApi.md#create_buyer_auction_retract) | **POST** /v1/buyer/auctions/{slug}/retract | Retract your bids under eBay’s rules — a typo, a changed listing, or an unreachable seller.
[**create_buyer_board**](BuyerApi.md#create_buyer_board) | **POST** /v1/buyer/boards | Create an outfit board.
[**create_buyer_board_item**](BuyerApi.md#create_buyer_board_item) | **POST** /v1/buyer/boards/{id}/items | Add a listing (by slug) to a board, at the next free spot.
[**create_buyer_break_spot_hold**](BuyerApi.md#create_buyer_break_spot_hold) | **POST** /v1/buyer/breaks/{id}/spots/{spotId}/hold | Hold a spot in a pick-your-spot break, then buy it through checkout before the hold lapses.
[**create_buyer_buyback_request**](BuyerApi.md#create_buyer_buyback_request) | **POST** /v1/buyer/buybacks/{id}/request | Ask Crossly to buy an item back under its buyback guarantee.
[**create_buyer_cart_item**](BuyerApi.md#create_buyer_cart_item) | **POST** /v1/buyer/cart/items | Add a listing to your cart.
[**create_buyer_cart_item_save_for_later**](BuyerApi.md#create_buyer_cart_item_save_for_later) | **POST** /v1/buyer/cart/items/{id}/save-for-later | Move a cart line to saved-for-later.
[**create_buyer_cart_optimizer**](BuyerApi.md#create_buyer_cart_optimizer) | **POST** /v1/buyer/cart-optimizer | Cart optimizer: send a shopping list (one item per line, \"2 Charizard Base Set\") and get the cheapest delivered basket across sellers — one pick per line, items + each seller’s shipping with free-shipping thresholds applied. fewestPackages prefers fewer sellers. Nothing is added to the cart.
[**create_buyer_cart_quote**](BuyerApi.md#create_buyer_cart_quote) | **POST** /v1/buyer/cart/quote | Price the cart, delivered — item, shipping, tax, total.
[**create_buyer_cart_saved_move_to_cart**](BuyerApi.md#create_buyer_cart_saved_move_to_cart) | **POST** /v1/buyer/cart/saved/{id}/move-to-cart | Move a saved item back into your cart, at today’s price.
[**create_buyer_case_counter**](BuyerApi.md#create_buyer_case_counter) | **POST** /v1/buyer/cases/{id}/counter | Propose your own refund figure on a case.
[**create_buyer_case_escalate**](BuyerApi.md#create_buyer_case_escalate) | **POST** /v1/buyer/cases/{id}/escalate | Ask Crossly to step in on a case.
[**create_buyer_case_message**](BuyerApi.md#create_buyer_case_message) | **POST** /v1/buyer/cases/{id}/messages | Post a message on a case thread.
[**create_buyer_case_respond**](BuyerApi.md#create_buyer_case_respond) | **POST** /v1/buyer/cases/{id}/respond | Accept or reject the seller’s partial-refund offer on a case.
[**create_buyer_case_withdraw**](BuyerApi.md#create_buyer_case_withdraw) | **POST** /v1/buyer/cases/{id}/withdraw | Withdraw a case you opened.
[**create_buyer_catalog_listing_rental**](BuyerApi.md#create_buyer_catalog_listing_rental) | **POST** /v1/buyer/catalog/listings/{slug}/rental | Book a rental. Returns a Stripe PaymentIntent client secret for rent + shipping both ways + deposit; the dates are held 30 minutes for payment. Crossly buys both labels; the deposit comes back after the item does.
[**create_buyer_catalog_listing_rental_quote**](BuyerApi.md#create_buyer_catalog_listing_rental_quote) | **POST** /v1/buyer/catalog/listings/{slug}/rental/quote | Price a rental: rent (the cheaper of by-the-day and by-the-week), both shipping legs once a ship-to is given, and the deposit. `problem` says why the dates can’t be booked.
[**create_buyer_catalog_listing_video_request**](BuyerApi.md#create_buyer_catalog_listing_video_request) | **POST** /v1/buyer/catalog/listings/{slug}/video-requests | Ask the seller for a video of an item (one open request per item). The seller is notified; their answer appears on the listing for every buyer.
[**create_buyer_company**](BuyerApi.md#create_buyer_company) | **POST** /v1/buyer/company | Create a buyer company: name, taxId?, website?. You become its owner; a user is in at most one company.
[**create_buyer_company_approval**](BuyerApi.md#create_buyer_company_approval) | **POST** /v1/buyer/company/approvals | Ask for approval of a trade order above your limit: sellerUserId, amountCents, note?, poReference?. Good for 7 days, used once at checkout.
[**create_buyer_company_approval_decide**](BuyerApi.md#create_buyer_company_approval_decide) | **POST** /v1/buyer/company/approvals/{id}/decide | Approve or decline a pending request (owner, accounts payable): decision approved | declined, note?.
[**create_buyer_company_member**](BuyerApi.md#create_buyer_company_member) | **POST** /v1/buyer/company/members | Invite a teammate by email (owner): role owner | buyer | accounts_payable | viewer, approvalLimitCents for a buyer (orders above it need an approval).
[**create_buyer_conversation_invite**](BuyerApi.md#create_buyer_conversation_invite) | **POST** /v1/buyer/conversations/{id}/invite | Invite a friend into a chat with a seller: a single-use link (7 days) that makes whoever opens it a guest who can read and post. Only the thread’s buyer can invite; at most 5 guests.
[**create_buyer_conversation_join**](BuyerApi.md#create_buyer_conversation_join) | **POST** /v1/buyer/conversations/join/{token} | Join a chat you were invited into, as a guest.
[**create_buyer_event_rsvp**](BuyerApi.md#create_buyer_event_rsvp) | **POST** /v1/buyer/events/{slug}/rsvp | RSVP to an event: going (counts against its capacity) or interested.
[**create_buyer_feedback**](BuyerApi.md#create_buyer_feedback) | **POST** /v1/buyer/feedback | Leave feedback on up to 25 orders at once, with optional detailed seller ratings.
[**create_buyer_fit_ref**](BuyerApi.md#create_buyer_fit_ref) | **POST** /v1/buyer/fit/refs | Save a reference garment (flat measurements, inches) to compare listings against.
[**create_buyer_following_seller_seen**](BuyerApi.md#create_buyer_following_seller_seen) | **POST** /v1/buyer/following/sellers/seen | Clear the \"new listings\" count on a followed seller, or on all of them.
[**create_buyer_gift_card**](BuyerApi.md#create_buyer_gift_card) | **POST** /v1/buyer/gift-cards | Start a gift card purchase.
[**create_buyer_gift_card_redeem**](BuyerApi.md#create_buyer_gift_card_redeem) | **POST** /v1/buyer/gift-cards/redeem | Redeem a gift card code into your own balance.
[**create_buyer_group_buy_join**](BuyerApi.md#create_buyer_group_buy_join) | **POST** /v1/buyer/group-buys/{id}/join | Join a group buy with a quantity (up to its per-buyer max): a hold (or, for pay-now pools, a charge refunded the difference) at the starting price, settled at the price the group reaches. `linkToken` opens a link-only pool. Checked against this key’s spending controls; send an Idempotency-Key.
[**create_buyer_group_buy_leave**](BuyerApi.md#create_buyer_group_buy_leave) | **POST** /v1/buyer/group-buys/{id}/leave | Leave a group buy and release your hold.
[**create_buyer_hunt**](BuyerApi.md#create_buyer_hunt) | **POST** /v1/buyer/hunts | Start a buyer-agent hunt — over a search (filters), or auto-buy on one listing (listingSlug: buy it once its price, sale applied, is within maxPriceCents). `offer` and `buy` modes also need buyer:checkout:write, and the budget is checked against this key’s spending controls.
[**create_buyer_instant_offer_accept**](BuyerApi.md#create_buyer_instant_offer_accept) | **POST** /v1/buyer/instant-offers/{id}/accept | Accept Crossly’s instant offer on a collection item. Ops then send a prepaid label; the store credit is paid once the item arrives and checks out.
[**create_buyer_layaway_cancel**](BuyerApi.md#create_buyer_layaway_cancel) | **POST** /v1/buyer/layaways/{id}/cancel | Cancel a layaway: everything paid comes back except the layaway fee (10% of the price, at most $15).
[**create_buyer_layaway_pay**](BuyerApi.md#create_buyer_layaway_pay) | **POST** /v1/buyer/layaways/{id}/pay | Pay some (at least $1) or all of what is left now, on the saved card. Paid in full, it ships.
[**create_buyer_listing_audio_summary**](BuyerApi.md#create_buyer_listing_audio_summary) | **POST** /v1/buyer/listings/{slug}/audio-summary | Record the spoken summary of a listing (cached per listing version). 503 naming TTS_API_KEY when no speech provider is configured.
[**create_buyer_listing_split**](BuyerApi.md#create_buyer_listing_split) | **POST** /v1/buyer/listings/{slug}/split | Split a purchase: one pay link per person; nobody is charged until all have paid.
[**create_buyer_listing_subscribe**](BuyerApi.md#create_buyer_listing_subscribe) | **POST** /v1/buyer/listings/{slug}/subscribe | Subscribe & save: a standing order charged to your saved card every interval. Checked against this key’s spending controls; send an Idempotency-Key.
[**create_buyer_listing_try_on**](BuyerApi.md#create_buyer_listing_try_on) | **POST** /v1/buyer/listings/{slug}/try-on | Render an AI try-on of this listing on the buyer’s own photo (base64 `photo`, or `reuseLastPhoto`). `confirmSelfAdult` must be true: the photo is of the buyer and they are 18+. Wearables only; capped per day; 503 naming TRYON_API_KEY when no image model is configured.
[**create_buyer_loyalty_reward_redeem**](BuyerApi.md#create_buyer_loyalty_reward_redeem) | **POST** /v1/buyer/loyalty/{clubId}/rewards/{rewardId}/redeem | Spend points on a reward (Idempotency-Key required: a retry answers the same redemption). A price reward answers a single-use code.
[**create_buyer_market_bid**](BuyerApi.md#create_buyer_market_bid) | **POST** /v1/buyer/market/bids | Place a fixed-price market bid. SPENDS MONEY: it fills against the lowest ask at or under your price and charges your saved card (plus the fast-ship premium when fastShip is set and it fills from vault stock). deliverTo vault keeps it in your Crossly vault; gradeWith sends a raw card to a Grading run first. Checked against this key’s spending controls; send an Idempotency-Key.
[**create_buyer_market_watch**](BuyerApi.md#create_buyer_market_watch) | **POST** /v1/buyer/market/watches | Watch a market variant: alert at or below a price, or on any drop.
[**create_buyer_offer**](BuyerApi.md#create_buyer_offer) | **POST** /v1/buyer/offers | Offer a price on a listing.
[**create_buyer_offer_respond**](BuyerApi.md#create_buyer_offer_respond) | **POST** /v1/buyer/offers/{id}/respond | Answer a seller’s counteroffer — accept, decline, or counter back.
[**create_buyer_order_cancel**](BuyerApi.md#create_buyer_order_cancel) | **POST** /v1/buyer/orders/{id}/cancel | Cancel an order before it ships — refunds it in full.
[**create_buyer_order_inr**](BuyerApi.md#create_buyer_order_inr) | **POST** /v1/buyer/orders/{id}/inr | Open an item-not-received case.
[**create_buyer_order_received**](BuyerApi.md#create_buyer_order_received) | **POST** /v1/buyer/orders/{id}/received | Confirm you received an order.
[**create_buyer_order_tip**](BuyerApi.md#create_buyer_order_tip) | **POST** /v1/buyer/orders/{id}/tip | Tip the seller on one of your shipped orders, charged to your saved card. One tip per order; $1–$500; checked against this key’s spending controls.
[**create_buyer_pack_fairness_rotate**](BuyerApi.md#create_buyer_pack_fairness_rotate) | **POST** /v1/buyer/packs/fairness/rotate | Reveal your current server seed and start a new one (optionally with your own client seed). Refused while an opening is awaiting payment.
[**create_buyer_pack_open**](BuyerApi.md#create_buyer_pack_open) | **POST** /v1/buyer/packs/{slug}/open | Open a pack. SPENDS MONEY: charges the pack price to your saved card, then pulls one real item by the published odds (provably fair: see /buyer/packs/fairness) into your Crossly vault. confirmAdult must be true. Checked against this key’s spending controls; send an Idempotency-Key.
[**create_buyer_pack_opening_sell_back**](BuyerApi.md#create_buyer_pack_opening_sell_back) | **POST** /v1/buyer/pack-openings/{id}/sell-back | Sell a pull straight back for Crossly credit at the pack’s buyback rate, within its window, while it is still in your vault.
[**create_buyer_passport_claim**](BuyerApi.md#create_buyer_passport_claim) | **POST** /v1/buyer/passports/{code}/claim | Claim a passport as the item’s current owner — the buyer of its latest Crossly sale, or (after a sale on another marketplace) with the transfer code from the card in the box — shown as “in its owner’s hands” until it sells again.
[**create_buyer_protection_plan_cancel**](BuyerApi.md#create_buyer_protection_plan_cancel) | **POST** /v1/buyer/protection-plans/{id}/cancel | Cancel a protection plan. The insurer decides what is refundable (pro-rata after the free-look window); that amount goes back to the card.
[**create_buyer_purchase_fit**](BuyerApi.md#create_buyer_purchase_fit) | **POST** /v1/buyer/purchases/{id}/fit | Say how a delivered purchase fit: true_to_size, small or large. It teaches your size memory and, pooled with other buyers, how the brand runs.
[**create_buyer_purchase_return**](BuyerApi.md#create_buyer_purchase_return) | **POST** /v1/buyer/purchases/{id}/return | Return a purchase under the seller’s policy, or send back a try-at-home item. With reason doesnt_fit, `fit` (small | large) says which way, and it feeds your size memory.
[**create_buyer_registry**](BuyerApi.md#create_buyer_registry) | **POST** /v1/buyer/registries | Start a gift registry (wedding, baby, birthday, housewarming, graduation, other). Items are added like any wishlist item; set shipAddressId to one of your saved addresses so guests can buy — they never see it.
[**create_buyer_registry_gift_thanked**](BuyerApi.md#create_buyer_registry_gift_thanked) | **POST** /v1/buyer/registries/{id}/gifts/{giftId}/thanked | Tick a gift as thanked (or untick it).
[**create_buyer_rental_arrival_photo**](BuyerApi.md#create_buyer_rental_arrival_photo) | **POST** /v1/buyer/rentals/{id}/arrival-photos | Photograph a rental on arrival (URLs you uploaded): your side of the condition record.
[**create_buyer_rental_buyout**](BuyerApi.md#create_buyer_rental_buyout) | **POST** /v1/buyer/rentals/{id}/buyout | Buy the item you are renting: the price less the rent-to-own credit → clientSecret.
[**create_buyer_rental_cancel**](BuyerApi.md#create_buyer_rental_cancel) | **POST** /v1/buyer/rentals/{id}/cancel | Cancel a rental that has not shipped: everything is refunded.
[**create_buyer_rental_claim_response**](BuyerApi.md#create_buyer_rental_claim_response) | **POST** /v1/buyer/rentals/{id}/claim-response | Answer a deposit claim: accept (the claim is paid, the rest refunded) or dispute (Crossly decides).
[**create_buyer_rental_delivered**](BuyerApi.md#create_buyer_rental_delivered) | **POST** /v1/buyer/rentals/{id}/delivered | Confirm your rental arrived.
[**create_buyer_rental_extension**](BuyerApi.md#create_buyer_rental_extension) | **POST** /v1/buyer/rentals/{id}/extensions | Ask for more days. Auto-approved extensions return a clientSecret to pay with Stripe.
[**create_buyer_rental_extension_pay**](BuyerApi.md#create_buyer_rental_extension_pay) | **POST** /v1/buyer/rentals/{id}/extensions/{extensionId}/pay | Pay for an extension the seller approved → clientSecret.
[**create_buyer_rental_identity_start**](BuyerApi.md#create_buyer_rental_identity_start) | **POST** /v1/buyer/rentals/identity/start | Start the ID check renting needs (Stripe Identity: photo ID + selfie). Open `url` (hosted) or use `clientSecret` with Stripe.js.
[**create_buyer_rental_return_shipped**](BuyerApi.md#create_buyer_rental_return_shipped) | **POST** /v1/buyer/rentals/{id}/return-shipped | Say you sent your rental back (optionally with photos).
[**create_buyer_return_cancel**](BuyerApi.md#create_buyer_return_cancel) | **POST** /v1/buyer/returns/{id}/cancel | Cancel a return before it ships.
[**create_buyer_return_tracking**](BuyerApi.md#create_buyer_return_tracking) | **POST** /v1/buyer/returns/{id}/tracking | Add tracking to a return you shipped on your own label.
[**create_buyer_seller_club_join**](BuyerApi.md#create_buyer_seller_club_join) | **POST** /v1/buyer/sellers/{sellerUserId}/club/join | Join a seller’s loyalty club (free). Your tier’s discount then applies to their items — the best of it and any other rate you have with them, never stacked.
[**create_buyer_seller_loyalty_join**](BuyerApi.md#create_buyer_seller_loyalty_join) | **POST** /v1/buyer/sellers/{sellerUserId}/loyalty/join | Join a seller’s loyalty club. Invite-only clubs take only invited buyers. Your tier and its perks are granted at once.
[**create_buyer_seller_report**](BuyerApi.md#create_buyer_seller_report) | **POST** /v1/buyer/sellers/{username}/report | Report a seller to Crossly’s trust team.
[**create_buyer_split_cancel**](BuyerApi.md#create_buyer_split_cancel) | **POST** /v1/buyer/splits/{id}/cancel | Cancel a split you organised; every held share is released.
[**create_buyer_store_report**](BuyerApi.md#create_buyer_store_report) | **POST** /v1/buyer/stores/{slug}/report | Report a store to Crossly’s trust team.
[**create_buyer_together**](BuyerApi.md#create_buyer_together) | **POST** /v1/buyer/together | Start a shop-together room.
[**create_buyer_together_item**](BuyerApi.md#create_buyer_together_item) | **POST** /v1/buyer/together/{code}/items | Add a listing to a shop-together board.
[**create_buyer_together_item_vote**](BuyerApi.md#create_buyer_together_item_vote) | **POST** /v1/buyer/together/{code}/items/{id}/vote | Vote an item on a room’s board up (1), down (-1) or clear (0).
[**create_buyer_together_join**](BuyerApi.md#create_buyer_together_join) | **POST** /v1/buyer/together/{code}/join | Join a shop-together room by its code.
[**create_buyer_together_leave**](BuyerApi.md#create_buyer_together_leave) | **POST** /v1/buyer/together/{code}/leave | Leave a shop-together room.
[**create_buyer_together_message**](BuyerApi.md#create_buyer_together_message) | **POST** /v1/buyer/together/{code}/messages | Say something in a shop-together room.
[**create_buyer_total_request**](BuyerApi.md#create_buyer_total_request) | **POST** /v1/buyer/total-requests | Ask a seller for one combined shipping total on everything of theirs in your cart.
[**create_buyer_vault_list**](BuyerApi.md#create_buyer_vault_list) | **POST** /v1/buyer/vault/{id}/list | Sell a vault item on the market at your price. It is already authenticated, so when it sells nothing ships in: the buyer keeps it vaulted or it ships straight to them.
[**create_buyer_vault_unlist**](BuyerApi.md#create_buyer_vault_unlist) | **POST** /v1/buyer/vault/{id}/unlist | Take a vault item off the market; it stays stored.
[**create_buyer_vault_withdraw**](BuyerApi.md#create_buyer_vault_withdraw) | **POST** /v1/buyer/vault/{id}/withdraw | Ship a vault item home, standard or expedited. The shipping, any storage it owes and the early-withdrawal fee (within 90 days of arriving) are charged to your saved card now, all checked against this key’s spending controls; send an Idempotency-Key.
[**create_buyer_wholesale_catalog_apply**](BuyerApi.md#create_buyer_wholesale_catalog_apply) | **POST** /v1/buyer/wholesale/catalogs/{storeSlug}/{catalogSlug}/apply | Apply to a store's wholesale catalog: { message?, answers [{ id, value }], resaleCertUrl?, resaleCertState?, taxId?, businessInfo? }. The seller's requirements are enforced (400 trade_apply_requirements names the first one missing); the seller reviews the request.
[**create_buyer_wholesale_freight_request**](BuyerApi.md#create_buyer_wholesale_freight_request) | **POST** /v1/buyer/wholesale/freight-requests | Ask a seller to quote freight for their lines in your cart (an order over their pallet threshold): { sellerUserId, weightLbs?, shipTo? { postalCode, country, city?, region?, liftgate?, dock? }, note? }. One open request per seller.
[**create_buyer_wholesale_invoice_pay_link**](BuyerApi.md#create_buyer_wholesale_invoice_pay_link) | **POST** /v1/buyer/wholesale/invoices/{id}/pay-link | A hosted payment page for an on-account invoice: amountCents? (part of the balance, at least $1), method? card | ach. Nothing is charged until the buyer completes the page.
[**create_buyer_wholesale_order_sheet**](BuyerApi.md#create_buyer_wholesale_order_sheet) | **POST** /v1/buyer/wholesale/order-sheets | Save an order sheet: name, lines [{ platformListingId, listingVariantId?, catalogId?, quantity }] from one seller, optional catalogId, poReference, note.
[**create_buyer_wholesale_quote**](BuyerApi.md#create_buyer_wholesale_quote) | **POST** /v1/buyer/wholesale/quotes | Ask one seller for a quote: items [{ platformListingId, listingVariantId?, quantity, targetUnitPriceCents? }] (one seller per quote), optional catalogId, note, poReference.
[**create_buyer_wholesale_quote_accept**](BuyerApi.md#create_buyer_wholesale_quote_accept) | **POST** /v1/buyer/wholesale/quotes/{id}/accept | Accept an answered quote: its priced items go into your cart at the quoted quantities, locked at the quoted prices until the quote expires (changing a line's quantity drops the lock). Paying happens at checkout on Crossly.
[**create_buyer_wholesale_quote_withdraw**](BuyerApi.md#create_buyer_wholesale_quote_withdraw) | **POST** /v1/buyer/wholesale/quotes/{id}/withdraw | Withdraw a quote request that is still requested or answered.
[**create_buyer_wholesale_upload_validate**](BuyerApi.md#create_buyer_wholesale_upload_validate) | **POST** /v1/buyer/wholesale/upload/validate | Validate a CSV / PO against one catalog: rows [{ line, sku, quantity }] are matched by SKU (item or option SKU, or listing slug), merged per item and priced today; unmatched rows come back by line.
[**create_buyer_wishlist**](BuyerApi.md#create_buyer_wishlist) | **POST** /v1/buyer/wishlists | Create a wishlist.
[**create_buyer_wishlist_invite**](BuyerApi.md#create_buyer_wishlist_invite) | **POST** /v1/buyer/wishlists/{id}/invite | Share a wishlist with a co-editor: a single-use link (14 days). Members add and remove items; only the owner renames, deletes or removes members. At most 20.
[**create_buyer_wishlist_item**](BuyerApi.md#create_buyer_wishlist_item) | **POST** /v1/buyer/wishlists/{id}/items | Add a listing to a wishlist.
[**create_buyer_wishlist_join**](BuyerApi.md#create_buyer_wishlist_join) | **POST** /v1/buyer/wishlists/join/{token} | Join a wishlist you were invited to edit.
[**create_buyer_wishlist_share**](BuyerApi.md#create_buyer_wishlist_share) | **POST** /v1/buyer/wishlists/{id}/share | Share a wishlist — makes it public and returns its link.
[**delete_buyer_board**](BuyerApi.md#delete_buyer_board) | **DELETE** /v1/buyer/boards/{id} | Delete a board.
[**delete_buyer_board_item**](BuyerApi.md#delete_buyer_board_item) | **DELETE** /v1/buyer/boards/{id}/items/{platformListingId} | Take a listing off a board.
[**delete_buyer_break_spot_hold**](BuyerApi.md#delete_buyer_break_spot_hold) | **DELETE** /v1/buyer/breaks/{id}/spots/{spotId}/hold | Release a break spot you hold.
[**delete_buyer_cart_item**](BuyerApi.md#delete_buyer_cart_item) | **DELETE** /v1/buyer/cart/items/{id} | Remove a line from your cart.
[**delete_buyer_cart_saved**](BuyerApi.md#delete_buyer_cart_saved) | **DELETE** /v1/buyer/cart/saved/{id} | Remove an item from saved-for-later. Returns the remaining list.
[**delete_buyer_company_member**](BuyerApi.md#delete_buyer_company_member) | **DELETE** /v1/buyer/company/members/{id} | Remove a member or cancel an invite (owner), or leave the company (your own member id).
[**delete_buyer_conversation_guest**](BuyerApi.md#delete_buyer_conversation_guest) | **DELETE** /v1/buyer/conversations/{id}/guests/{userId} | Remove a guest (the thread’s buyer), or leave (a guest, with your own user id).
[**delete_buyer_creation_review**](BuyerApi.md#delete_buyer_creation_review) | **DELETE** /v1/buyer/creations/{format}/{id}/review | Remove your review of a creation (its vote leaves the rating with it).
[**delete_buyer_event_rsvp**](BuyerApi.md#delete_buyer_event_rsvp) | **DELETE** /v1/buyer/events/{slug}/rsvp | Take back your RSVP.
[**delete_buyer_fit_ref**](BuyerApi.md#delete_buyer_fit_ref) | **DELETE** /v1/buyer/fit/refs/{id} | Delete a reference garment.
[**delete_buyer_home_guestbook**](BuyerApi.md#delete_buyer_home_guestbook) | **DELETE** /v1/buyer/home/guestbook/{id} | Hide a line from your home’s guestbook.
[**delete_buyer_market_bid**](BuyerApi.md#delete_buyer_market_bid) | **DELETE** /v1/buyer/market/bids/{id} | Cancel a resting market bid.
[**delete_buyer_market_watch**](BuyerApi.md#delete_buyer_market_watch) | **DELETE** /v1/buyer/market/watches/{id} | Stop watching a market variant.
[**delete_buyer_offer**](BuyerApi.md#delete_buyer_offer) | **DELETE** /v1/buyer/offers/{id} | Withdraw an offer you made that the seller has not answered.
[**delete_buyer_recently_viewed**](BuyerApi.md#delete_buyer_recently_viewed) | **DELETE** /v1/buyer/recently-viewed/{slug} | Remove one listing from your recently viewed.
[**delete_buyer_recently_viewed2**](BuyerApi.md#delete_buyer_recently_viewed2) | **DELETE** /v1/buyer/recently-viewed | Clear your recently viewed list.
[**delete_buyer_registry**](BuyerApi.md#delete_buyer_registry) | **DELETE** /v1/buyer/registries/{id} | Delete a registry (and the wishlist behind it).
[**delete_buyer_seller_club_join**](BuyerApi.md#delete_buyer_seller_club_join) | **DELETE** /v1/buyer/sellers/{sellerUserId}/club/join | Leave a seller’s loyalty club.
[**delete_buyer_seller_loyalty_join**](BuyerApi.md#delete_buyer_seller_loyalty_join) | **DELETE** /v1/buyer/sellers/{sellerUserId}/loyalty/join | Leave a seller’s loyalty club.
[**delete_buyer_together_item**](BuyerApi.md#delete_buyer_together_item) | **DELETE** /v1/buyer/together/{code}/items/{id} | Take an item you added off a room’s board.
[**delete_buyer_total_request**](BuyerApi.md#delete_buyer_total_request) | **DELETE** /v1/buyer/total-requests/{id} | Cancel a total request you made.
[**delete_buyer_try_on**](BuyerApi.md#delete_buyer_try_on) | **DELETE** /v1/buyer/try-ons/{id} | Delete a try-on and its images — or pass `all` to delete every photo and result.
[**delete_buyer_wholesale_order_sheet**](BuyerApi.md#delete_buyer_wholesale_order_sheet) | **DELETE** /v1/buyer/wholesale/order-sheets/{id} | Delete an order sheet.
[**delete_buyer_wishlist**](BuyerApi.md#delete_buyer_wishlist) | **DELETE** /v1/buyer/wishlists/{id} | Delete a wishlist and everything on it.
[**delete_buyer_wishlist_item**](BuyerApi.md#delete_buyer_wishlist_item) | **DELETE** /v1/buyer/wishlists/{id}/items/{slug} | Take a listing off a wishlist.
[**delete_buyer_wishlist_member**](BuyerApi.md#delete_buyer_wishlist_member) | **DELETE** /v1/buyer/wishlists/{id}/members/{userId} | Remove a co-editor (the owner), or leave a list shared with you (your own user id).
[**get_buyer_auction_me**](BuyerApi.md#get_buyer_auction_me) | **GET** /v1/buyer/auctions/{slug}/me | Where you stand in one auction — your max, leading, won, must you pay.
[**get_buyer_badge**](BuyerApi.md#get_buyer_badge) | **GET** /v1/buyer/badges | The counts behind the account badge — unread messages, offers waiting, orders to review.
[**get_buyer_board**](BuyerApi.md#get_buyer_board) | **GET** /v1/buyer/boards/{id} | One of your boards with its layout: each item’s x, y and width as fractions of the board, and stacking order.
[**get_buyer_board_shared**](BuyerApi.md#get_buyer_board_shared) | **GET** /v1/buyer/boards/shared/{token} | A shared outfit board, by its link token.
[**get_buyer_break**](BuyerApi.md#get_buyer_break) | **GET** /v1/buyer/breaks/{id} | A card break’s board: spots, holders, and the seed after the draw.
[**get_buyer_case**](BuyerApi.md#get_buyer_case) | **GET** /v1/buyer/cases/{id} | One case — its state, the message thread, and the return parcel if there is one.
[**get_buyer_catalog_listing_my_size**](BuyerApi.md#get_buyer_catalog_listing_my_size) | **GET** /v1/buyer/catalog/listings/{slug}/my-size | This item against your size: the size you keep in this kind of item (and in this brand), whether this one is your size, smaller or larger, a warning if this brand and size ran small or large on you before, and how other buyers say the brand runs. null for an unsized item.
[**get_buyer_catalog_listing_price**](BuyerApi.md#get_buyer_catalog_listing_price) | **GET** /v1/buyer/catalog/listings/{slug}/price | The price today. When the seller has the same item live on another marketplace for less, this IS that price (`priceMatch` says where from), and `lowestAnywhere` lists the marketplaces it is guaranteed not to be cheaper on. `priceCheck` rates it against real sales of the same catalog item in the same condition over the last 180 days (great / good / fair / high, with the median and middle-half range in cents); null until there are 3+ sales from 2+ sellers.
[**get_buyer_catalog_listing_rental**](BuyerApi.md#get_buyer_catalog_listing_rental) | **GET** /v1/buyer/catalog/listings/{slug}/rental | Whether a listing is for rent: day and week rates, the refundable deposit, length limits, the turnaround buffer, the dates already booked, and `policy`: the store return and payment policies the rental inherits (return line, protections, arrival photos, claim window, accepted methods). null when it is not for rent.
[**get_buyer_checkout_usdc**](BuyerApi.md#get_buyer_checkout_usdc) | **GET** /v1/buyer/checkout/usdc | Whether Crossly takes USDC (Stripe stablecoin payments: Solana, Ethereum, Base, Polygon), and its per-order limit. Paying needs the buyer’s wallet, so it happens in the browser checkout, never unattended.
[**get_buyer_collection_offer**](BuyerApi.md#get_buyer_collection_offer) | **GET** /v1/buyer/collection/{id}/offer | What an item in your collection would fetch now: the top open bid on the market for the same variant, condition and grade, and Crossly’s instant offer in store credit when that is switched on (a quote valid for a limited time).
[**get_buyer_collection_set**](BuyerApi.md#get_buyer_collection_set) | **GET** /v1/buyer/collection/sets/{category}/{brand}/{model} | One set: every piece (owned or missing, with its lowest ask on the market), what completing it would cost now, and the leaderboard of collectors who opted in, with your rank.
[**get_buyer_company**](BuyerApi.md#get_buyer_company) | **GET** /v1/buyer/company | Your buyer company (members, roles, approval limits, shared addresses), or null when you are in none.
[**get_buyer_creation**](BuyerApi.md#get_buyer_creation) | **GET** /v1/buyer/creations/{format}/{id} | A live creation's public page: its rating breakdown, recent reviews and whether you can review it.
[**get_buyer_creator**](BuyerApi.md#get_buyer_creator) | **GET** /v1/buyer/creators/{handle} | A creator storefront: profile, affiliate code, and shelves of live picks.
[**get_buyer_event**](BuyerApi.md#get_buyer_event) | **GET** /v1/buyer/events/{slug} | A seller event: schedule, location, host, linked listings, live show, promo code, RSVP counts and your own RSVP.
[**get_buyer_fit_vocabulary**](BuyerApi.md#get_buyer_fit_vocabulary) | **GET** /v1/buyer/fit/vocabulary | Garment kinds and the measurements each takes.
[**get_buyer_gift_finder_option**](BuyerApi.md#get_buyer_gift_finder_option) | **GET** /v1/buyer/gift-finder/options | The gift finder’s questions: recipients, interests, budgets.
[**get_buyer_group_buy_share_link**](BuyerApi.md#get_buyer_group_buy_share_link) | **GET** /v1/buyer/group-buys/{id}/share-link | Share a group buy: { url (the pool with your refer-a-friend code), text (how many more units unlock the next price), imageUrl (its share card), refCode, next }. A friend who buys through it earns your refer-a-friend credit.
[**get_buyer_home**](BuyerApi.md#get_buyer_home) | **GET** /v1/buyer/home | Your home in Crossly World (made on first read).
[**get_buyer_home_pet**](BuyerApi.md#get_buyer_home_pet) | **GET** /v1/buyer/home/pets | Your companion pets in Crossly World: every pet, whether it is yours, how to earn it, and the one walking with you. Earned through quests and reputation, never sold.
[**get_buyer_home_placeable**](BuyerApi.md#get_buyer_home_placeable) | **GET** /v1/buyer/home/placeable | What you could place in your home: your items and delivered furniture.
[**get_buyer_impact**](BuyerApi.md#get_buyer_impact) | **GET** /v1/buyer/impact | The sourced footprint your secondhand purchases avoided.
[**get_buyer_layaway**](BuyerApi.md#get_buyer_layaway) | **GET** /v1/buyer/layaways/{id} | One layaway and its schedule.
[**get_buyer_listing_audio_summary**](BuyerApi.md#get_buyer_listing_audio_summary) | **GET** /v1/buyer/listings/{slug}/audio-summary | A spoken summary of a listing (accessibility): the text, built only from the listing’s own fields and the seller’s description, and the recording of it when one exists.
[**get_buyer_listing_bought_together**](BuyerApi.md#get_buyer_listing_bought_together) | **GET** /v1/buyer/listings/{slug}/bought-together | Frequently bought together / complete the look.
[**get_buyer_listing_break**](BuyerApi.md#get_buyer_listing_break) | **GET** /v1/buyer/listings/{slug}/break | The card break this listing sells spots in, if any; the seed is revealed after the draw.
[**get_buyer_listing_cert**](BuyerApi.md#get_buyer_listing_cert) | **GET** /v1/buyer/listings/{slug}/cert | A graded listing’s cert, checked with the grader: the seller’s claim (grader, grade, cert number), status (verified, mismatch, not_found, or unchecked where the grader has no lookup), population and how many graded higher where the grader publishes them, and the grader’s own cert page.
[**get_buyer_listing_fit**](BuyerApi.md#get_buyer_listing_fit) | **GET** /v1/buyer/listings/{slug}/fit | A listing’s flat measurements, compared with your saved reference garments.
[**get_buyer_listing_group_buy**](BuyerApi.md#get_buyer_listing_group_buy) | **GET** /v1/buyer/listings/{slug}/group-buy | The group buy open on this listing, if any.
[**get_buyer_listing_impact**](BuyerApi.md#get_buyer_listing_impact) | **GET** /v1/buyer/listings/{slug}/impact | The sourced footprint of making a new equivalent; null when no published figure applies.
[**get_buyer_listing_resale_value**](BuyerApi.md#get_buyer_listing_resale_value) | **GET** /v1/buyer/listings/{slug}/resale-value | What the same brand and category resold for on Crossly, and the buyback offer when enabled.
[**get_buyer_listing_subscribe_offer**](BuyerApi.md#get_buyer_listing_subscribe_offer) | **GET** /v1/buyer/listings/{slug}/subscribe-offer | The subscribe & save discount and intervals on a listing; null when the seller has none.
[**get_buyer_listing_try_on**](BuyerApi.md#get_buyer_listing_try_on) | **GET** /v1/buyer/listings/{slug}/try-on | Whether an AI try-on is offered for this listing (a wearable with a photo) and whether the image model is configured.
[**get_buyer_live_stream_auction**](BuyerApi.md#get_buyer_live_stream_auction) | **GET** /v1/buyer/live-streams/{id}/auction | The auction running on a live stream right now, if any. Bid on it by its `slug` at POST /v1/buyer/auctions/:slug/bids.
[**get_buyer_loyalty_reward**](BuyerApi.md#get_buyer_loyalty_reward) | **GET** /v1/buyer/loyalty/{clubId}/rewards | A club’s rewards shelf: what each reward costs in points, whether you can redeem it (and why not), stock left, and what you already redeemed.
[**get_buyer_market_purchase_option**](BuyerApi.md#get_buyer_market_purchase_option) | **GET** /v1/buyer/market/purchase-options | Before you bid or buy: whether the lowest ask is vault stock (keep it vaulted, or pay fastShipCents to rush it), and the grading runs a raw card can go straight to (pass gradeWith on the bid).
[**get_buyer_order_eligibility**](BuyerApi.md#get_buyer_order_eligibility) | **GET** /v1/buyer/orders/{id}/eligibility | What you can do with one order right now — cancel, confirm receipt, report not received, leave feedback.
[**get_buyer_order_export**](BuyerApi.md#get_buyer_order_export) | **GET** /v1/buyer/orders/export | Your order history as CSV text (up to 5,000 orders).
[**get_buyer_order_price_protection**](BuyerApi.md#get_buyer_order_price_protection) | **GET** /v1/buyer/orders/{id}/price-protection | Price protection on one order: if the item gets cheaper before `until`, the difference is credited to your Bucks automatically. `creditedCents` is what it has paid so far.
[**get_buyer_pack**](BuyerApi.md#get_buyer_pack) | **GET** /v1/buyer/packs/{slug} | One pack: tiers and odds, items left, expected value, the chase items still in it.
[**get_buyer_pack_fairness**](BuyerApi.md#get_buyer_pack_fairness) | **GET** /v1/buyer/packs/fairness | Your provably-fair seeds: the active server-seed commitment (sha256), your client seed and nonce, and every retired seed in full so past openings can be re-run.
[**get_buyer_party**](BuyerApi.md#get_buyer_party) | **GET** /v1/buyer/parties/{slug} | One shopping party.
[**get_buyer_passport**](BuyerApi.md#get_buyer_passport) | **GET** /v1/buyer/passports/{code} | What a product passport tag opens: the item, the verify verdict (registered, tag bound, tag matches with ?uid=, authenticated, graded, in its owner’s hands), how many owners and since when — never who or for how much.
[**get_buyer_preference**](BuyerApi.md#get_buyer_preference) | **GET** /v1/buyer/preferences | The shopping profile derived from that activity.
[**get_buyer_price_guide**](BuyerApi.md#get_buyer_price_guide) | **GET** /v1/buyer/price-guide | What matching items actually sold for on Crossly: median, quartiles, by month, and recent sales. Needs q, brand or category.
[**get_buyer_profile**](BuyerApi.md#get_buyer_profile) | **GET** /v1/buyer/profile | Your Crossly shopping profile — name, email, saved address, Bucks balance.
[**get_buyer_purchase_delivery**](BuyerApi.md#get_buyer_purchase_delivery) | **GET** /v1/buyer/purchases/{id}/delivery | Where a purchase is going when not to your door: the pickup point (with its release code) or its ship-together consolidation.
[**get_buyer_purchase_live_moment**](BuyerApi.md#get_buyer_purchase_live_moment) | **GET** /v1/buyer/purchases/{id}/live-moment | The live show a purchase was bought in, with the offset (seconds) into its replay where it sold. null when it was not bought in a show.
[**get_buyer_purchase_return**](BuyerApi.md#get_buyer_purchase_return) | **GET** /v1/buyer/purchases/{id}/return | What a return would refund for each reason, by when, and any return already open.
[**get_buyer_purchase_story**](BuyerApi.md#get_buyer_purchase_story) | **GET** /v1/buyer/purchases/{id}/story | Your owner story on a purchase, passed on to the next owner if you resell it.
[**get_buyer_registry**](BuyerApi.md#get_buyer_registry) | **GET** /v1/buyer/registries/{id} | One of your registries: items with how many are wanted and bought.
[**get_buyer_registry_by_token**](BuyerApi.md#get_buyer_registry_by_token) | **GET** /v1/buyer/registry/{token} | A registry as a guest sees it: items, how many are still wanted, and whether it can ship. Never the address.
[**get_buyer_rental**](BuyerApi.md#get_buyer_rental) | **GET** /v1/buyer/rentals/{id} | One of your rentals: timeline, payments, the return label, extension and buy-out terms.
[**get_buyer_rental_eligibility**](BuyerApi.md#get_buyer_rental_eligibility) | **GET** /v1/buyer/rentals/eligibility | Can you rent right now: ID-verified (a photo ID and a matching selfie, once), the verified name rentals ship to, and your standing (one rental at a time until your first comes back; none after one that never did).
[**get_buyer_seller_club**](BuyerApi.md#get_buyer_seller_club) | **GET** /v1/buyer/sellers/{sellerUserId}/club | A seller’s loyalty club: its tiers (spend threshold, discount, perks) and your standing. null when the seller has none.
[**get_buyer_seller_loyalty**](BuyerApi.md#get_buyer_seller_loyalty) | **GET** /v1/buyer/sellers/{sellerUserId}/loyalty | A seller’s loyalty club with its typed perks per tier, its join mode (automatic, opt-in, invite-only) and your standing. null when they run none.
[**get_buyer_seller_trust**](BuyerApi.md#get_buyer_seller_trust) | **GET** /v1/buyer/sellers/{username}/trust | Seller at a glance: member since, completed sales, independent rating, typical handling time, dispute rate, trust tier, badges — and the plain sentences the profile shows.
[**get_buyer_together**](BuyerApi.md#get_buyer_together) | **GET** /v1/buyer/together/{code} | A shop-together room: members, the board with votes, and chat.
[**get_buyer_vault_market_history**](BuyerApi.md#get_buyer_vault_market_history) | **GET** /v1/buyer/vault-markets/history | Your Vault Markets value by day at the marks (oldest first, today live) over `days` (default 90), and today’s change against yesterday’s close.
[**get_buyer_vault_market_index**](BuyerApi.md#get_buyer_vault_market_index) | **GET** /v1/buyer/vault-markets/indexes/{slug} | One index with its published daily closes (oldest first, `days` default 365) and its level now.
[**get_buyer_vault_market_instant_exit**](BuyerApi.md#get_buyer_vault_market_instant_exit) | **GET** /v1/buyer/vault-markets/instant-exit/{id} | The Instant Exit quote for one vault unit you hold, and whether it can be sold now.
[**get_buyer_vault_market_option_analytic**](BuyerApi.md#get_buyer_vault_market_option_analytic) | **GET** /v1/buyer/vault-markets/options/analytics/{underlying} | Options analytics on an underlying: vol surface and smile, IV rank and percentile, open interest and volume by strike and expiry, put/call ratios, expected move and historical vol. Derived, display only. Read only.
[**get_buyer_vault_market_option_chain**](BuyerApi.md#get_buyer_vault_market_option_chain) | **GET** /v1/buyer/vault-markets/options/chain/{underlying} | The option chain for an underlying (index slug or book key): expiries, and for one expiry each strike’s call and put with bid / ask, last, open interest, theoretical price, implied vol (display only) and Greeks. Prices are cents per contract.
[**get_buyer_vault_market_option_iv**](BuyerApi.md#get_buyer_vault_market_option_iv) | **GET** /v1/buyer/vault-markets/options/iv/{underlying} | The at-the-money implied vol on an underlying’s nearest expiry, for display: derived from the options book, quality C, never a mark.
[**get_buyer_vault_market_option_position**](BuyerApi.md#get_buyer_vault_market_option_position) | **GET** /v1/buyer/vault-markets/options/positions | Your fractional options positions with their marks, P&L and Greeks (open by default; `status` all for closed and settled too). Read only.
[**get_buyer_vault_market_option_risk**](BuyerApi.md#get_buyer_vault_market_option_risk) | **GET** /v1/buyer/vault-markets/options/risk | Your options portfolio Greeks, a scenario's P&L (`priceShift`, `volShift`, `daysForward`) and the beta-weighted delta against an index. Read only.
[**get_buyer_vault_market_prediction_board**](BuyerApi.md#get_buyer_vault_market_prediction_board) | **GET** /v1/buyer/vault-markets/predictions/board | The busiest open prediction markets and their odds (the Trading Floor board). Anonymous.
[**get_buyer_vault_market_prediction_event**](BuyerApi.md#get_buyer_vault_market_prediction_event) | **GET** /v1/buyer/vault-markets/predictions/events/{id} | One expiry’s markets with your holdings in each and their real worst and best case across them.
[**get_buyer_vault_market_prediction_leaderboard**](BuyerApi.md#get_buyer_vault_market_prediction_leaderboard) | **GET** /v1/buyer/vault-markets/predictions/leaderboard | Opt-in forecaster leaderboards (`period` week | month | all; `metric` pnl | accuracy | brier; `venue` live | paper).
[**get_buyer_vault_market_prediction_market**](BuyerApi.md#get_buyer_vault_market_prediction_market) | **GET** /v1/buyer/vault-markets/predictions/markets/{id} | One prediction market: terms, the Yes ladder (live and practice), recent trades, settlement history and the series rules with their hash.
[**get_buyer_vault_market_prediction_market_history**](BuyerApi.md#get_buyer_vault_market_prediction_market_history) | **GET** /v1/buyer/vault-markets/predictions/markets/{id}/history | A prediction market’s probability over time (display only, never a mark), candles on the Yes price, volume and open interest (`range` 1d, 1w, 1m, all; `venue` live or paper).
[**get_buyer_vault_market_share**](BuyerApi.md#get_buyer_vault_market_share) | **GET** /v1/buyer/vault-markets/shares | Your Vault Shares: shares and percent of each item, cost, implied value at the last share price (display only, never a mark), subscriptions and payouts.
[**get_buyer_vault_market_share_basket**](BuyerApi.md#get_buyer_vault_market_share_basket) | **GET** /v1/buyer/vault-markets/shares/baskets/{id} | One theme basket: its series, weights and prices, and your holdings against them.
[**get_buyer_vault_market_share_sery**](BuyerApi.md#get_buyer_vault_market_share_sery) | **GET** /v1/buyer/vault-markets/shares/series/{id} | One Vault Shares series: the offering, the share book, the latest fills, holders as percentages (nobody named) and buyouts.
[**get_buyer_vault_market_share_sery_history**](BuyerApi.md#get_buyer_vault_market_share_sery_history) | **GET** /v1/buyer/vault-markets/shares/series/{id}/history | A Vault Shares series’ full price history (candles), the offering price and the appraisal history. Display only, never a mark.
[**get_buyer_vault_market_share_sery_perk**](BuyerApi.md#get_buyer_vault_market_share_sery_perk) | **GET** /v1/buyer/vault-markets/shares/series/{id}/perks | Your holder perks on a series: badge, visit links, viewing days and your bookings.
[**get_buyer_vault_market_worth**](BuyerApi.md#get_buyer_vault_market_worth) | **GET** /v1/buyer/vault-markets/worth | What your vault is worth now: value at the market prices (marks come only from trades) split into reliable and indicative marks, cost and P&L, today’s change, and an estimate of what the units free to sell would fetch from the bids resting on the book now. Read only.
[**get_buyer_wholesale_cart**](BuyerApi.md#get_buyer_wholesale_cart) | **GET** /v1/buyer/wholesale/cart | Your cart grouped per seller: trade terms, the order-minimum progress, every rule the cart breaks (the messages checkout would refuse with), PO reference, quote-locked lines, and the checkout methods, deposit and freight threshold for each group.
[**get_buyer_wholesale_catalog_apply**](BuyerApi.md#get_buyer_wholesale_catalog_apply) | **GET** /v1/buyer/wholesale/catalogs/{storeSlug}/{catalogSlug}/apply | The application form for a store's wholesale catalog: the seller's requirements (resale certificate and accepted states, tax id, their custom questions) and your business info pre-filled. applicable=false for a catalog you cannot apply to.
[**get_buyer_wholesale_drop**](BuyerApi.md#get_buyer_wholesale_drop) | **GET** /v1/buyer/wholesale/drops/{id} | One trade drop open to you: its listings once live (add one to your cart to reserve or buy it), and your reservations in it. 404 for a drop not open to you.
[**get_buyer_wholesale_invoice_pay_quote**](BuyerApi.md#get_buyer_wholesale_invoice_pay_quote) | **GET** /v1/buyer/wholesale/invoices/{id}/pay-quote | What paying an on-account invoice costs now: balance due, the early-pay discount if still open, the minimum part payment and the methods (card, ach).
[**get_buyer_wholesale_order_sheet**](BuyerApi.md#get_buyer_wholesale_order_sheet) | **GET** /v1/buyer/wholesale/order-sheets/{id} | One order sheet priced TODAY at its quantities, with stock, trade terms and flags (unavailable, out_of_stock, short_stock, price_hidden, needs_option).
[**get_buyer_wholesale_quote**](BuyerApi.md#get_buyer_wholesale_quote) | **GET** /v1/buyer/wholesale/quotes/{id} | One of your quotes with its items, the seller's prices and expiry.
[**get_buyer_wholesale_reorder**](BuyerApi.md#get_buyer_wholesale_reorder) | **GET** /v1/buyer/wholesale/reorder/{id} | Buy again: a past wholesale order (purchase or order id) as order-sheet lines at the same quantities, priced today, out-of-stock flagged.
[**list_buyer_activity**](BuyerApi.md#list_buyer_activity) | **GET** /v1/buyer/activity | What this buyer has compared lately.
[**list_buyer_auction_bids**](BuyerApi.md#list_buyer_auction_bids) | **GET** /v1/buyer/auctions/{slug}/bids | An auction’s bid history, highest first, bidders anonymised.
[**list_buyer_auctions**](BuyerApi.md#list_buyer_auctions) | **GET** /v1/buyer/auctions | Auctions you have bid in — bidding, won or lost (last 100).
[**list_buyer_boards**](BuyerApi.md#list_buyer_boards) | **GET** /v1/buyer/boards | Your outfit boards: collages of listings, each with a share link.
[**list_buyer_breaks**](BuyerApi.md#list_buyer_breaks) | **GET** /v1/buyer/breaks | Card-break spots you hold or bought, with what each pulled.
[**list_buyer_buybacks**](BuyerApi.md#list_buyer_buybacks) | **GET** /v1/buyer/buybacks | Your buyback guarantees and requests.
[**list_buyer_cart**](BuyerApi.md#list_buyer_cart) | **GET** /v1/buyer/cart | What is in your Crossly cart.
[**list_buyer_cart_saved**](BuyerApi.md#list_buyer_cart_saved) | **GET** /v1/buyer/cart/saved | Items you saved for later out of your cart (last 200).
[**list_buyer_cases**](BuyerApi.md#list_buyer_cases) | **GET** /v1/buyer/cases | Resolution center — every case you opened (returns, not received, problems).
[**list_buyer_cashback**](BuyerApi.md#list_buyer_cashback) | **GET** /v1/buyer/cashback | Your Scout cashback — pending, confirmed, paid.
[**list_buyer_catalog_listing_videos**](BuyerApi.md#list_buyer_catalog_listing_videos) | **GET** /v1/buyer/catalog/listings/{slug}/videos | Videos the seller recorded for this item on request, newest first, with the question each one answers.
[**list_buyer_clubs**](BuyerApi.md#list_buyer_clubs) | **GET** /v1/buyer/clubs | Sellers’ loyalty clubs you belong to: your spend with each, your tier and its discount, and the next tier.
[**list_buyer_collection_sets**](BuyerApi.md#list_buyer_collection_sets) | **GET** /v1/buyer/collection/sets | Sets you are collecting — a catalogue brand + model you own at least two pieces of — with owned / total and percent complete, most complete first; and whether you show on set leaderboards.
[**list_buyer_company_approvals**](BuyerApi.md#list_buyer_company_approvals) | **GET** /v1/buyer/company/approvals | Spend approval requests (owners and accounts payable see all; others their own). ?status=pending|approved|declined|used|expired.
[**list_buyer_consolidations**](BuyerApi.md#list_buyer_consolidations) | **GET** /v1/buyer/consolidations | Your ship-together orders: parcels at the hub, and the one box out.
[**list_buyer_conversation_guests**](BuyerApi.md#list_buyer_conversation_guests) | **GET** /v1/buyer/conversations/{id}/guests | Guests in a chat.
[**list_buyer_creation_reviewable**](BuyerApi.md#list_buyer_creation_reviewable) | **GET** /v1/buyer/creations/reviewable | Creations you bought (decor, wearables, interactive objects, cards from packs) and your review of each.
[**list_buyer_events**](BuyerApi.md#list_buyer_events) | **GET** /v1/buyer/events | Upcoming and live seller events across Crossly, soonest first.
[**list_buyer_feedback**](BuyerApi.md#list_buyer_feedback) | **GET** /v1/buyer/feedback | Feedback you have left sellers, newest first — with the ids you revise by.
[**list_buyer_feedback_pending**](BuyerApi.md#list_buyer_feedback_pending) | **GET** /v1/buyer/feedback/pending | Orders from the last 60 days that are on their way or arrived and still need your feedback.
[**list_buyer_fit_refs**](BuyerApi.md#list_buyer_fit_refs) | **GET** /v1/buyer/fit/refs | Your saved reference garments for fit comparison.
[**list_buyer_following_sellers**](BuyerApi.md#list_buyer_following_sellers) | **GET** /v1/buyer/following/sellers | Sellers you follow, with how many new listings each has since you last looked.
[**list_buyer_gift_card_credit**](BuyerApi.md#list_buyer_gift_card_credit) | **GET** /v1/buyer/gift-cards/credit | Gift card credit on your account, and when it expires.
[**list_buyer_gift_cards**](BuyerApi.md#list_buyer_gift_cards) | **GET** /v1/buyer/gift-cards | Gift cards you bought, newest first.
[**list_buyer_gift_finder**](BuyerApi.md#list_buyer_gift_finder) | **GET** /v1/buyer/gift-finder | Live listings for a recipient, interest and budget.
[**list_buyer_gift_sent**](BuyerApi.md#list_buyer_gift_sent) | **GET** /v1/buyer/gifts/sent | Items you sent as gifts: whether the teaser went out, whether it arrived and was opened, and any thank-you. Send one with `gift` on checkout.
[**list_buyer_home_builders**](BuyerApi.md#list_buyer_home_builders) | **GET** /v1/buyer/home/builders | Your co-builders: friends who may arrange your home with you.
[**list_buyer_home_building**](BuyerApi.md#list_buyer_home_building) | **GET** /v1/buyer/homes/building | The homes you co-build, to visit and arrange.
[**list_buyer_hotspots**](BuyerApi.md#list_buyer_hotspots) | **GET** /v1/buyer/hotspots | Shop-the-look tags on a story or lookbook photo: each tagged listing and where it sits on the image (x, y as fractions).
[**list_buyer_hunts**](BuyerApi.md#list_buyer_hunts) | **GET** /v1/buyer/hunts | Your buyer-agent hunts and what they did.
[**list_buyer_instant_offers**](BuyerApi.md#list_buyer_instant_offers) | **GET** /v1/buyer/instant-offers | Your instant offers: live quotes, accepted ones awaiting a label, approved ones (with the prepaid label) and paid ones.
[**list_buyer_layaways**](BuyerApi.md#list_buyer_layaways) | **GET** /v1/buyer/layaways | Your layaways: price, paid so far, what is left, and the installment schedule. Put an item on layaway at checkout with layawayItemIds.
[**list_buyer_listing_quick_questions**](BuyerApi.md#list_buyer_listing_quick_questions) | **GET** /v1/buyer/listings/{slug}/quick-questions | One-tap questions this listing supports; send one as `quick` on a message.
[**list_buyer_listing_seller_reviews**](BuyerApi.md#list_buyer_listing_seller_reviews) | **GET** /v1/buyer/listings/{slug}/seller-reviews | The seller’s public reviews: summary, text, photos, replies.
[**list_buyer_live_shipments**](BuyerApi.md#list_buyer_live_shipments) | **GET** /v1/buyer/live-shipments | Your one-box-per-show shipments: every order won in a show ships together, and postage is charged once (the rest refunded when it ships).
[**list_buyer_live_stream_lineup**](BuyerApi.md#list_buyer_live_stream_lineup) | **GET** /v1/buyer/live-streams/{id}/lineup | What a live show will sell, in order: each item, its price, and whether it is still available.
[**list_buyer_loyalty**](BuyerApi.md#list_buyer_loyalty) | **GET** /v1/buyer/loyalty | Your loyalty clubs: the tier you hold, progress and how to reach the next tier, the typed perks you hold now, and your history.
[**list_buyer_loyalty_points**](BuyerApi.md#list_buyer_loyalty_points) | **GET** /v1/buyer/loyalty/{clubId}/points | Your points history at a club: purchases, hunts, event check-ins, photo reviews, group buys and rewards you redeemed.
[**list_buyer_market_bids**](BuyerApi.md#list_buyer_market_bids) | **GET** /v1/buyer/market/bids | Your resting market bids.
[**list_buyer_market_watches**](BuyerApi.md#list_buyer_market_watches) | **GET** /v1/buyer/market/watches | Market variants you watch, with the price you are waiting for.
[**list_buyer_offers**](BuyerApi.md#list_buyer_offers) | **GET** /v1/buyer/offers | Offers you have made, newest first (last 100).
[**list_buyer_orders**](BuyerApi.md#list_buyer_orders) | **GET** /v1/buyer/orders | What you have bought on Crossly, newest first.
[**list_buyer_pack_openings**](BuyerApi.md#list_buyer_pack_openings) | **GET** /v1/buyer/pack-openings | Your pulls: what you got, its value, sell-back status, and the fairness proof for each (the server seed once rotated).
[**list_buyer_packs**](BuyerApi.md#list_buyer_packs) | **GET** /v1/buyer/packs | Packs you can open: price, every tier with its published odds, what is left in it and its value range, and the expected value of one opening.
[**list_buyer_parties**](BuyerApi.md#list_buyer_parties) | **GET** /v1/buyer/parties | Themed shopping parties, live and upcoming.
[**list_buyer_party_listings**](BuyerApi.md#list_buyer_party_listings) | **GET** /v1/buyer/parties/{slug}/listings | Listings shared to a party, featured first.
[**list_buyer_payment_methods**](BuyerApi.md#list_buyer_payment_methods) | **GET** /v1/buyer/payment-methods | Your saved cards, the default first.
[**list_buyer_pickup_points**](BuyerApi.md#list_buyer_pickup_points) | **GET** /v1/buyer/pickup-points | Carrier pickup points (UPS Access Point / FedEx Hold at Location) near an address; pass one as `pickupPoint` to POST /v1/buyer/checkout.
[**list_buyer_protection_plans**](BuyerApi.md#list_buyer_protection_plans) | **GET** /v1/buyer/protection-plans | Your protection plans (bought at checkout with `protection`): status, term, coverage, contract id, and any refund.
[**list_buyer_registries**](BuyerApi.md#list_buyer_registries) | **GET** /v1/buyer/registries | Your gift registries.
[**list_buyer_registry_gifts**](BuyerApi.md#list_buyer_registry_gifts) | **GET** /v1/buyer/registries/{id}/gifts | Your thank-you list: who bought what off the registry, and whether you have thanked them.
[**list_buyer_registry_search**](BuyerApi.md#list_buyer_registry_search) | **GET** /v1/buyer/registries/search | Find a registry by its name or the registrant’s name. Current and recent registries only.
[**list_buyer_rentals**](BuyerApi.md#list_buyer_rentals) | **GET** /v1/buyer/rentals | Your rentals: dates, status (reserved, out, returned, claimed, closed, cancelled), the return label, and what happened to the deposit.
[**list_buyer_size_memory_prompts**](BuyerApi.md#list_buyer_size_memory_prompts) | **GET** /v1/buyer/size-memory/prompts | Delivered orders with a size that you haven’t said how they fit (the last 60 days).
[**list_buyer_size_memory_sizes**](BuyerApi.md#list_buyer_size_memory_sizes) | **GET** /v1/buyer/size-memory/sizes | The sizes learned from what you bought and kept, by kind of item (shoes, tops, bottoms, dresses, outerwear) and department.
[**list_buyer_splits**](BuyerApi.md#list_buyer_splits) | **GET** /v1/buyer/splits | Purchases you split, with each share’s status.
[**list_buyer_store_credit**](BuyerApi.md#list_buyer_store_credit) | **GET** /v1/buyer/store-credit | Your store credit at every store you hold some: balance and when the soonest part expires. It is spent automatically on that store’s items at checkout.
[**list_buyer_store_listings**](BuyerApi.md#list_buyer_store_listings) | **GET** /v1/buyer/stores/{slug}/listings | A store's live listings, filtered by tag, category, text and program chips (f: on_sale, discount_eligible, code_eligible, group_buy_active, rentable, wholesale_available…; all must hold), sorted; each card carries its program badges.
[**list_buyer_subscriptions**](BuyerApi.md#list_buyer_subscriptions) | **GET** /v1/buyer/subscriptions | Your subscribe & save standing orders.
[**list_buyer_together**](BuyerApi.md#list_buyer_together) | **GET** /v1/buyer/together | Shop-together rooms you are in.
[**list_buyer_total_requests**](BuyerApi.md#list_buyer_total_requests) | **GET** /v1/buyer/total-requests | Your combined-shipping total requests, newest per seller.
[**list_buyer_try_ons**](BuyerApi.md#list_buyer_try_ons) | **GET** /v1/buyer/try-ons | Your AI try-ons: the rendered images (labelled AI-generated wherever shown).
[**list_buyer_vault**](BuyerApi.md#list_buyer_vault) | **GET** /v1/buyer/vault | What you own in the Crossly vault: stored (authenticated, on a shelf), listed for sale, or on its way home — with the price to ship one home.
[**list_buyer_vault_market_holdings**](BuyerApi.md#list_buyer_vault_market_holdings) | **GET** /v1/buyer/vault-markets/holdings | Each unit you hold in the vault at its market price, with the mark’s quality (A or B reliable, C indicative, none), cost, P&L and where it stands (stored, listed, lent, pledged, at the grader); `meta` carries the totals and the units you have out on loan.
[**list_buyer_vault_market_indexes**](BuyerApi.md#list_buyer_vault_market_indexes) | **GET** /v1/buyer/vault-markets/indexes | Crossly indexes over vault book keys (category, brand, curated, composite, segment, and your own), each with its level now and change since the last daily close. Index levels are valued only from the book’s marks.
[**list_buyer_vault_market_instant_exit**](BuyerApi.md#list_buyer_vault_market_instant_exit) | **GET** /v1/buyer/vault-markets/instant-exit | Instant Exit quotes for what you hold, one per book key: the best resting bid (yours left out), its share of the mark, the bid levels, units held and which are free to sell, and why a key cannot be sold instantly. A quote, not an order.
[**list_buyer_vault_market_option_combos**](BuyerApi.md#list_buyer_vault_market_option_combos) | **GET** /v1/buyer/vault-markets/options/combos | Your options strategies (working by default) with their legs, net price per unit and fills. Read only.
[**list_buyer_vault_market_option_notices**](BuyerApi.md#list_buyer_vault_market_option_notices) | **GET** /v1/buyer/vault-markets/options/notices | Your options notices: expiry warnings, auto-closes, exercises, assignments, expiries worthless and rolls. Read only.
[**list_buyer_vault_market_option_series**](BuyerApi.md#list_buyer_vault_market_option_series) | **GET** /v1/buyer/vault-markets/options/series | Fractional options series on Crossly prices (indexes, and tier A item keys with 90 days of reliable marks): underlying, status and eligibility. Read only.
[**list_buyer_vault_market_option_strategies**](BuyerApi.md#list_buyer_vault_market_option_strategies) | **GET** /v1/buyer/vault-markets/options/strategies | The options strategies the picker builds (vertical, calendar, diagonal, straddle, strangle, butterfly, iron condor, collar) and what each does. Read only.
[**list_buyer_vault_market_prediction_comments**](BuyerApi.md#list_buyer_vault_market_prediction_comments) | **GET** /v1/buyer/vault-markets/predictions/comments | A prediction market’s (or series’) discussion thread. Read only.
[**list_buyer_vault_market_prediction_markets**](BuyerApi.md#list_buyer_vault_market_prediction_markets) | **GET** /v1/buyer/vault-markets/predictions/markets | \"Will it hit?\" prediction markets on Crossly prices (filter by book key, index slug, kind, status, expiry or text): strike, expiry, best Yes bid and ask, last price and the probability (the market's own price, display only).
[**list_buyer_vault_market_prediction_positions**](BuyerApi.md#list_buyer_vault_market_prediction_positions) | **GET** /v1/buyer/vault-markets/predictions/positions | Your prediction positions (practice and live): side, contracts, cost, value at the last price, payout or refund once settled.
[**list_buyer_vault_market_share_auto_invest**](BuyerApi.md#list_buyer_vault_market_share_auto_invest) | **GET** /v1/buyer/vault-markets/shares/auto-invest | Your recurring Vault Shares auto-invest plans.
[**list_buyer_vault_market_share_baskets**](BuyerApi.md#list_buyer_vault_market_share_baskets) | **GET** /v1/buyer/vault-markets/shares/baskets | Theme baskets: model portfolios of Vault Shares series you would own directly, never a fund.
[**list_buyer_vault_market_share_drops**](BuyerApi.md#list_buyer_vault_market_share_drops) | **GET** /v1/buyer/vault-markets/shares/drops | Upcoming and open Vault Shares drops: phase, countdown, allocation (first come, pro-rata or lottery), your Crossly One early-access time (never a better price).
[**list_buyer_vault_market_share_gifts**](BuyerApi.md#list_buyer_vault_market_share_gifts) | **GET** /v1/buyer/vault-markets/shares/gifts | Vault Shares gifts you sent or were offered.
[**list_buyer_vault_market_share_series**](BuyerApi.md#list_buyer_vault_market_share_series) | **GET** /v1/buyer/vault-markets/shares/series | Vault Shares series: open offerings first, then trading. Terms, progress, last share price and implied item value, and your holding.
[**list_buyer_vault_market_watchlist**](BuyerApi.md#list_buyer_vault_market_watchlist) | **GET** /v1/buyer/vault-markets/watchlist | The book keys you watch, with mark and its quality, 24 h and 7 d change, and the last 30 daily marks.
[**list_buyer_video_requests**](BuyerApi.md#list_buyer_video_requests) | **GET** /v1/buyer/video-requests | Your video requests and their answers.
[**list_buyer_wallet_perks**](BuyerApi.md#list_buyer_wallet_perks) | **GET** /v1/buyer/wallet/perks | The perks your wallets unlock: each Collection holders deal (a shop’s percent off for holders of a collection) and creator shop perk on a collection a linked wallet or your Crossly wallet holds, best first. Checkout applies the best one; perks never stack with each other.
[**list_buyer_wholesale_drops**](BuyerApi.md#list_buyer_wholesale_drops) | **GET** /v1/buyer/wholesale/drops | Upcoming and live trade drops open to you: drops sellers release only to their approved trade buyers or to a catalog audience. kind prebook = reserve quantity now with a deposit (depositBps) at checkout; the balance is invoiced when the seller releases the stock.
[**list_buyer_wholesale_freight_requests**](BuyerApi.md#list_buyer_wholesale_freight_requests) | **GET** /v1/buyer/wholesale/freight-requests | Your freight (LTL) quote requests to sellers, with the seller's figure in cents once quoted.
[**list_buyer_wholesale_order_sheets**](BuyerApi.md#list_buyer_wholesale_order_sheets) | **GET** /v1/buyer/wholesale/order-sheets | Your saved wholesale order sheets (one seller each), newest first.
[**list_buyer_wholesale_orders**](BuyerApi.md#list_buyer_wholesale_orders) | **GET** /v1/buyer/wholesale/orders | Your past wholesale orders (trade-priced or on account), newest first — the starting point for reorder.
[**list_buyer_wholesale_prebooks**](BuyerApi.md#list_buyer_wholesale_prebooks) | **GET** /v1/buyer/wholesale/prebooks | Your pre-books: the drop, item, quantity, deposit paid, balance, status (awaiting_release, invoiced, paid, cancelled, failed) and the balance invoice once the seller released the stock.
[**list_buyer_wholesale_quotes**](BuyerApi.md#list_buyer_wholesale_quotes) | **GET** /v1/buyer/wholesale/quotes | Your requests for a quote (RFQ) to wholesale sellers. ?status=open|all|requested|answered|accepted|declined|withdrawn|expired. An answered or accepted quote past expiresAt reads expired.
[**list_buyer_wholesale_statement**](BuyerApi.md#list_buyer_wholesale_statement) | **GET** /v1/buyer/wholesale/statement | Your open trade balances per seller in aging buckets (current, 1-30, 31-60, 61-90, 90+ days past due), with the invoices behind them.
[**list_buyer_wholesale_suppliers**](BuyerApi.md#list_buyer_wholesale_suppliers) | **GET** /v1/buyer/wholesale/suppliers | The sellers you trade with: catalogs you can open, your terms (net days, credit limit, discount), customer groups, and what you owe each.
[**list_buyer_wishlist_items**](BuyerApi.md#list_buyer_wishlist_items) | **GET** /v1/buyer/wishlists/{id}/items | What is on one wishlist.
[**list_buyer_wishlist_members**](BuyerApi.md#list_buyer_wishlist_members) | **GET** /v1/buyer/wishlists/{id}/members | Co-editors of a shared wishlist.
[**list_buyer_wishlists**](BuyerApi.md#list_buyer_wishlists) | **GET** /v1/buyer/wishlists | Your wishlists.
[**update_buyer_board**](BuyerApi.md#update_buyer_board) | **PATCH** /v1/buyer/boards/{id} | Rename a board, change its description, or make it public / private.
[**update_buyer_board_layout**](BuyerApi.md#update_buyer_board_layout) | **PUT** /v1/buyer/boards/{id}/layout | Replace a board’s layout: items by platform listing id or slug, with x, y, w (0–1) and z. At most 40.
[**update_buyer_collection_set_leaderboard**](BuyerApi.md#update_buyer_collection_set_leaderboard) | **PUT** /v1/buyer/collection/sets/leaderboard | Show or hide yourself (by your public handle) on set leaderboards.
[**update_buyer_company**](BuyerApi.md#update_buyer_company) | **PATCH** /v1/buyer/company | Rename the company or change its tax id / website (owner).
[**update_buyer_company_address**](BuyerApi.md#update_buyer_company_address) | **PUT** /v1/buyer/company/addresses | Replace the shared address book (owner): addresses [{ id, label, name, line1, line2?, city, region, postalCode, country, phone?, isDefault? }], at most 20.
[**update_buyer_company_member**](BuyerApi.md#update_buyer_company_member) | **PATCH** /v1/buyer/company/members/{id} | Change a member's role or approval limit (owner). The last owner stays an owner.
[**update_buyer_creation_review**](BuyerApi.md#update_buyer_creation_review) | **PUT** /v1/buyer/creations/{format}/{id}/review | Review a creation you bought (or change your review): 1-5 stars and an optional comment.
[**update_buyer_feedback**](BuyerApi.md#update_buyer_feedback) | **PATCH** /v1/buyer/feedback/{id} | Revise feedback you left, within 60 days.
[**update_buyer_home**](BuyerApi.md#update_buyer_home) | **PATCH** /v1/buyer/home | Who may walk in (privacy), the lighting (theme), wallpaper/floor/mood decor and whether visitors see your vault wall values.
[**update_buyer_home_builder**](BuyerApi.md#update_buyer_home_builder) | **PUT** /v1/buyer/home/builders | Set your co-builders (friends only, at most 4).
[**update_buyer_home_layout**](BuyerApi.md#update_buyer_home_layout) | **PUT** /v1/buyer/home/layout | Arrange your home: the whole layout, checked against what you own.
[**update_buyer_home_pet_active**](BuyerApi.md#update_buyer_home_pet_active) | **PUT** /v1/buyer/home/pets/active | Walk one of your pets with you in the world, or none (kind: null). Only a pet you have earned.
[**update_buyer_hunt**](BuyerApi.md#update_buyer_hunt) | **PATCH** /v1/buyer/hunts/{id} | Pause, resume or stop a hunt.
[**update_buyer_payment_method_default**](BuyerApi.md#update_buyer_payment_method_default) | **PUT** /v1/buyer/payment-methods/{id}/default | Make one of your saved cards the default.
[**update_buyer_purchase_story**](BuyerApi.md#update_buyer_purchase_story) | **PUT** /v1/buyer/purchases/{id}/story | Write your owner story (280 characters); it travels with the item if you resell it.
[**update_buyer_registry**](BuyerApi.md#update_buyer_registry) | **PATCH** /v1/buyer/registries/{id} | Edit a registry: title, kind, date, message, ship-to address.
[**update_buyer_registry_item**](BuyerApi.md#update_buyer_registry_item) | **PUT** /v1/buyer/registries/{id}/items/{platformListingId} | How many of an item you want (1–50).
[**update_buyer_subscription**](BuyerApi.md#update_buyer_subscription) | **PATCH** /v1/buyer/subscriptions/{id} | Pause, resume, skip the next delivery, change the interval, or cancel.
[**update_buyer_wholesale_cart_po**](BuyerApi.md#update_buyer_wholesale_cart_po) | **PUT** /v1/buyer/wholesale/cart/po | Set the PO reference for one seller's group of your cart: { sellerUserId, poReference } (empty clears it).
[**update_buyer_wholesale_order_sheet**](BuyerApi.md#update_buyer_wholesale_order_sheet) | **PATCH** /v1/buyer/wholesale/order-sheets/{id} | Rename an order sheet, change its PO reference or note, or replace its lines.
[**update_buyer_wishlist**](BuyerApi.md#update_buyer_wishlist) | **PATCH** /v1/buyer/wishlists/{id} | Rename a wishlist, or make it public / private.



## create_buyer_activity

> crate::models::CreateBuyerActivityResponse create_buyer_activity(create_buyer_activity_request)
Report an item your user is looking at, and get our answer.

Records the look and returns whether Crossly has the item and at what price. Send an identifier and a store DOMAIN — a full URL is refused. Nothing about the page itself is stored.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_activity_request** | **CreateBuyerActivityRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerActivityResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_auction_bid

> crate::models::CreateBuyerAuctionBidResponse create_buyer_auction_bid(slug, create_buyer_auction_bid_request)
Place a bid, optionally with a proxy maximum. A WINNING BID IS CHARGED AUTOMATICALLY.

Spends money: if you win, your saved card is charged when the auction closes, with nobody present. Requires buyer:checkout:write AND this key switched on at PUT /v1/buyer/checkout/controls; the bid’s maximum (or amount) is checked against the key’s per-order and daily ceilings. Amounts are integer cents. `leading: false` means a standing proxy bid outbid you at once. Send an Idempotency-Key: a retried bid is a second bid.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** | The auction listing slug. | [required] |
**create_buyer_auction_bid_request** | **CreateBuyerAuctionBidRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerAuctionBidResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_auction_pay

> crate::models::CreateBuyerAuctionPayResponse create_buyer_auction_pay(slug)
Pay for an auction you won whose automatic charge did not go through.

Returns a Stripe client secret to confirm on the buyer’s device (3-D Secure, a new card). Charges nothing by itself. `paid: true` means there is nothing left to pay.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** | The auction listing slug. | [required] |

### Return type

**crate::models::CreateBuyerAuctionPayResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_auction_retract

> crate::models::CreateBuyerAuctionRetractResponse create_buyer_auction_retract(slug, create_buyer_auction_retract_request)
Retract your bids under eBay’s rules — a typo, a changed listing, or an unreachable seller.

With 12 hours or more left every bid of yours is withdrawn; inside 12 hours only bids placed in the last hour. Proxy answers your bid triggered are withdrawn with it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** | The auction listing slug. | [required] |
**create_buyer_auction_retract_request** | **CreateBuyerAuctionRetractRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerAuctionRetractResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_board

> crate::models::CreateBuyerBoardResponse create_buyer_board(create_buyer_board_request)
Create an outfit board.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_board_request** | **CreateBuyerBoardRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerBoardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_board_item

> crate::models::BuyerResponse create_buyer_board_item(id, create_buyer_board_item_request)
Add a listing (by slug) to a board, at the next free spot.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_board_item_request** | **CreateBuyerBoardItemRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_break_spot_hold

> crate::models::CreateBuyerBreakSpotHoldResponse create_buyer_break_spot_hold(id, spot_id)
Hold a spot in a pick-your-spot break, then buy it through checkout before the hold lapses.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**spot_id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerBreakSpotHoldResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_buyback_request

> crate::models::BuyerResponse create_buyer_buyback_request(id)
Ask Crossly to buy an item back under its buyback guarantee.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_cart_item

> crate::models::CreateBuyerCartItemResponse create_buyer_cart_item(create_buyer_cart_item_request)
Add a listing to your cart.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_cart_item_request** | **CreateBuyerCartItemRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerCartItemResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_cart_item_save_for_later

> crate::models::BuyerCartResponse create_buyer_cart_item_save_for_later(id)
Move a cart line to saved-for-later.

Returns the whole saved list. A line from an accepted offer cannot be saved — its price only holds in the cart.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::BuyerCartResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_cart_optimizer

> crate::models::CreateBuyerCartOptimizerResponse create_buyer_cart_optimizer(create_buyer_cart_optimizer_request)
Cart optimizer: send a shopping list (one item per line, \"2 Charizard Base Set\") and get the cheapest delivered basket across sellers — one pick per line, items + each seller’s shipping with free-shipping thresholds applied. fewestPackages prefers fewer sellers. Nothing is added to the cart.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_cart_optimizer_request** | **CreateBuyerCartOptimizerRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerCartOptimizerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_cart_quote

> crate::models::CreateBuyerCartQuoteResponse create_buyer_cart_quote(create_buyer_cart_quote_request)
Price the cart, delivered — item, shipping, tax, total.

Runs the real checkout cascade and returns the totals instead of charging. Nothing is purchased. `taxComplete: false` means there is no saved delivery address, so the total is a floor rather than a final figure. `shippingOptions` lists each seller’s shipping services; send `shippingServiceBySeller` to price a different speed (an id the seller does not offer to the destination is a 400). Optional body: `{ \"shippingServiceBySeller\": { \"<sellerUserId>\": \"<serviceId>\" } }` — omitted sellers get the cheapest service; `registryToken` prices it as a gift shipped to that registry. (No body JSON schema: existing callers POST with none.)

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_cart_quote_request** | Option<**CreateBuyerCartQuoteRequest**> |  |  |

### Return type

**crate::models::CreateBuyerCartQuoteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_cart_saved_move_to_cart

> crate::models::BuyerCartResponse create_buyer_cart_saved_move_to_cart(id)
Move a saved item back into your cart, at today’s price.

Refused when the item has sold or delisted. Returns the remaining saved list.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::BuyerCartResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_case_counter

> crate::models::BuyerResponse create_buyer_case_counter(id, create_buyer_case_counter_request)
Propose your own refund figure on a case.

In cents, at most what you paid. The case goes back to the seller for 72 hours.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |
**create_buyer_case_counter_request** | **CreateBuyerCaseCounterRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_case_escalate

> crate::models::BuyerResponse create_buyer_case_escalate(id)
Ask Crossly to step in on a case.

Hands the case to Crossly’s reviewers. Refused once it is closed or already escalated.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_case_message

> crate::models::BuyerResponse create_buyer_case_message(id, create_buyer_case_message_request)
Post a message on a case thread.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |
**create_buyer_case_message_request** | **CreateBuyerCaseMessageRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_case_respond

> crate::models::BuyerResponse create_buyer_case_respond(id, create_buyer_case_respond_request)
Accept or reject the seller’s partial-refund offer on a case.

Accepting refunds the offered amount and closes the case. Rejecting hands it back to the seller for 72 hours. To propose your own figure instead, use the counter endpoint.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |
**create_buyer_case_respond_request** | **CreateBuyerCaseRespondRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_case_withdraw

> crate::models::BuyerResponse create_buyer_case_withdraw(id)
Withdraw a case you opened.

Closes it with no refund and lets the order complete normally. Cannot be reopened — one case per order.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_catalog_listing_rental

> crate::models::CreateBuyerCatalogListingRentalResponse create_buyer_catalog_listing_rental(slug, create_buyer_catalog_listing_rental_request)
Book a rental. Returns a Stripe PaymentIntent client secret for rent + shipping both ways + deposit; the dates are held 30 minutes for payment. Crossly buys both labels; the deposit comes back after the item does.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |
**create_buyer_catalog_listing_rental_request** | **CreateBuyerCatalogListingRentalRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerCatalogListingRentalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_catalog_listing_rental_quote

> crate::models::CreateBuyerCatalogListingRentalQuoteResponse create_buyer_catalog_listing_rental_quote(slug, create_buyer_catalog_listing_rental_request)
Price a rental: rent (the cheaper of by-the-day and by-the-week), both shipping legs once a ship-to is given, and the deposit. `problem` says why the dates can’t be booked.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |
**create_buyer_catalog_listing_rental_request** | **CreateBuyerCatalogListingRentalRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerCatalogListingRentalQuoteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_catalog_listing_video_request

> crate::models::CreateBuyerCatalogListingVideoRequestResponse create_buyer_catalog_listing_video_request(slug, create_buyer_catalog_listing_video_request_request)
Ask the seller for a video of an item (one open request per item). The seller is notified; their answer appears on the listing for every buyer.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |
**create_buyer_catalog_listing_video_request_request** | Option<**CreateBuyerCatalogListingVideoRequestRequest**> |  |  |

### Return type

**crate::models::CreateBuyerCatalogListingVideoRequestResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_company

> crate::models::BuyerCompanyResponse create_buyer_company()
Create a buyer company: name, taxId?, website?. You become its owner; a user is in at most one company.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerCompanyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_company_approval

> crate::models::CreateBuyerCompanyApprovalResponse create_buyer_company_approval()
Ask for approval of a trade order above your limit: sellerUserId, amountCents, note?, poReference?. Good for 7 days, used once at checkout.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateBuyerCompanyApprovalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_company_approval_decide

> crate::models::CreateBuyerCompanyApprovalResponse create_buyer_company_approval_decide(id)
Approve or decline a pending request (owner, accounts payable): decision approved | declined, note?.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerCompanyApprovalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_company_member

> crate::models::BuyerCompanyResponse create_buyer_company_member()
Invite a teammate by email (owner): role owner | buyer | accounts_payable | viewer, approvalLimitCents for a buyer (orders above it need an approval).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerCompanyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_conversation_invite

> crate::models::CreateBuyerWishlistInviteResponse create_buyer_conversation_invite(id)
Invite a friend into a chat with a seller: a single-use link (7 days) that makes whoever opens it a guest who can read and post. Only the thread’s buyer can invite; at most 5 guests.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerWishlistInviteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_conversation_join

> crate::models::CreateBuyerConversationJoinResponse create_buyer_conversation_join(token)
Join a chat you were invited into, as a guest.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerConversationJoinResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_event_rsvp

> crate::models::CreateBuyerEventRsvpResponse create_buyer_event_rsvp(slug, create_buyer_event_rsvp_request)
RSVP to an event: going (counts against its capacity) or interested.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |
**create_buyer_event_rsvp_request** | Option<**CreateBuyerEventRsvpRequest**> |  |  |

### Return type

**crate::models::CreateBuyerEventRsvpResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_feedback

> crate::models::CreateBuyerFeedbackResponse create_buyer_feedback(create_buyer_feedback_request)
Leave feedback on up to 25 orders at once, with optional detailed seller ratings.

Each entry is checked on its own — one refused comment never sinks the others; read `data[].ok`. Orders to review come from GET /v1/buyer/feedback/pending.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_feedback_request** | **CreateBuyerFeedbackRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerFeedbackResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_fit_ref

> crate::models::BuyerResponse2 create_buyer_fit_ref()
Save a reference garment (flat measurements, inches) to compare listings against.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse2**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_following_seller_seen

> crate::models::CreateBuyerFollowingSellerSeenResponse create_buyer_following_seller_seen(create_buyer_following_seller_seen_request)
Clear the \"new listings\" count on a followed seller, or on all of them.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_following_seller_seen_request** | **CreateBuyerFollowingSellerSeenRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerFollowingSellerSeenResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_gift_card

> crate::models::CreateBuyerGiftCardResponse create_buyer_gift_card(create_buyer_gift_card_request)
Start a gift card purchase.

Creates an unpaid card and a Stripe PaymentIntent, and returns its client secret. Nothing is charged until the PaymentIntent is confirmed; the code is emailed to the recipient once payment clears (at deliverAt, if given) and is never returned here. $10–$500. Cards and their credit expire 5 years after purchase. Idempotency-Key required.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_gift_card_request** | **CreateBuyerGiftCardRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerGiftCardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_gift_card_redeem

> crate::models::CreateBuyerGiftCardRedeemResponse create_buyer_gift_card_redeem(create_buyer_gift_card_redeem_request)
Redeem a gift card code into your own balance.

Adds the card’s value to the token owner’s Crossly balance (Crossly Bucks today; CBX granted balance when Crossly issues CBX), spendable at checkout. One redemption per card. The credit keeps the card’s expiry date. Refusals: 404 invalid_code, 409 already_redeemed / not_paid / void / expired.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_gift_card_redeem_request** | **CreateBuyerGiftCardRedeemRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerGiftCardRedeemResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_group_buy_join

> crate::models::CreateBuyerGroupBuyJoinResponse create_buyer_group_buy_join(id)
Join a group buy with a quantity (up to its per-buyer max): a hold (or, for pay-now pools, a charge refunded the difference) at the starting price, settled at the price the group reaches. `linkToken` opens a link-only pool. Checked against this key’s spending controls; send an Idempotency-Key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerGroupBuyJoinResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_group_buy_leave

> crate::models::BuyerResponse create_buyer_group_buy_leave(id)
Leave a group buy and release your hold.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_hunt

> crate::models::BuyerResponse2 create_buyer_hunt()
Start a buyer-agent hunt — over a search (filters), or auto-buy on one listing (listingSlug: buy it once its price, sale applied, is within maxPriceCents). `offer` and `buy` modes also need buyer:checkout:write, and the budget is checked against this key’s spending controls.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse2**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_instant_offer_accept

> crate::models::BuyerResponse create_buyer_instant_offer_accept(id)
Accept Crossly’s instant offer on a collection item. Ops then send a prepaid label; the store credit is paid once the item arrives and checks out.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_layaway_cancel

> crate::models::BuyerLayawayResponse create_buyer_layaway_cancel(id)
Cancel a layaway: everything paid comes back except the layaway fee (10% of the price, at most $15).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerLayawayResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_layaway_pay

> crate::models::BuyerLayawayResponse create_buyer_layaway_pay(id, create_buyer_layaway_pay_request)
Pay some (at least $1) or all of what is left now, on the saved card. Paid in full, it ships.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_layaway_pay_request** | Option<**CreateBuyerLayawayPayRequest**> |  |  |

### Return type

**crate::models::BuyerLayawayResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_listing_audio_summary

> crate::models::GetBuyerListingAudioSummaryResponse create_buyer_listing_audio_summary(slug)
Record the spoken summary of a listing (cached per listing version). 503 naming TTS_API_KEY when no speech provider is configured.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingAudioSummaryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_listing_split

> crate::models::CreateBuyerListingSplitResponse create_buyer_listing_split(slug)
Split a purchase: one pay link per person; nobody is charged until all have paid.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerListingSplitResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_listing_subscribe

> crate::models::BuyerResponse2 create_buyer_listing_subscribe(slug)
Subscribe & save: a standing order charged to your saved card every interval. Checked against this key’s spending controls; send an Idempotency-Key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse2**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_listing_try_on

> crate::models::CreateBuyerListingTryOnResponse create_buyer_listing_try_on(slug, create_buyer_listing_try_on_request)
Render an AI try-on of this listing on the buyer’s own photo (base64 `photo`, or `reuseLastPhoto`). `confirmSelfAdult` must be true: the photo is of the buyer and they are 18+. Wearables only; capped per day; 503 naming TRYON_API_KEY when no image model is configured.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |
**create_buyer_listing_try_on_request** | **CreateBuyerListingTryOnRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerListingTryOnResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_loyalty_reward_redeem

> crate::models::CreateBuyerLoyaltyRewardRedeemResponse create_buyer_loyalty_reward_redeem(club_id, reward_id)
Spend points on a reward (Idempotency-Key required: a retry answers the same redemption). A price reward answers a single-use code.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**club_id** | **String** |  | [required] |
**reward_id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerLoyaltyRewardRedeemResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_market_bid

> crate::models::CreateBuyerMarketBidResponse create_buyer_market_bid()
Place a fixed-price market bid. SPENDS MONEY: it fills against the lowest ask at or under your price and charges your saved card (plus the fast-ship premium when fastShip is set and it fills from vault stock). deliverTo vault keeps it in your Crossly vault; gradeWith sends a raw card to a Grading run first. Checked against this key’s spending controls; send an Idempotency-Key.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateBuyerMarketBidResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_market_watch

> crate::models::BuyerResponse create_buyer_market_watch()
Watch a market variant: alert at or below a price, or on any drop.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_offer

> crate::models::CreateBuyerOfferResponse create_buyer_offer(create_buyer_offer_request)
Offer a price on a listing.

Sends an offer to the seller. Spends nothing — a seller accepting still leaves you to complete checkout. Offers at or above the asking price are refused; buy it instead.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_offer_request** | **CreateBuyerOfferRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerOfferResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_offer_respond

> crate::models::CreateBuyerOfferRespondResponse create_buyer_offer_respond(id, create_buyer_offer_respond_request)
Answer a seller’s counteroffer — accept, decline, or counter back.

Only an offer with `awaitingBuyer: true` can be answered. Accepting opens a 48-hour window to pay on Crossly; it charges nothing. A counter must be below the seller’s price (in cents) and becomes a new offer waiting on the seller.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The offer id. | [required] |
**create_buyer_offer_respond_request** | **CreateBuyerOfferRespondRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerOfferRespondResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_order_cancel

> crate::models::CreateBuyerOrderCancelResponse create_buyer_order_cancel(id)
Cancel an order before it ships — refunds it in full.

Instant while the seller has not bought a label or shipped. Refused with 409 once they have (`details.shopCode`: already_shipped, label_purchased, disputed, already_refunded). Check GET /v1/buyer/orders/{id}/eligibility first.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::CreateBuyerOrderCancelResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_order_inr

> crate::models::CreateBuyerOrderInrResponse create_buyer_order_inr(id, create_buyer_order_inr_request)
Open an item-not-received case.

Only after the expected delivery window — a 409 carries `details.reason` and `details.opensAt` when it is too early. The seller then has 72 hours to respond. One case per order, ever.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |
**create_buyer_order_inr_request** | **CreateBuyerOrderInrRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerOrderInrResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_order_received

> crate::models::CreateBuyerOrderReceivedResponse create_buyer_order_received(id)
Confirm you received an order.

Records receipt and opens feedback. It does NOT release the seller’s money sooner or shorten your buyer protection. Closes the item-not-received entry point.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::CreateBuyerOrderReceivedResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_order_tip

> crate::models::CreateBuyerOrderTipResponse create_buyer_order_tip(id)
Tip the seller on one of your shipped orders, charged to your saved card. One tip per order; $1–$500; checked against this key’s spending controls.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerOrderTipResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_pack_fairness_rotate

> crate::models::GetBuyerPackFairnessResponse create_buyer_pack_fairness_rotate(create_buyer_pack_fairness_rotate_request)
Reveal your current server seed and start a new one (optionally with your own client seed). Refused while an opening is awaiting payment.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_pack_fairness_rotate_request** | Option<**CreateBuyerPackFairnessRotateRequest**> |  |  |

### Return type

**crate::models::GetBuyerPackFairnessResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_pack_open

> crate::models::CreateBuyerPackOpenResponse create_buyer_pack_open(slug, create_buyer_pack_open_request)
Open a pack. SPENDS MONEY: charges the pack price to your saved card, then pulls one real item by the published odds (provably fair: see /buyer/packs/fairness) into your Crossly vault. confirmAdult must be true. Checked against this key’s spending controls; send an Idempotency-Key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |
**create_buyer_pack_open_request** | **CreateBuyerPackOpenRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerPackOpenResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_pack_opening_sell_back

> crate::models::CreateBuyerPackOpeningSellBackResponse create_buyer_pack_opening_sell_back(id)
Sell a pull straight back for Crossly credit at the pack’s buyback rate, within its window, while it is still in your vault.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerPackOpeningSellBackResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_passport_claim

> crate::models::GetBuyerPassportResponse create_buyer_passport_claim(code, create_buyer_passport_claim_request)
Claim a passport as the item’s current owner — the buyer of its latest Crossly sale, or (after a sale on another marketplace) with the transfer code from the card in the box — shown as “in its owner’s hands” until it sells again.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |
**create_buyer_passport_claim_request** | Option<**CreateBuyerPassportClaimRequest**> |  |  |

### Return type

**crate::models::GetBuyerPassportResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_protection_plan_cancel

> crate::models::CreateBuyerProtectionPlanCancelResponse create_buyer_protection_plan_cancel(id)
Cancel a protection plan. The insurer decides what is refundable (pro-rata after the free-look window); that amount goes back to the card.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerProtectionPlanCancelResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_purchase_fit

> crate::models::BuyerResponse create_buyer_purchase_fit(id, create_buyer_purchase_fit_request)
Say how a delivered purchase fit: true_to_size, small or large. It teaches your size memory and, pooled with other buyers, how the brand runs.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_purchase_fit_request** | **CreateBuyerPurchaseFitRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_purchase_return

> crate::models::BuyerResponse2 create_buyer_purchase_return(id)
Return a purchase under the seller’s policy, or send back a try-at-home item. With reason doesnt_fit, `fit` (small | large) says which way, and it feeds your size memory.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse2**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_registry

> crate::models::CreateBuyerRegistryResponse create_buyer_registry(create_buyer_registry_request)
Start a gift registry (wedding, baby, birthday, housewarming, graduation, other). Items are added like any wishlist item; set shipAddressId to one of your saved addresses so guests can buy — they never see it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_registry_request** | Option<**CreateBuyerRegistryRequest**> |  |  |

### Return type

**crate::models::CreateBuyerRegistryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_registry_gift_thanked

> crate::models::CreateBuyerRegistryGiftThankedResponse create_buyer_registry_gift_thanked(id, gift_id, create_buyer_registry_gift_thanked_request)
Tick a gift as thanked (or untick it).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**gift_id** | **String** |  | [required] |
**create_buyer_registry_gift_thanked_request** | **CreateBuyerRegistryGiftThankedRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerRegistryGiftThankedResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_arrival_photo

> crate::models::BuyerRentalResponse create_buyer_rental_arrival_photo(id, create_buyer_rental_arrival_photo_request)
Photograph a rental on arrival (URLs you uploaded): your side of the condition record.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_rental_arrival_photo_request** | **CreateBuyerRentalArrivalPhotoRequest** |  | [required] |

### Return type

**crate::models::BuyerRentalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_buyout

> crate::models::CreateBuyerRentalBuyoutResponse create_buyer_rental_buyout(id)
Buy the item you are renting: the price less the rent-to-own credit → clientSecret.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerRentalBuyoutResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_cancel

> crate::models::BuyerResponse create_buyer_rental_cancel(id)
Cancel a rental that has not shipped: everything is refunded.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_claim_response

> crate::models::BuyerResponse create_buyer_rental_claim_response(id, create_buyer_rental_claim_response_request)
Answer a deposit claim: accept (the claim is paid, the rest refunded) or dispute (Crossly decides).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_rental_claim_response_request** | **CreateBuyerRentalClaimResponseRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_delivered

> crate::models::BuyerRentalResponse create_buyer_rental_delivered(id)
Confirm your rental arrived.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerRentalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_extension

> crate::models::CreateBuyerRentalExtensionResponse create_buyer_rental_extension(id, create_buyer_rental_extension_request)
Ask for more days. Auto-approved extensions return a clientSecret to pay with Stripe.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_rental_extension_request** | **CreateBuyerRentalExtensionRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerRentalExtensionResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_extension_pay

> crate::models::CreateBuyerRentalExtensionPayResponse create_buyer_rental_extension_pay(id, extension_id)
Pay for an extension the seller approved → clientSecret.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**extension_id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerRentalExtensionPayResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_identity_start

> crate::models::CreateBuyerRentalIdentityStartResponse create_buyer_rental_identity_start()
Start the ID check renting needs (Stripe Identity: photo ID + selfie). Open `url` (hosted) or use `clientSecret` with Stripe.js.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateBuyerRentalIdentityStartResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_rental_return_shipped

> crate::models::BuyerRentalResponse create_buyer_rental_return_shipped(id, create_buyer_rental_return_shipped_request)
Say you sent your rental back (optionally with photos).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_rental_return_shipped_request** | Option<**CreateBuyerRentalReturnShippedRequest**> |  |  |

### Return type

**crate::models::BuyerRentalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_return_cancel

> crate::models::BuyerResponse create_buyer_return_cancel(id)
Cancel a return before it ships.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_return_tracking

> crate::models::BuyerResponse create_buyer_return_tracking(id)
Add tracking to a return you shipped on your own label.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_seller_club_join

> crate::models::CreateBuyerSellerClubJoinResponse create_buyer_seller_club_join(seller_user_id)
Join a seller’s loyalty club (free). Your tier’s discount then applies to their items — the best of it and any other rate you have with them, never stacked.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**seller_user_id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerSellerClubJoinResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_seller_loyalty_join

> crate::models::GetBuyerSellerLoyaltyResponse create_buyer_seller_loyalty_join(seller_user_id)
Join a seller’s loyalty club. Invite-only clubs take only invited buyers. Your tier and its perks are granted at once.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**seller_user_id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerSellerLoyaltyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_seller_report

> crate::models::CreateBuyerStoreReportResponse create_buyer_seller_report(username, create_buyer_seller_report_request)
Report a seller to Crossly’s trust team.

A second report while your first is still under review updates that report instead of filing another. `purchaseId` is attached only if it is your order from this seller.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**username** | **String** | The seller’s shop handle. | [required] |
**create_buyer_seller_report_request** | **CreateBuyerSellerReportRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerStoreReportResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_split_cancel

> crate::models::BuyerResponse create_buyer_split_cancel(id)
Cancel a split you organised; every held share is released.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_store_report

> crate::models::CreateBuyerStoreReportResponse create_buyer_store_report(slug, create_buyer_seller_report_request)
Report a store to Crossly’s trust team.

Files against whoever runs the store. A second report while your first is still under review updates that report instead of filing another. `purchaseId` is attached only if it is your order from this seller.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** | The store’s slug (its /shop/s/<slug> address). | [required] |
**create_buyer_seller_report_request** | **CreateBuyerSellerReportRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerStoreReportResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_together

> crate::models::CreateBuyerTogetherResponse create_buyer_together()
Start a shop-together room.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateBuyerTogetherResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_together_item

> crate::models::BuyerResponse create_buyer_together_item(code)
Add a listing to a shop-together board.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_together_item_vote

> crate::models::BuyerResponse create_buyer_together_item_vote(code, id)
Vote an item on a room’s board up (1), down (-1) or clear (0).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_together_join

> crate::models::CreateBuyerTogetherResponse create_buyer_together_join(code)
Join a shop-together room by its code.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerTogetherResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_together_leave

> crate::models::BuyerResponse create_buyer_together_leave(code)
Leave a shop-together room.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_together_message

> crate::models::BuyerResponse create_buyer_together_message(code)
Say something in a shop-together room.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_total_request

> crate::models::CreateBuyerTotalRequestResponse create_buyer_total_request(create_buyer_total_request_request)
Ask a seller for one combined shipping total on everything of theirs in your cart.

Needs two or more of the seller’s items in your cart. Spends nothing; the quote applies at checkout on Crossly.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_total_request_request** | **CreateBuyerTotalRequestRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerTotalRequestResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_vault_list

> crate::models::CreateBuyerVaultListResponse create_buyer_vault_list(id, create_buyer_vault_list_request)
Sell a vault item on the market at your price. It is already authenticated, so when it sells nothing ships in: the buyer keeps it vaulted or it ships straight to them.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_vault_list_request** | **CreateBuyerVaultListRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerVaultListResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_vault_unlist

> crate::models::BuyerResponse create_buyer_vault_unlist(id)
Take a vault item off the market; it stays stored.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_vault_withdraw

> crate::models::CreateBuyerVaultWithdrawResponse create_buyer_vault_withdraw(id, create_buyer_vault_withdraw_request)
Ship a vault item home, standard or expedited. The shipping, any storage it owes and the early-withdrawal fee (within 90 days of arriving) are charged to your saved card now, all checked against this key’s spending controls; send an Idempotency-Key.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_vault_withdraw_request** | Option<**CreateBuyerVaultWithdrawRequest**> |  |  |

### Return type

**crate::models::CreateBuyerVaultWithdrawResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_catalog_apply

> crate::models::CreateBuyerWholesaleCatalogApplyResponse create_buyer_wholesale_catalog_apply(store_slug, catalog_slug)
Apply to a store's wholesale catalog: { message?, answers [{ id, value }], resaleCertUrl?, resaleCertState?, taxId?, businessInfo? }. The seller's requirements are enforced (400 trade_apply_requirements names the first one missing); the seller reviews the request.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**store_slug** | **String** |  | [required] |
**catalog_slug** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerWholesaleCatalogApplyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_freight_request

> crate::models::CreateBuyerWholesaleFreightRequestResponse create_buyer_wholesale_freight_request()
Ask a seller to quote freight for their lines in your cart (an order over their pallet threshold): { sellerUserId, weightLbs?, shipTo? { postalCode, country, city?, region?, liftgate?, dock? }, note? }. One open request per seller.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateBuyerWholesaleFreightRequestResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_invoice_pay_link

> crate::models::CreateBuyerWholesaleInvoicePayLinkResponse create_buyer_wholesale_invoice_pay_link(id)
A hosted payment page for an on-account invoice: amountCents? (part of the balance, at least $1), method? card | ach. Nothing is charged until the buyer completes the page.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerWholesaleInvoicePayLinkResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_order_sheet

> crate::models::BuyerWholesaleOrderSheetResponse create_buyer_wholesale_order_sheet()
Save an order sheet: name, lines [{ platformListingId, listingVariantId?, catalogId?, quantity }] from one seller, optional catalogId, poReference, note.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerWholesaleOrderSheetResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_quote

> crate::models::BuyerWholesaleQuoteResponse create_buyer_wholesale_quote()
Ask one seller for a quote: items [{ platformListingId, listingVariantId?, quantity, targetUnitPriceCents? }] (one seller per quote), optional catalogId, note, poReference.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerWholesaleQuoteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_quote_accept

> crate::models::CreateBuyerWholesaleQuoteAcceptResponse create_buyer_wholesale_quote_accept(id)
Accept an answered quote: its priced items go into your cart at the quoted quantities, locked at the quoted prices until the quote expires (changing a line's quantity drops the lock). Paying happens at checkout on Crossly.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerWholesaleQuoteAcceptResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_quote_withdraw

> crate::models::BuyerWholesaleQuoteResponse create_buyer_wholesale_quote_withdraw(id)
Withdraw a quote request that is still requested or answered.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerWholesaleQuoteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wholesale_upload_validate

> crate::models::CreateBuyerWholesaleUploadValidateResponse create_buyer_wholesale_upload_validate()
Validate a CSV / PO against one catalog: rows [{ line, sku, quantity }] are matched by SKU (item or option SKU, or listing slug), merged per item and priced today; unmatched rows come back by line.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::CreateBuyerWholesaleUploadValidateResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wishlist

> crate::models::CreateBuyerWishlistResponse create_buyer_wishlist(create_buyer_wishlist_request)
Create a wishlist.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_buyer_wishlist_request** | **CreateBuyerWishlistRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerWishlistResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wishlist_invite

> crate::models::CreateBuyerWishlistInviteResponse create_buyer_wishlist_invite(id)
Share a wishlist with a co-editor: a single-use link (14 days). Members add and remove items; only the owner renames, deletes or removes members. At most 20.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerWishlistInviteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wishlist_item

> crate::models::BuyerResponse2 create_buyer_wishlist_item(id, create_buyer_wishlist_item_request)
Add a listing to a wishlist.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_wishlist_item_request** | **CreateBuyerWishlistItemRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse2**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wishlist_join

> crate::models::CreateBuyerWishlistJoinResponse create_buyer_wishlist_join(token)
Join a wishlist you were invited to edit.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** |  | [required] |

### Return type

**crate::models::CreateBuyerWishlistJoinResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## create_buyer_wishlist_share

> crate::models::CreateBuyerWishlistShareResponse create_buyer_wishlist_share(id, create_buyer_wishlist_share_request)
Share a wishlist — makes it public and returns its link.

`resetLink: true` issues a new link and kills the old one, for a link that went further than intended. To stop sharing, PATCH the list with isPublic: false.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |
**create_buyer_wishlist_share_request** | **CreateBuyerWishlistShareRequest** |  | [required] |

### Return type

**crate::models::CreateBuyerWishlistShareResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_board

> crate::models::BuyerResponse delete_buyer_board(id)
Delete a board.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_board_item

> crate::models::BuyerResponse delete_buyer_board_item(id, platform_listing_id)
Take a listing off a board.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**platform_listing_id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_break_spot_hold

> crate::models::BuyerResponse delete_buyer_break_spot_hold(id, spot_id)
Release a break spot you hold.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**spot_id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_cart_item

> delete_buyer_cart_item(id)
Remove a line from your cart.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_cart_saved

> crate::models::BuyerCartResponse delete_buyer_cart_saved(id)
Remove an item from saved-for-later. Returns the remaining list.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::BuyerCartResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_company_member

> crate::models::BuyerCompanyResponse delete_buyer_company_member(id)
Remove a member or cancel an invite (owner), or leave the company (your own member id).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerCompanyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_conversation_guest

> crate::models::BuyerResponse delete_buyer_conversation_guest(id, user_id)
Remove a guest (the thread’s buyer), or leave (a guest, with your own user id).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**user_id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_creation_review

> crate::models::BuyerResponse delete_buyer_creation_review(format, id)
Remove your review of a creation (its vote leaves the rating with it).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**format** | **String** | The creation format. | [required] |
**id** | **String** | The creation id (a card is <setId>.<slug>). | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_event_rsvp

> crate::models::BuyerResponse delete_buyer_event_rsvp(slug)
Take back your RSVP.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_fit_ref

> crate::models::BuyerResponse delete_buyer_fit_ref(id)
Delete a reference garment.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_home_guestbook

> delete_buyer_home_guestbook(id)
Hide a line from your home’s guestbook.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_market_bid

> crate::models::BuyerResponse delete_buyer_market_bid(id)
Cancel a resting market bid.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_market_watch

> crate::models::BuyerResponse delete_buyer_market_watch(id)
Stop watching a market variant.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_offer

> crate::models::BuyerResponse delete_buyer_offer(id)
Withdraw an offer you made that the seller has not answered.

Only a pending offer can be withdrawn — an accepted price the seller agreed to cannot be taken back here.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The offer id. | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_recently_viewed

> crate::models::BuyerResponse delete_buyer_recently_viewed(slug)
Remove one listing from your recently viewed.

Viewing it again brings it back. Sellers’ view counts are unaffected.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** | The listing slug. | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_recently_viewed2

> crate::models::BuyerResponse delete_buyer_recently_viewed2()
Clear your recently viewed list.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_registry

> crate::models::BuyerResponse delete_buyer_registry(id)
Delete a registry (and the wishlist behind it).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_seller_club_join

> crate::models::BuyerResponse delete_buyer_seller_club_join(seller_user_id)
Leave a seller’s loyalty club.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**seller_user_id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_seller_loyalty_join

> crate::models::BuyerResponse delete_buyer_seller_loyalty_join(seller_user_id)
Leave a seller’s loyalty club.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**seller_user_id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_together_item

> crate::models::BuyerResponse delete_buyer_together_item(code, id)
Take an item you added off a room’s board.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_total_request

> crate::models::BuyerResponse delete_buyer_total_request(id)
Cancel a total request you made.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_try_on

> crate::models::DeleteBuyerTryOnResponse delete_buyer_try_on(id)
Delete a try-on and its images — or pass `all` to delete every photo and result.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteBuyerTryOnResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_wholesale_order_sheet

> crate::models::DeleteBuyerWholesaleOrderSheetResponse delete_buyer_wholesale_order_sheet(id)
Delete an order sheet.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::DeleteBuyerWholesaleOrderSheetResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_wishlist

> crate::models::BuyerResponse delete_buyer_wishlist(id)
Delete a wishlist and everything on it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_wishlist_item

> crate::models::DeleteBuyerWishlistItemResponse delete_buyer_wishlist_item(id, slug)
Take a listing off a wishlist.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The wishlist id. | [required] |
**slug** | **String** | The listing slug. | [required] |

### Return type

**crate::models::DeleteBuyerWishlistItemResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## delete_buyer_wishlist_member

> crate::models::BuyerResponse delete_buyer_wishlist_member(id, user_id)
Remove a co-editor (the owner), or leave a list shared with you (your own user id).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**user_id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_auction_me

> crate::models::GetBuyerAuctionMeResponse get_buyer_auction_me(slug)
Where you stand in one auction — your max, leading, won, must you pay.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** | The auction listing slug. | [required] |

### Return type

**crate::models::GetBuyerAuctionMeResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_badge

> crate::models::GetBuyerBadgeResponse get_buyer_badge()
The counts behind the account badge — unread messages, offers waiting, orders to review.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerBadgeResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_board

> crate::models::BuyerBoardResponse get_buyer_board(id)
One of your boards with its layout: each item’s x, y and width as fractions of the board, and stacking order.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerBoardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_board_shared

> crate::models::BuyerBoardResponse get_buyer_board_shared(token)
A shared outfit board, by its link token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** |  | [required] |

### Return type

**crate::models::BuyerBoardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_break

> crate::models::GetBuyerBreakResponse get_buyer_break(id)
A card break’s board: spots, holders, and the seed after the draw.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerBreakResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_case

> crate::models::GetBuyerCaseResponse get_buyer_case(id)
One case — its state, the message thread, and the return parcel if there is one.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::GetBuyerCaseResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_catalog_listing_my_size

> crate::models::GetBuyerCatalogListingMySizeResponse get_buyer_catalog_listing_my_size(slug)
This item against your size: the size you keep in this kind of item (and in this brand), whether this one is your size, smaller or larger, a warning if this brand and size ran small or large on you before, and how other buyers say the brand runs. null for an unsized item.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerCatalogListingMySizeResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_catalog_listing_price

> crate::models::GetBuyerCatalogListingPriceResponse get_buyer_catalog_listing_price(slug)
The price today. When the seller has the same item live on another marketplace for less, this IS that price (`priceMatch` says where from), and `lowestAnywhere` lists the marketplaces it is guaranteed not to be cheaper on. `priceCheck` rates it against real sales of the same catalog item in the same condition over the last 180 days (great / good / fair / high, with the median and middle-half range in cents); null until there are 3+ sales from 2+ sellers.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerCatalogListingPriceResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_catalog_listing_rental

> crate::models::GetBuyerCatalogListingRentalResponse get_buyer_catalog_listing_rental(slug)
Whether a listing is for rent: day and week rates, the refundable deposit, length limits, the turnaround buffer, the dates already booked, and `policy`: the store return and payment policies the rental inherits (return line, protections, arrival photos, claim window, accepted methods). null when it is not for rent.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerCatalogListingRentalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_checkout_usdc

> crate::models::GetBuyerCheckoutUsdcResponse get_buyer_checkout_usdc()
Whether Crossly takes USDC (Stripe stablecoin payments: Solana, Ethereum, Base, Polygon), and its per-order limit. Paying needs the buyer’s wallet, so it happens in the browser checkout, never unattended.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerCheckoutUsdcResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_collection_offer

> crate::models::GetBuyerCollectionOfferResponse get_buyer_collection_offer(id)
What an item in your collection would fetch now: the top open bid on the market for the same variant, condition and grade, and Crossly’s instant offer in store credit when that is switched on (a quote valid for a limited time).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerCollectionOfferResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_collection_set

> crate::models::GetBuyerCollectionSetResponse get_buyer_collection_set(category, brand, model)
One set: every piece (owned or missing, with its lowest ask on the market), what completing it would cost now, and the leaderboard of collectors who opted in, with your rank.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**category** | **String** |  | [required] |
**brand** | **String** |  | [required] |
**model** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerCollectionSetResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_company

> crate::models::BuyerCompanyResponse get_buyer_company()
Your buyer company (members, roles, approval limits, shared addresses), or null when you are in none.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerCompanyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_creation

> crate::models::GetBuyerCreationResponse get_buyer_creation(format, id)
A live creation's public page: its rating breakdown, recent reviews and whether you can review it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**format** | **String** | The creation format. | [required] |
**id** | **String** | The creation id (a card is <setId>.<slug>). | [required] |

### Return type

**crate::models::GetBuyerCreationResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_creator

> crate::models::GetBuyerCreatorResponse get_buyer_creator(handle)
A creator storefront: profile, affiliate code, and shelves of live picks.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**handle** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerCreatorResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_event

> crate::models::GetBuyerEventResponse get_buyer_event(slug)
A seller event: schedule, location, host, linked listings, live show, promo code, RSVP counts and your own RSVP.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerEventResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_fit_vocabulary

> crate::models::GetBuyerFitVocabularyResponse get_buyer_fit_vocabulary()
Garment kinds and the measurements each takes.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerFitVocabularyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_gift_finder_option

> crate::models::GetBuyerGiftFinderOptionResponse get_buyer_gift_finder_option()
The gift finder’s questions: recipients, interests, budgets.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerGiftFinderOptionResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_group_buy_share_link

> crate::models::GetBuyerGroupBuyShareLinkResponse get_buyer_group_buy_share_link(id)
Share a group buy: { url (the pool with your refer-a-friend code), text (how many more units unlock the next price), imageUrl (its share card), refCode, next }. A friend who buys through it earns your refer-a-friend credit.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerGroupBuyShareLinkResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_home

> crate::models::BuyerHomeResponse get_buyer_home()
Your home in Crossly World (made on first read).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerHomeResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_home_pet

> crate::models::GetBuyerHomePetResponse get_buyer_home_pet()
Your companion pets in Crossly World: every pet, whether it is yours, how to earn it, and the one walking with you. Earned through quests and reputation, never sold.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerHomePetResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_home_placeable

> crate::models::GetBuyerHomePlaceableResponse get_buyer_home_placeable()
What you could place in your home: your items and delivered furniture.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerHomePlaceableResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_impact

> crate::models::GetBuyerImpactResponse get_buyer_impact()
The sourced footprint your secondhand purchases avoided.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerImpactResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_layaway

> crate::models::BuyerLayawayResponse get_buyer_layaway(id)
One layaway and its schedule.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerLayawayResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_audio_summary

> crate::models::GetBuyerListingAudioSummaryResponse get_buyer_listing_audio_summary(slug)
A spoken summary of a listing (accessibility): the text, built only from the listing’s own fields and the seller’s description, and the recording of it when one exists.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingAudioSummaryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_bought_together

> crate::models::GetBuyerListingBoughtTogetherResponse get_buyer_listing_bought_together(slug)
Frequently bought together / complete the look.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingBoughtTogetherResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_break

> crate::models::GetBuyerListingBreakResponse get_buyer_listing_break(slug)
The card break this listing sells spots in, if any; the seed is revealed after the draw.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingBreakResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_cert

> crate::models::GetBuyerListingCertResponse get_buyer_listing_cert(slug)
A graded listing’s cert, checked with the grader: the seller’s claim (grader, grade, cert number), status (verified, mismatch, not_found, or unchecked where the grader has no lookup), population and how many graded higher where the grader publishes them, and the grader’s own cert page.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingCertResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_fit

> crate::models::GetBuyerListingFitResponse get_buyer_listing_fit(slug)
A listing’s flat measurements, compared with your saved reference garments.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingFitResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_group_buy

> crate::models::GetBuyerListingGroupBuyResponse get_buyer_listing_group_buy(slug)
The group buy open on this listing, if any.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingGroupBuyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_impact

> crate::models::GetBuyerListingImpactResponse get_buyer_listing_impact(slug)
The sourced footprint of making a new equivalent; null when no published figure applies.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingImpactResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_resale_value

> crate::models::GetBuyerListingResaleValueResponse get_buyer_listing_resale_value(slug)
What the same brand and category resold for on Crossly, and the buyback offer when enabled.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingResaleValueResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_subscribe_offer

> crate::models::GetBuyerListingSubscribeOfferResponse get_buyer_listing_subscribe_offer(slug)
The subscribe & save discount and intervals on a listing; null when the seller has none.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingSubscribeOfferResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_listing_try_on

> crate::models::GetBuyerListingTryOnResponse get_buyer_listing_try_on(slug)
Whether an AI try-on is offered for this listing (a wearable with a photo) and whether the image model is configured.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerListingTryOnResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_live_stream_auction

> crate::models::GetBuyerLiveStreamAuctionResponse get_buyer_live_stream_auction(id)
The auction running on a live stream right now, if any. Bid on it by its `slug` at POST /v1/buyer/auctions/:slug/bids.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerLiveStreamAuctionResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_loyalty_reward

> crate::models::GetBuyerLoyaltyRewardResponse get_buyer_loyalty_reward(club_id)
A club’s rewards shelf: what each reward costs in points, whether you can redeem it (and why not), stock left, and what you already redeemed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**club_id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerLoyaltyRewardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_market_purchase_option

> crate::models::GetBuyerMarketPurchaseOptionResponse get_buyer_market_purchase_option(variant_id, condition)
Before you bid or buy: whether the lowest ask is vault stock (keep it vaulted, or pay fastShipCents to rush it), and the grading runs a raw card can go straight to (pass gradeWith on the bid).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**variant_id** | **String** |  | [required] |
**condition** | Option<**String**> |  |  |

### Return type

**crate::models::GetBuyerMarketPurchaseOptionResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_order_eligibility

> crate::models::GetBuyerOrderEligibilityResponse get_buyer_order_eligibility(id)
What you can do with one order right now — cancel, confirm receipt, report not received, leave feedback.

`inr.eligible` says whether an item-not-received case can be opened; when it cannot, `inr.reason` says why and `inr.opensAt` when it will. The same rules the order page and the action routes enforce.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |

### Return type

**crate::models::GetBuyerOrderEligibilityResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_order_export

> crate::models::GetBuyerOrderExportResponse get_buyer_order_export(from, to)
Your order history as CSV text (up to 5,000 orders).

The same CSV the shop downloads, returned as a string in `data.csv` so a program or agent can read it without a file download. Money columns are dollars, as a spreadsheet expects.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**from** | Option<**String**> | First day to include, YYYY-MM-DD. |  |
**to** | Option<**String**> | Last day to include, YYYY-MM-DD (inclusive). |  |

### Return type

**crate::models::GetBuyerOrderExportResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_order_price_protection

> crate::models::GetBuyerOrderPriceProtectionResponse get_buyer_order_price_protection(id)
Price protection on one order: if the item gets cheaper before `until`, the difference is credited to your Bucks automatically. `creditedCents` is what it has paid so far.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerOrderPriceProtectionResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_pack

> crate::models::GetBuyerPackResponse get_buyer_pack(slug)
One pack: tiers and odds, items left, expected value, the chase items still in it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerPackResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_pack_fairness

> crate::models::GetBuyerPackFairnessResponse get_buyer_pack_fairness()
Your provably-fair seeds: the active server-seed commitment (sha256), your client seed and nonce, and every retired seed in full so past openings can be re-run.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerPackFairnessResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_party

> crate::models::GetBuyerPartyResponse get_buyer_party(slug)
One shopping party.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerPartyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_passport

> crate::models::GetBuyerPassportResponse get_buyer_passport(code, uid)
What a product passport tag opens: the item, the verify verdict (registered, tag bound, tag matches with ?uid=, authenticated, graded, in its owner’s hands), how many owners and since when — never who or for how much.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |
**uid** | Option<**String**> |  |  |

### Return type

**crate::models::GetBuyerPassportResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_preference

> crate::models::GetBuyerPreferenceResponse get_buyer_preference()
The shopping profile derived from that activity.

Derived, never declared — there is no preferences form anywhere. `matchRate` is the share of this person's searches Crossly could answer; a low number is an inventory problem, not a personalisation one, which is why it is here.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerPreferenceResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_price_guide

> crate::models::GetBuyerPriceGuideResponse get_buyer_price_guide()
What matching items actually sold for on Crossly: median, quartiles, by month, and recent sales. Needs q, brand or category.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerPriceGuideResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_profile

> crate::models::GetBuyerProfileResponse get_buyer_profile()
Your Crossly shopping profile — name, email, saved address, Bucks balance.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerProfileResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_purchase_delivery

> crate::models::GetBuyerPurchaseDeliveryResponse get_buyer_purchase_delivery(id)
Where a purchase is going when not to your door: the pickup point (with its release code) or its ship-together consolidation.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerPurchaseDeliveryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_purchase_live_moment

> crate::models::GetBuyerPurchaseLiveMomentResponse get_buyer_purchase_live_moment(id)
The live show a purchase was bought in, with the offset (seconds) into its replay where it sold. null when it was not bought in a show.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerPurchaseLiveMomentResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_purchase_return

> crate::models::GetBuyerPurchaseReturnResponse get_buyer_purchase_return(id)
What a return would refund for each reason, by when, and any return already open.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerPurchaseReturnResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_purchase_story

> crate::models::GetBuyerPurchaseStoryResponse get_buyer_purchase_story(id)
Your owner story on a purchase, passed on to the next owner if you resell it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerPurchaseStoryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_registry

> crate::models::BuyerRegistryResponse get_buyer_registry(id)
One of your registries: items with how many are wanted and bought.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerRegistryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_registry_by_token

> crate::models::BuyerRegistryResponse get_buyer_registry_by_token(token)
A registry as a guest sees it: items, how many are still wanted, and whether it can ship. Never the address.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** |  | [required] |

### Return type

**crate::models::BuyerRegistryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_rental

> crate::models::GetBuyerRentalResponse get_buyer_rental(id)
One of your rentals: timeline, payments, the return label, extension and buy-out terms.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerRentalResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_rental_eligibility

> crate::models::GetBuyerRentalEligibilityResponse get_buyer_rental_eligibility()
Can you rent right now: ID-verified (a photo ID and a matching selfie, once), the verified name rentals ship to, and your standing (one rental at a time until your first comes back; none after one that never did).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerRentalEligibilityResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_seller_club

> crate::models::GetBuyerSellerClubResponse get_buyer_seller_club(seller_user_id)
A seller’s loyalty club: its tiers (spend threshold, discount, perks) and your standing. null when the seller has none.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**seller_user_id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerSellerClubResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_seller_loyalty

> crate::models::GetBuyerSellerLoyaltyResponse get_buyer_seller_loyalty(seller_user_id)
A seller’s loyalty club with its typed perks per tier, its join mode (automatic, opt-in, invite-only) and your standing. null when they run none.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**seller_user_id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerSellerLoyaltyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_seller_trust

> crate::models::GetBuyerSellerTrustResponse get_buyer_seller_trust(username)
Seller at a glance: member since, completed sales, independent rating, typical handling time, dispute rate, trust tier, badges — and the plain sentences the profile shows.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**username** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerSellerTrustResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_together

> crate::models::GetBuyerTogetherResponse get_buyer_together(code)
A shop-together room: members, the board with votes, and chat.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**code** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerTogetherResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_history

> crate::models::GetBuyerVaultMarketHistoryResponse get_buyer_vault_market_history()
Your Vault Markets value by day at the marks (oldest first, today live) over `days` (default 90), and today’s change against yesterday’s close.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerVaultMarketHistoryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_index

> crate::models::GetBuyerVaultMarketIndexResponse get_buyer_vault_market_index(slug)
One index with its published daily closes (oldest first, `days` default 365) and its level now.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketIndexResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_instant_exit

> crate::models::GetBuyerVaultMarketInstantExitResponse get_buyer_vault_market_instant_exit(id)
The Instant Exit quote for one vault unit you hold, and whether it can be sold now.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketInstantExitResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_option_analytic

> crate::models::GetBuyerVaultMarketOptionAnalyticResponse get_buyer_vault_market_option_analytic(underlying)
Options analytics on an underlying: vol surface and smile, IV rank and percentile, open interest and volume by strike and expiry, put/call ratios, expected move and historical vol. Derived, display only. Read only.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**underlying** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketOptionAnalyticResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_option_chain

> crate::models::GetBuyerVaultMarketOptionChainResponse get_buyer_vault_market_option_chain(underlying)
The option chain for an underlying (index slug or book key): expiries, and for one expiry each strike’s call and put with bid / ask, last, open interest, theoretical price, implied vol (display only) and Greeks. Prices are cents per contract.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**underlying** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketOptionChainResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_option_iv

> crate::models::GetBuyerVaultMarketOptionIvResponse get_buyer_vault_market_option_iv(underlying)
The at-the-money implied vol on an underlying’s nearest expiry, for display: derived from the options book, quality C, never a mark.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**underlying** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketOptionIvResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_option_position

> crate::models::GetBuyerVaultMarketOptionPositionResponse get_buyer_vault_market_option_position()
Your fractional options positions with their marks, P&L and Greeks (open by default; `status` all for closed and settled too). Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerVaultMarketOptionPositionResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_option_risk

> crate::models::GetBuyerVaultMarketOptionRiskResponse get_buyer_vault_market_option_risk()
Your options portfolio Greeks, a scenario's P&L (`priceShift`, `volShift`, `daysForward`) and the beta-weighted delta against an index. Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerVaultMarketOptionRiskResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_prediction_board

> crate::models::GetBuyerVaultMarketPredictionBoardResponse get_buyer_vault_market_prediction_board()
The busiest open prediction markets and their odds (the Trading Floor board). Anonymous.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerVaultMarketPredictionBoardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_prediction_event

> crate::models::GetBuyerVaultMarketPredictionEventResponse get_buyer_vault_market_prediction_event(id)
One expiry’s markets with your holdings in each and their real worst and best case across them.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketPredictionEventResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_prediction_leaderboard

> crate::models::GetBuyerVaultMarketPredictionLeaderboardResponse get_buyer_vault_market_prediction_leaderboard()
Opt-in forecaster leaderboards (`period` week | month | all; `metric` pnl | accuracy | brier; `venue` live | paper).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerVaultMarketPredictionLeaderboardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_prediction_market

> crate::models::GetBuyerVaultMarketPredictionMarketResponse get_buyer_vault_market_prediction_market(id)
One prediction market: terms, the Yes ladder (live and practice), recent trades, settlement history and the series rules with their hash.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketPredictionMarketResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_prediction_market_history

> crate::models::GetBuyerVaultMarketPredictionMarketHistoryResponse get_buyer_vault_market_prediction_market_history(id)
A prediction market’s probability over time (display only, never a mark), candles on the Yes price, volume and open interest (`range` 1d, 1w, 1m, all; `venue` live or paper).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketPredictionMarketHistoryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_share

> crate::models::GetBuyerVaultMarketShareResponse get_buyer_vault_market_share()
Your Vault Shares: shares and percent of each item, cost, implied value at the last share price (display only, never a mark), subscriptions and payouts.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerVaultMarketShareResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_share_basket

> crate::models::GetBuyerVaultMarketShareBasketResponse get_buyer_vault_market_share_basket(id)
One theme basket: its series, weights and prices, and your holdings against them.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketShareBasketResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_share_sery

> crate::models::GetBuyerVaultMarketShareSeryResponse get_buyer_vault_market_share_sery(id)
One Vault Shares series: the offering, the share book, the latest fills, holders as percentages (nobody named) and buyouts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketShareSeryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_share_sery_history

> crate::models::GetBuyerVaultMarketShareSeryHistoryResponse get_buyer_vault_market_share_sery_history(id)
A Vault Shares series’ full price history (candles), the offering price and the appraisal history. Display only, never a mark.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketShareSeryHistoryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_share_sery_perk

> crate::models::GetBuyerVaultMarketShareSeryPerkResponse get_buyer_vault_market_share_sery_perk(id)
Your holder perks on a series: badge, visit links, viewing days and your bookings.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerVaultMarketShareSeryPerkResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_vault_market_worth

> crate::models::GetBuyerVaultMarketWorthResponse get_buyer_vault_market_worth()
What your vault is worth now: value at the market prices (marks come only from trades) split into reliable and indicative marks, cost and P&L, today’s change, and an estimate of what the units free to sell would fetch from the bids resting on the book now. Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerVaultMarketWorthResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_wholesale_cart

> crate::models::GetBuyerWholesaleCartResponse get_buyer_wholesale_cart()
Your cart grouped per seller: trade terms, the order-minimum progress, every rule the cart breaks (the messages checkout would refuse with), PO reference, quote-locked lines, and the checkout methods, deposit and freight threshold for each group.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::GetBuyerWholesaleCartResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_wholesale_catalog_apply

> crate::models::GetBuyerWholesaleCatalogApplyResponse get_buyer_wholesale_catalog_apply(store_slug, catalog_slug)
The application form for a store's wholesale catalog: the seller's requirements (resale certificate and accepted states, tax id, their custom questions) and your business info pre-filled. applicable=false for a catalog you cannot apply to.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**store_slug** | **String** |  | [required] |
**catalog_slug** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerWholesaleCatalogApplyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_wholesale_drop

> crate::models::GetBuyerWholesaleDropResponse get_buyer_wholesale_drop(id)
One trade drop open to you: its listings once live (add one to your cart to reserve or buy it), and your reservations in it. 404 for a drop not open to you.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerWholesaleDropResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_wholesale_invoice_pay_quote

> crate::models::GetBuyerWholesaleInvoicePayQuoteResponse get_buyer_wholesale_invoice_pay_quote(id)
What paying an on-account invoice costs now: balance due, the early-pay discount if still open, the minimum part payment and the methods (card, ach).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerWholesaleInvoicePayQuoteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_wholesale_order_sheet

> crate::models::BuyerWholesaleOrderSheetResponse get_buyer_wholesale_order_sheet(id)
One order sheet priced TODAY at its quantities, with stock, trade terms and flags (unavailable, out_of_stock, short_stock, price_hidden, needs_option).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerWholesaleOrderSheetResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_wholesale_quote

> crate::models::BuyerWholesaleQuoteResponse get_buyer_wholesale_quote(id)
One of your quotes with its items, the seller's prices and expiry.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerWholesaleQuoteResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## get_buyer_wholesale_reorder

> crate::models::GetBuyerWholesaleReorderResponse get_buyer_wholesale_reorder(id)
Buy again: a past wholesale order (purchase or order id) as order-sheet lines at the same quantities, priced today, out-of-stock flagged.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::GetBuyerWholesaleReorderResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_activity

> crate::models::ListBuyerActivityResponse list_buyer_activity()
What this buyer has compared lately.

Newest first, and only as far back as the retention window — the link between a person and a comparison is dropped after 180 days, so this thins out rather than growing forever.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerActivityResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_auction_bids

> crate::models::ListBuyerAuctionBidsResponse list_buyer_auction_bids(slug)
An auction’s bid history, highest first, bidders anonymised.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** | The auction listing slug. | [required] |

### Return type

**crate::models::ListBuyerAuctionBidsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_auctions

> crate::models::ListBuyerAuctionsResponse list_buyer_auctions(tab)
Auctions you have bid in — bidding, won or lost (last 100).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**tab** | Option<**String**> | bidding = still running; won = you are the winner; lost = ended, someone else won. |  |[default to bidding]

### Return type

**crate::models::ListBuyerAuctionsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_boards

> crate::models::ListBuyerBoardsResponse list_buyer_boards()
Your outfit boards: collages of listings, each with a share link.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerBoardsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_breaks

> crate::models::BuyerResponse3 list_buyer_breaks()
Card-break spots you hold or bought, with what each pulled.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_buybacks

> crate::models::BuyerResponse3 list_buyer_buybacks()
Your buyback guarantees and requests.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_cart

> crate::models::ListBuyerCartResponse list_buyer_cart()
What is in your Crossly cart.

Line items with the price captured when each was added. This is NOT a quote — shipping, tax and any discounts are computed at checkout against a delivery address, and the sum of these lines is not what you will be charged.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerCartResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_cart_saved

> crate::models::BuyerCartResponse list_buyer_cart_saved()
Items you saved for later out of your cart (last 200).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerCartResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_cases

> crate::models::ListBuyerCasesResponse list_buyer_cases(status)
Resolution center — every case you opened (returns, not received, problems).

`yourTurn: true` means the case is waiting on you. `meta.counts` covers every case, not just this status.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> | open = still being worked; closed = resolved or withdrawn; all = both. |  |[default to open]

### Return type

**crate::models::ListBuyerCasesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_cashback

> crate::models::ListBuyerCashbackResponse list_buyer_cashback(status, page, limit)
Your Scout cashback — pending, confirmed, paid.

Newest first. `pending` means an order was reported and the retailer's return window has not closed; nothing is paid until it does. `expired` means a click was never reported as converting, which is the ordinary outcome for most clicks.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**status** | Option<**String**> |  |  |
**page** | Option<**i32**> |  |  |[default to 1]
**limit** | Option<**i32**> |  |  |[default to 25]

### Return type

**crate::models::ListBuyerCashbackResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_catalog_listing_videos

> crate::models::ListBuyerCatalogListingVideosResponse list_buyer_catalog_listing_videos(slug)
Videos the seller recorded for this item on request, newest first, with the question each one answers.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerCatalogListingVideosResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_clubs

> crate::models::ListBuyerClubsResponse list_buyer_clubs()
Sellers’ loyalty clubs you belong to: your spend with each, your tier and its discount, and the next tier.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerClubsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_collection_sets

> crate::models::BuyerResponse3 list_buyer_collection_sets()
Sets you are collecting — a catalogue brand + model you own at least two pieces of — with owned / total and percent complete, most complete first; and whether you show on set leaderboards.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_company_approvals

> crate::models::BuyerResponse3 list_buyer_company_approvals()
Spend approval requests (owners and accounts payable see all; others their own). ?status=pending|approved|declined|used|expired.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_consolidations

> crate::models::BuyerResponse3 list_buyer_consolidations()
Your ship-together orders: parcels at the hub, and the one box out.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_conversation_guests

> crate::models::ListBuyerWishlistMembersResponse list_buyer_conversation_guests(id)
Guests in a chat.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerWishlistMembersResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_creation_reviewable

> crate::models::ListBuyerCreationReviewableResponse list_buyer_creation_reviewable(purchase_ref)
Creations you bought (decor, wearables, interactive objects, cards from packs) and your review of each.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**purchase_ref** | Option<**String**> | Only the creation this purchase bought. |  |

### Return type

**crate::models::ListBuyerCreationReviewableResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_events

> crate::models::ListBuyerEventsResponse list_buyer_events()
Upcoming and live seller events across Crossly, soonest first.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerEventsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_feedback

> crate::models::ListBuyerFeedbackResponse list_buyer_feedback()
Feedback you have left sellers, newest first — with the ids you revise by.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerFeedbackResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_feedback_pending

> crate::models::ListBuyerFeedbackPendingResponse list_buyer_feedback_pending()
Orders from the last 60 days that are on their way or arrived and still need your feedback.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerFeedbackPendingResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_fit_refs

> crate::models::BuyerResponse3 list_buyer_fit_refs()
Your saved reference garments for fit comparison.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_following_sellers

> crate::models::ListBuyerFollowingSellersResponse list_buyer_following_sellers()
Sellers you follow, with how many new listings each has since you last looked.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerFollowingSellersResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_gift_card_credit

> crate::models::ListBuyerGiftCardCreditResponse list_buyer_gift_card_credit()
Gift card credit on your account, and when it expires.

One row per gift card you redeemed. `meta.giftCreditCents` is the unspent, unexpired gift credit in your Crossly Bucks balance; `meta.nextExpiresAt` is the soonest date any of it lapses. Spending at checkout uses gift credit first.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerGiftCardCreditResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_gift_cards

> crate::models::ListBuyerGiftCardsResponse list_buyer_gift_cards()
Gift cards you bought, newest first.

Status, recipient and delivery for each card you paid for. The code is masked unless you sent the card to your own email address. Abandoned (unpaid) checkouts are omitted.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerGiftCardsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_gift_finder

> crate::models::ListBuyerGiftFinderResponse list_buyer_gift_finder()
Live listings for a recipient, interest and budget.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerGiftFinderResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_gift_sent

> crate::models::ListBuyerGiftSentResponse list_buyer_gift_sent()
Items you sent as gifts: whether the teaser went out, whether it arrived and was opened, and any thank-you. Send one with `gift` on checkout.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerGiftSentResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_home_builders

> crate::models::ListBuyerHomeBuildersResponse list_buyer_home_builders()
Your co-builders: friends who may arrange your home with you.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerHomeBuildersResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_home_building

> crate::models::ListBuyerHomeBuildingResponse list_buyer_home_building()
The homes you co-build, to visit and arrange.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerHomeBuildingResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_hotspots

> crate::models::ListBuyerHotspotsResponse list_buyer_hotspots(target_type, target_id)
Shop-the-look tags on a story or lookbook photo: each tagged listing and where it sits on the image (x, y as fractions).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**target_type** | **String** |  | [required] |
**target_id** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerHotspotsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_hunts

> crate::models::ListBuyerHuntsResponse list_buyer_hunts()
Your buyer-agent hunts and what they did.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerHuntsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_instant_offers

> crate::models::BuyerResponse3 list_buyer_instant_offers()
Your instant offers: live quotes, accepted ones awaiting a label, approved ones (with the prepaid label) and paid ones.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_layaways

> crate::models::ListBuyerLayawaysResponse list_buyer_layaways()
Your layaways: price, paid so far, what is left, and the installment schedule. Put an item on layaway at checkout with layawayItemIds.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerLayawaysResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_listing_quick_questions

> crate::models::ListBuyerListingQuickQuestionsResponse list_buyer_listing_quick_questions(slug)
One-tap questions this listing supports; send one as `quick` on a message.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerListingQuickQuestionsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_listing_seller_reviews

> crate::models::ListBuyerListingSellerReviewsResponse list_buyer_listing_seller_reviews(slug)
The seller’s public reviews: summary, text, photos, replies.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerListingSellerReviewsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_live_shipments

> crate::models::ListBuyerLiveShipmentsResponse list_buyer_live_shipments()
Your one-box-per-show shipments: every order won in a show ships together, and postage is charged once (the rest refunded when it ships).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerLiveShipmentsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_live_stream_lineup

> crate::models::ListBuyerLiveStreamLineupResponse list_buyer_live_stream_lineup(id)
What a live show will sell, in order: each item, its price, and whether it is still available.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerLiveStreamLineupResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_loyalty

> crate::models::ListBuyerLoyaltyResponse list_buyer_loyalty()
Your loyalty clubs: the tier you hold, progress and how to reach the next tier, the typed perks you hold now, and your history.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerLoyaltyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_loyalty_points

> crate::models::ListBuyerLoyaltyPointsResponse list_buyer_loyalty_points(club_id)
Your points history at a club: purchases, hunts, event check-ins, photo reviews, group buys and rewards you redeemed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**club_id** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerLoyaltyPointsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_market_bids

> crate::models::BuyerResponse3 list_buyer_market_bids()
Your resting market bids.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_market_watches

> crate::models::BuyerResponse3 list_buyer_market_watches()
Market variants you watch, with the price you are waiting for.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_offers

> crate::models::ListBuyerOffersResponse list_buyer_offers(awaiting_buyer)
Offers you have made, newest first (last 100).

`awaitingBuyer: true` is a seller counter waiting on you — answer it with POST /v1/buyer/offers/{id}/respond. `redeemable: true` is an accepted offer you can pay for on Crossly. Amounts are integer cents.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**awaiting_buyer** | Option<**String**> | true returns only seller counters waiting on you. |  |

### Return type

**crate::models::ListBuyerOffersResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_orders

> crate::models::ListBuyerOrdersResponse list_buyer_orders(page, limit)
What you have bought on Crossly, newest first.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page** | Option<**i32**> |  |  |[default to 1]
**limit** | Option<**i32**> |  |  |[default to 25]

### Return type

**crate::models::ListBuyerOrdersResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_pack_openings

> crate::models::ListBuyerPackOpeningsResponse list_buyer_pack_openings()
Your pulls: what you got, its value, sell-back status, and the fairness proof for each (the server seed once rotated).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerPackOpeningsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_packs

> crate::models::ListBuyerPacksResponse list_buyer_packs()
Packs you can open: price, every tier with its published odds, what is left in it and its value range, and the expected value of one opening.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerPacksResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_parties

> crate::models::ListBuyerPartiesResponse list_buyer_parties()
Themed shopping parties, live and upcoming.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerPartiesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_party_listings

> crate::models::BuyerResponse3 list_buyer_party_listings(slug)
Listings shared to a party, featured first.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_payment_methods

> crate::models::ListBuyerPaymentMethodsResponse list_buyer_payment_methods()
Your saved cards, the default first.

Brand, last 4, expiry and whether it is your default. The `id` is what checkout and auction bids take as `paymentMethodId`.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerPaymentMethodsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_pickup_points

> crate::models::BuyerResponse3 list_buyer_pickup_points()
Carrier pickup points (UPS Access Point / FedEx Hold at Location) near an address; pass one as `pickupPoint` to POST /v1/buyer/checkout.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_protection_plans

> crate::models::ListBuyerProtectionPlansResponse list_buyer_protection_plans()
Your protection plans (bought at checkout with `protection`): status, term, coverage, contract id, and any refund.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerProtectionPlansResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_registries

> crate::models::ListBuyerRegistriesResponse list_buyer_registries()
Your gift registries.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerRegistriesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_registry_gifts

> crate::models::ListBuyerRegistryGiftsResponse list_buyer_registry_gifts(id)
Your thank-you list: who bought what off the registry, and whether you have thanked them.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerRegistryGiftsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_registry_search

> crate::models::ListBuyerRegistrySearchResponse list_buyer_registry_search(q)
Find a registry by its name or the registrant’s name. Current and recent registries only.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**q** | Option<**String**> |  |  |

### Return type

**crate::models::ListBuyerRegistrySearchResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_rentals

> crate::models::ListBuyerRentalsResponse list_buyer_rentals()
Your rentals: dates, status (reserved, out, returned, claimed, closed, cancelled), the return label, and what happened to the deposit.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerRentalsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_size_memory_prompts

> crate::models::ListBuyerSizeMemoryPromptsResponse list_buyer_size_memory_prompts()
Delivered orders with a size that you haven’t said how they fit (the last 60 days).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerSizeMemoryPromptsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_size_memory_sizes

> crate::models::ListBuyerSizeMemorySizesResponse list_buyer_size_memory_sizes()
The sizes learned from what you bought and kept, by kind of item (shoes, tops, bottoms, dresses, outerwear) and department.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerSizeMemorySizesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_splits

> crate::models::BuyerResponse3 list_buyer_splits()
Purchases you split, with each share’s status.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_store_credit

> crate::models::ListBuyerStoreCreditResponse list_buyer_store_credit()
Your store credit at every store you hold some: balance and when the soonest part expires. It is spent automatically on that store’s items at checkout.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerStoreCreditResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_store_listings

> crate::models::ListBuyerStoreListingsResponse list_buyer_store_listings(slug, tag, category, sub, q, sort, f, limit, offset)
A store's live listings, filtered by tag, category, text and program chips (f: on_sale, discount_eligible, code_eligible, group_buy_active, rentable, wholesale_available…; all must hold), sorted; each card carries its program badges.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**slug** | **String** |  | [required] |
**tag** | Option<**String**> |  |  |
**category** | Option<**String**> |  |  |
**sub** | Option<**String**> |  |  |
**q** | Option<**String**> |  |  |
**sort** | Option<**String**> |  |  |
**f** | Option<**String**> |  |  |
**limit** | Option<**f32**> |  |  |
**offset** | Option<**f32**> |  |  |

### Return type

**crate::models::ListBuyerStoreListingsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_subscriptions

> crate::models::ListBuyerSubscriptionsResponse list_buyer_subscriptions()
Your subscribe & save standing orders.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerSubscriptionsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_together

> crate::models::ListBuyerTogetherResponse list_buyer_together()
Shop-together rooms you are in.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerTogetherResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_total_requests

> crate::models::ListBuyerTotalRequestsResponse list_buyer_total_requests()
Your combined-shipping total requests, newest per seller.

A seller answers a request by quoting one shipping figure for every item of theirs in your cart. `matchesCart: false` means the cart changed since, so the quote will not apply at checkout.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerTotalRequestsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_try_ons

> crate::models::ListBuyerTryOnsResponse list_buyer_try_ons()
Your AI try-ons: the rendered images (labelled AI-generated wherever shown).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerTryOnsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault

> crate::models::ListBuyerVaultResponse list_buyer_vault()
What you own in the Crossly vault: stored (authenticated, on a shelf), listed for sale, or on its way home — with the price to ship one home.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_holdings

> crate::models::ListBuyerVaultMarketHoldingsResponse list_buyer_vault_market_holdings()
Each unit you hold in the vault at its market price, with the mark’s quality (A or B reliable, C indicative, none), cost, P&L and where it stands (stored, listed, lent, pledged, at the grader); `meta` carries the totals and the units you have out on loan.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketHoldingsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_indexes

> crate::models::ListBuyerVaultMarketIndexesResponse list_buyer_vault_market_indexes()
Crossly indexes over vault book keys (category, brand, curated, composite, segment, and your own), each with its level now and change since the last daily close. Index levels are valued only from the book’s marks.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketIndexesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_instant_exit

> crate::models::ListBuyerVaultMarketInstantExitResponse list_buyer_vault_market_instant_exit()
Instant Exit quotes for what you hold, one per book key: the best resting bid (yours left out), its share of the mark, the bid levels, units held and which are free to sell, and why a key cannot be sold instantly. A quote, not an order.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketInstantExitResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_option_combos

> crate::models::ListBuyerVaultMarketOptionCombosResponse list_buyer_vault_market_option_combos()
Your options strategies (working by default) with their legs, net price per unit and fills. Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketOptionCombosResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_option_notices

> crate::models::ListBuyerVaultMarketOptionNoticesResponse list_buyer_vault_market_option_notices()
Your options notices: expiry warnings, auto-closes, exercises, assignments, expiries worthless and rolls. Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketOptionNoticesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_option_series

> crate::models::ListBuyerVaultMarketOptionSeriesResponse list_buyer_vault_market_option_series()
Fractional options series on Crossly prices (indexes, and tier A item keys with 90 days of reliable marks): underlying, status and eligibility. Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketOptionSeriesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_option_strategies

> crate::models::ListBuyerVaultMarketOptionStrategiesResponse list_buyer_vault_market_option_strategies()
The options strategies the picker builds (vertical, calendar, diagonal, straddle, strangle, butterfly, iron condor, collar) and what each does. Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketOptionStrategiesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_prediction_comments

> crate::models::ListBuyerVaultMarketPredictionCommentsResponse list_buyer_vault_market_prediction_comments()
A prediction market’s (or series’) discussion thread. Read only.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketPredictionCommentsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_prediction_markets

> crate::models::ListBuyerVaultMarketPredictionMarketsResponse list_buyer_vault_market_prediction_markets()
\"Will it hit?\" prediction markets on Crossly prices (filter by book key, index slug, kind, status, expiry or text): strike, expiry, best Yes bid and ask, last price and the probability (the market's own price, display only).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketPredictionMarketsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_prediction_positions

> crate::models::ListBuyerVaultMarketPredictionPositionsResponse list_buyer_vault_market_prediction_positions()
Your prediction positions (practice and live): side, contracts, cost, value at the last price, payout or refund once settled.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketPredictionPositionsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_share_auto_invest

> crate::models::ListBuyerVaultMarketShareAutoInvestResponse list_buyer_vault_market_share_auto_invest()
Your recurring Vault Shares auto-invest plans.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketShareAutoInvestResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_share_baskets

> crate::models::ListBuyerVaultMarketShareBasketsResponse list_buyer_vault_market_share_baskets()
Theme baskets: model portfolios of Vault Shares series you would own directly, never a fund.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketShareBasketsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_share_drops

> crate::models::ListBuyerVaultMarketShareDropsResponse list_buyer_vault_market_share_drops()
Upcoming and open Vault Shares drops: phase, countdown, allocation (first come, pro-rata or lottery), your Crossly One early-access time (never a better price).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketShareDropsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_share_gifts

> crate::models::ListBuyerVaultMarketShareGiftsResponse list_buyer_vault_market_share_gifts()
Vault Shares gifts you sent or were offered.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketShareGiftsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_share_series

> crate::models::ListBuyerVaultMarketShareSeriesResponse list_buyer_vault_market_share_series()
Vault Shares series: open offerings first, then trading. Terms, progress, last share price and implied item value, and your holding.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketShareSeriesResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_vault_market_watchlist

> crate::models::ListBuyerVaultMarketWatchlistResponse list_buyer_vault_market_watchlist()
The book keys you watch, with mark and its quality, 24 h and 7 d change, and the last 30 daily marks.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVaultMarketWatchlistResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_video_requests

> crate::models::ListBuyerVideoRequestsResponse list_buyer_video_requests()
Your video requests and their answers.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerVideoRequestsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wallet_perks

> crate::models::ListBuyerWalletPerksResponse list_buyer_wallet_perks()
The perks your wallets unlock: each Collection holders deal (a shop’s percent off for holders of a collection) and creator shop perk on a collection a linked wallet or your Crossly wallet holds, best first. Checkout applies the best one; perks never stack with each other.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerWalletPerksResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_drops

> crate::models::ListBuyerWholesaleDropsResponse list_buyer_wholesale_drops()
Upcoming and live trade drops open to you: drops sellers release only to their approved trade buyers or to a catalog audience. kind prebook = reserve quantity now with a deposit (depositBps) at checkout; the balance is invoiced when the seller releases the stock.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerWholesaleDropsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_freight_requests

> crate::models::BuyerResponse3 list_buyer_wholesale_freight_requests()
Your freight (LTL) quote requests to sellers, with the seller's figure in cents once quoted.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_order_sheets

> crate::models::BuyerResponse3 list_buyer_wholesale_order_sheets()
Your saved wholesale order sheets (one seller each), newest first.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_orders

> crate::models::BuyerResponse3 list_buyer_wholesale_orders()
Your past wholesale orders (trade-priced or on account), newest first — the starting point for reorder.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_prebooks

> crate::models::ListBuyerWholesalePrebooksResponse list_buyer_wholesale_prebooks()
Your pre-books: the drop, item, quantity, deposit paid, balance, status (awaiting_release, invoiced, paid, cancelled, failed) and the balance invoice once the seller released the stock.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerWholesalePrebooksResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_quotes

> crate::models::BuyerResponse3 list_buyer_wholesale_quotes()
Your requests for a quote (RFQ) to wholesale sellers. ?status=open|all|requested|answered|accepted|declined|withdrawn|expired. An answered or accepted quote past expiresAt reads expired.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_statement

> crate::models::BuyerResponse3 list_buyer_wholesale_statement()
Your open trade balances per seller in aging buckets (current, 1-30, 31-60, 61-90, 90+ days past due), with the invoices behind them.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wholesale_suppliers

> crate::models::BuyerResponse3 list_buyer_wholesale_suppliers()
The sellers you trade with: catalogs you can open, your terms (net days, credit limit, discount), customer groups, and what you owe each.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerResponse3**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wishlist_items

> crate::models::ListBuyerWishlistItemsResponse list_buyer_wishlist_items(id)
What is on one wishlist.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerWishlistItemsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wishlist_members

> crate::models::ListBuyerWishlistMembersResponse list_buyer_wishlist_members(id)
Co-editors of a shared wishlist.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::ListBuyerWishlistMembersResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## list_buyer_wishlists

> crate::models::ListBuyerWishlistsResponse list_buyer_wishlists()
Your wishlists.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::ListBuyerWishlistsResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_board

> crate::models::BuyerResponse update_buyer_board(id, update_buyer_board_request)
Rename a board, change its description, or make it public / private.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_buyer_board_request** | **UpdateBuyerBoardRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_board_layout

> crate::models::BuyerBoardResponse update_buyer_board_layout(id, update_buyer_board_layout_request)
Replace a board’s layout: items by platform listing id or slug, with x, y, w (0–1) and z. At most 40.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**update_buyer_board_layout_request** | **UpdateBuyerBoardLayoutRequest** |  | [required] |

### Return type

**crate::models::BuyerBoardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_collection_set_leaderboard

> crate::models::UpdateBuyerCollectionSetLeaderboardResponse update_buyer_collection_set_leaderboard(update_buyer_collection_set_leaderboard_request)
Show or hide yourself (by your public handle) on set leaderboards.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_buyer_collection_set_leaderboard_request** | **UpdateBuyerCollectionSetLeaderboardRequest** |  | [required] |

### Return type

**crate::models::UpdateBuyerCollectionSetLeaderboardResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_company

> crate::models::BuyerCompanyResponse update_buyer_company()
Rename the company or change its tax id / website (owner).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerCompanyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_company_address

> crate::models::BuyerCompanyResponse update_buyer_company_address()
Replace the shared address book (owner): addresses [{ id, label, name, line1, line2?, city, region, postalCode, country, phone?, isDefault? }], at most 20.

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::BuyerCompanyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_company_member

> crate::models::BuyerCompanyResponse update_buyer_company_member(id)
Change a member's role or approval limit (owner). The last owner stays an owner.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerCompanyResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_creation_review

> crate::models::UpdateBuyerCreationReviewResponse update_buyer_creation_review(format, id, update_buyer_creation_review_request)
Review a creation you bought (or change your review): 1-5 stars and an optional comment.

Only a buyer of it may review it (a bought copy, or a pack that held the card). One review per creation; a second call replaces it. The comment is moderated.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**format** | **String** | The creation format. | [required] |
**id** | **String** | The creation id (a card is <setId>.<slug>). | [required] |
**update_buyer_creation_review_request** | **UpdateBuyerCreationReviewRequest** |  | [required] |

### Return type

**crate::models::UpdateBuyerCreationReviewResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_feedback

> crate::models::BuyerResponse update_buyer_feedback(id, update_buyer_feedback_request)
Revise feedback you left, within 60 days.

Replaces the stars and comment; detailed ratings you omit stay as they were.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |
**update_buyer_feedback_request** | **UpdateBuyerFeedbackRequest** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_home

> crate::models::BuyerHomeResponse update_buyer_home(update_buyer_home_request)
Who may walk in (privacy), the lighting (theme), wallpaper/floor/mood decor and whether visitors see your vault wall values.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_buyer_home_request** | Option<**UpdateBuyerHomeRequest**> |  |  |

### Return type

**crate::models::BuyerHomeResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_home_builder

> crate::models::ListBuyerHomeBuildersResponse update_buyer_home_builder(update_buyer_home_builder_request)
Set your co-builders (friends only, at most 4).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_buyer_home_builder_request** | Option<**UpdateBuyerHomeBuilderRequest**> |  |  |

### Return type

**crate::models::ListBuyerHomeBuildersResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_home_layout

> crate::models::BuyerHomeResponse update_buyer_home_layout(update_buyer_home_layout_request)
Arrange your home: the whole layout, checked against what you own.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_buyer_home_layout_request** | Option<**UpdateBuyerHomeLayoutRequest**> |  |  |

### Return type

**crate::models::BuyerHomeResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_home_pet_active

> crate::models::UpdateBuyerHomePetActiveResponse update_buyer_home_pet_active(update_buyer_home_pet_active_request)
Walk one of your pets with you in the world, or none (kind: null). Only a pet you have earned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_buyer_home_pet_active_request** | Option<**UpdateBuyerHomePetActiveRequest**> |  |  |

### Return type

**crate::models::UpdateBuyerHomePetActiveResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_hunt

> crate::models::BuyerResponse update_buyer_hunt(id)
Pause, resume or stop a hunt.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_payment_method_default

> crate::models::UpdateBuyerPaymentMethodDefaultResponse update_buyer_payment_method_default(id)
Make one of your saved cards the default.

The default is the card express checkout offers first. Only your own saved card: any other id is a 404.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::UpdateBuyerPaymentMethodDefaultResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_purchase_story

> crate::models::BuyerResponse update_buyer_purchase_story(id)
Write your owner story (280 characters); it travels with the item if you resell it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_registry

> crate::models::BuyerRegistryResponse update_buyer_registry(id, create_buyer_registry_request)
Edit a registry: title, kind, date, message, ship-to address.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**create_buyer_registry_request** | Option<**CreateBuyerRegistryRequest**> |  |  |

### Return type

**crate::models::BuyerRegistryResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_registry_item

> crate::models::UpdateBuyerRegistryItemResponse update_buyer_registry_item(id, platform_listing_id, update_buyer_registry_item_request)
How many of an item you want (1–50).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**platform_listing_id** | **String** |  | [required] |
**update_buyer_registry_item_request** | **UpdateBuyerRegistryItemRequest** |  | [required] |

### Return type

**crate::models::UpdateBuyerRegistryItemResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_subscription

> crate::models::BuyerResponse update_buyer_subscription(id)
Pause, resume, skip the next delivery, change the interval, or cancel.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_wholesale_cart_po

> crate::models::UpdateBuyerWholesaleCartPoResponse update_buyer_wholesale_cart_po()
Set the PO reference for one seller's group of your cart: { sellerUserId, poReference } (empty clears it).

### Parameters

This endpoint does not need any parameter.

### Return type

**crate::models::UpdateBuyerWholesaleCartPoResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_wholesale_order_sheet

> crate::models::BuyerWholesaleOrderSheetResponse update_buyer_wholesale_order_sheet(id)
Rename an order sheet, change its PO reference or note, or replace its lines.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

**crate::models::BuyerWholesaleOrderSheetResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


## update_buyer_wishlist

> crate::models::UpdateBuyerWishlistResponse update_buyer_wishlist(id, update_buyer_wishlist_request)
Rename a wishlist, or make it public / private.

A public list can be opened by anyone holding its share link; making it private again stops that link working.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | The id. | [required] |
**update_buyer_wishlist_request** | **UpdateBuyerWishlistRequest** |  | [required] |

### Return type

**crate::models::UpdateBuyerWishlistResponse**

### Authorization

[BuyerOAuth](../README.md#BuyerOAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

