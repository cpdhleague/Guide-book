---
# ===========================================================================
# CPDH.GUIDE — ARTICLE TEMPLATE
# ===========================================================================
# HOW TO USE THIS FILE:
#   1. Copy this file into the _posts/ folder
#   2. Rename it: YYYY-MM-DD-short-title-slug.md
#      Example: 2026-06-10-deckbuilding-fundamentals.md
#   3. Fill in every field below (read the notes carefully)
#   4. Write your article content below the closing ---
#   5. Push to GitHub — the site rebuilds in 1-3 minutes
#
# YAML RULES (important):
#   - true/false values must NOT be in quotes
#   - Text values SHOULD be in quotes
#   - Indentation uses SPACES not tabs
#   - Lines starting with # are comments — Jekyll ignores them
# ===========================================================================

title: "Politics in Pauper EDH"

date: 2026-12-15

layout: splash
classes: wide

creator: guide

author: patrik

categories:
  - Game Guides

front_page: true

hidden: false

archive_only: false

gnews: false


# ===========================================================================
# SECTION 3: IMAGES
# ===========================================================================
# Three image fields serve different purposes. Ideally all three use the
# same well-composed 16:9 image. Use /assets/images/ for local files.
# File naming: lowercase, hyphens not spaces (my-image.jpg not My Image.jpg)

# IMAGE (top-level)
# Controls: Discord link previews, Reddit thumbnails, social sharing cards,
#           and the <og:image> meta tag that all social platforms read.
# This is the image people see when a link to this article is shared.
image: /assets/images/YOUR-IMAGE.jpg

header:
  # OVERLAY IMAGE
  # The large banner displayed at the top of the article page itself.
  # Should be wide and high resolution (1200px+ wide recommended).
  # For most guide articles use the standard banner: class-of-26-header.png
  overlay_image: /assets/images/class-of-26-header.png
  overlay_filter: 0.5    # Darkness of the overlay (0.0 = none, 1.0 = black)

  # TEASER
  # The thumbnail shown on the homepage cards and /articles/ listing grid.
  # Should be 16:9 ratio. Usually the same as the top-level image: above.
  teaser: /assets/images/YOUR-IMAGE.jpg

# NOTE: For PDHpod articles, the image is always pdhpod.png (set automatically).
# For Jalapenos articles, the YouTube thumbnail is downloaded automatically.
# For guide articles, upload your image to assets/images/ and reference it here.


# ===========================================================================
# SECTION 4: EXCERPT
# ===========================================================================
# A short 1-2 sentence summary of the article.
# Appears on: homepage cards, /articles/ listing, RSS feeds, social previews,
#             Google News description field, Discord embeds.
#
# Rules:
#   - No markdown formatting (no **bold**, no [links], no #headers)
#   - No double quotes inside the excerpt (use single quotes if needed)
#   - Keep it under 160 characters for best results in feeds
#   - Write it as a standalone sentence — it appears without context
#
# REQUIRED if gnews: true — Google News and RSS feeds look broken without it.
# REQUIRED if front_page: true — homepage cards show this text.
# ---------------------------------------------------------------------------
excerpt: ""  # Required for GNews — fill this in before publishing to Google News


# ===========================================================================
# SECTION 5: REDDIT POSTING
# ===========================================================================
# Controls whether and how this article is posted to Reddit.
# Reddit posting only happens for articles where gnews: true AND
# reddit_text is present and non-empty.
#
# HOW IT WORKS:
#   - reddit_text present and filled → posts to r/pauperEDH and
#     r/competitivepauperedh as a link post, then adds this text as
#     a comment on that post to start discussion
#   - reddit_text absent OR empty → article is NOT posted to Reddit
#
# This is the complete on/off switch for Reddit. Remove the field entirely
# or leave it blank to prevent Reddit posting, no other changes needed.
#
# TEMPLATES by creator (copy and customise):
#
#   PDHpod episodes:
#     "🎧 New episode of the PDH Pod is live! Drop your thoughts
#      below — questions for the hosts? Tag u/alkadron!"
#
#   Jalapenos videos:
#     "🌶️ The Jalapenos dropped a new video! What do you think?
#      Any questions for the crew? Tag u/JalapenoPaupersMTG!"
#
#   Guide articles — write something specific to THIS article:
#     "We've been thinking about X a lot lately. What's your take?"
#     "This challenges the conventional wisdom on Y — agree or disagree?"
#     "Would love to hear what commanders you think belong in this tier."
#
# Note: For PDHpod and Jalapenos, the template text is applied automatically
# by the GitHub Action. You only need to fill this in for guide articles.
# ---------------------------------------------------------------------------
# reddit_text: ""  # Uncomment and fill in to enable Reddit posting

---
## Politics in Pauper EDH

A multiplayer format like Pauper EDH has an inherent social component not found in 1 v 1 formats. In Pauper EDH games, you're often on a team with some of your opponents while also trying to beat them. Navigating this social component requires fulfilling two criteria for maximum success: using politics to improve your chances of winning while maintaining a friendly atmosphere at the table. 

As I’ve developed my competitive mindset, my rule of thumb is that I make my plays and politics with the intent of influencing the outcome of the game in my favor. As I cannot change the past, I focus on influencing the future. Being hung up on vengeance is not optimal and does not create a friendly atmosphere.

Additionally,what I’ve noticed is that what makes playing Pauper EDH fun and enjoyable for me and others is the ability to make choices and see what the consequences are. In one word, agency might be the most important factor to determine whether a game is fun or not. Let’s look at some different kinds of politics in light of influencing the future and preserving agency.

<b>Observations</b><br>
Social interactions to influence the game can be as innocent as pointing out “Player A has two cards of their three-card combo”. Even players who don’t think of themselves as doing politics probably do this every now and then. Observations can be a great tool to help your fellow players notice when a problem is about to arise, as long as you respect your fellow player’s agency to disregard what you have to say.

<b>Explanations</b><br>
Proactively explaining parts of your own plans can grant your opponents additional agency. “If you attack me I will use my Seal of Doom to remove your creature” looks to the future and adds to your opponent’s agency as long as you don’t complain when they decide to attack you anyways. “I’m only attacking you because you have no blockers” is another statement that lets your opponent know you don’t see them as the biggest threat, just the easiest opportunity.

<b>Questions</b><br>
Checking in with your opponents to see what their perspective on the game state is can be helpful. “Are you also concerned that Player A got to draw 8 cards?” or “Will you let me hit you with a 1/1 so that I can become the Monarch?” can give you useful information. Of course, your opponent has every right to either say no, or decline to answer. 

<b>Deals</b><br>
This is territory that gets a lot trickier. In my experience, the further a deal goes into the future, the more likely it is for someone to feel bad in hindsight about the deal. There is also room for semantics to give an advantage to one player or another when complications occur. 

<i>Player B says to Player A: “If you remove Player C’s blocker, I will attack him.” Player A uses removal, but Player C counterspells it. Player B’s optimal attack is against Player A now, since they no longer have removal.</i>

Should Player B attack Player A then? The intent of the deal was for me to cooperate with Player A, not to betray them. Of course, if a lawyer was part of making that deal they would have added the clause “in case my removal is counterspelled, you are not allowed to attack me”. When it comes to complications in deals, I always prioritize intent and fun at the table over winning. In the example above, I would simply not attack anyone and take the benefit of Player A and C both being down a card.

There are of course many kinds of deals that can be made, and a deal that makes sense under some circumstances might not be helpful at all under other circumstances. My advice is to always keep your and your opponents’ agency in mind while making deals (or rejecting them). Getting to make your own decisions and seeing what the outcomes are is how we learn and improve as players of Pauper EDH.
