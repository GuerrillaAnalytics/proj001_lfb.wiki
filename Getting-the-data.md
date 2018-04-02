This project uses [data provided by the Mayor of London](https://data.london.gov.uk/dataset). 

## Retrieving the data
Being able to reproduce data extracts is a core [Guerrilla Analytics Principle](http://guerrilla-analytics.net/the-principles/). Here we make that data extraction as reproducible as possible with a simple script.
 
In the root of the project is a convenience script called `get_data.sh`. Execute this script from the root of your project. It will:
* Create the correct inputs folder structure in your project following [Guerrilla Analytics Principles](http://guerrilla-analytics.net/the-principles/).
* Download all raw data to the correct locations. 
* Extract raw data into `formatted` folders where needed. 

## Preparing data for loading
Some data is in Excel format and some data has slightly inconsistent naming. To prepare data for loading, we make the minimal changes necessary to the raw data files. Again, minimise these changes is a core [Guerrilla Analytics Principle](http://guerrilla-analytics.net/the-principles/).

* save `./inputs/inp_002/01/formatted/data/SQL LFB Incident data from Jan2009 - Dec2012.xlsx` 
  * as `LFB Incident data from January 2009 to December 2012.csv`.
  * no further data preparation is needed for this file
* save `./inputs/inp_002/02/formatted/data/LFB Incident data from January 2013 to December 2016.xlsx` 
  * as `LFB Incident data from January 2013 to December 2016.csv`.
  * no further data preparation is needed for this file

Typical data preparation for loading includes:

* repairing broken files
* adding a key to a file
* separating spreadsheets into their individual tabs

However the vast majority of actual data cleaning is done in the data environment in code. This is so it can be version controlled, is repeatable and is easy to debug and review. 
