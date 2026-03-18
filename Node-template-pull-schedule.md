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
                        <td>Specify unique name</td>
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
                        <td>Use any one as per node type</td>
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
                        <td>Application only for Regular nodes</td>
                    </tr>
                </tbody>
            </table>
