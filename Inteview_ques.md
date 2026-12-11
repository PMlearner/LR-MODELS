deloitte:
1)In Ultratech what if increasing the table more then 10k and each table have the more then 1k clms?

 ans:
    '''In a database environment with more than 1,000 tables and each table containing more than 100 columns, I would not pass the complete database schema to the LLM for every query. That approach would increase token consumption, latency and the possibility of incorrect table or column selection.

    Instead, I would implement a metadata-driven schema retrieval approach.

    First, I would maintain a metadata catalog containing table names, table descriptions, column names, data types, business descriptions, synonyms and table relationships.

    I would index this metadata so that we can retrieve relevant schema information using a combination of semantic vector search, keyword search and metadata filtering.

    When a user asks a question, I would first identify the business intent, entities, metrics, filters and time period. For example, if the user asks for depot-wise sales, the system identifies the Sales domain, sales quantity as the metric and depot as the grouping attribute.

    Then I would retrieve the most relevant tables and columns instead of searching through the entire schema context. I would also retrieve the necessary join relationships and business rules.

    After that, I would construct a focused schema context and pass it to the LLM along with the user's question. The LLM generates SQL using only the retrieved schema.

    Finally, I would validate the generated SQL by checking table and column existence, join conditions, syntax and query safety before execution.

    If the generated query fails, I would use controlled error feedback for correction. If the schema selection or business interpretation is ambiguous, I would involve a human rather than blindly executing the query.

    In my UltraTech project, we worked with NER-based entity identification, metadata mapping, SQL generation and a voting-based human-in-the-loop workflow. This approach helps make Text-to-SQL more scalable as the database schema grows.
    '''

2)If you uploading million retail documents,what if hte user question related data available in all the document chunks ?(both defined schema and the information not even mentioned in the requirement)

    Ans:
    '''
    If I have one million chunks, I would not retrieve all the chunks and pass them directly to the LLM.

    First, I would classify the user's query to understand whether the requested information is structured ( Based on the requirement and unique infos across the documents we extracted and stored in the sql along with the metadata) or unstructured.

    If the information is already extracted into a structured database, I would use SQL to perform filtering, aggregation and pagination. This is the most reliable way to retrieve all matching records.

    If the information exists only inside unstructured documents, I would use hybrid retrieval, combining vector search and keyword search, followed by reranking.

    For questions requiring all matching results, I would not depend on top-K similarity search because it cannot guarantee completeness. I would use **exhaustive search** over the relevant indexed collection, process the results in batches, extract the required attributes, and deduplicate them using the product ID.

    I would then aggregate the extracted information and provide the LLM with the relevant structured results or summaries, along with source references.

    For scalability, I would also extract frequently queried business attributes during document ingestion and maintain them in a structured product catalog. This avoids repeatedly processing the same million chunks for similar questions.

    So, my architecture would use SQL for exact structured queries, vector and keyword retrieval for unstructured information, and the LLM for reasoning and final response generation.
    '''
3)"How do you find semantically similar sentences between two lists containing millions of records without O(n²)?"

    Ans:
    A strong answer is:
    1. Generate embeddings using Sentence Transformers.
    2. Build an approximate nearest-neighbor index using FAISS HNSW or IVF.
    3. Query the index for top-K nearest neighbors.
    4. Apply a similarity threshold.
    5. Return matching sentence pairs.

4)What are the algorithms you known for reranking?
    Ans:
    
    Major ANN Algorithm Families

    • Graph-Based (e.g., HNSW, DiskANN): Build a multi-layered proximity graph where nodes connect to nearby neighbors. Hierarchical Navigable Small World (HNSW) is the industry standard for high recall and low latency in memory, while DiskANN adapts graph search for SSDs to handle billion-scale datasets cheaply.
    • Partitioning / Clustering (e.g., IVF): Inverted File Index (IVF) divides the vector space into Voronoi cells using k-means clustering. At query time, it searches only the closest clusters (nprobe), drastically cutting down distance calculations.
    • Quantization / Compression (e.g., PQ, SQ, RaBitQ): Compress high-dimensional floats into compact codes to save RAM and speed up distance math. Product Quantization (PQ) splits vectors into sub-vectors mapped to centroids, while Scalar Quantization (SQ) reduces float32 values to int8 or binary.
    • Tree-Based (e.g., KD-Trees, Annoy): Recursively split space using hyperplanes. Annoy builds a forest of random projection trees that can be memory-mapped across processes, though graph methods generally outperform trees in high dimensions.
    • Hashing-Based (e.g., LSH): Locality-Sensitive Hashing (LSH) uses specialized hash functions so similar vectors collide into the same buckets with high probability. It works well for duplicate detection and ultra-high-dimensional sparse data.