Infosys Springboard Internship 7.0
Project: FranchiseOps AI (Franchise Operations Assistant)
Core Stack: Python, FastAPI, SQLite, RAG (FAISS and BM25), Google Colab, GitHub

1. Project Overview

FranchiseOps AI is a centralized operations and decision-support platform built for multi-outlet franchise networks. It helps store managers, operations leads, and auditors track outlet metrics, run operational scenarios, and look up franchise policies quickly.
The platform brings together six domain agents, a hybrid Retrieval-Augmented Generation (RAG) knowledge engine, an interactive AI Copilot, and role-based user access inside a unified web interface. Milestone 3 focuses on expanding the document knowledge base to 150 or more sources, 
improving Copilot accuracy through admin teaching, upgrading all six agent simulators, and integrating authentication with the full application.

2. Objectives

• Build and index an operational knowledge base from 150 or more franchise PDFs and web sources.
• Implement hybrid document retrieval combining FAISS vector search and BM25 keyword matching.
• Expand Copilot coverage by teaching 50 or more previously unanswered questions along with synonyms and intent rules.
• Upgrade all six operational agent simulators with realistic scenario parameters and percentile outputs.
• Integrate user login, profile management, and Role-Based Access Control (RBAC) across Admin and standard user views.
• Validate end-to-end functionality across modules and document the results.

3.Technology Stack

Layer or Component                  Tools and Technologies
Programming Language                   Python 3.10+
Backend Framework                      FastAPI
Database                               SQLite (franchise_database.db)
Frontend Interface                     HTML, CSS, JavaScript
AI and Knowledge Retrieval             Retrieval-Augmented Generation (RAG)
Semantic Search                        FAISS Vector Index
Lexical Search                         BM25 Keyword Retrieval
Development and Runtime                Google Colab (GPU), Google Drive Persistence
Version Control                        Git and GitHub

4. Application Modules

4.1 AI Copilot

• Answers natural-language operational and policy questions for franchise teams.
• Fetches live outlet numbers and KPIs directly from SQLite using structured queries.
• Retrieves policy answers from the indexed PDF and web corpus via RAG with source citations.
• Handles phrasing variations, Hinglish or shorthand terms, and domain acronyms (AOV, SSSG, CAPA, SLA).
• Falls back cleanly and logs missed queries to the backlog when information is unavailable.

4.2 Six Intelligent Agents

• Inventory Agent: Tracks stock levels, reorder points, and stock-out exposure across outlets.
• Workforce Agent: Evaluates staffing allocation, attrition risk, and shift scheduling needs.
• P&L Agent: Monitors store revenue, operating expenses, and net profitability.
• Marketing Agent: Measures promotional campaign lift and return on ad spend (ROI).
• Sentiment Agent: Summarizes customer review trends and service satisfaction signals.
• Audit Agent: Tracks outlet compliance checks, open CAPA items, and audit readiness.

4.3 RAG Knowledge Base

The RAG pipeline indexes franchise SOPs, compliance manuals, and operational references to ground Copilot replies in verified documents.
Topics Covered:
◦ Store standard operating procedures (SOPs) and franchise agreements
◦ Food safety, FSSAI, and cold-chain compliance
◦ Staffing policies and labor guidelines
◦ Inventory handling and supply chain rules
◦ Marketing campaign policies and ROI tracking
◦ Outlet audits, finance, and GST procedures
Pipeline Steps:
◦ Document collection from PDFs and reference sources
◦ Text extraction, cleaning, and overlapping chunk generation
◦ Dual indexing using FAISS (semantic vectors) and BM25 (keyword scoring)
◦ Hybrid retrieval and citation-backed answer synthesis
◦ Persistent storage of index artifacts in Google Drive (FranchiseOps_Data)

4.4 Copilot Teaching

• Administrators review unanswered queries in the Admin to Teach Copilot backlog (Times Asked, Last Asked).
• Curators enter an approved Answer and relevant Keywords to promote questions into the verified Q&A store.
• Batch Q&A datasets (taught_questions.csv with columns Index, Question, Answer, Keywords) can also be loaded and synced with SQLite.
• Topics span store operations, inventory, staffing, marketing, audits, food safety, finance, and RAG policies.

4.5 Agent Simulators

All six agents include upgraded what-if simulators for risk and scenario analysis:
◦ Inventory: Demand seasonality, vendor delivery delays, and stock-out probability.
◦ Workforce: Staff turnover, hiring lead times, and overtime cost impact.
◦ P&L: Price elasticity, wage inflation, and margin sensitivity ranges.
◦ Marketing: Diminishing campaign returns, audience fatigue, and ROI ranges.
◦ Sentiment: Complaint resolution speed versus customer satisfaction recovery.
◦ Audit: Non-compliance probability and CAPA remediation impact.
Simulators display clear assumptions, 10th to 90th percentile ranges, and fixed random seeds for reproducibility, reading live database baselines without altering production records.

5. Authentication and Role-Based Access Control

• Secure user registration and login backed by hashed passwords and session tokens.
• Profile view and role-specific navigation (Admin versus Outlet User).
• Protected Admin routes for Teach Copilot, System Check, and Copilot Insights.
• Unauthorized requests to restricted endpoints return proper 403 access denials.

6. Repository Structure

• Milestone3/
◦ FranchiseOpsAI_RAG_Builder_FINAL.ipynb — Notebook to build and index the 150+ PDF RAG corpus
◦ FranchiseOps_AI_Milestone3.ipynb — Integrated Milestone 3 application notebook
◦ taught_questions.csv — Curated Q&A dataset (Question, Answer, Keywords)
◦ README.md — Milestone 3 documentation
◦ screenshots/ — UI, RAG, Copilot, and testing screenshots

7. Execution Instructions

• Build the Knowledge Base:
◦ Open FranchiseOpsAI_RAG_Builder_FINAL.ipynb in Google Colab and mount Google Drive.
◦ Run all cells to extract text from the 150 or more documents, create chunks, and save the FAISS and BM25 index files to your FranchiseOps_Data Drive folder.
• Launch the Integrated Application:
◦ Open the main Milestone 3 notebook (FranchiseOps_AI_Milestone3.ipynb) in Google Colab with Google Drive mounted.
◦ Ensure the latest franchise_database.db and RAG artifacts are accessible from FranchiseOps_Data, then run all cells to start the FastAPI server and public tunnel link.
• Verify RAG Status:
◦ Log in as Admin and open Admin to System Check to Knowledge Base (RAG) to confirm indexed chunk counts and Google Drive sync status.
• Test Copilot and Modules:
◦ Ask policy and SQL metric questions in the Copilot, verify citations, and test the six agent simulators and RBAC permissions.

8. Testing and Validation

• RAG Knowledge Base: Confirmed index loading from Google Drive and accurate source citations across document queries.
• Copilot Teaching and Accuracy: Verified taught Q&A recall (50 or more target), synonym handling, and SQL metric lookups.
• Agent Simulators: Tested all six simulators for percentile outputs, reproducible seeds, and read-only safety on live database tables.
• RBAC Security: Verified Admin-only access to teaching and system panels and 403 enforcement for non-admin accounts.

9. Screenshots and Evidence
<img width="1481" height="837" alt="image" src="https://github.com/user-attachments/assets/669aaff5-36b2-45dc-9f46-2e07069fc06d" />
<img width="953" height="912" alt="image" src="https://github.com/user-attachments/assets/0f340df2-0f98-48bd-b584-e0db52a12004" />
<img width="948" height="917" alt="image" src="https://github.com/user-attachments/assets/0bfbf3e4-a8ca-47db-8ff7-073e9893c264" />
<img width="1600" height="764" alt="image" src="https://github.com/user-attachments/assets/cc99de80-69c5-4202-9b6e-8152fa81e4e2" />

10. Security and Repository Guidelines

• Never commit API keys, ngrok tokens, or passwords to GitHub.
• Keep large binary SQLite files (franchise_database.db) in Google Drive (FranchiseOps_Data) rather than pushing them to the repository.
• Clear sensitive outputs from Jupyter notebooks before committing.
• Use only non-confidential operational manuals and public policy references in the knowledge base.

11. Conclusion

Milestone 3 brings together hybrid FAISS and BM25 document retrieval, a 150 or more document knowledge base, interactive Copilot teaching, enhanced six-agent simulators, and role-based authentication in a single integrated platform. It establishes a reliable, auditable
foundation for franchise operations and prepares the project for Milestone 4 scaling and deployment.

12. Team Members and Contributions

Team Member	                  Contributions
Palak Agrawal	        -        AI Copilot,PPT
Nuthi Sathwika        -      	RAG integration,Agents simulator
Pullaiahgari Lahari	  -        Taught questions for AI Copilot
Shruthi Borde	        -        Project integration ,git
Paramashivam	        -     
