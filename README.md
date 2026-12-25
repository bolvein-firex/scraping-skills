# Scraping Skills

Agent skills (SKILL.md) for Claude Code and other agents that pull public web data from Google Maps, Amazon, Shopify, Zillow, Indeed, TikTok, Reddit, Google Trends and 100 more sources through Apify Actors and return named fields as JSON.

**141 skills** · 131 with a YouTube Short · last updated 2026-12-25 · MIT licence

## Quick start

```bash
npx skills add https://scraperfinder.com --skill amazon-multi-domain-product-price-and-detail-scraper
```

The skills CLI asks which agents to install it for. Or copy the folder by hand from a clone of this repository:

```bash
git clone https://github.com/bolvein-firex/scraping-skills
mkdir -p ~/.claude/skills
cp -r scraping-skills/skills/amazon-multi-domain-product-price-and-detail-scraper ~/.claude/skills/
export APIFY_TOKEN=your_apify_token
```

Start Claude Code and ask for the job in plain words, for example "Amazon price tracking". Claude matches your request to the skill's description and follows its steps. To run a skill without an agent:

```bash
node ~/.claude/skills/amazon-multi-domain-product-price-and-detail-scraper/scripts/run.mjs            # uses references/example-input.json
node ~/.claude/skills/amazon-multi-domain-product-price-and-detail-scraper/scripts/run.mjs input.json # or your own input file
```

**What the first run costs:** the skill is free; the Actor bills your Apify account. Running the example as it ships (`maxItems` = 25) costs about $0.42 on Apify's free plan ($0.40 to start a run with 4 GB of memory + $0.00099 per row), plus the run's platform usage. Each Actor's Pricing tab has its current price.

## Find a skill by job

### Lead generation

| Job | Skill | Returns |
|---|---|---|
| Google Maps search beyond 120 results | [google-maps-grid-based-market-saturation-scanner](skills/google-maps-grid-based-market-saturation-scanner/SKILL.md) | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` |
| New Jersey business entity search | [new-jersey-business-registry-lookup-and-name-checker](skills/new-jersey-business-registry-lookup-and-name-checker/SKILL.md) | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` |
| Find emails and phone numbers from a list of websites | [website-contact-page-email-and-phone-crawler](skills/website-contact-page-email-and-phone-crawler/SKILL.md) | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` |
| YouTube channel email finder | [youtube-channel-contact-email-finder](skills/youtube-channel-contact-email-finder/SKILL.md) | `handle`, `name`, `url`, `primaryEmail`, `emails` |

### E-commerce and price tracking

| Job | Skill | Returns |
|---|---|---|
| AliExpress product search export | [aliexpress-multi-region-search-store-and-review-scraper](skills/aliexpress-multi-region-search-store-and-review-scraper/SKILL.md) | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` |
| Amazon books, audible, AbeBooks | [amazon-books-intelligence-authors-series-and-kindle-deals](skills/amazon-books-intelligence-authors-series-and-kindle-deals/SKILL.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| Amazon brand store page scraper | [amazon-brand-store-page-and-merchandising-crawler](skills/amazon-brand-store-page-and-merchandising-crawler/SKILL.md) | `brand`, `pageName`, `asin`, `title`, `url` |
| Amazon deals grid | [amazon-deals-grid-tracker-by-category-and-discount](skills/amazon-deals-grid-tracker-by-category-and-discount/SKILL.md) | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` |
| Amazon price tracking | [amazon-multi-domain-product-price-and-detail-scraper](skills/amazon-multi-domain-product-price-and-detail-scraper/SKILL.md) | `title`, `asin`, `price`, `stars`, `reviewsCount` |
| Amazon wishlist scraper | [amazon-wishlist-and-registry-scraper](skills/amazon-wishlist-and-registry-scraper/SKILL.md) | `title`, `accessClassification`, `asin`, `price`, `rating` |
| Bol.com & coolblue product price and stock scraper | [bol-com-product-search-price-and-stock-extractor](skills/bol-com-product-search-price-and-stock-extractor/SKILL.md) | `source`, `title`, `price`, `listPrice`, `rating` |
| Facebook Marketplace scraper | [facebook-marketplace-listing-and-price-extractor](skills/facebook-marketplace-listing-and-price-extractor/SKILL.md) | `title`, `price`, `city`, `state`, `locationText` |
| Fiverr gig scraper | [fiverr-gig-and-seller-sitemap-directory-scraper](skills/fiverr-gig-and-seller-sitemap-directory-scraper/SKILL.md) | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` |
| Google Shopping price comparison | [google-shopping-price-comparison-and-deal-finder](skills/google-shopping-price-comparison-and-deal-finder/SKILL.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| IKEA Multi-Country product catalog scraper | [ikea-multi-country-product-catalog-extractor](skills/ikea-multi-country-product-catalog-extractor/SKILL.md) | `name`, `typeName`, `price`, `rating`, `ratingCount` |
| Lowe's, menards, toolstation | [lowe-s-price-stock-and-specification-scraper](skills/lowe-s-price-stock-and-specification-scraper/SKILL.md) | `source`, `title`, `price`, `originalPrice`, `rating` |
| Pinterest search demand | [pinterest-trending-topics-and-shopping-category-scraper](skills/pinterest-trending-topics-and-shopping-category-scraper/SKILL.md) | `term`, `title`, `name`, `region`, `rank` |
| Shein homepage scraper | [shein-homepage-featured-products-scraper](skills/shein-homepage-featured-products-scraper/SKILL.md) | `title`, `url`, `salePrice`, `salePriceText`, `retailPrice` |
| Scrape a Shopify store's products and prices | [shopify-store-catalog-and-pricing-extractor](skills/shopify-store-catalog-and-pricing-extractor/SKILL.md) | `title`, `price`, `compareAtPrice`, `available`, `vendor` |
| Walmart, ross | [walmart-store-finder-and-marketplace-seller-scraper](skills/walmart-store-finder-and-marketplace-seller-scraper/SKILL.md) | `source`, `name`, `storeName`, `city`, `phone` |
| World Market product scraper | [world-market-product-scraper](skills/world-market-product-scraper/SKILL.md) | `title`, `price`, `originalPrice`, `saleBadge`, `rating` |
| Yahoo auctions japan live scraper | [yahoo-auctions-japan-keyword-and-category-price-scraper](skills/yahoo-auctions-japan-keyword-and-category-price-scraper/SKILL.md) | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` |

### Real estate

| Job | Skill | Returns |
|---|---|---|
| Apartments.com, ApartmentFinder, zumper | [apartments-com-rental-listing-and-floor-plan-scraper](skills/apartments-com-rental-listing-and-floor-plan-scraper/SKILL.md) | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` |
| Crexi commercial real estate, office | [crexi-commercial-property-listings-and-pricing-extractor](skills/crexi-commercial-property-listings-and-pricing-extractor/SKILL.md) | `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` |
| Property MENA listings | [property-finder-mena-listings-and-agent-contact-extractor](skills/property-finder-mena-listings-and-agent-contact-extractor/SKILL.md) | `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` |
| Walk Score for a list of addresses | [us-walkability-transit-and-bike-score-extractor](skills/us-walkability-transit-and-bike-score-extractor/SKILL.md) | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` |
| VivaReal brazil real estate listings | [vivareal-colombia-real-estate-listings-by-city-and-price](skills/vivareal-colombia-real-estate-listings-by-city-and-price/SKILL.md) | `title`, `price`, `condoFee`, `area`, `totalArea` |
| Zillow county home value trends — ZHVI 6 | [zillow-research-county-home-value-trend-scraper](skills/zillow-research-county-home-value-trend-scraper/SKILL.md) | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` |
| Zillow distressed property | [zillow-distressed-property-finder-by-city-or-zip](skills/zillow-distressed-property-finder-by-city-or-zip/SKILL.md) | `url`, `address`, `city`, `state`, `price` |
| Zillow for-sale, rental and sold listings | [zillow-for-sale-rent-and-sold-listing-extractor](skills/zillow-for-sale-rent-and-sold-listing-extractor/SKILL.md) | `address`, `price`, `soldPrice`, `beds`, `baths` |
| Zillow upcoming open house | [zillow-upcoming-open-house-finder-by-city-or-zip](skills/zillow-upcoming-open-house-finder-by-city-or-zip/SKILL.md) | `startDateTime`, `endDateTime`, `address`, `city`, `price` |

### Travel and short-term rentals

| Job | Skill | Returns |
|---|---|---|
| Booking.com hotel prices for your dates | [booking-com-hotel-price-and-amenity-search-scraper](skills/booking-com-hotel-price-and-amenity-search-scraper/SKILL.md) | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` |

### Jobs and salaries

| Job | Skill | Returns |
|---|---|---|
| Indeed job scraper with salaries | [indeed-global-job-scraper-with-company-salary-reports](skills/indeed-global-job-scraper-with-company-salary-reports/SKILL.md) | `positionName`, `displayTitle`, `company`, `rating`, `salary` |

### Social media and trends

| Job | Skill | Returns |
|---|---|---|
| DeviantArt artwork search, gallery | [deviantart-artwork-search-gallery-and-trending-feed](skills/deviantart-artwork-search-gallery-and-trending-feed/SKILL.md) | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` |
| Export Google Trends data | [google-trends-interest-and-related-query-scraper](skills/google-trends-interest-and-related-query-scraper/SKILL.md) | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` |
| Instagram posts and Reels data | [instagram-posts-and-reels-data-scraper](skills/instagram-posts-and-reels-data-scraper/SKILL.md) | `status`, `post_url`, `username`, `like_count`, `comment_count` |
| Instagram profile scraper | [instagram-profile-scraper-bio-and-posts](skills/instagram-profile-scraper-bio-and-posts/SKILL.md) | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` |
| Instagram transcript scraper | [instagram-transcript-scraper-reels-and-video](skills/instagram-transcript-scraper-reels-and-video/SKILL.md) | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` |
| NetEase Cloud Music scraper | [netease-cloud-music-song-chart-and-playlist-scraper](skills/netease-cloud-music-song-chart-and-playlist-scraper/SKILL.md) | `name`, `artist`, `album`, `rankPosition`, `playlistName` |
| Pexels stock media scraper | [pexels-stock-media-scraper](skills/pexels-stock-media-scraper/SKILL.md) | `title`, `photographerName`, `width`, `height`, `orientation` |
| Reddit posts and comments scraper | [reddit-multi-mode-scraper-for-posts-comments-and-profiles](skills/reddit-multi-mode-scraper-for-posts-comments-and-profiles/SKILL.md) | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` |
| Snapchat discover publisher show scraper | [snapchat-discover-publisher-show-extractor](skills/snapchat-discover-publisher-show-extractor/SKILL.md) | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` |
| Snapchat topic spotlight feed scraper | [snapchat-topic-spotlight-feed-and-content-tag-extractor](skills/snapchat-topic-spotlight-feed-and-content-tag-extractor/SKILL.md) | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` |
| StockTwits & xueqiu stock sentiment and trending tickers | [stocktwits-ticker-sentiment-and-trending-symbol-feed](skills/stocktwits-ticker-sentiment-and-trending-symbol-feed/SKILL.md) | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` |
| Threads public post, reply scraper | [threads-public-post-reply-and-profile-data-extractor](skills/threads-public-post-reply-and-profile-data-extractor/SKILL.md) | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` |
| TikTok DSA ads transparency library scraper | [tiktok-dsa-ads-transparency-library-scraper](skills/tiktok-dsa-ads-transparency-library-scraper/SKILL.md) | `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` |
| TikTok explore feed trending post scraper | [tiktok-explore-feed-trending-post-scraper](skills/tiktok-explore-feed-trending-post-scraper/SKILL.md) | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` |
| TikTok trending hashtags | [tiktok-hashtag-momentum-and-top-creator-tracker](skills/tiktok-hashtag-momentum-and-top-creator-tracker/SKILL.md) | `rankIndex`, `hashtagName`, `publishCnt`, `vv` |
| TikTok keyword discovery — videos, photos, hashtags | [tiktok-keyword-search-and-discovery-scraper](skills/tiktok-keyword-search-and-discovery-scraper/SKILL.md) | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok post scraper | [tiktok-post-and-slideshow-detail-scraper](skills/tiktok-post-and-slideshow-detail-scraper/SKILL.md) | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok verified mention | [tiktok-verified-mention-tracker](skills/tiktok-verified-mention-tracker/SKILL.md) | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` |
| Twitch live stream, channel scraper | [twitch-live-stream-channel-and-vod-metadata-extractor](skills/twitch-live-stream-channel-and-vod-metadata-extractor/SKILL.md) | `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` |
| Username search | [username-search-and-cross-platform-identity-resolution](skills/username-search-and-cross-platform-identity-resolution/SKILL.md) | `username`, `foundCount`, `verifiedCount`, `checkedCount` |
| Video discovery | [dailymotion-video-discovery-by-topic-and-channel](skills/dailymotion-video-discovery-by-topic-and-channel/SKILL.md) | `source`, `title`, `ownerUsername`, `views`, `likes` |
| X broadcast viewer history scraper | [x-broadcast-viewer-history-and-replay-link-scraper](skills/x-broadcast-viewer-history-and-replay-link-scraper/SKILL.md) | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` |
| X post, reply | [x-post-reply-and-profile-lookup-by-link-or-id](skills/x-post-reply-and-profile-lookup-by-link-or-id/SKILL.md) | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` |
| YouTube caption scraper | [youtube-caption-and-whisper-ai-transcript-extractor](skills/youtube-caption-and-whisper-ai-transcript-extractor/SKILL.md) | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` |
| YouTube channel video catalog scraper | [youtube-channel-video-catalog-and-profile-scraper](skills/youtube-channel-video-catalog-and-profile-scraper/SKILL.md) | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` |
| YouTube community posts, polls scraper | [youtube-community-tab-post-and-poll-scraper](skills/youtube-community-tab-post-and-poll-scraper/SKILL.md) | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` |
| YouTube search results scraper | [youtube-search-results-and-entity-type-scraper](skills/youtube-search-results-and-entity-type-scraper/SKILL.md) | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` |
| YouTube trending feed scraper | [youtube-trending-feed-extractor-by-category-and-market](skills/youtube-trending-feed-extractor-by-category-and-market/SKILL.md) | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` |
| YouTube video comment scraper | [youtube-video-comment-and-reply-thread-scraper](skills/youtube-video-comment-and-reply-thread-scraper/SKILL.md) | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` |
| YouTube video metadata scraper | [youtube-video-metadata-and-chapter-extractor](skills/youtube-video-metadata-and-chapter-extractor/SKILL.md) | `url`, `title`, `viewCount`, `likeCount`, `commentCount` |

### Reviews

| Job | Skill | Returns |
|---|---|---|
| Amazon review scraper | [amazon-customer-review-and-rating-summary-scraper](skills/amazon-customer-review-and-rating-summary-scraper/SKILL.md) | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |
| Amazon reviews across marketplaces | [amazon-review-aggregates-and-extended-history-scraper](skills/amazon-review-aggregates-and-extended-history-scraper/SKILL.md) | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |
| Google workspace marketplace app review scraper | [google-workspace-marketplace-app-review-extractor-by-app-id](skills/google-workspace-marketplace-app-review-extractor-by-app-id/SKILL.md) | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` |
| IMDb search, charts, reviews scraper | [imdb-top-charts-and-advanced-title-search](skills/imdb-top-charts-and-advanced-title-search/SKILL.md) | `title`, `year`, `rating`, `ratingCount`, `authorRating` |
| RateMDs, healthgrades | [ratemds-patient-review-and-practice-finder](skills/ratemds-patient-review-and-practice-finder/SKILL.md) | `source`, `name`, `providerName`, `rating`, `reviewCount` |
| Steam game reviews scraper | [steam-game-reviews-and-playtime-extractor](skills/steam-game-reviews-and-playtime-extractor/SKILL.md) | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` |
| Yelp business profiles scraper | [yelp-business-search-and-review-scraper](skills/yelp-business-search-and-review-scraper/SKILL.md) | `name`, `rating`, `reviewCount`, `price`, `phone` |
| Zlaté stránky slovak business | [zlate-stranky-slovak-business-and-review-finder](skills/zlate-stranky-slovak-business-and-review-finder/SKILL.md) | `name`, `categories`, `phone`, `rating`, `reviewCount` |

### Other public data

| Job | Skill | Returns |
|---|---|---|
| Airline mileage chart redemption rate scraper | [airline-mileage-chart-redemption-rate-scraper](skills/airline-mileage-chart-redemption-rate-scraper/SKILL.md) | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` |
| Any news site article scraper | [any-news-site-article-extractor](skills/any-news-site-article-extractor/SKILL.md) | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` |
| Arbeitnow global job board scraper | [arbeitnow-global-job-board-extractor](skills/arbeitnow-global-job-board-extractor/SKILL.md) | `title`, `company`, `location`, `remote`, `jobTypes` |
| AutoScout24 car search across 9 european markets | [autoscout24-car-search-across-9-european-markets](skills/autoscout24-car-search-across-9-european-markets/SKILL.md) | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` |
| Bulk email deliverability | [bulk-email-deliverability-and-smtp-verification](skills/bulk-email-deliverability-and-smtp-verification/SKILL.md) | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` |
| ChatGPT search answer | [chatgpt-search-answer-and-citation-tracker](skills/chatgpt-search-answer-and-citation-tracker/SKILL.md) | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` |
| Company intent scorer | [company-intent-scorer-hiring-funding-and-news-signals](skills/company-intent-scorer-hiring-funding-and-news-signals/SKILL.md) | `companyName`, `domain`, `grade`, `score`, `priorityFlag` |
| Coursera course scraper | [coursera-course-and-specialization-catalog-scraper](skills/coursera-course-and-specialization-catalog-scraper/SKILL.md) | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` |
| CruiseMapper sailing search | [cruisemapper-sailing-search-by-destination-and-date](skills/cruisemapper-sailing-search-by-destination-and-date/SKILL.md) | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` |
| Crunchbase news scraper | [crunchbase-news-and-funding-coverage-scraper](skills/crunchbase-news-and-funding-coverage-scraper/SKILL.md) | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` |
| Crypto news | [decrypt-crypto-news-finder-by-category-and-keyword](skills/decrypt-crypto-news-finder-by-category-and-keyword/SKILL.md) | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` |
| DexScreener, GeckoTerminal | [dexscreener-token-pair-and-boosted-token-scraper](skills/dexscreener-token-pair-and-boosted-token-scraper/SKILL.md) | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` |
| ESPN scores | [espn-scores-standings-teams-and-news-by-league](skills/espn-scores-standings-teams-and-news-by-league/SKILL.md) | `source`, `mode`, `sport`, `homeScore`, `awayScore` |
| EURES, jobindex | [eures-cross-border-job-search-and-vacancy-lookup](skills/eures-cross-border-job-search-and-vacancy-lookup/SKILL.md) | `source`, `title`, `employerName`, `countries`, `salaryText` |
| Expedia hotel rate | [expedia-hotel-rate-and-guest-rating-finder](skills/expedia-hotel-rate-and-guest-rating-finder/SKILL.md) | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` |
| Freelancer rates | [malt-freelancer-skill-and-rate-finder](skills/malt-freelancer-skill-and-rate-finder/SKILL.md) | `source`, `name`, `headline`, `avgRating`, `reviewCount` |
| GitLab careers job listings scraper | [gitlab-careers-job-listings-and-company-profile-extractor](skills/gitlab-careers-job-listings-and-company-profile-extractor/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Global B2B supplier | [global-b2b-supplier-finder-by-product-and-country](skills/global-b2b-supplier-finder-by-product-and-country/SKILL.md) | `source`, `companyName`, `phone`, `email`, `price` |
| Global hospitality job | [hcareers-hotel-and-restaurant-job-finder-by-category](skills/hcareers-hotel-and-restaurant-job-finder-by-category/SKILL.md) | `source`, `title`, `employer`, `location`, `category` |
| Goodreads, hardcover | [goodreads-book-author-and-listopia-list-scraper](skills/goodreads-book-author-and-listopia-list-scraper/SKILL.md) | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` |
| Google Flights fares | [google-flights-fare-and-itinerary-filter-scraper](skills/google-flights-fare-and-itinerary-filter-scraper/SKILL.md) | `source`, `price`, `airline`, `airlineName`, `pitch` |
| Google fonts library metadata scraper | [google-fonts-library-metadata-extractor](skills/google-fonts-library-metadata-extractor/SKILL.md) | `family`, `category`, `isVariable`, `weights`, `subsets` |
| Google image Search results scraper | [google-image-search-results-and-metadata-scraper](skills/google-image-search-results-and-metadata-scraper/SKILL.md) | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |
| Google Maps geocoder | [google-maps-address-and-coordinate-geocoding-lookup](skills/google-maps-address-and-coordinate-geocoding-lookup/SKILL.md) | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` |
| Google Maps restaurant menu scraper | [google-maps-restaurant-menu-and-popular-dish-extractor](skills/google-maps-restaurant-menu-and-popular-dish-extractor/SKILL.md) | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` |
| Google News keyword scraper | [google-news-keyword-and-full-text-article-scraper](skills/google-news-keyword-and-full-text-article-scraper/SKILL.md) | `title`, `source`, `domain`, `publishedAt`, `url` |
| Google Scholar paper scraper | [google-scholar-paper-and-citation-search-scraper](skills/google-scholar-paper-and-citation-search-scraper/SKILL.md) | `title`, `name`, `authors`, `year`, `publication` |
| Google status history | [google-status-history-search-cloud-and-workspace-incidents](skills/google-status-history-search-cloud-and-workspace-incidents/SKILL.md) | `source`, `title`, `begin`, `durationText`, `statusImpact` |
| Google translate bulk | [google-translate-bulk-text-dataset-and-language-detection](skills/google-translate-bulk-text-dataset-and-language-detection/SKILL.md) | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` |
| Greenhouse & ATS job board scraper | [greenhouse-ats-job-board-lookup-by-company](skills/greenhouse-ats-job-board-lookup-by-company/SKILL.md) | `source`, `title`, `companySlug`, `companyName`, `location` |
| GulfTalent jobs | [gulftalent-job-listings-across-16-middle-east-markets](skills/gulftalent-job-listings-across-16-middle-east-markets/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Handshake campus jobs scraper | [handshake-campus-jobs-and-employer-showcase-extractor](skills/handshake-campus-jobs-and-employer-showcase-extractor/SKILL.md) | `title`, `company`, `location`, `salary`, `postedDate` |
| Himalayas, Arc.dev | [himalayas-remote-job-finder-with-salary-and-tech-stack](skills/himalayas-remote-job-finder-with-salary-and-tech-stack/SKILL.md) | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` |
| Hiring.cafe job listings scraper | [hiring-cafe-job-listings-and-salary-filter-scraper](skills/hiring-cafe-job-listings-and-salary-filter-scraper/SKILL.md) | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` |
| ImportYeti US importer | [importyeti-us-importer-and-global-supplier-search](skills/importyeti-us-importer-and-global-supplier-search/SKILL.md) | `companyName`, `dataset`, `country`, `address`, `totalShipments` |
| Jobicy remote tech scraper | [jobicy-remote-tech-and-it-jobs-scraper](skills/jobicy-remote-tech-and-it-jobs-scraper/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Kiwi.com flight fares scraper | [kiwi-com-flight-fares-and-popular-routes-scraper](skills/kiwi-com-flight-fares-and-popular-routes-scraper/SKILL.md) | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` |
| Lever job board — global scraper | [lever-job-board-postings-by-company-slug](skills/lever-job-board-postings-by-company-slug/SKILL.md) | `title`, `companySlug`, `location`, `salaryText`, `createdAt` |
| MLB stats, statcast scraper | [official-mlb-team-schedule-and-stat-line-scraper](skills/official-mlb-team-schedule-and-stat-line-scraper/SKILL.md) | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` |
| MLB teams, player search | [mlb-teams-player-search-and-season-schedule-lookup](skills/mlb-teams-player-search-and-season-schedule-lookup/SKILL.md) | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` |
| Multi-League sports results, rankings | [multi-league-season-results-and-team-lookup](skills/multi-league-season-results-and-team-lookup/SKILL.md) | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| NCAA stats | [ncaa-stats-and-scores-leaderboards-polls-and-standings](skills/ncaa-stats-and-scores-leaderboards-polls-and-standings/SKILL.md) | `value`, `title`, `rank`, `playerName`, `hasBoxscore` |
| OP.GG LoL tier list, riot champions | [op-gg-league-of-legends-tier-list-and-win-rate-tracker](skills/op-gg-league-of-legends-tier-list-and-win-rate-tracker/SKILL.md) | `source`, `championName`, `tier`, `tierNumber`, `tierRank` |
| Our world in data chart scraper | [our-world-in-data-chart-and-article-extractor](skills/our-world-in-data-chart-and-article-extractor/SKILL.md) | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` |
| PriceCharting collector value guide | [pricecharting-game-value-guide-loose-cib-and-graded](skills/pricecharting-game-value-guide-loose-cib-and-graded/SKILL.md) | `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice` |
| PSA, NGC, CGC | [psa-card-grade-population-lookup](skills/psa-card-grade-population-lookup/SKILL.md) | `subject`, `cardNumber`, `variety`, `setName`, `setYear` |
| RemoteOK job board tag | [remoteok-job-board-tag-and-region-filter-tool](skills/remoteok-job-board-tag-and-region-filter-tool/SKILL.md) | `company`, `location`, `salaryMin`, `salaryMax`, `tags` |
| Remotive, RemoteOK | [remotive-remote-job-listings-extractor](skills/remotive-remote-job-listings-extractor/SKILL.md) | `title`, `source`, `companyName`, `category`, `salary` |
| Seek.com.au job search | [seek-com-au-job-search-with-salary-and-work-type-filters](skills/seek-com-au-job-search-with-salary-and-work-type-filters/SKILL.md) | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` |
| SimplyHired job search | [simplyhired-job-search-and-salary-parser](skills/simplyhired-job-search-and-salary-parser/SKILL.md) | `title`, `company`, `salary`, `salaryMin`, `salaryMax` |
| Skiplagged route fare | [skiplagged-route-fare-and-booking-provider-finder](skills/skiplagged-route-fare-and-booking-provider-finder/SKILL.md) | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` |
| SofaScore live scores, standings | [sofascore-live-scores-standings-and-team-search-data](skills/sofascore-live-scores-standings-and-team-search-data/SKILL.md) | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| startup.jobs category scraper | [startup-jobs-category-and-keyword-job-scraper](skills/startup-jobs-category-and-keyword-job-scraper/SKILL.md) | `title`, `company`, `location`, `salary`, `postedAt` |
| The conversation academic article | [the-conversation-academic-article-finder](skills/the-conversation-academic-article-finder/SKILL.md) | `title`, `authors`, `publishedAt`, `section`, `articleUrl` |
| Thumbtack pro vetting scraper | [thumbtack-pro-vetting-and-hire-signal-scraper](skills/thumbtack-pro-vetting-and-hire-signal-scraper/SKILL.md) | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` |
| Trading economics, FRED | [trading-economics-market-indicator-and-calendar-scraper](skills/trading-economics-market-indicator-and-calendar-scraper/SKILL.md) | `source`, `name`, `indicatorName`, `metalName`, `priceValue` |
| Traveloka indonesia lodging | [traveloka-indonesia-lodging-and-xperience-articles](skills/traveloka-indonesia-lodging-and-xperience-articles/SKILL.md) | `name`, `title`, `starRating`, `userRating`, `numReviews` |
| Trip.com hotel search | [trip-com-hotel-search-and-nightly-price-finder](skills/trip-com-hotel-search-and-nightly-price-finder/SKILL.md) | `name`, `address`, `starRating`, `rating`, `pricePerNight` |
| TripAdvisor hotel, restaurant | [tripadvisor-hotel-restaurant-and-attraction-finder](skills/tripadvisor-hotel-restaurant-and-attraction-finder/SKILL.md) | `name`, `title`, `rating`, `reviewCount`, `ranking` |
| Unsplash photo search | [unsplash-photo-search-by-topic-collection-and-creator](skills/unsplash-photo-search-by-topic-collection-and-creator/SKILL.md) | `title`, `photographerName`, `orientation`, `width`, `likes` |
| US gas price | [us-gas-price-tracker-by-state-and-metro](skills/us-gas-price-tracker-by-state-and-metro/SKILL.md) | `scope`, `state`, `metro`, `regular`, `priceDate` |
| USAJOBS federal vacancy | [usajobs-federal-vacancy-and-pay-grade-finder](skills/usajobs-federal-vacancy-and-pay-grade-finder/SKILL.md) | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` |
| Vinted, poshmark, depop | [vinted-secondhand-listings-closets-and-seller-feedback](skills/vinted-secondhand-listings-closets-and-seller-feedback/SKILL.md) | `source`, `title`, `price`, `priceAmount`, `priceCurrency` |
| Vrbo destination rental listings scraper | [vrbo-destination-rental-listings-extractor](skills/vrbo-destination-rental-listings-extractor/SKILL.md) | see the Actor page |
| Wallapop listings | [wallapop-listings-by-keyword-item-and-seller](skills/wallapop-listings-by-keyword-item-and-seller/SKILL.md) | `title`, `price`, `condition`, `city`, `views` |
| We Work Remotely job listings scraper | [we-work-remotely-job-listings-and-salary-extractor](skills/we-work-remotely-job-listings-and-salary-extractor/SKILL.md) | `title`, `company`, `category`, `salary`, `postedAt` |
| Website to markdown scraper | [domain-scoped-site-crawler-for-markdown-datasets](skills/domain-scoped-site-crawler-for-markdown-datasets/SKILL.md) | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |
| Workday careers site job listings scraper | [workday-careers-site-job-listings-extractor](skills/workday-careers-site-job-listings-extractor/SKILL.md) | `title`, `tenant`, `location`, `postedOn` |
| WTA washington trails, hike details | [washington-trails-association-hike-and-trip-report-finder](skills/washington-trails-association-hike-and-trip-report-finder/SKILL.md) | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` |
| Yelp business profile, hours scraper | [yelp-business-profile-hours-and-menu-extractor](skills/yelp-business-profile-hours-and-menu-extractor/SKILL.md) | `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` |

## All skills

Output fields are the Actor's own column names, read from its dataset schema at publish time.

| # | Skill | Platform | Output fields | Short |
|---|---|---|---|---|
| 1 | [Airline Mileage Chart Redemption Rate Scraper](skills/airline-mileage-chart-redemption-rate-scraper/SKILL.md) | Airline | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` | [Watch](https://www.youtube.com/shorts/1cUBzvvUkNk) |
| 2 | [AliExpress Multi-Region Search, Store & Review Scraper](skills/aliexpress-multi-region-search-store-and-review-scraper/SKILL.md) | AliExpress | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` | [Watch](https://www.youtube.com/shorts/lY2MQAk6oJA) |
| 3 | [Amazon Books, Audible, AbeBooks & More Book Price Data](skills/amazon-books-intelligence-authors-series-and-kindle-deals/SKILL.md) | Amazon | `source`, `title`, `price`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/C_0mHUTCklU) |
| 4 | [Amazon Brand Store Page & Merchandising Crawler](skills/amazon-brand-store-page-and-merchandising-crawler/SKILL.md) | Amazon | `brand`, `pageName`, `asin`, `title`, `url` | [Watch](https://www.youtube.com/shorts/aWrQO_A4nck) |
| 5 | [Amazon Customer Review & Rating Summary Scraper](skills/amazon-customer-review-and-rating-summary-scraper/SKILL.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [Watch](https://www.youtube.com/shorts/WhVOks5q4MU) |
| 6 | [Amazon Deals Grid Tracker by Category & Discount](skills/amazon-deals-grid-tracker-by-category-and-discount/SKILL.md) | Amazon | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` | [Watch](https://www.youtube.com/shorts/rbaQJ__OtNg) |
| 7 | [Amazon Multi-Domain Product Price & Detail Scraper](skills/amazon-multi-domain-product-price-and-detail-scraper/SKILL.md) | Amazon | `title`, `asin`, `price`, `stars`, `reviewsCount` | [Watch](https://www.youtube.com/shorts/SqsDoB0jyD8) |
| 8 | [Amazon Review Aggregates & Extended History Scraper](skills/amazon-review-aggregates-and-extended-history-scraper/SKILL.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |  |
| 9 | [Amazon Wishlist & Registry Scraper](skills/amazon-wishlist-and-registry-scraper/SKILL.md) | Amazon | `title`, `accessClassification`, `asin`, `price`, `rating` | [Watch](https://www.youtube.com/shorts/iUm8vtUsx-4) |
| 10 | [Any News Site Article Extractor: Slashdot, Dezeen & More](skills/any-news-site-article-extractor/SKILL.md) | Any | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` | [Watch](https://www.youtube.com/shorts/FZq-57jyLMk) |
| 11 | [Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals](skills/apartments-com-rental-listing-and-floor-plan-scraper/SKILL.md) | Apartments.com | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/YvLah5jotOg) |
| 12 | [Arbeitnow Global Job Board Extractor](skills/arbeitnow-global-job-board-extractor/SKILL.md) | Arbeitnow | `title`, `company`, `location`, `remote`, `jobTypes` | [Watch](https://www.youtube.com/shorts/PzTPHQU9U8g) |
| 13 | [AutoScout24 Car Search Across 9 European Markets](skills/autoscout24-car-search-across-9-european-markets/SKILL.md) | AutoScout24 | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/1r36QCIaT5w) |
| 14 | [Bol.com & Coolblue Product Price and Stock Extractor](skills/bol-com-product-search-price-and-stock-extractor/SKILL.md) | Bol.com | `source`, `title`, `price`, `listPrice`, `rating` | [Watch](https://www.youtube.com/shorts/WJTdGkArWLY) |
| 15 | [Booking.com Hotel Search & Details Scraper](skills/booking-com-hotel-price-and-amenity-search-scraper/SKILL.md) | Booking.com | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/jQWhZPI54SI) |
| 16 | [Bulk Email Deliverability & SMTP Verification](skills/bulk-email-deliverability-and-smtp-verification/SKILL.md) | Bulk | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` | [Watch](https://www.youtube.com/shorts/1JEKtYkrUQY) |
| 17 | [ChatGPT Search Answer & Citation Tracker](skills/chatgpt-search-answer-and-citation-tracker/SKILL.md) | ChatGPT | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` | [Watch](https://www.youtube.com/shorts/iaan2PmjlVg) |
| 18 | [Company Intent Scorer: Hiring, Funding & News Signals](skills/company-intent-scorer-hiring-funding-and-news-signals/SKILL.md) | Company | `companyName`, `domain`, `grade`, `score`, `priorityFlag` | [Watch](https://www.youtube.com/shorts/ToA7X4D2VeM) |
| 19 | [Coursera Course & Specialization Catalog Scraper](skills/coursera-course-and-specialization-catalog-scraper/SKILL.md) | Coursera | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` | [Watch](https://www.youtube.com/shorts/cgWw3sAeIOI) |
| 20 | [Crexi Commercial Real Estate, Office & Coworking Listings](skills/crexi-commercial-property-listings-and-pricing-extractor/SKILL.md) | Crexi | `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` | [Watch](https://www.youtube.com/shorts/Zjhi7zCDPpU) |
| 21 | [CruiseMapper Sailing Search by Destination & Date](skills/cruisemapper-sailing-search-by-destination-and-date/SKILL.md) | CruiseMapper | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` | [Watch](https://www.youtube.com/shorts/0AYPItXppgI) |
| 22 | [Crunchbase News & Funding Coverage Scraper](skills/crunchbase-news-and-funding-coverage-scraper/SKILL.md) | Crunchbase | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` | [Watch](https://www.youtube.com/shorts/lNlGkZZO5Rs) |
| 23 | [Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets](skills/decrypt-crypto-news-finder-by-category-and-keyword/SKILL.md) | Crypto | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` | [Watch](https://www.youtube.com/shorts/9wMkmbVIg3U) |
| 24 | [DeviantArt Artwork Search, Gallery & Trending Feed](skills/deviantart-artwork-search-gallery-and-trending-feed/SKILL.md) | DeviantArt | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` | [Watch](https://www.youtube.com/shorts/PWCUtkVE180) |
| 25 | [DexScreener, GeckoTerminal & Birdeye DEX Token Tracker](skills/dexscreener-token-pair-and-boosted-token-scraper/SKILL.md) | DexScreener | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` | [Watch](https://www.youtube.com/shorts/ZnW67ncXJLQ) |
| 26 | [ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket](skills/espn-scores-standings-teams-and-news-by-league/SKILL.md) | ESPN | `source`, `mode`, `sport`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/3l0-w6FeFis) |
| 27 | [EURES, Jobindex & Werk.nl European Job Vacancies](skills/eures-cross-border-job-search-and-vacancy-lookup/SKILL.md) | EURES, | `source`, `title`, `employerName`, `countries`, `salaryText` | [Watch](https://www.youtube.com/shorts/s-50u5Ehi1A) |
| 28 | [Expedia Hotel Rate & Guest Rating Finder](skills/expedia-hotel-rate-and-guest-rating-finder/SKILL.md) | Expedia | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` | [Watch](https://www.youtube.com/shorts/SR9749Rg_YE) |
| 29 | [Facebook Marketplace Listing & Price Extractor](skills/facebook-marketplace-listing-and-price-extractor/SKILL.md) | Facebook Marketplace | `title`, `price`, `city`, `state`, `locationText` |  |
| 30 | [Fiverr Gig & Seller Sitemap Directory Scraper](skills/fiverr-gig-and-seller-sitemap-directory-scraper/SKILL.md) | Fiverr | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` | [Watch](https://www.youtube.com/shorts/JsVKl5TOvJE) |
| 31 | [Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour](skills/malt-freelancer-skill-and-rate-finder/SKILL.md) | Freelancer | `source`, `name`, `headline`, `avgRating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/jCNSmoFHv4s) |
| 32 | [GitLab Careers Job Listings & Company Profile Extractor](skills/gitlab-careers-job-listings-and-company-profile-extractor/SKILL.md) | GitLab | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/quwZz-RlL0I) |
| 33 | [Global B2B Supplier Finder: Kompass, TradeKey & IQS](skills/global-b2b-supplier-finder-by-product-and-country/SKILL.md) | Global | `source`, `companyName`, `phone`, `email`, `price` | [Watch](https://www.youtube.com/shorts/DtERq3LcfPg) |
| 34 | [Global Hospitality Job Finder: Hcareers, Poached & More](skills/hcareers-hotel-and-restaurant-job-finder-by-category/SKILL.md) | Hcareers | `source`, `title`, `employer`, `location`, `category` | [Watch](https://www.youtube.com/shorts/EHgzKl4Rzzw) |
| 35 | [Goodreads, Hardcover & Open Library Book and Author Data](skills/goodreads-book-author-and-listopia-list-scraper/SKILL.md) | Goodreads | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` | [Watch](https://www.youtube.com/shorts/e5x8QW7iaI4) |
| 36 | [Google Flights Fares with Airline Seat Map & Pitch Data](skills/google-flights-fare-and-itinerary-filter-scraper/SKILL.md) | Google Flights | `source`, `price`, `airline`, `airlineName`, `pitch` | [Watch](https://www.youtube.com/shorts/ntNLhXTe4VE) |
| 37 | [Google Fonts Library Metadata Extractor](skills/google-fonts-library-metadata-extractor/SKILL.md) | Google | `family`, `category`, `isVariable`, `weights`, `subsets` | [Watch](https://www.youtube.com/shorts/tM3zUR3niAc) |
| 38 | [Google Image Search Results & Metadata Scraper](skills/google-image-search-results-and-metadata-scraper/SKILL.md) | Google Search | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |  |
| 39 | [Google Maps Geocoder with Postal Code & Census FIPS Lookup](skills/google-maps-address-and-coordinate-geocoding-lookup/SKILL.md) | Google Maps | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` | [Watch](https://www.youtube.com/shorts/-0lOqfJ73XA) |
| 40 | [Google Maps Grid-Based Market Saturation Scanner](skills/google-maps-grid-based-market-saturation-scanner/SKILL.md) | Google Maps | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` | [Watch](https://www.youtube.com/shorts/uom3-Fy_xFk) |
| 41 | [Google Maps Restaurant Menu & Price Scraper](skills/google-maps-restaurant-menu-and-popular-dish-extractor/SKILL.md) | Google Maps | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` | [Watch](https://www.youtube.com/shorts/4QaUxl0V_kY) |
| 42 | [Google News Keyword & Full-Text Article Scraper](skills/google-news-keyword-and-full-text-article-scraper/SKILL.md) | Google News | `title`, `source`, `domain`, `publishedAt`, `url` | [Watch](https://www.youtube.com/shorts/Bjy20zqqfI0) |
| 43 | [Google Scholar Paper & Citation Search Scraper](skills/google-scholar-paper-and-citation-search-scraper/SKILL.md) | Google Scholar | `title`, `name`, `authors`, `year`, `publication` | [Watch](https://www.youtube.com/shorts/jtGItT4Ff78) |
| 44 | [Google Shopping & Multi-Source Price Comparison Scraper](skills/google-shopping-price-comparison-and-deal-finder/SKILL.md) | Google Shopping | `source`, `title`, `price`, `rating`, `reviewCount` |  |
| 45 | [Google Status History: Search, Cloud & Workspace Incidents](skills/google-status-history-search-cloud-and-workspace-incidents/SKILL.md) | Google Search | `source`, `title`, `begin`, `durationText`, `statusImpact` | [Watch](https://www.youtube.com/shorts/GrX-Qwv53Tk) |
| 46 | [Google Translate Bulk: Text, Dataset & Language Detection](skills/google-translate-bulk-text-dataset-and-language-detection/SKILL.md) | Google | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` | [Watch](https://www.youtube.com/shorts/butstUaTw4I) |
| 47 | [Google Trends Interest & Related Query Scraper](skills/google-trends-interest-and-related-query-scraper/SKILL.md) | Google Trends | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` | [Watch](https://www.youtube.com/shorts/gDZBpA25UB8) |
| 48 | [Google Workspace Marketplace App Review Extractor](skills/google-workspace-marketplace-app-review-extractor-by-app-id/SKILL.md) | Google | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` | [Watch](https://www.youtube.com/shorts/HsSSxfYWOAk) |
| 49 | [Greenhouse & ATS Job Board Scraper: Open Roles by Company](skills/greenhouse-ats-job-board-lookup-by-company/SKILL.md) | Greenhouse | `source`, `title`, `companySlug`, `companyName`, `location` |  |
| 50 | [GulfTalent Jobs & Salary Benchmarks](skills/gulftalent-job-listings-across-16-middle-east-markets/SKILL.md) | GulfTalent | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/QleqU-hmQcI) |
| 51 | [Handshake Campus Jobs & Employer Showcase Extractor](skills/handshake-campus-jobs-and-employer-showcase-extractor/SKILL.md) | Handshake | `title`, `company`, `location`, `salary`, `postedDate` | [Watch](https://www.youtube.com/shorts/P8pIw6mEL2I) |
| 52 | [Himalayas, Arc.dev & More Remote Tech Jobs with Salaries](skills/himalayas-remote-job-finder-with-salary-and-tech-stack/SKILL.md) | Himalayas | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` | [Watch](https://www.youtube.com/shorts/OwuknGY8obI) |
| 53 | [Hiring.cafe Job Listings & Salary Filter Scraper](skills/hiring-cafe-job-listings-and-salary-filter-scraper/SKILL.md) | Hiring.cafe | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/XzfG5AZIakk) |
| 54 | [IKEA Multi-Country Product Catalog Extractor](skills/ikea-multi-country-product-catalog-extractor/SKILL.md) | IKEA | `name`, `typeName`, `price`, `rating`, `ratingCount` | [Watch](https://www.youtube.com/shorts/xa7JuBJ6dZQ) |
| 55 | [IMDb Search, Charts, Reviews & Episodes Scraper](skills/imdb-top-charts-and-advanced-title-search/SKILL.md) | IMDb | `title`, `year`, `rating`, `ratingCount`, `authorRating` | [Watch](https://www.youtube.com/shorts/DyN3DKQzLEk) |
| 56 | [ImportYeti US Importer & Global Supplier Search](skills/importyeti-us-importer-and-global-supplier-search/SKILL.md) | ImportYeti | `companyName`, `dataset`, `country`, `address`, `totalShipments` | [Watch](https://www.youtube.com/shorts/tova28w1KgU) |
| 57 | [Indeed Global Job Scraper with Company Salary Reports](skills/indeed-global-job-scraper-with-company-salary-reports/SKILL.md) | Indeed | `positionName`, `displayTitle`, `company`, `rating`, `salary` | [Watch](https://www.youtube.com/shorts/33f3pNEO6Oc) |
| 58 | [Instagram Posts & Reels Data Scraper](skills/instagram-posts-and-reels-data-scraper/SKILL.md) | Instagram | `status`, `post_url`, `username`, `like_count`, `comment_count` | [Watch](https://www.youtube.com/shorts/-nIeo_RmQdw) |
| 59 | [Instagram Profile Scraper - Bio & Posts](skills/instagram-profile-scraper-bio-and-posts/SKILL.md) | Instagram | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` | [Watch](https://www.youtube.com/shorts/nzKBrC6H3rc) |
| 60 | [Instagram Transcript Scraper - Reels & Video](skills/instagram-transcript-scraper-reels-and-video/SKILL.md) | Instagram | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/sQqDEfzBX8A) |
| 61 | [Jobicy Remote Tech and IT Jobs Scraper](skills/jobicy-remote-tech-and-it-jobs-scraper/SKILL.md) | Jobicy | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/xrWHTI4sdVM) |
| 62 | [Kiwi.com Flight Fares & Popular Routes Scraper](skills/kiwi-com-flight-fares-and-popular-routes-scraper/SKILL.md) | Kiwi.com | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` | [Watch](https://www.youtube.com/shorts/cRfYPHknITE) |
| 63 | [Lever Job Board Scraper — Global & EU Boards](skills/lever-job-board-postings-by-company-slug/SKILL.md) | Lever | `title`, `companySlug`, `location`, `salaryText`, `createdAt` | [Watch](https://www.youtube.com/shorts/Fj8lsPbASu0) |
| 64 | [Lowe's, Menards, Toolstation & OBI Home Improvement Prices](skills/lowe-s-price-stock-and-specification-scraper/SKILL.md) | Lowe's | `source`, `title`, `price`, `originalPrice`, `rating` | [Watch](https://www.youtube.com/shorts/9XQOM-dOnq4) |
| 65 | [MLB Stats, Statcast & FanGraphs Leaderboard Scraper](skills/official-mlb-team-schedule-and-stat-line-scraper/SKILL.md) | MLB | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` | [Watch](https://www.youtube.com/shorts/srC1eEWh3HA) |
| 66 | [MLB Teams, Player Search & Season Schedule Lookup](skills/mlb-teams-player-search-and-season-schedule-lookup/SKILL.md) | MLB | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` | [Watch](https://www.youtube.com/shorts/4VOTofCYCmk) |
| 67 | [Multi-League Sports Results, Rankings & Odds Lookup](skills/multi-league-season-results-and-team-lookup/SKILL.md) | Multi-League | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/-_kZpsDWfXw) |
| 68 | [NCAA Stats & Scores: Leaderboards, Polls & Standings](skills/ncaa-stats-and-scores-leaderboards-polls-and-standings/SKILL.md) | NCAA | `value`, `title`, `rank`, `playerName`, `hasBoxscore` | [Watch](https://www.youtube.com/shorts/vvaGMFD_zL0) |
| 69 | [NetEase Cloud Music Scraper: Songs, Charts & Comments](skills/netease-cloud-music-song-chart-and-playlist-scraper/SKILL.md) | NetEase Cloud Music | `name`, `artist`, `album`, `rankPosition`, `playlistName` | [Watch](https://www.youtube.com/shorts/k3LbS3Z4Eqc) |
| 70 | [New Jersey Business Registry Lookup & Name Checker](skills/new-jersey-business-registry-lookup-and-name-checker/SKILL.md) | NJ business registry | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` | [Watch](https://www.youtube.com/shorts/tGV77V4rMqk) |
| 71 | [OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats](skills/op-gg-league-of-legends-tier-list-and-win-rate-tracker/SKILL.md) | OP.GG | `source`, `championName`, `tier`, `tierNumber`, `tierRank` | [Watch](https://www.youtube.com/shorts/8n_zHdGyO-4) |
| 72 | [Our World in Data Chart & Article Extractor](skills/our-world-in-data-chart-and-article-extractor/SKILL.md) | Our | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` | [Watch](https://www.youtube.com/shorts/xuD__9J05do) |
| 73 | [Pexels Stock Media Scraper](skills/pexels-stock-media-scraper/SKILL.md) | Pexels | `title`, `photographerName`, `width`, `height`, `orientation` | [Watch](https://www.youtube.com/shorts/8eZdJt-fTS0) |
| 74 | [Pinterest Search Demand & Keyword Insights](skills/pinterest-trending-topics-and-shopping-category-scraper/SKILL.md) | Pinterest | `term`, `title`, `name`, `region`, `rank` | [Watch](https://www.youtube.com/shorts/14Wbs-96RPg) |
| 75 | [PriceCharting Collector Value Guide: Games, Cards & Comics](skills/pricecharting-game-value-guide-loose-cib-and-graded/SKILL.md) | PriceCharting | `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice` | [Watch](https://www.youtube.com/shorts/BpVfCFRMgDc) |
| 76 | [Property Finder MENA Listings & Brokerage Contacts](skills/property-finder-mena-listings-and-agent-contact-extractor/SKILL.md) | Property Finder | `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` | [Watch](https://www.youtube.com/shorts/ExDie33zpoE) |
| 77 | [PSA, NGC, CGC & PMG Graded Collectible Population Lookup](skills/psa-card-grade-population-lookup/SKILL.md) | PSA, | `subject`, `cardNumber`, `variety`, `setName`, `setYear` | [Watch](https://www.youtube.com/shorts/DGsjqR6TqJM) |
| 78 | [RateMDs, Healthgrades & Therapist Directory Review Finder](skills/ratemds-patient-review-and-practice-finder/SKILL.md) | RateMDs, | `source`, `name`, `providerName`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/wLv0kE08pBI) |
| 79 | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](skills/reddit-multi-mode-scraper-for-posts-comments-and-profiles/SKILL.md) | Reddit | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` | [Watch](https://www.youtube.com/shorts/3TmxkUNaB0U) |
| 80 | [RemoteOK Job Board Tag & Region Filter Tool](skills/remoteok-job-board-tag-and-region-filter-tool/SKILL.md) | RemoteOK | `company`, `location`, `salaryMin`, `salaryMax`, `tags` | [Watch](https://www.youtube.com/shorts/f_fiQonRv2U) |
| 81 | [Remotive, RemoteOK & WWR Remote Job Finder](skills/remotive-remote-job-listings-extractor/SKILL.md) | Remotive, | `title`, `source`, `companyName`, `category`, `salary` | [Watch](https://www.youtube.com/shorts/AjZAnkYAjJE) |
| 82 | [Seek.com.au Job Search with Salary & Work-Type Filters](skills/seek-com-au-job-search-with-salary-and-work-type-filters/SKILL.md) | Seek.com.au | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` | [Watch](https://www.youtube.com/shorts/RnAktOn7kOE) |
| 83 | [Shein Homepage & Home Feed Scraper](skills/shein-homepage-featured-products-scraper/SKILL.md) | Shein | `title`, `url`, `salePrice`, `salePriceText`, `retailPrice` | [Watch](https://www.youtube.com/shorts/v49XzsQ6pEg) |
| 84 | [Shopify Store Catalog & Pricing Extractor](skills/shopify-store-catalog-and-pricing-extractor/SKILL.md) | Shopify | `title`, `price`, `compareAtPrice`, `available`, `vendor` | [Watch](https://www.youtube.com/shorts/398NV7q-K6w) |
| 85 | [SimplyHired Job Search & Salary Parser](skills/simplyhired-job-search-and-salary-parser/SKILL.md) | SimplyHired | `title`, `company`, `salary`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/2DgY4KaZdxE) |
| 86 | [Skiplagged Route Fare & Booking Provider Finder](skills/skiplagged-route-fare-and-booking-provider-finder/SKILL.md) | Skiplagged | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` | [Watch](https://www.youtube.com/shorts/bDwdFhoy6lQ) |
| 87 | [Snapchat Discover Publisher Show Extractor](skills/snapchat-discover-publisher-show-extractor/SKILL.md) | Snapchat | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` | [Watch](https://www.youtube.com/shorts/sKAG0of-EC4) |
| 88 | [Snapchat Topic Spotlight Feed & Content Tag Extractor](skills/snapchat-topic-spotlight-feed-and-content-tag-extractor/SKILL.md) | Snapchat | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` | [Watch](https://www.youtube.com/shorts/8X4vE4jUEWo) |
| 89 | [SofaScore Live Scores, Standings & Match Data](skills/sofascore-live-scores-standings-and-team-search-data/SKILL.md) | SofaScore | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/qMmkq9VlH8k) |
| 90 | [startup.jobs Category & Keyword Job Scraper](skills/startup-jobs-category-and-keyword-job-scraper/SKILL.md) | startup.jobs | `title`, `company`, `location`, `salary`, `postedAt` | [Watch](https://www.youtube.com/shorts/SOMB7J9-Iak) |
| 91 | [Steam Game Reviews & Playtime Extractor](skills/steam-game-reviews-and-playtime-extractor/SKILL.md) | Steam | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` | [Watch](https://www.youtube.com/shorts/SPN2mTIbS5M) |
| 92 | [StockTwits & Xueqiu Stock Sentiment and Trending Tickers](skills/stocktwits-ticker-sentiment-and-trending-symbol-feed/SKILL.md) | StockTwits | `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` | [Watch](https://www.youtube.com/shorts/Xv7gw9VMcEc) |
| 93 | [The Conversation Academic Article Finder](skills/the-conversation-academic-article-finder/SKILL.md) | The | `title`, `authors`, `publishedAt`, `section`, `articleUrl` | [Watch](https://www.youtube.com/shorts/d_ckrRLxNxQ) |
| 94 | [Threads Public Post, Reply & Profile Data Extractor](skills/threads-public-post-reply-and-profile-data-extractor/SKILL.md) | Threads | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` | [Watch](https://www.youtube.com/shorts/VrUu5YRxyMo) |
| 95 | [Thumbtack Pro Vetting & Hire Signal Scraper](skills/thumbtack-pro-vetting-and-hire-signal-scraper/SKILL.md) | Thumbtack | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` | [Watch](https://www.youtube.com/shorts/zVHuEmGEoNE) |
| 96 | [TikTok DSA Ads Transparency Library Scraper](skills/tiktok-dsa-ads-transparency-library-scraper/SKILL.md) | TikTok | `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` | [Watch](https://www.youtube.com/shorts/1UPfWnMYNCE) |
| 97 | [TikTok Explore Feed Trending Post Scraper](skills/tiktok-explore-feed-trending-post-scraper/SKILL.md) | TikTok | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` | [Watch](https://www.youtube.com/shorts/EfkUb9StRys) |
| 98 | [TikTok Hashtag Momentum & Top Creator Tracker](skills/tiktok-hashtag-momentum-and-top-creator-tracker/SKILL.md) | TikTok | `rankIndex`, `hashtagName`, `publishCnt`, `vv` | [Watch](https://www.youtube.com/shorts/C3buLaYtlGg) |
| 99 | [TikTok Keyword Discovery — Videos, Photos, Hashtags & Creators](skills/tiktok-keyword-search-and-discovery-scraper/SKILL.md) | TikTok | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |  |
| 100 | [TikTok Post & Slideshow Detail Scraper](skills/tiktok-post-and-slideshow-detail-scraper/SKILL.md) | TikTok | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/ec-4Qn_JBjI) |
| 101 | [TikTok Verified Mention Tracker](skills/tiktok-verified-mention-tracker/SKILL.md) | TikTok | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` | [Watch](https://www.youtube.com/shorts/06JYF6pVjgE) |
| 102 | [Trading Economics, FRED & Scrap Metal Price Data](skills/trading-economics-market-indicator-and-calendar-scraper/SKILL.md) | Trading Economics | `source`, `name`, `indicatorName`, `metalName`, `priceValue` | [Watch](https://www.youtube.com/shorts/RkCCLYJi_8Y) |
| 103 | [Traveloka Indonesia Lodging & Xperience Articles](skills/traveloka-indonesia-lodging-and-xperience-articles/SKILL.md) | Traveloka | `name`, `title`, `starRating`, `userRating`, `numReviews` | [Watch](https://www.youtube.com/shorts/dIzPWENXIU0) |
| 104 | [Trip.com Hotel Search & Nightly Price Finder](skills/trip-com-hotel-search-and-nightly-price-finder/SKILL.md) | Trip.com | `name`, `address`, `starRating`, `rating`, `pricePerNight` | [Watch](https://www.youtube.com/shorts/L7Fxc14pbkU) |
| 105 | [TripAdvisor Hotel, Restaurant & Attraction Finder](skills/tripadvisor-hotel-restaurant-and-attraction-finder/SKILL.md) | TripAdvisor | `name`, `title`, `rating`, `reviewCount`, `ranking` | [Watch](https://www.youtube.com/shorts/3i9W8Dz2Sf4) |
| 106 | [Twitch Live Stream, Channel & VOD Metadata Extractor](skills/twitch-live-stream-channel-and-vod-metadata-extractor/SKILL.md) | Twitch | `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/Z310zru69Lk) |
| 107 | [Unsplash Photo Search by Topic, Collection & Creator](skills/unsplash-photo-search-by-topic-collection-and-creator/SKILL.md) | Unsplash | `title`, `photographerName`, `orientation`, `width`, `likes` | [Watch](https://www.youtube.com/shorts/X227KkxNLKE) |
| 108 | [US Gas Price Tracker by State & Metro](skills/us-gas-price-tracker-by-state-and-metro/SKILL.md) | US | `scope`, `state`, `metro`, `regular`, `priceDate` | [Watch](https://www.youtube.com/shorts/vk5zArCYqg0) |
| 109 | [US Walkability, Transit & Bike Score Extractor](skills/us-walkability-transit-and-bike-score-extractor/SKILL.md) | Walk Score | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` | [Watch](https://www.youtube.com/shorts/yCT9c3LRopU) |
| 110 | [USAJOBS Federal Vacancy & Pay Grade Finder](skills/usajobs-federal-vacancy-and-pay-grade-finder/SKILL.md) | USAJOBS | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/Rv496geYbdg) |
| 111 | [Username Search & Cross-Platform Identity Resolution](skills/username-search-and-cross-platform-identity-resolution/SKILL.md) | Username | `username`, `foundCount`, `verifiedCount`, `checkedCount` | [Watch](https://www.youtube.com/shorts/5BiPc08D-UE) |
| 112 | [Video Discovery: Dailymotion, TED, Vimeo, YouTube & More](skills/dailymotion-video-discovery-by-topic-and-channel/SKILL.md) | YouTube | `source`, `title`, `ownerUsername`, `views`, `likes` |  |
| 113 | [Vinted, Poshmark, Depop & Mercari Resale Listings](skills/vinted-secondhand-listings-closets-and-seller-feedback/SKILL.md) | Vinted | `source`, `title`, `price`, `priceAmount`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/VCHAQHB6-D8) |
| 114 | [VivaReal Brazil Real Estate Listings by City & Price](skills/vivareal-colombia-real-estate-listings-by-city-and-price/SKILL.md) | VivaReal | `title`, `price`, `condoFee`, `area`, `totalArea` | [Watch](https://www.youtube.com/shorts/F1klh4jCh3Q) |
| 115 | [Vrbo Destination Rental Listings Extractor](skills/vrbo-destination-rental-listings-extractor/SKILL.md) | Vrbo |  | [Watch](https://www.youtube.com/shorts/AI7QWQE1hKU) |
| 116 | [Wallapop Listings by Keyword, Item & Seller](skills/wallapop-listings-by-keyword-item-and-seller/SKILL.md) | Wallapop | `title`, `price`, `condition`, `city`, `views` | [Watch](https://www.youtube.com/shorts/EJCzy_P_cWk) |
| 117 | [Walmart, Ross & Grocery Outlet Store Locator and Sellers](skills/walmart-store-finder-and-marketplace-seller-scraper/SKILL.md) | Walmart | `source`, `name`, `storeName`, `city`, `phone` | [Watch](https://www.youtube.com/shorts/TDuEw8PwtnA) |
| 118 | [We Work Remotely Job Listings & Salary Extractor](skills/we-work-remotely-job-listings-and-salary-extractor/SKILL.md) | We Work Remotely | `title`, `company`, `category`, `salary`, `postedAt` | [Watch](https://www.youtube.com/shorts/aJWSYR7WvXE) |
| 119 | [Website Contact Page Email & Phone Crawler](skills/website-contact-page-email-and-phone-crawler/SKILL.md) | Any website | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` | [Watch](https://www.youtube.com/shorts/MHdeuiVwMZA) |
| 120 | [Website Crawler to Markdown with SEO Metadata & Tech Stack](skills/domain-scoped-site-crawler-for-markdown-datasets/SKILL.md) | Website | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |  |
| 121 | [Workday Careers Site Job Listings Extractor](skills/workday-careers-site-job-listings-extractor/SKILL.md) | Workday | `title`, `tenant`, `location`, `postedOn` | [Watch](https://www.youtube.com/shorts/cP29fxKOpvM) |
| 122 | [World Market Product Scraper](skills/world-market-product-scraper/SKILL.md) | World Market | `title`, `price`, `originalPrice`, `saleBadge`, `rating` | [Watch](https://www.youtube.com/shorts/Fkk6_86DIpM) |
| 123 | [WTA Washington Trails, Hike Details & Trip Reports](skills/washington-trails-association-hike-and-trip-report-finder/SKILL.md) | WTA | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/0sgh1HcSZeM) |
| 124 | [X Broadcast Viewer History & Replay Link Scraper](skills/x-broadcast-viewer-history-and-replay-link-scraper/SKILL.md) | X | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` | [Watch](https://www.youtube.com/shorts/qz4_2L_skN8) |
| 125 | [X Post, Reply & Engaged Audience Lookup by Link or ID](skills/x-post-reply-and-profile-lookup-by-link-or-id/SKILL.md) | X | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/KNhmHdh3ySA) |
| 126 | [Yahoo Auctions Japan Live & Sold Auction Scraper](skills/yahoo-auctions-japan-keyword-and-category-price-scraper/SKILL.md) | Yahoo | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` | [Watch](https://www.youtube.com/shorts/FZOnl38BKOc) |
| 127 | [Yelp Business Profile, Hours & Menu Extractor](skills/yelp-business-profile-hours-and-menu-extractor/SKILL.md) | Yelp | `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` | [Watch](https://www.youtube.com/shorts/DgvlRzMA0Bo) |
| 128 | [Yelp Business Profiles & Review History Extractor](skills/yelp-business-search-and-review-scraper/SKILL.md) | Yelp | `name`, `rating`, `reviewCount`, `price`, `phone` | [Watch](https://www.youtube.com/shorts/5-c0S5bTA0I) |
| 129 | [YouTube Caption & Whisper AI Transcript Extractor](skills/youtube-caption-and-whisper-ai-transcript-extractor/SKILL.md) | YouTube | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` |  |
| 130 | [YouTube Channel Contact Email Finder](skills/youtube-channel-contact-email-finder/SKILL.md) | YouTube | `handle`, `name`, `url`, `primaryEmail`, `emails` | [Watch](https://www.youtube.com/shorts/3zo7idHTMJA) |
| 131 | [YouTube Channel Video Catalog & Profile Scraper](skills/youtube-channel-video-catalog-and-profile-scraper/SKILL.md) | YouTube | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` | [Watch](https://www.youtube.com/shorts/xDHs0bY3IkI) |
| 132 | [YouTube Community Posts, Polls & Comments Scraper](skills/youtube-community-tab-post-and-poll-scraper/SKILL.md) | YouTube | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/1C7fkD7-Irg) |
| 133 | [YouTube Search Results & Entity Type Scraper](skills/youtube-search-results-and-entity-type-scraper/SKILL.md) | YouTube | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` | [Watch](https://www.youtube.com/shorts/cENEfxTSy1Y) |
| 134 | [YouTube Trending Feed Extractor by Category & Market](skills/youtube-trending-feed-extractor-by-category-and-market/SKILL.md) | YouTube | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/IntXPE8numc) |
| 135 | [YouTube Video Comment & Reply Thread Scraper](skills/youtube-video-comment-and-reply-thread-scraper/SKILL.md) | YouTube | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` |  |
| 136 | [YouTube Video Metadata & Chapter Extractor](skills/youtube-video-metadata-and-chapter-extractor/SKILL.md) | YouTube | `url`, `title`, `viewCount`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/7aje3REbe24) |
| 137 | [Zillow County Home Value Trends — ZHVI 6 & 12-Month Change](skills/zillow-research-county-home-value-trend-scraper/SKILL.md) | Zillow | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` | [Watch](https://www.youtube.com/shorts/ZHpo1ej5zvc) |
| 138 | [Zillow Distressed Property Finder by City or ZIP](skills/zillow-distressed-property-finder-by-city-or-zip/SKILL.md) | Zillow | `url`, `address`, `city`, `state`, `price` | [Watch](https://www.youtube.com/shorts/4Km7Xc_ex-w) |
| 139 | [Zillow For-Sale, Rent & Sold Listing Extractor](skills/zillow-for-sale-rent-and-sold-listing-extractor/SKILL.md) | Zillow | `address`, `price`, `soldPrice`, `beds`, `baths` | [Watch](https://www.youtube.com/shorts/bNjKOMdRlSY) |
| 140 | [Zillow Upcoming Open House Finder by City or ZIP](skills/zillow-upcoming-open-house-finder-by-city-or-zip/SKILL.md) | Zillow | `startDateTime`, `endDateTime`, `address`, `city`, `price` | [Watch](https://www.youtube.com/shorts/tAyaRqw55ow) |
| 141 | [Zlaté stránky Slovak Business & Review Finder](skills/zlate-stranky-slovak-business-and-review-finder/SKILL.md) | Zlaté | `name`, `categories`, `phone`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/o7QvcSSIMWA) |

## FAQ

### What is an agent skill?
A folder with a `SKILL.md` file: YAML frontmatter (`name`, `description`) followed by instructions, plus optional scripts and reference files. The agent reads the description and loads the rest only when a request matches it.

### How do skills work in Claude Code?
Put a skill folder in `~/.claude/skills/` (all your projects) or `.claude/skills/` inside a repository (that project only). Claude Code picks up the skills when it starts and uses one when your request matches its description. You can also name the skill in your request.

### Do they work with other agents?
Yes. `SKILL.md` is plain markdown, and the run step is a `curl` call or `node scripts/run.mjs` (Node 18 or newer), so any agent that can read files and run a shell command can follow it.

### Are these skills free?
Yes. The skills are MIT-licensed. Each one calls a public Apify Actor on your own Apify account, so the only cost is that Actor's usage.

### Do I need an Apify account?
Yes. Set `APIFY_TOKEN` to an API token from https://console.apify.com/settings/integrations. Apify's free plan includes a monthly usage credit, which is enough for small test runs.

### How much does a run cost?
It depends on the Actor's pricing (per result, per event or per compute unit) and on how many rows you ask for. The Actor's Pricing tab shows the current price; keep the limit in the example input small for a first run.

### Do I need an MCP server?
No. Each skill calls the Apify REST API directly. If you already use Apify's MCP server, the Actor IDs in each skill work there too.

## How a skill is laid out

```
skills/<skill-name>/
  SKILL.md                      # frontmatter + when to use, what it returns, inputs, how to run
  scripts/run.mjs               # minimal Node runner (APIFY_TOKEN; the Actor ID is built in)
  references/example-input.json # starter input
  references/input-schema.json  # the Actor's full input schema
  references/output-fields.json # the Actor's declared output fields
```

## Related

- Every skill with its install command: https://scraperfinder.com/skills/
- n8n workflows for the same Actors: https://scraperfinder.com/n8n/
- Short video breakdowns: https://www.youtube.com/@ScraperFinder
- Compare the tools for any website (output fields, price per 1,000 results, official API): https://scraperfinder.com
- Step-by-step tutorials on dev.to: https://dev.to/scraperfinder/series/46235

## Contributing

Missing a site? [Request a skill](https://github.com/bolvein-firex/scraping-skills/issues/new/choose). Questions go to [Discussions](https://github.com/bolvein-firex/scraping-skills/discussions). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Guardrails

Public data only. Do not use these skills for private, login-protected or paywalled data. Respect robots.txt, site terms and local law.

## License

MIT
