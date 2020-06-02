search-gov uses the [VCR gem](https://github.com/vcr/vcr) to record and play back API responses in tests. 

# Configuration
VCR is [configured](https://relishapp.com/vcr/vcr/v/3-0-3/docs/configuration) in `spec/support/vcr_setup.rb` and `features/support/vcr_setup.rb` (at some point, those files should be consolidated).

# Tika 
We use [Apache Tika](https://tika.apache.org/) for parsing PDF, Excel, and other application document files. To use Tika locally and record interactions in your specs, you'll need to install it and run the Tika REST server:
```
> brew install tika
> tika-rest-server
```

# Re-recording cassettes
## Basic Usage
Currently, most cassettes are not re-recorded. Bing-related spec cassettes are re-recorded every two months (`vcr: { re_record_interval: 2.months }`). When the cassettes have expired, you can update them using the following process:

First, checkout the master branch of [I14y](https://github.com/gsa/i14y) and run the server in test mode (required for the cucumber tests that hit the i14y server):  
`$ RAILS_ENV=test rails s -p 8081`

Run the tika server (TODO: don't re-record Tika requests - specs using Tika should probably use a shared Tika cassette with no `re_record_interval`):

`$ tika-rest-server`

Then, switch to usasearch and create a new branch from master:  
`$ git checkout -b cassettes/{date_today}`

Then run the tests:  
`$ rake`

When tests are done running, you should see all the yml files in `spec/vcr_cassettes/` and `/features/vcr_cassettes/` modified:
```
$ git status
modified:   spec/vcr_cassettes/api_bing_docs_search_as_json.yml
modified:   spec/vcr_cassettes/api_bing_docs_search_as_json/with_advanced_query_operators.yml
modified:   spec/vcr_cassettes/api_bing_docs_search_run/when_enable_highlighting_is_disabled.yml
...etc
```

If your tests have passed, you can commit and push your updated cassettes.

If your tests have NOT passed, refer to the Gotchas/Debugging sections below.

## Force re-recording
You may want to re-record some or all of the cassettes before they expire. There are two ways to do this:
1. You can `rm`/`rm -rf` the cassette YAML file(s) to be re-recorded, then run the test(s).
2. You can tweak the `re_record_interval` in the `vcr_setup.rb` for the test suite you're working on, dropping it to a time interval that will expire the cassettes. Remember to change it back to the default `2.months` when you are done recording.

NOTE: There is an [outstanding bug](https://github.com/vcr/vcr/issues/662) that results in old, unused recordings tricking VCR into thinking that a cassette is expired, and thus recording a new interaction each time the test is run. If this occurs, simply delete the cassette file and run the test again.

# Gotchas

Many of the old specs were written expecting search results to meet certain criteria. While those criteria were reasonable, there may be some unexpected failures. For example, many tests expect something along the lines of "when I search for 'foo', the title of the search first result should match /foo/"...which is usually, but not alway, the case. We have slowly been updating the specs to be less specific and more flexible. Some examples of changes we've made:

BAD (too specific):

`result["FileSize"].should eq 500`

GOOD (flexible):

`result["FileSize"].should be_an Integer`

BAD (expectation set on one search result):

`expect(normalized_response.results.first.title).to match(/\xEE\x80\x80White House\xEE\x80\x81/)`

GOOD (expectation set on at least one of the search results):

`expect(normalized_response.results.map(&:title).join).to match(/\xEE\x80\x80White House\xEE\x80\x81/)`

# Debugging

To see additional info on when/why VCR is recording (or not recording) cassettes, you can uncomment the debugging line in `spec/support/vcr_setup.rb` or `features/support/vcr_setup.rb`:

```
config.debug_logger = STDOUT
```
