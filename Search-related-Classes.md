## Search Engines

* SearchEngine
  * AzureEngine
    * AzureCompositeEngine
    * AzureWebEngine
    * HostedAzureImageEngine
  * BingV5Engine
    * BingV6Search
      * BingV6ImageSearch
      * BingV6WebSearch
  * GoogleSearch
  * OasisSearch
* SearchEngineAdapter

## Search Models

* ApiSearch
* ImageSearch
* Search
  * ApiCommercialSearch
  * FilterableSearch
    * BlendedSearch
      * ApiBlendedSearch
  * OdieSearch
    * OdieImageSearch
  * WebSearch

## Relevant Modules

### lib/search_engine_response_diagnostics.rb

* simply provides a `diagnostics` hash attribute mainly to guarantee its presence for `SearchImpression.log` to use
* any search object that gets passed to `SearchImpression.log` needs to have this
* currently only code in `SearchOnCommercialEngine` ever sets this attribute

### lib/search_on_commercial_engine.rb

* performs error-handling in the case of unexpected exceptions occurring when calling the API
* pulls any API response diagnostics off of the API response and attaches them to the search model (or adapter)
