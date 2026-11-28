# n8n AI Automations

## Google Maps Lead Collection

This two-workflow n8n automation accepts natural-language chat requests, searches Google Maps through Serper, and writes business contact details to Google Sheets. Example requests include finding restaurants in Ankara or listing plumbers in Istanbul.

### Main workflow

1. **When chat message received** starts the workflow when a user sends a message.
2. **AI Agent** uses the **OpenAI Chat Model** to interpret the request and **Simple Memory** to track the conversation.
3. **Map Search Tool** searches Google Maps through `google.serper.dev` when the agent needs to look up places.
4. The agent calls `2.otomasyon` to process and save the results.

### Data workflow (`2.otomasyon`)

1. **When Executed by Another Workflow** receives the raw business records.
2. **Code in JavaScript** assigns a UUID with `v7()`, normalizes fields such as `i.name` and `i.Name` to `Name`, and fills missing values. For example, `Email: i.Email || i.email || 'N/A'` supplies a fallback.
3. **Append row in sheet** adds the cleaned records, including names, addresses, phone numbers, and websites, to Google Sheets.
4. **Code in JavaScript1** returns `{"response": "ok"}` to the main workflow.

### Setup

1. Import both workflow JSON files into n8n.
2. Configure OpenAI, Google Sheets, and Serper credentials. The Serper credential is used by the HTTP Request node.
3. Select your spreadsheet in the **Append row in sheet** node of `2.otomasyon`.
4. Activate the main workflow and use **Open chat** on the **When chat message received** node.

Example prompt: “Find ten coffee shops in Kadıköy, Istanbul.”

<img width="1832" height="821" alt="Google Maps workflow screenshot 1" src="https://github.com/user-attachments/assets/81038c29-59c2-4ace-a1ff-1245a925f183" />
<img width="526" height="826" alt="Google Maps workflow screenshot 2" src="https://github.com/user-attachments/assets/93478bd4-7dc8-4815-9be1-3bd9a63886fa" />
<img width="535" height="843" alt="Google Maps workflow screenshot 3" src="https://github.com/user-attachments/assets/aa25e9e0-e165-42af-8016-48451d47d84e" />
<img width="1212" height="362" alt="Google Maps workflow screenshot 4" src="https://github.com/user-attachments/assets/24bb9823-e1e4-4129-bac3-676206c12832" />
<img width="1085" height="852" alt="Google Maps workflow screenshot 5" src="https://github.com/user-attachments/assets/302ce017-d3eb-4834-8d89-a8607626acd1" />
<img width="1166" height="876" alt="Google Maps workflow screenshot 6" src="https://github.com/user-attachments/assets/78a59eb7-7edf-4da3-938b-2cda48d0bf03" />

## Document Chat with Retrieval-Augmented Generation

This project lets users ask questions about PDF documents uploaded to a vector store. It uses OpenAI for embeddings and responses, Supabase for vector storage, and Cohere for reranking. The two workflows handle ingestion and question answering.

### Document ingestion (`Dosya Yukleme`)

1. Start the workflow manually with **Execute workflow**.
2. **Download file** retrieves the selected PDF from Google Drive.
3. **Extract from File** extracts the PDF text.
4. **Code in JavaScript** prepares the extracted text for ingestion.
5. **Supabase Vector Store** uses **Embeddings OpenAI** and **Default Data Loader** to store embedded document chunks in the Supabase `documents` table.

### Question answering (`Yapay zeka ajanı`)

1. **When chat message received** accepts a question such as “What was the project budget?”
2. **AI Agent** uses the **OpenAI Chat Model** and invokes **Supabase Vector Store1** to retrieve relevant context.
3. **Embeddings OpenAI1** embeds the question. Supabase searches the `documents` table and retrieves the four closest chunks.
4. **Reranker Cohere** reranks the four results by relevance.
5. The agent passes the reranked passages to the model and prompts it to answer from those passages.

### Requirements

- n8n
- OpenAI API key for the agent and embeddings
- Supabase database URL and API key
- Cohere API key for reranking
- Google Drive credentials for retrieving PDFs

<img width="1542" height="778" alt="Document question-answering workflow screenshot 1" src="https://github.com/user-attachments/assets/c7c696df-d094-4ae7-9f6b-b1aa7d9e7ee9" />
<img width="666" height="895" alt="Document question-answering workflow screenshot 2" src="https://github.com/user-attachments/assets/db9dc3b8-bb39-4fb6-bfcf-f332e47e6ab8" />
<img width="577" height="893" alt="Document question-answering workflow screenshot 3" src="https://github.com/user-attachments/assets/01faa82e-e87c-47f9-98a6-86cb35e4fda6" />
