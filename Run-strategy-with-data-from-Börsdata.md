This guide will show how to download market data and run a strategy based on both technical and fundamental analysis. In this example data is downloaded from the data provider [Börsdata](https://www.borsdata.se) who also provides the API-key for data access.

1. Make sure Algoloop is installed on your computer. See instructions on the [Getting Started](https://github.com/Capnode/Algoloop/wiki/Getting-started) page.
1. On the Markets tab, press the "Add market" button and select the new item "Market".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-add.png)
1. Switch to the Settings tab (within the Markets tab) and fill in the form as show below.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-settings-borsdata.png)
1. On the Markets tab, tick the checkbox in front of "Borsdata(0)".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-download-borsdata.png)
1. Data is now downloading and it will take about an hour the first time data is downloading.
1. Download is finished when the message "Market Börsdata completed" appears in the status bar.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-download-borsdata-complete.png)
1. On the Instruments tab (within the Makets tab), select Column Country="Sverige" and Marketplace="Large Cap","Mid Cap" and "Small Cap".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-columns-borsdata.png)
1. On the Instruments tab (within the Makets tab), select all instruments that matches the filter with shortcut key sequence Ctrl-A and press button "Add to new symbol list".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-add-list-borsdata.png)
1. On the Markets tab, expand all sublevels of "Börsdata, select "New list (411)".
1. On the Settings tab, replace the name "New list" with "OMXS".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-rename-list-borsdata.png)
1. Switch to the Strategies tab and press button "Add strategy".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-add.png)
1. Fill the "Configuration" tab with the name of the strategy you want to use together with other strategy data.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-configuration-borsdata.png)
1. Switch over to the "Symbols" tab and select the list "OMXS" and press button "Add symbol".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-symbols-borsdata.png)
1. Switch over to the "Parameters" tab and set the parameters for the strategy. The parameter values are dependent upon the actual parameter itself and can be any of following values: "any", "use", "true", "false" or a number. It is also possible to examine a range of parameters with a comma separated list in the Range field, i.e: "100,150,200,250" or "0,any,use".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-parameters-borsdata.png)
1. Run the strategy by pressing the button "Run strategy". A message "Strategy completed" will appear on the status bar when the strategy execution is completed.
1. Expand the strategy name and view the result of the strategy execution. Select tab "Chart" to see the equity curve of the strategy.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-chart-borsdata.png)
1. Select tab "Orders" to see the history of orders. Scroll down to the bottom of the list to see if there are any submitted orders if you want to send the same orders to your broker to trade along with the strategy.
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-orders-borsdata.png)