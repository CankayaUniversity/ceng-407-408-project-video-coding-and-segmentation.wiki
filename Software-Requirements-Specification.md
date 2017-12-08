## Table of Contents

<a href="#1-introduction">1. Introduction</a>
<br>   <a href="#11-purpose">1.1. Purpose</a>
<br>   <a href="#12-scope-of-the-project">1.2. Scope of the Project</a>
<br>   <a href="#13-glossary">1.3. Glossary</a>
<br>   <a href="#14-references">1.4. References</a>
<br>   <a href="#15-overview-of-the-document">1.5. Overview of the Document</a>
<br><a href="#2-overall-description">2. Overall Description</a>
<br>   <a href="#21-product-perspective">2.1. Product Perspective</a>
<br>    <a href="#211-development-metholodgy">2.1.1. Development Metholodgy</a>
<br>   <a href="#22-user-characteristics">2.2. User Characteristics</a>
<br>   <a href="#3-requirements-specification">3. Requirements Specification</a>
<br>   <a href="#31-introduction">3.1. External Interface Requirements</a>
<br>     <a href="#311-user-interfaces">3.1.1. User Interfaces</a>
<br>     <a href="#312-hardware-interfaces">3.1.2. Hardware Interfaces</a>
<br>     <a href="#313-software-interfaces">3.1.3. Software Interfaces</a>
<br>     <a href="#314-communications-interfaces">3.1.4. Communications Interfaces</a>
<br>   <a href="#32-functional-requirements">3.2. Functional Requirements</a>
<br>   <a href="#33-non-functional-requirements">3.3. Non-Functional Requirements</a>
<br>    <a href="#331-time"> 3.3.1. Time</a>
<br>     <a href="#332-image-quality">3.3.2. Image Quality</a>
<br>     <a href="#333-compability-with-h.264-standards">3.3.3. Compatibility with H.264 Standards</a>
<br>     <a href="#334-performance">3.3.4. Performance</a>
<br>     <a href="#335-other-system-requirements">3.3.5.	Other System Requirements</a>

# 1. Introduction
## 1.1. Purpose
The purpose of this document is to give general description about Content Based Video Segmentation. The purpose of Content Based Video Segmentation is to divide a video into segments (shots) wherein the scene or camera position does not change significantly and our project will consider both visual and semantic contents of the frames. This document includes detailed information about requirements, attributes, demands, system constraints, user characteristics, software and hardware requirements, interfaces, project development methodologies and other needed elements of the project. 

## 1.2 Scope of the Project
Nowadays, on the television screens, the tablets and the monitors of the mobile phones can reach 1920x1080p (Full HD) resolution, we see that this resolution sets the today's standards. However, the development in the technology is trying to add new standards and superior possible visuals to technological devices. Thinking that there are 2 million pixels on each frame of each video, and 24 bites that allow each pixel to get 16 million different colors data redundancy must be considered because a great deal of data is tried to be handled. This long video footage and videos that contain many data are made up of multiple scenes. Li and Ngan stated that advanced multimedia applications led to content-related functionalities such as searching and retrieving meaningful objects, detecting, analyzing and understanding the scenes to allow user to access and manipulate the multimedia content with more flexibility [1]. Content based means  that  the  search  will  analyze  the  actual  content  of  the  video. With the development in multimedia computing and available bandwidth, people are in a demand of video retrieval systems. Content selection allows time and space to be reduced during the retrieval process. Video segmentation can be used in many applications. Content based video segmentation allows to summarize a sport event, to skim a video, to mine the patterns of a video. Video surveillance can be done with content based video segmentation where the segmentation result can be used to identify a pattern. Content based video segmentation is also used in videoconferencing, it helps to achieve a better quality by coding the most relevant objects at higher quality. Content Based Video Segmentation project will segment video into meaningful shots which allows the users to watch a specific part of the video they want.

## 1.3 Glossary
<table>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
  <tr>
<td>End User</td>
<td>Person who receives the segmented the video</td>
</tr>
  <tr>
<td>Stakeholders</td>
<td>Any person who has contribution in the project</td>
</tr>
  <tr>
<td>MPEG</td>
<td>Video Coding Standard</td>
</tr>
  <tr>
<td>System</td>
<td>Content Based Video Segmentation</td>
</tr>
  <tr>
<td>H.264</td>
<td>Video Compression Standart</td>
</table>

## 1.4. References
[1] H. Li and K. Ngan, "Automatic video segmentation and tracking for content-based applications", IEEE Communications Magazine, vol. 45, no. 1, pp. 27-33, 2007

## 1.5. Overview of the Document
The second part of the document describes functionalities of the Content Based Video Segmentation. Informal requirements are described and it is a context for technical requirement specification in the Requirement Specification chapter.
<br>Specific requirements chapter mentions the system’s performance, functional, non-functional analysis and attributes of the Content Based Video Segmentation software.

# 2. Overall Description

## 2.1. Product Perspective
Content Based Video Segmentation software aims to divide a video into segments (shots) wherein the scene or camera position does not change significantly and our project will consider both visual and semantic contents of the frames. It also deals with major changes which do not necessarily correspond to the end of a video segment while minor changes in the frames can be handled easily.

### 2.1.1. Development Methodology
For developing the project, we have planned to use Scrum which is an agile software 
development methodology. Agile development methodology minimizes the risk by developing software in short time boxes called iterations. The scope of the next release can be quickly determined in agile development methodology. Scrum is time boxed and each time box, which is called a sprint, has a fixed length and the length of every sprint should be equal to each other. Sprints can last one to two weeks. At the end of each sprint, stakeholders and team members meet to plan next steps. Scrum allows more transparency because project is visible. The accountability of the team is increased. It is easy to accommodate changes and cost savings are increased. In Scrum development methodology, there are specific roles such as product owner, scrum master and a scrum team. Product owner focuses on requirements and prioritize all the work. Scrum master helps the team to make their possible work. Scrum master doesn’t have authority over the team but can organize meetings. Scrum team consists of developers who complete the set of work together. Scrum team has daily stand up meetings to share work intel which takes about 10 to 15 minutes.

## 2.2 User Characteristics

End user is the main actor. He or she decides which video to be segmented.

# 3. REQUIREMENTS SPECIFICATION
## 3.1	External Interface Requirements

### 3.1.1. User interfaces
The user interface will work on Windows.

### 3.1.2. Hardware interfaces
Content Based Video Segmentation will run on desktop.

### 3.1.3. Software interfaces
Codecs are used to obtain perfect quality video encoding. We prefer to use MPEG-2 and H.264. End user can use any kind of media player (such as Windows Media Player and VLC media player) and any operating systems.

### 3.1.4. Communications interfaces
There are no external communications interface requirements.
   
## 3.2 Functional Requirements
// TO DO
## 3.3	Non-Functional Requirements

### 3.3.1. Time
The system can work with real-time broadcasting videos so processing speed is important. System should cause minimum time delay while presented to end user after content based video segmentation in live streaming video. When the software is segmenting the video according to its content, time consumption should be minimum. 

### 3.3.2. Image Quality
Video segmentation in compressed domain must maintain contents and visual quality of the frames. Changing content can cause pixel corruptions. If we use traditional decode-process-encode approach, lossy algorithms will degrade quality in every decode-encode process, so that system works on compressed domain. That is why the system does segmenting on compressed domain to protect image quality.

### 3.3.3. Compatibility with H.264 Standards
Compressed video frames need to be able to adapt to different networks and devices. In addition to this we need to comply with video coding standards such as H.264. 
(I P B frames and bit rates will be determined and explained later)

### 3.3.4. Performance                                                                             
Three general types of scalability supported SNR, spatial and temporal.

### 3.3.5. Other System Requirements
The inputs depend on user’s desire so, given size can be changeable. 
All video input should be MPEG-2, HD 1920x1080, 720p.

# 4. References
