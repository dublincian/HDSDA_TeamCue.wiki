Methodology:
* Create list of every record with a missing 3pm value along with its 9am and Noon values
* 88 records in total
* For every record with missing value find every other record with identical 9am and noon values
* Append the 3pm value of these records to a list
* Calculate average of this list and use it as the missing 3pm value
* This accounts for 22 records
* Repeat the process, excluding the 22 already assigned, but search for records with 9am and Noon values +/- 2
* This accounts for a further 32 records (54 total)
* Calculate average difference between Noon and 3pm for all records
* Add this to Noon value for remaining 34 records

Version 2:
* A global average is no longer calculated on the third iteration
* Any record which does not match after 2 iterations is now dropped from the analysis.
* 34 records were dropped from the training dataset (approx 0.2%)
* This would equate to approx 1100 records from the test dataset
