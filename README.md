This is for educational purposes only and should only be used to download files that were legally uploaded and that you are legally able to download.

Many of the services mentioned that are payed have great deals during Black Friday

# Finding the Right Ship

Doing this requires **two** things mainly, computing power and storage.

## Computing Power

CPU Data: **Intel i5-10400**

VM and Containers run **Debian Linux**

All averages are pulled by looking at the usage over a year, displaying the averages for each time stamp, and then finding the largest value shown and using that as the average (I know that's not how averages work)

### Obtaining Media
Looking at the server that handles the downloading of the media, that virtual machine on average never used more than **10GB** of its alloted **12GB** or more than **40%** of its **two** CPU cores.

This server manages all the applications used for this process, the downloading, extracting, combining, and moving of files, it is basically your way out to the sea.

### Displaying Media
This is somewhat more computationally intensive, but not in the same way, I'll pulling this data from our **Plex** container instead of our **Jellyfin** one (you'll see why later) **Plex** and **Jellyfin** are two very popular home media self-hosted streaming services that connect to your media and handle metadata.

On average it never used more than **5GB** out of **8GB** and out of the **six CPU** cores they never went over **30%** usage, again, on average, I'm not looking at the maximums for this.

I unfortunately don't have any statistics for the GPU usage during this time but know that from when I've randomly looked at it by manually inspecting it, it generally isn't over **15%** ever, that is on an **Intel i5-10400** CPU with what ever GPU is inside of that.

Take this into account when building whatever computer is going to run this, it doesn't have to be anything too fancy.

### Storing Media
This can be if you are comfortable on the same machine that runs everything else, or you can build/buy a NAS, this is really up to you with everything, our NAS with **8 20TB** hard drives in **RAID 6** has **32 GB** of RAM, no statistics available. (It probably doesn't need all that)


## Storage

### Obtaining Media
You may assume that you don't need a lot of storage on the machine downloading the media, only the one storing it, however, imagine that you are downloading a 4K movie and a TV show all at the same time, that requires time to unpack and remerge and move to the their final storage location, the VM handling the media management has a **virtual 250 GB hard drive**, I have no statistics for you but we've never had any issues with it related to the hard drive size. (or really issues in general)

### Displaying Media
If you don't plan on using trickplay images for media (only available on **Jellyfin** and doesn't always work anyways) then **100GB** is plenty of storage for this container, our **Plex LXC** uses **<60GB**

### Storing Media
That's up to you, go with what you think is good and know that you'll probably run out at some point, I recommend using **RAID** or **RAID-Z** for storage and make sure all your hard drives are the same size otherwise **RAID** will cap each drives contributions to the pool as the size of the smallest drive.

Most data you can redownload, but for the stuff that's really hard to get back it up, and make sure to encrypt your backups if you are backing up to a computer you don't own.

## Assembling Your Crew

### The Indexer
The **indexer** is the tool that will allow you to download **NZB** files. **NZB** files are what contain all the different parts of files that you will need. To get yourself started, you can use **Drunkenslug's**
free plan which gives you a few downloads a day.

### The Usenet Service
The **indexer** is great and all, but you will need somewhere to download the files from. This is where a **Usenet Provider** comes in. These are almost always a payed service but you need them to download files. 

Important note!
While having multiple **Usenet Providers** can be beneficial you **MUST** ensure that they use a different **backbone**. A **backbone** is what the **Usenet Providers** actually get their data from. So if the **backbone** is the same then you are just paying multiple services for the same content.

I recommend this **Usenet**: <a target="_blank" href="https://www.eweka.nl/en/">Eweka</a>

### File Download Utility
While downloading the **NZB** files and having a **Usenet Provider** is great, a utility is needed to download the files from the provider with the NZB file.

I recommend this: <a target="_blank" href="https://sabnzbd.org/">SABnzbd</a> for downloading everything

# Automating EVERYTHING

Use the <a href="https://wiki.servarr.com/" target="_blank">ARR</a> stack, it is really great.

If you have questions, you can ask me but honestly the internet is a great source to learn how to download

# Displaying the Media

## Jellyfin

If you want to use something for free where you have all the features without a pay wall than I would go with Jellyfin, I'm not going to recite the docs so use the internet to find out what you need.

## Plex

While it is free to use, transcoding requires a Plexpass, I recommend buying the lifetime pass during black Friday as it is significantly cheaper.

# Security

While downloads are encrypted, your ISP can still see where to network traffic is going to, if you use something like Eweka you will be given ONE VPN connection to route your data through their servers first so your ISP can't track you. If your firewall is capable you can set it to have the VPN on it and then set which devices or domains will get routed through the VPN and which won't. I am aware that Unifi firewalls support this, you will have to check your own configuration.
