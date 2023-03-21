:stuck_out_tongue:Vagrant with Ansible Provisioning


Created by [PL](https://59elizabethroad.atlassian.net/wiki/people/5f8ff003bd13860069439b2c?ref=confluence&src=profilecard)
Last updated: [yesterday at 10:39 am](https://59elizabethroad.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=65638&selectedPageVersions=14&selectedPageVersions=15)4 min read
A little unexpected spare time to devote to self-development and I thought I’d have a look at Vagrant as I’ve heard lots about it but never used it.  In the past I’ve used several different toolsets and methods to automate the deployment and configuration of VMs and/or OSs so I thought I’d give Vagrant a go.  

Step 1. Visit Hashicorp guides & Uncle Google for quick wins.  

That was my first mistake - A. it’s not particularly well documented with only partial/incomplete/out-of-date instructions/examples and B. Google is absolutely choc-full of hacks, cracks & genuine unadulterated bollocks.  

Almost everything is geared towards Virtualbox providers - whereas actually I prefer to work with VMware.

Step 2. If I want an example of a fairly basic multimachine VMware RHEL8 OS build using Vagrant and that works in a WSL RHEL-esque Linux - I’ll have to create it myself.

So here it is : 

Host
Windows 10 Home Edition
