Stimulus on/off times for the **first** stimulus pulse can be specified using the following columns of LST list files:

1. **StimON:** onset  in frames
2. **StimONms:** onset in ms
3. **StimOFF:** offset in frames
4. **StimLen:** length in ms

### Notes:
1. Stimulus on/off times for the **second** stimulus pulse can be specified in a similar way using the columns Stim2ON, Stim2ONms, Stim2OFF and Stim2Len.
2. It is recommended to specify either **StimON** or **StimONms**, never both.
3. It is recommended to specify either **StimOFF** or **StimLen**. If both are specified, then **StimLen** will be ignored and **StimOFF** will be used. A warning noting this will also be printed.

### Features affected:
1. If StimON, StimOFF, Stim2ON and Stim2OFF are specified in the measurement list, then they are automatically filled in the dialog for transferring data to ILTIS. ILTIS will subsequently highlight these time periods when plotting ROI traces.
2. When generating movies, the flag [mv_markStimulus](Movie-flags#mv_markstimulus) can be used to add annotations indicating stimulus application. These  are added based on the values specified in the measurement list columns above.
