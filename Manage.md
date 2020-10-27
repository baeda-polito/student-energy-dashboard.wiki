This page refers to the manage sub tab of the explore tab in the dashboard sidebar

## Input Box

In this section you can select through a `selectInput()` the type of file that you want to load.

For each input type a `conditionalPanel("input.type == 'FILETYPE'")` permits to display further options, which are displayed through the function `uiOutput("inBoxFILETYPE")`.

The accepted formats are:

1. csv
2. txt

Then a `fileInput()` ui widget permits to actually import the file which is loaded on the server side through `observeEvent(input$file.{})`. You can either drag and drop the file or browse it. 

We changed the default shiny options in order to permit the upload bigger files through the function `options(shiny.maxRequestSize = 100*1024^2)`.

Finally the last part permits to select through a `radioButtons()` widget the type of visualization on the output panel

## Output Box
The putput box consists in a simple print of the results through a verbatimTextOutput() of the server side function `manage_outputBox`

