# Node template pull schedule

## Excel Filling Rule

<table class="table table-striped" style="width:100%; border-collapse: collapse;">
                <thead>
                    <tr>
                        <th>Column</th>
                        <th>Field</th>
                        <th colspan="3">Rules</th>
                        <th>Description</th>
                    </tr>
                    <tr>
                        <th></th>
                        <th></th>
                        <th>Core</th>
                        <th>Regular</th>
                        <th>Super</th>
                        <th></th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>A</td>
                        <td>SlNo</td>
                        <td colspan="3">Counting Number</td>
                        <td>For identify record</td>
                    </tr>
                    <tr>
                        <td>B</td>
                        <td>Template Name</td>
                        <td colspan="3">Unique name</td>
                        <td>Input Template name as per your naming convention. Specify unique name.</td>
                    </tr>
                    <tr>
                        <td>C</td>
                        <td>Node Type</td>
                        <td>CORE</td>
                        <td>REG</td>
                        <td>SUPER</td>
                        <td>Use any one as per node type</td>
                    </tr>
                    <tr>
                        <td>D</td>
                        <td>Type</td>
                        <td>[CC/CV],[Max Watt],[Current],[Voltage]<br><br>Example:<br>
                            <ul>
                                <li>CC,20,5,12</li>
                                <li>CV,20,5,24</li>
                            </ul>
                        </td>
                        <td>[CC] or [CV],[Voltage] or [DIS]<br><br>Example:<br>
                            <ul>
                                <li>DIS</li>
                                <li>CC</li>
                                <li>CV,24</li>
                            </ul>
                        </td>
                        <td>cc_cv or cc_cv,Voltage<br><br>Example:<br>
                            <ul>
                                <li>cc_cv</li>
                                <li>cc_cv,24</li>
                            </ul>
                            <br>Voltage is determined by the selected channel. It is required when any channel is configured as CV.
                        </td>
                        <td>Depending on the type of 90W node you are using, select the appropriate option:<br>    • CC: Choose this if you are using a CC Node.<br>    • CV: Choose this if you are using a CV Node.<br>    • Disabled: Select this to disable the node’s output channels. No outputs will be available when this option is chosen.</td>
                    </tr>
                    <tr>
                        <td>E</td>
                        <td>Desired Power</td>
                        <td><em>Leave as Empty</em></td>
                        <td>[E],[Power] or [D]<br><br>Example:<br>
                            <ul>
                                <li>D</li>
                                <li>E,48</li>
                            </ul><br>
                            <ul>
                                <li>E - Enabled</li>
                                <li>D - Disabled</li>
                            </ul>
                        </td>
                        <td><em>Leave as Empty</em></td>
                        <td>Desired power only for Regular nodes</td>
                    </tr>
                    <tr>
                        <td>F</td>
                        <td>Application</td>
                        <td>[REG] or [AT] or [RGBW]<br><br>Example:<br>
                            <ul>
                                <li>REG</li>
                                <li>AT</li>
                                <li>RGBW</li>
                            </ul>
                        </td>
                        <td>[REG] or [AT] or [SOMFY] or [MECHO] or [DESK,TAB] or [DESK,USBC] or [VAV]<br><br>Example:<br>
                            <ul>
                                <li>REG</li>
                                <li>SOMFY</li>
                                <li>MECHO</li>
                                <li>DESK,USBC</li>
                                <li>VAV</li>
                            </ul>
                        </td>
                        <td><em>Leave as Empty</em></td>
                        <td>Choose the appropriate application based on how the node will be used:<br>    • Regular: Select this option when using CC or CV fixtures.<br>    • Auto Tune: Use this option for color-tunable fixtures. These fixtures have two pairs:<br>        o Warm Pair (3000K) – must be connected to CH1<br>        o Cool Pair (5000K) – must be connected to CH2 Proper connection is required for correct operation.<br>    • Mecho: Select this option when using the special 90W Mecho Node to power Mecho shades.<br>    • Teknion – Desk: Choose this option when the node is used to control Teknion Desks.<br>    • Delta Control – VAV: Select this option if the MHT node is being used to control a Delta Controls VAV device.</td>
                    </tr>
                    <tr>
                        <td>G</td>
                        <td>Emergency</td>
                        <td>[DISABLE] or [EMMODE]<br><br>Example:<br>
                            <ul>
                                <li>DISABLE</li>
                                <li>EMMODE</li>
                            </ul>
                        </td>
                        <td>[DISABLE] or [EMMODE] or [ELSMODE]<br><br>Example:<br>
                            <ul>
                                <li>DISABLE</li>
                                <li>EMMODE</li>
                                <li>ELSMODE</li>
                            </ul>
                        </td><td>[DISABLE] or [EMMODE]<br><br>Example:<br>
                            <ul>
                                <li>DISABLE</li>
                                <li>EMMODE</li>
                            </ul>
                        </td>
                        <td>Disabled:<br>o Disables the emergency feature.<br>o Node functions as a node.</td>
                    </tr>
                    <tr>
                        <td>H</td>
                        <td>Event Sending Mode</td>
                        <td><em>Leave as Empty</em></td>
                        <td>[broadcast] or [unicast]<br><br>Example:<br>
                            <ul>
                                <li>broadcast</li>
                                <li>unicast</li>
                            </ul>
                        </td>
                        <td><em>Leave as Empty</em></td>
                        <td>Select the appropriate event sending mode based on how the node will be used:<br>    • Broadcast: Select this option when using a broadcast node.<br>    • Unicast: Select this option when using a unicast node.</td>
                    </tr>
                    <tr>
                        <td>I</td>
                        <td>Input Connected</td>
                        <td>[DISABLE] or [MOTIONPOLICY] or [WALLSWITCH] or [LIGHTHARVEST]<br><br>Example:<br>
                            <ul>
                                <li>DISABLE</li>
                                <li>MOTIONPOLICY</li>
                                <li>WALLSWITCH</li>
                                <li>LIGHTHARVEST</li>
                            </ul>
                        </td>
                        <td>[DISABLE] or [MOTIONPOLICY] or [FOLLOWME,FORWARD] or [FOLLOWME,REVERSED] or [LIGHTHARVEST]<br><br>Example:<br>
                            <ul>
                                <li>DISABLE</li>
                                <li>MOTIONPOLICY</li>
                                <li>FOLLOWME,FORWARD</li>
                                <li>FOLLOWME,REVERSED</li>
                                <li>LIGHTHARVEST</li>
                            </ul>
                        </td>
                        <td><em>Leave as Empty</em></td>
                        <td>Select the appropriate input connected based on how the node will be used:<br>    • Disable: Select this option when no input is connected.<br>    • Motion Policy: Select this option when using a motion policy.<br>    • Follow Me - Forward: Select this option when using a follow me - forward.<br>    • Follow Me - Reversed: Select this option when using a follow me - reversed.<br>    • Light Harvesting: Select this option when using a light harvesting.</td>
                    </tr>
                    <tr>
                        <td>J</td>
                        <td>Logical Occupancy</td>
                        <td>
                            <em>Only applicable for Motion Policy otherwise leave as Empty</em><br>
                            [D] or [E],[OCCUPIED],[VACANT]<br><br>Example:<br>
                            <ul>
                                <li>D</li>
                                <li>E,10,20</li>
                            </ul>
                        </td>
                        <td>
                            <em>Only applicable for Motion Policy otherwise leave as Empty</em><br>
                            [D] or [E],[OCCUPIED],[VACANT]<br><br>Example:<br>
                            <ul>
                                <li>D</li>
                                <li>E,10,20</li>
                            </ul>
                        </td>
                        <td><em>Leave as Empty</em></td>
                        <td>Select the appropriate logical occupancy based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>K</td>
                        <td>Light Harvesting</td>
                        <td><em>Only applicable for Light Harvesting otherwise leave as Empty</em><br>
                            [D] or [E],[TIMEOUT]<br><br>Example:<br>
                            <ul>
                                <li>D</li>
                                <li>E,10</li>
                            </ul>
                        </td>
                        <td><em>Only applicable for Light Harvesting otherwise leave as Empty</em><br>
                            [D] or [E],[TIMEOUT]<br><br>Example:<br>
                            <ul>
                                <li>D</li>
                                <li>E,10</li>
                            </ul>
                        </td>
                        <td><em>Leave as Empty</em></td>
                        <td>Select the appropriate light harvesting based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>L to S (8 Channels)</td>
                        <td>CC Channel 1 to CC Channel 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td><em>Leave as Empty</em></td>
                        <td>[CC] or [CV]</td>
                        <td>Select the appropriate CC channel based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>T to AA (8 Channels)</td>
                        <td>Color Channel 1 to Color Channel 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td><em>Leave as Empty</em></td>
                        <td>[REG] or [AT] or [RGBW]</td>
                        <td>Select the appropriate Color channel based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>AB to AI (8 Channels)</td>
                        <td>Max Watt Channel 1 to Max Watt Channel 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td>Enter watt for Channel 1 (AB) and Channel 2 (AC) otherwise leave as Empty</td>
                        <td>Enter watt for Channel 1 to Channel 8</td>
                        <td>Enter the appropriate Max watt based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>AJ to AQ (8 Channels)</td>
                        <td>Fade Time Channel 1 to Fade Time Channel 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td><em>Leave as Empty</em></td>
                        <td>Enter fade time for Channel 1 to Channel 8</td>
                        <td>Enter the appropriate Fade time based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>AR to AY (8 Channels)</td>
                        <td>Input Channel 1 to Input Channel 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td><em>Leave as Empty</em></td>
                        <td>
                            [INPUT_LH] or [INPUT_HL] or [INPUT_LH_OR_HL] or [TOGGLE_LH] or [OCC_LH],[OCCUPIED],[VACANT]
                            <br><br>Example:<br>
                            <ul>
                                <li>INPUT_LH</li>
                                <li>INPUT_HL</li>
                                <li>INPUT_LH_OR_HL</li>
                                <li>TOGGLE_LH</li>
                                <li>OCC_LH,10,20</li>
                            </ul>
                        </td>
                        <td>Select the appropriate input channel based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>AZ to BG (8 Channels)</td>
                        <td>Event Channel LH 1 to Event Channel LH 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td><em>Leave as Empty</em></td>
                        <td>
                            [on] or [off] or [up] or [down] or [mot] or [vac] or [s1] or [s2] or [s3] or [vir1] or [vir2] or [vir3]
                            <br><br>Example:<br>
                            <ul>
                                <li>on</li>
                                <li>off</li>
                                <li>down</li>
                                <li>mot</li>
                                <li>vac</li>
                                <li>s3</li>
                                <li>vir1</li>
                            </ul>
                        </td>
                        <td>Select the appropriate event channel LH based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>BH to BO (8 Channels)</td>
                        <td>Event Channel HL 1 to Event Channel HL 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td><em>Leave as Empty</em></td>
                        <td>
                            [on] or [off] or [up] or [down] or [mot] or [vac] or [s1] or [s2] or [s3] or [vir1] or [vir2] or [vir3]
                            <br><br>Example:<br>
                            <ul>
                                <li>on</li>
                                <li>off</li>
                                <li>down</li>
                                <li>mot</li>
                                <li>vac</li>
                                <li>s3</li>
                                <li>vir1</li>
                            </ul>
                        </td>
                        <td>Select the appropriate event channel HL based on how the node will be used.</td>
                    </tr>
                    <tr>
                        <td>BP to BR (8 Channels)</td>
                        <td>Hold Time 1 to Hold Time 8</td>
                        <td><em>Leave as Empty</em></td>
                        <td><em>Leave as Empty</em></td>
                        <td>Enter fade time for Channel 1 to Channel 8</td>
                        <td>Enter the appropriate hold time based on how the node will be used.</td>
                    </tr>
                </tbody>
            </table>



```markdown
# Node Config Pull Schedules - Overview

## Purpose

Use this page to manage schedule files for node configuration pull templates.

## Main Screen

The page shows a table with:

- **Filename**
- **Created**
- **Actions**

## Available Actions

Depending on your permission, you can see:

- **Import schedule**
- **Download Template**
- **View records** (eye icon)
- **Download schedule data** (download icon)
- **Re-populate template** (retweet icon)
- **Delete schedule** (trash icon)

## Permissions

- Users with **Update Permission** can import, view, download, and re-populate.
- Users with **Delete Permission** can delete schedule files.

If you do not see certain buttons/icons, your role likely does not include the required permission.
