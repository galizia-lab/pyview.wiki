### Let’s have a look at the components of the VIEW window now:

<img width="606" alt="Screenshot 2023-01-15 at 13 17 27" src="https://user-images.githubusercontent.com/5683202/213939996-bf082ec6-04f5-46e4-86f6-b0ea9ed38ae4.png">

- ![green](https://user-images.githubusercontent.com/5683202/213941164-fd312441-f485-47be-ac8d-6de13289fa83.png) Information about the setup used (here you can select, for this tutorial, synthetic data 665, 667, 676)
- ![red](https://user-images.githubusercontent.com/5683202/213941247-85b1c3cb-210d-40b5-a81a-8773062e55a4.png) Information about how signals were calculated (here: deltaF/F, value for LE_CalcMethod is 3)
- ![blue](https://user-images.githubusercontent.com/5683202/213941285-06161987-0ace-4d48-a7ff-3ffe64d9d737.png) Information about the .yml file loaded
- ![purple](https://user-images.githubusercontent.com/5683202/213941310-ac3ebeff-0f5a-4101-8a8e-5ccb240ffd69.png) Options for quickly loading new measurements
- ![orange](https://user-images.githubusercontent.com/5683202/213941332-1f2cd015-ec2b-4ffe-b2b0-cbcf80f7bb1f.png) List of measurements that have been loaded (that are in memory). Single lines can be selected, all data can be deleted, or single
measurements can be deleted.
- ![yellow](https://user-images.githubusercontent.com/5683202/213941345-baa33bdb-da1a-493b-a227-526016752f20.png) Log window reporting about events/calculations/errors. (Please check also the terminal window for error reports from python).


### More about the VIEW window:

<img width="606" alt="Screenshot 2023-01-15 at 13 17 37" src="https://user-images.githubusercontent.com/5683202/213940001-fcf4545b-f225-4a65-abbe-7316cf6744dd.png">

- ![blue](https://user-images.githubusercontent.com/5683202/213941285-06161987-0ace-4d48-a7ff-3ffe64d9d737.png) Flag settings. Here, you can look up each flag setting, search for flags, change flags. There is a direct hyperlink to the PyView Wiki page. And there is a button allowing to overwrite the current .yml file with the values selected here. Flags are sorted into different categories (Filters, Output, LoadData etc.)
- ![red](https://user-images.githubusercontent.com/5683202/213941247-85b1c3cb-210d-40b5-a81a-8773062e55a4.png) Close all matplotlib figures: with data analysis, sometimes many windows clutter the screen. Close them all in one click!
- ![green](https://user-images.githubusercontent.com/5683202/213941164-fd312441-f485-47be-ac8d-6de13289fa83.png) Generate overviews of the measurement selected in Data Manager (orange square), using the flags selected (blue square), the most important flags are repeated here (CTV_Method etc. ). Once your flags are set, click “Generate(new)”
- ![purple](https://user-images.githubusercontent.com/5683202/213941310-ac3ebeff-0f5a-4101-8a8e-5ccb240ffd69.png) Generate traces of the measurements (using .roi file)
- ![yellow](https://user-images.githubusercontent.com/5683202/213941345-baa33bdb-da1a-493b-a227-526016752f20.png) Save a movie file for the measurement selected in Data Manager (orange square).
- ![sky-blue](https://user-images.githubusercontent.com/5683202/213941497-120730e1-22f9-490f-a0fd-caf034cdcdc8.png) Show a foto of the raw data (generally an averaged frame).

|Previous page| Contents|Next page|
|:------------|---------|---------:|
|[Run PyView -> load data using YML file](https://github.com/galizia-lab/pyview/wiki/Run-PyView:-load-data-using-YML-file)|[Contents](Tutorial#contents)|[Transfer Data to ILTIS](Transfer-Data-to-ILTIS)|
