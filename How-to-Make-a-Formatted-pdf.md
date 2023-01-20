1. Pull the code from this repository https://github.com/psrc/document-maker/

2. Try to build the following file to pdf: https://github.com/psrc/document-maker/blob/main/templates/household_travel_small_example/template_documentmaker_hts.RMD

This will help make sure you have all the libraries you need to make it work.

3. Next make a new directory in your local repository where you will store the files for your data story.

4. Header files and images are all stored over at: X:\DSA\shiny-uploads\images\headers, and specific files for types of stories are stored as in: X:\DSA\shiny-uploads\images\travel-studies. For example you can put images for your stories in: X:\DSA\shiny-uploads\images\travel-studies

5. Build the data crunching scripts in the file data-processing-template.R (rename to your dataset). Write out the data tables you would like to use to csv, as in the data-processing-template.R code.

6. In the RMD file you have (the template one is called template_documentmaker.RMD), Write your text using Latex formatting in the text chunks. See Latex cheatsheet to learn some basic Latex syntax: https://wch.github.io/latexsheet/latexsheet-0.png

7. To create the charts in the data story, read in the csv that contains your data tables that you crunched in step 5. Use psrcplot functions to create the charts. They will be shown in your document if you simply write the variable name for the chart within the code chunk, such as: 

trips_by_mode_trend<-static_column_chart(t=trips_by_mode_no_drive, x='mode_simple', y='share', fill='year', moe='share_moe', est='percent', color = "pgnobgy_5", title="Non-Driving Trip Mode Shares")

trips_by_mode_trend

8. At the top of your RMD file, there should be a button that says "Knit" and you can drop-down to Knit To PDF. When you select knit to pdf, RStudio will create your pdf in the directory where you are working. Here is an example output pdf: https://github.com/psrc/document-maker/blob/main/template/template_documentmaker.pdf

