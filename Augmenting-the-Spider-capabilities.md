## Ecommerce mixin

The `EcommerceCrawlerMixin` enhances the capabilities of the base SpiderCrawler by providing specialized functionalities tailored for crawling ecommerce websites. This mixin equips your spider with efficient tools for gathering product data, managing product pages, and saving relevant information for further analysis or processing.

__Functionality Overview:__

* __Product Data Management:__ Easily add, save, and bulk-handle product data obtained during crawling. Manage individual products, handle duplicates, and efficiently process product images.
* __Product Page Identification:__ Identify and capture product pages using specific HTML element IDs or classes. This feature allows for targeted analysis and screenshot capture of product-related content.

```python
add_product(data, collection_id_regex=None, avoid_duplicates=False, duplicate_key='id_or_reference')
````

Add products to the internal list of product containers, facilitating easy management and processing of product data.

```python
save_product(data, collection_id_regex=None, avoid_duplicates=False, duplicate_key='id_or_reference')
```

Save single product data to a JSON file in the project's media folder for data persistence and future retrieval

```python
bulk_add_products(data, collection_id_regex=None)
```

Add multiple products to the internal list of product containers in bulk, streamlining the handling of large datasets

```python
bulk_save_products(data=None, collection_id_regex=None)
```

Save multiple products at once to the underlying container or a specified JSON file, enhancing efficiency in data storage and management

```python
save_images(product, path, filename=None, download_first=False)
```

Asynchronously save product images to the project's media folder for efficient image management and retrieval

```python
capture_product_page(current_url, , product=None, element_class=None, element_id=None, prefix=None, force=False)
```

Identify and capture product pages based on specified HTML element IDs or classes, facilitating focused analysis and screenshot capture for further review.