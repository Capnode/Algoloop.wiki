This guide will show how to download market data and run a strategy based on both technical and fundamental analysis. In this example data is downloaded from the data provider [Börsdata](https://www.borsdata.se) who also provides the API-key for data access.

1. Make sure Algoloop is installed on your computer. See instructions on the [Getting Started](https://github.com/Capnode/Algoloop/wiki/Getting-started) page.<br><br>
1. On the Markets tab, press the "Add market" button and select the new item "Market".<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-add.png)
2. Switch to the Settings tab (within the Markets tab) and fill in the form as show below.<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-settings-borsdata.png)
3. On the Markets tab, tick the checkbox in front of "Borsdata(0)".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-download-borsdata.png)
4. Data is now downloading and it will take an hour the first time.
5. Download is finished when the message "Market Börsdata completed" appears in the status bar.<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-download-borsdata-complete.png)
6. On the Instruments tab (within the Makets tab), Select Column Country="Sverige" and Marketplace="Large Cap","Mid Cap" and "Small Cap".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-columns-borsdata.png)
7. On the Instruments tab (within the Makets tab), select all instruments with shortcut <Ctrl-A> and press button "Add to new symbol list".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-add-list-borsdata.png)
8. On the Markets tab, expand all sublevels of "Börsdata, select "New list (411)"<br><br>
9. On the Settings tab, replace the name "New list" with "OMXS".
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Markets-rename-list-borsdata.png)
10. Switch to the Strategies tab and press button "Add strategy".<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-add.png)
11. Fill the "Configuration" tab with information about what strategy to use and other strategy data.<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-configuration-borsdata.png)
12. Switch over to the "Symbol" tab and select the list "OMXS" and press button "Add symbol".<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-symbols-borsdata.png)
13. Switch over to the "Parameters" tab and set the parameters for the strategy. The parameter values are dependent upon the actual parameter itself and can be any of following values: "any", "use", "true", "false" or a number. It is also possible to examine a range of parameters with a comma separated list in the Range field, i.e: "100,150,200,250" or "0,any,use".<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-parameters-borsdata.png)
14. Run the strategy by pressing the "Run strategy" button. A message "Strategy completed" will appear on the status bar when the strategy has been executed.<br><br>
15. Expand the strategy name and view the result of the strategy execution. Select tab "Chart" to see the equity curve of the strategy.<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-chart-borsdata.png)
16. Expand the strategy name and view the result of the strategy execution. Select tab "Chart" to see the equity curve of the strategy.<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-chart-borsdata.png)
16. Select tab "Orders" to see the history of orders. Scroll down to the bottom of the list to see if there are any new submitted orders.<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-orders-borsdata.png)