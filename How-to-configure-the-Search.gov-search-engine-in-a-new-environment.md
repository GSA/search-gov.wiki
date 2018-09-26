# Prerequisites
[Set up I14y](https://github.com/GSA/search-gov/wiki/Setting-up-i14y-with-usasearch-for-development)

# Steps
1. In the search-gov console, create an I14y drawer with the handle `'searchgov'`:
```ruby
> I14yDrawer.create!(handle: 'searchgov', description: 'drawer containing documents for the Search.gov search engine')
```

That should generate a new Elasticsearch index:
```
$ curl localhost:9256/_cat/indices/*searchgov*/?v
health status index                                   uuid                   pri rep docs.count docs.deleted store.size pri.store.size
yellow open   development-i14y-documents-searchgov-v1 7Xam03R8RzOyEzinjV3rcA   1   1          0            0       162b           162b
```

2. Populate the drawer

- With [Resque](https://github.com/GSA/search-gov#asynchronous-tasks) running, add a new domain on the [Search.gov Domains super admin page](http://localhost:3000/admin/searchgov_domains).
- The `SearchgovDomainPreparerJob` will run in the background to set the domain scheme and status, and enqueue the `SitemapIndexerJob` to index the sitemap urls. (Note, when testing, it helps to test a domain with a limited number of sitemap URLs, such as `search.gov`: https://search.gov/sitemap.xml)
- Refresh the "Search.gov Domains" page to verify that the "URLs count" for your domain has increased. The "Unfetched URLs Count" will decrease as the URLs are indexed.

3. Create a test affiliate

- On the ["Sites" super admin page](http://localhost:3000/admin/affiliates), create a new affiliate.
- Edit that affiliate and set the search engine to "SearchGov".
- Visit the site admin Domains page for that affiliate (`/sites/<affiliate id>/domains`), and add your test domain.
- Visit the search page for your test affiliate (`/search?affiliate=<affiliate name>`), and run a test search. You should see search results for your test domain, and "Powered by Search.gov" in the bottom right.
