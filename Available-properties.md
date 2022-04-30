# Things to know

- Default value if property is not available is null. This happens if session is not started yet, there are fewer cars/drivers in session than positions available for leaderboard or no lap time is available.
- First driver is always current driver.
- All times and gaps are given in seconds.
- In relative leaderboards positive gap means the car is ahead of the car that we are comparing to, negative gap means behind. In overall leaderboards the gap is always positive as we are comparing to the overall/class leader and no one can be ahead of them.
- If the gap is larger than 1 lap, only the lap part of the gap is shown. To differentiate between gap in seconds and full laps we add 100 000 to the gap if it's larger than 1 lap. In dash you can show the gap then as follows
    ```javascript
	var v = $prop('DynLeaderboardsPlugin.Dynamic.' + repeatindex() + '.Gap.Dynamic.ToFocused')
	if (v == null) { return '' }
	// No gap can realistically be 50000 seconds without being more than a lap
	// and you cannot realistically be more than 50000 laps behind to break following
	if (v > 50000) { return format(v - 100000, '0', true) + 'L' }
	return format(v, '0.0', true)
	```
- There are dynamic gaps and deltas to laps that change based on the currently selected leaderboard to show meaningful gaps for the current leaderboard. For example in overall leaderboard we show gaps to the overall leader, in class leaderboards to the class leader and so on.

# Properties listed

## General
| Property name | Description |
| ----------- | ----------- |
| SessionPhase | Session phase. |
| MaxStintTime | Maximum driver stint time. |
| MaxDriveTime | Maximum total driving time for driver for player car. This can be different for other teams if they have different number of drivers. |
| Color.Class.&lt;class&gt; | Color for car class. &lt;class&gt; can be `GT3`, `GT4`, `CUP17`, `CUP21`, `ST15`, `ST21`, `CHL`, `TCX`. |
| Color.Cup.&lt;cup category&gt;| Main color for team cup category. &lt;cup category&gt; can be `Overall`, `Silver`, `ProAm`, `Am`, `National`. |
| Color.Cup.&lt;cup category&gt;.Text | Secondary color for team cup category. &lt;cup category&gt; can be `Overall`, `Silver`, `ProAm`, `Am`, `National`. |
| Color.DriverCategory.&lt;category&gt; | Color for driver category. &lt;categort&gt; can be `Platinum`, `Gold`, `Silver`, `Bronze`. |

## For each car
### Car info
| Property name | Description |
| ----------- | ----------- |
| Car.Number | Car number. |
| Car.Model | Car model name. |
| Car.Manufacturer | Car manufacturer. |
| Car.Class | Car class. Is one of (`GT3`, `GT4`, `CUP17`, `CUP21`, `ST15`, `ST21`, `CHL`, `TCX`). |
| Car.Class.Color | Car class color. |

### Team info
| Property name | Description |
| ----------- | ----------- | 
| Team.Name | Team name. |
| Team.CupCategory | Team cup category. Is one of (`Overall`, `Silver`, `ProAm`, `Am`, `National`). |
| Team.CupCategory.Color | Team cup category main color. My intention was to use as background color. |
| Team.CupCategory.TextColor | Team cup category secondary color. My intention was to use as text color. | 

### Lap info
| <div style="width:500px">Property name</div> | Description |
| ----------- | ----------- |
| Laps.Count | Number of completed laps. |
| Laps.Last.Time | Last lap time. |
| Laps.Last.&lt;sector&gt; | Last lap sector time. &lt;sector&gt; can be `S1`, `S2`, `S3`. |
| Laps.Best.Time | Best lap time. |
| Laps.Best.&lt;sector&gt; | Best lap sector time. &lt;sector&gt; can be `S1`, `S2`, `S3` |
| Laps.Current.Time | Current lap time. |
| Best&lt;sector&gt; | Best sector time. &lt;sector&gt; can be `S1`, `S2`, `S3` | 