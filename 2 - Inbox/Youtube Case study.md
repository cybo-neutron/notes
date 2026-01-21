---
noteID: 23631e00-71e7-4a55-b58b-9590857478be
---
#backend #systemdesign

## My understanding
### Problem statemenent
What is youtube ?
Online platform with the following goals
- main goal: 
	- upload videos
	- watch videos
	- stream videos
- secondary goal -> 
	- Like videos
	- comment on videos
	- Share videos



### Building blocks of Youtube
**What according to me will be the building blocks of the system?**
- **My Answer**
	- **Storage system : Its obvious that we will be needing to store the videos so that it can be viewed later.**
		- **Storage should be reliable**
		- **It should be easily scalable**
		- **Replication of the videos in different nodes. In case of failure it can retrieved easily from other nodes**
	- **Streaming/Queuing system**
		- **Upload videos in the background**
		- **Processing the videos to break it into multiple parts and store different qualities of the video**
		- **Processing the videos to check for copyright content**
- **Correct answer to this question**
	- **The 3 building block for youtube like system**
		- **Database : store metadata related to video, thumbnails, comments, likes, user information etc.**
		- **Blob storage : Storing the real content of video**
		- **CDN : Efficiently delivering content to end-users, thereby reducing delay and reducing load on end-servers.**

## Calculations
```md
----- Computing --------
Visitors -> 500 million -> 500,000,000 = 5*10^8
Avg watch time -> 30 mins/user
Total watch time -> 5*(10^8)*30 mins
Requests per minute -> 15*10^9 / 24*60 

----- Storage ----------
Watchers : uploaders = 1000 : 1
1 video = 1GB 
Uploaders count = 5*10^5
Total upload size during day = 5*10^5 GB


```

## Requirements
**Functional requirements**
- Users should be able to upload videos
- User should be able to watch videos
- user should be live-stream their videos (may be we can consider this to be out of our scope for this case study)
- User should be able to like/dislike someone's video
- User should be able to comment on someone's videos
- User should be able to share videos
- Search for videos 
- Create playlist / Save videos to view it later
- 
**Non functional requirements**
- Availability : The service should be available
- Reliable : Uploaded video should not be lost or damaged. 
- Latency : There should not be much buffering while watching videos\


## Design
