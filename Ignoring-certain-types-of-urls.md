You can also provide specific attributes that the spider should adopt depending on the type of page that is visited. This can be done via the `Meta` spider options. See .

## Restrict search to

For instance, let's say we wanted to restrict url discovery to only a very specific section of the page. In which case, using `restrict_search_to` can tell the spider to ONLY get urls from that section.

```python
from kryptone.base import SiteCrawler

class MyScrapper(SiteCrawler):
    start_url = 'http://example.com'
    
    class Meta:
        restrict_search_to = [
            '[class="row products-list"]'
        ]

```

In this specific case, only the urls within the HTML tag with the class of `row products-list` will be considered by the spider.

**IMPORTANT** If the section was not found, the default habit of getting all the urls on the page will be used.