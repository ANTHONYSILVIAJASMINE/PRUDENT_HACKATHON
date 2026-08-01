# **AI Data Insight \& Data Quality Agent**



###### 

###### **AI-Powered Dataset Profiling, Data Quality Assessment, Business Insights \& Recommendation System**



***Problem Statement:***



Many organizations receive datasets that contain:



Missing values

Duplicate records

Empty columns

Poor data quality



These issues reduce the reliability of business decisions and require manual effort to identify and fix.



**P*roposed Solution***



Our application automates the complete data analysis process by:



Validating uploaded datasets

Profiling dataset characteristics

Calculating a quality score

Generating business insights

Producing AI-powered recommendations

Exporting structured reports











**ARCHITECTURE:**

&#x20;   

&#x20;                  +----------------------+

&#x20;                  |      User Upload     |

&#x20;                  |   CSV / Excel File   |

&#x20;                  +----------+-----------+

&#x20;                             |

&#x20;                             v

&#x20;                 +-----------------------+

&#x20;                 |     Data Loader       |

&#x20;                 | (Pandas CSV / Excel)  |

&#x20;                 +----------+------------+

&#x20;                            |

&#x20;                            v

&#x20;                 +-----------------------+

&#x20;                 |   Dataset Validator   |

&#x20;                 | Missing Values        |

&#x20;                 | Duplicates            |

&#x20;                 | Empty Columns         |

&#x20;                 | Constant Columns      |

&#x20;                 +----------+------------+

&#x20;                            |

&#x20;                            v

&#x20;                 +-----------------------+

&#x20;                 |    Data Profiler      |

&#x20;                 | Metadata              |

&#x20;                 | Statistics            |

&#x20;                 | Data Types            |

&#x20;                 +----------+------------+

&#x20;                            |

&#x20;                            v

&#x20;                 +-----------------------+

&#x20;                 | Quality Score Engine  |

&#x20;                 +----------+------------+

&#x20;                            |

&#x20;         +------------------+------------------+

&#x20;         |                                     |

&#x20;         v                                     v

+----------------------+           +----------------------+

| Business Insights    |           | Plotly Charts        |

| Rule-based Engine    |           | Missing Values       |

| Statistics           |           | Correlation          |

+----------+-----------+           +----------+-----------+

&#x20;          |                                  |

&#x20;          +---------------+------------------+

&#x20;                          |

&#x20;                          v

&#x20;                +-------------------------+

&#x20;                | Prompt Engineering      |

&#x20;                | Dataset Summary         |

&#x20;                | Insights               |

&#x20;                +-----------+-------------+

&#x20;                            |

&#x20;                            v

&#x20;                +-------------------------+

&#x20;                | Groq Llama 3.3-70B      |

&#x20;                +-----------+-------------+

&#x20;                            |

&#x20;                            v

&#x20;                +-------------------------+

&#x20;                | AI JSON Report          |

&#x20;                | Executive Summary       |

&#x20;                | Recommendations         |

&#x20;                | KPIs                    |

&#x20;                +-----------+-------------+

&#x20;                            |

&#x20;                            v

&#x20;                +-------------------------+

&#x20;                | JSON Download           |

&#x20;                +-------------------------+

&#x20;



**Project Summary:**





The AI Data Insight \& Data Quality Agent is an AI-powered application that analyzes CSV and Excel datasets to assess data quality, generate business insights, and provide AI-driven recommendations. The system performs data validation, profiling, quality scoring, and interactive visualization using Python, Pandas, and Plotly.



After analyzing the dataset, a summarized report is sent to the Groq Llama 3.3 Large Language Model, which generates an executive summary, data cleaning recommendations, and suggested business KPIs in a structured JSON format. The application also allows users to download the complete analysis as a JSON report.



By combining rule-based data analysis with Generative AI, the system helps users quickly understand dataset quality and make informed business decisions.



**Technologies Used:**



Technology	Purpose

Python	        Programming Language

Streamlit	Frontend UI

Pandas	        Data Processing

Plotly	        Interactive Charts

Groq Llama 3.3	AI Recommendation Engine

python-dotenv	API Key Management

JSON	        Structured Report Export





