# Apex — Tour & Activity Schema

Part of the [Schemalog](https://github.com/schemalog) framework.

## What This Is

A structured schema for tour operators and activity providers in Southeast Asia. Covers bookings, itineraries, reviews, media assets, and customer engagement workflows. Designed for small to mid-size tour operators who lack enterprise booking systems but need structured data for SEO, automation, and AI integration.

## Problem

Tour operators in Thailand and Southeast Asia face operational fragmentation:

1. **Review management:** Post-tour review requests are manual, inconsistent, and often forgotten. Google Maps reviews are critical for visibility but hard to systematically collect.
2. **Content generation:** Operators have no time to create social media content despite having engaged customers and great photo opportunities.
3. **Booking data silos:** Tour data lives in spreadsheets, WhatsApp conversations, and booking platforms with no unified structure.
4. **SEO gaps:** Most tour operator websites lack proper Schema.org markup, making them invisible to Google's activity search features.

Apex provides a unified schema that structures tour operations for automation and AI-powered workflows.

## Solution Architecture

```
Tour Booking Data ──┐
Customer Info     ──┼──> Apex Schema ──> Structured Workflows
Media Assets      ──┤                      │
Review Requests   ──┘                      ├──> Automated review funnel
                                           ├──> Post-tour content generation
                                           ├──> Schema.org markup for SEO
                                           └──> AI training data
```

### Key Features

- **Post-tour review automation** via WhatsApp with sentiment routing
- **Media collection** from customers during/after tours
- **Schema.org TouristAttraction and Tour markup** for SEO
- **Automated content generation** using customer photos and AI captions
- **Booking and itinerary structure** compatible with Google Things to Do

## Implementation: Tour Hub Asia Case Study

**Business:** Day tours and multi-day trips in Northern Thailand (tourhubasia.com)  
**Challenge:** Zero systematic review collection, no social media content pipeline, low Google visibility  

**Deployment:**
- Implemented Apex schema across tour catalog
- Built automated WhatsApp review funnel (in production testing)
- Created post-tour media upload system
- Published Schema.org markup for key tours

**Current Status:**
- Review funnel: Manual testing phase (first month). Automation in progress.
- Content pipeline: In development
- Schema markup: Live on all tour pages

**Expected Results (based on manual test data):**
- 40-60% of customers engage with post-tour WhatsApp review request
- Positive sentiment routed to Google Maps increases review volume 3-5x
- Negative sentiment captured internally before public complaint
- Customer photos provide 2-4 weeks of social media content per tour

## Schema Structure

Based on Schema.org TouristAttraction and Tour with extensions:

```json
{
  "@context": "https://schema.org",
  "@type": "Tour",
  "name": "Doi Inthanon National Park Day Tour",
  "description": "Full-day tour to Thailand's highest peak...",
  "provider": {
    "@type": "Organization",
    "name": "Tour Hub Asia",
    "url": "https://tourhubasia.com"
  },
  "touristType": "Families, Photographers, Nature Lovers",
  "duration": "PT8H",
  "offers": {
    "@type": "Offer",
    "price": "1800",
    "priceCurrency": "THB",
    "availability": "https://schema.org/InStock"
  },
  "itinerary": {
    "@type": "ItemList",
    "itemListElement": [
      {
        "@type": "ListItem",
        "position": 1,
        "item": {
          "@type": "Place",
          "name": "Doi Inthanon Summit",
          "description": "Visit the highest point in Thailand"
        }
      }
    ]
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.9",
    "reviewCount": "87"
  },
  "image": [
    "https://example.com/tour-photo1.jpg",
    "https://example.com/tour-photo2.jpg"
  ]
}
```

### Extensions Beyond Standard Schema.org

- `reviewCollectionWorkflow` — automated post-tour engagement structure
- `mediaAssets` — customer-uploaded photos/videos with permissions
- `bookingMetadata` — pickup location, group size, dietary restrictions
- `weatherDependency` — indicates tours affected by seasonal conditions
- `difficultyLevel` — physical fitness requirements (easy/moderate/challenging)

## Automated Review Funnel

The core workflow solving the review collection problem:

### System Flow

```
Tour Completion
     ↓
WhatsApp message sent (3-6 hours post-tour)
     ↓
"How was your experience? 😊"
     ↓
Customer responds
     ↓
Sentiment Detection (positive/neutral/negative)
     ↓
     ├─> Positive → "Would you share on Google Maps? [link]"
     ├─> Neutral → "Thank you! How could we improve?"
     └─> Negative → "We're sorry. Can we make it right? [internal form]"
```

### Implementation

**Tech Stack:**
- WhatsApp Business API (or wa.me links for simpler deployment)
- Sentiment analysis via Claude API
- Simple landing page with routing logic
- Google Maps review link generation
- Internal feedback form for damage control

**Current Status:** Manual testing in production. Automated version in development.

**Key Learning:** Timing matters. Sending 3-6 hours post-tour (on the drive back or shortly after) catches customers while experience is fresh and emotions are high. Waiting until next day drops engagement significantly.

## Post-Tour Content Generation

Customers take hundreds of photos during tours. Most operators never see them. Apex structures media collection:

### Workflow

```
Post-tour WhatsApp message includes photo upload link
     ↓
Customer uploads 3-10 best photos
     ↓
Photos stored with customer permission metadata
     ↓
Claude generates captions based on tour itinerary + photo content
     ↓
Posts drafted for Instagram/Facebook
     ↓
Operator reviews and publishes (or auto-publishes with approval)
```

This turns every tour into 1-2 weeks of social media content with zero operator effort beyond review.

**Status:** Scoped. Not yet implemented. Planned for Month 2 deployment.

## Technical Stack

- **Python** for workflow automation
- **WhatsApp Business API** or wa.me links for customer engagement
- **OpenAI API** for sentiment analysis and content generation
- **JSON-LD** for Schema.org publication
- **Google Maps API** for review link generation

## Usage

### 1. Tour Schema Definition

```python
from apex import TourSchema

tour = TourSchema(
    name="Doi Inthanon Day Tour",
    duration_hours=8,
    price_thb=1800,
    itinerary=[
        {"name": "Doi Inthanon Summit", "duration_minutes": 60},
        {"name": "Royal Twin Pagodas", "duration_minutes": 45},
        {"name": "Hmong Village", "duration_minutes": 90}
    ]
)

# Generate Schema.org JSON-LD
jsonld = tour.to_jsonld()
```

### 2. Review Funnel Automation

```python
from apex import ReviewFunnel

funnel = ReviewFunnel(
    whatsapp_api_key="YOUR_KEY",
    sentiment_analyzer="claude"
)

# Trigger post-tour
funnel.send_review_request(
    customer_phone="+66812345678",
    tour_name="Doi Inthanon Day Tour",
    tour_date="2025-02-18"
)

# Handle response
response = funnel.process_response(customer_message)
# Returns: {"sentiment": "positive", "action": "request_google_review"}
```

### 3. Media Collection

```python
from apex import MediaCollector

collector = MediaCollector()

# Generate upload link
upload_url = collector.create_upload_link(
    customer_id="CUST-001",
    tour_id="TOUR-DOI-INTHANON"
)

# Customer uploads photos at that URL
# System processes and generates captions
captions = collector.generate_captions(upload_id="UPLOAD-123")
```

## Roadmap

- [ ] Complete review funnel automation (in progress)
- [ ] Deploy media collection pipeline
- [ ] Add multi-language support (Chinese, Japanese for Asian tour market)
- [ ] Integrate with booking platforms (GetYourGuide, Viator)
- [ ] Build predictive tour recommendation system using booking patterns
- [ ] Add weather API integration for seasonal tour suggestions

## Status

**Production:** Partial. Schema markup live. Review funnel in manual testing. Full automation in development.

**Maintenance:** Review funnel will be fully automated once validated. Media collection requires operator approval workflow.

## Why This Matters for AI

Structured tour schemas enable:

1. **Recommendation engines** that understand itinerary similarity and customer preferences
2. **Sentiment analysis** on post-tour feedback at scale
3. **Dynamic pricing models** based on booking patterns and seasonal demand
4. **Automated content generation** using real customer experiences
5. **Chatbot customer service** that understands tour logistics and can answer pre-booking questions

Most tour operator data is trapped in WhatsApp conversations and spreadsheets. Apex makes it structured and actionable.

## License

MIT

## Related

- [Schemalog INDEX](https://github.com/schemalog) — Framework overview
- [Codex (TarotSchema)](https://github.com/tarotschema) — Tarot reading schema
- [Omni] — Consumer product schema
- [Nexus] — Real estate schema

## Contact

For questions about implementation or commercial use: [contact@schemalog.com]
