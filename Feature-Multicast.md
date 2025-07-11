This page describes all the new features and important bug fixes that are added under this release of Aida software.

# 1. Feature: Communication method selection
This feature allows user to select 3 different communication methods to be used between the Aida and nodes. The three possibilities are Unicast, Multicast and Broadcast.

open Aida settings page

There are 3 types of communication methods available. These selections are available under a dropdown called "Communication Method".
1. Broadcast 2. Multicast 3. Unicast

## Set Broadcast
* Step 1: Select "Broadcast" as communication method.
* Step 2: After selecting "Broadcast" as the communication method from dropdown, the system will require entry of the broadcast IP address.
* Step 3: Enter the appropriate broadcast IP address in the text box provided.
* Step 4: Once the broadcast IP address is entered and validated, then click the "Save" button to save the communication method.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/multicast/mc01.png)


## Set Multicast

* Step 1: Select "Multicast" as communication method.
* Step 2: After selecting "Multicast" as the communication method from dropdown, the system will require enter the starting multicast IP address.
* Step 3: Enter the appropriate starting multicast IP address in the text box provided.
* Step 4: Once the multicast IP address is entered and validated, then click the "Save" button to save the communication method.
Once multicast method selection is saved, all active clusters in the system are assigned a multicast address, starting with the multicast IP address provided during the save. The assignments are visible by clicking the "View Cluster IP" link that appears.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/multicast/mc02.png)

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/multicast/mc03.png)

## Set Unicast
Step 1: Select "Unicast" as communication method from dropdown.
Step 2: Click the "Save" button to save the communication method.

## Communication rules
If Unicast is the selected communication method, then all coap requests to node will be send to the node ipaddress. All requests to a cluster or entire network also happens via sending to each node's ipaddress.

If Multicast is the selected communication method, all coap requests to node will be send to the node ipaddress. All requests to a cluster happens to the cluster's multicast ipaddress and all communication with entire network happens by sending to multicast ip address of each cluster associated.

if Broadcast is the selected communication method, all communication with node will be send to the node ipaddress. All requests to a cluster or entire network is done via sending to the broadcast address.

## View Coap Log
The coap requests are logged into the database and are visible via a new functionality called Coap Log which is available under the Management menu.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/multicast/mc04.png)

There is a date selection and user selection available to filter and fetch the log data. Also one can search for specific keywords within the results.
