[Cromur Profile Scraper](https://apify.com/getdataforme/cromur-profile-scraper?fpr=data)

## Introduction

The Cromur Profile Scraper is a powerful Apify Actor designed to extract detailed product information from Cromur, a popular marketplace for digital products like WordPress plugins, themes, and software bundles. It automates the collection of key data points such as product names, descriptions, prices, images, and availability, enabling efficient data gathering for e-commerce analysis, market research, and business intelligence. By leveraging Apify's robust crawling infrastructure, this Actor ensures reliable, scalable scraping with minimal setup.

## Features

- **Comprehensive Data Extraction**: Scrapes essential product details including name, description, SKU, brand, images, pricing, and availability status.
- **Flexible URL Handling**: Supports multiple start URLs for targeted or broad scraping campaigns.
- **High Performance**: Utilizes CheerioCrawler for fast, lightweight parsing of HTML content.
- **Error-Resilient**: Built-in handling for common web scraping challenges like rate limits and dynamic content.
- **Structured Output**: Delivers clean, JSON-formatted data ready for integration into databases, analytics tools, or reports.
- **Customizable Limits**: Configurable maximum requests per crawl to control scope and avoid overloading sources.
- **Apify Integration**: Seamlessly runs on Apify's cloud platform with real-time monitoring and export options.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrls | array | Yes | An array of URLs to start the scraping process. Each URL should point to a Cromur product page or category. | `[{"url": "https://cromur.com/yoast-wordpress-seo-premium-bundle/"}]` |
| maxRequestsPerCrawl | integer | No | The maximum number of requests the crawler can make during a single run. Helps manage resource usage and avoid bans. Default is 100. | `50` |

## Example Usage

### Input JSON

```
{
  "startUrls": [
    {
      "url": "https://cromur.com/yoast-wordpress-seo-premium-bundle/"
    }
  ],
  "maxRequestsPerCrawl": 10
}
```

### Output JSON

```
[
  {
    "name": "Yoast- wordpress SEO premium BUNDLE",
    "description": "It is true that when we have a website it is extremely necessary to have themes or plugins that help us to manage our website in an optimal and simple way, there is nothing better and recommended by experts that you have everything in one as offered by Yoast- wordpress SEO premium BUNDLE.\r\n\r\nYoast- wordpress SEO premium BUNDLE is a totally complete plugin that offers you the best of all yoast plugins making the process of managing and creating your account much easier.\r\nWhat is Yoast- wordpress SEO premium BUNDLE\r\n&amp;nbsp;\r\n\r\nYoast- wordpress SEO premium BUNDLE is a wordpress premium plugin that combines the powers and advantages of all yoast plugins, this makes it possible to optimize your shop in a quite simple way always.\r\n\r\nYoast SEO Premium helps you to improve your ranking in search engines. This plugin comes with social previews, a redirect manager, internal link suggestions and 24/7 premium support.\r\nYoast Features - wordpress SEO premium BUNDLE\r\n\r\n\r\n- Optimize for keywords, key phrases, synonyms, related keywords and all forms of words of those.\r\n\r\n&amp;nbsp;\r\n\r\n- Make sure Google, Pinterest and other platforms know exactly what your page is about by adding schema.org data in the right way - faster indexing, rich results!\r\n\r\n&amp;nbsp;\r\n\r\n- Introduced a revolutionary way to collect data in WordPress, creating a faster, safer, and better experience. For you, the web, and the world.\r\n\r\n&amp;nbsp;\r\n\r\n&amp;nbsp;\r\n\r\n- Manually monitor all pages\r\n\r\n&amp;nbsp;\r\n\r\n- Preview your page\r\n\r\n&amp;nbsp;\r\n\r\n- Previews from Google, Facebook and Twitter\r\n\r\n&amp;nbsp;\r\n\r\n- You can set a main category for your publication and determine the taxonomy for each page of your website.\r\n\r\n&amp;nbsp;\r\n\r\n- Avoid confusing Google with duplicate content by setting up canonical URLs.\r\n\r\n&amp;nbsp;\r\n\r\n- Yoast SEO works in both the classic and block editor\r\n\r\n&amp;nbsp;\r\n\r\n&amp;nbsp;\r\n\r\n- No matter if you know about robots.txt, .htaccess files, clean URL permanent link or site maps - Yoast SEO ensures that your technical setup rolls out the red carpet for the search engines.\r\nHow Yoast works - wordpress SEO premium BUNDLE\r\n\r\n\r\nIn Yoast SEO, you can enter the keyword or key phrase by which you want your publication or page to be ranked in the search results. We then check your content to see if you are using the keywords often enough, but not too often, and in the right places.\r\n\r\nThat way, you're really optimizing your text. With this addition to Yoast SEO Premium, you can ensure that no other WordPress add-on comes close to how Google will see your text.\r\n\r\nInternal linking is extremely important because it helps search engines understand the structure of your site. But adding links by hand is slow, tedious, and downright annoying. With the internal linking feature in Yoast SEO Premium, that's a thing of the past. This function analyzes your text and suggests links to related publications as you type. Eliminating all the hassle of internal links.\r\nDownload Yoast - wordpress SEO premium BUNDLE\r\n&amp;nbsp;\r\n\r\nYou can download Yoast- wordpress SEO premium BUNDLE on our website so you can have all the benefits and functions that this great package brings to your website making your business grow more and more\r\n\r\nYoast SEO and WooCommerce are an excellent combination if you are serious about selling online. No wonder both are among the top 10 most downloaded WordPress add-ons in the world. This is why Yoast was created - wordpress SEO premium BUNDLE that gives you everything you need to sell better on the web.",
    "sku": 22,
    "brand": null,
    "image": "https://cromur.com/wp-content/uploads/2020/05/Yoast-wordpress-SEO-premium-BUNDLE.png",
    "url": "https://cromur.com/yoast-wordpress-seo-premium-bundle/",
    "price": "4.99",
    "priceCurrency": "EUR",
    "priceValidUntil": "2027-12-31",
    "taxIncluded": false,
    "availability": "InStock",
    "seller": "Cromur",
    "ratingValue": null,
    "reviewCount": null
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data on digital product trends, pricing strategies, and competitor offerings to inform business decisions.
- **Competitive Intelligence**: Monitor rival products on Cromur to track features, updates, and market positioning.
- **Price Monitoring**: Automate tracking of product prices and availability for dynamic pricing or discount alerts.
- **Content Aggregation**: Collect detailed descriptions and images for content creation, blogs, or product catalogs.
- **Academic Research**: Extract data for studies on e-commerce, digital marketplaces, or software ecosystems.
- **Business Automation**: Integrate scraped data into workflows for inventory management, lead generation, or sales automation.

## Installation and Usage

1. Search for "Cromur Profile Scraper" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs data in JSON format as an array of objects, each representing a scraped product. Key fields include:

- `name`: Product title.
- `description`: Detailed product description, often including features and benefits.
- `sku`: Unique stock-keeping unit identifier.
- `brand`: Brand name (may be null).
- `image`: URL to the product image.
- `url`: Direct link to the product page.
- `price`: Current price as a string.
- `priceCurrency`: Currency code (e.g., "EUR").
- `priceValidUntil`: Expiration date for the price.
- `taxIncluded`: Boolean indicating if tax is included.
- `availability`: Stock status (e.g., "InStock").
- `seller`: Seller name.
- `ratingValue` and `reviewCount`: User ratings (may be null if unavailable).

This structured format ensures easy parsing and integration.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---

Extract comprehensive product data from Cromur with ease! This scraper pulls names, descriptions, prices, images, and more for market research, competitive analysis, and automation. Key features: flexible URL inputs, high-speed crawling, and JSON exports. Perfect for e-commerce insights and business intelligence. Try it now on Apify! (148 characters)