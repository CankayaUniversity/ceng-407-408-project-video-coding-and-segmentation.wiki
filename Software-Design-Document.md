## Table of Contents
<a href="#1-introduction">1. INTRODUCTION
<br><a href="#11-purpose">1.1 Purpose
<br><a href="#12-scope">1.2 Scope
<br><a href="#13-glossary">1.3 Glossary
<br><a href="#14-overview-of-document">1.4 Overview of Document
<br><a href="#15-motivation">1.5 Motivation	
<br><a href="#2-architecture-design">2. ARCHITECTURE DESIGN
<br><a href="#21-content-based-video-segmentation-design-approach">2.1 Content Based Video Segmentation Design Approach	
<br><a href="#22-architecture-design-of-simulation">2.2 Architecture Design of Simulation	
<br><a href="#23-activity-diagram">2.3 Activity Diagram	
<br><a href="#3-use-case-realizations">3. USE CASE REALIZATIONS	
<br><a href="#31-brief-description-of-figure-2">3.1 Brief Description of Figure 2	
<br><a href="#311-upload-video">3.1.1 Upload Video	
<br><a href="#312-choose-time-interval">3.1.2 Choose Time Interval	
<br><a href="#313-segment-video">3.1.3 Segment Video
<br><a href="#314-test-results">3.1.4 Test Results
<br><a href="#315-list-data-set">3.1.5 List Data Set	
<br><a href="#4-user-interface-design">4. USER INTERFACE DESIGN	
<br><a href="#5-references">5. REFERENCES	

## List of Figures
Figure 1 Activity Diagram of Content Based Video Segmentation 
<br>Figure 2: Functional Decomposition Diagram of Content Based Video Segmentation
<br>Figure 3: Temporal Video Segmentation based on DC Terms and MB coding mode
<br>Figure 4: Uploading a video
<br>Figure 5: Choosing time interval
<br>Figure 6: Segmented shots 
<br>Figure 7: Test results
# 1. INTRODUCTION
## 1.1 Purpose

The purpose of this Software Design Document is providing the details of project titled as “Content Based Video Segmentation”.

The purpose of Content Based Video Segmentation is to divide a video into segments (shots) automatically wherein the scene or camera position does not change significantly and our project will consider both visual and semantic contents of the frames.  Short time interval between consecutive frames means that the contents should be very close to each other and only the difference may be encoded and transmitted [1]. Video segmentation can be used in many applications. Content selection allows time and space to be reduced during the retrieval process. Content based video segmentation allows to summarize a sport event, to skim a video, to mine the patterns of a video. Video surveillance can be done with content based video segmentation where the segmentation result can be used to identify a pattern. Content based video segmentation is also used in videoconferencing, it helps to achieve a better quality by coding the most relevant objects at higher quality. Content Based Video Segmentation project will segment video into meaningful shots which allows the users to watch a specific part of the video they want.

In order to provide a better comprehension, this Software Design Document includes various diagrams such as activity diagram and block diagram.

 ## 1.2	Scope

This document contains a complete description of the design of Content Based Video Segmentation.

MATLAB is a high-performance language for technical computing. MATLAB stands for matrix laboratory. It integrates computation, visualization, and programming in an easy-to-use environment where problems and solutions are expressed in familiar mathematical notation [2]. MATLAB can be used to develop algorithms, modeling, prototyping, scientific and engineering graphics, application development, graphical user interface building, data analysis, visualization and computation. MATLAB provides integration of other programming languages. MATLAB can be called with C/C++, Java, Fortran and Phyton languages.
Coding part of the project is will be written with C language. C has ready access to the hardware when needed, the compiler is portable, the library is standard and applications can be optimized by hand-coding procedures. The reasons why we have chosen C as our programming language are all the members of the group have knowledge of C programming language and C is one of the programming languages which can be used in MATLAB. C/C++ code can be converted into MATLAB algorithms by using MATLAB Coder [3]. 

End user shall navigate through graphical user interface. End user shall upload a video, choose time interval and the video will be content based segmented during the time interval which end user specified.   Motion estimation and motion compensation will be performed. Cut scene detection will be performed. If the difference between consecutive frames are more than the rest of the frames, shots will be segmented.  The user shall test result with other segmentation methods and shall list data to check accuracy of the results. Temporal video segmentation will be performed based on DCT coefficients, based on DC terms, based on DC terms and MB coding mode, based on DCT coefficients, MB Coding Mode and MVs, based on MB coding mode and MVs, MB coding mode and bit rate information MPEG-2 will be used as the video  codec. MPEG-2 is preferred because MPEG-2 brought flexibility to the application, efficiency to coding and robustness to changes [4].

## 1.3 Glossary

Term	Definition
Block Diagram	The type of schema which the components in the system are displayed in blocks.
SDD	Software Design Document.
End User	Person who receives the segmented the video.
DCT	Discrete Cosine Transform
MB	Macro Block
MV	Motion Vector
MPEG	Video Coding Standard
 <table>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
  <tr>
<td>Block Diagram</td>
<td>The type of schema which the components in the system are displayed in blocks.</td>
</tr>
  <tr>
<td>SDD</td>
<td>Software Design Document.</td>
</tr>
  <tr>
<td>End User</td>
<td>Person who receives the segmented the video.</td>
</tr>
  <tr>
<td>DCT</td>
<td>Discrete Cosine Transform</td>
</tr>
  <tr>
<td>MB</td>
<td>Macro Block</td>
</tr>
<tr>
<td>MV</td>
<td>Motion Vector</td>
</tr>
<tr>
<td>MPEG-2</td>
<td>Video Coding Standard</td>
</tr>
</table>

##  1.4	Overview of Document

The remaining chapters and their contents are listed below.

Section 2 is the Architectural Design which describes the project development phase. Also it contains architecture design of the Content Based Video Segmentation which describes actors, exceptions, basic sequences, priorities, pre-conditions and post conditions. Additionally, this section includes activity diagram of the project.

Section 3 is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.

## 1.5 Motivation

We are a group of senior students in computer engineering department who are interested in multimedia computing. As a group, we have taken the course of introduction to multimedia computing for a better understanding in multimedia field. We aimed to use the knowledge we obtained from the introduction to multimedia computing in this project. We have chosen MATLAB productive software environment which all of the members of the group are already familiar to develop our project because many mathematical instruments are needed for our project and we want to see the first results very fast. 
# 2. ARCHITECTURE DESIGN

## 2.1 Content Based Video Segmentation Design Approach
For developing the project, we have planned to use Scrum which is an agile software development methodology. Agile development methodology minimizes the risk by developing software in short time boxes called iterations. The scope of the next release can be quickly determined in agile development methodology. Scrum is time boxed and each time box, which is called a sprint, has a fixed length and the length of every sprint should be equal to each other. Sprints can last one to two weeks. At the end of each sprint, stakeholders and team members meet to plan next steps. Scrum teams should try to become a feature team, able to produce a workable product to deliver to customer after each sprint [5]. Scrum allows more transparency because project is visible. The accountability of the team is increased. It is easy to accommodate changes and cost savings are increased. In Scrum development methodology, there are specific roles such as product owner, scrum master and a scrum team. Product owner focuses on requirements and prioritize all the work. Scrum master helps the team to make their possible work. Scrum master doesn’t have authority over the team but can organize meetings. Scrum team consists of developers who complete the set of work together. Scrum team has daily stand up meetings to share work intel which takes about 10 to 15 minutes. By taking into consideration of these facts, Scrum is the most suitable methodology for the project.

## 2.2 Architecture Design of Simulation

### 2.2.1 Upload Video
Summary: This system is used by end user. End user can upload can any video according to his or her choice by clicking upload video button.

Actor: End User

Precondition: End user must run the program.

Basic Sequence:
1.	User shall open the program.
2.	User shall click the “Upload Video” button.
3.	User can choose any video from his/her documents to upload.

Exception: None

Post Conditions: None

Priority: Low

### 2.2.2 Choose Time Interval

Summary: End user can choose the time interval of the video he/she uploaded to the system to be content based segmented.

Actor: End User

Precondition: End user must upload a video.
 
Basic Sequence:
1.	End user can choose the time interval.
2.	End user can state the start and end time of the video which he/she wants to be segmented.
3.	End user can choose the whole video if he/she doesn’t want to state a time interval.
4.	End user can click “Segment Video” button to start the segmentation process.

Exception: None

Post Conditions: None

Priority: High

### 2.2.3 Test Results

Summary: End user can compare the results of different segmentation methods by clicking “Test Results” button.

Actor: End User

Precondition: End user must upload a video and choose the time interval to be segmented and must click to “Segment Video” button.

Basic Sequence:
1.	End user can view the shots which are automatically content based segmented.
2.	End user can click “Test Results” button to view the results of other segmentation methods.
3.	End user can view temporal video segmentation based on DCT coefficients, based on DC terms, based on DC terms and MB coding mode, based on DCT coefficients, MB Coding Mode and MVs, based on MB coding mode and MVs, MB coding mode and bit rate information.
4.	End user can determine the best algorithm by comparing the results.

Exception: None.

Post Conditions: None.

Priority: Medium.

 
### 2.2.4 List Data Set

Summary: End user can list data set, choose one of them and use it in different methods to compare by clicking “List Data Set” button.

Actor: End User

Precondition: User must click “Segment Video” button.

Basic Sequence:
1.	End user can list data set.
2.	End user can choose data set.
3.	End user can use the data set to compare the results with other segmentation methods.
4.	End user can check the accuracy of the results.

Exception: None.

Post Conditions: None.

Priority: Medium.
 
## 2.3 Activity Diagram

![](http://www.imgim.com/2922incig1701165.jpg)
<br>_Figure 1: Activity Diagram of Content Based Video Segmentation_
<br>Figure 1 shows how the Content Based Video Segmentation works as an activity diagram. The end user uploads the video which he/she wants to segment. End user decides the time interval which he/she wants the video to be content based segmented. Motion compensation and motion estimation are performed. Scene cut detection is performed. Temporal segmentation is performed. If the user wants to test the result with other segmentation methods, the results from other segmentation methods will be shown to user. If the user wants to use the data list to check accuracy, the results of data list will be shown to user.
 
# 3. USE CASE REALIZATIONS

Content Based Video Segmentation Project

![](http://www.imgim.com/5104incil5507345.jpg)
<br>_Figure 2: Functional Decomposition Diagram of Content Based Video Segmentation_
## 3.1 Brief Description of Figure 2

Functions of Content Based Video Segmentation are shown in figure 2. All designed systems of the project are displayed in the block diagram in the figure. There are five main components of the system which have their own sub-systems. 

### 3.1.1 Upload Video
 Upload video is responsible for the user to upload a video in order to segment the video. It has two sub-systems which are select video and upload video. User can select and upload a video of his/her choice.
	 
### 3.1.2 Choose Time Interval

Choose Time Interval is responsible for the user to choose time interval in order to indicate the start and end time of the video to be content based segmented.

### 3.1.3 Segment Video

Segment Video is responsible for segmenting the video. Temporal video segmentation based on DC Terms and MB coding mode method is used. In this method, only DC components for P frames are reconstructed. Gradual transitions are detected by calculating the variance of the DC term sequence for I and P frames and by looking for parabolic shapes in this curve. Cuts are detected by the computation of the following three ratios:
Rf  =  forward/backward ,  Rp =  intra/forward,  Rb =  backward/forward

where, intra, forward and backward are the number of MBs in the current frame. If there is a cut on P frame, the encoder can’t use MBs from previous frame for motion compensations and MBs is be coded intra. If there is a cut on B frame, encoding will be backward. 

 ![](http://www.imgim.com/3346incit6803217.jpg)

<br>Figure 3: Temporal Video Segmentation based on DC Terms and MB coding mode

### 3.1.4 Test Results

End user shall test the result of the algorithms by comparing the results to temporal video segmentation based on DCT coefficients, based on DC terms, based on DC terms and MB coding mode, based on DCT coefficients, MB Coding Mode and MVs, based on MB coding mode and MVs, MB coding mode and bit rate information. End user shall determine the best algorithm by testing results.

### 3.1.5 List Data Set

End user shall list the data set, shall choose on of the data and shall compare with the other methods to compare and shall check the accuracy of the result.


# 4 USER INTERFACE DESIGN
![](http://www.imgim.com/6905incig4810601.png)
<br>_Figure 4: Uploading a video_
<br>![](http://www.imgim.com/2385incix7928816.png)
<br>_Figure 5: Choosing time interval_
<br>![](http://www.imgim.com/4115inciu3488346.png)
<br>_Figure 6: Segmented shots_
<br>![](http://www.imgim.com/2641inciq5565564.png)
<br>_Figure 7: Test Results_

# 5. REFERENCES
[1]M. Tolun, R. Choupani, S. Wong "Video Coding and Transcoding: A Review". Retrieved November, 2017 Available: http://www.ce.ewi.tudelft.nl/choupani/
<br>[2]"MATLAB - MathWorks", Mathworks.com, 2017. [Online]. Available: https://www.mathworks.com/products/matlab.html. [Accessed: 24- Dec- 2017].
<br>[3]"MATLAB Coder", Mathworks.com, 2017. [Online]. Available: https://www.mathworks.com/products/matlab-coder.html. [Accessed: 24- Dec- 2017].
<br>[4]O. Nemþiü, M. Vranješ and S. Drlje, "Comparison of H.264/AVC and MPEG-4 Part 2 Coded Video", in 49th International Symposium ELMAR-2007, Zadar, Croatia, 2017.
<br>[5]M. James, "An Empirical Framework For Learning (Not a Methodology)", Scrummethodology.com, 2017. [Online]. Available: http://scrummethodology.com/. [Accessed: 10- Dec- 2017].





