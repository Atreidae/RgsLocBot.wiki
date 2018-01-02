# Welcome to the RgsLocBot wiki!

## What is RgsLocBot?
RgsLocBot is an app written entirely in PowerShell and WinForms out of a need to automatically add and remove users from The Response Groups application (RGS) for Skype for Business and Lync Server

There's no point in being in the "back door" RGS queue if you can't meet the person there right? 
Let your users work in a mobile world by having them join queues appropriately. 
Have users that move from site to site? Add them to the reception for that site automatically. 
What about staff who are on customer sites? Remove them from the support queue when they aren't in the office.

## Using RgsLocBot
The application consists of two components. 
**Start-CsRgsLocBot.ps1** is a PowerShell interactive GUI for configuring the tool and the rules for removing and adding users. The initial version includes very little error checking so if you add and remove a user at the same location the script may not detect this. 

You can run the GUI on your own PC instead of the server but you will need to copy the RgsLocBotRules.xml and RgsLocBotConfig.xml 

**Update-CsRgsLocBotQueues.ps1** This script is designed to be run as a scheduled task every 15 minutes or so. It checks each user's location then adds and removes them from RGS groups appropriately. 
You can adjust the time between executions but keep in mind this will invoke replication in your Skype4b environment. There will still be a delay regardless of how quickly you set it for all the front-ends and specifically the RGS match making service to notice the change in the backend

## Notes
This script is developed on Skype for Business Server 2015 but should work fine on Lync 2013. 

## Theory of operation
This app works by connecting to the UCWA API as well as running PowerShell cmdlets in your Skype4B environment. So it will need to be run from a server with access to the Skype4B web services (and trust the SSL) as well as having the Skype4B management tools installed. It does not require a "trusted app" to be configured in topology builder (that's UCMA) 
you will need to create an AD and Skype4B user for RgsLocBot (with external access?) The user will need rights to read AD Groups and the msRTCsip (?) Attribute of users in those groups (a normal AD user is fine) 
Make sure to give the user an appropriate name as users will receive messages from this user advising when they are logged in our out

## Requirements
Once that is complete open RgsLocBot and head to the configuration tab. Enter the sip address and password of the RgsLocBot user. The 

#Installing and configuring

* Create an AD user and enable it for Skype for Business
The users name will be visible to end users
The user will require IM&P permissions in Skype4B
The user will require the ability to read any AD Groups you wish to manage (Not required)
The user will require the ability to read the msRTCSIP-PrimaryUserAddress attribute of any of the selected users (this is usually fine)
* Download and unpack the RgsLocBot tool on to a server
The server must have access to the LyncDiscover record and the appropriate webservices
If you are hairpinning your internal LyncDiscover record via your external WebProxy (how you make Mobile phones work on your internal wifi) the user will also require External Access rights in Skype4B


