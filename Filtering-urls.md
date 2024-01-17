Urls gathered on the page can be filtered. This process is executed just before they are added to the `urls_to_visit` container.

This is very useful in situations where we want to ignore certain pages that would be useless for crawling or ignore specific sections of the page where we do not want to gather urls. Filtering urls is done with `URLIgnoreTest` and `URLIgnoreRegexTest` through the `Meta` option `url_ignore_tests` which accepts a list.

## URLIgnoreTest

For instance , let's say we want to avoid any url that contains `/shirts/`. We can either use the `path` parameter:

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
The list of strings within this option should be sections of a path that will be matched to one or many of the provided elements to ignore.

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