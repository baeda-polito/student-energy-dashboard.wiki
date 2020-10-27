The Sidebar is the way you can navigate across the dashboard.

It is organized into tabs and sub-tabs as follows:

1. [Welcome](https://github.com/RobertoChiosa/BAEDA_data_analytics/wiki/Welcome): It is the landing page of the dashboard
2. [Explore](https://github.com/RobertoChiosa/BAEDA_data_analytics/wiki/Explore): it is an item which permits to perform preliminary exploration of data and manipulation. It is organized into sub-tabs: 
     * [Manage](https://github.com/RobertoChiosa/BAEDA_data_analytics/wiki/Manage)
     * [View](https://github.com/RobertoChiosa/BAEDA_data_analytics/wiki/View)
     * [Visualize](https://github.com/RobertoChiosa/BAEDA_data_analytics/wiki/Visualize)
3. [Advanced](https://github.com/RobertoChiosa/BAEDA_data_analytics/wiki/Advanced): It contains links to separately developed apps that perform advanced data analytics tasks
     * [ADD]()
     * [FDD]()
4. [Source Code]():

The sidebar code is contained in [sidebar.R](https://github.com/RobertoChiosa/BAEDA_data_analytics/blob/main/sidebar.R) script.
### Code
Into a `sidebarMenu(id = "tabs")` the previously listed tabs and sub-tabs are created respectively through the `menuItem()` and `menuSubItem()` function. Each item is labeled with a `tabName`. To keep track in the which tab is selected the `selected_sidebar_tab` output is created on the server side and printed on the bottom of the `sidebarMenu()`

````
#### UI
textOutput("selected_sidebar_tab")

#### SERVER
output$selected_sidebar_tab <- renderText({
    paste("You've selected:", input$tabs)
})
````
