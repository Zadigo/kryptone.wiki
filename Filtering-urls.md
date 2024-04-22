Before URLs are added to the urls_to_visit container, they can undergo a filtering process based on user-defined criteria. This step allows users to selectively exclude certain pages deemed irrelevant for crawling or disregard specific sections of a page from which URLs should not be gathered.

URL filtering, facilitated by classes such as `URLIgnoreTest` and `URLIgnoreRegexTest`, offers a means to refine the scope of a web crawl, ensuring that only pertinent URLs are considered for traversal.

__Implementation__

The filtering mechanism is integrated into the spider's configuration via the `Meta` option `url_ignore_tests`, which accepts a list of filtering rules. These rules, defined using instances of `URLIgnoreTest` or `URLIgnoreRegexTest`, specify criteria for URLs to be excluded from further traversal.

```python
from kryptone.base import SiteCrawler
from kryptone.utils.urls import URLIgnoreTest, URLIgnoreRegexTest

class MyWebScraper(SiteCrawler):
    class Meta:
        url_ignore_tests = [
            URLIgnoreTest(name="Ignore Example Pages", paths=["/example"]),
            URLIgnoreRegexTest(name="Ignore Numbers", regex=r"\/\d+")
        ]
```

In this example, URLs containing "/example" in their path or numeric segments are filtered out, as specified by the defined rules.

URL filtering enhances the precision and efficiency of web crawls, empowering you to extract targeted data while minimizing extraneous traversal by:

* Focusing you crawling session on relevant content
* Improving efficiency by excluding unnecessary pages
* Providing flexibility to tailor crawling behavior based on specific requirements

## URLIgnoreTest

The URLIgnoreTest class provides a straightforward means to filter out URLs based on specific path criteria. For example, suppose we wish to avoid any URL containing `/shirts/`. We can achieve this by utilizing the paths parameter:

```python
from kryptone.base import SiteCrawler
from kryptone.utils.urls import URLIgnoreTest

class MyScrapper(SiteCrawler):
    start_url = 'http://example.com'
    
    class Meta:
        url_ignore_tests = [
            URLIgnoreTest('base_pages', paths=[
                '/shirts/'
            ])
        ]
```

In the above example, any URL with `/shirts/` in its path will be excluded from further traversal. The paths parameter accepts a list of strings representing sections of a URL path to be matched for exclusion.

## URLIgnoreRegexTest

For more complex path matching, use `URLIgnoreRegexTest`:

```python
from kryptone.base import SiteCrawler
from kryptone.utils.urls import URLIgnoreRegexTest

class MyScrapper(SiteCrawler):
    start_url = 'http://example.com'
    
    class Meta:
        url_ignore_tests = [
            URLIgnoreRegexTest('base_pages', regex=r'^\/shirts\/')
        ]
```

## Url gather ignore tests

Another way of modifying the crawling technique of your spider is to specify pages on which the spider never try to gather urls. For example, let's say we want to prevent the spider from gathering urls on `http://example.com/product-1` pages. By implementing a regex, the spider will ignore url gathering on pages that end with `product-1` or `product-2` : 

```python
class MyScrapper(SiteCrawler):
    start_url = 'http://example.com'
    
    class Meta:
        url_gather_ignore_tests = [
            'product\-\d+'
        ]
```

## Url rule tests

While the methods above are great if you actually know the urls you do not want to visit, on websites that have thousands of pages, this might not be very optimal. Using `url_rule_tests`, you can indicate to the spider to ONLY keep urls that match the regex patterns.

```python
class MyScrapper(SiteCrawler):
    start_url = 'http://example.com'
    
    class Meta:
        url_rule_tests = [
            'product\-\d+'
        ]
```

In the above example, only urls that match `product-1` or `product-2` will be added to the urls to visit.