This guide takes you through the steps of creating a dev environment for Apache Airflow. 

**0. Upgrade your Compute Engine instance to n1-standard-4 (4 vCPUs, 15 GB memory):**<br/>
  * From the nav menu, open the Compute Engine page and click on your Compute Engine instance. 
  * Make sure your Compute Engine instance is stopped. 
  * Click on the Edit button at the top and change the machine type to n1-standard-4 (4 vCPUs, 15 GB memory). 
  * Save the change and start your Compute Engine instance. 

**1. Connect to your Compute Engine instance over SSH.**<br/> 

**2. Add the three environment variables to the bottom of your `.profile` file:**<br/>
   * `export AIRFLOW_HOME=~/.local/bin` 
   * `export AIRFLOW_DAGS=$AIRFLOW_HOME/dags`
   * `export PATH=$PATH:$AIRFLOW_HOME`
   * Save and close the file. 
   
**3. Source your `.profile` file as follows:**<br/>
   * `. .profile`
   * verify that the new environment variables are set by running `env`
 
**4. Install and configure Airflow by running the following commands in sequence:**<br/>
  * `export SLUGIFY_USES_TEXT_UNIDECODE=yes`
  * `pip install --user apache-airflow[gcp_api]`
  * `airflow initdb`. If you run into a dill import error, see troubleshooting section below. <br/>
  * `airflow scheduler`. You should see a few lines of output starting with: <br/>
"INFO - Starting the scheduler" and ending with: <br/>
"ERROR - Cannot use more than 1 thread when using sqlite. Setting parallelism to 1". <br/>
  *  Control-C to stop the scheduler once initialized. 
  * `mkdir $AIRFLOW_HOME/dags`

**5. Test the Airflow installation by running:**<br/>
  * `airflow list_dags`
  * You should see a list of dags in the output, including a few example dags. 
  * If you get an error, or the airflow command hangs, stop and fix your installation before proceeding. 

**6. Authenticate and test connectivity to BQ:**<br/>
  * `gcloud auth activate-service-account --key-file=sa-dataflow.json`
  *  Verify that your service account is active by running: `gcloud auth list`
  * `bq query --use_legacy_sql=false "select * from college.Class"`
  *  You should see the output from the query if your setup is complete. Otherwise, stop and debug the problem until you are able to run a sample query through the bq shell. 

**7. You are done! Now you can start developing some airflow code.**<br/> 

**VERY IMPORTANT, PLEASE READ:** BE SURE to stop your Compute Engine instance when you're done with it!! If you leave it running, it will eat up the credits given to you from the beginning of the year, and you will have issues using GCP later on!
<br/>
<br/>
**Troubleshooting:**<br/>
 * If you get the following error when running `airflow initdb`:<br/>
   `from dill import objects ImportError: cannot import name objects`, <br/> 
    run `pip install --user dill==0.2a1` to update the dill package. 