## Table of Contents

<a href="#1-introduction">1. Introduction</a>
<br>   <a href="#11-purpose">1.1. Purpose</a>
<br>   <a href="#12-scope-of-the-project">1.2. Scope of the Project</a>
<br>   <a href="#13-glossary">1.3. Glossary</a>
<br>   <a href="#14-references">1.4. References</a>
<br>   <a href="#15-overview-of-the-document">1.5. Overview of the Document</a>
<br><a href="#2-overall-description">2. Overall Description</a>
<br>   <a href="#21-product-perspective">2.1. Product Perspective</a>
<br>    <a href="#211-development-methodology">2.1.1. Development Methodology</a>
<br>   <a href="#22-user-characteristics">2.2. User Characteristics</a>
<br>   <a href="#3-requirements-specification">3. Requirements Specification</a>
<br>   <a href="#31-external-interface-requirements">3.1. External Interface Requirements</a>
<br>     <a href="#311-user-interfaces">3.1.1. User Interfaces</a>
<br>     <a href="#312-hardware-interfaces">3.1.2. Hardware Interfaces</a>
<br>     <a href="#313-software-interfaces">3.1.3. Software Interfaces</a>
<br>     <a href="#314-communications-interfaces">3.1.4. Communications Interfaces</a>
<br> <a href="#32-functional-requirements">3.2. Functional Requirements</a>
<br> <a href="#321-content-based-video-segmentation-use-case">3.2.1. Content Based Video Segmentation Use Case</a>
<br> <a href="#322-upload-video-use-case">3.2.2. Upload Video Use Case </a>
<br> <a href="#323-choose-time-interval-use-case">3.2.3 Choose Time Interval Use Case </a>
<br> <a href="#324-test-results-use-case">3.2.4 Test Results Use Case </a>
<br> <a href="#325-list-data-set-use-case">3.2.5 List Data Set Use Case </a>
<br>  <a href="#33-non-functional-requirements">3.3. Non-Functional Requirements</a>
<br>   <a href="#331-time"> 3.3.1. Time</a>
<br> <a href="#332-image-quality">3.3.2. Image Quality</a>
<br>   <a href="#333-compatibility-with-h26+-standards"> 3.3.3. Compatibility with H.26+ Standards </a>
<br>  <a href="#334-compatibility-with-mpeg-standards">3.3.4 Compatibility with MPEG standards </a>
<br>  <a href="#335-performance">3.3.5. Performance</a>
<br>  <a href="#4-references"> 4.References </a>
## List of Figures
 Figure 1: Uploading a video 
<br>Figure 2: Choosing time interval
<br>Figure 3: Segmented shots
<br>Figure 4: Test results
<br>Figure 5. Content Based Video Segmentation Use Case
<br>Figure 6: Upload Video Use Case
<br>Figure 7: Choose Time Interval Use Case
<br>Figure 8: Test Results Use Case
<br>Figure 9: List Data Set Use Case 


# 1. Introduction
## 1.1. Purpose
The purpose of this document is to give general description about Content Based Video Segmentation. The purpose of Content Based Video Segmentation is to divide a video into segments (shots) wherein the scene or camera position does not change significantly and our project will consider both visual and semantic contents of the frames. This document includes detailed information about requirements, attributes, demands, system constraints, user characteristics, software and hardware requirements, interfaces, project development methodologies and other needed elements of the project. 

## 1.2 Scope of the Project
Nowadays, on the television screens, the tablets and the monitors of the mobile phones can reach 1920x1080p (Full HD) resolution, we see that this resolution sets the today's standards. However, the development in the technology is trying to add new standards and superior possible visuals to technological devices. Thinking that there are 2 million pixels on each frame of each video, and 24 bites that allow each pixel to get 16 million different colors data redundancy must be considered because a great deal of data is tried to be handled. This long video footage and videos that contain many data are made up of multiple scenes. Short time interval between consecutive frames means that the contents should be very close to each other and only the difference may be encoded and transmitted [1]. Li and Ngan stated that advanced multimedia applications led to content-related functionalities such as searching and retrieving meaningful objects, detecting, analyzing and understanding the scenes to allow user to access and manipulate the multimedia content with more flexibility [2]. Content based means  that  the  search  will  analyze  the  actual  content  of  the  video. With the development in multimedia computing and available bandwidth, people are in a demand of video retrieval systems. Content selection allows time and space to be reduced during the retrieval process. Video segmentation can be used in many applications. Content based video segmentation allows to summarize a sport event, to skim a video, to mine the patterns of a video. Video surveillance can be done with content based video segmentation where the segmentation result can be used to identify a pattern. Content based video segmentation is also used in videoconferencing, it helps to achieve a better quality by coding the most relevant objects at higher quality. Content Based Video Segmentation project will segment video into meaningful shots which allows the users to watch a specific part of the video they want.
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
[1] M. Tolun, R. Choupani, S. Wong "Video Coding and Transcoding: A Review". Retrieved November, 2017 Available: http://www.ce.ewi.tudelft.nl/choupani/
<br>[2] H. Li and K. Ngan, "Automatic video segmentation and tracking for content-based applications", IEEE Communications Magazine, vol. 45, no. 1, pp. 27-33, 2007.

## 1.5. Overview of the Document
The second part of the document describes functionalities of the Content Based Video Segmentation. Informal requirements are described and it is a context for technical requirement specification in the Requirement Specification chapter.
<br>Specific requirements chapter mentions the system’s performance, functional, non-functional analysis and attributes of the Content Based Video Segmentation software.

# 2. Overall Description

## 2.1. Product Perspective
Content Based Video Segmentation software aims to divide a video into segments (shots) wherein the scene or camera position does not change significantly and our project will consider both visual and semantic contents of the frames. It also deals with major changes which do not necessarily correspond to the end of a video segment while minor changes in the frames can be handled easily. Our project aims to divide the video into meaningful shots in real time and automatically.

### 2.1.1. Development Methodology
For developing the project, we have planned to use Scrum which is an agile software development methodology. Agile development methodology minimizes the risk by developing software in short time boxes called iterations. The scope of the next release can be quickly determined in agile development methodology. Scrum is time boxed and each time box, which is called a sprint, has a fixed length and the length of every sprint should be equal to each other. Sprints can last one to two weeks. At the end of each sprint, stakeholders and team members meet to plan next steps. Scrum teams should try to become a feature team, able to produce a workable product to deliver to customer after each sprint [1]. Scrum allows more transparency because project is visible. The accountability of the team is increased. It is easy to accommodate changes and cost savings are increased. In Scrum development methodology, there are specific roles such as product owner, scrum master and a scrum team. Product owner focuses on requirements and prioritize all the work. Scrum master helps the team to make their possible work. Scrum master doesn’t have authority over the team but can organize meetings. Scrum team consists of developers who complete the set of work together. Scrum team has daily stand up meetings to share work intel which takes about 10 to 15 minutes. End user is the main actor. End user decides which video to be segmented, choose the duration of the video which will be segmented (interval of the video time), test the results of different segmentation methods and list the data set.

## 2.2 User Characteristics

End user is the main actor. End user decides which video to be segmented, choose the duration of the video which will be segmented (interval of the video time), test the results of different segmentation methods and list the data set.

# 3. REQUIREMENTS SPECIFICATION
## 3.1	External Interface Requirements

### 3.1.1. User interfaces
The user interface will work on Windows.

 ![Figure 1: Uploading a Video](http://www.imgim.com/9734inciv9490396.png)
<br>_Figure 1: Uploading a Video_

![Figure 2: Choosing time interval](http://www.imgim.com/6077incir9755815.png) 
<br>_Figure 2: Choosing time interval_

![Figure 3: Segmented shots](http://www.imgim.com/9787incis1850182.png)
<br>_Figure 3: Segmented shots_

 ![Figure 4: Test results](http://www.imgim.com/5914inciy5943840.png)

<br>_Figure 4: Test results_

### 3.1.2. Hardware interfaces
Content Based Video Segmentation will run on desktop and all operating systems.

### 3.1.3. Software interfaces
Codecs are used to obtain perfect quality video encoding. We prefer to use MPEG-1, MPEG-2 H.263 and H.264. End user can use any kind of media player (such as Windows Media Player and VLC media player) and any operating systems.

### 3.1.4. Communications interfaces
There are no external communications interface requirements.
   
## 3.2 Functional Requirements

### 3.2.1. Content Based Video Segmentation Use Case

 ![Figure 5. Content Based Video Segmentation Use Case](http://www.imgim.com/8366incil9990258.jpg)
<br>_Figure 5. Content Based Video Segmentation Use Case_
<br>In Figure 5 it is shown that end user can upload a video, choose shot length, segment video, test results, and list data sets. 

### 3.2.2. Upload Video Use Case
<b>Use Case:</b>
<br>• Upload Video
<br><b>Diagram:</b>
 <br>![Figure 6. Upload Video Use Case](http://www.imgim.com/8337incie1317329.jpg)
<br>Figure 6. Upload Video Use Case<br>
<br><b>Brief Description:</b>
In Upload Video Use Case diagram (Figure 6) explains one of the basic operations end user can do. End user can upload any video he or she wishes to the desktop application.<br>
<br><b>Initial Step by Step Description: </b>
1. End user shall upload any video to start segmentation process.

 ###  3.2.3. Choose Time Interval Use Case<br>
<b>Use Case:</b>
<br>• Choose Time Interval Use Case

<b>Diagram:</b>
 <br>![Choose Time Interval Use Case](http://www.imgim.com/2911incie1306059.jpg)
<br>_Figure 7: Choose Time Interval Use Case_

<br><b>Brief Description:</b>
<br>In Choose Time Interval diagram (Figure 7) explains one of the basic operations end user can do. End user can choose time interval..<br>
<br>  <b>Initial Step by Step Description: </b> 
<br>1. User shall choose time interval in order to indicate the start and end time of the video to be content based segmented.

### 3.2.4 Test Results Use Case

<br> <b>Use Case:</b>
<br>•Test Results

<b>Diagram:</b>
<br> ![Figure 8: Test Results Use Case](http://www.imgim.com/uc4.png)
<br>Figure 8: Test Results Use Case<br>
<br><b>Brief Description:</b>
<br>In Test Results Use Case diagram (Figure 8) explains one of the basic operations end user can do. End user can test results and compare with other segmentation methods.

<br><b>Initial Step by Step Description: </b>
<br>1. End user shall test the result of the algorithms by comparing the results to temporal video segmentation based on DCT coefficients, based on DC terms, based on DC terms and MB coding mode, based on DCT coefficients, MB Coding Mode and MVs, based on MB coding mode and MVs, MB coding mode and bit rate information. End user shall determine the best algorithm by testing results.

### 3.2.5 List Data Set Use Case
<br><b>Use Case:</b>
<br>•	List Data

<b>Diagram:</b>
 <br>![Figure 9: List Data Set Use Case](http://www.imgim.com/uc5.png)
<br>Figure 9: List Data Set Use Case<br>
<br><b>Brief Description:</b>
<br>In List Data Set Use Case diagram (Figure 9) explains one of the basic operations end user can do. End user can list data set and choose on of them and use it in different methods to compare.<br>
<br><b>Initial Step by Step Description: </b>
<br>1.End user shall list the data set, shall choose on of the data and shall compare with the other methods to compare and shall check the accuracy of the result.


## 3.3 Non-Functional Requirements
### 3.3.1 Time
The system can work with real-time broadcasting videos so processing speed is important. System should cause minimum time delay while presented to end user after content based video segmentation in live streaming video. When the software is segmenting the video according to its content, time consumption should be minimum. 

### 3.3.2 Image Quality

Video segmentation in compressed domain must maintain contents and visual quality of the frames. Changing content can cause pixel corruptions. If we use traditional decode-process-encode approach, lossy algorithms will degrade quality in every decode process, so that system works on compressed domain. That is why the system does segmenting on compressed domain to protect image quality.


### 3.3.3 Compatibility with H.26+ Standards

Compressed video frames need to be able to adapt to different networks and devices. In addition to this we need to comply with video coding standards such as H.263 and H.264. H.264 brought flexibility to the application, efficiency to coding and robustness to changes [2]. 

### 3.3.4 Compatibility with MPEG standards
For broadcasting videos, MPEG 2 and MPEG-4 are widely used for networks with low bit rates. MPEG provides better video quality and higher resolution. Moreover, MPEG-2 and MPEG-4 standards possess more complex decoding algorithms. MPEG-4 supports video compression in lower bandwidth consuming applications [3].
### 3.3.5 Performance

The performance will be determined according to the number of shots.

## 4. References
[1] M. James, "An Empirical Framework For Learning (Not a Methodology)", Scrummethodology.com, 2017. [Online]. Available: http://scrummethodology.com/. [Accessed: 10- Dec- 2017].
<br>[2] O. Nemþiü, M. Vranješ and S. Drlje, "Comparison of H.264/AVC and MPEG-4 Part 2 Coded Video", in 49th International Symposium ELMAR-2007, Zadar, Croatia, 2017.
<br>[3] T.Sheela, T.Muthumanickam A. Nagappan” A LFSR based Binary Numeral System Using CMOS VLSI” International Journal of VLSI and Embedded Systems, ISSN:2249–6556,Vol 05,Article 12210;January2014
