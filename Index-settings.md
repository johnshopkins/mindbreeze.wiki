## Creating a new index

1. In the [Mindbreeze admin](https://search.jh.edu:8443/), go to the Configuration tab, then click Indices.
2. In the Indicies tab, click the add button (plus sign with green asterisk)
3. Check “Advanced settings”
4. Setup
    1. Enter a Display Name (nice name)
    2. Enter an Index Path (/data/indices/{machine_name})
    3. If this is a public website, check Unrestricted Public Access
    4. If this is a public website, uncheck Enforce ACL Evaluation
    5. Uncheck Disable unrestricted privileged services. This step is recommended. It allows administrators to access all content in the index using the Mindbreeze Administration Servlets. Servlet access is helpful for verifying indexing and troubleshooting purposes, but is not required for indexing or search to function.
5. Query Transformation Services: add things like synonyms, stemmers, etc...
    1. SynonymTransformer: Add reference to file that contains your synonym info (i.e. /data/resources/synonyms-jhu.csv)
    2. StemmerTransformer
        1. Enter `english` in Languages
        2. Enter `/data/resources/stemmervoc_en.csv` in Path to Vocabulary
        3. Check Stemmer enabled
        4. Check Transliterate all variants
    3. Term2DocumentBoost: Add reference to file that contains your query boosting info
        1. Enter the document path to the query boost document in Term to Document Boost CSV File Path
        2. Enter the document path to the relevance settings document in Default Relevance Options JSON File Path
6. Datasources
    1. Click the add button
    2. Setup
        1. For a web crawl, choose “Web” in the Category dropdown
        2. Enter a Category Instance, which is a machine name for this crawler
        3. Enter a Source Name, which is the nice name of the category instance
    3. Webpage
        1. Enter a Crawling Root, which is usually just the root URL of your site (include protocol). You can add multiple crawling roots if you like.
        2. Enter a URL Regex to limit the crawler to index just the website you want (since it will follow and index all links). For example, to limit indexed pages to the Hub, enter `.*hub\.jhu\.edu.*`
        3. Enter regular expressions for items you want to exclude from the index in URL Exclude Pattern. This should include things like certain file types that you do not want to include.
        4. Set a Maximum Link Depth, which defines how many hops the crawler makes from the crawling root. You can leave it blank to follow all links, but Fishbowl recommends you set this. If you have a site with lots of archives (like the Hub), it may be best to create a sitemap.
        5. Check Delta Crawling if your crawling root is a sitemap.
        6. Check Cleanup non matching URLs from Index if you would like (on save) to remove any documents from the index that no longer match your settings. It is recommended to turn this on.
    4. Content Extraction: defines where in the HTML document Mindbreeze can find specific content
        1. Title: XPath expression matching the title tag (`//title`) or another tag you want Mindbreeze to extract from (example: from the h1 tag: `//h1`
        2. Content: XPath expression matching the div where the content is located. For example, if your content is located in a div with a ID of `main-content`, the XPath would be `//div[contains(@id,'main-content’)]`
        3. Exclude Tags from Content: XPath expression matching any content you want to remove from the Content
    1. Extract Metadata: enables you to extract metadata from documents to use in filtering. Note: date format follows [ICU format](http://userguide.icu-project.org/formatparse/datetime)
        1. Adding new
            1. Click the add button
            2. Name: Nice name of the metadata item (I think this is used as the filter name, so give it proper caps)
            3. XPath: XPath expression of the element to extract the data from. Example, to get the value of the `og:description` meta tag, use `//meta[@property='og:description']/@content`. You can add multiple XPath expressions by separating them with a pipe.
        2. Overriding Mindbreeze defaults: it is sometimes helpful to override Mindbreeze default meta; for example, when you want to set the preview thumbnail specifically or when you want to set the canonical URL to avoid duplicates in the index
            1. Canocial URL: use `header/mes:key` as the name
            1. Preview thumbnail: use `mesthumbnailurl` as the name
    1. Exclude Documents With Matching Elements: exclude documents that have elements in the HTML that match a specific pattern (like robots tags)
        1. Add new
        2. Add the XPath. For example, to exclude pages with robots/noindex meta tags, the XPath is: `//meta[@name='robots' and contains(@content, 'noindex’)]`


## Alter content ingested by the Mindbreeze
For example, if you want to remove part of the title on each page. In this example, I'' remove everything after the pipe in a title.

1. Go to Entity Recognition Parameter
2. Enter a Pattern Rule. Example: `value=/^[^|]+/.`
3. Add metadata definition
4. Enter `value` in If Rule Matches
5. Enter a name for this new value in Name. For example: ProperTitleValue
6. Enter `{{ value }}` in Value
7. Select ‘String’ in Format
8. Enter the name of the metadata element you want to alter in In Existing Metadata. Example: `ProperTitle`

## Use meta data for filtering

1. Go to Aggregated Metadata Keys
2. Enter the names of the metadata by which you want to filter, separated by a semicolon

## Reindexing

There are two ways to reindex an index. You _can_ go to Services and select your index for reindexing. The only issue with this is that is restarts _all_ indices.

To reindex without restarting all indices:

1. Go to Configuration > Indices > Your index
2. Change the include regex pattern to something like `.*reindex\.hub\.jhu\.edu.*` rather than the original `.*staging\.hub\.jhu\.edu.*`
3. Let the crawler remove all the items from the index that do not belong
4. Revert the include regular expression back to `.*staging\.hub\.jhu\.edu.*`


## Debugging

Debug items in an index
* Use this form https://search.jh.edu:8443/index/{index_port}/find to find the ID of an indexed document
* Use this form https://search.jh.edu:8443/index/{index_port}/documents to enter that ID and see the metadata of an indexed document