For the purposes of this class, you are going to work on a primary dataset (**dataset1**) and other secondary datasets (**dataset2, dataset3, etc**).

## Primary Dataset
Primary dataset (**dataset1**) must be chosen with the following criteria:
1. The dataset must contain multiple related files. For example, if you choose to analyse a company then the files in the dataset could be about the company's tax returns, financial documents, stock price, product recalls, sales, etc. Try to keep your dataset diverse. The dataset must contain at least 3 files.
2. On average, each file in the dataset must contain 10000< rows. 
3. On average, each file in the dataset must contain 5< attributes.
4. Sometimes, the attribute names appear to be technical jargon. If you choose a dataset where the data that an attribute contains is not obvious then please make sure you find an explanation of what that attribute indicates. This will help you to analyse your data better.
5. Sometimes the data contained in an attribute is not in a format accepted by BigQuery. For example, the date format in the dataset may not be compatible with the date format in BigQuery. In this case, do not try to edit the dataset as the formatting of the data will be done later in class using Dataflow and Apache Beam.
6. Do not try to manipulate data in Excel as may lead you down to a slippery slope towards tedious work. Large scale standardization of data can be done using SQL and Apache Beam, which will be covered in the class.
7. While choosing a dataset, please keep in mind some questions that you would like to explore with your chosen data. As the milestones build up on each other, it will be helpful for you to explore those questions using the queries and pipelines assigned for you to work on in the milestones. For example: If you have chosen a particular company's dataset as mentioned previously, some sample questions could be "How did the sales of the company get affected after a new product launch?", "Is there any correlation between the company's stock price and its product recalls? If yes, till what extent?", etc.
8. While choosing your primary dataset, please keep in mind that you will be required to choose other secondary dataset(s) that in some way is connected to dataset1. It is a good idea for you to start thinking about what other kinds of data could play along well with your primary dataset. For example, an idea for the secondary dataset for the running example of the company dataset would be stock prices of competitor companies in the same industry as your chosen company.
9. Please make sure that all data in the primary dataset is from the same or overlapping time periods.
10. **IMPORTANT: Choose a dataset that you would like working with. This will make things much more interesting for you!**

## Secondary Dataset(s)
Secondary datasets (**dataset2, dataset3, etc**) must meet the following criteria:
1. The files in the secondary dataset must contain data that can be combined with the data in dataset1 to form meaningful insights. In this case, combined == joined or unioned or filtered with the primary dataset. 
2. Do not worry if the join columns are not in the same format. Beam will be used to standardize the data so that it can be joined. 
3. The secondary dataset may have files with the same attributes but the data contained in each file should be significantly different. For example, the secondary dataset may contain the stock price data of one rival company over different years or stock price data of multiple competitor companies over the same time period.
4. The data contained in the secondary dataset must be within the same time period as that of the primary dataset.
5. As a rule of thumb, each file in the secondary dataset should have at least 2000 rows. An instructor may choose to override this requirement if you have a very compelling dataset that has fewer rows. 
6. As a rule of thumb, each file in the dataset should have contain at least 5 attributes. An instructor may choose to override this requirement if you have a very compelling dataset with fewer attributes. 

## Datasets examples:
1. Drugs, Adverse Effects and Recalls dataset: 
* FDA Adverse Effects 2016: https://public.enigma.com/datasets/curated-fda-adverse-events-2016/d6bad17f-ee0b-4f3d-9fa0-bb85cd7e68c0
* Drug Indications Database (DID): https://data.world/basilhayek/drug-indications-database
* FDA 2016 Recalls: http://wayback.archive-it.org/7993/20180125012702/https://www.fda.gov/Safety/Recalls/ArchiveRecalls/2016/default.htm

2. News Articles dataset:
* News Articles from various sources from 2016 to 1st Quarter of 2017: https://www.kaggle.com/snapcrack/all-the-news#articles3.csv
* News Articles and comments (about the specific article) from New York Times from various months from 2017 to 2018: https://www.kaggle.com/snapcrack/all-the-news#articles3.csv
