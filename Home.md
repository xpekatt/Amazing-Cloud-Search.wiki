# Welcome to the Amazing-Cloud-Search wiki!

## Simple usage example:


# Usage example

		
	using AmazingCloudSearch;
	using AmazingCloudSearch.Query.Facets;

	               
	public string Search(string query, string facets, int start)
        {
               /* a list of return fields */
               List<string> _fields = new List<string> { "product", "product_version", "title", "language", "_score" };
               /* a list of return facets */
               List<Facet> _facets = GenerateDefaultFacets( );
               List<string> _facetfilters = new List<string>();
               /* should search results be filtered on facets? */
               if (!String.IsNullOrEmpty(facets)) {
                   _facetfilters = facets.Split(',').ToList<String>();
               }


                var searchQuery = new AmazingCloudSearch.Query.SearchQuery<HelpSiteDocument> 
                { Size = 20, 
                  Fields = _fields, 
                  Keyword = query, 
                  Facets = _facets, 
                  Highlight = "content", 
                  Start = start, 
                  FacetFilters = _facetfilters
                };
                AmazingCloudSearch.Contract.Result.SearchResult<HelpSiteDocument> res = cloudSearch.Search(searchQuery);

                var o = Newtonsoft.Json.JsonConvert.SerializeObject(res);
                return o;
        }

	/* Simple helper class */
	
	private List<Facet> GenerateDefaultFacets()
        {
            List<Facet> _facets = new List<Facet>();

            foreach(string s in new string[]{"product","product_version", "language" }){
                Facet _f = new Facet();
                _f.Name = s;
                _facets.Add(_f);
                }
            return _facets;
        }


	/* and the Model */

	public class HelpSiteDocument : AmazingCloudSearch.Contract.SearchDocument
	    {
	        [JsonProperty("product")]
	        public string Product {get; set;}

	        [JsonProperty("product_version")]
	        public string ProductVersion { get; set; }

	        [JsonProperty("language")]
	        public string Language { get; set; }

	        [JsonProperty("title")]
	        public string Title { get; set; }

	        [JsonProperty("id")]
	        public string Id { get; set; }
        
	        [JsonProperty("content")]
	        public string Content { get; set; }

	        [JsonProperty("highlight")]
	        public string Highlight { get; set; }

	        [JsonProperty("_score")]
	        public string Score { get; set; }

	        [JsonProperty("keywords")]
	        public string Keywords { get; set; }
	        [JsonProperty("highlights")]
	        public string Highlights { get; set; }
	    }