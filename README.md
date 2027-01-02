# Scraping Skills

Agent skills (SKILL.md) for Claude Code and other agents that pull public web data from Google Maps, Amazon, Shopify, Zillow, Airbnb, Indeed, TikTok, Reddit and 174 more sources through Apify Actors and return named fields as JSON.

**280 skills** · 146 with a YouTube Short · last updated 2027-01-02 · MIT licence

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
| Find emails and phone numbers from a list of websites | [website-contact-crawler-emails-phones-and-socials-for-leads](skills/website-contact-crawler-emails-phones-and-socials-for-leads/SKILL.md) | `domain`, `websiteUrl`, `emails`, `phones`, `socialLinks` |
| YouTube channel email finder | [youtube-channel-contact-email-finder](skills/youtube-channel-contact-email-finder/SKILL.md) | `handle`, `name`, `url`, `primaryEmail`, `emails` |

### E-commerce and price tracking

| Job | Skill | Returns |
|---|---|---|
| Alibaba RFQ buyer request lead | [alibaba-rfq-buyer-request-lead-finder](skills/alibaba-rfq-buyer-request-lead-finder/SKILL.md) | `subject`, `buyerCountry`, `buyerCountryCode`, `quantity`, `quantityUnit` |
| AliExpress product search export | [aliexpress-multi-region-search-store-and-review-scraper](skills/aliexpress-multi-region-search-store-and-review-scraper/SKILL.md) | `title`, `salePrice`, `originalPrice`, `discountPercent`, `rating` |
| Amazon books, audible, AbeBooks | [amazon-books-intelligence-authors-series-and-kindle-deals](skills/amazon-books-intelligence-authors-series-and-kindle-deals/SKILL.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| Amazon brand store page scraper | [amazon-brand-store-page-and-merchandising-crawler](skills/amazon-brand-store-page-and-merchandising-crawler/SKILL.md) | `brand`, `pageName`, `asin`, `title`, `url` |
| Amazon deals grid | [amazon-deals-grid-tracker-by-category-and-discount](skills/amazon-deals-grid-tracker-by-category-and-discount/SKILL.md) | `asin`, `title`, `dealPrice`, `savingsPercent`, `averageRating` |
| Amazon EU ad repository — DSA ads, creatives scraper | [amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach](skills/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach/SKILL.md) | `advertiserName`, `advertisementPurpose`, `firstShown`, `impressionsText` |
| Amazon live shoppable stream | [amazon-live-shoppable-stream-and-creator-tracker](skills/amazon-live-shoppable-stream-and-creator-tracker/SKILL.md) | `status`, `title`, `creatorName`, `startTime`, `productCount` |
| Amazon pharmacy prescription price | [amazon-pharmacy-prescription-price-and-prime-discount-lookup](skills/amazon-pharmacy-prescription-price-and-prime-discount-lookup/SKILL.md) | `drugName`, `strength`, `dosageForm`, `retailPrice`, `primePrice` |
| Amazon price tracking | [amazon-product-prices-details-and-fba-profit-calculator](skills/amazon-product-prices-details-and-fba-profit-calculator/SKILL.md) | `source`, `title`, `asin`, `price`, `reviewsCount` |
| Amazon seller forums | [amazon-seller-forums-and-seller-news-monitor](skills/amazon-seller-forums-and-seller-news-monitor/SKILL.md) | `title`, `board`, `author`, `authorRole`, `viewCount` |
| Amazon Third-Party seller discovery | [amazon-third-party-seller-discovery-and-lead-finder](skills/amazon-third-party-seller-discovery-and-lead-finder/SKILL.md) | `sellerName`, `marketplace`, `businessName`, `positiveRatingPercent`, `ratingCountLifetime` |
| Amazon wishlist scraper | [amazon-wishlist-and-registry-scraper](skills/amazon-wishlist-and-registry-scraper/SKILL.md) | `title`, `accessClassification`, `asin`, `price`, `rating` |
| Bol.com & coolblue product price and stock scraper | [bol-com-product-search-price-and-stock-extractor](skills/bol-com-product-search-price-and-stock-extractor/SKILL.md) | `source`, `title`, `price`, `listPrice`, `rating` |
| eBay business seller contacts | [ebay-business-seller-contacts-and-vat-directory](skills/ebay-business-seller-contacts-and-vat-directory/SKILL.md) | `sellerUsername`, `businessName`, `companyName`, `email`, `phone` |
| Facebook Marketplace scraper | [facebook-marketplace-listing-and-price-extractor](skills/facebook-marketplace-listing-and-price-extractor/SKILL.md) | `title`, `price`, `city`, `state`, `locationText` |
| Falabella chile product scraper | [falabella-chile-product-and-cmr-price-scraper](skills/falabella-chile-product-and-cmr-price-scraper/SKILL.md) | `title`, `brand`, `price`, `originalPrice`, `cmrPrice` |
| Fiverr gig scraper | [fiverr-gig-and-seller-sitemap-directory-scraper](skills/fiverr-gig-and-seller-sitemap-directory-scraper/SKILL.md) | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` |
| Food delivery menu scraper | [food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more](skills/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more/SKILL.md) | `source`, `name`, `cuisines`, `rating`, `isOpen` |
| Goldin auction lots, sold comps | [goldin-auction-lots-sold-comps-and-grader-intelligence](skills/goldin-auction-lots-sold-comps-and-grader-intelligence/SKILL.md) | `title`, `status`, `currentPrice`, `finalPrice`, `grader` |
| Google AI mode answer scraper | [google-ai-mode-answer-and-citation-scraper](skills/google-ai-mode-answer-and-citation-scraper/SKILL.md) | `prompt`, `countryCode`, `languageCode`, `answerText`, `citations` |
| Google books, storytel | [google-books-storytel-and-libro-fm-book-and-audiobook-catalog](skills/google-books-storytel-and-libro-fm-book-and-audiobook-catalog/SKILL.md) | `source`, `title`, `authors`, `averageRating`, `playStorePrice` |
| Google lens visual match | [google-lens-visual-match-and-reverse-image-search](skills/google-lens-visual-match-and-reverse-image-search/SKILL.md) | `inputImageUrl`, `title`, `price`, `rating`, `reviewCount` |
| Google Play top charts, collections | [google-play-top-charts-collections-and-events-tracker](skills/google-play-top-charts-collections-and-events-tracker/SKILL.md) | `rank`, `title`, `developer`, `rating`, `price` |
| Google Shopping price comparison | [google-shopping-price-comparison-and-deal-finder](skills/google-shopping-price-comparison-and-deal-finder/SKILL.md) | `source`, `title`, `price`, `rating`, `reviewCount` |
| GrabFood restaurants, menus scraper | [grabfood-restaurants-menus-and-delivery-fees-scraper](skills/grabfood-restaurants-menus-and-delivery-fees-scraper/SKILL.md) | `name`, `cuisineText`, `rating`, `voteCount`, `distanceKm` |
| Grocery prices | [grocery-prices-and-specials-coles-fairprice-morrisons-and-more](skills/grocery-prices-and-specials-coles-fairprice-morrisons-and-more/SKILL.md) | `source`, `name`, `price`, `wasPrice`, `originalPrice` |
| HiBid & auction house lots | [hibid-and-auction-house-lots-christie-s-sotheby-s-and-more](skills/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more/SKILL.md) | `source`, `title`, `auctionTitle`, `auctioneerName`, `soldPrice` |
| IKEA Multi-Country product catalog scraper | [ikea-multi-country-product-catalog-extractor](skills/ikea-multi-country-product-catalog-extractor/SKILL.md) | `name`, `typeName`, `price`, `rating`, `ratingCount` |
| Lowe's, menards, toolstation | [lowe-s-price-stock-and-specification-scraper](skills/lowe-s-price-stock-and-specification-scraper/SKILL.md) | `source`, `title`, `price`, `originalPrice`, `rating` |
| Meta AI answer, source | [meta-ai-answer-source-and-brand-share-of-voice-tracker](skills/meta-ai-answer-source-and-brand-share-of-voice-tracker/SKILL.md) | `prompt`, `locale`, `status`, `answerWordCount`, `citedDomains` |
| Multi-Site used car search | [multi-site-used-car-search-autotempest-iseecars-and-more](skills/multi-site-used-car-search-autotempest-iseecars-and-more/SKILL.md) | `source`, `title`, `year`, `price`, `priceCurrency` |
| Petrovich & lemanapro building materials price scraper | [petrovich-and-lemanapro-building-materials-price-scraper](skills/petrovich-and-lemanapro-building-materials-price-scraper/SKILL.md) | `source`, `title`, `price`, `brand`, `sku` |
| Pinterest search demand | [pinterest-trending-topics-and-shopping-category-scraper](skills/pinterest-trending-topics-and-shopping-category-scraper/SKILL.md) | `term`, `title`, `name`, `region`, `rank` |
| Shein home feed scraper | [shein-homepage-featured-products-scraper](skills/shein-homepage-featured-products-scraper/SKILL.md) | `source`, `title`, `salePrice`, `salePriceText`, `retailPrice` |
| Scrape a Shopify store's products and prices | [shopify-store-catalog-and-pricing-extractor](skills/shopify-store-catalog-and-pricing-extractor/SKILL.md) | `title`, `price`, `compareAtPrice`, `available`, `vendor` |
| StockX & GOAT sneaker prices, sales & release dates | [stockx-and-goat-sneaker-prices-sales-and-release-dates](skills/stockx-and-goat-sneaker-prices-sales-and-release-dates/SKILL.md) | `source`, `siteName`, `lowestAskPrice`, `price`, `retailPrice` |
| Target store directory | [target-store-directory-and-multi-store-pickup-stock-checker](skills/target-store-directory-and-multi-store-pickup-stock-checker/SKILL.md) | `mode`, `storeName`, `city`, `stateCode`, `storePrice` |
| Udemy course catalog | [udemy-course-catalog-and-instructor-finder](skills/udemy-course-catalog-and-instructor-finder/SKILL.md) | `title`, `primaryInstructor`, `avgRating`, `price`, `discountPrice` |
| Walmart, ross | [walmart-store-finder-and-marketplace-seller-scraper](skills/walmart-store-finder-and-marketplace-seller-scraper/SKILL.md) | `source`, `name`, `storeName`, `city`, `phone` |
| Wayfair, pottery barn | [wayfair-pottery-barn-and-dunelm-furniture-price-tracker](skills/wayfair-pottery-barn-and-dunelm-furniture-price-tracker/SKILL.md) | `source`, `siteName`, `price`, `previousPrice`, `ratingValue` |
| World market, panduro, IKEA scraper | [world-market-product-scraper](skills/world-market-product-scraper/SKILL.md) | `source`, `market`, `price`, `originalPrice`, `rating` |
| Yahoo auctions japan live scraper | [yahoo-auctions-japan-keyword-and-category-price-scraper](skills/yahoo-auctions-japan-keyword-and-category-price-scraper/SKILL.md) | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` |
| YouTube shopping products scraper | [youtube-shopping-products-and-channel-store-scraper](skills/youtube-shopping-products-and-channel-store-scraper/SKILL.md) | `productTitle`, `priceText`, `merchantName`, `shelfTitle`, `channelName` |

### Real estate

| Job | Skill | Returns |
|---|---|---|
| Apartments.com, ApartmentFinder, zumper | [apartments-com-rental-listing-and-floor-plan-scraper](skills/apartments-com-rental-listing-and-floor-plan-scraper/SKILL.md) | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` |
| Bayut UAE | [bayut-uae-and-saudi-property-listings-agents-and-transactions](skills/bayut-uae-and-saudi-property-listings-agents-and-transactions/SKILL.md) | `externalID`, `market`, `purpose`, `title`, `price` |
| CommercialRealEstate.com.au sold, lease listing | [commercialrealestate-com-au-sold-lease-listing-finder](skills/commercialrealestate-com-au-sold-lease-listing-finder/SKILL.md) | `displayableAddress`, `suburb`, `state`, `price`, `mainCategory` |
| Crexi commercial real estate, office | [crexi-commercial-property-listings-and-pricing-extractor](skills/crexi-commercial-property-listings-and-pricing-extractor/SKILL.md) | `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` |
| Imovirtual portugal rent scraper | [imovirtual-portugal-rent-and-sale-listing-scraper](skills/imovirtual-portugal-rent-and-sale-listing-scraper/SKILL.md) | `title`, `price`, `area`, `bedrooms`, `typology` |
| Inmuebles24 & vivanuncios mexico property scraper | [inmuebles24-and-vivanuncios-mexico-property-scraper](skills/inmuebles24-and-vivanuncios-mexico-property-scraper/SKILL.md) | `source`, `operation`, `priceAmount`, `priceCurrency`, `bedrooms` |
| Kleinanzeigen classifieds listing scraper | [kleinanzeigen-classifieds-listing-and-attribute-scraper](skills/kleinanzeigen-classifieds-listing-and-attribute-scraper/SKILL.md) | `title`, `price`, `priceCurrency`, `postalCode`, `city` |
| Property MENA listings | [property-finder-mena-listings-and-agent-contact-extractor](skills/property-finder-mena-listings-and-agent-contact-extractor/SKILL.md) | `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` |
| REALTOR.ca canada property listings scraper | [realtor-ca-canada-property-listings-scraper](skills/realtor-ca-canada-property-listings-scraper/SKILL.md) | `mlsNumber`, `priceDisplay`, `addressFull`, `city`, `province` |
| San francisco building permit scraper | [san-francisco-building-permit-lookup-scraper](skills/san-francisco-building-permit-lookup-scraper/SKILL.md) | `permitNumber`, `permitTypeDefinition`, `status`, `fullAddress`, `neighborhood` |
| Walk Score for a list of addresses | [us-walkability-transit-and-bike-score-extractor](skills/us-walkability-transit-and-bike-score-extractor/SKILL.md) | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` |
| VivaReal brazil real estate listings | [vivareal-colombia-real-estate-listings-by-city-and-price](skills/vivareal-colombia-real-estate-listings-by-city-and-price/SKILL.md) | `title`, `price`, `condoFee`, `area`, `totalArea` |
| Zillow county home value trends — ZHVI 6 | [zillow-research-county-home-value-trend-scraper](skills/zillow-research-county-home-value-trend-scraper/SKILL.md) | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` |
| Zillow distressed property | [zillow-distressed-property-finder-by-city-or-zip](skills/zillow-distressed-property-finder-by-city-or-zip/SKILL.md) | `url`, `address`, `city`, `state`, `price` |
| Zillow upcoming open house | [zillow-upcoming-open-house-finder-by-city-or-zip](skills/zillow-upcoming-open-house-finder-by-city-or-zip/SKILL.md) | `startDateTime`, `endDateTime`, `address`, `city`, `price` |
| Zillow for-sale, rental and sold listings | [zillow-hotpads-and-propertyshark-home-listings-and-sales](skills/zillow-hotpads-and-propertyshark-home-listings-and-sales/SKILL.md) | `source`, `address`, `price`, `soldPrice`, `beds` |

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
| Ekşi sözlük gündem, DEBE, entry scraper | [eksi-sozluk-gundem-debe-entry-and-author-scraper](skills/eksi-sozluk-gundem-debe-entry-and-author-scraper/SKILL.md) | `title`, `topicTitle`, `authorNick`, `favoriteCount`, `createdAt` |
| EstateSales.net estate scraper | [estatesales-net-estate-and-moving-sale-listings-scraper](skills/estatesales-net-estate-and-moving-sale-listings-scraper/SKILL.md) | `title`, `saleTypeName`, `startDate`, `endDate`, `city` |
| Facebook keyword search | [facebook-keyword-search-for-videos-hashtag-posts-and-places](skills/facebook-keyword-search-for-videos-hashtag-posts-and-places/SKILL.md) | `name`, `caption`, `text`, `publishDate`, `viewCount` |
| Facebook public group directory | [facebook-public-group-directory-and-discovery](skills/facebook-public-group-directory-and-discovery/SKILL.md) | `groupName`, `memberCount`, `postsLastMonth`, `groupUrl`, `searchKeyword` |
| Facebook URL to ID | [facebook-url-to-id-and-entity-resolver](skills/facebook-url-to-id-and-entity-resolver/SKILL.md) | `name`, `username`, `canonicalUrl`, `status` |
| Google forums search | [google-forums-search-with-discourse-and-biggerpockets-threads](skills/google-forums-search-with-discourse-and-biggerpockets-threads/SKILL.md) | `source`, `title`, `platform`, `community`, `commentCount` |
| Google Maps photo gallery scraper | [google-maps-photo-gallery-extractor-by-category](skills/google-maps-photo-gallery-extractor-by-category/SKILL.md) | `photoIndex`, `photoUrl`, `thumbnailUrl`, `businessName`, `isStreetView` |
| Export Google Trends data | [google-trends-interest-and-related-query-scraper](skills/google-trends-interest-and-related-query-scraper/SKILL.md) | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` |
| Google videos search scraper | [google-videos-search-scraper-videos-tab-and-shorts](skills/google-videos-search-scraper-videos-tab-and-shorts/SKILL.md) | `title`, `platform`, `channelName`, `duration`, `publishedAt` |
| Google X-Ray lead | [google-x-ray-lead-finder-linkedin-and-github-leads](skills/google-x-ray-lead-finder-linkedin-and-github-leads/SKILL.md) | `mode`, `name`, `headline`, `company`, `followerCount` |
| IMDb release calendar | [imdb-release-calendar-and-user-list-exporter](skills/imdb-release-calendar-and-user-list-exporter/SKILL.md) | `title`, `name`, `releaseDate`, `rating`, `userRating` |
| IMDb, rotten tomatoes scraper | [imdb-top-charts-and-advanced-title-search](skills/imdb-top-charts-and-advanced-title-search/SKILL.md) | `source`, `title`, `rating`, `ratingScale`, `metascore` |
| Instagram posts and Reels data | [instagram-posts-and-reels-data-scraper](skills/instagram-posts-and-reels-data-scraper/SKILL.md) | `status`, `post_url`, `username`, `like_count`, `comment_count` |
| Instagram profile scraper | [instagram-profile-scraper-bio-and-posts](skills/instagram-profile-scraper-bio-and-posts/SKILL.md) | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` |
| Instagram transcript scraper | [instagram-transcript-scraper-reels-and-video](skills/instagram-transcript-scraper-reels-and-video/SKILL.md) | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` |
| Lemon8 category, creator, post scraper | [lemon8-category-creator-post-and-comment-scraper](skills/lemon8-category-creator-post-and-comment-scraper/SKILL.md) | `title`, `authorHandle`, `region`, `likeCount`, `publishTime` |
| LinkedIn account signals | [linkedin-account-signals-content-hiring-and-talent-intelligence](skills/linkedin-account-signals-content-hiring-and-talent-intelligence/SKILL.md) | `sourceName`, `companyName`, `whyNowScore`, `pathScore`, `matchScore` |
| LinkedIn job demand | [linkedin-job-demand-and-salary-index](skills/linkedin-job-demand-and-salary-index/SKILL.md) | `keyword`, `location`, `companyName`, `openRoles`, `hiringVelocityScore` |
| LinkedIn news annual rankings scraper | [linkedin-news-annual-rankings-extractor](skills/linkedin-news-annual-rankings-extractor/SKILL.md) | `listName`, `year`, `edition`, `rank`, `entityName` |
| LinkedIn products scraper | [linkedin-products-and-services-directory-scraper](skills/linkedin-products-and-services-directory-scraper/SKILL.md) | `providerName`, `productName`, `serviceCategoryName`, `category`, `rating` |
| LinkedIn public profile credentials | [linkedin-public-profile-credentials-and-company-lookup](skills/linkedin-public-profile-credentials-and-company-lookup/SKILL.md) | `name`, `headline`, `location`, `currentTitle`, `followersCount` |
| Meta political ad spend report exporter | [meta-political-ad-spend-report-exporter](skills/meta-political-ad-spend-report-exporter/SKILL.md) | `countryCode`, `pageName`, `regionName`, `amountSpent`, `numberOfAds` |
| NetEase Cloud Music scraper | [netease-cloud-music-song-chart-and-playlist-scraper](skills/netease-cloud-music-song-chart-and-playlist-scraper/SKILL.md) | `name`, `artist`, `album`, `rankPosition`, `playlistName` |
| Onion directory scraper | [onion-directory-and-contact-metadata-scraper](skills/onion-directory-and-contact-metadata-scraper/SKILL.md) | `name`, `onionUrl`, `categories`, `source`, `status` |
| Pexels, vecteezy | [pexels-stock-media-scraper](skills/pexels-stock-media-scraper/SKILL.md) | `source`, `prefix`, `packSlug`, `title`, `name` |
| Pinterest pins, profiles, boards scraper | [pinterest-pins-profiles-boards-and-idea-topics-scraper](skills/pinterest-pins-profiles-boards-and-idea-topics-scraper/SKILL.md) | `title`, `description`, `creatorFollowerCount`, `commentCount`, `likeCount` |
| Recipe & cocktail | [recipe-and-cocktail-finder-delish-epicurious-and-mealdb](skills/recipe-and-cocktail-finder-delish-epicurious-and-mealdb/SKILL.md) | `source`, `name`, `ratingValue`, `totalTimeMinutes`, `recipeYield` |
| Reddit activity stats | [reddit-activity-stats-and-posting-trends](skills/reddit-activity-stats-and-posting-trends/SKILL.md) | `entity`, `metric`, `periodStart`, `periodEnd`, `count` |
| Reddit keyword monitor | [reddit-keyword-monitor-with-score-and-karma-filters](skills/reddit-keyword-monitor-with-score-and-karma-filters/SKILL.md) | `search_term`, `title`, `author`, `subreddit_prefixed`, `score` |
| Reddit media archiver — download videos, galleries | [reddit-media-archiver-download-videos-galleries-and-gifs](skills/reddit-media-archiver-download-videos-galleries-and-gifs/SKILL.md) | `postTitle`, `subreddit`, `author`, `width`, `height` |
| Reddit posts and comments scraper | [reddit-multi-mode-scraper-for-posts-comments-and-profiles](skills/reddit-multi-mode-scraper-for-posts-comments-and-profiles/SKILL.md) | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` |
| Reddit user karma scraper | [reddit-user-karma-and-post-history-extractor](skills/reddit-user-karma-and-post-history-extractor/SKILL.md) | `username`, `title`, `body`, `subreddit_prefixed`, `score` |
| Snapchat discover publisher show scraper | [snapchat-discover-publisher-show-extractor](skills/snapchat-discover-publisher-show-extractor/SKILL.md) | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` |
| Snapchat topic spotlight feed scraper | [snapchat-topic-spotlight-feed-and-content-tag-extractor](skills/snapchat-topic-spotlight-feed-and-content-tag-extractor/SKILL.md) | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` |
| StockTwits & xueqiu stock sentiment and trending tickers | [stocktwits-ticker-sentiment-and-trending-symbol-feed](skills/stocktwits-ticker-sentiment-and-trending-symbol-feed/SKILL.md) | `source`, `symbol`, `stockName`, `title`, `price` |
| Taiwan forums scraper | [taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments](skills/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments/SKILL.md) | `platform`, `board`, `forumName`, `likeCount`, `commentCount` |
| Threads public post, reply scraper | [threads-public-post-reply-and-profile-data-extractor](skills/threads-public-post-reply-and-profile-data-extractor/SKILL.md) | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` |
| TikTok creator — keyword search | [tiktok-creator-finder-keyword-search-and-follower-filters](skills/tiktok-creator-finder-keyword-search-and-follower-filters/SKILL.md) | `rank`, `username`, `displayName`, `verified`, `followerCount` |
| TikTok DSA ads transparency library scraper | [tiktok-dsa-ads-transparency-library-scraper](skills/tiktok-dsa-ads-transparency-library-scraper/SKILL.md) | `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` |
| TikTok explore feed trending post scraper | [tiktok-explore-feed-trending-post-scraper](skills/tiktok-explore-feed-trending-post-scraper/SKILL.md) | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` |
| TikTok trending hashtags | [tiktok-hashtag-momentum-and-top-creator-tracker](skills/tiktok-hashtag-momentum-and-top-creator-tracker/SKILL.md) | `rankIndex`, `hashtagName`, `publishCnt`, `vv` |
| TikTok keyword discovery — videos, photos, hashtags | [tiktok-keyword-search-and-discovery-scraper](skills/tiktok-keyword-search-and-discovery-scraper/SKILL.md) | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok keyword suggestion | [tiktok-keyword-suggestion-and-hashtag-demand-research](skills/tiktok-keyword-suggestion-and-hashtag-demand-research/SKILL.md) | `keyword`, `source`, `language`, `ecomIntent`, `hashtagViewCount` |
| TikTok lookalike creator | [tiktok-lookalike-creator-finder-similar-creators-and-signals](skills/tiktok-lookalike-creator-finder-similar-creators-and-signals/SKILL.md) | `rank`, `username`, `nickname`, `similarityScore`, `followers` |
| TikTok post scraper | [tiktok-post-and-slideshow-detail-scraper](skills/tiktok-post-and-slideshow-detail-scraper/SKILL.md) | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` |
| TikTok stories | [tiktok-stories-and-live-stream-archiver](skills/tiktok-stories-and-live-stream-archiver/SKILL.md) | `recordStatus`, `username`, `roomTitle`, `createdAt`, `peakViewers` |
| TikTok verified mention | [tiktok-verified-mention-tracker](skills/tiktok-verified-mention-tracker/SKILL.md) | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` |
| Twitch live stream, channel scraper | [twitch-live-stream-channel-and-vod-metadata-extractor](skills/twitch-live-stream-channel-and-vod-metadata-extractor/SKILL.md) | `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` |
| Username search | [username-search-and-cross-platform-identity-resolution](skills/username-search-and-cross-platform-identity-resolution/SKILL.md) | `username`, `foundCount`, `verifiedCount`, `checkedCount` |
| Video discovery | [dailymotion-video-discovery-by-topic-and-channel](skills/dailymotion-video-discovery-by-topic-and-channel/SKILL.md) | `source`, `title`, `ownerUsername`, `views`, `likes` |
| X broadcast viewer history scraper | [x-broadcast-viewer-history-and-replay-link-scraper](skills/x-broadcast-viewer-history-and-replay-link-scraper/SKILL.md) | `title`, `state`, `viewersNow`, `viewersTotal`, `viewerHistoryAvailable` |
| X community notes dataset explorer | [x-community-notes-dataset-explorer](skills/x-community-notes-dataset-explorer/SKILL.md) | `classification`, `currentStatus`, `createdAt`, `citedUrlCount`, `ratingCount` |
| X post, reply | [x-post-reply-and-profile-lookup-by-link-or-id](skills/x-post-reply-and-profile-lookup-by-link-or-id/SKILL.md) | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` |
| YouTube caption scraper | [youtube-caption-and-whisper-ai-transcript-extractor](skills/youtube-caption-and-whisper-ai-transcript-extractor/SKILL.md) | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` |
| YouTube channel video catalog scraper | [youtube-channel-video-catalog-and-profile-scraper](skills/youtube-channel-video-catalog-and-profile-scraper/SKILL.md) | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` |
| YouTube community posts, polls scraper | [youtube-community-tab-post-and-poll-scraper](skills/youtube-community-tab-post-and-poll-scraper/SKILL.md) | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` |
| YouTube frame scraper | [youtube-frame-and-storyboard-extractor-frames-at-any-timestamp](skills/youtube-frame-and-storyboard-extractor-frames-at-any-timestamp/SKILL.md) | `videoTitle`, `timestampHms`, `chapterTitle`, `frameWidth`, `frameHeight` |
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
| DoorDash restaurant scraper | [doordash-restaurant-finder-and-customer-review-extractor](skills/doordash-restaurant-finder-and-customer-review-extractor/SKILL.md) | `storeName`, `averageRating`, `ratingCount`, `cuisines`, `priceRange` |
| Google store ratings | [google-store-ratings-and-resellerratings-merchant-reviews](skills/google-store-ratings-and-resellerratings-merchant-reviews/SKILL.md) | `source`, `storeName`, `storeDomain`, `storeRating`, `reviewCount` |
| Google workspace, atlassian, monday scraper | [google-workspace-marketplace-app-review-extractor-by-app-id](skills/google-workspace-marketplace-app-review-extractor-by-app-id/SKILL.md) | `source`, `appName`, `rating`, `reviewTitle`, `reviewText` |
| Hostelworld hostels, rooms | [hostelworld-hostels-rooms-and-reviews-finder](skills/hostelworld-hostels-rooms-and-reviews-finder/SKILL.md) | `name`, `rating`, `pricePerNight`, `city`, `reviewDate` |
| Houzz & home service pro directory | [houzz-pro-directory-finder-by-city-and-category](skills/houzz-pro-directory-finder-by-city-and-category/SKILL.md) | `source`, `companyName`, `ratingValue`, `reviewCount`, `phoneNumber` |
| RateMDs, healthgrades | [ratemds-patient-review-and-practice-finder](skills/ratemds-patient-review-and-practice-finder/SKILL.md) | `source`, `name`, `providerName`, `rating`, `reviewCount` |
| Steam game reviews scraper | [steam-game-reviews-and-playtime-extractor](skills/steam-game-reviews-and-playtime-extractor/SKILL.md) | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` |
| Traveloka & RedDoorz hotel rates, reviews & travel guides | [traveloka-indonesia-lodging-and-xperience-articles](skills/traveloka-indonesia-lodging-and-xperience-articles/SKILL.md) | `source`, `name`, `starRating`, `userRating`, `rating` |
| Yelp business reviews | [yelp-business-search-and-review-scraper](skills/yelp-business-search-and-review-scraper/SKILL.md) | `source`, `name`, `rating`, `reviewCount`, `price` |
| Zlaté stránky slovak business | [zlate-stranky-slovak-business-and-review-finder](skills/zlate-stranky-slovak-business-and-review-finder/SKILL.md) | `name`, `categories`, `phone`, `rating`, `reviewCount` |

### Other public data

| Job | Skill | Returns |
|---|---|---|
| Airbnb & Booking.com business host and legal contact | [airbnb-and-booking-com-business-host-and-legal-contact-finder](skills/airbnb-and-booking-com-business-host-and-legal-contact-finder/SKILL.md) | `platform`, `businessName`, `hostName`, `city`, `businessPhone` |
| Airline mileage chart redemption rate scraper | [airline-mileage-chart-redemption-rate-scraper](skills/airline-mileage-chart-redemption-rate-scraper/SKILL.md) | `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` |
| Amazon careers openings explorer | [amazon-careers-openings-explorer-pay-ranges-locations-and-teams](skills/amazon-careers-openings-explorer-pay-ranges-locations-and-teams/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Any news site article scraper | [any-news-site-article-extractor](skills/any-news-site-article-extractor/SKILL.md) | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` |
| Arbeitnow global job board scraper | [arbeitnow-global-job-board-extractor](skills/arbeitnow-global-job-board-extractor/SKILL.md) | `title`, `company`, `location`, `remote`, `jobTypes` |
| AutoScout24, ParuVendu, OLX | [autoscout24-car-search-across-9-european-markets](skills/autoscout24-car-search-across-9-european-markets/SKILL.md) | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` |
| AWS launches, blog posts | [aws-launches-blog-posts-and-service-health-tracker](skills/aws-launches-blog-posts-and-service-health-tracker/SKILL.md) | `headline`, `title`, `service`, `region`, `status` |
| AWS open data registry | [aws-open-data-registry-datasets-s3-arns-and-tutorials](skills/aws-open-data-registry-datasets-s3-arns-and-tutorials/SKILL.md) | `name`, `managedBy`, `updateFrequency`, `resourceCount`, `regionCount` |
| Bulk email verifier | [bulk-email-deliverability-and-smtp-verification](skills/bulk-email-deliverability-and-smtp-verification/SKILL.md) | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` |
| Business entity search | [business-entity-search-15-us-state-registries-and-gleif](skills/business-entity-search-15-us-state-registries-and-gleif/SKILL.md) | `source`, `entityName`, `businessName`, `status`, `formationDate` |
| CENDOJ jurisprudence | [cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text](skills/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text/SKILL.md) | `roj`, `ecli`, `court`, `resolutionDate`, `documentUrl` |
| ChatGPT search answer | [chatgpt-search-answer-and-citation-tracker](skills/chatgpt-search-answer-and-citation-tracker/SKILL.md) | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` |
| China car prices | [china-car-prices-autohome-dongchedi-pcauto-and-58che](skills/china-car-prices-autohome-dongchedi-pcauto-and-58che/SKILL.md) | `source`, `name`, `priceMinWan`, `priceMaxWan`, `rating` |
| Clinical trial registry search | [clinical-trial-registry-search-us-eu-who-isrctn-and-eudract](skills/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract/SKILL.md) | `source`, `briefTitle`, `overallStatus`, `phases`, `conditions` |
| Collectible value guide | [pricecharting-game-value-guide-loose-cib-and-graded](skills/pricecharting-game-value-guide-loose-cib-and-graded/SKILL.md) | `source`, `title`, `marketPrice`, `loosePrice`, `priceCurrency` |
| Company intent scorer | [company-intent-scorer-hiring-funding-and-news-signals](skills/company-intent-scorer-hiring-funding-and-news-signals/SKILL.md) | `companyName`, `domain`, `grade`, `score`, `priorityFlag` |
| Container, vessel | [multi-carrier-container-and-bill-of-lading-tracker](skills/multi-carrier-container-and-bill-of-lading-tracker/SKILL.md) | `source`, `carrier`, `trackingNumber`, `containerNumber`, `vesselName` |
| Coursera courses | [coursera-courses-and-specializations-lookup](skills/coursera-courses-and-specializations-lookup/SKILL.md) | `title`, `slug`, `level`, `courseUrl` |
| Coursera, udacity, DataCamp | [coursera-course-and-specialization-catalog-scraper](skills/coursera-course-and-specialization-catalog-scraper/SKILL.md) | `source`, `title`, `rating`, `avgRating`, `price` |
| CruiseMapper sailing search | [cruisemapper-sailing-search-by-destination-and-date](skills/cruisemapper-sailing-search-by-destination-and-date/SKILL.md) | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` |
| Crunchbase news scraper | [crunchbase-news-and-funding-coverage-scraper](skills/crunchbase-news-and-funding-coverage-scraper/SKILL.md) | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` |
| Crypto news | [decrypt-crypto-news-finder-by-category-and-keyword](skills/decrypt-crypto-news-finder-by-category-and-keyword/SKILL.md) | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` |
| Czech Jobs.cz postings, salary | [czech-jobs-cz-postings-salary-and-brigady-finder](skills/czech-jobs-cz-postings-salary-and-brigady-finder/SKILL.md) | `title`, `company`, `location`, `salaryText`, `employmentTypes` |
| Designer portfolio | [designer-portfolio-finder-99designs-behance-and-dribbble](skills/designer-portfolio-finder-99designs-behance-and-dribbble/SKILL.md) | `source`, `name`, `rating`, `reviewRating`, `reviewCount` |
| DexScreener, GeckoTerminal | [dexscreener-token-pair-and-boosted-token-scraper](skills/dexscreener-token-pair-and-boosted-token-scraper/SKILL.md) | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` |
| eJobs.ro romania job search | [ejobs-ro-romania-job-search-by-city-industry-and-company](skills/ejobs-ro-romania-job-search-by-city-industry-and-company/SKILL.md) | `title`, `companyName`, `location`, `contractTypes`, `postedDate` |
| ESPN scores | [espn-scores-standings-teams-and-news-by-league](skills/espn-scores-standings-teams-and-news-by-league/SKILL.md) | `source`, `mode`, `sport`, `homeScore`, `awayScore` |
| Esports prize money, team rankings | [esports-prize-money-team-rankings-and-tournament-results](skills/esports-prize-money-team-rankings-and-tournament-results/SKILL.md) | `handle`, `teamName`, `gameName`, `tournamentName`, `playerName` |
| EURES, jobindex | [eures-cross-border-job-search-and-vacancy-lookup](skills/eures-cross-border-job-search-and-vacancy-lookup/SKILL.md) | `source`, `title`, `employerName`, `countries`, `salaryText` |
| Expedia hotel rate | [expedia-hotel-rate-and-guest-rating-finder](skills/expedia-hotel-rate-and-guest-rating-finder/SKILL.md) | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` |
| Freelancer rates | [malt-freelancer-skill-and-rate-finder](skills/malt-freelancer-skill-and-rate-finder/SKILL.md) | `source`, `name`, `headline`, `avgRating`, `reviewCount` |
| Freelancermap projects | [freelancermap-projects-and-freelancer-profiles](skills/freelancermap-projects-and-freelancer-profiles/SKILL.md) | `title`, `name`, `headline`, `company`, `city` |
| German company register | [german-company-register-and-annual-accounts-lookup](skills/german-company-register-and-annual-accounts-lookup/SKILL.md) | `companyName`, `legalForm`, `registerNumber`, `registerCourt`, `city` |
| Get-in-IT jobs scraper | [get-in-it-jobs-and-employer-directory-scraper](skills/get-in-it-jobs-and-employer-directory-scraper/SKILL.md) | `title`, `companyName`, `primaryLocation`, `careerFields`, `homeOffice` |
| GitLab careers job listings scraper | [gitlab-careers-job-listings-and-company-profile-extractor](skills/gitlab-careers-job-listings-and-company-profile-extractor/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Global B2B supplier | [global-b2b-supplier-finder-by-product-and-country](skills/global-b2b-supplier-finder-by-product-and-country/SKILL.md) | `source`, `companyName`, `phone`, `email`, `price` |
| Global hospitality job | [hcareers-hotel-and-restaurant-job-finder-by-category](skills/hcareers-hotel-and-restaurant-job-finder-by-category/SKILL.md) | `source`, `title`, `employer`, `location`, `category` |
| Goodreads, hardcover | [goodreads-book-author-and-listopia-list-scraper](skills/goodreads-book-author-and-listopia-list-scraper/SKILL.md) | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` |
| Google business profile audit | [google-business-profile-audit-and-local-rival-benchmark](skills/google-business-profile-audit-and-local-rival-benchmark/SKILL.md) | `name`, `primaryKeyword`, `score`, `rating`, `reviewsCount` |
| Google careers job openings scraper | [google-careers-job-openings-and-salary-extractor](skills/google-careers-job-openings-and-salary-extractor/SKILL.md) | `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Google earth location coordinate | [google-earth-location-coordinate-finder](skills/google-earth-location-coordinate-finder/SKILL.md) | `place_name`, `google_place_id`, `latitude`, `longitude`, `elevation_meters` |
| Google finance quotes, analyst | [google-finance-quotes-analyst-and-earnings-data](skills/google-finance-quotes-analyst-and-earnings-data/SKILL.md) | `listName`, `symbol`, `name`, `price`, `priceTargetAverage` |
| Google Flights fares | [google-flights-fare-and-itinerary-filter-scraper](skills/google-flights-fare-and-itinerary-filter-scraper/SKILL.md) | `source`, `price`, `airline`, `airlineName`, `pitch` |
| Google fonts | [google-fonts-library-metadata-extractor](skills/google-fonts-library-metadata-extractor/SKILL.md) | `source`, `family`, `category`, `isVariable`, `weights` |
| Google hotels | [google-hotels-and-hometogo-vacation-rental-price-finder](skills/google-hotels-and-hometogo-vacation-rental-price-finder/SKILL.md) | `source`, `name`, `guestRating`, `nightlyPrice`, `priceCurrency` |
| Google image Search results scraper | [google-image-search-results-and-metadata-scraper](skills/google-image-search-results-and-metadata-scraper/SKILL.md) | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |
| Google jobs vertical | [google-jobs-vertical-pay-bands-highlights-and-apply-routes](skills/google-jobs-vertical-pay-bands-highlights-and-apply-routes/SKILL.md) | `title`, `employerName`, `salary`, `salaryMin`, `salaryMax` |
| Google local services ads provider | [google-local-services-ads-provider-finder](skills/google-local-services-ads-provider-finder/SKILL.md) | `name`, `category`, `rating`, `reviewCount`, `phone` |
| Google Maps geocoder | [google-maps-address-and-coordinate-geocoding-lookup](skills/google-maps-address-and-coordinate-geocoding-lookup/SKILL.md) | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` |
| Google Maps owner updates, offers | [google-maps-owner-updates-offers-and-events-monitor](skills/google-maps-owner-updates-offers-and-events-monitor/SKILL.md) | `status`, `businessName`, `title`, `text`, `publishedAt` |
| Google Maps place data | [google-maps-place-data-and-popular-times-when-available](skills/google-maps-place-data-and-popular-times-when-available/SKILL.md) | `businessName`, `cid`, `phone`, `rating`, `reviewCount` |
| Google Maps related place | [google-maps-related-place-and-competitor-finder](skills/google-maps-related-place-and-competitor-finder/SKILL.md) | `relationMode`, `relationQuery`, `totalScore`, `reviewsCount`, `phone` |
| Google Maps restaurant menu scraper | [google-maps-restaurant-menu-and-popular-dish-extractor](skills/google-maps-restaurant-menu-and-popular-dish-extractor/SKILL.md) | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` |
| Google Maps sponsored listings | [google-maps-sponsored-listings-and-local-ads-tracker](skills/google-maps-sponsored-listings-and-local-ads-tracker/SKILL.md) | `advertiserName`, `location`, `adPosition`, `rating`, `reviewCount` |
| Google Maps timezone | [google-maps-timezone-and-local-time-lookup](skills/google-maps-timezone-and-local-time-lookup/SKILL.md) | `mode`, `inputAddress`, `inputLocation`, `placeName`, `formattedAddress` |
| Google Maps transit station lines, alerts | [google-maps-transit-station-lines-alerts-and-departures](skills/google-maps-transit-station-lines-alerts-and-departures/SKILL.md) | `stationName`, `address`, `agencyName`, `lineNames`, `wheelchairAccessibleEntrance` |
| Google maps, OSRM | [google-maps-osrm-and-valhalla-route-and-distance-matrix](skills/google-maps-osrm-and-valhalla-route-and-distance-matrix/SKILL.md) | `source`, `origin`, `destination`, `originResolved`, `destinationResolved` |
| Google my Maps layer | [google-my-maps-layer-and-placemark-exporter](skills/google-my-maps-layer-and-placemark-exporter/SKILL.md) | `status`, `mapTitle`, `name`, `layer`, `coordinateCount` |
| Google News scraper | [google-news-keyword-and-full-text-article-scraper](skills/google-news-keyword-and-full-text-article-scraper/SKILL.md) | `title`, `source`, `publisher`, `newsSource`, `domain` |
| Google News full coverage clusters | [google-news-full-coverage-clusters-and-publisher-timeline](skills/google-news-full-coverage-clusters-and-publisher-timeline/SKILL.md) | `storyHeadline`, `publisher`, `publishedAt`, `coverageSection`, `sourceCount` |
| Google partners | [google-partners-and-developer-groups-directory](skills/google-partners-and-developer-groups-directory/SKILL.md) | `name`, `country`, `website`, `premier`, `profileUrl` |
| Google people also ask tree explorer | [google-people-also-ask-tree-explorer](skills/google-people-also-ask-tree-explorer/SKILL.md) | `seed`, `question`, `depth`, `parentQuestion`, `answerSourceDomain` |
| Google Scholar metrics scraper | [google-scholar-metrics-and-venue-rankings-scraper](skills/google-scholar-metrics-and-venue-rankings-scraper/SKILL.md) | `rank`, `venue`, `title`, `h5Index`, `h5Median` |
| Google Scholar paper scraper | [google-scholar-paper-and-citation-search-scraper](skills/google-scholar-paper-and-citation-search-scraper/SKILL.md) | `title`, `name`, `authors`, `year`, `publication` |
| Google status history | [google-status-history-search-cloud-and-workspace-incidents](skills/google-status-history-search-cloud-and-workspace-incidents/SKILL.md) | `source`, `title`, `begin`, `durationText`, `statusImpact` |
| Google street view panorama | [google-street-view-panorama-and-capture-date-finder](skills/google-street-view-panorama-and-capture-date-finder/SKILL.md) | `mode`, `latitude`, `longitude`, `distanceMeters`, `streetViewUrl` |
| Google translate bulk | [google-translate-bulk-text-dataset-and-language-detection](skills/google-translate-bulk-text-dataset-and-language-detection/SKILL.md) | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` |
| Google travel explore destination deals | [google-travel-explore-destination-deals](skills/google-travel-explore-destination-deals/SKILL.md) | `originCode`, `destinationName`, `country`, `region`, `price` |
| Greenhouse & ATS job board scraper | [greenhouse-ats-job-board-lookup-by-company](skills/greenhouse-ats-job-board-lookup-by-company/SKILL.md) | `source`, `title`, `companySlug`, `companyName`, `location` |
| GulfTalent jobs | [gulftalent-job-listings-across-16-middle-east-markets](skills/gulftalent-job-listings-across-16-middle-east-markets/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Handshake campus jobs scraper | [handshake-campus-jobs-and-employer-showcase-extractor](skills/handshake-campus-jobs-and-employer-showcase-extractor/SKILL.md) | `title`, `company`, `location`, `salary`, `postedDate` |
| HeadHunter (hh.ru) vacancies, employers & resume search | [headhunter-hh-ru-vacancies-employers-and-resume-search](skills/headhunter-hh-ru-vacancies-employers-and-resume-search/SKILL.md) | `title`, `employerName`, `salaryFrom`, `salaryTo`, `salaryCurrency` |
| Himalayas, Arc.dev | [himalayas-remote-job-finder-with-salary-and-tech-stack](skills/himalayas-remote-job-finder-with-salary-and-tech-stack/SKILL.md) | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` |
| Hiring.cafe job listings scraper | [hiring-cafe-job-listings-and-salary-filter-scraper](skills/hiring-cafe-job-listings-and-salary-filter-scraper/SKILL.md) | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` |
| IMDb people scraper | [imdb-people-and-celebrity-profile-scraper](skills/imdb-people-and-celebrity-profile-scraper/SKILL.md) | `name`, `title`, `year`, `category`, `event` |
| IMDb trivia, parents guide | [imdb-trivia-parents-guide-and-family-age-ratings](skills/imdb-trivia-parents-guide-and-family-age-ratings/SKILL.md) | `source`, `title`, `rating`, `ratingAuthority`, `ageRating` |
| ImportYeti US importer | [importyeti-us-importer-and-global-supplier-search](skills/importyeti-us-importer-and-global-supplier-search/SKILL.md) | `companyName`, `dataset`, `country`, `address`, `totalShipments` |
| India business listings | [india-business-listings-justdial-asklaila-sulekha-and-more](skills/india-business-listings-justdial-asklaila-sulekha-and-more/SKILL.md) | `source`, `name`, `rating`, `reviewCount`, `phone` |
| India company registry | [india-company-registry-mca-lookup-and-new-incorporations](skills/india-company-registry-mca-lookup-and-new-incorporations/SKILL.md) | `cin`, `llpin`, `din`, `name`, `status` |
| Jobicy remote tech scraper | [jobicy-remote-tech-and-it-jobs-scraper](skills/jobicy-remote-tech-and-it-jobs-scraper/SKILL.md) | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| JobTeaser graduate | [jobteaser-graduate-and-internship-listings-finder](skills/jobteaser-graduate-and-internship-listings-finder/SKILL.md) | `title`, `companyName`, `locationText`, `contractText`, `publishedDateText` |
| Kiwi.com flight fares scraper | [kiwi-com-flight-fares-and-popular-routes-scraper](skills/kiwi-com-flight-fares-and-popular-routes-scraper/SKILL.md) | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` |
| Klook activity search scraper | [klook-activity-search-and-city-browser-scraper](skills/klook-activity-search-and-city-browser-scraper/SKILL.md) | `title`, `city`, `price`, `originalPrice`, `rating` |
| Levels.fyi tech pay scraper | [levels-fyi-tech-pay-and-h-1b-salary-data-scraper](skills/levels-fyi-tech-pay-and-h-1b-salary-data-scraper/SKILL.md) | `source`, `company`, `jobFamily`, `level`, `baseSalary` |
| Lever job board — global scraper | [lever-job-board-postings-by-company-slug](skills/lever-job-board-postings-by-company-slug/SKILL.md) | `title`, `companySlug`, `location`, `salaryText`, `createdAt` |
| local.ch business | [local-ch-business-finder-by-canton-and-category](skills/local-ch-business-finder-by-canton-and-category/SKILL.md) | `name`, `category`, `phone`, `rating`, `reviewCount` |
| Meta careers jobs, teams | [meta-careers-jobs-teams-and-compensation-tracker](skills/meta-careers-jobs-teams-and-compensation-tracker/SKILL.md) | `title`, `teams`, `locationNames`, `datePosted`, `compensationMinimum` |
| Michigan LARA | [michigan-lara-and-multi-state-professional-license-lookup](skills/michigan-lara-and-multi-state-professional-license-lookup/SKILL.md) | `source`, `licenseNumber`, `name`, `licenseStatus`, `licenseExpirationDate` |
| Milanuncios spain classifieds search, ads | [milanuncios-spain-classifieds-search-ads-and-sellers](skills/milanuncios-spain-classifieds-search-ads-and-sellers/SKILL.md) | `title`, `price`, `priceLabel`, `categoryPath`, `city` |
| MLB stats, statcast scraper | [official-mlb-team-schedule-and-stat-line-scraper](skills/official-mlb-team-schedule-and-stat-line-scraper/SKILL.md) | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` |
| MLB teams, player search | [mlb-teams-player-search-and-season-schedule-lookup](skills/mlb-teams-player-search-and-season-schedule-lookup/SKILL.md) | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` |
| Monster jobs, salaries scraper | [monster-jobs-salaries-and-company-careers-extractor](skills/monster-jobs-salaries-and-company-careers-extractor/SKILL.md) | `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` |
| Multi-League sports results, rankings | [multi-league-season-results-and-team-lookup](skills/multi-league-season-results-and-team-lookup/SKILL.md) | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| NCAA stats | [ncaa-stats-and-scores-leaderboards-polls-and-standings](skills/ncaa-stats-and-scores-leaderboards-polls-and-standings/SKILL.md) | `value`, `title`, `rank`, `playerName`, `hasBoxscore` |
| NHTSA VIN decoder, vehicle specs | [nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup](skills/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup/SKILL.md) | `make`, `model`, `modelYear`, `overallRating`, `rating` |
| NPI registry | [npi-registry-and-medicare-provider-lookup-by-specialty](skills/npi-registry-and-medicare-provider-lookup-by-specialty/SKILL.md) | `source`, `npi`, `firstName`, `lastName`, `practicePhone` |
| OnlineJobs.ph filipino remote job search scraper | [onlinejobs-ph-filipino-remote-job-search-and-salary-scraper](skills/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper/SKILL.md) | `title`, `employerName`, `salaryText`, `salaryMonthlyMinPhp`, `salaryMonthlyMaxPhp` |
| OP.GG LoL tier list, riot champions | [op-gg-league-of-legends-tier-list-and-win-rate-tracker](skills/op-gg-league-of-legends-tier-list-and-win-rate-tracker/SKILL.md) | `source`, `championName`, `tier`, `tierNumber`, `tierRank` |
| Open source package | [open-source-package-and-vulnerability-lookup-osv-nvd-and-more](skills/open-source-package-and-vulnerability-lookup-osv-nvd-and-more/SKILL.md) | `source`, `name`, `package`, `version`, `severityScore` |
| Open-Meteo weather, air quality, NWS alerts | [open-meteo-weather-air-quality-nws-alerts-and-tides-lookup](skills/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup/SKILL.md) | `source`, `location`, `city`, `state`, `county` |
| Our world in data charts, CDC WONDER | [our-world-in-data-chart-and-article-extractor](skills/our-world-in-data-chart-and-article-extractor/SKILL.md) | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` |
| Paste site keyword leak | [paste-site-keyword-leak-finder-pastebin-gist-and-more](skills/paste-site-keyword-leak-finder-pastebin-gist-and-more/SKILL.md) | `source`, `title`, `author`, `postedAt`, `matchedKeyword` |
| PistonHeads UK used car classifieds scraper | [pistonheads-uk-used-car-classifieds-scraper](skills/pistonheads-uk-used-car-classifieds-scraper/SKILL.md) | `title`, `make`, `model`, `year`, `price` |
| Polymarket market odds scraper | [polymarket-market-odds-and-volume-scraper](skills/polymarket-market-odds-and-volume-scraper/SKILL.md) | `question`, `eventTitle`, `category`, `outcomePrices`, `bestBid` |
| PSA, NGC, CGC | [psa-card-grade-population-lookup](skills/psa-card-grade-population-lookup/SKILL.md) | `subject`, `cardNumber`, `variety`, `setName`, `setYear` |
| Public google workspace exporter | [public-google-workspace-exporter-sheets-docs-forms-and-drive](skills/public-google-workspace-exporter-sheets-docs-forms-and-drive/SKILL.md) | `title`, `name`, `sheetTitle`, `rowNumber`, `questionText` |
| RemoteOK job board tag | [remoteok-job-board-tag-and-region-filter-tool](skills/remoteok-job-board-tag-and-region-filter-tool/SKILL.md) | `company`, `location`, `salaryMin`, `salaryMax`, `tags` |
| Remotive, RemoteOK | [remotive-remote-job-listings-extractor](skills/remotive-remote-job-listings-extractor/SKILL.md) | `title`, `source`, `companyName`, `category`, `salary` |
| Rozee.pk jobs | [rozee-pk-jobs-search-city-category-and-company](skills/rozee-pk-jobs-search-city-category-and-company/SKILL.md) | `title`, `companyName`, `city`, `salaryText`, `experienceText` |
| SAM.gov federal contract scraper | [sam-gov-federal-contract-and-award-notice-scraper](skills/sam-gov-federal-contract-and-award-notice-scraper/SKILL.md) | `title`, `department`, `agency`, `postedDate`, `responseDeadline` |
| Seek.com.au job search | [seek-com-au-job-search-with-salary-and-work-type-filters](skills/seek-com-au-job-search-with-salary-and-work-type-filters/SKILL.md) | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` |
| SimplyHired job search | [simplyhired-job-search-and-salary-parser](skills/simplyhired-job-search-and-salary-parser/SKILL.md) | `title`, `company`, `salary`, `salaryMin`, `salaryMax` |
| Skiplagged route fare | [skiplagged-route-fare-and-booking-provider-finder](skills/skiplagged-route-fare-and-booking-provider-finder/SKILL.md) | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` |
| SofaScore live scores, standings | [sofascore-live-scores-standings-and-team-search-data](skills/sofascore-live-scores-standings-and-team-search-data/SKILL.md) | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` |
| startup.jobs category scraper | [startup-jobs-category-and-keyword-job-scraper](skills/startup-jobs-category-and-keyword-job-scraper/SKILL.md) | `title`, `company`, `location`, `salary`, `postedAt` |
| TAAFT, replicate | [taaft-replicate-and-hugging-face-ai-tool-and-model-directory](skills/taaft-replicate-and-hugging-face-ai-tool-and-model-directory/SKILL.md) | `source`, `name`, `category`, `pricingSummary`, `averageRating` |
| TEAC & TEAR tax doctrine | [teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria](skills/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria/SKILL.md) | `source`, `tribunal`, `resolutionDate`, `calificacion`, `subject` |
| The conversation academic article | [the-conversation-academic-article-finder](skills/the-conversation-academic-article-finder/SKILL.md) | `title`, `authors`, `publishedAt`, `section`, `articleUrl` |
| Thumbtack pro vetting scraper | [thumbtack-pro-vetting-and-hire-signal-scraper](skills/thumbtack-pro-vetting-and-hire-signal-scraper/SKILL.md) | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` |
| Trading economics, FRED | [trading-economics-market-indicator-and-calendar-scraper](skills/trading-economics-market-indicator-and-calendar-scraper/SKILL.md) | `source`, `name`, `indicatorName`, `metalName`, `priceValue` |
| Trip.com hotel search | [trip-com-hotel-search-and-nightly-price-finder](skills/trip-com-hotel-search-and-nightly-price-finder/SKILL.md) | `name`, `address`, `starRating`, `rating`, `pricePerNight` |
| Tripadvisor, atlas obscura | [tripadvisor-hotel-restaurant-and-attraction-finder](skills/tripadvisor-hotel-restaurant-and-attraction-finder/SKILL.md) | `source`, `name`, `title`, `rating`, `reviewCount` |
| UK osteopath register scraper | [uk-osteopath-register-gosc-scraper](skills/uk-osteopath-register-gosc-scraper/SKILL.md) | `name`, `registrationNumber`, `practisingStatus`, `statusCategory`, `isPractising` |
| Universal job indexer | [universal-job-indexer-ats-snagajob-reed-and-niche-boards](skills/universal-job-indexer-ats-snagajob-reed-and-niche-boards/SKILL.md) | `source`, `title`, `company`, `platform`, `locations` |
| Unsplash photo search | [unsplash-photo-search-by-topic-collection-and-creator](skills/unsplash-photo-search-by-topic-collection-and-creator/SKILL.md) | `title`, `photographerName`, `orientation`, `width`, `likes` |
| US gas price | [us-gas-price-tracker-by-state-and-metro](skills/us-gas-price-tracker-by-state-and-metro/SKILL.md) | `scope`, `state`, `metro`, `regular`, `priceDate` |
| USAJOBS federal vacancy | [usajobs-federal-vacancy-and-pay-grade-finder](skills/usajobs-federal-vacancy-and-pay-grade-finder/SKILL.md) | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` |
| Vinted, poshmark, depop | [vinted-secondhand-listings-closets-and-seller-feedback](skills/vinted-secondhand-listings-closets-and-seller-feedback/SKILL.md) | `source`, `title`, `price`, `priceAmount`, `priceCurrency` |
| Vrbo, evolve, RedWeek | [vrbo-destination-rental-listings-extractor](skills/vrbo-destination-rental-listings-extractor/SKILL.md) | `source`, `name`, `price`, `totalPrice`, `originalPrice` |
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
| 11 | [Amazon EU Ad Repository Scraper — DSA Ads, Creatives & Reach](skills/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach/SKILL.md) | Amazon | `advertiserName`, `advertisementPurpose`, `firstShown`, `impressionsText` |  |
| 12 | [Amazon Live Shoppable Stream & Creator Tracker](skills/amazon-live-shoppable-stream-and-creator-tracker/SKILL.md) | Amazon | `status`, `title`, `creatorName`, `startTime`, `productCount` | [Watch](https://www.youtube.com/shorts/xjXmJb2knZE) |
| 13 | [Amazon Pharmacy Prescription Price & Prime Discount Lookup](skills/amazon-pharmacy-prescription-price-and-prime-discount-lookup/SKILL.md) | Amazon | `drugName`, `strength`, `dosageForm`, `retailPrice`, `primePrice` |  |
| 14 | [Amazon Prime Video Catalog, Rental Prices & Episode Guide](skills/amazon-prime-video-catalog-rental-prices-and-episode-guide/SKILL.md) | Amazon | `title`, `releaseYear`, `imdbRating`, `amazonRating`, `minRentPrice` | [Watch](https://www.youtube.com/shorts/J8Ni6HzER2k) |
| 15 | [Amazon Product Prices, Details & FBA Profit Calculator](skills/amazon-product-prices-details-and-fba-profit-calculator/SKILL.md) | Amazon | `source`, `title`, `asin`, `price`, `reviewsCount` | [Watch](https://www.youtube.com/shorts/SqsDoB0jyD8) |
| 16 | [Amazon Review Aggregates & Extended History Scraper](skills/amazon-review-aggregates-and-extended-history-scraper/SKILL.md) | Amazon | `productAsin`, `ratingScore`, `reviewTitle`, `reviewDescription`, `isVerified` |  |
| 17 | [Amazon Seller Forums & Seller News Monitor](skills/amazon-seller-forums-and-seller-news-monitor/SKILL.md) | Amazon | `title`, `board`, `author`, `authorRole`, `viewCount` |  |
| 18 | [Amazon Third-Party Seller Discovery & Lead Finder](skills/amazon-third-party-seller-discovery-and-lead-finder/SKILL.md) | Amazon | `sellerName`, `marketplace`, `businessName`, `positiveRatingPercent`, `ratingCountLifetime` |  |
| 19 | [Amazon Wishlist & Registry Scraper](skills/amazon-wishlist-and-registry-scraper/SKILL.md) | Amazon | `title`, `accessClassification`, `asin`, `price`, `rating` | [Watch](https://www.youtube.com/shorts/iUm8vtUsx-4) |
| 20 | [Any News Site Article Extractor: Slashdot, Dezeen & More](skills/any-news-site-article-extractor/SKILL.md) | Any | `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` | [Watch](https://www.youtube.com/shorts/FZq-57jyLMk) |
| 21 | [Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals](skills/apartments-com-rental-listing-and-floor-plan-scraper/SKILL.md) | Apartments.com | `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/YvLah5jotOg) |
| 22 | [Arbeitnow Global Job Board Extractor](skills/arbeitnow-global-job-board-extractor/SKILL.md) | Arbeitnow | `title`, `company`, `location`, `remote`, `jobTypes` | [Watch](https://www.youtube.com/shorts/PzTPHQU9U8g) |
| 23 | [AutoScout24, ParuVendu, OLX & Marktplaats Used Car Listings](skills/autoscout24-car-search-across-9-european-markets/SKILL.md) | AutoScout24 | `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/1r36QCIaT5w) |
| 24 | [AWS Launches, Blog Posts & Service Health Tracker](skills/aws-launches-blog-posts-and-service-health-tracker/SKILL.md) | AWS | `headline`, `title`, `service`, `region`, `status` |  |
| 25 | [AWS Open Data Registry: Datasets, S3 ARNs & Tutorials](skills/aws-open-data-registry-datasets-s3-arns-and-tutorials/SKILL.md) | AWS | `name`, `managedBy`, `updateFrequency`, `resourceCount`, `regionCount` |  |
| 26 | [B2B Lead Finder: Decision Makers & Trade Show Exhibitors](skills/b2b-lead-finder-decision-makers-and-trade-show-exhibitors/SKILL.md) | B2B | `fullName`, `jobTitle`, `seniority`, `department`, `companyName` | [Watch](https://www.youtube.com/shorts/-gCEl2Gs6ME) |
| 27 | [Bayut UAE & Saudi Property Listings, Agents & Transactions](skills/bayut-uae-and-saudi-property-listings-agents-and-transactions/SKILL.md) | Bayut | `externalID`, `market`, `purpose`, `title`, `price` |  |
| 28 | [Bol.com & Coolblue Product Price and Stock Extractor](skills/bol-com-product-search-price-and-stock-extractor/SKILL.md) | Bol.com | `source`, `title`, `price`, `listPrice`, `rating` | [Watch](https://www.youtube.com/shorts/WJTdGkArWLY) |
| 29 | [Booking.com Guest Reviews & Category Scores Extractor](skills/booking-com-guest-reviews-and-category-scores-extractor/SKILL.md) | Booking.com | `hotelName`, `reviewScore`, `reviewDate`, `reviewTitle`, `likedText` |  |
| 30 | [Booking.com Hotel Search & Details Scraper](skills/booking-com-hotel-price-and-amenity-search-scraper/SKILL.md) | Booking.com | `name`, `price`, `pricePerNight`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/jQWhZPI54SI) |
| 31 | [Bulk Email Verifier & Phone Number Validator](skills/bulk-email-deliverability-and-smtp-verification/SKILL.md) | Bulk | `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` | [Watch](https://www.youtube.com/shorts/1JEKtYkrUQY) |
| 32 | [Business Entity Search: 15 US State Registries & GLEIF](skills/business-entity-search-15-us-state-registries-and-gleif/SKILL.md) | Business | `source`, `entityName`, `businessName`, `status`, `formationDate` |  |
| 33 | [CENDOJ Jurisprudence Finder: Spanish Court Rulings & Full Text](skills/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text/SKILL.md) | CENDOJ | `roj`, `ecli`, `court`, `resolutionDate`, `documentUrl` |  |
| 34 | [ChatGPT Search Answer & Citation Tracker](skills/chatgpt-search-answer-and-citation-tracker/SKILL.md) | ChatGPT | `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` | [Watch](https://www.youtube.com/shorts/iaan2PmjlVg) |
| 35 | [China Car Prices: Autohome, Dongchedi, PCauto & 58che](skills/china-car-prices-autohome-dongchedi-pcauto-and-58che/SKILL.md) | China | `source`, `name`, `priceMinWan`, `priceMaxWan`, `rating` |  |
| 36 | [Clinical Trial Registry Search: US, EU, WHO, ISRCTN & EudraCT](skills/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract/SKILL.md) | Clinical | `source`, `briefTitle`, `overallStatus`, `phases`, `conditions` |  |
| 37 | [Collectible Value Guide: PriceCharting, BrickLink & TCGs](skills/pricecharting-game-value-guide-loose-cib-and-graded/SKILL.md) | Collectible | `source`, `title`, `marketPrice`, `loosePrice`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/BpVfCFRMgDc) |
| 38 | [CommercialRealEstate.com.au Sold, Lease Listing Finder](skills/commercialrealestate-com-au-sold-lease-listing-finder/SKILL.md) | CommercialRealEstate.com.au | `displayableAddress`, `suburb`, `state`, `price`, `mainCategory` |  |
| 39 | [Company Intent Scorer: Hiring, Funding & News Signals](skills/company-intent-scorer-hiring-funding-and-news-signals/SKILL.md) | Company | `companyName`, `domain`, `grade`, `score`, `priorityFlag` | [Watch](https://www.youtube.com/shorts/ToA7X4D2VeM) |
| 40 | [Container, Vessel & Freight Tracker: Maersk, MSC & More](skills/multi-carrier-container-and-bill-of-lading-tracker/SKILL.md) | Container, | `source`, `carrier`, `trackingNumber`, `containerNumber`, `vesselName` |  |
| 41 | [Coursera Courses and Specializations Lookup](skills/coursera-courses-and-specializations-lookup/SKILL.md) | Coursera | `title`, `slug`, `level`, `courseUrl` |  |
| 42 | [Coursera, Udacity, DataCamp & More Online Course Catalog](skills/coursera-course-and-specialization-catalog-scraper/SKILL.md) | Coursera, | `source`, `title`, `rating`, `avgRating`, `price` | [Watch](https://www.youtube.com/shorts/cgWw3sAeIOI) |
| 43 | [Crexi Commercial Real Estate, Office & Coworking Listings](skills/crexi-commercial-property-listings-and-pricing-extractor/SKILL.md) | Crexi | `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` | [Watch](https://www.youtube.com/shorts/Zjhi7zCDPpU) |
| 44 | [CruiseMapper Sailing Search by Destination & Date](skills/cruisemapper-sailing-search-by-destination-and-date/SKILL.md) | CruiseMapper | `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` | [Watch](https://www.youtube.com/shorts/0AYPItXppgI) |
| 45 | [Crunchbase News & Funding Coverage Scraper](skills/crunchbase-news-and-funding-coverage-scraper/SKILL.md) | Crunchbase | `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` | [Watch](https://www.youtube.com/shorts/lNlGkZZO5Rs) |
| 46 | [Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets](skills/decrypt-crypto-news-finder-by-category-and-keyword/SKILL.md) | Crypto | `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` | [Watch](https://www.youtube.com/shorts/9wMkmbVIg3U) |
| 47 | [Czech Jobs.cz Postings, Salary & Brigady Finder](skills/czech-jobs-cz-postings-salary-and-brigady-finder/SKILL.md) | Czech | `title`, `company`, `location`, `salaryText`, `employmentTypes` |  |
| 48 | [Designer Portfolio Finder: 99designs, Behance & Dribbble](skills/designer-portfolio-finder-99designs-behance-and-dribbble/SKILL.md) | 99designs | `source`, `name`, `rating`, `reviewRating`, `reviewCount` |  |
| 49 | [DeviantArt Artwork Search, Gallery & Trending Feed](skills/deviantart-artwork-search-gallery-and-trending-feed/SKILL.md) | DeviantArt | `title`, `artistUsername`, `publishedAt`, `views`, `favourites` | [Watch](https://www.youtube.com/shorts/PWCUtkVE180) |
| 50 | [DexScreener, GeckoTerminal & Birdeye DEX Token Tracker](skills/dexscreener-token-pair-and-boosted-token-scraper/SKILL.md) | DexScreener | `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` | [Watch](https://www.youtube.com/shorts/ZnW67ncXJLQ) |
| 51 | [DoorDash Restaurant Finder & Customer Review Extractor](skills/doordash-restaurant-finder-and-customer-review-extractor/SKILL.md) | DoorDash | `storeName`, `averageRating`, `ratingCount`, `cuisines`, `priceRange` |  |
| 52 | [eBay Business Seller Contacts & VAT Directory](skills/ebay-business-seller-contacts-and-vat-directory/SKILL.md) | eBay | `sellerUsername`, `businessName`, `companyName`, `email`, `phone` |  |
| 53 | [eJobs.ro Romania Job Search by City, Industry & Company](skills/ejobs-ro-romania-job-search-by-city-industry-and-company/SKILL.md) | eJobs.ro | `title`, `companyName`, `location`, `contractTypes`, `postedDate` |  |
| 54 | [Ekşi Sözlük Gündem, DEBE, Entry & Author Scraper](skills/eksi-sozluk-gundem-debe-entry-and-author-scraper/SKILL.md) | Ekşi | `title`, `topicTitle`, `authorNick`, `favoriteCount`, `createdAt` |  |
| 55 | [ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket](skills/espn-scores-standings-teams-and-news-by-league/SKILL.md) | ESPN | `source`, `mode`, `sport`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/3l0-w6FeFis) |
| 56 | [Esports Prize Money, Team Rankings & Tournament Results](skills/esports-prize-money-team-rankings-and-tournament-results/SKILL.md) | Esports | `handle`, `teamName`, `gameName`, `tournamentName`, `playerName` |  |
| 57 | [EstateSales.net Estate & Moving Sale Listings Scraper](skills/estatesales-net-estate-and-moving-sale-listings-scraper/SKILL.md) | EstateSales.net | `title`, `saleTypeName`, `startDate`, `endDate`, `city` | [Watch](https://www.youtube.com/shorts/l3UPeKSk00Y) |
| 58 | [EURES, Jobindex & Werk.nl European Job Vacancies](skills/eures-cross-border-job-search-and-vacancy-lookup/SKILL.md) | EURES, | `source`, `title`, `employerName`, `countries`, `salaryText` | [Watch](https://www.youtube.com/shorts/s-50u5Ehi1A) |
| 59 | [Expedia Hotel Rate & Guest Rating Finder](skills/expedia-hotel-rate-and-guest-rating-finder/SKILL.md) | Expedia | `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` | [Watch](https://www.youtube.com/shorts/SR9749Rg_YE) |
| 60 | [Facebook Keyword Search for Videos, Hashtag Posts & Places](skills/facebook-keyword-search-for-videos-hashtag-posts-and-places/SKILL.md) | Facebook | `name`, `caption`, `text`, `publishDate`, `viewCount` |  |
| 61 | [Facebook Marketplace Listing & Price Extractor](skills/facebook-marketplace-listing-and-price-extractor/SKILL.md) | Facebook Marketplace | `title`, `price`, `city`, `state`, `locationText` |  |
| 62 | [Facebook Public Group Directory & Discovery](skills/facebook-public-group-directory-and-discovery/SKILL.md) | Facebook | `groupName`, `memberCount`, `postsLastMonth`, `groupUrl`, `searchKeyword` |  |
| 63 | [Facebook URL to ID & Entity Resolver](skills/facebook-url-to-id-and-entity-resolver/SKILL.md) | Facebook | `name`, `username`, `canonicalUrl`, `status` |  |
| 64 | [Falabella Chile Product & CMR Price Scraper](skills/falabella-chile-product-and-cmr-price-scraper/SKILL.md) | Falabella | `title`, `brand`, `price`, `originalPrice`, `cmrPrice` |  |
| 65 | [Fiverr Gig & Seller Sitemap Directory Scraper](skills/fiverr-gig-and-seller-sitemap-directory-scraper/SKILL.md) | Fiverr | `title`, `gigUrl`, `priceMin`, `priceMax`, `rating` | [Watch](https://www.youtube.com/shorts/JsVKl5TOvJE) |
| 66 | [Food Delivery Menu Scraper: Foodpanda, Talabat, Rappi & More](skills/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more/SKILL.md) | Food | `source`, `name`, `cuisines`, `rating`, `isOpen` |  |
| 67 | [Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour](skills/malt-freelancer-skill-and-rate-finder/SKILL.md) | Freelancer | `source`, `name`, `headline`, `avgRating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/jCNSmoFHv4s) |
| 68 | [Freelancermap Projects & Freelancer Profiles](skills/freelancermap-projects-and-freelancer-profiles/SKILL.md) | Freelancermap | `title`, `name`, `headline`, `company`, `city` |  |
| 69 | [German Company Register & Annual Accounts Lookup](skills/german-company-register-and-annual-accounts-lookup/SKILL.md) | German | `companyName`, `legalForm`, `registerNumber`, `registerCourt`, `city` |  |
| 70 | [Get-in-IT Jobs & Employer Directory Scraper](skills/get-in-it-jobs-and-employer-directory-scraper/SKILL.md) | Get-in-IT | `title`, `companyName`, `primaryLocation`, `careerFields`, `homeOffice` |  |
| 71 | [GitLab Careers Job Listings & Company Profile Extractor](skills/gitlab-careers-job-listings-and-company-profile-extractor/SKILL.md) | GitLab | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/quwZz-RlL0I) |
| 72 | [Global B2B Supplier Finder: Kompass, TradeKey & IQS](skills/global-b2b-supplier-finder-by-product-and-country/SKILL.md) | Global | `source`, `companyName`, `phone`, `email`, `price` | [Watch](https://www.youtube.com/shorts/DtERq3LcfPg) |
| 73 | [Global Hospitality Job Finder: Hcareers, Poached & More](skills/hcareers-hotel-and-restaurant-job-finder-by-category/SKILL.md) | Hcareers | `source`, `title`, `employer`, `location`, `category` | [Watch](https://www.youtube.com/shorts/EHgzKl4Rzzw) |
| 74 | [Goldin Auction Lots, Sold Comps & Grader Intelligence](skills/goldin-auction-lots-sold-comps-and-grader-intelligence/SKILL.md) | Goldin | `title`, `status`, `currentPrice`, `finalPrice`, `grader` |  |
| 75 | [Goodreads, Hardcover & Open Library Book and Author Data](skills/goodreads-book-author-and-listopia-list-scraper/SKILL.md) | Goodreads | `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` | [Watch](https://www.youtube.com/shorts/e5x8QW7iaI4) |
| 76 | [Google AI Mode Answer & Citation Scraper](skills/google-ai-mode-answer-and-citation-scraper/SKILL.md) | Google | `prompt`, `countryCode`, `languageCode`, `answerText`, `citations` |  |
| 77 | [Google Books, Storytel & Libro.fm Book & Audiobook Catalog](skills/google-books-storytel-and-libro-fm-book-and-audiobook-catalog/SKILL.md) | Google | `source`, `title`, `authors`, `averageRating`, `playStorePrice` |  |
| 78 | [Google Business Profile Audit & Local Rival Benchmark](skills/google-business-profile-audit-and-local-rival-benchmark/SKILL.md) | Google | `name`, `primaryKeyword`, `score`, `rating`, `reviewsCount` |  |
| 79 | [Google Careers Job Openings & Salary Extractor](skills/google-careers-job-openings-and-salary-extractor/SKILL.md) | Google | `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` |  |
| 80 | [Google Earth Location Coordinate Finder](skills/google-earth-location-coordinate-finder/SKILL.md) | Google | `place_name`, `google_place_id`, `latitude`, `longitude`, `elevation_meters` |  |
| 81 | [Google Finance Quotes, Analyst & Earnings Data](skills/google-finance-quotes-analyst-and-earnings-data/SKILL.md) | Google | `listName`, `symbol`, `name`, `price`, `priceTargetAverage` |  |
| 82 | [Google Flights Fares with Airline Seat Map & Pitch Data](skills/google-flights-fare-and-itinerary-filter-scraper/SKILL.md) | Google Flights | `source`, `price`, `airline`, `airlineName`, `pitch` | [Watch](https://www.youtube.com/shorts/ntNLhXTe4VE) |
| 83 | [Google Fonts & DaFont Typeface Library Explorer](skills/google-fonts-library-metadata-extractor/SKILL.md) | Google | `source`, `family`, `category`, `isVariable`, `weights` | [Watch](https://www.youtube.com/shorts/tM3zUR3niAc) |
| 84 | [Google Forums Search with Discourse & BiggerPockets Threads](skills/google-forums-search-with-discourse-and-biggerpockets-threads/SKILL.md) | Google | `source`, `title`, `platform`, `community`, `commentCount` |  |
| 85 | [Google Hotels & HomeToGo Vacation Rental Price Finder](skills/google-hotels-and-hometogo-vacation-rental-price-finder/SKILL.md) | Google | `source`, `name`, `guestRating`, `nightlyPrice`, `priceCurrency` |  |
| 86 | [Google Image Search Results & Metadata Scraper](skills/google-image-search-results-and-metadata-scraper/SKILL.md) | Google Search | `engine`, `title`, `sourceDomain`, `imageUrl`, `imageWidth` |  |
| 87 | [Google Jobs Vertical: Pay Bands, Highlights & Apply Routes](skills/google-jobs-vertical-pay-bands-highlights-and-apply-routes/SKILL.md) | Google | `title`, `employerName`, `salary`, `salaryMin`, `salaryMax` |  |
| 88 | [Google Lens Visual Match and Reverse Image Search](skills/google-lens-visual-match-and-reverse-image-search/SKILL.md) | Google | `inputImageUrl`, `title`, `price`, `rating`, `reviewCount` |  |
| 89 | [Google Local Services Ads Provider Finder](skills/google-local-services-ads-provider-finder/SKILL.md) | Google | `name`, `category`, `rating`, `reviewCount`, `phone` |  |
| 90 | [Google Maps Geocoder with Postal Code & Census FIPS Lookup](skills/google-maps-address-and-coordinate-geocoding-lookup/SKILL.md) | Google Maps | `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` | [Watch](https://www.youtube.com/shorts/-0lOqfJ73XA) |
| 91 | [Google Maps Grid-Based Market Saturation Scanner](skills/google-maps-grid-based-market-saturation-scanner/SKILL.md) | Google Maps | `name`, `categoryName`, `totalScore`, `reviewsCount`, `phone` | [Watch](https://www.youtube.com/shorts/uom3-Fy_xFk) |
| 92 | [Google Maps Owner Updates, Offers & Events Monitor](skills/google-maps-owner-updates-offers-and-events-monitor/SKILL.md) | Google Maps | `status`, `businessName`, `title`, `text`, `publishedAt` |  |
| 93 | [Google Maps Photo Gallery Extractor by Category](skills/google-maps-photo-gallery-extractor-by-category/SKILL.md) | Google Maps | `photoIndex`, `photoUrl`, `thumbnailUrl`, `businessName`, `isStreetView` | [Watch](https://www.youtube.com/shorts/Ui4kwP3ShdA) |
| 94 | [Google Maps Place Data & Popular Times (When Available)](skills/google-maps-place-data-and-popular-times-when-available/SKILL.md) | Google Maps | `businessName`, `cid`, `phone`, `rating`, `reviewCount` |  |
| 95 | [Google Maps Related Place & Competitor Finder](skills/google-maps-related-place-and-competitor-finder/SKILL.md) | Google Maps | `relationMode`, `relationQuery`, `totalScore`, `reviewsCount`, `phone` |  |
| 96 | [Google Maps Restaurant Menu & Price Scraper](skills/google-maps-restaurant-menu-and-popular-dish-extractor/SKILL.md) | Google Maps | `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` | [Watch](https://www.youtube.com/shorts/4QaUxl0V_kY) |
| 97 | [Google Maps Sponsored Listings & Local Ads Tracker](skills/google-maps-sponsored-listings-and-local-ads-tracker/SKILL.md) | Google Maps | `advertiserName`, `location`, `adPosition`, `rating`, `reviewCount` |  |
| 98 | [Google Maps Timezone & Local Time Lookup](skills/google-maps-timezone-and-local-time-lookup/SKILL.md) | Google Maps | `mode`, `inputAddress`, `inputLocation`, `placeName`, `formattedAddress` |  |
| 99 | [Google Maps Transit Station Lines, Alerts & Departures](skills/google-maps-transit-station-lines-alerts-and-departures/SKILL.md) | Google Maps | `stationName`, `address`, `agencyName`, `lineNames`, `wheelchairAccessibleEntrance` |  |
| 100 | [Google Maps, OSRM & Valhalla Route and Distance Matrix](skills/google-maps-osrm-and-valhalla-route-and-distance-matrix/SKILL.md) | Google Maps | `source`, `origin`, `destination`, `originResolved`, `destinationResolved` | [Watch](https://www.youtube.com/shorts/RIsJYkdxViY) |
| 101 | [Google My Maps Layer & Placemark Exporter](skills/google-my-maps-layer-and-placemark-exporter/SKILL.md) | Google Maps | `status`, `mapTitle`, `name`, `layer`, `coordinateCount` |  |
| 102 | [Google News & Bing News Article Scraper with Full Text](skills/google-news-keyword-and-full-text-article-scraper/SKILL.md) | Google News | `title`, `source`, `publisher`, `newsSource`, `domain` | [Watch](https://www.youtube.com/shorts/Bjy20zqqfI0) |
| 103 | [Google News Full Coverage Clusters & Publisher Timeline](skills/google-news-full-coverage-clusters-and-publisher-timeline/SKILL.md) | Google News | `storyHeadline`, `publisher`, `publishedAt`, `coverageSection`, `sourceCount` |  |
| 104 | [Google Partners & Developer Groups Directory](skills/google-partners-and-developer-groups-directory/SKILL.md) | Google | `name`, `country`, `website`, `premier`, `profileUrl` |  |
| 105 | [Google People Also Ask Tree Explorer](skills/google-people-also-ask-tree-explorer/SKILL.md) | Google | `seed`, `question`, `depth`, `parentQuestion`, `answerSourceDomain` |  |
| 106 | [Google Play Top Charts, Collections & Events Tracker](skills/google-play-top-charts-collections-and-events-tracker/SKILL.md) | Google Play | `rank`, `title`, `developer`, `rating`, `price` |  |
| 107 | [Google Scholar Metrics & Venue Rankings Scraper](skills/google-scholar-metrics-and-venue-rankings-scraper/SKILL.md) | Google Scholar | `rank`, `venue`, `title`, `h5Index`, `h5Median` |  |
| 108 | [Google Scholar Paper & Citation Search Scraper](skills/google-scholar-paper-and-citation-search-scraper/SKILL.md) | Google Scholar | `title`, `name`, `authors`, `year`, `publication` | [Watch](https://www.youtube.com/shorts/jtGItT4Ff78) |
| 109 | [Google Shopping & Multi-Source Price Comparison Scraper](skills/google-shopping-price-comparison-and-deal-finder/SKILL.md) | Google Shopping | `source`, `title`, `price`, `rating`, `reviewCount` |  |
| 110 | [Google Status History: Search, Cloud & Workspace Incidents](skills/google-status-history-search-cloud-and-workspace-incidents/SKILL.md) | Google Search | `source`, `title`, `begin`, `durationText`, `statusImpact` | [Watch](https://www.youtube.com/shorts/GrX-Qwv53Tk) |
| 111 | [Google Store Ratings & ResellerRatings Merchant Reviews](skills/google-store-ratings-and-resellerratings-merchant-reviews/SKILL.md) | Google | `source`, `storeName`, `storeDomain`, `storeRating`, `reviewCount` |  |
| 112 | [Google Street View Panorama & Capture Date Finder](skills/google-street-view-panorama-and-capture-date-finder/SKILL.md) | Google | `mode`, `latitude`, `longitude`, `distanceMeters`, `streetViewUrl` |  |
| 113 | [Google Translate Bulk: Text, Dataset & Language Detection](skills/google-translate-bulk-text-dataset-and-language-detection/SKILL.md) | Google | `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` | [Watch](https://www.youtube.com/shorts/butstUaTw4I) |
| 114 | [Google Travel Explore Destination Deals](skills/google-travel-explore-destination-deals/SKILL.md) | Google | `originCode`, `destinationName`, `country`, `region`, `price` |  |
| 115 | [Google Trends Interest & Related Query Scraper](skills/google-trends-interest-and-related-query-scraper/SKILL.md) | Google Trends | `searchTerms`, `title`, `geoName`, `averageInterest`, `growthPercent` | [Watch](https://www.youtube.com/shorts/gDZBpA25UB8) |
| 116 | [Google Videos Search Scraper: Videos Tab & Shorts](skills/google-videos-search-scraper-videos-tab-and-shorts/SKILL.md) | Google | `title`, `platform`, `channelName`, `duration`, `publishedAt` |  |
| 117 | [Google Workspace, Atlassian, Monday & More App Review Extractor](skills/google-workspace-marketplace-app-review-extractor-by-app-id/SKILL.md) | Google | `source`, `appName`, `rating`, `reviewTitle`, `reviewText` | [Watch](https://www.youtube.com/shorts/HsSSxfYWOAk) |
| 118 | [Google X-Ray Lead Finder: LinkedIn & GitHub Leads](skills/google-x-ray-lead-finder-linkedin-and-github-leads/SKILL.md) | LinkedIn | `mode`, `name`, `headline`, `company`, `followerCount` |  |
| 119 | [GrabFood Restaurants, Menus & Delivery Fees Scraper](skills/grabfood-restaurants-menus-and-delivery-fees-scraper/SKILL.md) | GrabFood | `name`, `cuisineText`, `rating`, `voteCount`, `distanceKm` |  |
| 120 | [Greenhouse & ATS Job Board Scraper: Open Roles by Company](skills/greenhouse-ats-job-board-lookup-by-company/SKILL.md) | Greenhouse | `source`, `title`, `companySlug`, `companyName`, `location` |  |
| 121 | [Grocery Prices & Specials: Coles, FairPrice, Morrisons & More](skills/grocery-prices-and-specials-coles-fairprice-morrisons-and-more/SKILL.md) | Grocery | `source`, `name`, `price`, `wasPrice`, `originalPrice` |  |
| 122 | [GulfTalent Jobs & Salary Benchmarks](skills/gulftalent-job-listings-across-16-middle-east-markets/SKILL.md) | GulfTalent | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/QleqU-hmQcI) |
| 123 | [Handshake Campus Jobs & Employer Showcase Extractor](skills/handshake-campus-jobs-and-employer-showcase-extractor/SKILL.md) | Handshake | `title`, `company`, `location`, `salary`, `postedDate` | [Watch](https://www.youtube.com/shorts/P8pIw6mEL2I) |
| 124 | [HeadHunter (hh.ru) Vacancies, Employers & Resume Search](skills/headhunter-hh-ru-vacancies-employers-and-resume-search/SKILL.md) | HeadHunter | `title`, `employerName`, `salaryFrom`, `salaryTo`, `salaryCurrency` |  |
| 125 | [HiBid & Auction House Lots: Christie's, Sotheby's & more](skills/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more/SKILL.md) | HiBid | `source`, `title`, `auctionTitle`, `auctioneerName`, `soldPrice` |  |
| 126 | [Himalayas, Arc.dev & More Remote Tech Jobs with Salaries](skills/himalayas-remote-job-finder-with-salary-and-tech-stack/SKILL.md) | Himalayas | `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` | [Watch](https://www.youtube.com/shorts/OwuknGY8obI) |
| 127 | [Hiring.cafe Job Listings & Salary Filter Scraper](skills/hiring-cafe-job-listings-and-salary-filter-scraper/SKILL.md) | Hiring.cafe | `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/XzfG5AZIakk) |
| 128 | [Hostelworld Hostels, Rooms & Reviews Finder](skills/hostelworld-hostels-rooms-and-reviews-finder/SKILL.md) | Hostelworld | `name`, `rating`, `pricePerNight`, `city`, `reviewDate` |  |
| 129 | [Houzz & Home Service Pro Directory: Reviews and Contacts](skills/houzz-pro-directory-finder-by-city-and-category/SKILL.md) | Houzz | `source`, `companyName`, `ratingValue`, `reviewCount`, `phoneNumber` |  |
| 130 | [IKEA Multi-Country Product Catalog Extractor](skills/ikea-multi-country-product-catalog-extractor/SKILL.md) | IKEA | `name`, `typeName`, `price`, `rating`, `ratingCount` | [Watch](https://www.youtube.com/shorts/xa7JuBJ6dZQ) |
| 131 | [IMDb People & Celebrity Profile Scraper](skills/imdb-people-and-celebrity-profile-scraper/SKILL.md) | IMDb | `name`, `title`, `year`, `category`, `event` |  |
| 132 | [IMDb Release Calendar & User List Exporter](skills/imdb-release-calendar-and-user-list-exporter/SKILL.md) | IMDb | `title`, `name`, `releaseDate`, `rating`, `userRating` |  |
| 133 | [IMDb Trivia, Parents Guide & Family Age Ratings](skills/imdb-trivia-parents-guide-and-family-age-ratings/SKILL.md) | IMDb | `source`, `title`, `rating`, `ratingAuthority`, `ageRating` |  |
| 134 | [IMDb, Rotten Tomatoes & Metacritic Movie Ratings Scraper](skills/imdb-top-charts-and-advanced-title-search/SKILL.md) | IMDb | `source`, `title`, `rating`, `ratingScale`, `metascore` | [Watch](https://www.youtube.com/shorts/DyN3DKQzLEk) |
| 135 | [Imovirtual Portugal Rent & Sale Listing Scraper](skills/imovirtual-portugal-rent-and-sale-listing-scraper/SKILL.md) | Imovirtual | `title`, `price`, `area`, `bedrooms`, `typology` |  |
| 136 | [ImportYeti US Importer & Global Supplier Search](skills/importyeti-us-importer-and-global-supplier-search/SKILL.md) | ImportYeti | `companyName`, `dataset`, `country`, `address`, `totalShipments` | [Watch](https://www.youtube.com/shorts/tova28w1KgU) |
| 137 | [Indeed Global Job Scraper with Company Salary Reports](skills/indeed-global-job-scraper-with-company-salary-reports/SKILL.md) | Indeed | `positionName`, `displayTitle`, `company`, `rating`, `salary` | [Watch](https://www.youtube.com/shorts/33f3pNEO6Oc) |
| 138 | [India Business Listings: Justdial, AskLaila, Sulekha & More](skills/india-business-listings-justdial-asklaila-sulekha-and-more/SKILL.md) | India | `source`, `name`, `rating`, `reviewCount`, `phone` |  |
| 139 | [India Company Registry (MCA) Lookup & New Incorporations](skills/india-company-registry-mca-lookup-and-new-incorporations/SKILL.md) | India | `cin`, `llpin`, `din`, `name`, `status` |  |
| 140 | [Inmuebles24 & Vivanuncios Mexico Property Scraper](skills/inmuebles24-and-vivanuncios-mexico-property-scraper/SKILL.md) | Inmuebles24 | `source`, `operation`, `priceAmount`, `priceCurrency`, `bedrooms` |  |
| 141 | [Instagram Posts & Reels Data Scraper](skills/instagram-posts-and-reels-data-scraper/SKILL.md) | Instagram | `status`, `post_url`, `username`, `like_count`, `comment_count` | [Watch](https://www.youtube.com/shorts/-nIeo_RmQdw) |
| 142 | [Instagram Profile Scraper - Bio & Posts](skills/instagram-profile-scraper-bio-and-posts/SKILL.md) | Instagram | `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` | [Watch](https://www.youtube.com/shorts/nzKBrC6H3rc) |
| 143 | [Instagram Transcript Scraper - Reels & Video](skills/instagram-transcript-scraper-reels-and-video/SKILL.md) | Instagram | `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/sQqDEfzBX8A) |
| 144 | [Jobicy Remote Tech and IT Jobs Scraper](skills/jobicy-remote-tech-and-it-jobs-scraper/SKILL.md) | Jobicy | `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` | [Watch](https://www.youtube.com/shorts/xrWHTI4sdVM) |
| 145 | [JobTeaser Graduate & Internship Listings Finder](skills/jobteaser-graduate-and-internship-listings-finder/SKILL.md) | JobTeaser | `title`, `companyName`, `locationText`, `contractText`, `publishedDateText` |  |
| 146 | [Kiwi.com Flight Fares & Popular Routes Scraper](skills/kiwi-com-flight-fares-and-popular-routes-scraper/SKILL.md) | Kiwi.com | `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` | [Watch](https://www.youtube.com/shorts/cRfYPHknITE) |
| 147 | [Kleinanzeigen Classifieds Listing & Attribute Scraper](skills/kleinanzeigen-classifieds-listing-and-attribute-scraper/SKILL.md) | Kleinanzeigen | `title`, `price`, `priceCurrency`, `postalCode`, `city` |  |
| 148 | [Klook Activity Search & City Browser Scraper](skills/klook-activity-search-and-city-browser-scraper/SKILL.md) | Klook | `title`, `city`, `price`, `originalPrice`, `rating` |  |
| 149 | [Lemon8 Category, Creator, Post & Comment Scraper](skills/lemon8-category-creator-post-and-comment-scraper/SKILL.md) | Lemon8 | `title`, `authorHandle`, `region`, `likeCount`, `publishTime` |  |
| 150 | [Levels.fyi Tech Pay & H-1B Salary Data Scraper](skills/levels-fyi-tech-pay-and-h-1b-salary-data-scraper/SKILL.md) | Levels.fyi | `source`, `company`, `jobFamily`, `level`, `baseSalary` |  |
| 151 | [Lever Job Board Scraper — Global & EU Boards](skills/lever-job-board-postings-by-company-slug/SKILL.md) | Lever | `title`, `companySlug`, `location`, `salaryText`, `createdAt` | [Watch](https://www.youtube.com/shorts/Fj8lsPbASu0) |
| 152 | [LinkedIn Account Signals: Content, Hiring & Talent Intelligence](skills/linkedin-account-signals-content-hiring-and-talent-intelligence/SKILL.md) | LinkedIn | `sourceName`, `companyName`, `whyNowScore`, `pathScore`, `matchScore` |  |
| 153 | [LinkedIn Job Demand & Salary Index](skills/linkedin-job-demand-and-salary-index/SKILL.md) | LinkedIn | `keyword`, `location`, `companyName`, `openRoles`, `hiringVelocityScore` |  |
| 154 | [LinkedIn News Annual Rankings Extractor](skills/linkedin-news-annual-rankings-extractor/SKILL.md) | LinkedIn | `listName`, `year`, `edition`, `rank`, `entityName` |  |
| 155 | [LinkedIn Products & Services Directory Scraper](skills/linkedin-products-and-services-directory-scraper/SKILL.md) | LinkedIn | `providerName`, `productName`, `serviceCategoryName`, `category`, `rating` |  |
| 156 | [LinkedIn Public Profile Credentials & Company Lookup](skills/linkedin-public-profile-credentials-and-company-lookup/SKILL.md) | LinkedIn | `name`, `headline`, `location`, `currentTitle`, `followersCount` |  |
| 157 | [Local Business Lead Finder: Google Maps, Hotfrog & Open Data](skills/local-business-lead-finder-google-maps-hotfrog-and-open-data/SKILL.md) | Google Maps | `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` | [Watch](https://www.youtube.com/shorts/ofD2844kDPQ) |
| 158 | [local.ch Business Finder by Canton & Category](skills/local-ch-business-finder-by-canton-and-category/SKILL.md) | local.ch | `name`, `category`, `phone`, `rating`, `reviewCount` |  |
| 159 | [Lowe's, Menards, Toolstation & OBI Home Improvement Prices](skills/lowe-s-price-stock-and-specification-scraper/SKILL.md) | Lowe's | `source`, `title`, `price`, `originalPrice`, `rating` | [Watch](https://www.youtube.com/shorts/9XQOM-dOnq4) |
| 160 | [Meta AI Answer, Source & Brand Share-of-Voice Tracker](skills/meta-ai-answer-source-and-brand-share-of-voice-tracker/SKILL.md) | Meta | `prompt`, `locale`, `status`, `answerWordCount`, `citedDomains` |  |
| 161 | [Meta Careers Jobs, Teams & Compensation Tracker](skills/meta-careers-jobs-teams-and-compensation-tracker/SKILL.md) | Meta | `title`, `teams`, `locationNames`, `datePosted`, `compensationMinimum` | [Watch](https://www.youtube.com/shorts/0DqDf3-CNFM) |
| 162 | [Meta Political Ad Spend Report Exporter](skills/meta-political-ad-spend-report-exporter/SKILL.md) | Meta | `countryCode`, `pageName`, `regionName`, `amountSpent`, `numberOfAds` |  |
| 163 | [Michigan LARA & Multi-State Professional License Lookup](skills/michigan-lara-and-multi-state-professional-license-lookup/SKILL.md) | Michigan | `source`, `licenseNumber`, `name`, `licenseStatus`, `licenseExpirationDate` |  |
| 164 | [Milanuncios Spain Classifieds Search, Ads & Sellers](skills/milanuncios-spain-classifieds-search-ads-and-sellers/SKILL.md) | Milanuncios | `title`, `price`, `priceLabel`, `categoryPath`, `city` |  |
| 165 | [MLB Stats, Statcast & FanGraphs Leaderboard Scraper](skills/official-mlb-team-schedule-and-stat-line-scraper/SKILL.md) | MLB | `source`, `playerName`, `teamName`, `gamePk`, `officialDate` | [Watch](https://www.youtube.com/shorts/srC1eEWh3HA) |
| 166 | [MLB Teams, Player Search & Season Schedule Lookup](skills/mlb-teams-player-search-and-season-schedule-lookup/SKILL.md) | MLB | `teamName`, `playerName`, `eventName`, `homeTeam`, `awayTeam` | [Watch](https://www.youtube.com/shorts/4VOTofCYCmk) |
| 167 | [Monster Jobs, Salaries & Company Careers Extractor](skills/monster-jobs-salaries-and-company-careers-extractor/SKILL.md) | Monster | `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` |  |
| 168 | [Multi-League Sports Results, Rankings & Odds Lookup](skills/multi-league-season-results-and-team-lookup/SKILL.md) | Multi-League | `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/-_kZpsDWfXw) |
| 169 | [Multi-Site Used Car Search: AutoTempest, iSeeCars & More](skills/multi-site-used-car-search-autotempest-iseecars-and-more/SKILL.md) | Multi-Site | `source`, `title`, `year`, `price`, `priceCurrency` |  |
| 170 | [NCAA Stats & Scores: Leaderboards, Polls & Standings](skills/ncaa-stats-and-scores-leaderboards-polls-and-standings/SKILL.md) | NCAA | `value`, `title`, `rank`, `playerName`, `hasBoxscore` | [Watch](https://www.youtube.com/shorts/vvaGMFD_zL0) |
| 171 | [NetEase Cloud Music Scraper: Songs, Charts & Comments](skills/netease-cloud-music-song-chart-and-playlist-scraper/SKILL.md) | NetEase Cloud Music | `name`, `artist`, `album`, `rankPosition`, `playlistName` | [Watch](https://www.youtube.com/shorts/k3LbS3Z4Eqc) |
| 172 | [New Jersey Business Registry Lookup & Name Checker](skills/new-jersey-business-registry-lookup-and-name-checker/SKILL.md) | NJ business registry | `businessName`, `entityTypeAbbr`, `entityTypeFull`, `city`, `incorporatedDate` | [Watch](https://www.youtube.com/shorts/tGV77V4rMqk) |
| 173 | [NHTSA VIN Decoder, Vehicle Specs & MPG Lookup](skills/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup/SKILL.md) | NHTSA | `make`, `model`, `modelYear`, `overallRating`, `rating` | [Watch](https://www.youtube.com/shorts/ho0CJbNfHIE) |
| 174 | [NPI Registry & Medicare Provider Lookup by Specialty](skills/npi-registry-and-medicare-provider-lookup-by-specialty/SKILL.md) | NPI | `source`, `npi`, `firstName`, `lastName`, `practicePhone` |  |
| 175 | [Onion Directory & Contact Metadata Scraper](skills/onion-directory-and-contact-metadata-scraper/SKILL.md) | Onion | `name`, `onionUrl`, `categories`, `source`, `status` |  |
| 176 | [OnlineJobs.ph Filipino Remote Job Search & Salary Scraper](skills/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper/SKILL.md) | OnlineJobs.ph | `title`, `employerName`, `salaryText`, `salaryMonthlyMinPhp`, `salaryMonthlyMaxPhp` |  |
| 177 | [OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats](skills/op-gg-league-of-legends-tier-list-and-win-rate-tracker/SKILL.md) | OP.GG | `source`, `championName`, `tier`, `tierNumber`, `tierRank` | [Watch](https://www.youtube.com/shorts/8n_zHdGyO-4) |
| 178 | [Open Source Package & Vulnerability Lookup: OSV, NVD & More](skills/open-source-package-and-vulnerability-lookup-osv-nvd-and-more/SKILL.md) | Open | `source`, `name`, `package`, `version`, `severityScore` |  |
| 179 | [Open-Meteo Weather, Air Quality, NWS Alerts & Tides Lookup](skills/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup/SKILL.md) | Open-Meteo | `source`, `location`, `city`, `state`, `county` | [Watch](https://www.youtube.com/shorts/op3Q_oOAW3Q) |
| 180 | [Our World in Data Charts, CDC WONDER & CO2 Data](skills/our-world-in-data-chart-and-article-extractor/SKILL.md) | Our | `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` | [Watch](https://www.youtube.com/shorts/xuD__9J05do) |
| 181 | [Paste Site Keyword Leak Finder (Pastebin, Gist & More)](skills/paste-site-keyword-leak-finder-pastebin-gist-and-more/SKILL.md) | Paste | `source`, `title`, `author`, `postedAt`, `matchedKeyword` |  |
| 182 | [Petrovich & Lemanapro Building Materials Price Scraper](skills/petrovich-and-lemanapro-building-materials-price-scraper/SKILL.md) | Petrovich | `source`, `title`, `price`, `brand`, `sku` |  |
| 183 | [Pexels, Vecteezy & Mixkit Stock Photos, Videos & Icons](skills/pexels-stock-media-scraper/SKILL.md) | Pexels, | `source`, `prefix`, `packSlug`, `title`, `name` | [Watch](https://www.youtube.com/shorts/8eZdJt-fTS0) |
| 184 | [Pinterest Pins, Profiles, Boards & Idea Topics Scraper](skills/pinterest-pins-profiles-boards-and-idea-topics-scraper/SKILL.md) | Pinterest | `title`, `description`, `creatorFollowerCount`, `commentCount`, `likeCount` |  |
| 185 | [Pinterest Search Demand & Keyword Insights](skills/pinterest-trending-topics-and-shopping-category-scraper/SKILL.md) | Pinterest | `term`, `title`, `name`, `region`, `rank` | [Watch](https://www.youtube.com/shorts/14Wbs-96RPg) |
| 186 | [PistonHeads UK Used Car Classifieds Scraper](skills/pistonheads-uk-used-car-classifieds-scraper/SKILL.md) | PistonHeads | `title`, `make`, `model`, `year`, `price` |  |
| 187 | [Polymarket Market Odds & Volume Scraper](skills/polymarket-market-odds-and-volume-scraper/SKILL.md) | Polymarket | `question`, `eventTitle`, `category`, `outcomePrices`, `bestBid` |  |
| 188 | [Property Finder MENA Listings & Brokerage Contacts](skills/property-finder-mena-listings-and-agent-contact-extractor/SKILL.md) | Property Finder | `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` | [Watch](https://www.youtube.com/shorts/ExDie33zpoE) |
| 189 | [PSA, NGC, CGC & PMG Graded Collectible Population Lookup](skills/psa-card-grade-population-lookup/SKILL.md) | PSA, | `subject`, `cardNumber`, `variety`, `setName`, `setYear` | [Watch](https://www.youtube.com/shorts/DGsjqR6TqJM) |
| 190 | [Public Google Workspace Exporter: Sheets, Docs, Forms & Drive](skills/public-google-workspace-exporter-sheets-docs-forms-and-drive/SKILL.md) | Public | `title`, `name`, `sheetTitle`, `rowNumber`, `questionText` |  |
| 191 | [RateMDs, Healthgrades & Therapist Directory Review Finder](skills/ratemds-patient-review-and-practice-finder/SKILL.md) | RateMDs, | `source`, `name`, `providerName`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/wLv0kE08pBI) |
| 192 | [REALTOR.ca Canada Property Listings Scraper](skills/realtor-ca-canada-property-listings-scraper/SKILL.md) | REALTOR.ca | `mlsNumber`, `priceDisplay`, `addressFull`, `city`, `province` |  |
| 193 | [Recipe & Cocktail Finder: Delish, Epicurious & MealDB](skills/recipe-and-cocktail-finder-delish-epicurious-and-mealdb/SKILL.md) | Recipe | `source`, `name`, `ratingValue`, `totalTimeMinutes`, `recipeYield` |  |
| 194 | [Reddit Activity Stats & Posting Trends](skills/reddit-activity-stats-and-posting-trends/SKILL.md) | Reddit | `entity`, `metric`, `periodStart`, `periodEnd`, `count` |  |
| 195 | [Reddit Keyword Monitor with Score & Karma Filters](skills/reddit-keyword-monitor-with-score-and-karma-filters/SKILL.md) | Reddit | `search_term`, `title`, `author`, `subreddit_prefixed`, `score` |  |
| 196 | [Reddit Media Archiver — Download Videos, Galleries & GIFs](skills/reddit-media-archiver-download-videos-galleries-and-gifs/SKILL.md) | Reddit | `postTitle`, `subreddit`, `author`, `width`, `height` |  |
| 197 | [Reddit Multi-Mode Scraper for Posts, Comments & Profiles](skills/reddit-multi-mode-scraper-for-posts-comments-and-profiles/SKILL.md) | Reddit | `subreddit_prefixed`, `title`, `author`, `score`, `commentCount` | [Watch](https://www.youtube.com/shorts/3TmxkUNaB0U) |
| 198 | [Reddit User Karma & Post History Extractor](skills/reddit-user-karma-and-post-history-extractor/SKILL.md) | Reddit | `username`, `title`, `body`, `subreddit_prefixed`, `score` |  |
| 199 | [RemoteOK Job Board Tag & Region Filter Tool](skills/remoteok-job-board-tag-and-region-filter-tool/SKILL.md) | RemoteOK | `company`, `location`, `salaryMin`, `salaryMax`, `tags` | [Watch](https://www.youtube.com/shorts/f_fiQonRv2U) |
| 200 | [Remotive, RemoteOK & WWR Remote Job Finder](skills/remotive-remote-job-listings-extractor/SKILL.md) | Remotive, | `title`, `source`, `companyName`, `category`, `salary` | [Watch](https://www.youtube.com/shorts/AjZAnkYAjJE) |
| 201 | [Rozee.pk Jobs: Search, City, Category & Company](skills/rozee-pk-jobs-search-city-category-and-company/SKILL.md) | Rozee.pk | `title`, `companyName`, `city`, `salaryText`, `experienceText` | [Watch](https://www.youtube.com/shorts/3_rjYChQsM4) |
| 202 | [SAM.gov Federal Contract & Award Notice Scraper](skills/sam-gov-federal-contract-and-award-notice-scraper/SKILL.md) | SAM.gov | `title`, `department`, `agency`, `postedDate`, `responseDeadline` |  |
| 203 | [San Francisco Building Permit Lookup Scraper](skills/san-francisco-building-permit-lookup-scraper/SKILL.md) | San | `permitNumber`, `permitTypeDefinition`, `status`, `fullAddress`, `neighborhood` |  |
| 204 | [Seek.com.au Job Search with Salary & Work-Type Filters](skills/seek-com-au-job-search-with-salary-and-work-type-filters/SKILL.md) | Seek.com.au | `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` | [Watch](https://www.youtube.com/shorts/RnAktOn7kOE) |
| 205 | [Shein Home Feed & ROMWE Fashion Product Scraper](skills/shein-homepage-featured-products-scraper/SKILL.md) | Shein | `source`, `title`, `salePrice`, `salePriceText`, `retailPrice` | [Watch](https://www.youtube.com/shorts/v49XzsQ6pEg) |
| 206 | [Shopify Store Product & Price Extractor for Any Brand](skills/shopify-store-catalog-and-pricing-extractor/SKILL.md) | Shopify | `title`, `price`, `compareAtPrice`, `available`, `vendor` | [Watch](https://www.youtube.com/shorts/398NV7q-K6w) |
| 207 | [SimplyHired Job Search & Salary Parser](skills/simplyhired-job-search-and-salary-parser/SKILL.md) | SimplyHired | `title`, `company`, `salary`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/2DgY4KaZdxE) |
| 208 | [Skiplagged Route Fare & Booking Provider Finder](skills/skiplagged-route-fare-and-booking-provider-finder/SKILL.md) | Skiplagged | `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` | [Watch](https://www.youtube.com/shorts/bDwdFhoy6lQ) |
| 209 | [Snapchat Discover Publisher Show Extractor](skills/snapchat-discover-publisher-show-extractor/SKILL.md) | Snapchat | `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` | [Watch](https://www.youtube.com/shorts/sKAG0of-EC4) |
| 210 | [Snapchat Topic Spotlight Feed & Content Tag Extractor](skills/snapchat-topic-spotlight-feed-and-content-tag-extractor/SKILL.md) | Snapchat | `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` | [Watch](https://www.youtube.com/shorts/8X4vE4jUEWo) |
| 211 | [SofaScore Live Scores, Standings & Match Data](skills/sofascore-live-scores-standings-and-team-search-data/SKILL.md) | SofaScore | `name`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` | [Watch](https://www.youtube.com/shorts/qMmkq9VlH8k) |
| 212 | [startup.jobs Category & Keyword Job Scraper](skills/startup-jobs-category-and-keyword-job-scraper/SKILL.md) | startup.jobs | `title`, `company`, `location`, `salary`, `postedAt` | [Watch](https://www.youtube.com/shorts/SOMB7J9-Iak) |
| 213 | [Steam Game Reviews & Playtime Extractor](skills/steam-game-reviews-and-playtime-extractor/SKILL.md) | Steam | `gameTitle`, `rating`, `reviewText`, `authorName`, `authorPlaytimeForever` | [Watch](https://www.youtube.com/shorts/SPN2mTIbS5M) |
| 214 | [StockTwits & Xueqiu Stock Sentiment and Trending Tickers](skills/stocktwits-ticker-sentiment-and-trending-symbol-feed/SKILL.md) | StockTwits | `source`, `symbol`, `stockName`, `title`, `price` | [Watch](https://www.youtube.com/shorts/Xv7gw9VMcEc) |
| 215 | [StockX & GOAT Sneaker Prices, Sales & Release Dates](skills/stockx-and-goat-sneaker-prices-sales-and-release-dates/SKILL.md) | StockX | `source`, `siteName`, `lowestAskPrice`, `price`, `retailPrice` |  |
| 216 | [TAAFT, Replicate & Hugging Face AI Tool and Model Directory](skills/taaft-replicate-and-hugging-face-ai-tool-and-model-directory/SKILL.md) | TAAFT, | `source`, `name`, `category`, `pricingSummary`, `averageRating` |  |
| 217 | [Taiwan Forums Scraper: PTT & Dcard Posts, Search & Comments](skills/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments/SKILL.md) | Taiwan | `platform`, `board`, `forumName`, `likeCount`, `commentCount` |  |
| 218 | [Target Store Directory & Multi-Store Pickup Stock Checker](skills/target-store-directory-and-multi-store-pickup-stock-checker/SKILL.md) | Target | `mode`, `storeName`, `city`, `stateCode`, `storePrice` |  |
| 219 | [TEAC & TEAR Tax Doctrine Finder: Spanish Tax Rulings & Criteria](skills/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria/SKILL.md) | TEAC | `source`, `tribunal`, `resolutionDate`, `calificacion`, `subject` | [Watch](https://www.youtube.com/shorts/Uyvf6JOH3mI) |
| 220 | [The Conversation Academic Article Finder](skills/the-conversation-academic-article-finder/SKILL.md) | The | `title`, `authors`, `publishedAt`, `section`, `articleUrl` | [Watch](https://www.youtube.com/shorts/d_ckrRLxNxQ) |
| 221 | [Threads Public Post, Reply & Profile Data Extractor](skills/threads-public-post-reply-and-profile-data-extractor/SKILL.md) | Threads | `authorUsername`, `postText`, `likeCount`, `commentCount`, `shareCount` | [Watch](https://www.youtube.com/shorts/VrUu5YRxyMo) |
| 222 | [Thumbtack Pro Vetting & Hire Signal Scraper](skills/thumbtack-pro-vetting-and-hire-signal-scraper/SKILL.md) | Thumbtack | `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` | [Watch](https://www.youtube.com/shorts/zVHuEmGEoNE) |
| 223 | [TikTok Creator Finder — Keyword Search & Follower Filters](skills/tiktok-creator-finder-keyword-search-and-follower-filters/SKILL.md) | TikTok | `rank`, `username`, `displayName`, `verified`, `followerCount` |  |
| 224 | [TikTok DSA Ads Transparency Library Scraper](skills/tiktok-dsa-ads-transparency-library-scraper/SKILL.md) | TikTok | `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` | [Watch](https://www.youtube.com/shorts/1UPfWnMYNCE) |
| 225 | [TikTok Explore Feed Trending Post Scraper](skills/tiktok-explore-feed-trending-post-scraper/SKILL.md) | TikTok | `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` | [Watch](https://www.youtube.com/shorts/EfkUb9StRys) |
| 226 | [TikTok Hashtag Momentum & Top Creator Tracker](skills/tiktok-hashtag-momentum-and-top-creator-tracker/SKILL.md) | TikTok | `rankIndex`, `hashtagName`, `publishCnt`, `vv` | [Watch](https://www.youtube.com/shorts/C3buLaYtlGg) |
| 227 | [TikTok Keyword Discovery — Videos, Photos, Hashtags & Creators](skills/tiktok-keyword-search-and-discovery-scraper/SKILL.md) | TikTok | `rank`, `caption`, `playCount`, `likeCount`, `commentCount` |  |
| 228 | [TikTok Keyword Suggestion & Hashtag Demand Research](skills/tiktok-keyword-suggestion-and-hashtag-demand-research/SKILL.md) | TikTok | `keyword`, `source`, `language`, `ecomIntent`, `hashtagViewCount` |  |
| 229 | [TikTok Lookalike Creator Finder: Similar Creators & Signals](skills/tiktok-lookalike-creator-finder-similar-creators-and-signals/SKILL.md) | TikTok | `rank`, `username`, `nickname`, `similarityScore`, `followers` |  |
| 230 | [TikTok Post & Slideshow Detail Scraper](skills/tiktok-post-and-slideshow-detail-scraper/SKILL.md) | TikTok | `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/ec-4Qn_JBjI) |
| 231 | [TikTok Stories & LIVE Stream Archiver](skills/tiktok-stories-and-live-stream-archiver/SKILL.md) | TikTok | `recordStatus`, `username`, `roomTitle`, `createdAt`, `peakViewers` |  |
| 232 | [TikTok Verified Mention Tracker](skills/tiktok-verified-mention-tracker/SKILL.md) | TikTok | `targetUsername`, `postUrl`, `author.followerCount`, `playCount`, `likeCount` | [Watch](https://www.youtube.com/shorts/06JYF6pVjgE) |
| 233 | [Trading Economics, FRED & Scrap Metal Price Data](skills/trading-economics-market-indicator-and-calendar-scraper/SKILL.md) | Trading Economics | `source`, `name`, `indicatorName`, `metalName`, `priceValue` | [Watch](https://www.youtube.com/shorts/RkCCLYJi_8Y) |
| 234 | [Traveloka & RedDoorz Hotel Rates, Reviews & Travel Guides](skills/traveloka-indonesia-lodging-and-xperience-articles/SKILL.md) | Traveloka | `source`, `name`, `starRating`, `userRating`, `rating` | [Watch](https://www.youtube.com/shorts/dIzPWENXIU0) |
| 235 | [Trip.com Hotel Search & Nightly Price Finder](skills/trip-com-hotel-search-and-nightly-price-finder/SKILL.md) | Trip.com | `name`, `address`, `starRating`, `rating`, `pricePerNight` | [Watch](https://www.youtube.com/shorts/L7Fxc14pbkU) |
| 236 | [Tripadvisor, Atlas Obscura & Pet-Friendly Travel Finder](skills/tripadvisor-hotel-restaurant-and-attraction-finder/SKILL.md) | TripAdvisor | `source`, `name`, `title`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/3i9W8Dz2Sf4) |
| 237 | [Twitch Live Stream, Channel & VOD Metadata Extractor](skills/twitch-live-stream-channel-and-vod-metadata-extractor/SKILL.md) | Twitch | `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/Z310zru69Lk) |
| 238 | [Udemy Course Catalog & Instructor Finder](skills/udemy-course-catalog-and-instructor-finder/SKILL.md) | Udemy | `title`, `primaryInstructor`, `avgRating`, `price`, `discountPrice` |  |
| 239 | [UK Osteopath Register (GOsC) Scraper](skills/uk-osteopath-register-gosc-scraper/SKILL.md) | UK | `name`, `registrationNumber`, `practisingStatus`, `statusCategory`, `isPractising` |  |
| 240 | [Universal Job Indexer: ATS, Snagajob, Reed & Niche Boards](skills/universal-job-indexer-ats-snagajob-reed-and-niche-boards/SKILL.md) | Universal | `source`, `title`, `company`, `platform`, `locations` |  |
| 241 | [Unsplash Photo Search by Topic, Collection & Creator](skills/unsplash-photo-search-by-topic-collection-and-creator/SKILL.md) | Unsplash | `title`, `photographerName`, `orientation`, `width`, `likes` | [Watch](https://www.youtube.com/shorts/X227KkxNLKE) |
| 242 | [US Gas Price Tracker by State & Metro](skills/us-gas-price-tracker-by-state-and-metro/SKILL.md) | US | `scope`, `state`, `metro`, `regular`, `priceDate` | [Watch](https://www.youtube.com/shorts/vk5zArCYqg0) |
| 243 | [US Walkability, Transit & Bike Score Extractor](skills/us-walkability-transit-and-bike-score-extractor/SKILL.md) | Walk Score | `address`, `city`, `walkScore`, `transitScore`, `bikeScore` | [Watch](https://www.youtube.com/shorts/yCT9c3LRopU) |
| 244 | [USAJOBS Federal Vacancy & Pay Grade Finder](skills/usajobs-federal-vacancy-and-pay-grade-finder/SKILL.md) | USAJOBS | `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` | [Watch](https://www.youtube.com/shorts/Rv496geYbdg) |
| 245 | [Username Search & Cross-Platform Identity Resolution](skills/username-search-and-cross-platform-identity-resolution/SKILL.md) | Username | `username`, `foundCount`, `verifiedCount`, `checkedCount` | [Watch](https://www.youtube.com/shorts/5BiPc08D-UE) |
| 246 | [Video Discovery: Dailymotion, TED, Vimeo, YouTube & More](skills/dailymotion-video-discovery-by-topic-and-channel/SKILL.md) | YouTube | `source`, `title`, `ownerUsername`, `views`, `likes` |  |
| 247 | [Vinted, Poshmark, Depop & Mercari Resale Listings](skills/vinted-secondhand-listings-closets-and-seller-feedback/SKILL.md) | Vinted | `source`, `title`, `price`, `priceAmount`, `priceCurrency` | [Watch](https://www.youtube.com/shorts/VCHAQHB6-D8) |
| 248 | [VivaReal Brazil Real Estate Listings by City & Price](skills/vivareal-colombia-real-estate-listings-by-city-and-price/SKILL.md) | VivaReal | `title`, `price`, `condoFee`, `area`, `totalArea` | [Watch](https://www.youtube.com/shorts/F1klh4jCh3Q) |
| 249 | [Vrbo, Evolve, RedWeek & Airbnb Vacation Rental Listings](skills/vrbo-destination-rental-listings-extractor/SKILL.md) | Airbnb | `source`, `name`, `price`, `totalPrice`, `originalPrice` | [Watch](https://www.youtube.com/shorts/AI7QWQE1hKU) |
| 250 | [Wallapop Listings by Keyword, Item & Seller](skills/wallapop-listings-by-keyword-item-and-seller/SKILL.md) | Wallapop | `title`, `price`, `condition`, `city`, `views` | [Watch](https://www.youtube.com/shorts/EJCzy_P_cWk) |
| 251 | [Walmart, Ross & Grocery Outlet Store Locator and Sellers](skills/walmart-store-finder-and-marketplace-seller-scraper/SKILL.md) | Walmart | `source`, `name`, `storeName`, `city`, `phone` | [Watch](https://www.youtube.com/shorts/TDuEw8PwtnA) |
| 252 | [Wayfair, Pottery Barn & Dunelm Furniture Price Tracker](skills/wayfair-pottery-barn-and-dunelm-furniture-price-tracker/SKILL.md) | Wayfair, | `source`, `siteName`, `price`, `previousPrice`, `ratingValue` | [Watch](https://www.youtube.com/shorts/pz8LDjzt3jw) |
| 253 | [Waze Live Traffic: Alerts, Jams & Routes](skills/waze-live-traffic-alerts-jams-and-routes/SKILL.md) | Waze | `alertCategory`, `street`, `city`, `country`, `level` | [Watch](https://www.youtube.com/shorts/yZfbt6_Wk3E) |
| 254 | [We Work Remotely Job Listings & Salary Extractor](skills/we-work-remotely-job-listings-and-salary-extractor/SKILL.md) | We Work Remotely | `title`, `company`, `category`, `salary`, `postedAt` | [Watch](https://www.youtube.com/shorts/aJWSYR7WvXE) |
| 255 | [Website Contact Crawler: Emails, Phones & Socials for Leads](skills/website-contact-crawler-emails-phones-and-socials-for-leads/SKILL.md) | Any website | `domain`, `websiteUrl`, `emails`, `phones`, `socialLinks` | [Watch](https://www.youtube.com/shorts/MHdeuiVwMZA) |
| 256 | [Website Crawler to Markdown with SEO Metadata & Tech Stack](skills/domain-scoped-site-crawler-for-markdown-datasets/SKILL.md) | Website | `url`, `title`, `depth`, `wordCount`, `httpStatusCode` |  |
| 257 | [Workday Careers Site Job Listings Extractor](skills/workday-careers-site-job-listings-extractor/SKILL.md) | Workday | `title`, `tenant`, `location`, `postedOn` | [Watch](https://www.youtube.com/shorts/cP29fxKOpvM) |
| 258 | [World Market, Panduro, IKEA & Nordic Craft Product Scraper](skills/world-market-product-scraper/SKILL.md) | World Market | `source`, `market`, `price`, `originalPrice`, `rating` | [Watch](https://www.youtube.com/shorts/Fkk6_86DIpM) |
| 259 | [WTA Washington Trails, Hike Details & Trip Reports](skills/washington-trails-association-hike-and-trip-report-finder/SKILL.md) | WTA | `trailName`, `region`, `lengthMiles`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/0sgh1HcSZeM) |
| 260 | [X Broadcast Viewer History & Replay Link Scraper](skills/x-broadcast-viewer-history-and-replay-link-scraper/SKILL.md) | X | `title`, `state`, `viewersNow`, `viewersTotal`, `viewerHistoryAvailable` | [Watch](https://www.youtube.com/shorts/qz4_2L_skN8) |
| 261 | [X Community Notes Dataset Explorer](skills/x-community-notes-dataset-explorer/SKILL.md) | X | `classification`, `currentStatus`, `createdAt`, `citedUrlCount`, `ratingCount` |  |
| 262 | [X Post, Reply & Engaged Audience Lookup by Link or ID](skills/x-post-reply-and-profile-lookup-by-link-or-id/SKILL.md) | X | `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/KNhmHdh3ySA) |
| 263 | [Yahoo Auctions Japan Live & Sold Auction Scraper](skills/yahoo-auctions-japan-keyword-and-category-price-scraper/SKILL.md) | Yahoo | `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` | [Watch](https://www.youtube.com/shorts/FZOnl38BKOc) |
| 264 | [Yelp Business Profile, Hours & Menu Extractor](skills/yelp-business-profile-hours-and-menu-extractor/SKILL.md) | Yelp | `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` | [Watch](https://www.youtube.com/shorts/DgvlRzMA0Bo) |
| 265 | [Yelp Business Reviews & Food Truck Vendor Directory](skills/yelp-business-search-and-review-scraper/SKILL.md) | Yelp | `source`, `name`, `rating`, `reviewCount`, `price` | [Watch](https://www.youtube.com/shorts/5-c0S5bTA0I) |
| 266 | [YouTube Caption & Whisper AI Transcript Extractor](skills/youtube-caption-and-whisper-ai-transcript-extractor/SKILL.md) | YouTube | `video_id`, `title`, `channel_name`, `publishedAt`, `commentCount` |  |
| 267 | [YouTube Channel Contact Email Finder](skills/youtube-channel-contact-email-finder/SKILL.md) | YouTube | `handle`, `name`, `url`, `primaryEmail`, `emails` | [Watch](https://www.youtube.com/shorts/3zo7idHTMJA) |
| 268 | [YouTube Channel Video Catalog & Profile Scraper](skills/youtube-channel-video-catalog-and-profile-scraper/SKILL.md) | YouTube | `title`, `viewCount`, `duration`, `publishedTimeText`, `url` | [Watch](https://www.youtube.com/shorts/xDHs0bY3IkI) |
| 269 | [YouTube Community Posts, Polls & Comments Scraper](skills/youtube-community-tab-post-and-poll-scraper/SKILL.md) | YouTube | `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/1C7fkD7-Irg) |
| 270 | [YouTube Frame & Storyboard Extractor — Frames at Any Timestamp](skills/youtube-frame-and-storyboard-extractor-frames-at-any-timestamp/SKILL.md) | YouTube | `videoTitle`, `timestampHms`, `chapterTitle`, `frameWidth`, `frameHeight` |  |
| 271 | [YouTube Search Results & Entity Type Scraper](skills/youtube-search-results-and-entity-type-scraper/SKILL.md) | YouTube | `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` | [Watch](https://www.youtube.com/shorts/cENEfxTSy1Y) |
| 272 | [YouTube Shopping Products & Channel Store Scraper](skills/youtube-shopping-products-and-channel-store-scraper/SKILL.md) | YouTube | `productTitle`, `priceText`, `merchantName`, `shelfTitle`, `channelName` |  |
| 273 | [YouTube Trending Feed Extractor by Category & Market](skills/youtube-trending-feed-extractor-by-category-and-market/SKILL.md) | YouTube | `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` | [Watch](https://www.youtube.com/shorts/IntXPE8numc) |
| 274 | [YouTube Video Comment & Reply Thread Scraper](skills/youtube-video-comment-and-reply-thread-scraper/SKILL.md) | YouTube | `authorName`, `text`, `likeCount`, `replyCount`, `isHearted` |  |
| 275 | [YouTube Video Metadata & Chapter Extractor](skills/youtube-video-metadata-and-chapter-extractor/SKILL.md) | YouTube | `url`, `title`, `viewCount`, `likeCount`, `commentCount` | [Watch](https://www.youtube.com/shorts/7aje3REbe24) |
| 276 | [Zillow County Home Value Trends — ZHVI 6 & 12-Month Change](skills/zillow-research-county-home-value-trend-scraper/SKILL.md) | Zillow | `countyName`, `stateCode`, `stateName`, `metro`, `latestValue` | [Watch](https://www.youtube.com/shorts/ZHpo1ej5zvc) |
| 277 | [Zillow Distressed Property Finder by City or ZIP](skills/zillow-distressed-property-finder-by-city-or-zip/SKILL.md) | Zillow | `url`, `address`, `city`, `state`, `price` | [Watch](https://www.youtube.com/shorts/4Km7Xc_ex-w) |
| 278 | [Zillow Upcoming Open House Finder by City or ZIP](skills/zillow-upcoming-open-house-finder-by-city-or-zip/SKILL.md) | Zillow | `startDateTime`, `endDateTime`, `address`, `city`, `price` | [Watch](https://www.youtube.com/shorts/tAyaRqw55ow) |
| 279 | [Zillow, HotPads & PropertyShark Home Listings and Sales](skills/zillow-hotpads-and-propertyshark-home-listings-and-sales/SKILL.md) | Zillow | `source`, `address`, `price`, `soldPrice`, `beds` | [Watch](https://www.youtube.com/shorts/bNjKOMdRlSY) |
| 280 | [Zlaté stránky Slovak Business & Review Finder](skills/zlate-stranky-slovak-business-and-review-finder/SKILL.md) | Zlaté | `name`, `categories`, `phone`, `rating`, `reviewCount` | [Watch](https://www.youtube.com/shorts/o7QvcSSIMWA) |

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
