8beatMap supports using non-4/4 (4分の4拍子じゃない) time signatures for both a whole chart or only portions of it, but the editor is a little bit complicated.

&nbsp;

To set an altered time signature, you need to open the chart info dialog and fill out the time signatures table.  
![](https://raw.githubusercontent.com/NetNerd/8beatMap/master/screenshots/wiki/changetimesig-fs8.png)

The rows of the table set properties that will be used to determine the current time signature for any point (tick) in the chart.

Setting a constant time signature for the whole song is easy; just use 0 for the starting bar and tick.  
**For example, to set a 3/4 (4分の3拍子) time signature** for the entire song, set the values to `0, 0, 3, 4` -- this starts at tick 0 (start of song), sets the bar number to 0, and makes a 3/4 signature.  
The numerator and denominator must be integers, and note that the denominator cannot be greater than 48, and denominator values that aren't a factor of 48 (1,2,3,4,6,8,12,16,24,48) may behave weirdly.

　

For changing time signatures during a song, some more work is needed:  
* Starting bar number should be whatever you want to be displayed after the change **minus one** (minus one because the internal representation of bars starts at 0, not 1).
* Starting tick should be set to the number of quarter-notes (4分音符) before the change multiplied by 12 (there are 12 ticks in a quarter note, or 48 in a bar at 4/4 time). You can press '/' on your keyboard to see tick numbers at all bar lines in the chart.
* Numerator and denominator's meanings are unchanged.
* You can delete a row by clicking on the arrow next to it, then pressing the delete key on your keyboard.
* If you select rows (or parts of them) by holding down shift, you can copy and paste them over other rows.
    * To insert a new row, copy all rows after where you wish to insert it and paste them further down in the table.
    * Note: if running with Mono instead of .NET Framework, press escape if necessary after pasting to clear the input.

As an example: setting values of `0,0,4,4; 8,384,3,4; 12,528,4,4` will make a chart with 8 bars at 4/4 (until start of bar 9[8+1]/tick 384), 4 bars at 3/4 (until start of bar 13[12+1]/tick 528), then the rest of the chart at 4/4. Note that 528 = 8\*48 + 4\*36 (total of all previous sections).

Tip: To just insert a single 3/4 measure in a 4/4 chart, you can start a 4/4 bar a 12 ticks earlier than usual (where the 3/4 would end) (eg. `0,0,4,4; 4,180,4,4` -- 180 = 4\*48 - 12).

Example of a complex song -- Zenbu Kimi no Tame ni (全部、君のために): `0,0,4,4; 2,72,9,8; 6,241,4,4; 15,673,7,8; 18,799,9,8; 19,853,7,4; 22,1105,4,4; 28,1381,4,4; 48,2341,7,8; 50,2425,8,8; 52,2521,4,4; 80,3865,7,8` ![](https://raw.githubusercontent.com/NetNerd/8beatMap/master/screenshots/wiki/changetimesig_zenkimi-fs8.png)