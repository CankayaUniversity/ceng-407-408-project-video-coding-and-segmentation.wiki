# Table of Contents
<a href="#1-introduction">1. INTRODUCTION
<br><a href="#11-version-control">1.1 Version Control
<br><a href="#12-overview">1.2 Overview
<br><a href="#13-scope">1.3 Scope
<br><a href="#14-terminology">1.4 Terminology
<br><a href="#2-features-to-be-tested">2. FEATURES TO BE TESTED
<br><a href="#21-video-comparison-after-processing-vcap">2.1 Video Comparison After Processing (VCAP)
<br><a href="#22-upload-video-uv">2.2 Upload Video (UV)
<br><a href="#23-segment-video-sv">2.3 Segment Video (SV)
<br><a href="#24-content-protection-cp">2.4 Content Protection (CP)
<br><a href="#25-choose-time-interval-cti">2.5 Choose Time Interval (CTI)
<br><a href="#3-features-not-to-be-tested">3. FEATURES NOT TO BE TESTED
<br><a href="#4-item-pass/fail-criteria">4. ITEM PASS/FAIL CRITERIA
<br><a href="#41-exit-criteria">4.1 Exit Criteria
<br><a href="#5-references">5. REFERENCES
<br><a href="#6-test-design-specifications">6. TEST DESIGN SPECIFICATIONS
<br><a href="#61-video-comparison-after-processing-vcap">6.1 Video Comparison After Processing (VCAP)</a>
<br><a href="#611-test-cases">6.1.1 Test Cases</a>
<br><a href="#62-upload-video-uv">6.2 Upload Video (UV)</a>
<br><a href="#621-test-cases">6.2.1 Test Cases</a>
<br><a href="#63-segment-video-sv">6.3 Segment Video (SV)</a>
<br><a href="#631-test-cases">6.3.1 Test Cases</a>
<br><a href="#64-content-protection-cp">6.4 Content Protection (CP)</a>
<br><a href="#641-test-cases">6.4.1 Test Cases</a>
<br><a href="#65-choose-time-interval-cti">6.5 Choose Time Interval (CTI)</a>
<br><a href="#651-test-cases">6.5.1 Test Cases</a>
<br><a href="#7-detailed-test-cases">7. Detailed Test Cases</a>
<br><a href="#71-vcap01">7.1 VCAP.01</a>
<br><a href="#72-uv01">7.2 UV.01</a>
<br><a href="#73-sv01">7.3 SV.01</a>
<br><a href="#74-cp01">7.4 CP.01</a>
<br><a href="#75-cti01">7.5 CTI.01</a>

# 1. INTRODUCTION
## 1.1 Version Control

<table>
<tr>
<th>Version No</th>
<th>Description Of Changes</th>
<th>Date</th>
</tr>
  <tr>
<td>1.0</td>
<td>First Version</td>
<td>13 March 2018</td>
</tr>
</table>
   
_Table 1: Versions_

## 1.2 Overview

Content Based Video Segmentation system, obtained file, functions, and requirements will be tested in this report. Content Based Video Segmentation should provide MPEG2 standards. The main importance is content protection and to divide the video into meaningful shots automatically. Content Based Video Segmentation project’s major constraints are dividing a video into shots, protecting the resolution quality and content protection.

## 1.3 	Scope

This document contains test cases of Content Based Video Segmentation, PSNR algorithms and bit rate comparisons and obtained results.

## 1.4 Terminology

<table>
<tr>
<th>Acronym</th>
<th>Definition</th>
</tr>
  <tr>
<td>MPEG2</td>
<td>Standard which developed by Moving Pictures Expert Group</td>
</tr>
<tr>
<td>PSNR</td>
<td>Peak signal to noise ratio</td>
</tr>
<tr>
<td>MSE</td>
<td>Mean Square Error</td>
</tr>
<tr>
<td>AVI</td>
<td>Audio Video Interleave</td>
</tr>
</table>

_Table 2: Terminology_

# 2. FEATURES TO BE TESTED

This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.

## 2.1 Video Comparison After Processing (VCAP)

Encode-decode process is applied to the video, which the user uploads to the system, is in AVI format. After encode-decode process, the obtained video is compared to the original video by using PSNR. If the comparison rate of the obtained video and the original video is above 37 that means encode-decode process is done without any problem. At this module, testers will compare the frames which are in the previous state and the frames after applying PSNR algorithm to reach desired resolution and quality. If the validation of PSNR calculation for a given frame sequence is over the expected minimum ratio range, test will be successful. 

## 2.2 	Upload Video (UV) 

When user clicks the “Upload Video” button, there should appear a window to let the user choose a video to segment.

## 2.3 	Segment Video (SV)

After user selects the video to be segmented, the video is encoded-decoded. The type for frames are sequenced as four P frames follow “IPPPP” which indicates an I frame. Intra-Frame coding is applied to I frames; Cb and Cr are down-sampled. Quantization is applied. Inter-Frame coding is applied to P frames; motion estimation and motion compensation is applied to calculate motion vectors. Motion vectors are used to find the most similar region in the macro blocks, when the similarity ratio is decreased to a minimum value, video is segmented into shots. 

## 2.4 	Content Protection (CP)

In validation testing, the compatibility between implementation, feasibility and the other previous reports such as System Requirements Specification, System Design Specification, and Technical report. The relevance of the requirements are tested between implementations.

## 2.5 	Choose Time Interval (CTI)

The user can choose the time interval of the video to be segmented. If the user enters start and end time of the segmentation process, the video will be segmented into shots according to that time interval.
 
# 3. FEATURES NOT TO BE TESTED

In order to reach the qualification of MPEG-2 standard, the video which is uploaded by the user should be applied VLD, Inverse Quantization, Inverse DCT and Motion Compensation in this exact order. Generated information is passed to Segment Video module to create new MPEG-2 compliant frames. In order to segment the video; Motion Estimation, Motion Compensation, DCT, Quantization, and VLC. Since it’s hard to test this process manually, we will acknowledge the fact that if one of these function’s test works as desired, the obtained results will be shown in MATLAB.


# 4. ITEM PASS/FAIL CRITERIA
## 4.1 	Exit Criteria

* 90% of the test cases are executed. 
* 85% of the test cases passed. 
* All High and Medium Priority test cases passed.

# 5. REFERENCES

[1] ContentBasedVideoSegmentation_SRS,March 5,2018
<br>[2] ContentBasedVideoSegmentation_SDD,March 5,2018

# 6. TEST DESIGN SPECIFICATIONS

## 6.1 	Video Comparison After Processing (VCAP)

### 6.1.1 Test Cases
Here list all the related test cases for this feature

<table>
<tr>
<th>TC ID</th>
<th>Requirements</th>
<th>Priority</th>
<th>Scenario Description</th>
</tr>
  <tr>
<td>VCAP.01</td>
<td>3.3.2.1</td>
<td>Medium</td>
<td>Obtained video and the original video is compared by using PSNR algorithm.
</td>
</tr>
</table>

## 6.2 	Upload Video (UV)

### 6.2.1 Test Cases
Here list all the related test cases for this feature

<table>
<tr>
<th>TC ID</th>
<th>Requirements</th>
<th>Priority</th>
<th>Scenario Description</th>
</tr>
  <tr>
<td>UV.01</td>
<td>3.3.2.2</td>
<td>Low</td>
<td>User uploads a video to be segmented.
</td>
</tr>
</table>

## 6.3 	Segment Video (SV)

### 6.3.1 Test Cases
Here list all the related test cases for this feature

<table>
<tr>
<th>TC ID</th>
<th>Requirements</th>
<th>Priority</th>
<th>Scenario Description</th>
</tr>
  <tr>
<td>SV.01</td>
<td>3.3.2.3</td>
<td>High</td>
<td>Video is encoded-decoded, sequenced, converted to YCbCr, down-sampled, quantized, motion estimated, motion compensated, motion vectors are calculated, macroblocks are located.
</td>
</tr>
</table>

## 6.4 	Content Protection (CP)

### 6.4.1 Test Cases
Here list all the related test cases for this feature


<table>
<tr>
<th>TC ID</th>
<th>Requirements</th>
<th>Priority</th>
<th>Scenario Description</th>
</tr>
  <tr>
<td>CP.01</td>
<td>3.3.2.4</td>
<td>Medium</td>
<td>The content of the original and the content of the segmented video are compared to check if they are adding up to eachother.
</td>
</tr>
</table>

## 6.5 	Choose Time Interval (CTI)
### 6.5.1 Test Cases
Here list all the related test cases for this feature

<table>
<tr>
<th>TC ID</th>
<th>Requirements</th>
<th>Priority</th>
<th>Scenario Description</th>
</tr>
  <tr>
<td>CTI.01</td>
<td>3.3.2.5</td>
<td>Low</td>
<td>User chooses to indicate a time interval optionally.
</td>
</tr>
</table>

# 7. Detailed Test Cases
## 7.1 VCAP.01
<table>
<tr>
<th>TC ID</th>
<td>VCAP.01</td>
</tr>
 <tr>
<th>Purpose</th>
<td>Comparing original and optained videos.</td>
</tr>
 <tr>
<th>Requirements</th>
<td>3.3.2.1</td>
</tr>
 <tr>
<tr>
<th>Priority</th>
<td>Medium</td>
</tr>
 <tr>
<th>Estimated Time Needed</th>
<td>5 Minutes</td>
</tr>
<tr><th>Dependency</th><td>Upload Video test cases should pass.</td></tr>
<tr><th>Setup</th><td>A video should be uploaded.</td></tr>
 <tr>
<th>Procedure</th>
<td>[A01] Upload a video in AVI format.
<br>[A02] Encode-decode is applied.
<br>[A03] PSNR algorithm is applied.
<br>[A04] Comparison rate is calculated.
<br>[V01] Observe that the comparison rate is above 37.</td></tr>
<th>Cleanup</th><td>Click "Segment Video".</td>
</table>

## 7.2 UV.01

<table>
<tr><th>TC ID</th><td>UV.01</td></tr>
<tr><th>Purpose</th><td>Uploading a video to be segmented.</td></tr>
<tr><th>Requirements</th><td>3.3.2.2</td></tr>
<tr><th>Priority</th><td>High</td></tr><tr>
<tr><th>Estimated Time Needed</th><td>2 Minutes</td></tr>
<tr><th>Dependency</th><td>User should run the program.</td></tr>
<tr><th>Setup</th><td>User should click the “Upload Video” button.</td></tr> <tr>
<th>Procedure</th>
<td>[A01] Click the “Upload Video” button.
<br>[A02] Path of the video is indicated by the user.
<br>[V01] Observe that the AVI format video is uploaded..</td>
</tr>
<th>Cleanup</th><td>Click "Segment Video".</td>
</table>

## 7.2 	SV.01

<table>
<tr><th>TC ID</th><td>SV.01</td></tr>
<tr><th>Purpose</th><td>Segmenting the video into meaninful shots.</td></tr>
<tr><th>Requirements</th><td>3.3.2.3</td></tr>
<tr><th>Priority</th><td>High</td></tr><tr>
<tr><th>Estimated Time Needed</th><td>5 Minutes</td></tr>
<tr><th>Dependency</th><td>Upload Video test case should pass.</td></tr>
<tr><th>Setup</th><td>User should click “Segment Video” button.</td></tr> <tr>
<th>Procedure</th>
<td>[A01] Click the “Segment Video” button.
<br>[A02] Video is encoded-decoded.
<br>[A03] Video is sequences as “IPPPP” format.
<br>[A04] RGB is converted to YCbCr.
<br>[A05] Down-sampling is applied.
<br>[A06] Quantization is applied.
<br>[A07] Motion estimation and motion compensation is applied.
<br>[A08] Motion vectors are calculated, macroblocks are located. 
<br>[V01] Observe that the AVI format video is uploaded.</td>
</tr>
<th>Cleanup</th><td>Click "Segment Video".</td>
</table>

## 7.4 	CP.01
<table>
<tr><th>TC ID</th><td>CP.01</td></tr>
<tr><th>Purpose</th><td>Protecting content of the video.</td></tr>
<tr><th>Requirements</th><td>3.3.2.4</td></tr>
<tr><th>Priority</th><td>Medium</td></tr><tr>
<tr><th>Estimated Time Needed</th><td>3 Minutes</td></tr>
<tr><th>Dependency</th><td>Segment Video and Upload Video test case should pass.</td></tr>
<tr><th>Setup</th><td>Segment Video test case should pass.</td></tr> <tr>
<th>Procedure</th>
<td>[A01] Click the “Segment Video” button.
<br>[A02] Video is encoded-decoded.
<br>[A03] Video is sequences as “IPPPP” format.
<br>[A04] RGB is converted to YCbCr.
<br>[A05] Down-sampling is applied.
<br>[A06] Quantization is applied.
<br>[A07] Motion estimation and motion compensation is applied.
<br>[A08] Motion vectors are calculated, macroblocks are located. 
<br>[V01] Observe the content of the video is protected.</td></tr>
<th>Cleanup</th><td>Click "Exit".</td>
</table>

## 7.5 	CTI.01
<table>
<tr><th>TC ID</th><td>CTI.01</td></tr>
<tr><th>Purpose</th><td>Indicating a time interval for the user.</td></tr>
<tr><th>Requirements</th><td>3.3.2.5</td></tr>
<tr><th>Priority</th><td>Low</td></tr><tr>
<tr><th>Estimated Time Needed</th><td>2 Minutes</td></tr>
<tr><th>Dependency</th><td>Upload Video test case should pass.</td></tr>
<tr><th>Setup</th><td>User should click “Choose Time Interval” button.</td></tr> <tr>
<th>Procedure</th><td>[A01] Click the “Choose Time Interval” button.
<br>[A02] Enter start time.
<br>[A03] Enter end time.
<br>[V01] Observe that the time interval is indicated.</td></tr>
<th>Cleanup</th><td>Click "Segment Video".</td>
</table>