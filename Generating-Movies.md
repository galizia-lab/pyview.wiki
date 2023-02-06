Continue in the VIEW tab, to create movies (interactive analysis mode):

<img width="968" alt="Screenshot 2023-01-15 at 13 19 40" src="https://user-images.githubusercontent.com/5683202/213943732-e84422dd-dd4d-46f3-9c2c-ce3a4e074a11.png">

Movies are created by clicking on the “Save Movie (new)” button (yellow box ![yellow](https://user-images.githubusercontent.com/5683202/213941345-baa33bdb-da1a-493b-a227-526016752f20.png)). A movie will be calculated for the measurement selected in “Data Manager”
(orange box ![orange](https://user-images.githubusercontent.com/5683202/213941332-1f2cd015-ec2b-4ffe-b2b0-cbcf80f7bb1f.png)), with the settings given in the flags (green box ![green](https://user-images.githubusercontent.com/5683202/213941164-fd312441-f485-47be-ac8d-6de13289fa83.png)). Flags include format (single frames, frame stacks, codec used), filters, upper and lower limits for false-color coding, background color, foreground color, etc. – plenty of possibilities. Most flags related to movies start with ‘MV_’ for ‘movie’.

The movie is saved to a subfolder of the output folder that is defined in flag STG_OdorReportPath, and needs to be opened from there. (‘STG_’
flags (for ‘string’) are collected in the ‘paths’ tab of the flags viewer (green box).

All work in interactive analysis mode leads to selecting the right flags values. Once you are done, you can save all flags with their values into a .yml file – or overwrite the current .yml file (arrow).

|Previous page| Contents|Next page|
|:------------|---------|---------:|
|[Generating Traces](Generating-Traces)|[Contents](Tutorial#contents)|[Batch analysis: movies](https://github.com/galizia-lab/pyview/wiki/Batch-analysis:-movies)|