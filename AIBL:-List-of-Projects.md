## Urgency and Importance 

| Project            	| Partners     	| Urgency 	| Importance 	| Product CEOs     	|
|--------------------	|------------	|---------	|------------	|----------------	|
| ESG Report         	| Cho Thavee 	| 🔴       	| 🔴          	| Sitthiwat      	|
| Model Roadmap     	| -          	| 🔴       	| 🔴          	| Gun            	|
| ChatData - AI Teacher | Rsquare    	| 🔴       	| 🔴          	| Gun, Anuj      	|
| ChatData - Lending Bot| Tidlor     	| 🔴       	| 🔴          	| Gun, Anuj      	|
| Scholarly          	| -          	| 🟠       	| 🔴          	| Amanda, Cedric 	|
| Medical AI         	| Siriraj    	| 🟠       	| 🔴          	| Pirunrat       	|
| EA Driver          	| EA         	| 🔴       	| 🔴          	| Max Pasit (Outsourced)     	|
| Liveness Detection 	| Rsquare    	| 🔴       	| 🟠          	| Jirasak (Outsourced)       	|
| Stone Classifier      | PTTEP   	| 🟠       	| 🟠          	| Sandhya (Outsourced)       	|

## 2024 Milestones 

Note: Milestones may be changed based on circumstances.

Note: Based on **6-months** development cycle.

Note: 🗒️ Requirement Analysis  | 🎵 Pitch to partners  | ✏️ Sign contract | 1️⃣ Beta for internal testing  | 2️⃣ Public Release  

| Months                 	| 1 	| 2 	| 3 	| 4 	| 5 	| 6 	| 7 	| 8 	| 9 	| 10 	| 11 	| 12 	|
|------------------------	|---	|---	|---	|---	|---	|---	|---	|---	|---	|----	|----	|----	|
| **ESG Reporting Tool** 	|   	| 🗒️ 	| 🎵 	|   	|   	| 1️⃣ 	|   	|   	|   	|    	| 2️⃣  	|    	|
| **AI Teacher**         	|   	| 🗒️ 	| 🎵 	|   	| ✏️ 	| 1️⃣ 	|   	|   	|   	|    	| 2️⃣  	|    	|
| **Lending Bot**        	|   	| 🗒️ 	| 🎵 	|   	| ✏️ 	| 1️⃣ 	|   	|   	|   	|    	| 2️⃣ 	|    	|
| **Medical AI**         	|   	|   	|   	|   	|   	| 1️⃣   	|   	|   	|   	|    	| 2️⃣   	|    	|
| **Scholarly**          	|   	|   	|   	|   	|   	| 1️⃣ 	|   	|   	|   	|    	| 2️⃣  	|    	|
| **EA Driver**          	|   	| 🗒️ 	| 🎵 	|   	| ✏️ 	| 1️⃣ 	|   	|   	|   	|    	| 2️⃣  	|    	|
| **Liveness**           	|   	| 🗒️ 	| 🎵 	|   	| ✏️ 	| 1️⃣ 	|   	|   	|   	|    	| 2️⃣  	|    	|

## Model Roadmap
|   	| **Model**                    	| **Purpose**           	| **Timeframe**        	| **Technique**                          	| **Base Model**                                           	| **Remark**                  	|
|---	|------------------------------	|-----------------------	|----------------------	|----------------------------------------	|----------------------------------------------------------	|-----------------------------	|
| 1 	| Thai Instruction LLM         	| Our main instruct LLM 	| February             	| Phi 1.5 + Thai tokenization            	| Phi 1. 5                                                 	| lanuch hf                   	|
| 2 	| Thai Text Embedding Model    	| RAG retrieval         	| February             	| Instruction dataset + Google Translate 	| instruction-base                                         	| launch hf                   	|
| 3 	| LLM                          	| specialize LLM        	| March-April 2 months 	| Train + Thai tokenization              	| LLama/Mistral                                            	| Required dataset            	|
| 4 	| Thai styletransfer           	| Formal documents      	| March  1 month       	| mt5 + synthetic dataset                	| mt5                                                      	|                             	|
| 5 	| Instruction model            	| instruction LLM       	| April-May 2 months   	| specialize LLM + Thai token            	| specialized LLM                                          	| Required instruction pair   	|
| 6 	| Text2Speech                  	| Script bot            	| May-June 2 months    	|                                        	|                                                          	|                             	|
| 7 	| Integration LLM  (tentative) 	| Integration model     	| 1 months             	| ProxyTuning/Fusion LLM                 	| Base model specialize model Finetune model openthaigpt7b 	| 3 GPU for base 1 GPU for FT 	|

## Accelerated Training Infrastructure
TBD
