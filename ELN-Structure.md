An **Electronic Lab Notebook** (ELN) consists of the data for one or more experiments. The Experiment is then the top level of the custom content types and an ELN consists primarily as a collection of Experiments. 

Each Experiment then consists of one or more Protocol Steps. These Protocol Steps are referenced content types in the Experiment custom content type. 

Each Protocol Step is also a custom content type which contains one or more fields for collection of the data. There could be one canonical Protocol Step with all of the fields needed for any step in the experiment. Or there could be multiple different Protocol Step custom content types, each one created for different steps in the experiment that might need to collect different types of data. 