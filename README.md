# Scraping Skills

Agent skills (SKILL.md) for Claude Code and other agents that pull public web data from Google Maps, Amazon, Shopify, Zillow, Airbnb, Indeed, TikTok, Reddit and 128 more sources through Apify Actors and return named fields as JSON.

**195 skills** · 136 with a YouTube Short · last updated 2026-12-28 · MIT licence

## Quick start

```bash
npx skills add https://scraperfinder.com --skill local-business-lead-finder-google-maps-hotfrog-and-open-data
```

The skills CLI asks which agents to install it for. Or copy the folder by hand from a clone of this repository:

```bash
git clone https://github.com/bolvein-firex/scraping-skills
mkdir -p ~/.claude/skills
cp -r scraping-skills/skills/local-business-lead-finder-google-maps-hotfrog-and-open-data ~/.claude/skills/
export APIFY_TOKEN=your_apify_token
```

Start Claude Code and ask for the job in plain words, for example "Google Maps leads with emails". Claude matches your request to the skill's description and follows its steps. To run a skill without an agent:

```bash
node ~/.claude/skills/local-business-lead-finder-google-maps-hotfrog-and-open-data/scripts/run.mjs            # uses references/example-input.json
node ~/.claude/skills/local-business-lead-finder-google-maps-hotfrog-and-open-data/scripts/run.mjs input.json # or your own input file
```

**What the first run costs:** the skill is free; the Actor bills your Apify account. Running the example as it ships (`max_results` = 20) costs about $0.42 on Apify's free plan ($0.40 to start a run with 4 GB of memory + $0.00099 per row), plus the run's platform usage. Each Actor's Pricing tab has its current price.

## Find a skill by job

### Lead generation

| Job | Skill | Returns |
|---|---|---|
| Google Maps search beyond 120 results | [google-maps-grid-based-market-saturation-scanner](skills/google-maps-grid-based-market-saturation-scanner/SKILL.md) | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` |
| Google Maps leads with emails | [local-business-lead-finder-google-maps-hotfrog-and-open-data](skills/local-business-lead-finder-google-maps-hotfrog-and-open-data/SKILL.md) | `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` |
| New Jersey business entity search | [new-jersey-business-registry-lookup-and-name-checker](skills/new-jersey-business-registry-lookup-and-name-checker/SKILL.md) | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` |
| Find emails and phone numbers from a list of websites | [website-contact-page-email-and-phone-crawler](skills/website-contact-page-email-and-phone-crawler/SKILL.md) | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` |
| YouTube channel email finder | [youtube-channel-contact-email-finder](skills/youtube-channel-contact-email-finder/SKILL.md) | `handle`, `name`, `url`, `primaryEmail`, `emails` |

### E-commerce and price tracking

| Job | Skill | Returns |
|---|---|---|
| Alibaba RFQ buyer request lead | [alibaba-rfq-buyer-request-lead-finder](skills/alibaba-rfq-buyer-request-lead-finder/SKILL.md) | `subject`, `buyerCountry`, `buyerCountryCode`, `quantity`, `quantityUnit` |
| AliExpress product search export | [aliexpress-multi-region-search-store-and-review-scraper](skills/aliexpress-multi-region-search-store-and-review-scraper/SKILL.md) | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` |
| Amazon books, audible, AbeBooks | [amazon-books-intelligence-authors-series-and-kindle-deals](skills/amazon-books-intelligence-authors-series-and-kindle-deals/SKILL.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| Amazon brand store page scraper | [amazon-brand-store-page-and-merchandising-crawler](skills/amazon-brand-store-page-and-merchandising-crawler/SKILL.md) | `brand`, `pageName`, `asin`, `title`, `url` |
| Amazon deals grid | [amazon-deals-grid-tracker-by-category-and-discount](skills/amazon-deals-grid-tracker-by-category-and-discount/SKILL.md) | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` |
| Amazon live shoppable stream | [amazon-live-shoppable-stream-and-creator-tracker](skills/amazon-live-shoppable-stream-and-creator-tracker/SKILL.md) | `status`, `title`, `creatorName`, `startTime`, `productCount` |
| Amazon price tracking | [amazon-multi-domain-product-price-and-detail-scraper](skills/amazon-multi-domain-product-price-and-detail-scraper/SKILL.md) | `title`, `asin`, `price`, `stars`, `reviewsCount` |
| Amazon pharmacy prescription price | [amazon-pharmacy-prescription-price-and-prime-discount-lookup](skills/amazon-pharmacy-prescription-price-and-prime-discount-lookup/SKILL.md) | `drugName`, `strength`, `dosageForm`, `retailPrice`, `primePrice` |
| Amazon Third-Party seller discovery | [amazon-third-party-seller-discovery-and-lead-finder](skills/amazon-third-party-seller-discovery-and-lead-finder/SKILL.md) | `sellerName`, `marketplace`, `businessName`, `positiveRatingPercent`, `ratingCountLifetime` |
| Amazon wishlist scraper | [amazon-wishlist-and-registry-scraper](skills/amazon-wishlist-and-registry-scraper/SKILL.md) | `title`, `accessClassification`, `asin`, `price`, `rating` |
| Bol.com & coolblue product price and stock scraper | [bol-com-product-search-price-and-stock-extractor](skills/bol-com-product-search-price-and-stock-extractor/SKILL.md) | `source`, `title`, `price`, `listPrice`, `rating` |
| Facebook Marketplace scraper | [facebook-marketplace-listing-and-price-extractor](skills/facebook-marketplace-listing-and-price-extractor/SKILL.md) | `title`, `price`, `city`, `state`, `locationText` |
| Fiverr gig scraper | [fiverr-gig-and-seller-sitemap-directory-scraper](skills/fiverr-gig-and-seller-sitemap-directory-scraper/SKILL.md) | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` |
| Google Shopping price comparison | [google-shopping-price-comparison-and-deal-finder](skills/google-shopping-price-comparison-and-deal-finder/SKILL.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| HiBid & auction house lots | [hibid-and-auction-house-lots-christie-s-sotheby-s-and-more](skills/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more/SKILL.md) | `source`, `title`, `auctionTitle`, `auctioneerName`, `soldPrice` |
| IKEA Multi-Country product catalog scraper | [ikea-multi-country-product-catalog-extractor](skills/ikea-multi-country-product-catalog-extractor/SKILL.md) | `name`, `typeName`, `price`, `rating`, `ratingCount` |
| Lowe's, menards, toolstation | [lowe-s-price-stock-and-specification-scraper](skills/lowe-s-price-stock-and-specification-scraper/SKILL.md) | `source`, `title`, `price`, `originalPrice`, `rating` |
| Petrovich & lemanapro building materials price scraper | [petrovich-and-lemanapro-building-materials-price-scraper](skills/petrovich-and-lemanapro-building-materials-price-scraper/SKILL.md) | `source`, `title`, `price`, `brand`, `sku` |
| Pinterest search demand | [pinterest-trending-topics-and-shopping-category-scraper](skills/pinterest-trending-topics-and-shopping-category-scraper/SKILL.md) | `term`, `title`, `name`, `region`, `rank` |
| Shein homepage scraper | [shein-homepage-featured-products-scraper](skills/shein-homepage-featured-products-scraper/SKILL.md) | `title`, `url`, `salePrice`, `salePriceText`, `retailPrice` |
| Scrape a Shopify store's products and prices | [shopify-store-catalog-and-pricing-extractor](skills/shopify-store-catalog-and-pricing-extractor/SKILL.md) | `title`, `price`, `compareAtPrice`, `available`, `vendor` |
| Target store directory | [target-store-directory-and-multi-store-pickup-stock-checker](skills/target-store-directory-and-multi-store-pickup-stock-checker/SKILL.md) | `mode`, `storeName`, `city`, `stateCode`, `storePrice` |
| Udemy course catalog | [udemy-course-catalog-and-instructor-finder](skills/udemy-course-catalog-and-instructor-finder/SKILL.md) | `title`, `primaryInstructor`, `avgRating`, `price`, `discountPrice` |
| Walmart, ross | [walmart-store-finder-and-marketplace-seller-scraper](skills/walmart-store-finder-and-marketplace-seller-scraper/SKILL.md) | `source`, `name`, `storeName`, `city`, `phone` |
| Wayfair, pottery barn | [wayfair-pottery-barn-and-dunelm-furniture-price-tracker](skills/wayfair-pottery-barn-and-dunelm-furniture-price-tracker/SKILL.md) | `source`, `siteName`, `price`, `previousPrice`, `ratingValue` |
| World Market product scraper | [world-market-product-scraper](skills/world-market-product-scraper/SKILL.md) | `title`, `price`, `originalPrice`, `saleBadge`, `rating` |
| Yahoo auctions japan live scraper | [yahoo-auctions-japan-keyword-and-category-price-scraper](skills/yahoo-auctions-japan-keyword-and-category-price-scraper/SKILL.md) | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` |

### Real estate

| Job | Skill | Returns |
|---|---|---|
| Apartments.com, ApartmentFinder, zumper | [apartments-com-rental-listing-and-floor-plan-scraper](skills/apartments-com-rental-listing-and-floor-plan-scraper/SKILL.md) | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` |
| CommercialRealEstate.com.au sold, lease listing | [commercialrealestate-com-au-sold-lease-listing-finder](skills/commercialrealestate-com-au-sold-lease-listing-finder/SKILL.md) | `displayableAddress`, `suburb`, `state`, `price`, `mainCategory` |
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
| Airbnb price scraper | [airbnb-stay-finder-nightly-rates-fees-and-availability](skills/airbnb-stay-finder-nightly-rates-fees-and-availability/SKILL.md) | `name`, `nightlyPrice`, `totalPrice`, `rating`, `reviewCount` |
| Booking.com hotel prices for your dates | [booking-com-hotel-price-and-amenity-search-scraper](skills/booking-com-hotel-price-and-amenity-search-scraper/SKILL.md) | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` |

### Jobs and salaries

| Job | Skill | Returns |
|---|---|---|
| Indeed job scraper with salaries | [indeed-global-job-scraper-with-company-salary-reports](skills/indeed-global-job-scraper-with-company-salary-reports/SKILL.md) | `positionName`, `displayTitle`, `company`, `rating`, `salary` |

### Social media and trends

| Job | Skill | Returns |
|---|---|---|
| Amazon prime video catalog, rental prices | [amazon-prime-video-catalog-rental-prices-and-episode-guide](skills/amazon-prime-video-catalog-rental-prices-and-episode-guide/SKILL.md) | `title`, `releaseYear`, `imdbRating`, `amazonRating`, `minRentPrice` |
| B2B lead | [b2b-lead-finder-decision-makers-and-trade-show-exhibitors](skills/b2b-lead-finder-decision-makers-and-trade-show-exhibitors/SKILL.md) | `fullName`, `jobTitle`, `seniority`, `department`, `companyName` |
| DeviantArt artwork search, gallery | [deviantart-artwork-search-gallery-and-trending-feed](skills/deviantart-artwork-search-gallery-and-trending-feed/SKILL.md) | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` |
| EstateSales.net estate scraper | [estatesales-net-estate-and-moving-sale-listings-scraper](skills/estatesales-net-estate-and-moving-sale-listings-scraper/SKILL.md) | `title`, `saleTypeName`, `startDate`, `endDate`, `city` |
| Export Google Trends data | [google-trends-interest-and-related-query-scraper](skills/google-trends-interest-and-related-query-scraper/SKILL.md) | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` |
| Google videos search scraper | [google-videos-search-scraper-videos-tab-and-shorts](skills/google-videos-search-scraper-videos-tab-and-shorts/SKILL.md) | `title`, `platform`, `channelName`, `duration`, `publishedAt` |
| Google X-Ray lead | [google-x-ray-lead-finder-linkedin-and-github-leads](skills/google-x-ray-lead-finder-linkedin-and-github-leads/SKILL.md) | `mode`, `name`, `headline`, `company`, `followerCount` |
| Instagram posts and Reels data | [instagram-posts-and-reels-data-scraper](skills/instagram-posts-and-reels-data-scraper/SKILL.md) | `status`, `post_url`, `username`, `like_count`, `comment_count` |
| Instagram profile scraper | [instagram-profile-scraper-bio-and-posts](skills/instagram-profile-scraper-bio-and-posts/SKILL.md) | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` |
| Instagram transcript scraper | [instagram-transcript-scraper-reels-and-video](skills/instagram-transcript-scraper-reels-and-video/SKILL.md) | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` |
| NetEase Cloud Music scraper | [netease-cloud-music-song-chart-and-playlist-scraper](skills/netease-cloud-music-song-chart-and-playlist-scraper/SKILL.md) | `name`, `artist`, `album`, `rankPosition`, `playlistName` |
| Pexels stock media scraper | [pexels-stock-media-scraper](skills/pexels-stock-media-scraper/SKILL.md) | `title`, `photographerName`, `width`, `height`, `orientation` |
| Pinterest pins, profiles, boards scraper | [pinterest-pins-profiles-boards-and-idea-topics-scraper](skills/pinterest-pins-profiles-boards-and-idea-topics-scraper/SKILL.md) | `title`, `description`, `creatorFollowerCount`, `commentCount`, `likeCount` |
| Recipe & cocktail | [recipe-and-cocktail-finder-delish-epicurious-and-mealdb](skills/recipe-and-cocktail-finder-delish-epicurious-and-mealdb/SKILL.md) | `source`, `name`, `ratingValue`, `totalTimeMinutes`, `recipeYield` |
| Reddit posts and comments scraper | [reddit-multi-mode-scraper-for-posts-comments-and-profiles](skills/reddit-multi-mode-scraper-for-posts-comments-and-profiles/SKILL.md) | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` |
| Snapchat discover publisher show scraper | [snapchat-discover-publisher-show-extractor](skills/snapchat-discover-publisher-show-extractor/SKILL.md) | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` |
| Snapchat topic spotlight feed scraper | [snapchat-topic-spotlight-feed-and-content-tag-extractor](skills/snapchat-topic-spotlight-feed-and-content-tag-extractor/SKILL.md) | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` |
| StockTwits & xueqiu stock sentiment and trending tickers | [stocktwits-ticker-sentiment-and-trending-symbol-feed](skills/stocktwits-ticker-sentiment-and-trending-symbol-feed/SKILL.md) | `source`, `symbol`, `stockName`, `title`, `price` |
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
| Booking.com guest reviews scraper | [booking-com-guest-reviews-and-category-scores-extractor](skills/booking-com-guest-reviews-and-category-scores-extractor/SKILL.md) | `hotelName`, `reviewScore`, `reviewDate`, `reviewTitle`, `likedText` |
| Google store ratings | [google-store-ratings-and-resellerratings-merchant-reviews](skills/google-store-ratings-and-resellerratings-merchant-reviews/SKILL.md) | `source`, `storeName`, `storeDomain`, `storeRating`, `reviewCount` |
| Google workspace marketplace app review scraper | [google-workspace-marketplace-app-review-extractor-by-app-id](skills/google-workspace-marketplace-app-review-extractor-by-app-id/SKILL.md) | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` |
| Houzz & home service pro directory | [houzz-pro-directory-finder-by-city-and-category](skills/houzz-pro-directory-finder-by-city-and-category/SKILL.md) | `source`, `companyName`, `ratingValue`, `reviewCount`, `phoneNumber` |
| IMDb search, charts, reviews scraper | [imdb-top-charts-and-advanced-title-search](skills/imdb-top-charts-and-advanced-title-search/SKILL.md) | `title`, `year`, `rating`, `ratingCount`, `authorRating` |
| RateMDs, healthgrades | [ratemds-patient-review-and-practice-finder](skills/ratemds-patient-review-and-practice-finder/SKILL.md) | `source`, `name`, `providerName`, `rating`, `reviewCount` |
| Steam game reviews scraper | [steam-game-reviews-and-playtime-extractor](skills/steam-game-reviews-and-playtime-extractor/SKILL.md) | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` |
| Yelp business profiles scraper | [yelp-business-search-and-review-scraper](skills/yelp-business-search-and-review-scraper/SKILL.md) | `name`, `rating`, `reviewCount`, `price`, `phone` |
| Zlaté stránky slovak business | [zlate-stranky-slovak-business-and-review-finder](skills/zlate-stranky-slovak-business-and-review-finder/SKILL.md) | `name`, `categories`, `phone`, `rating`, `reviewCount` |

### Other public data

| Job | Skill | Returns |
|---|---|---|
| Airbnb & Booking.com business host and legal contact | [airbnb-and-booking-com-business-host-and-legal-contact-finder](skills/airbnb-and-booking-com-business-host-and-legal-contact-finder/SKILL.md) | `platform`, `businessName`, `hostName`, `city`, `businessPhone` |
| Airline mileage chart redemption rate scraper | [airline-mileage-chart-redemption-rate-scraper](skills/airline-mileage-chart-redemption-rate-scraper/SKILL.md) | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` |
| Amazon careers openings explorer | [amazon-careers-openings-explorer-pay-ranges-locations-and-teams](skills/amazon-careers-openings-explorer-pay-ranges-locations-and-teams/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Any news site article scraper | [any-news-site-article-extractor](skills/any-news-site-article-extractor/SKILL.md) | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` |
| Arbeitnow global job board scraper | [arbeitnow-global-job-board-extractor](skills/arbeitnow-global-job-board-extractor/SKILL.md) | `title`, `company`, `location`, `remote`, `jobTypes` |
| AutoScout24 car search across 9 european markets | [autoscout24-car-search-across-9-european-markets](skills/autoscout24-car-search-across-9-european-markets/SKILL.md) | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` |
| AWS launches, blog posts | [aws-launches-blog-posts-and-service-health-tracker](skills/aws-launches-blog-posts-and-service-health-tracker/SKILL.md) | `headline`, `title`, `service`, `region`, `status` |
| AWS open data registry | [aws-open-data-registry-datasets-s3-arns-and-tutorials](skills/aws-open-data-registry-datasets-s3-arns-and-tutorials/SKILL.md) | `name`, `managedBy`, `updateFrequency`, `resourceCount`, `regionCount` |
| Bulk email deliverability | [bulk-email-deliverability-and-smtp-verification](skills/bulk-email-deliverability-and-smtp-verification/SKILL.md) | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` |
| CENDOJ jurisprudence | [cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text](skills/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text/SKILL.md) | `roj`, `ecli`, `court`, `resolutionDate`, `documentUrl` |
| ChatGPT search answer | [chatgpt-search-answer-and-citation-tracker](skills/chatgpt-search-answer-and-citation-tracker/SKILL.md) | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` |
| Company intent scorer | [company-intent-scorer-hiring-funding-and-news-signals](skills/company-intent-scorer-hiring-funding-and-news-signals/SKILL.md) | `companyName`, `domain`, `grade`, `score`, `priorityFlag` |
| Container, vessel | [multi-carrier-container-and-bill-of-lading-tracker](skills/multi-carrier-container-and-bill-of-lading-tracker/SKILL.md) | `source`, `carrier`, `trackingNumber`, `containerNumber`, `vesselName` |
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
| Google careers job openings scraper | [google-careers-job-openings-and-salary-extractor](skills/google-careers-job-openings-and-salary-extractor/SKILL.md) | `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Google earth location coordinate | [google-earth-location-coordinate-finder](skills/google-earth-location-coordinate-finder/SKILL.md) | `place_name`, `google_place_id`, `latitude`, `longitude`, `elevation_meters` |
| Google Flights fares | [google-flights-fare-and-itinerary-filter-scraper](skills/google-flights-fare-and-itinerary-filter-scraper/SKILL.md) | `source`, `price`, `airline`, `airlineName`, `pitch` |
| Google fonts library metadata scraper | [google-fonts-library-metadata-extractor](skills/google-fonts-library-metadata-extractor/SKILL.md) | `family`, `category`, `isVariable`, `weights`, `subsets` |
| Google image Search results scraper | [google-image-search-results-and-metadata-scraper](skills/google-image-search-results-and-metadata-scraper/SKILL.md) | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |
| Google local services ads provider | [google-local-services-ads-provider-finder](skills/google-local-services-ads-provider-finder/SKILL.md) | `name`, `category`, `rating`, `reviewCount`, `phone` |
| Google Maps geocoder | [google-maps-address-and-coordinate-geocoding-lookup](skills/google-maps-address-and-coordinate-geocoding-lookup/SKILL.md) | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` |
| Google Maps owner updates, offers | [google-maps-owner-updates-offers-and-events-monitor](skills/google-maps-owner-updates-offers-and-events-monitor/SKILL.md) | `status`, `businessName`, `title`, `text`, `publishedAt` |
| Google Maps place data | [google-maps-place-data-and-popular-times-when-available](skills/google-maps-place-data-and-popular-times-when-available/SKILL.md) | `businessName`, `cid`, `phone`, `rating`, `reviewCount` |
| Google Maps related place | [google-maps-related-place-and-competitor-finder](skills/google-maps-related-place-and-competitor-finder/SKILL.md) | `relationMode`, `relationQuery`, `totalScore`, `reviewsCount`, `phone` |
| Google Maps restaurant menu scraper | [google-maps-restaurant-menu-and-popular-dish-extractor](skills/google-maps-restaurant-menu-and-popular-dish-extractor/SKILL.md) | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` |
| Google Maps timezone | [google-maps-timezone-and-local-time-lookup](skills/google-maps-timezone-and-local-time-lookup/SKILL.md) | `mode`, `inputAddress`, `inputLocation`, `placeName`, `formattedAddress` |
| Google Maps transit station lines, alerts | [google-maps-transit-station-lines-alerts-and-departures](skills/google-maps-transit-station-lines-alerts-and-departures/SKILL.md) | `stationName`, `address`, `agencyName`, `lineNames`, `wheelchairAccessibleEntrance` |
| Google maps, OSRM | [google-maps-osrm-and-valhalla-route-and-distance-matrix](skills/google-maps-osrm-and-valhalla-route-and-distance-matrix/SKILL.md) | `source`, `origin`, `destination`, `originResolved`, `destinationResolved` |
| Google my Maps layer | [google-my-maps-layer-and-placemark-exporter](skills/google-my-maps-layer-and-placemark-exporter/SKILL.md) | `status`, `mapTitle`, `name`, `layer`, `coordinateCount` |
| Google News keyword scraper | [google-news-keyword-and-full-text-article-scraper](skills/google-news-keyword-and-full-text-article-scraper/SKILL.md) | `title`, `source`, `domain`, `publishedAt`, `url` |
| Google partners | [google-partners-and-developer-groups-directory](skills/google-partners-and-developer-groups-directory/SKILL.md) | `name`, `country`, `website`, `premier`, `profileUrl` |
| Google Scholar paper scraper | [google-scholar-paper-and-citation-search-scraper](skills/google-scholar-paper-and-citation-search-scraper/SKILL.md) | `title`, `name`, `authors`, `year`, `publication` |
| Google status history | [google-status-history-search-cloud-and-workspace-incidents](skills/google-status-history-search-cloud-and-workspace-incidents/SKILL.md) | `source`, `title`, `begin`, `durationText`, `statusImpact` |
| Google street view panorama | [google-street-view-panorama-and-capture-date-finder](skills/google-street-view-panorama-and-capture-date-finder/SKILL.md) | `mode`, `latitude`, `longitude`, `distanceMeters`, `streetViewUrl` |
| Google translate bulk | [google-translate-bulk-text-dataset-and-language-detection](skills/google-translate-bulk-text-dataset-and-language-detection/SKILL.md) | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` |
| Google travel explore destination deals | [google-travel-explore-destination-deals](skills/google-travel-explore-destination-deals/SKILL.md) | `originCode`, `destinationName`, `country`, `region`, `price` |
| Greenhouse & ATS job board scraper | [greenhouse-ats-job-board-lookup-by-company](skills/greenhouse-ats-job-board-lookup-by-company/SKILL.md) | `source`, `title`, `companySlug`, `companyName`, `location` |
| GulfTalent jobs | [gulftalent-job-listings-across-16-middle-east-markets](skills/gulftalent-job-listings-across-16-middle-east-markets/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Handshake campus jobs scraper | [handshake-campus-jobs-and-employer-showcase-extractor](skills/handshake-campus-jobs-and-employer-showcase-extractor/SKILL.md) | `title`, `company`, `location`, `salary`, `postedDate` |
| Himalayas, Arc.dev | [himalayas-remote-job-finder-with-salary-and-tech-stack](skills/himalayas-remote-job-finder-with-salary-and-tech-stack/SKILL.md) | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` |
| Hiring.cafe job listings scraper | [hiring-cafe-job-listings-and-salary-filter-scraper](skills/hiring-cafe-job-listings-and-salary-filter-scraper/SKILL.md) | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` |
| IMDb trivia, goofs, quotes, locations | [imdb-trivia-goofs-quotes-locations-and-parents-guide](skills/imdb-trivia-goofs-quotes-locations-and-parents-guide/SKILL.md) | `title`, `year`, `section`, `text`, `interestUpVotes` |
| ImportYeti US importer | [importyeti-us-importer-and-global-supplier-search](skills/importyeti-us-importer-and-global-supplier-search/SKILL.md) | `companyName`, `dataset`, `country`, `address`, `totalShipments` |
| Jobicy remote tech scraper | [jobicy-remote-tech-and-it-jobs-scraper](skills/jobicy-remote-tech-and-it-jobs-scraper/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Kiwi.com flight fares scraper | [kiwi-com-flight-fares-and-popular-routes-scraper](skills/kiwi-com-flight-fares-and-popular-routes-scraper/SKILL.md) | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` |
| Lever job board — global scraper | [lever-job-board-postings-by-company-slug](skills/lever-job-board-postings-by-company-slug/SKILL.md) | `title`, `companySlug`, `location`, `salaryText`, `createdAt` |
| local.ch business | [local-ch-business-finder-by-canton-and-category](skills/local-ch-business-finder-by-canton-and-category/SKILL.md) | `name`, `category`, `phone`, `rating`, `reviewCount` |
| Meta careers jobs, teams | [meta-careers-jobs-teams-and-compensation-tracker](skills/meta-careers-jobs-teams-and-compensation-tracker/SKILL.md) | `title`, `teams`, `locationNames`, `datePosted`, `compensationMinimum` |
| MLB stats, statcast scraper | [official-mlb-team-schedule-and-stat-line-scraper](skills/official-mlb-team-schedule-and-stat-line-scraper/SKILL.md) | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` |
| MLB teams, player search | [mlb-teams-player-search-and-season-schedule-lookup](skills/mlb-teams-player-search-and-season-schedule-lookup/SKILL.md) | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` |
| Multi-League sports results, rankings | [multi-league-season-results-and-team-lookup](skills/multi-league-season-results-and-team-lookup/SKILL.md) | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| NCAA stats | [ncaa-stats-and-scores-leaderboards-polls-and-standings](skills/ncaa-stats-and-scores-leaderboards-polls-and-standings/SKILL.md) | `value`, `title`, `rank`, `playerName`, `hasBoxscore` |
| NHTSA VIN decoder, vehicle specs | [nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup](skills/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup/SKILL.md) | `make`, `model`, `modelYear`, `overallRating`, `rating` |
| NPI registry | [npi-registry-and-medicare-provider-lookup-by-specialty](skills/npi-registry-and-medicare-provider-lookup-by-specialty/SKILL.md) | `source`, `npi`, `firstName`, `lastName`, `practicePhone` |
| OP.GG LoL tier list, riot champions | [op-gg-league-of-legends-tier-list-and-win-rate-tracker](skills/op-gg-league-of-legends-tier-list-and-win-rate-tracker/SKILL.md) | `source`, `championName`, `tier`, `tierNumber`, `tierRank` |
| Open source package | [open-source-package-and-vulnerability-lookup-osv-nvd-and-more](skills/open-source-package-and-vulnerability-lookup-osv-nvd-and-more/SKILL.md) | `source`, `name`, `package`, `version`, `severityScore` |
| Open-Meteo weather, air quality, NWS alerts | [open-meteo-weather-air-quality-nws-alerts-and-tides-lookup](skills/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup/SKILL.md) | `source`, `location`, `city`, `state`, `county` |
| Our world in data chart scraper | [our-world-in-data-chart-and-article-extractor](skills/our-world-in-data-chart-and-article-extractor/SKILL.md) | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` |
| Paste site keyword leak | [paste-site-keyword-leak-finder-pastebin-gist-and-more](skills/paste-site-keyword-leak-finder-pastebin-gist-and-more/SKILL.md) | `source`, `title`, `author`, `postedAt`, `matchedKeyword` |
| PriceCharting collector value guide | [pricecharting-game-value-guide-loose-cib-and-graded](skills/pricecharting-game-value-guide-loose-cib-and-graded/SKILL.md) | `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice` |
| PSA, NGC, CGC | [psa-card-grade-population-lookup](skills/psa-card-grade-population-lookup/SKILL.md) | `subject`, `cardNumber`, `variety`, `setName`, `setYear` |
| RemoteOK job board tag | [remoteok-job-board-tag-and-region-filter-tool](skills/remoteok-job-board-tag-and-region-filter-tool/SKILL.md) | `company`, `location`, `salaryMin`, `salaryMax`, `tags` |
| Remotive, RemoteOK | [remotive-remote-job-listings-extractor](skills/remotive-remote-job-listings-extractor/SKILL.md) | `title`, `source`, `companyName`, `category`, `salary` |
| Rozee.pk jobs | [rozee-pk-jobs-search-city-category-and-company](skills/rozee-pk-jobs-search-city-category-and-company/SKILL.md) | `title`, `companyName`, `city`, `salaryText`, `experienceText` |
| Seek.com.au job search | [seek-com-au-job-search-with-salary-and-work-type-filters](skills/seek-com-au-job-search-with-salary-and-work-type-filters/SKILL.md) | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` |
| SimplyHired job search | [simplyhired-job-search-and-salary-parser](skills/simplyhired-job-search-and-salary-parser/SKILL.md) | `title`, `company`, `salary`, `salaryMin`, `salaryMax` |
| Skiplagged route fare | [skiplagged-route-fare-and-booking-provider-finder](skills/skiplagged-route-fare-and-booking-provider-finder/SKILL.md) | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` |
| SofaScore live scores, standings | [sofascore-live-scores-standings-and-team-search-data](skills/sofascore-live-scores-standings-and-team-search-data/SKILL.md) | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| startup.jobs category scraper | [startup-jobs-category-and-keyword-job-scraper](skills/startup-jobs-category-and-keyword-job-scraper/SKILL.md) | `title`, `company`, `location`, `salary`, `postedAt` |
| TEAC & TEAR tax doctrine | [teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria](skills/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria/SKILL.md) | `source`, `tribunal`, `resolutionDate`, `calificacion`, `subject` |
| The conversation academic article | [the-conversation-academic-article-finder](skills/the-conversation-academic-article-finder/SKILL.md) | `title`, `authors`, `publishedAt`, `section`, `articleUrl` |
| Thumbtack pro vetting scraper | [thumbtack-pro-vetting-and-hire-signal-scraper](skills/thumbtack-pro-vetting-and-hire-signal-scraper/SKILL.md) | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` |
| Trading economics, FRED | [trading-economics-market-indicator-and-calendar-scraper](skills/trading-economics-market-indicator-and-calendar-scraper/SKILL.md) | `source`, `name`, `indicatorName`, `metalName`, `priceValue` |
| Traveloka indonesia lodging | [traveloka-indonesia-lodging-and-xperience-articles](skills/traveloka-indonesia-lodging-and-xperience-articles/SKILL.md) | `name`, `title`, `starRating`, `userRating`, `numReviews` |
| Trip.com hotel search | [trip-com-hotel-search-and-nightly-price-finder](skills/trip-com-hotel-search-and-nightly-price-finder/SKILL.md) | `name`, `address`, `starRating`, `rating`, `pricePerNight` |
| TripAdvisor hotel, restaurant | [tripadvisor-hotel-restaurant-and-attraction-finder](skills/tripadvisor-hotel-restaurant-and-attraction-finder/SKILL.md) | `name`, `title`, `rating`, `reviewCount`, `ranking` |
| UK osteopath register scraper | [uk-osteopath-register-gosc-scraper](skills/uk-osteopath-register-gosc-scraper/SKILL.md) | `name`, `registrationNumber`, `practisingStatus`, `statusCategory`, `isPractising` |
| Universal job indexer | [universal-job-indexer-ats-snagajob-reed-and-niche-boards](skills/universal-job-indexer-ats-snagajob-reed-and-niche-boards/SKILL.md) | `source`, `title`, `company`, `platform`, `locations` |
| Unsplash photo search | [unsplash-photo-search-by-topic-collection-and-creator](skills/unsplash-photo-search-by-topic-collection-and-creator/SKILL.md) | `title`, `photographerName`, `orientation`, `width`, `likes` |
| US gas price | [us-gas-price-tracker-by-state-and-metro](skills/us-gas-price-tracker-by-state-and-metro/SKILL.md) | `scope`, `state`, `metro`, `regular`, `priceDate` |
| USAJOBS federal vacancy | [usajobs-federal-vacancy-and-pay-grade-finder](skills/usajobs-federal-vacancy-and-pay-grade-finder/SKILL.md) | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` |
| Vinted, poshmark, depop | [vinted-secondhand-listings-closets-and-seller-feedback](skills/vinted-secondhand-listings-closets-and-seller-feedback/SKILL.md) | `source`, `title`, `price`, `priceAmount`, `priceCurrency` |
| Vrbo destination rental listings scraper | [vrbo-destination-rental-listings-extractor](skills/vrbo-destination-rental-listings-extractor/SKILL.md) | see the Actor page |
| Wallapop listings | [wallapop-listings-by-keyword-item-and-seller](skills/wallapop-listings-by-keyword-item-and-seller/SKILL.md) | `title`, `price`, `condition`, `city`, `views` |
| Waze live traffic | [waze-live-traffic-alerts-jams-and-routes](skills/waze-live-traffic-alerts-jams-and-routes/SKILL.md) | `alertCategory`, `street`, `city`, `country`, `level` |
| We Work Remotely job listings scraper | [we-work-remotely-job-listings-and-salary-extractor](skills/we-work-remotely-job-listings-and-salary-extractor/SKILL.md) | `title`, `company`, `category`, `salary`, `postedAt` |
| Website to markdown scraper | [domain-scoped-site-crawler-for-markdown-datasets](skills/domain-scoped-site-crawler-for-markdown-datasets/SKILL.md) | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |
| Workday careers site job listings scraper | [workday-careers-site-job-listings-extractor](skills/workday-careers-site-job-listings-extractor/SKILL.md) | `title`, `tenant`, `location`, `postedOn` |
| WTA washington trails, hike details | [washington-trails-association-hike-and-trip-report-finder](skills/washington-trails-association-hike-and-trip-report-finder/SKILL.md) | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` |
| Yelp business profile, hours scraper | [yelp-business-profile-hours-and-menu-extractor](skills/yelp-business-profile-hours-and-menu-extractor/SKILL.md) | `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` |

## All skills

Output fields are the Actor's own column names, read from its dataset schema at publish time.

| # | Skill | Platform | Output fields | Short |
|---|---|---|---|---|
| 1 | [Airbnb & Booking.com Business Host and Legal Contact Finder](skills/airbnb-and-booking-com-business-host-and-legal-contact-finder/SKILL.md) | Airbnb | `platform`, `businessName`, `hostName`, `city`, `businessPhone` |  |
| 2 | [Airbnb Stay Finder: Nightly Rates, Fees & Availability](skills/airbnb-stay-finder-nightly-rates-fees-and-availability/SKILL.md) | Airbnb | `name`, `nightlyPrice`, `totalPrice`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/aVEDRMB3vsU) |
| 3 | [Airline Mileage Chart Redemption Rate Scraper](skills/airline-mileage-chart-redemption-rate-scraper/SKILL.md) | Airline | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` | [Watch](https://www.youtube.com/shorts/1cUBzvvUkNk) |
| 4 | [Alibaba RFQ Buyer Request Lead Finder](skills/alibaba-rfq-buyer-request-lead-finder/SKILL.md) | Alibaba | `subject`, `buyerCountry`, `buyerCountryCode`, `quantity`, `quantityUnit` |  |
| 5 | [AliExpress Multi-Region Search, Store & Review Scraper](skills/aliexpress-multi-region-search-store-and-review-scraper/SKILL.md) | AliExpress | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` | [Watch](https://www.youtube.com/shorts/lY2MQAk6oJA) |
| 6 | [Amazon Books, Audible, AbeBooks & More Book Price Data](skills/amazon-books-intelligence-authors-series-and-kindle-deals/SKILL.md) | Amazon | `source`, `title`, `price`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/C_0mHUTCklU) |
| 7 | [Amazon Brand Store Page & Merchandising Crawler](skills/amazon-brand-store-page-and-merchandising-crawler/SKILL.md) | Amazon | `brand`, `pageName`, `asin`, `title`, `url` | [Watch](https://www.youtube.com/shorts/aWrQO_A4nck) |
| 8 | [Amazon Careers Openings Explorer: Pay Ranges, Locations & Teams](skills/amazon-careers-openings-explorer-pay-ranges-locations-and-teams/SKILL.md) | Amazon | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |  |
| 9 | [Amazon Customer Review & Rating Summary Scraper](skills/amazon-customer-review-and-rating-summary-scraper/SKILL.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` | [Watch](https://www.youtube.com/shorts/WhVOks5q4MU) |
| 10 | [Amazon Deals Grid Tracker by Category & Discount](skills/amazon-deals-grid-tracker-by-category-and-discount/SKILL.md) | Amazon | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` | [Watch](https://www.youtube.com/shorts/rbaQJ__OtNg) |
| 11 | [Amazon Live Shoppable Stream & Creator Tracker](skills/amazon-live-shoppable-stream-and-creator-tracker/SKILL.md) | Amazon | `status`, `title`, `creatorName`, `startTime`, `productCount` | [Watch](https://www.youtube.com/shorts/xjXmJb2knZE) |
| 12 | [Amazon Multi-Domain Product Price & Detail Scraper](skills/amazon-multi-domain-product-price-and-detail-scraper/SKILL.md) | Amazon | `title`, `asin`, `price`, `stars`, `reviewsCount` | [Watch](https://www.youtube.com/shorts/SqsDoB0jyD8) |
| 13 | [Amazon Pharmacy Prescription Price & Prime Discount Lookup](skills/amazon-pharmacy-prescription-price-and-prime-discount-lookup/SKILL.md) | Amazon | `drugName`, `strength`, `dosageForm`, `retailPrice`, `primePrice` |  |
| 14 | [Amazon Prime Video Catalog, Rental Prices & Episode Guide](skills/amazon-prime-video-catalog-rental-prices-and-episode-guide/SKILL.md) | Amazon | `title`, `releaseYear`, `imdbRating`, `amazonRating`, `minRentPrice` |  |
| 15 | [Amazon Review Aggregates & Extended History Scraper](skills/amazon-review-aggregates-and-extended-history-scraper/SKILL.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |  |
| 16 | [Amazon Third-Party Seller Discovery & Lead Finder](skills/amazon-third-party-seller-discovery-and-lead-finder/SKILL.md) | Amazon | `sellerName`, `marketplace`, `businessName`, `positiveRatingPercent`, `ratingCountLifetime` |  |
| 17 | [Amazon Wishlist & Registry Scraper](skills/amazon-wishlist-and-registry-scraper/SKILL.md) | Amazon | `title`, `accessClassification`, `asin`, `price`, `rating` | [Watch](https://www.youtube.com/shorts/iUm8vtUsx-4) |
| 18 | [Any News Site Article Extractor: Slashdot, Dezeen & More](skills/any-news-site-article-extractor/SKILL.md) | Any | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` | [Watch](https://www.youtube.com/shorts/FZq-57jyLMk) |
| 19 | [Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals](skills/apartments-com-rental-listing-and-floor-plan-scraper/SKILL.md) | Apartments.com | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/YvLah5jotOg) |
| 20 | [Arbeitnow Global Job Board Extractor](skills/arbeitnow-global-job-board-extractor/SKILL.md) | Arbeitnow | `title`, `company`, `location`, `remote`, `jobTypes` | [Watch](https://www.youtube.com/shorts/PzTPHQU9U8g) |
| 21 | [AutoScout24 Car Search Across 9 European Markets](skills/autoscout24-car-search-across-9-european-markets/SKILL.md) | AutoScout24 | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/1r36QCIaT5w) |
| 22 | [AWS Launches, Blog Posts & Service Health Tracker](skills/aws-launches-blog-posts-and-service-health-tracker/SKILL.md) | AWS | `headline`, `title`, `service`, `region`, `status` |  |
| 23 | [AWS Open Data Registry: Datasets, S3 ARNs & Tutorials](skills/aws-open-data-registry-datasets-s3-arns-and-tutorials/SKILL.md) | AWS | `name`, `managedBy`, `updateFrequency`, `resourceCount`, `regionCount` |  |
| 24 | [B2B Lead Finder: Decision Makers & Trade Show Exhibitors](skills/b2b-lead-finder-decision-makers-and-trade-show-exhibitors/SKILL.md) | B2B | `fullName`, `jobTitle`, `seniority`, `department`, `companyName` | [Watch](https://www.youtube.com/shorts/-gCEl2Gs6ME) |
| 25 | [Bol.com & Coolblue Product Price and Stock Extractor](skills/bol-com-product-search-price-and-stock-extractor/SKILL.md) | Bol.com | `source`, `title`, `price`, `listPrice`, `rating` | [Watch](https://www.youtube.com/shorts/WJTdGkArWLY) |
| 26 | [Booking.com Guest Reviews & Category Scores Extractor](skills/booking-com-guest-reviews-and-category-scores-extractor/SKILL.md) | Booking.com | `hotelName`, `reviewScore`, `reviewDate`, `reviewTitle`, `likedText` |  |
| 27 | [Booking.com Hotel Search & Details Scraper](skills/booking-com-hotel-price-and-amenity-search-scraper/SKILL.md) | Booking.com | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/jQWhZPI54SI) |
| 28 | [Bulk Email Deliverability & SMTP Verification](skills/bulk-email-deliverability-and-smtp-verification/SKILL.md) | Bulk | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` | [Watch](https://www.youtube.com/shorts/1JEKtYkrUQY) |
| 29 | [CENDOJ Jurisprudence Finder: Spanish Court Rulings & Full Text](skills/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text/SKILL.md) | CENDOJ | `roj`, `ecli`, `court`, `resolutionDate`, `documentUrl` |  |
| 30 | [ChatGPT Search Answer & Citation Tracker](skills/chatgpt-search-answer-and-citation-tracker/SKILL.md) | ChatGPT | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` | [Watch](https://www.youtube.com/shorts/iaan2PmjlVg) |
| 31 | [CommercialRealEstate.com.au Sold, Lease Listing Finder](skills/commercialrealestate-com-au-sold-lease-listing-finder/SKILL.md) | CommercialRealEstate.com.au | `displayableAddress`, `suburb`, `state`, `price`, `mainCategory` |  |
| 32 | [Company Intent Scorer: Hiring, Funding & News Signals](skills/company-intent-scorer-hiring-funding-and-news-signals/SKILL.md) | Company | `companyName`, `domain`, `grade`, `score`, `priorityFlag` | [Watch](https://www.youtube.com/shorts/ToA7X4D2VeM) |
| 33 | [Container, Vessel & Freight Tracker: Maersk, MSC & More](skills/multi-carrier-container-and-bill-of-lading-tracker/SKILL.md) | Container, | `source`, `carrier`, `trackingNumber`, `containerNumber`, `vesselName` |  |
| 34 | [Coursera Course & Specialization Catalog Scraper](skills/coursera-course-and-specialization-catalog-scraper/SKILL.md) | Coursera | `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` | [Watch](https://www.youtube.com/shorts/cgWw3sAeIOI) |
| 35 | [Crexi Commercial Real Estate, Office & Coworking Listings](skills/crexi-commercial-property-listings-and-pricing-extractor/SKILL.md) | Crexi | `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` | [Watch](https://www.youtube.com/shorts/Zjhi7zCDPpU) |
| 36 | [CruiseMapper Sailing Search by Destination & Date](skills/cruisemapper-sailing-search-by-destination-and-date/SKILL.md) | CruiseMapper | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` | [Watch](https://www.youtube.com/shorts/0AYPItXppgI) |
| 37 | [Crunchbase News & Funding Coverage Scraper](skills/crunchbase-news-and-funding-coverage-scraper/SKILL.md) | Crunchbase | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` | [Watch](https://www.youtube.com/shorts/lNlGkZZO5Rs) |
| 38 | [Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets](skills/decrypt-crypto-news-finder-by-category-and-keyword/SKILL.md) | Crypto | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` | [Watch](https://www.youtube.com/shorts/9wMkmbVIg3U) |
| 39 | [DeviantArt Artwork Search, Gallery & Trending Feed](skills/deviantart-artwork-search-gallery-and-trending-feed/SKILL.md) | DeviantArt | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` | [Watch](https://www.youtube.com/shorts/PWCUtkVE180) |
| 40 | [DexScreener, GeckoTerminal & Birdeye DEX Token Tracker](skills/dexscreener-token-pair-and-boosted-token-scraper/SKILL.md) | DexScreener | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` | [Watch](https://www.youtube.com/shorts/ZnW67ncXJLQ) |
| 41 | [ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket](skills/espn-scores-standings-teams-and-news-by-league/SKILL.md) | ESPN | `source`, `mode`, `sport`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/3l0-w6FeFis) |
| 42 | [EstateSales.net Estate & Moving Sale Listings Scraper](skills/estatesales-net-estate-and-moving-sale-listings-scraper/SKILL.md) | EstateSales.net | `title`, `saleTypeName`, `startDate`, `endDate`, `city` |  |
| 43 | [EURES, Jobindex & Werk.nl European Job Vacancies](skills/eures-cross-border-job-search-and-vacancy-lookup/SKILL.md) | EURES, | `source`, `title`, `employerName`, `countries`, `salaryText` | [Watch](https://www.youtube.com/shorts/s-50u5Ehi1A) |
| 44 | [Expedia Hotel Rate & Guest Rating Finder](skills/expedia-hotel-rate-and-guest-rating-finder/SKILL.md) | Expedia | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` | [Watch](https://www.youtube.com/shorts/SR9749Rg_YE) |
| 45 | [Facebook Marketplace Listing & Price Extractor](skills/facebook-marketplace-listing-and-price-extractor/SKILL.md) | Facebook Marketplace | `title`, `price`, `city`, `state`, `locationText` |  |
| 46 | [Fiverr Gig & Seller Sitemap Directory Scraper](skills/fiverr-gig-and-seller-sitemap-directory-scraper/SKILL.md) | Fiverr | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` | [Watch](https://www.youtube.com/shorts/JsVKl5TOvJE) |
| 47 | [Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour](skills/malt-freelancer-skill-and-rate-finder/SKILL.md) | Freelancer | `source`, `name`, `headline`, `avgRating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/jCNSmoFHv4s) |
| 48 | [GitLab Careers Job Listings & Company Profile Extractor](skills/gitlab-careers-job-listings-and-company-profile-extractor/SKILL.md) | GitLab | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/quwZz-RlL0I) |
| 49 | [Global B2B Supplier Finder: Kompass, TradeKey & IQS](skills/global-b2b-supplier-finder-by-product-and-country/SKILL.md) | Global | `source`, `companyName`, `phone`, `email`, `price` | [Watch](https://www.youtube.com/shorts/DtERq3LcfPg) |
| 50 | [Global Hospitality Job Finder: Hcareers, Poached & More](skills/hcareers-hotel-and-restaurant-job-finder-by-category/SKILL.md) | Hcareers | `source`, `title`, `employer`, `location`, `category` | [Watch](https://www.youtube.com/shorts/EHgzKl4Rzzw) |
| 51 | [Goodreads, Hardcover & Open Library Book and Author Data](skills/goodreads-book-author-and-listopia-list-scraper/SKILL.md) | Goodreads | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` | [Watch](https://www.youtube.com/shorts/e5x8QW7iaI4) |
| 52 | [Google Careers Job Openings & Salary Extractor](skills/google-careers-job-openings-and-salary-extractor/SKILL.md) | Google | `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` |  |
| 53 | [Google Earth Location Coordinate Finder](skills/google-earth-location-coordinate-finder/SKILL.md) | Google | `place_name`, `google_place_id`, `latitude`, `longitude`, `elevation_meters` |  |
| 54 | [Google Flights Fares with Airline Seat Map & Pitch Data](skills/google-flights-fare-and-itinerary-filter-scraper/SKILL.md) | Google Flights | `source`, `price`, `airline`, `airlineName`, `pitch` | [Watch](https://www.youtube.com/shorts/ntNLhXTe4VE) |
| 55 | [Google Fonts Library Metadata Extractor](skills/google-fonts-library-metadata-extractor/SKILL.md) | Google | `family`, `category`, `isVariable`, `weights`, `subsets` | [Watch](https://www.youtube.com/shorts/tM3zUR3niAc) |
| 56 | [Google Image Search Results & Metadata Scraper](skills/google-image-search-results-and-metadata-scraper/SKILL.md) | Google Search | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |  |
| 57 | [Google Local Services Ads Provider Finder](skills/google-local-services-ads-provider-finder/SKILL.md) | Google | `name`, `category`, `rating`, `reviewCount`, `phone` |  |
| 58 | [Google Maps Geocoder with Postal Code & Census FIPS Lookup](skills/google-maps-address-and-coordinate-geocoding-lookup/SKILL.md) | Google Maps | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` | [Watch](https://www.youtube.com/shorts/-0lOqfJ73XA) |
| 59 | [Google Maps Grid-Based Market Saturation Scanner](skills/google-maps-grid-based-market-saturation-scanner/SKILL.md) | Google Maps | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` | [Watch](https://www.youtube.com/shorts/uom3-Fy_xFk) |
| 60 | [Google Maps Owner Updates, Offers & Events Monitor](skills/google-maps-owner-updates-offers-and-events-monitor/SKILL.md) | Google Maps | `status`, `businessName`, `title`, `text`, `publishedAt` |  |
| 61 | [Google Maps Place Data & Popular Times (When Available)](skills/google-maps-place-data-and-popular-times-when-available/SKILL.md) | Google Maps | `businessName`, `cid`, `phone`, `rating`, `reviewCount` |  |
| 62 | [Google Maps Related Place & Competitor Finder](skills/google-maps-related-place-and-competitor-finder/SKILL.md) | Google Maps | `relationMode`, `relationQuery`, `totalScore`, `reviewsCount`, `phone` |  |
| 63 | [Google Maps Restaurant Menu & Price Scraper](skills/google-maps-restaurant-menu-and-popular-dish-extractor/SKILL.md) | Google Maps | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` | [Watch](https://www.youtube.com/shorts/4QaUxl0V_kY) |
| 64 | [Google Maps Timezone & Local Time Lookup](skills/google-maps-timezone-and-local-time-lookup/SKILL.md) | Google Maps | `mode`, `inputAddress`, `inputLocation`, `placeName`, `formattedAddress` |  |
| 65 | [Google Maps Transit Station Lines, Alerts & Departures](skills/google-maps-transit-station-lines-alerts-and-departures/SKILL.md) | Google Maps | `stationName`, `address`, `agencyName`, `lineNames`, `wheelchairAccessibleEntrance` |  |
| 66 | [Google Maps, OSRM & Valhalla Route and Distance Matrix](skills/google-maps-osrm-and-valhalla-route-and-distance-matrix/SKILL.md) | Google Maps | `source`, `origin`, `destination`, `originResolved`, `destinationResolved` |  |
| 67 | [Google My Maps Layer & Placemark Exporter](skills/google-my-maps-layer-and-placemark-exporter/SKILL.md) | Google Maps | `status`, `mapTitle`, `name`, `layer`, `coordinateCount` |  |
| 68 | [Google News Keyword & Full-Text Article Scraper](skills/google-news-keyword-and-full-text-article-scraper/SKILL.md) | Google News | `title`, `source`, `domain`, `publishedAt`, `url` | [Watch](https://www.youtube.com/shorts/Bjy20zqqfI0) |
| 69 | [Google Partners & Developer Groups Directory](skills/google-partners-and-developer-groups-directory/SKILL.md) | Google | `name`, `country`, `website`, `premier`, `profileUrl` |  |
| 70 | [Google Scholar Paper & Citation Search Scraper](skills/google-scholar-paper-and-citation-search-scraper/SKILL.md) | Google Scholar | `title`, `name`, `authors`, `year`, `publication` | [Watch](https://www.youtube.com/shorts/jtGItT4Ff78) |
| 71 | [Google Shopping & Multi-Source Price Comparison Scraper](skills/google-shopping-price-comparison-and-deal-finder/SKILL.md) | Google Shopping | `source`, `title`, `price`, `rating`, `reviewCount` |  |
| 72 | [Google Status History: Search, Cloud & Workspace Incidents](skills/google-status-history-search-cloud-and-workspace-incidents/SKILL.md) | Google Search | `source`, `title`, `begin`, `durationText`, `statusImpact` | [Watch](https://www.youtube.com/shorts/GrX-Qwv53Tk) |
| 73 | [Google Store Ratings & ResellerRatings Merchant Reviews](skills/google-store-ratings-and-resellerratings-merchant-reviews/SKILL.md) | Google | `source`, `storeName`, `storeDomain`, `storeRating`, `reviewCount` |  |
| 74 | [Google Street View Panorama & Capture Date Finder](skills/google-street-view-panorama-and-capture-date-finder/SKILL.md) | Google | `mode`, `latitude`, `longitude`, `distanceMeters`, `streetViewUrl` |  |
| 75 | [Google Translate Bulk: Text, Dataset & Language Detection](skills/google-translate-bulk-text-dataset-and-language-detection/SKILL.md) | Google | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` | [Watch](https://www.youtube.com/shorts/butstUaTw4I) |
| 76 | [Google Travel Explore Destination Deals](skills/google-travel-explore-destination-deals/SKILL.md) | Google | `originCode`, `destinationName`, `country`, `region`, `price` |  |
| 77 | [Google Trends Interest & Related Query Scraper](skills/google-trends-interest-and-related-query-scraper/SKILL.md) | Google Trends | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` | [Watch](https://www.youtube.com/shorts/gDZBpA25UB8) |
| 78 | [Google Videos Search Scraper: Videos Tab & Shorts](skills/google-videos-search-scraper-videos-tab-and-shorts/SKILL.md) | Google | `title`, `platform`, `channelName`, `duration`, `publishedAt` |  |
| 79 | [Google Workspace Marketplace App Review Extractor](skills/google-workspace-marketplace-app-review-extractor-by-app-id/SKILL.md) | Google | `appName`, `rating`, `reviewText`, `reviewDate`, `reviewerName` | [Watch](https://www.youtube.com/shorts/HsSSxfYWOAk) |
| 80 | [Google X-Ray Lead Finder: LinkedIn & GitHub Leads](skills/google-x-ray-lead-finder-linkedin-and-github-leads/SKILL.md) | LinkedIn | `mode`, `name`, `headline`, `company`, `followerCount` |  |
| 81 | [Greenhouse & ATS Job Board Scraper: Open Roles by Company](skills/greenhouse-ats-job-board-lookup-by-company/SKILL.md) | Greenhouse | `source`, `title`, `companySlug`, `companyName`, `location` |  |
| 82 | [GulfTalent Jobs & Salary Benchmarks](skills/gulftalent-job-listings-across-16-middle-east-markets/SKILL.md) | GulfTalent | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/QleqU-hmQcI) |
| 83 | [Handshake Campus Jobs & Employer Showcase Extractor](skills/handshake-campus-jobs-and-employer-showcase-extractor/SKILL.md) | Handshake | `title`, `company`, `location`, `salary`, `postedDate` | [Watch](https://www.youtube.com/shorts/P8pIw6mEL2I) |
| 84 | [HiBid & Auction House Lots: Christie's, Sotheby's & more](skills/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more/SKILL.md) | HiBid | `source`, `title`, `auctionTitle`, `auctioneerName`, `soldPrice` |  |
| 85 | [Himalayas, Arc.dev & More Remote Tech Jobs with Salaries](skills/himalayas-remote-job-finder-with-salary-and-tech-stack/SKILL.md) | Himalayas | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` | [Watch](https://www.youtube.com/shorts/OwuknGY8obI) |
| 86 | [Hiring.cafe Job Listings & Salary Filter Scraper](skills/hiring-cafe-job-listings-and-salary-filter-scraper/SKILL.md) | Hiring.cafe | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/XzfG5AZIakk) |
| 87 | [Houzz & Home Service Pro Directory: Reviews and Contacts](skills/houzz-pro-directory-finder-by-city-and-category/SKILL.md) | Houzz | `source`, `companyName`, `ratingValue`, `reviewCount`, `phoneNumber` |  |
| 88 | [IKEA Multi-Country Product Catalog Extractor](skills/ikea-multi-country-product-catalog-extractor/SKILL.md) | IKEA | `name`, `typeName`, `price`, `rating`, `ratingCount` | [Watch](https://www.youtube.com/shorts/xa7JuBJ6dZQ) |
| 89 | [IMDb Search, Charts, Reviews & Episodes Scraper](skills/imdb-top-charts-and-advanced-title-search/SKILL.md) | IMDb | `title`, `year`, `rating`, `ratingCount`, `authorRating` | [Watch](https://www.youtube.com/shorts/DyN3DKQzLEk) |
| 90 | [IMDb Trivia, Goofs, Quotes, Locations & Parents Guide](skills/imdb-trivia-goofs-quotes-locations-and-parents-guide/SKILL.md) | IMDb | `title`, `year`, `section`, `text`, `interestUpVotes` |  |
| 91 | [ImportYeti US Importer & Global Supplier Search](skills/importyeti-us-importer-and-global-supplier-search/SKILL.md) | ImportYeti | `companyName`, `dataset`, `country`, `address`, `totalShipments` | [Watch](https://www.youtube.com/shorts/tova28w1KgU) |
| 92 | [Indeed Global Job Scraper with Company Salary Reports](skills/indeed-global-job-scraper-with-company-salary-reports/SKILL.md) | Indeed | `positionName`, `displayTitle`, `company`, `rating`, `salary` | [Watch](https://www.youtube.com/shorts/33f3pNEO6Oc) |
| 93 | [Instagram Posts & Reels Data Scraper](skills/instagram-posts-and-reels-data-scraper/SKILL.md) | Instagram | `status`, `post_url`, `username`, `like_count`, `comment_count` | [Watch](https://www.youtube.com/shorts/-nIeo_RmQdw) |
| 94 | [Instagram Profile Scraper - Bio & Posts](skills/instagram-profile-scraper-bio-and-posts/SKILL.md) | Instagram | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` | [Watch](https://www.youtube.com/shorts/nzKBrC6H3rc) |
| 95 | [Instagram Transcript Scraper - Reels & Video](skills/instagram-transcript-scraper-reels-and-video/SKILL.md) | Instagram | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/sQqDEfzBX8A) |
| 96 | [Jobicy Remote Tech and IT Jobs Scraper](skills/jobicy-remote-tech-and-it-jobs-scraper/SKILL.md) | Jobicy | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/xrWHTI4sdVM) |
| 97 | [Kiwi.com Flight Fares & Popular Routes Scraper](skills/kiwi-com-flight-fares-and-popular-routes-scraper/SKILL.md) | Kiwi.com | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` | [Watch](https://www.youtube.com/shorts/cRfYPHknITE) |
| 98 | [Lever Job Board Scraper — Global & EU Boards](skills/lever-job-board-postings-by-company-slug/SKILL.md) | Lever | `title`, `companySlug`, `location`, `salaryText`, `createdAt` | [Watch](https://www.youtube.com/shorts/Fj8lsPbASu0) |
| 99 | [Local Business Lead Finder: Google Maps, Hotfrog & Open Data](skills/local-business-lead-finder-google-maps-hotfrog-and-open-data/SKILL.md) | Google Maps | `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` | [Watch](https://www.youtube.com/shorts/ofD2844kDPQ) |
| 100 | [local.ch Business Finder by Canton & Category](skills/local-ch-business-finder-by-canton-and-category/SKILL.md) | local.ch | `name`, `category`, `phone`, `rating`, `reviewCount` |  |
| 101 | [Lowe's, Menards, Toolstation & OBI Home Improvement Prices](skills/lowe-s-price-stock-and-specification-scraper/SKILL.md) | Lowe's | `source`, `title`, `price`, `originalPrice`, `rating` | [Watch](https://www.youtube.com/shorts/9XQOM-dOnq4) |
| 102 | [Meta Careers Jobs, Teams & Compensation Tracker](skills/meta-careers-jobs-teams-and-compensation-tracker/SKILL.md) | Meta | `title`, `teams`, `locationNames`, `datePosted`, `compensationMinimum` |  |
| 103 | [MLB Stats, Statcast & FanGraphs Leaderboard Scraper](skills/official-mlb-team-schedule-and-stat-line-scraper/SKILL.md) | MLB | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` | [Watch](https://www.youtube.com/shorts/srC1eEWh3HA) |
| 104 | [MLB Teams, Player Search & Season Schedule Lookup](skills/mlb-teams-player-search-and-season-schedule-lookup/SKILL.md) | MLB | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` | [Watch](https://www.youtube.com/shorts/4VOTofCYCmk) |
| 105 | [Multi-League Sports Results, Rankings & Odds Lookup](skills/multi-league-season-results-and-team-lookup/SKILL.md) | Multi-League | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/-_kZpsDWfXw) |
| 106 | [NCAA Stats & Scores: Leaderboards, Polls & Standings](skills/ncaa-stats-and-scores-leaderboards-polls-and-standings/SKILL.md) | NCAA | `value`, `title`, `rank`, `playerName`, `hasBoxscore` | [Watch](https://www.youtube.com/shorts/vvaGMFD_zL0) |
| 107 | [NetEase Cloud Music Scraper: Songs, Charts & Comments](skills/netease-cloud-music-song-chart-and-playlist-scraper/SKILL.md) | NetEase Cloud Music | `name`, `artist`, `album`, `rankPosition`, `playlistName` | [Watch](https://www.youtube.com/shorts/k3LbS3Z4Eqc) |
| 108 | [New Jersey Business Registry Lookup & Name Checker](skills/new-jersey-business-registry-lookup-and-name-checker/SKILL.md) | NJ business registry | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` | [Watch](https://www.youtube.com/shorts/tGV77V4rMqk) |
| 109 | [NHTSA VIN Decoder, Vehicle Specs & MPG Lookup](skills/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup/SKILL.md) | NHTSA | `make`, `model`, `modelYear`, `overallRating`, `rating` |  |
| 110 | [NPI Registry & Medicare Provider Lookup by Specialty](skills/npi-registry-and-medicare-provider-lookup-by-specialty/SKILL.md) | NPI | `source`, `npi`, `firstName`, `lastName`, `practicePhone` |  |
| 111 | [OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats](skills/op-gg-league-of-legends-tier-list-and-win-rate-tracker/SKILL.md) | OP.GG | `source`, `championName`, `tier`, `tierNumber`, `tierRank` | [Watch](https://www.youtube.com/shorts/8n_zHdGyO-4) |
| 112 | [Open Source Package & Vulnerability Lookup: OSV, NVD & More](skills/open-source-package-and-vulnerability-lookup-osv-nvd-and-more/SKILL.md) | Open | `source`, `name`, `package`, `version`, `severityScore` |  |
| 113 | [Open-Meteo Weather, Air Quality, NWS Alerts & Tides Lookup](skills/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup/SKILL.md) | Open-Meteo | `source`, `location`, `city`, `state`, `county` |  |
| 114 | [Our World in Data Chart & Article Extractor](skills/our-world-in-data-chart-and-article-extractor/SKILL.md) | Our | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` | [Watch](https://www.youtube.com/shorts/xuD__9J05do) |
| 115 | [Paste Site Keyword Leak Finder (Pastebin, Gist & More)](skills/paste-site-keyword-leak-finder-pastebin-gist-and-more/SKILL.md) | Paste | `source`, `title`, `author`, `postedAt`, `matchedKeyword` |  |
| 116 | [Petrovich & Lemanapro Building Materials Price Scraper](skills/petrovich-and-lemanapro-building-materials-price-scraper/SKILL.md) | Petrovich | `source`, `title`, `price`, `brand`, `sku` |  |
| 117 | [Pexels Stock Media Scraper](skills/pexels-stock-media-scraper/SKILL.md) | Pexels | `title`, `photographerName`, `width`, `height`, `orientation` | [Watch](https://www.youtube.com/shorts/8eZdJt-fTS0) |
| 118 | [Pinterest Pins, Profiles, Boards & Idea Topics Scraper](skills/pinterest-pins-profiles-boards-and-idea-topics-scraper/SKILL.md) | Pinterest | `title`, `description`, `creatorFollowerCount`, `commentCount`, `likeCount` |  |
| 119 | [Pinterest Search Demand & Keyword Insights](skills/pinterest-trending-topics-and-shopping-category-scraper/SKILL.md) | Pinterest | `term`, `title`, `name`, `region`, `rank` | [Watch](https://www.youtube.com/shorts/14Wbs-96RPg) |
| 120 | [PriceCharting Collector Value Guide: Games, Cards & Comics](skills/pricecharting-game-value-guide-loose-cib-and-graded/SKILL.md) | PriceCharting | `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice` | [Watch](https://www.youtube.com/shorts/BpVfCFRMgDc) |
| 121 | [Property Finder MENA Listings & Brokerage Contacts](skills/property-finder-mena-listings-and-agent-contact-extractor/SKILL.md) | Property Finder | `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` | [Watch](https://www.youtube.com/shorts/ExDie33zpoE) |
| 122 | [PSA, NGC, CGC & PMG Graded Collectible Population Lookup](skills/psa-card-grade-population-lookup/SKILL.md) | PSA, | `subject`, `cardNumber`, `variety`, `setName`, `setYear` | [Watch](https://www.youtube.com/shorts/DGsjqR6TqJM) |
| 123 | [RateMDs, Healthgrades & Therapist Directory Review Finder](skills/ratemds-patient-review-and-practice-finder/SKILL.md) | RateMDs, | `source`, `name`, `providerName`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/wLv0kE08pBI) |
| 124 | [Recipe & Cocktail Finder: Delish, Epicurious & MealDB](skills/recipe-and-cocktail-finder-delish-epicurious-and-mealdb/SKILL.md) | Recipe | `source`, `name`, `ratingValue`, `totalTimeMinutes`, `recipeYield` |  |
| 125 | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](skills/reddit-multi-mode-scraper-for-posts-comments-and-profiles/SKILL.md) | Reddit | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` | [Watch](https://www.youtube.com/shorts/3TmxkUNaB0U) |
| 126 | [RemoteOK Job Board Tag & Region Filter Tool](skills/remoteok-job-board-tag-and-region-filter-tool/SKILL.md) | RemoteOK | `company`, `location`, `salaryMin`, `salaryMax`, `tags` | [Watch](https://www.youtube.com/shorts/f_fiQonRv2U) |
| 127 | [Remotive, RemoteOK & WWR Remote Job Finder](skills/remotive-remote-job-listings-extractor/SKILL.md) | Remotive, | `title`, `source`, `companyName`, `category`, `salary` | [Watch](https://www.youtube.com/shorts/AjZAnkYAjJE) |
| 128 | [Rozee.pk Jobs: Search, City, Category & Company](skills/rozee-pk-jobs-search-city-category-and-company/SKILL.md) | Rozee.pk | `title`, `companyName`, `city`, `salaryText`, `experienceText` |  |
| 129 | [Seek.com.au Job Search with Salary & Work-Type Filters](skills/seek-com-au-job-search-with-salary-and-work-type-filters/SKILL.md) | Seek.com.au | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` | [Watch](https://www.youtube.com/shorts/RnAktOn7kOE) |
| 130 | [Shein Homepage & Home Feed Scraper](skills/shein-homepage-featured-products-scraper/SKILL.md) | Shein | `title`, `url`, `salePrice`, `salePriceText`, `retailPrice` | [Watch](https://www.youtube.com/shorts/v49XzsQ6pEg) |
| 131 | [Shopify Store Catalog & Pricing Extractor](skills/shopify-store-catalog-and-pricing-extractor/SKILL.md) | Shopify | `title`, `price`, `compareAtPrice`, `available`, `vendor` | [Watch](https://www.youtube.com/shorts/398NV7q-K6w) |
| 132 | [SimplyHired Job Search & Salary Parser](skills/simplyhired-job-search-and-salary-parser/SKILL.md) | SimplyHired | `title`, `company`, `salary`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/2DgY4KaZdxE) |
| 133 | [Skiplagged Route Fare & Booking Provider Finder](skills/skiplagged-route-fare-and-booking-provider-finder/SKILL.md) | Skiplagged | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` | [Watch](https://www.youtube.com/shorts/bDwdFhoy6lQ) |
| 134 | [Snapchat Discover Publisher Show Extractor](skills/snapchat-discover-publisher-show-extractor/SKILL.md) | Snapchat | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` | [Watch](https://www.youtube.com/shorts/sKAG0of-EC4) |
| 135 | [Snapchat Topic Spotlight Feed & Content Tag Extractor](skills/snapchat-topic-spotlight-feed-and-content-tag-extractor/SKILL.md) | Snapchat | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` | [Watch](https://www.youtube.com/shorts/8X4vE4jUEWo) |
| 136 | [SofaScore Live Scores, Standings & Match Data](skills/sofascore-live-scores-standings-and-team-search-data/SKILL.md) | SofaScore | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/qMmkq9VlH8k) |
| 137 | [startup.jobs Category & Keyword Job Scraper](skills/startup-jobs-category-and-keyword-job-scraper/SKILL.md) | startup.jobs | `title`, `company`, `location`, `salary`, `postedAt` | [Watch](https://www.youtube.com/shorts/SOMB7J9-Iak) |
| 138 | [Steam Game Reviews & Playtime Extractor](skills/steam-game-reviews-and-playtime-extractor/SKILL.md) | Steam | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` | [Watch](https://www.youtube.com/shorts/SPN2mTIbS5M) |
| 139 | [StockTwits & Xueqiu Stock Sentiment and Trending Tickers](skills/stocktwits-ticker-sentiment-and-trending-symbol-feed/SKILL.md) | StockTwits | `source`, `symbol`, `stockName`, `title`, `price` | [Watch](https://www.youtube.com/shorts/Xv7gw9VMcEc) |
| 140 | [Target Store Directory & Multi-Store Pickup Stock Checker](skills/target-store-directory-and-multi-store-pickup-stock-checker/SKILL.md) | Target | `mode`, `storeName`, `city`, `stateCode`, `storePrice` |  |
| 141 | [TEAC & TEAR Tax Doctrine Finder: Spanish Tax Rulings & Criteria](skills/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria/SKILL.md) | TEAC | `source`, `tribunal`, `resolutionDate`, `calificacion`, `subject` |  |
| 142 | [The Conversation Academic Article Finder](skills/the-conversation-academic-article-finder/SKILL.md) | The | `title`, `authors`, `publishedAt`, `section`, `articleUrl` | [Watch](https://www.youtube.com/shorts/d_ckrRLxNxQ) |
| 143 | [Threads Public Post, Reply & Profile Data Extractor](skills/threads-public-post-reply-and-profile-data-extractor/SKILL.md) | Threads | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` | [Watch](https://www.youtube.com/shorts/VrUu5YRxyMo) |
| 144 | [Thumbtack Pro Vetting & Hire Signal Scraper](skills/thumbtack-pro-vetting-and-hire-signal-scraper/SKILL.md) | Thumbtack | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` | [Watch](https://www.youtube.com/shorts/zVHuEmGEoNE) |
| 145 | [TikTok DSA Ads Transparency Library Scraper](skills/tiktok-dsa-ads-transparency-library-scraper/SKILL.md) | TikTok | `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` | [Watch](https://www.youtube.com/shorts/1UPfWnMYNCE) |
| 146 | [TikTok Explore Feed Trending Post Scraper](skills/tiktok-explore-feed-trending-post-scraper/SKILL.md) | TikTok | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` | [Watch](https://www.youtube.com/shorts/EfkUb9StRys) |
| 147 | [TikTok Hashtag Momentum & Top Creator Tracker](skills/tiktok-hashtag-momentum-and-top-creator-tracker/SKILL.md) | TikTok | `rankIndex`, `hashtagName`, `publishCnt`, `vv` | [Watch](https://www.youtube.com/shorts/C3buLaYtlGg) |
| 148 | [TikTok Keyword Discovery — Videos, Photos, Hashtags & Creators](skills/tiktok-keyword-search-and-discovery-scraper/SKILL.md) | TikTok | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |  |
| 149 | [TikTok Post & Slideshow Detail Scraper](skills/tiktok-post-and-slideshow-detail-scraper/SKILL.md) | TikTok | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/ec-4Qn_JBjI) |
| 150 | [TikTok Verified Mention Tracker](skills/tiktok-verified-mention-tracker/SKILL.md) | TikTok | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` | [Watch](https://www.youtube.com/shorts/06JYF6pVjgE) |
| 151 | [Trading Economics, FRED & Scrap Metal Price Data](skills/trading-economics-market-indicator-and-calendar-scraper/SKILL.md) | Trading Economics | `source`, `name`, `indicatorName`, `metalName`, `priceValue` | [Watch](https://www.youtube.com/shorts/RkCCLYJi_8Y) |
| 152 | [Traveloka Indonesia Lodging & Xperience Articles](skills/traveloka-indonesia-lodging-and-xperience-articles/SKILL.md) | Traveloka | `name`, `title`, `starRating`, `userRating`, `numReviews` | [Watch](https://www.youtube.com/shorts/dIzPWENXIU0) |
| 153 | [Trip.com Hotel Search & Nightly Price Finder](skills/trip-com-hotel-search-and-nightly-price-finder/SKILL.md) | Trip.com | `name`, `address`, `starRating`, `rating`, `pricePerNight` | [Watch](https://www.youtube.com/shorts/L7Fxc14pbkU) |
| 154 | [TripAdvisor Hotel, Restaurant & Attraction Finder](skills/tripadvisor-hotel-restaurant-and-attraction-finder/SKILL.md) | TripAdvisor | `name`, `title`, `rating`, `reviewCount`, `ranking` | [Watch](https://www.youtube.com/shorts/3i9W8Dz2Sf4) |
| 155 | [Twitch Live Stream, Channel & VOD Metadata Extractor](skills/twitch-live-stream-channel-and-vod-metadata-extractor/SKILL.md) | Twitch | `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/Z310zru69Lk) |
| 156 | [Udemy Course Catalog & Instructor Finder](skills/udemy-course-catalog-and-instructor-finder/SKILL.md) | Udemy | `title`, `primaryInstructor`, `avgRating`, `price`, `discountPrice` |  |
| 157 | [UK Osteopath Register (GOsC) Scraper](skills/uk-osteopath-register-gosc-scraper/SKILL.md) | UK | `name`, `registrationNumber`, `practisingStatus`, `statusCategory`, `isPractising` |  |
| 158 | [Universal Job Indexer: ATS, Snagajob, Reed & Niche Boards](skills/universal-job-indexer-ats-snagajob-reed-and-niche-boards/SKILL.md) | Universal | `source`, `title`, `company`, `platform`, `locations` |  |
| 159 | [Unsplash Photo Search by Topic, Collection & Creator](skills/unsplash-photo-search-by-topic-collection-and-creator/SKILL.md) | Unsplash | `title`, `photographerName`, `orientation`, `width`, `likes` | [Watch](https://www.youtube.com/shorts/X227KkxNLKE) |
| 160 | [US Gas Price Tracker by State & Metro](skills/us-gas-price-tracker-by-state-and-metro/SKILL.md) | US | `scope`, `state`, `metro`, `regular`, `priceDate` | [Watch](https://www.youtube.com/shorts/vk5zArCYqg0) |
| 161 | [US Walkability, Transit & Bike Score Extractor](skills/us-walkability-transit-and-bike-score-extractor/SKILL.md) | Walk Score | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` | [Watch](https://www.youtube.com/shorts/yCT9c3LRopU) |
| 162 | [USAJOBS Federal Vacancy & Pay Grade Finder](skills/usajobs-federal-vacancy-and-pay-grade-finder/SKILL.md) | USAJOBS | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/Rv496geYbdg) |
| 163 | [Username Search & Cross-Platform Identity Resolution](skills/username-search-and-cross-platform-identity-resolution/SKILL.md) | Username | `username`, `foundCount`, `verifiedCount`, `checkedCount` | [Watch](https://www.youtube.com/shorts/5BiPc08D-UE) |
| 164 | [Video Discovery: Dailymotion, TED, Vimeo, YouTube & More](skills/dailymotion-video-discovery-by-topic-and-channel/SKILL.md) | YouTube | `source`, `title`, `ownerUsername`, `views`, `likes` |  |
| 165 | [Vinted, Poshmark, Depop & Mercari Resale Listings](skills/vinted-secondhand-listings-closets-and-seller-feedback/SKILL.md) | Vinted | `source`, `title`, `price`, `priceAmount`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/VCHAQHB6-D8) |
| 166 | [VivaReal Brazil Real Estate Listings by City & Price](skills/vivareal-colombia-real-estate-listings-by-city-and-price/SKILL.md) | VivaReal | `title`, `price`, `condoFee`, `area`, `totalArea` | [Watch](https://www.youtube.com/shorts/F1klh4jCh3Q) |
| 167 | [Vrbo Destination Rental Listings Extractor](skills/vrbo-destination-rental-listings-extractor/SKILL.md) | Vrbo |  | [Watch](https://www.youtube.com/shorts/AI7QWQE1hKU) |
| 168 | [Wallapop Listings by Keyword, Item & Seller](skills/wallapop-listings-by-keyword-item-and-seller/SKILL.md) | Wallapop | `title`, `price`, `condition`, `city`, `views` | [Watch](https://www.youtube.com/shorts/EJCzy_P_cWk) |
| 169 | [Walmart, Ross & Grocery Outlet Store Locator and Sellers](skills/walmart-store-finder-and-marketplace-seller-scraper/SKILL.md) | Walmart | `source`, `name`, `storeName`, `city`, `phone` | [Watch](https://www.youtube.com/shorts/TDuEw8PwtnA) |
| 170 | [Wayfair, Pottery Barn & Dunelm Furniture Price Tracker](skills/wayfair-pottery-barn-and-dunelm-furniture-price-tracker/SKILL.md) | Wayfair, | `source`, `siteName`, `price`, `previousPrice`, `ratingValue` | [Watch](https://www.youtube.com/shorts/pz8LDjzt3jw) |
| 171 | [Waze Live Traffic: Alerts, Jams & Routes](skills/waze-live-traffic-alerts-jams-and-routes/SKILL.md) | Waze | `alertCategory`, `street`, `city`, `country`, `level` |  |
| 172 | [We Work Remotely Job Listings & Salary Extractor](skills/we-work-remotely-job-listings-and-salary-extractor/SKILL.md) | We Work Remotely | `title`, `company`, `category`, `salary`, `postedAt` | [Watch](https://www.youtube.com/shorts/aJWSYR7WvXE) |
| 173 | [Website Contact Page Email & Phone Crawler](skills/website-contact-page-email-and-phone-crawler/SKILL.md) | Any website | `websiteUrl`, `status`, `emails`, `primaryEmail`, `phones` | [Watch](https://www.youtube.com/shorts/MHdeuiVwMZA) |
| 174 | [Website Crawler to Markdown with SEO Metadata & Tech Stack](skills/domain-scoped-site-crawler-for-markdown-datasets/SKILL.md) | Website | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |  |
| 175 | [Workday Careers Site Job Listings Extractor](skills/workday-careers-site-job-listings-extractor/SKILL.md) | Workday | `title`, `tenant`, `location`, `postedOn` | [Watch](https://www.youtube.com/shorts/cP29fxKOpvM) |
| 176 | [World Market Product Scraper](skills/world-market-product-scraper/SKILL.md) | World Market | `title`, `price`, `originalPrice`, `saleBadge`, `rating` | [Watch](https://www.youtube.com/shorts/Fkk6_86DIpM) |
| 177 | [WTA Washington Trails, Hike Details & Trip Reports](skills/washington-trails-association-hike-and-trip-report-finder/SKILL.md) | WTA | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/0sgh1HcSZeM) |
| 178 | [X Broadcast Viewer History & Replay Link Scraper](skills/x-broadcast-viewer-history-and-replay-link-scraper/SKILL.md) | X | `title`, `state`, `broadcaster.username`, `viewersNow`, `viewersTotal` | [Watch](https://www.youtube.com/shorts/qz4_2L_skN8) |
| 179 | [X Post, Reply & Engaged Audience Lookup by Link or ID](skills/x-post-reply-and-profile-lookup-by-link-or-id/SKILL.md) | X | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/KNhmHdh3ySA) |
| 180 | [Yahoo Auctions Japan Live & Sold Auction Scraper](skills/yahoo-auctions-japan-keyword-and-category-price-scraper/SKILL.md) | Yahoo | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` | [Watch](https://www.youtube.com/shorts/FZOnl38BKOc) |
| 181 | [Yelp Business Profile, Hours & Menu Extractor](skills/yelp-business-profile-hours-and-menu-extractor/SKILL.md) | Yelp | `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` | [Watch](https://www.youtube.com/shorts/DgvlRzMA0Bo) |
| 182 | [Yelp Business Profiles & Review History Extractor](skills/yelp-business-search-and-review-scraper/SKILL.md) | Yelp | `name`, `rating`, `reviewCount`, `price`, `phone` | [Watch](https://www.youtube.com/shorts/5-c0S5bTA0I) |
| 183 | [YouTube Caption & Whisper AI Transcript Extractor](skills/youtube-caption-and-whisper-ai-transcript-extractor/SKILL.md) | YouTube | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` |  |
| 184 | [YouTube Channel Contact Email Finder](skills/youtube-channel-contact-email-finder/SKILL.md) | YouTube | `handle`, `name`, `url`, `primaryEmail`, `emails` | [Watch](https://www.youtube.com/shorts/3zo7idHTMJA) |
| 185 | [YouTube Channel Video Catalog & Profile Scraper](skills/youtube-channel-video-catalog-and-profile-scraper/SKILL.md) | YouTube | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` | [Watch](https://www.youtube.com/shorts/xDHs0bY3IkI) |
| 186 | [YouTube Community Posts, Polls & Comments Scraper](skills/youtube-community-tab-post-and-poll-scraper/SKILL.md) | YouTube | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/1C7fkD7-Irg) |
| 187 | [YouTube Search Results & Entity Type Scraper](skills/youtube-search-results-and-entity-type-scraper/SKILL.md) | YouTube | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` | [Watch](https://www.youtube.com/shorts/cENEfxTSy1Y) |
| 188 | [YouTube Trending Feed Extractor by Category & Market](skills/youtube-trending-feed-extractor-by-category-and-market/SKILL.md) | YouTube | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/IntXPE8numc) |
| 189 | [YouTube Video Comment & Reply Thread Scraper](skills/youtube-video-comment-and-reply-thread-scraper/SKILL.md) | YouTube | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` |  |
| 190 | [YouTube Video Metadata & Chapter Extractor](skills/youtube-video-metadata-and-chapter-extractor/SKILL.md) | YouTube | `url`, `title`, `viewCount`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/7aje3REbe24) |
| 191 | [Zillow County Home Value Trends — ZHVI 6 & 12-Month Change](skills/zillow-research-county-home-value-trend-scraper/SKILL.md) | Zillow | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` | [Watch](https://www.youtube.com/shorts/ZHpo1ej5zvc) |
| 192 | [Zillow Distressed Property Finder by City or ZIP](skills/zillow-distressed-property-finder-by-city-or-zip/SKILL.md) | Zillow | `url`, `address`, `city`, `state`, `price` | [Watch](https://www.youtube.com/shorts/4Km7Xc_ex-w) |
| 193 | [Zillow For-Sale, Rent & Sold Listing Extractor](skills/zillow-for-sale-rent-and-sold-listing-extractor/SKILL.md) | Zillow | `address`, `price`, `soldPrice`, `beds`, `baths` | [Watch](https://www.youtube.com/shorts/bNjKOMdRlSY) |
| 194 | [Zillow Upcoming Open House Finder by City or ZIP](skills/zillow-upcoming-open-house-finder-by-city-or-zip/SKILL.md) | Zillow | `startDateTime`, `endDateTime`, `address`, `city`, `price` | [Watch](https://www.youtube.com/shorts/tAyaRqw55ow) |
| 195 | [Zlaté stránky Slovak Business & Review Finder](skills/zlate-stranky-slovak-business-and-review-finder/SKILL.md) | Zlaté | `name`, `categories`, `phone`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/o7QvcSSIMWA) |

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
