The project entails
AI Customer Support Agent integrated into an e-commerce application. The system combines an online store with a RAG-based AI assistant that helps customers 
   1.find products
   2.get product information, and make inquiries about orders, payments, delivery,    3. store policies
<img width="1536" height="1024" alt="5b300cdc-fca1-46e4-92a6-7aa8d94cfc29" src="https://github.com/user-attachments/assets/4b211d6e-a888-43e8-bb3f-c25cf8bb589a" />..
#How the Retrieval Sytem works 
  first convert the pdf into chunks 
and
  make vector embeddings stored in vetor database such as chroma d.
  Embedding -text that is converted into a list of number\s representing its meaning.....
    For example :..
          "Delivery within Nairobi takes 1 to 2 business days."
          becomes::::====>
          [
    0.21,
    -0.45,
    0.73,
    0.12,
    ...
]

#creatind an embedding function
from google import genai
client=genai.Client(api_key="Place ur API key here")
def embed(texts):
   response=client.models.embed_content(
         model="gemini-embedding-001",
         contents=texts)


   return [item.values for item in response.embeddings]
  then:
       documents = [
    "Customers can return products within 14 days of purchase.",
    "Delivery within Nairobi takes 1 to 2 business days.",
    "Delivery outside Nairobi takes 3 to 5 business days.",
    "Customers can pay using M-Pesa or credit card.",
    "Custom suits take approximately 7 business days to complete."
]

vectors = embed(document)

print(vectors[0])

#STORING THE EMBEDDING IN DATABASE
database=[1,2,3,4,5]
for document, vector in zip(documents,vectors):
database.append({"text":document,"embedding":vector})
     The database looks like this:
     [
    {
        "text": "Customers add can return products",


        
        ''"embedding": [...]
    },

    {
        "text": "Delivery within Nairobi...",
        "embedding": [...]
    },

    {
        "text": "Delivery outside Nairobi...",
        "embedding": [...]
    }
   ]

#USER ASKS A QUESTIONs /Query processing
When  user asks a question the retrieval mechanism springs into action:
     User Query Embedding :The user's input query is passed through the same embedding model used during data ingestion. This transforms the natural language question into a vector with the same dimensions as the stored document vectors.
     Similarity Search and Retrieval
     The system now compares the query vector against all the document chunk vectors in the vector database to find the closest matches
     






   question="How long does delivery take in Nairobi".


   #PROJECT FOLDER STRUCTUREs
   my_project/
      rag/
         __init__.py-makes rag a Python packaget
         config.py-Stores RAG configuration 
         loader.py-Loads documents and data
         chunker.py-Splits documents into chunks
         embeddings.py-Converts text into vectors..
         vector_store.py-Manages ChromaDB storage and search/
         retriever.py-Finds relevant chunk
         
