# Node template pull schedule

## Excel Filling Rule

<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th>Column</th>
    <th>Field</th>
    <th>Rules</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>A</td>
    <td>SlNo</td>
    <td>Counting Number</td>
    <td>For identify record</td>
  </tr>
  <tr>
    <td>B</td>
    <td>Template Name</td>
    <td>Unique name</td>
    <td>Specify unique name</td>
  </tr>
  <tr>
    <td>C</td>
    <td>Node Type</td>
    <td>CORE or REG or SUPER</td>
    <td>Use any one as per node type</td>
  </tr>
  <tr>
    <td rowspan="3">D</td>
    <td rowspan="3">Type</td>
    <td>CORE: [CC/CV],[Max Watt],[Current],[Voltage]<br><br>Example:<br><ul><li>CC,20,5,12</li><li>CV,20,5,24</li></ul></td>
    <td rowspan="3">Use any one as per node type</td>
  </tr>
  <tr>
    <td>REG: [CC] or [CV],[Voltage] or [DIS]<br><br>Example:<br><ul><li>DIS</li><li>CC</li><li>CV,24</li></ul></td>
  </tr>
  <tr>
    <td>SUPER: cc_cv or cc_cv,Voltage<br><br>Example:<br><ul><li>cc_cv</li><li>cc_cv,24</li></ul><br>Voltage is determined by the selected channel. It is required when any channel is configured as CV.</td>
  </tr>
  <tr>
    <td>E</td>
    <td>Desired Power</td>
    <td>[E],[Power] or [D]<br><br>Example:<br><ul><li>D</li><li>E,48</li></ul><br>V<ul><li>E - Enabled</li><li>D - Disabled</li></ul></td>
    <td>Desired power only for Regular nodes</td>
  </tr>

</table>
