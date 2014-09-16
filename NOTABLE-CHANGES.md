Recording changes from the Gemini Recipe System so far

## GeneralData and General DataRecord

* Various changes to be able to use other data types besides AstroData.
* JSONData, CSVData, TXTData exist in kitchen_Novem
* rc.get_inputs() now does an "AD" style return
* GeneralDataRecord and AstroDataRecord unified under a DataObjectRecord type of input record.
  * I didn't want to obviate the AstroDataRecord entirely because of it's intimate use elsewhere
    but it should be possible to simply use the GeneralDataRecords. 
* SETREF data type for loading arbitrary types of dataset
  * added suggested_data_class member to types