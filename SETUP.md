# Campaign Setup Guide

## Prerequisites

1. **Clay account** — enrichment and prospect management
2. **HeyReach account** — LinkedIn outreach automation
3. **LinkedIn Sales Navigator** — for finding and connecting with prospects
4. **Hunter.io** — for finding professional emails
5. **Calendly** — for booking discovery calls
6. **GitHub account** — for tracking Devpool integrations

## Step 1: Clone and Set Up This Repo

```bash
git clone https://github.com/sungdark/pilot-partner-outreach-campaign
cd pilot-partner-outreach-campaign
```

## Step 2: Set Up Calendly

1. Create a Calendly account at [Calendly.com](https://calendly.com)
2. Set up a 15-minute "Discovery Call" event type
3. Add intake questions:
   - "What's your project name?"
   - "What's your GitHub org URL?"
   - "What's your biggest dev bottleneck right now?"
4. Copy your Calendly link and replace `[INSERT CALENDLY LINK]` in README.md and copy templates

## Step 3: Clay Enrichment

**Note: Credits reset on April 1st. Do this step after April 1st.**

1. Go to [Clay.com](https://clay.com)
2. Create new table: "Devpool Pilot Partners"
3. Import prospects from `prospects.csv`
4. Add these enrichment integrations:
   - **Clearbit** — company funding, revenue, employee count
   - **LinkedIn Sales Navigator** — person title, company, connection depth
   - **Hunter.io** — professional email for founders
   - **Twitter/X** — last tweet, follower count, engagement rate
5. Create segments:
   - Tier 1: $50M+ funding
   - Tier 2: $10M–$50M funding
   - Tier 3: Revenue/self-sustaining
6. Export enriched list to CSV

## Step 4: HeyReach Campaign Setup

1. Go to [HeyReach.io](https://heyreach.io)
2. Create new campaign: "Devpool Pilot Partner Outreach"
3. Import enriched prospect list
4. Set up sequences (see table below)

### Sequence Configuration

| Step | Type | Delay | Template |
|------|------|-------|----------|
| 1 | LinkedIn Connection Request | Day 0 | Use LinkedIn note from README.md |
| 2 | LinkedIn Message | Day 3 | Use DM template from README.md |
| 3 | Email | Day 5 | Use cold email from README.md |
| 4 | LinkedIn Follow-up | Day 10 | Follow-up message |
| 5 | Email #2 | Day 14 | Final follow-up |

### Daily Limits
- Connection requests: 50/day max
- Messages: 30/day max
- Emails: 50/day max

## Step 5: GitHub Outreach Prep

1. Star these orgs' top repos:
   - vercel, vuejs, sveltejs, prisma, hasura, supabase, planetscale
   - raycast, linear, shadcn-ui, calcom, inngest, dubinc, resend
   
2. Watch their repos for activity (optional)

3. Identify good first PR opportunities

## Step 6: Launch Checklist

- [ ] Calendly set up with intake form
- [ ] Clay table enriched and segmented
- [ ] HeyReach campaign configured with all sequences
- [ ] LinkedIn Sales Navigator active
- [ ] Email sending domain warmed up
- [ ] This README updated with actual Calendly/Clay/HeyReach links
- [ ] First batch of 50 prospects loaded into HeyReach
- [ ] Daily follow-up time blocked in calendar (20 min/day)

## Step 7: Daily Operations

### Every Morning (10 min)
1. Check HeyReach for new acceptances
2. Send any pending follow-ups
3. Review response rate metrics

### Every Week
1. Review campaign analytics
2. A/B test subject lines and copy
3. Add new prospects from Clay enrichment
4. Update prospect status in CSV

## Tracking Metrics

Track these weekly:
- Connection requests sent / accepted
- Messages delivered / replied
- Emails opened / clicked
- Discovery calls booked
- Pilot agreements signed

## Support

- Devpool Directory: https://devpool.directory
- Ubiquity OS: https://ubiquity.os
- Campaign owner: [INSERT NAME]
