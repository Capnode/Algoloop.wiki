This guide will show how to download market data and run a strategy based on both technical and fundamental analysis. In this example data is downloaded from the data provider [Börsdata](https://www.borsdata.se). Like some other dataproviders you need an API-key for data download access.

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
11. Switch to the Strategies tab and press button "Add strategy".<br><br>
![](https://github.com/Capnode/Algoloop/blob/master/Algoloop.Wpf/Doc/Strategies-configuration-borsdata.png)