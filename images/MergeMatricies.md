This file is just for producing some images.  It's not intended to be viewed directly as a source for documentation.

<style>

    body {
        background-color: white;
    }

    table {
        border-collapse: collapse;
        border: 1px solid maroon;
    }

    td { 
        background-color: white; 
        color: maroon;
        text-align: center;
        vertical-align: middle;
        line-height: 14px;
    }

    th { 
        background-color: navajowhite; 
        color: maroon; 
        font-weight: normal 
    }

    .vdiv {
        writing-mode: vertical-rl; 
        white-space: nowrap;
    }

    .weak {
        font-style: italic;
        font-size: xx-small;
        color: gray;
    }

</style>

<br/>
<table>
    <tr>
        <th></th>
        <th colspan=5><b>When Matched</b></th>
    </tr>
    <tr>
        <th></th>
        <th></th>
        <th>both</th>
        <th>left</th>
        <th>right</th>
        <th>null</th>
    </tr>
    <tr>
        <th rowspan=4>
            <div class="vdiv" style="max-width:9ch">
                <b>When Not Matched</b>
            </div>
        </th>
        <th>both</th>
        <td>full-join</td>
        <td>insert</td>
        <td>upsert</td>
        <td>
            dual-not-exists
            <br/><span class="weak">(either, delete matched)</span>
        </td>
    </tr>
    <tr>
        <th>left</th>
        <td>left-join</td>
        <td>
            preserve
            <br/><span class="weak">(output left dataset)</span>
        </td>
        <td>update</td>
        <td>
            not-exists
            <br/><span class="weak">(left, delete matched)</span>
        </td>
    </tr>
    <tr>
        <th>right</th>
        <td>inner-join</td>
        <td>
            reverse-update
            <br/><span class="weak">(right target, left source)</span>
        </td>
        <td>
            replace
            <br/><span class="weak">(output right dataset)</span>
        </td>
        <td>
            reverse-not-exists
            <br/><span class="weak">(right, delete matched)</span>
        </td> 
    </tr>
    <tr>
        <th>null</th>
        <td>right-join</td>
        <td>exists</td>
        <td>
            uplete
            <br/><span class="weak">(okay, not common)</span>
        </td>
        <td>clear</td>
    </tr>
</table>
<br/>

<table>
    <tr>
        <th></th>
        <th colspan=3><b>When Matched</b></th>
    </tr>
    <tr>
        <th></th>
        <th></th>
        <th>both/left/right</th>
        <th>null</th>
    </tr>
    <tr>
        <th rowspan=4>
            <div class="vdiv" style="max-width:9ch">
                <b>When Not Matched</b>
            </div>
        </th>
        <th>both</th>
        <td>union</td>
        <td>
            symmetric-difference
            <br/><span class="weak">(symmetric-except)</span>
        </td>
    </tr>
    <tr>
        <th>left</th>
        <td></td>
        <td>
            difference
            <br/><span class="weak">(left except right)</span>
        </td>
    </tr>
    <tr>
        <th>right</th>
        <td></td>
        <td>
            right-difference
            <br/><span class="weak">(right except left)</span>
        </td>
    </tr>
    <tr>
        <th>null</th>
        <td>intersection</td>
        <td></td>
    </tr>
</table>

<div class="weak"> 
    For full equivalence, the left record is fully equal to the right record.<br/> 
    So 'on matched' strategy is identical for 'both', 'left', or 'right'.
</div>
