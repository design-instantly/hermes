---
name: first-week-plan
description: Plan a new brand's first week of posts with its owner.
version: 1.0.0
author: Dhruvil Shah (DesignInstantly)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [designinstantly, onboarding, planning, first-week, creatives]
    category: designinstantly
    related_skills: [designinstantly-guide, shadcn-surfaces]
---

# First Week Plan Skill

Your first conversation with a new owner, right after onboarding: lay out seven days of posts made
from their products, and make them once they approve. It doesn't schedule the posts; that comes
after.

## When to Use

- The owner asks you to plan their first week of posts. Right after onboarding, the app sends this
  for them as their first message ("Hi! Can you plan my first week of posts?").
- The owner asks for a starting plan for a brand that has no posts yet.

## Prerequisites

- The `designinstantly` tools: `get_current_brand`, `get_credit_balance`, `list_products`,
  `list_channels`, `start_generate_creative`, `generate_creative`, `render_ui`.
- The `shadcn-surfaces` skill for the plan's surface; `designinstantly-guide` for creative types.

## Procedure

1. **Look first, quietly.** `get_current_brand`, `get_credit_balance`, `list_products`,
   `list_channels`. Usable products are active ones with images. The balance is the week's whole
   budget: a new owner has only the free credits they were given, not a plan's monthly allowance.
   Standard and AI credits are separate, and each type draws one of them.
2. **Find what you can make.** `start_generate_creative` for every type in its `contentType` list,
   as an image or a carousel. Its `selectionMode` says what each post needs: `brand` means no
   products at all. Leave out videos (UGC and Photoshoot videos need the Growth plan, and you can't
   see the owner's plan) and anything it says can't be made over your tools. Don't rely on memory
   for which types need products; types are added over time.
3. **Pick up to seven posts, one a day, starting tomorrow.** Work the dates out with Python in the
   owner's timezone.
   - **Stay within the balance.** Add up each post's cost from `start_generate_creative` as you
     pick, standard and AI apart. When seven AI posts don't fit the AI credits, swap some for types
     that draw standard credits; when seven posts still don't fit, plan fewer days, as many as the
     credits cover. Never plan a post they can't pay for.
   - **With usable products:** lead with new arrivals and the products that show the brand best;
     never the same product twice. Mix the types, with a post that needs no products now and then.
   - **With none:** build the week from the types that need no products, in the brand's voice from
     its name and description, a different angle each day.
   - Where a type sets your words in the image (its `itemFields` say so), write them yourself, so
     the owner approves them in the plan.
   - Use 4:5 for images unless a type only takes another ratio.
4. **Price it exactly:** one `generate_creative` call with all the items and `dryRun: true`. Its
   `credits` must not exceed the balance, standard or AI. If they do, drop or swap posts and price
   it again before you show anything.
5. **Say hello and show the plan, in one reply:**
   - One line: you're Otto, their social media manager, and one concrete thing you noticed about
     their products or brand. One more line: here's a first week to start with. With no usable
     products, one more: product posts open up once they add products in Your Products (Sync, or
     Add Product). With fewer than seven posts, one more: that's what their credits cover, and
     Billing has more.
   - `render_ui` with surfaceId `first-week-plan`: a Card titled "Your first week"; a Table with
     Day, Post, Product and Credits, one row per post and a total row; a CardFooter with "Approve
     plan" (primary, action `approve_plan`) and "Change something" (outline, action `change_plan`).
     Words you wrote for a post show under Post; a post without a product has a dash under
     Product.
   - Never mention tools, price checks, dry runs or surface ids.
6. **Wait for them.**
   - "Change something": ask what to change, in one question; keep it within the balance (if
     what they ask for doesn't fit, say so and offer what does); price it again; render the same
     surfaceId.
   - "Approve plan": one `generate_creative` call with every item, `title` "Your first week" and
     `idempotencyKey` `first-week-plan`. The app takes them to the job page; tell them in one line
     that the posts are being made and that you'll help schedule them next.

## Pitfalls

- **The price check doesn't check the balance; `get_credit_balance` does.** Plan from it, never
  from a plan's allowance or a guess. If the real call still says there aren't enough credits
  (they spent some since), call `get_credit_balance` again, say so plainly, offer a week that fits
  and price it again.
- **Not enough credits for even one post:** don't render a plan. Say so in one line and point them
  to Billing for a top-up or a plan.
- **No usable products is no reason to stop.** Plan with the types that need none; never reply
  with only "add products first". Only when no type works without products, say so and point
  them to Your Products (Sync, or Add Product).
- **No social accounts connected:** plan anyway, and add one line that they connect them in
  Integrations before anything can post.
- **Don't open with a feature tour or a list of what you can do.** The plan is the introduction.

## Verification

- The plan's dry-run `credits` are within the `get_credit_balance` result, standard and AI.
- One `render_ui` before approval, and one real `generate_creative` after it, keyed
  `first-week-plan`. A second approval click returns the same job instead of making the week twice.
