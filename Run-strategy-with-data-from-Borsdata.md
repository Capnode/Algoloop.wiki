This guide will show how to download market data and run a strategy based on both technical and fundamental analysis. In this example data is downloaded from the data provider [Börsdata](https://www.borsdata.se) who also provides the API-key for data access. At this time, only stocks from the Nordic countries (Denmark, Finland, Norway and Sweden) are supported with technical and fundamental data.

1. Make sure Algoloop is installed on your computer. See instructions on the [Getting Started](https://github.com/Capnode/Algoloop/wiki/Getting-started) page.
1. On the Markets tab, press the "Add market" button and select the new item "Market".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-add.png)
1. Switch to the Settings sub-tab and fill in the form as show below. The API key is provided by [Börsdata](https://www.borsdata.se) and the Update Time field is ignored and can be leaved unchanged.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-settings-borsdata.png)
1. On the Markets tab, tick the checkbox in front of "Börsdata(0)".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-download-borsdata.png)
1. Data is now downloading and it will take about an hour the first time data is downloaded.
1. Download is finished when the message "Market Börsdata completed" appears in the status bar. On the Instruments sub-tab, you will find a list of all available stocks. A stock can be ignored for further processing by unticking its checkbox.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-download-borsdata-complete.png)
1. On the Instruments sub-tab, select Column Country="Sverige" and Marketplace="Large Cap","Mid Cap" and "Small Cap".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-columns-borsdata.png)
1. On the Instruments sub-tab, select all instruments that matches the filter with shortcut key sequence Ctrl-A and press button "Add to new symbol list".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-add-list-borsdata.png)
1. On the Markets tab, expand all sublevels of "Börsdata, select "New list (411)".
1. On the Settings sub-tab, replace the name "New list" with "OMXS".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-rename-list-borsdata.png)
1. Switch to the Strategies tab and press button "Add strategy".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-add.png)
1. Fill the "Configuration" sub-tab with strategy data as shown below.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-configuration-borsdata.png)
1. Switch over to the "Symbols" sub-tab and select the list "OMXS" and press button "Add symbol".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-symbols-borsdata.png)
1. Switch over to the "Parameters" sub-tab and set the parameters for the strategy. The parameter values are dependent upon the actual parameter itself and can be any of following values: "any", "use", "true", "false" or a number. It is also possible to examine a range of parameters with a comma separated list in the Range field, i.e: "100,150,200,250" or "0,any,use".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-parameters-borsdata.png)
1. Run the strategy by pressing the button "Start strategy". A message "Strategy completed" will appear on the status bar when the strategy execution is completed.
1. Expand the strategy name and view the result of the strategy execution. Select sub-tab "Chart" to see the equity curve of the strategy.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-chart-borsdata.png)
1. Select sub-tab "Orders" to see the history of orders. Scroll down to the bottom of the list to see if there are any submitted orders if you want to send the same orders to your broker to trade along with the strategy.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-orders-borsdata.png)