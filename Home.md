## AI Search Provider Pinecone

Store AI Search embeddings in an existing Pinecone index and retrieve similar content for Backdrop search. Each Search API index uses its own namespace.

## Requirements and setup

1. Use Backdrop CMS 1.x with PHP 8.2 or later and an existing [Pinecone](https://www.pinecone.io/) index sized for your embedding model. Enable AI Search, [Key](https://backdropcms.org/project/key), and this module. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
2. In **Configuration → System → Keys** (`admin/config/system/keys`), create two Authentication key entries, one for your Pinecone API key and one for the index's base URL, such as `https://your-index-xxx.svc.pinecone.io`.
3. Open **Configuration → Search and Metadata → Search API** (`admin/config/search/search_api`). Add a server and select **Pinecone**.
4. Set **Pinecone API Key** and **Pinecone Hostname / Base URL** to the corresponding Key entries. Set **Namespace** if you want an optional prefix. The provider always appends the Search API index machine name. **Default Top-K** sets the default result count and is `5`.
5. Select an **Embeddings Engine** whose dimension matches the Pinecone index. Create a Search API index on this server, configure its **Embeddings** fields, and index content.

## Test and troubleshoot

Try a query with [AI Search Explorer](https://github.com/backdrop-contrib/ai_search/wiki/AI-Search-Explorer). If the request fails, check the two Key entries and ensure the host is for the Pinecone index you intend to use. If the service reports a vector size mismatch, verify the configured dimension matches the Pinecone index. If indexing succeeds but search returns no matches, check the effective namespace and verify that the intended index contains vectors.
