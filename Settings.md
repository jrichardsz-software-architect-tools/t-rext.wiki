## mode

**mode = auto**

will detect automatically if single or multiple mode is suitable

**mode = single**

expect to run only one feature. Error log by scenario is available

**mode = multiple**

will run more than one feature. Error log by scenario is NOT available

## single

If single mode is used, you should pass these parameters

- feature_file_location : the absolute location of feature
- report_directory_location : the absolute location of report folder 
- variables (optional) : properties with variables to be used in the feature
- debug (optional): true/false to enable verbose log

## multiple

If multiple mode is used, you should pass these parameters:

- features_directory_location: the absolute location folder with several feature files
- report_directory_location : the absolute location of report folder 
- exclude_file_names: java regex to exclude some features by name
- debug (optional): true/false to enable verbose log