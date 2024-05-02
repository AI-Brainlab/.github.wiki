## 2024 Milestones 

### Primary milestone
* Generate revenue by June
* Generate profit by Dec
* Fundraise 1m USD in January

### Product launch

* ESG - first official testing with users before June
* ESG - official service launch - September
* Salmate - first official testing with users before June
* Salmate - official service launch - September
* Medical AI - first official testing with users before September
* Medical AI - ready to go under FDA validation by December
* Liveness detection close project by June.
* EA kickoff - TBD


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

