Urls gathered on the page can be filtered. This process is executed just before they are added to `urls_to_visit` container.

This is very useful in situations where we want to ignore certain pages that would be useless for crawling. Filtereing urls is done with `URLPassesTest` and `UrlPassesRegexTest`.

For instance , let's say we want to avoid any url that contains `/shirts/`:

```python
from kryptone.base import BaseCrawler
from kryptone.utils.urls import URLPassesTest

class MyScrapper(BaseCrawler):
    start_url = 'http://example.com'
    
    class Meta:
        url_passes_tests = [
            URLPassesTest('base_pages', paths=[
                '/shirts/'
            ])
        ]
```

```python
from kryptone.base import BaseCrawler
from kryptone.utils.urls import URLPassesTest

class MyScrapper(BaseCrawler):
    start_url = 'http://example.com'
    
    class Meta:
        url_passes_tests = [
            UrlPassesRegexTest('base_pages', regex=r'^\/shirts\/')
        ]
```