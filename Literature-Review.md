# Content-Based Video Segmentation
<br>Berk Can ÖZÜTEMİZ, Ece NALÇACI, Veli Engin Öztürk</br>
<br>Department of Computer Engineering, Çankaya University,Turkey</br> <br>berkcanozutemiz@gmail.com,eceenalcaci@yahoo.com,engnoztrkk@gmail.com</br>

## Abstract
A video is a sequence of images named frames. Our project aims to divide a video into segments (shots) wherein the scene or camera position does not change significantly and our project will consider both visual and semantic contents of the frames. The frames are shot in a very short time interval from each other. Therefore, the consecutive frames are very similar in content. However, with changes in scene, story, etc. the frame contents may change very quickly. For instance, a video may start with an indoor scene, and then it may switch to some outdoor scene. The first step in video indexing is video segmentation into shots where each shot is manually or automatically labeled. These labels are later used for retrieving the videos or video segments which are looked for in a query. This literature review provides information about data redundancy, which is needed to video coding, in image and video files that makes compression feasible. Moreover we also aim to review current coding standards. Multimedia Computing gained traction over the last two decades which makes it fairly new. While we mention that Multimedia Computing is new, it is highly complex because it investigates human visual system, networks and devices at the same time. Our challenge is to learn current coding standards, dealing with major changes which do not necessarily correspond to the end of a video segment while minor changes in the frames can be handled easily.

## 1 Introduction
With the advancement in technology, multimedia is being widely used. Multimedia is the field concerned with the computer-controlled integration of text, graphics, drawings, still and moving images (Video), animation, audio, and any other media where every type of information can be represented, stored, transmitted and processed digitally. Multimedia Computing focuses on processing the data being created by the millions of people all around the world. Even with the current advancements in technology, Multimedia Computing is becoming more important every day because of the rapid growth of data. Most of the multimedia data such as videos, stored in compressed form. Video compression is that a video may be considered as a stream of frames taken consecutively at very short intervals and is viewed and understood by some end user(s) [1]. Many  video  codec  (compression /decompression) industry  standards and so many proprietary algorithms are  available  to make it practical to store and transmit video in digital form [2]. Due to the growth in multimedia information, an effective video indexing and video retrieval is necessary. Video segmentation is a way of dividing a video into meaningful segments. This can be achieved when effective video segmentation tools and algorithms are available. MPEG-compressed videos are mostly used by researchers for video segmentation. Shot boundary detection, color histogram characteristics, DC-images, motion vector and motion compensation, threshold-based detector, etc. are mostly used for video segmentation [3]. Our aim is to implement a software which can segment a video based on its content after learning why and how the data is compressed, how a video file is compressed, how a video is segmented into shots and what are the latest approaches for content-based video segmentation. 

## 2 Video Coding

Moreover than a century, humankind always wanted to transmit visual images to a remote location. According to its definition [4], video is an electronic medium for the recording, copying, playback, broadcasting, and display of moving visual media. Digital videos are stored in a large amount of space or bandwidth, which makes them hard to distribute. Video coding is the process of compressing and decompressing videos. Video compression is used in moving digital images. According to Mrak et al. [5], distribution of high-resolution video content to a large number of users requires transmission of extremely large amounts of data. Video codecs has made it possible to reduce the size of content so that it can be stored and transmitted by compressing and decompressing digital videos. Video compression techniques generally require a transform process. A high quality video can not be visualized with many details in a low quality displaying device. Discrete Cosine Transform (DCT) and Discrete Wavelet Transform (DWT) are used to separate important data from less important data [6]. Ahmet et al. [7] introduced block-based discrete cosine transform (DCT) in 1974. Sikora emphasizes that DCT approach, which has been standardized with H.263, MPEG-1/2/4 and H.264 have further improved compression efficiency because of more complex decoders and encoders [8]. In most standards coding schemes, i.e., lossy JPEG, each 8x8 block of coefficients is quantized and coded into variables or fixed length binary code words [9]. DCT is used because of its high decorrelation performance and there are many fast DCT algorithms that is used for implementations. However, DCT coding will bring block-artefact distortion problems in low bit rates. Research has been made to make video compression algorithms more efficient, flexible and more robust against bit and packet errors. Most of the research focuses on recognition of meaningful semantic information in images for advanced motion prediction so the video coding research has moved from DCT to DWT. DWT coding provides improved coding compared to DCT. Shi and Sun proved that DWT enables in combination with embedded quantizers alongside with excellent compression efficiency so-called fine-granularity embedded coding functionalities fully integrated into the coder [10]. DWT is usually implemented in JPEG 2000 and MPEG-4 as a frame-based approach applied to entire images [11] and DWT enables block partitions [10]. DWT helps achieving high coding efficiency and quality scalability. However, DWT has not successfully been applied to video coding due to several difficulties [10] such as mismatches between block sizes reduce the inter-frame coding efficiency. We aim to use DWT in our project because according to Aziz and Dolly [12], DWT avoids blocking artifact, DWT allows good localization both in time and spatial frequency domain, DWT has inherent scaling and has better identification of which data is more relevant to human perception, which enables higher compression ratio, DWT has higher flexibility because wavelength function can be chosen freely.

## 3 Data Redundancy

If some parts of data are stored repeatedly, or can be derived from other parts, the data is said to be redundant. Even with the advancements in technology streaming video with adaptive quality is still not perfect. Videos include consequent frames (images). At least 16 frames per second are needed for a smooth video and generally, 30-35 frames per second are used in high quality videos. One frame of a high quality video can have 3112 rows and 4096 columns and each color pixel needs 24 bits. Considering, 30 frames are stored for 1 second video, that 1 second video takes more than 1 Gbytes which is more than the capacity of the CD. Storing and transmitting un-compressed video over the Internet (video on demand) is almost impossible. This is why data compression is needed. There are two approaches to video compression; Intra frame compression, which considers each frame of a video as a still image, and Inter-frame compression, which uses temporal redundancy predictions.

## 3.1 Intra-Frame Compression
Intra-frame compression is used to compress a still picture. There is only one frame and the data within that frame is analyzed for compression. If the individual frames are saved as separate files, they are called image sequences. An intra-frame codec is bunched as one file. There are redundancy types available in still images which are visual, spatial and stochastic redundancy. Visual redundancy helps to store less color information for each pixel because human’s visual system is more sensitive to brightness than color. Spatial redundancy is used to reduce the stored data size because the pixels that are near to each other have similar colors. Stochastic redundancy is used to store less bits when a pixel color is used more than other colors. 

## 3.2 Inter-Frame Compression
Inter-frame coding is the process of video compression using motion estimation. An image is two-dimensional. It has rows and columns of pixels. An intra-frame codec compresses two-dimensionally. An inter-frame codec compresses three-dimensionally. Inter-frame compression uses temporal redundancy predictions. The frames of a video are very similar if the time interval between them is short. Given the nature of any video sequence, the numerical values of the luminance/brightness and chrominance/color of all the pixels in a given frame is either exactly similar or at least near similar to those values in the previous frames. The objects in the first frame are slightly moved to a new place. Estimating the motion before comparing is the solution to the object displacement. Assuming a continuous video has 30 frames per second, time travel between two neighboring frame is approximately 33.3 milliseconds and similarity between them is so strong. By taking advantages of similarity and correlation within frames, we can predict next frame from its neighboring frames with the help of temporal redundancy method [3]. According to Liyin et al., the key to high performance of video compression lies in an efficient reduction of the temporal redundancy [13]. Although it decreases the data size perceptibly, it adds the complexity of motion detection [14]. The process of temporal redundancy has based on image is divided into small fixed (H.261,   MPEG-1) [15] or variable sized blocks (H.263 [17], MPEG4 [15], H.264 [17]). Motion detection then is performed by finding the best match for the block in a window in the first frame centered at the block’s position in the second frame [18].  Block motion estimation is adopted in many video compression standards from H.261 to H.264 to remove the temporal redundancy within the successive frames. 

## 4 Motion Estimation and Motion Compensation 

Until here, we mentioned redundancy types being used to compress data based on characteristics of still images. Motions of objects in the video should also be considered to compress a video. Motion estimation is the process of determining motion vectors that describe the transformation from one 2D image to another, usually  from  adjacent  frames  in  video  sequence [12]. Motion estimation and motion compensation aims to remove inter frame redundancy and it is core of current video coding standards, also it is used to find the most similar area in the reference frame to a block in the current frame. Short time interval between consecutive frames means that the contents are very close to each other and the only difference may be encoded and transmitted [19]. Aziz and Dolly [12] proposed a motion estimation and motion compensation video compression method using DCT and DWT which states a motion is block is chosen and observed pixel by pixel to understand the similarity. The most similar area is found in the reference frame using the motion vector. The more similarity ratio, the more compression rate. For each block, a vector called motion vector, shows the displacement needed to reach the most similar region in the reference frame. The compressed video can be decompressed by motion vector and the compressed video. The difference of image compression from video compression is the motion compensation. Motion compensation is algorithmic techniques used to predict a frame in a video. A reference picture is chosen, this picture can be from the previous pictures or from the future pictures to transform to the current picture. When images can be accurately synthesized from previously transmitted mages, compression efficiency can be improved [20].

## 5 Current Status of Video Coding Standards

The fast growth of multimedia usage is increasing the need of better compression algorithms moreover the compressed data needs to be adaptable to different networks and devices. Below you can find the list of organizations and current standards [3] for video coding. JPEG is used for only still images, but it is still possible to compress a video by only removing intra frame redundancy. It is not effective, but it is useful for some applications. The international standards organization (ISO) and the international telecommunications union (ITU) have developed a series of standards that have shaped the development of the media industry. Popular ISO coding standards include MPEG- 1, MPEG-2 and MPEG-4. ITU-T has published the H.26x line of coding standards including H.261, H.262, H.263 and H.263+. We aim to use H.264 standard in our project.
<br>_Table 1. Video/Image Coding Standards_
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
</head>

<body>

<table border="1">
<caption>Video/Image Coding Standard</caption>
<tr>
    <th align="left"  >Name</th>
    <th align="center"  width="100">Year</th>
    <th align="center">Major Features</th>
</tr>
 
<tr>
    <td>JPEG</td>
    <td>1992</td>
    <td>For still image coding, DCT based</td>
</tr>
 
<tr>
    <td>JPEG2000</td>
    <td>2000</td>
    <td>For still image coding, DWT based</td>
</tr>
 
<tr>
    <td>H.261</td>
    <td>1990</td>
    <td>For videoconferencing, 64 kbits/s-1.92 Mbits/s</td>
</tr>
 
<tr>
    <td>MPEG-1</td>
    <td>1991</td>
    <td>For CD-ROM, 1.5 Mbits/s</td>
</tr>
<tr>
<td>MPEG-2<br> (H.262)</td>
	<td>1994</td>
	<td >For DTV/DVD, 2-15 Mbits/s; for ATSC HDTV, 19.2 Mbits/s;<br> most extensively used</br></td>
</tr>
<tr>
<td>H.263</td>	<td>1995</td>	<td>For very low bit rate coding, below 64 kbits/s</td>
</tr>
<tr>
<td>MPEG-4 Part 2</td>	<td>1999	</td><td>For multimedia, content based coding, its simple profile and<br> advanced simple profile is applied to mobile video and streaming</td>
</tr>
<tr>
<td>H264/AVC <br>(MPEG-4 Part 10) </td><td>	2005</td><td>	For many applications with significant improved<br> coding performance over MPEG-2 and MPEG-4 Part 2</td>
</tr>
<tr>
<td>VC-1</td>	<td>2005	</td><td>For many applications, coding performance close to H.264</td>
</tr>
<tr>
<td>RealVideo</td>	<td>1997	</td><td>For many applications, coding performance similar to <br>MPEG-4 Part 2</td>
</tr>
<tr>
<td>MPEG-7	</td><td>2000	</td><td>Content description and indexing</td>
</tr>
<tr>
<td>MPEG-21</td>	<td>2002	</td><td>Multimedia framework</td>
</tr>
</table>

</body>
</html>

### 5.1 MPEG Standarts

Motion Picture Experts Group (MPEG) is the most commonly used standard for video coding. MPEG defines three frame types; I Frame, B Frame and P Frame. The first frame is treated as a still image and this frame is called I frame. I frames are encoded independently. I frame is the reference frame for the first P frame. In B frames, each block is compared to its previous and next frames because the interval time is short. B frames give smaller coefficients than P frames because B frames takes one difference into consideration. B frames are not used as reference frames. In P frames, the frame is split into macro blocks. The pixel colors are converted into YCbCr. Macro blocks are down sampled. For each block after down sampling, the most similar region in the previous frame is found. The difference of the block with the most similar region is computed and DCT transformed. The DCT coefficients are quantized, and entropy is encoded. P frame’s first previous frame is I frame which is independently compressed. Frames of a video are grouped as one. I frame is followed by some P or B frames. The sequence can change according to the compression. This is called a Group Of Pictures. The MPEG standards has different parts, which have different properties: MPEG-1, MPEG-2, MPEG-3 and MPEG-4. MPEG-1 is optimized for coding of video and for digital storage media. MPEG-1 video compression is built on the same technique that is used in JPEG, it also contains schemes for well-organized coding of a video sequence. With MPEG-4, video compression can support lower bandwidth consuming applications. MPEG-4 initiative is addressing generic, integrated video communication. The difference of MPEG-2 from MPEG-4 does not associate to video coding or surveillance applications. Encoding is implied with key frames via JPEG algorithm and the motion changes between these key frames. Compression ratios above 100:1 are common. MPEG-3 was fused into MPEG-2 and it no longer exists. The fundamental method is to predict motion from frame to frame in the temporal direction, and then to use discrete cosine transforms to categorize the redundancy.

### 5.2 H.26+ Standarts

The video coding standards (H.261, H.263. H.26+) that was proposed by ITU have been targeted at real-time, point-to- point communications. H.261 has and continues to be used in many video conferencing applications. H.261 has two type of frames; I frames and P frames. I frame provides an access point. P frames uses predicted frames from previous frames. H.263 has developed in need of performance and video coding techniques. H.263 provided better compression performance, better quality and more flexibility by making improvements to H.261. H.262 or also known as MPEG-2 Part 2 is used for encoding the compressed video and audio data multiplexed with signaling information in a serial bit stream. H.262 provides support for interlaced videos. H.262 is not an optimal standard for low bit rates but it is better than MPEG-1. H.264/AVC was finalized in March 2003 and approved by the ITU-T in May 2003 [21]. H.264 is used for high definition videos. H.264 standard enhanced compression ratio and established video representation between conversational and non-conversational applications. Nemþiü et. al. claims that [22] H.264 has improved coding efficiency by a variable block-size motion compensation with the block size as small as 4x4 pixels, motion vectors over picture boundaries, multiple reference picture motion, multiple reference picture motion compensation, in the loop de-blocking filtering, quarter sample motion vector accuracy and enhanced entropy coding. H.264 has improved robustness to data errors and losses during transmissions over different networks. Three profiles are supported in the H.264 standard. The Baseline profile is suitable for conversational applications such as video-conferencing. The Extended profile has additional tools and can be used for video streaming applications. The Main profile is suitable for video broadcast and video storage. H.264 has improved rate-distortion efficiency relative to existing standards [23]. The more redundancy, the higher the quality at any given bit rate so H.264 streams include three types of frames; I frames, P frames and B frames. I frames don’t use information from any other frames because they are also known as key frames. I frames have the highest quality but least efficient for compression. P  frames are more efficient than I frames but less efficient than B frames. P frames are also called predicted frames because they use information from previous I or P frames. B frames are produced by both information from previous or next frame. H.264 uses YCbCr sampling as in prior standards. A picture is partitioned into fixed-size macroblocks of 16x16 luma components and 8x8 samples of the two chroma components. These macroblocks are processed in so called slices whereas a slice is usually a group of macroblocks processed in raster scan order [21]. All macroblocks are predicted and the resulting prediction is encoded using transform coding. The transformation is applied  to 4x4 blocks, and instead of a 4x4 DCT, a separable integer transform with similar properties as a 4x4 DCT is used. Entropy coding is applied. H.264/AVC defines an adaptive in-loop-deblocking filter, where the strength of filtering is controlled by the values of several syntax elements [24]. 

## 6 Content Based Video Segmentation

Multimedia information systems generate and use large collections of video data. In order to provide these needs, appropriate index, search, browse and retrieve relevant material is necessary. Several content based retrieval systems for organizing and managing video databases have been proposed [25]. 

![](https://i.hizliresim.com/a1bV8B.png)
<br>_Figure 1. Content-based retrieval of video databases_

As shown in figure 1, in order to represent digital video sequences in automatic annotations, temporal video segmentation is used. Temporal video segmentation aims to divide the video stream into a set of meaningful and manageable segments called shots that are used for indexing. Each shot is represented by selecting key frames and indexed by extracting spatial and temporal features. The retrieval is based on the similarity between the feature vector and already stored video features. According to Koprinska and Carrato [26], a shot is defined as an unbroken sequence of frames taken from one camera. Shot transitions can be abrupt or gradual. Abrupt transitions, which are often called cuts occur in a single frame when stopping and restarting the camera. Gradual transitions are the combination between cinematic effects that are applied to abrupt transitions artificially. A fade out is means there is a slow decrease in brightness resulting in a black frame. A fade in is a gradual increase in intensity from a black image. Dissolves indicate that the first shot is getting dimmer and second shot is getting brighter. Gradual transitions are more difficult to detect than cut because they have to be distinguished from camera operations. Also the movement of the objects can cause false positives. 

Ananger and Little [27] presented a survey in video indexing, including some techniques for temporal video segmentation mainly in uncompressed domain. Idris and Panchanathan [28] surveyed methods for content-based indexing in image and video databases focusing on feature extraction. A review of video parsing is presented but it mainly includes methods that operate on uncompressed domain and detect cuts. Early work focus on cut detection, while more recent techniques deal with the harder problem which is gradual transitions detection. Nowadays video is stored in compressed format and methods that can operate directly on the encoded stream are necessary. Working in the compressed domain helps to perform removes the need to perform decoding and encoding, reduce the computational complexity, saves decompression time, makes operations faster due to the lower data rate and the encoded video stream already contains motion vectors and block averages that are suitable for temporal video segmentation. 

<br>_Table 2. Six groups of approaches for temporal video segmentation in compressed domain based on the information used_

<table border="1">
<caption>Group</caption>
<tr>
<th align="left"> Information Used </th>
<th align="center"  width="100"> [29] </th>
<th align="center"  width="100"> [30] </th>
<th align="center"  width="100"> [31] </th>
<th align="center"  width="100"> [32] </th>
<th align="center"  width="100"> [33] </th>
<th align="center"  width="100"> [34] </th>
</tr>
 
<tr>
    <td>DCT coefficients</td>
    <td align="center">&#x2714</td>
    <td></td>
    <td></td>
    <td align="center">&#x2714</td>
    <td></td>
    <td></td>

</tr>
 
<tr>
    <td>DC terms </td>
    <td></td>
    <td align="center">&#x2714</td>
    <td align="center">&#x2714</td>
    <td></td>
    <td></td>
    <td></td>
</tr>
 
<tr>
  <td>MB coding mode </td>
    <td></td>
    <td></td>
    <td align="center">&#x2714</td>
    <td align="center">&#x2714</td>
    <td align="center">&#x2714</td>
    <td align="center">&#x2714</td>
</tr>
 
<tr>
<td> MVs</td>
    <td> </td>
    <td> </td>
<td align="center">&#x2714</td>
<td align="center">&#x2714</td>
<td align="center">&#x2714</td>
    <td></td>
</tr>
<tr>
<td>Bit-rate </td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
<td align="center">&#x2714</td>
</tr>
</table>


As shown in table 2, several algorithms for temporal video segmentation in the compressed domain have been reported. This algorithms can be divided into six groups; segmentation based on DCT, DC terms, macroblock (MB) coding mode and motion vectors (MV), DCT coefficients, MB coding mode and MVs and MB coding mode and bit rate information.

### 6.1 Temporal Video Segmentation Based on DCT coefficients

Arman et al. [29] proposed a technique for cut detection based on the DCT coefficients of I frames in compressed domain. For each frame a subset of the DCT coefficients of a subset of the blocks is selected in order to construct a vector which represent the frame from the video sequence in the DCT space. Temporal video segmentation based on DCT coefficients can only be applied to I frames of the compressed video because they are the frames fully encoded with DCT. This enables the processing time to reduce. However, temporal resolution is low and the loss of resolution between I frames false positives can occur and the classification accuracy can decrease. This algorithms cannot handle gradual transitions or false positives.

### 6.2 Temporal Video Segmentation based on DC terms

DC terms are directly related to the pixel domain. DC terms reconstructs P and B frames. Yeo   and Liu [30] propose a method where DC-images are created and compared. DC-images are spatially reduced versions of the original images. B and P frames are estimated using the motion vectors and DCT coefficients of the previous I frames. The reconstruction technique is computationally expensive. Shots are detected by color histogram comparison of DC term images which are formed by the DC terms of the DCT coefficients for a frame. Histogram based techniques may miss shot transition if the luminance distribution of the frames do not change significantly. The temporal resolution is low hence the exact shot boundaries can not be labeled.

### 6.3 Temporal Video Segmentation Based on DC Terms and MB Coding Mode

Meng et al. [31] propose a shot boundaries detection algorithm based on the DC terms and the type of MB coding. DC components only for P frames are reconstructed. Gradual transitions are detected by calculating the variance of the DC term sequence for I and P frames. If there is a cut on a P frame, the encoder cannot use many MBs from the previous frame for motion compensation and as a result many MBs will be coded intra. On the other hand, if there is a cut on a B frame, the encoding will be mainly backward.  There can be cut on an I frame only if the intensity variance of the frames during a shot is stable or a false positive occur due to motion.

### 6.4 Temporal Video Segmentation Based on DCT Coefficients, MB Coding Mode and MVs

Zhang et al. [32] proposed a two pass approach. First the regions of potential transitions, camera operations and object motions are located by applying the pair-wise DCT coefficients comparison of I frames. The goal of the second pass is to refine and confirm the break points detected by the first pass. By checking the number of MVs for the selected areas, the exact cut locations are detected. Gradual transitions are found by an adaptation of the twin comparison algorithm utilizing the DCT differences of I frames.

### 6.5 Temporal Video Segmentation Based on MB Coding Mode and MVs

In [33] cuts, fades and dissolves are detected only using MVs from P and B frames and information about MB coding mode. The system follows a two- pass scheme and has a hybrid rule-based/neural structure. During the rough scan peaks in the number of intra coded MBs in P frames are detected. They can be sharp or gradual with specific shape and are good indicators of abrupt and gradual transitions, respectively.

### 6.6 Temporal Video Segmentation Based on MB Coding Mode and Bit-rate Information

According to Feng et.al[34], a simple and effective is approach is proposed although it is limited only to cut detection. This approach uses the bit-rate information at MB level and the number of various motion predicted MBs. A large change in bit-rate between two consecutive I or P frames indicates a cut between them. The number of backward predicted MBs is used for detecting cuts on B frames. The algorithm is able to locate the exact cut locations. First it locates a suspected cut between two I frames then between P frames of the group of pictures and finally it locates B frames if necessary.

## 7 Conclusion

The advancements in technology increased the usage of multimedia in the last couple of decades. Multimedia Computing aims to process the data created by millions of users all around the world effectively and solve existing problems such as compression and transmission. Content-based video segmentation aims to divide a video into segments wherein the scene does not change significantly and the division of a video into segments requires knowledge about how the video data is compressed and what are data redundancies. With the help of content based video segmentation, people can watch a specific part of a video according to their wishes, specific contents of a video can be used for education.

## 8 References
<br>1. Y. Wang, S.F. Chang, A. C. Loui, ”Subjective Preference of Spatio- Temporal Rate in Video Adaptation Using Multi-Dimensional Scalable Coding,” Proceedings of IEEE International Conference on Multimedia and Expo, Taipei, Taiwan, June 2004.
<br> 2. Suganya.G , Mahesh.K, “A Survey: Various Techniques of Video Compression”, International Journal of Engineering Trends and technology, vol.7, no. 2, 2014.
<br> 3. Thounaojam, D., Trivedi, A., Manglem, K. and Roy, S. (2014). In: Intelligent Computing, Networking, and Informatics, Advances in Intelligent Systems and Computing. [online] Available at:https://www.researchgate.net/publication/ 283532444_A_Survey_on_Video _Segmentation [Accessed 3 Nov. 2017]. 
<br> 4. "Video - HiDef Audio and Video", Hidefnj.com. [Online]. Available: http://hidefnj.com/video.html. [Accessed: 19- Nov- 2017].
<br> 5. M. Mrak, M. Naccari, R. Weerakkody, A. Dias, S. Schwarz and S. Blasi, "Video Coding - BBC R&D", Bbc.co.uk. [Online]. Available: http://www.bbc.co.uk/rd/projects/video-coding. [Accessed: 19- Nov- 2017].
<br> 6. E.C. Reed and J.S. Lim, ”Optimal multidimensional bit-rate control for video communications”, IEEE Transaction on Image Processing, vol. 11, no. 8, pp. 873–885, August 2002.
<br> 7. N. Ahmed, T. Natrajan, and K. R. Rao,“Discrete cosine transform,” IEEE Trans. Comput., vol. C-23, no. 1, pp. 90-93, Dec. 1984.
<br> 8. T. Sikora, "Trends and Perspectives in Image and Video Coding", Proceedings of the IEEE, vol. 93, no. 1, pp. 6-17, 2005.
<br> 9. A. Smolic, T. Sikora, and J.-R. Ohm, “Long-term global motion estimation and its application for sprite coding, content description, and segmentation,”IEEE Trans. Circuits Syst. Video Technol., vol. 9, no.8, pp. 1227–1242, Dec. 1999.
<br> 10. Yun Q. Shi, Huifang Sun, Image and video compression for multimedia engineering-fundamentals, algorithms, and standards, CRC Press, Boca Raton London New York Washington, D.C., 2000
<br> 11. F. Pereira and T. Ebrahimi, The MPEG-4 Book. Englewood Cliffs, NJ: Prentice-Hall, 2002.
<br> 12. T. Aziz and D. Dolly, "Motion Estimation and Motion Compensated Video Compression Using DCT And DWT", International Journal of Emerging Technology and Advanced Engineering, vol. 2, no. 12, 2012.
<br> 13. X. Liyin, S. Xiuqin and Z. Shun, "A Review of Motion Estimation Algorithms for Video Compression", in 2010 International Conference on Computer Application and System Modeling, Taiyuan, China, 2017.
<br> 14. Huifang Sun, Yun Q. Shi, Image and Video Compression for Multimedia Engineering Fundamentals, Algorithms, and Standards. CRC Press, 2nd Edition ed., Vol. ;.2007
<br> 15. Public MPEG documents, http : //www.chiariglione.org/mpeg/workingdocuments.ht
<br> 16. "Video coding for low bit rate communication”, International Telecommunication
<br> 17. Union-Telecommunication (ITU-T), Geneva, Switzerland, Recommendation H.263, 1998
<br> 18. X. Wei, Y. Sun, Y. Zhang. I. Ahmad, "Video Transcoding: An Overview of Various Techniques and Research Issues," IEEE TRANSACTIONS ON MULTIMEDIA, vol. 7, no. 5, pp. 793-804, 200.
<br> 19. Mehmet Tolun, Roya Choupani, and Stephan Wong "Video Coding and Transcoding: A Review". Retrieved November , 2017 Available: http://www.ce.ewi.tudelft.nl/choupani/
<br> 20. I. Nahhas and M. Drahansky, “Analysis of Block Matching Algorithm with Fast Computational and Winner-Update Strategies”, International Journal of Signal Processing, and Pattern Recognition, vol.6, no.3, 2013
<br> 21. Ostermann, J.; Bormans J.; List P.; Marpe D.; Narroschke M.; Pereira F.; Stockhammer T.; Wedi T.: Video coding with H.264/AVC
<br> 22. O. Nemþiü, M. Vranješ and S. Drlje, "Comparison of H.264/AVC and MPEG-4 Part 2 Coded Video", in 49th International Symposium ELMAR-2007, Zadar, Croatia, 2017.
<br> 23. Marpe, D. and Wiegand, T. and Sullivan, G.J. (2006): The H.264/MPEG4 advanced video coding standard and its applications: IEEE Communications Magazine, 44(8), pp. 134-143.
<br> 24. Wiegand, T; Sullivan, G.J; Bjontegaard, G; Luthra, A. (2003): Overview of the H.264/AVC video coding standard: IEEE Transactions on circuits and systems for video technology, 13(7), pp. 560-576.
<br> 25. W. Niblack, X. Zhu, J.L. Hafner, T. Breuer, D.B. Ponceleon, D. Petkovic, M.D. Flickner, E. Upfal, S.I. Nin, S. Sull, B.E. Dom, B.-L. Yeo, S. Srinivasan, D. Zivkovic, M. Penner, Updates to the QBIC system, in: Proceedings of IS&T/SPIE Conference on Storage and Retrieval for Image and Video Databases VI, Vol. 3312, 1997, pp.150-161.
<br> 26. I. Koprinska and S. Carrato, "Temporal video segmentation: A survey", Signal Processing: Image Communication, vol. 16, no. 5, pp. 477-500, 2001.
<br> 27. G. Ahanger and T. Little, "A Survey of Technologies for Parsing and Indexing Digital Video1", Journal of Visual Communication and Image Representation, vol. 7, no. 1, pp. 28-43, 1996.
<br> 28. F. Idris and S. Panchanathan, "Review of Image and Video Indexing Techniques", Journal of Visual Communication and Image Representation, vol. 8, no. 2, pp. 146-166, 1997.
<br> 29. Arman, A. Hsu, M.-Y. Chiu, Image processing on compressed data for large video databases, in: Proceedings of First ACM International Conference on Multimedia, 1993, pp. 267-272.
<br> 30. B. Yeo and B. Liu, "Rapid scene analysis on compressed video", IEEE Transactions on Circuits and Systems for Video Technology, vol. 5, no. 6, pp. 533-544, 1995.
<br> 31. J. Meng and Y. Juan, "Scene Change Detection in a MPEG Compressed Video Sequence", in International Symposium on Electronic Imaging, San Jose, 2017, pp. 14-25.
<br> 32. H. Zhang, C. Low and S. Smoliar, "Video parsing and browsing using compressed data", Multimedia Tools and Applications, vol. 1, no. 1, pp. 89-111, 1995.
<br> 33. Koprinska, S. Carrato, Detecting and classifying video shot boundaries in MPEG compressed sequences, in: Proceedings of IX European Signal Processing Conference (EUSIPCO), Rhodes, 1998, pp. 1729-1732.
<br> 34. Feng, K.-T. Lo, H. Mehrpour, Scene change detection algorithm for MPEG video sequence, in: Proceedings of International Conference on Image Processing (ICIP'96), Lausanne, 1996.


