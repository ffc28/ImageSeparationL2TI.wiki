Welcome to the ImageSeparationL2TI wiki!

This is the note (wiki) for Xhenis's internship. 

- An available dataset for old documents online: https://www.isos.dias.ie/english/index.html
- https://scikit-learn.org/stable/index.html
- Separation evaluation tool: https://craffel.github.io/mir_eval/ 


## May 2020

### 18/05:
Fangchen: 
1. I send the convention de stage, some useful links, and some documents to Xhenis to start the internship asap. 
2. I want to create a place where we can exchange files, codes, and figures. If Gitlab.paris13 is not available, then Github is a good tool
3. We can start with the document restoration in which some research works are going on. Two things important: a) the mixing model, pay attention to the fact that the pixels are positive. b) Independent Assumption: I don't know if the image sources recto-verso are independent or not.
4. We can begin with a "Fake" mixing model (mixing of one block of images without mean value) to test the independent assumption
5. Then we'll do something with the mixing model. Maybe this problem is easy.
6. Why are the two source components correlated? Decomposition into a specific dictionary can reduce independence? This can also include the learning process for Xhenis.
7. For the de-smoking problem, the first idea is to put it into the frame of multichannel separation: several blocks or several frames of video with the hypothesis that smoking is varying slowly.

### 26/05:
Fangchen: 
I had a reunion with Xhenis with some questions in the paper: blind separation for document restoration (eq 5.2 and the source superposition factor):
1. We talked about source separation (BSS) in general. The BSS is usually treated in two scenarios, determined and underdetermined. In the determined case, we use ICA, in the underdetermined case, we use sparsity.
2. We talked about the zero-mean problem: why do we usually remove the mean value of the observation before the separation? (ambiguity problem? weighting problem?) Is it suitable for images? What does the mean value of an image represent? Is it important?
3. Even the negative value of an image pixel does not make sense, it does not block us from using negative values during the separation. But the authors of the paper think differently. Why?
4. We talked about the constraints on the mixing matrix. Normally we have a normalization constrain on the column of the mixing matrix. But in the paper, they use a sum-row-to-one constrain. Why? Does it have sth to do with the background?
5. We talked about the ambiguity problem of the separation. The permutation ambiguity is harmful when we deal with several separations (several blocks). Xhenis thinks that using superposed blocks can help. How does this paper do it?
6. I think that the mathematical formulation in section 5 is there because they want to keep the images positive all the time and they have this sum-row-to-one constrain. Is it really necessary?
7. We talked about the whitening pre-processing. Same question: is it suitable for images?
8. Xhenis thinks that the sum-row-to-one constrain on the mixing matrix can be linked to probability. It's a very interesting interpretation. How can it help us see things more clearly?
	
### 27/05:
Fangchen: 
I had a reunion with Xhenis where we discussed the paper blind separation for document restoration.
1. The sum-row-to-one constrain of the mixing matrix is just to satisfy the interval of the mixtures and the sources. However, it can not remove the scaling ambiguity.
2. My guess why they use this positivity constrain of the sources is due to the non-linear mixing model. We've to find a way to verify if the local linear model is correct for zero-mean sources.
3. We want to investigate the correlation condition of the real sources. Xhenis thinks that the real sources could be naturally correlated (not just because they're not zero-mean).
4. For images containing documents, do we have a saturation problem? I guess it's not like audio signals

### 29/05:
Fangchen: 
1. With Xhenis, we look at the BSS with images using sparsity. We looked at the Laplacian and dictionary learning techniques to make images sparse.
2. I suggest that, first, Xhenis can use some source images (ground truth) to synthesis the mixtures using a traditional model (zero mean, etc). Then apply the sparsity-based (Laplacian or Wavelet) method to separate the source
3. Then in a second step, we will investigate the real-world model of document bleed-through and find a more adapted mixing model



## Juin 2020

### 02/06:
Fangchen: 
1. One possible idea: for now the document separation is based on ICA or dictionary learning-based image inpainting. I think we can combine them and use dictionary-based BSS for the determined separation.
2. This problem is already investigated in Abolghasemi, V., Ferdowsi, S., & Sanei, S. (2012). Blind separation of image sources via adaptive dictionary learning. IEEE Transactions on Image Processing, 21(6), 2921-2930. Then our contribution can be the 2D convolutional model.
3. The underdetermined BSS is another possible track.


### 08/06:
Fangchen: 
1. With Xhenis, we talked about the BCD (PALM) algorithm and the dictionary learning algorithm.
2. We can use the ICA measurement to measure the independence level of old documents which is a big motivation for using the sparsity-based method.
3. We can compare the naive (sparsity in the spatial domain of images) sparse method with ICA to see the difference.
4. We can start to use a dictionary learning package to learn some toy dictionary and to see if the implementation is realizable or not.
5. We talked about the Bayesian interpretation of the l2-l1 minimization problem.
6. We've to provide some quantitative measures for the evaluations (SDR, SIR, and SAR). In the worst case, I translate the Matlab package to Python
7. Xhenis should have access to the calculation cluster.

### 10/06:
Azeddine: 
1. For synthesis mixtures, the evaluations can be done with the help of ground truth images, but in real-world applications, the ground truth is not available.
2. Instead of evaluating in a pixel-wise way the separated images, we should think of the statistical way. The idea is to compare the statistical distribution of the clean image and the separated image.
3. Xhenis can start in a parallel way of studying the image separation and image evaluation.
4. Azeddine also talked about the multi-scale thing.

### 16/06:
Fangchen: 
1. In FastICA, instead of using the logcosh as the non-linearity to measure the non-gaussianity, the function cube is a better idea as it suits better the sparse source (sources with super-Gaussian distribution)
2. The image pyramid decomposition is a good way to deal with the mean value of the patches.


### 17/06:
Azeddine: 
1. Xhenis should make a plan for the internship as a function of the defense date etc.
2. Measuring the quality of an image is different from measuring the separation performance. We should concentrate on the similarity between the source images and the estimated ones.
3. Xhenis'll prepare a presentation (some pages of slides) to present what she does during the week. This can be done once in two weeks. This will help Xhenis to better organize the internship.
4. For ICA, we should start with simple examples (some source images that we know are independent) to see the efficiency of the FastICA or ICA method. 
5. At the same time, we can try to use the block methods to test the FastICA. Dividing the images into blocks is a good way to break the dependency between the images so that we can vectorize them.


### 18/06:
Fangchen: 
1. Xhenis starts using the package of the [Randomized Dependence Coefficient (RDC)](https://github.com/ffc28/ImageSeparationL2TI/blob/master/Math/Ref/The-randomized-dependence-coefficient.pdf) to measure the independence between two signals (1d or 2d).
2. In the paper of [A blind source separation technique for document restoration](https://github.com/ffc28/ImageSeparationL2TI/blob/master/Separation/Ref/A%20Blind%20Source%20Separation%20Technique%20for%20Document%20Restoration.pdf), the author supposes that the source images are of positive value and they don't remove the mean during the separation.
3. I think that it does not violate our mixing model where we remove the mean before the separation (because we suppose that the sources are of zero-mean).
4. Maybe we can do something like this: we first learn the dictionary from some clean document images to get the dictionary. Then we assume a linear mixing model of document images in a small block (the same block used for dictionary learning). Then we do the separation for each block with their own mixing matrix based on the learned dictionary
5. This idea has a huge link with IVA: in IVA, we have a linear separation problem for each frequency in the STFT domain. Here we have a linear separation problem for each column in the code domain. We can try to use Group-Lasso or WGL to introduce some correlation between blocks because we use overlapped blocks here. 
6. I'm not sure if we should use the same block in the dictionary learning part and the separation part. But why not? 
7. Find a way to add the pyramid decomposition. It's still unclear to me.
8. We're now not exploiting any special properties of document images. Maybe we should stay in this way so that we can include medical images?
	 
### 24/06:
Azeddine: 
1. For the plan of Xhenis, it does not mean that we should not do any investigation during the experimenting phase. This should be flexible
2. Xhenis send the link of the timeline to everyone.
3. Fangchen should send everyone a plan for the day before the meeting
4. The package RDC is maybe for some random signals. Does it mean anything for determinist signals? We should know how it functions before using it.
5. We don't usually change the sampling rate. When we want to change the number of samples, we change the scale of the signal.
6. Xhenis can try the following: start with one signal and then get another dependent signal and see the performance of ICA.

Xhenis:   
1. Xhenis did a presentation where she shows what she did in the last few weeks
2. Xhenis reported a question of using the package of evaluation (SDR) and shows the problem of the SDR when the number of samples is changed when the source signals are somehow correlated.
3. Fangchen thinks it may due to the permutation problem.
4. Fangchen suggests that Xhenis should first evaluate the mixtures to get a baseline of SDR and then see how FastICA improves the SDR.
5. Xhenis continues to do the image separation with packages and pay attention to the permutation and scaling ambiguity problem.


### 30/06:
Fangchen: 
1. The first experiment shows that diving the images into patches is not a bad idea for separation: the separation performance (SDR) with the whole image is less than the patch method.
2. To make sure of all this, we have to try with different mixing matrix, different document images, different non-linearity, and eventually different method
3. I can code the sparsity-based method and compare it with FastICA for with/without patch settings
4. The permutation alignment is important: for now, we're using oracle permutation. In practice, we can either use the estimated mixing matrix or the estimated sources to perform the permutation
5. The scaling ambiguity could be difficult. But I think it can be solved based on some assumptions of the mixing matrix (e.g. the first element of the mixing matrix should be 1, or the sum of each column is 1, to verify) 
6. For now, we're using the instantaneous mixing process. Later on, we can try a non-linear mixing process (paper: Low-quality document image modeling and enhancement). For me, the patch method could be much better in this setting.
7. I don't think there're other papers about this patch issue for separation problems. To verify!

	
## July 2020
### 02/07:
Fangchen: 
1. Xhenis has some results of the comparison between the patch method and the no-patch method for separation. She puts all the results on the wiki page.
2. With these results, I think we can now try the sparsity-based method and/or dictionary learning-based method
3. For now, the multi-scale is not put into use. Maybe it can help us with the scaling ambiguity?
4. The permutation can be maybe solved with the assumptions on the mixing matrix.


### 09/07:
Fangchen: 
1. Xhenis's results show that the patch method depends on the image used. I think the patch method could lead to better separation if the source images are somehow correlated (high RDC). The patch method relaxes the mixing matrix for each patch and plays with the non-stationarity of images. But I think it's still random, and the results depend on the images used.
2. RDC is suitable for random signals like images or audio, not determinist signals
3. The patch methods should be much better if we're considering the non-stationary and non-linear mixing model. I'll take a look and try to code the two models
4. But we have to know why the non-stationary and non-linear mixing model can be linearly approximated in a small region.
5. The non-stationarity of images can be dealt with with the DCT or dictionary-based methods in which a small patch is used. But at the same time, the mixing matrix is not relaxed.
6. The advantage of sparsity and dictionary-based methods is that they can deal with correlated images.
7. Maybe we can stick to the linear model for synthesized mixtures and patch methods for real-world images?


### 15/07:
Azeddine: 
1. The figure that Xhenis has presented has a limited number of points: more experiments should be added. It might not be the best way to link all the points together
2. When we try with natural images (document images), we don't know the statistical characteristics of the images. We might want to proceed in a controlled manner
3. Eventually, we should consider color images. Color images can potentially help the separation as it is linked to diversity.
4. Xhenis synthesis a report before next Monday.  

Fangchen: 
1. It would be interesting to compare the RDC before and after the transform (DCT or dictionary).


### 16/07:
Fangchen: 
1. It would be interesting to compare the sparsity level vs the correlation level of the estimated images.
2. It seems that the plug-and-play methods work for the determined case for image sources. But why? In theory, we can use all the de-noising methods that we want.
3. It seems that the plug-and-play method depends on the condition number of the mixing matrix. Maybe it's a good idea to do the whitening processing. But if we do that, can we still deal with the partially correlated sources?
4. Are there "learning"-based de-noising methods?
5. One of the advantages of the plug-and-play is maybe to deal with the color images using the color images de-noising methods.
6. If plug-and-play methods work, then we need to concentrate on the mixing model. The linear stationary model is too simple. 
7. We should, of course, compare the plug-and-play dictionary method with the analysis and synthesis dictionary method.
8. One way of choosing the plugin method is maybe based on the evaluation method (image quality evaluation)


### 21/07:
Fangchen: 
1. I think the method of three projection is a good way of taking into account the image source during the separation. We can try with TV, non-local mean, wavelet-based method, and dictionary-learning based method.
	  

### 22/07:
Azeddine: 
1. The report of Xhenis is not pedagogical enough.
2. Next week he will send Xhenis the version with his remarks.
3. It's important to generalize the 1D separation method into 2D, meaning that we take into account the property of images.
4. It's important to do the blind evaluation without ground truth. Xhenis can at least do some experiments now on the wavelet coefficients of the clean images and do some investigations on the distribution of the wavelet coefficients. Normally, they follow a Beta distribution? (Generalized Gaussian distribution?)
5. Azeddine shares the references for this point.
	  

### 31/07:
Fangchen: 
1. It seems that for "hard" sources, ICA and soft thresholding based three projections method does not work. Find out why.
2. Before doing that, we can try Infomax. If Infomax does not work for "hard" sources, then we can begin the investigations.
3. Are those sources close to a Gaussian distribution? Yes, I used the Kurtosis to measure it.
4. We should try with [GMCA in Python](https://github.com/jbobin/pyGMCALab)


## August 2020
### 04/08:
Fangchen: 
1. Maybe we can try with DnCNN for de-noising. But it seems it has nothing to do with document images. Maybe we can have two papers in the end and one cites another? One paper about deep learning-based image separation another is about chirality dictionary learning-based document separation?


### 05/08:
Fangchen:  
1. Later on, we can try this deep learning-based method: https://github.com/SaoYan/DnCNN-PyTorch

### 17/08:
Fangchen:  
1. Xhenis finds out through experiments that dictionary-learning can really capture the chirality of document images. Then theoretically, dictionary-learning-based separation should be better than the wavelet method because the particular document image properties are learned through dictionary-learning and the double dictionary should be better than the single dictionary because the chirality is taken into account.

### 19/08
Xhenis:
1. Xhenis presented the work about blind quality evaluation and the results of using double and single dictionary learning denoising for separation.

Azeddine:
1. For the blind quality evaluation problem, Azeddine thinks that 15 images are not enough.
2. Azeddine suggests that, instead of using fitted parameters of a given distribution, we can also consider high-order statistics (e.g. kurtosis).
3. The final target of investigating the fitted parameters or the higher-order statistics is to measure the discrepancy and associate it with the separation quality.
4. The classical wavelets only consider limited directions in an image (horizontal, vertical, and diagonal). One possible track is to consider directional wavelets
5. Azeddine suggested the references of [Dan Ruderman](https://scholar.google.fr/citations?hl=fr&user=FPHNB5cAAAAJ&view_op=list_works&sortby=pubdate) and another author from the University of New York.
6. Azeddine thinks that 15 images for dictionary learning are not enough.

Fangchen:
1. Kurtosis has a strong link with the separation process (it's the core idea of ICA). The kurtosis of the mixed source (in the spatial domain) should be closer to zero (it means that the distribution is close to Gaussian) than the original sources (and the estimated sources). Can kurtosis be one of the statistical measures of the separation?
2. We can, of course, increase the number of images to learn a better dictionary, but one possible way to avoid the high computational cost is to use the oracle dictionary: we train the dictionary and use the dictionary for separation of the same original sources. These experiments can give us some insights into how the double dictionary is better than the single dictionary method.

## September 2020
### 01/09
Fangchen:
1. Xhenis should verify if the recto-verso dictionaries correspond to the right recto-verso sources
2. Xhenis can do some evaluation measure (SDR) within the iterations. For example, we can take a measure every 10 or 15 iterations for a total number of 100. Like this, we can see the variation of the SDR. 
3. From the results presented by Xhenis, we see that for the first set of sources, the SDR improvement is not good (negative value). It is maybe because of a too simple mixing matrix. Xhenis can try with other mixing matrices.
4. The ICA does not work when the sources are too close to the Gaussian distribution. If we do first a DCT transform and perform the separation in the transformed domain, it seems that the sparsity-based method and ICA do not work either (at least for some pairs of sources) or have mediocre performance. So it's a good way to use plug-and-play methods for separation.

### 11/09
Fangchen: 
1. Xhenis measured the temporal SDR within the iterations, and we find out that the SDR first goes up then at a certain point it goes down. The reason for this behavior is unclear. I first think it had something to do with the decorrelation constraint but after several trials with the normalization constraint, different initializations, and different values of the sigma with the TV denoising method, the problem still exists.
2. I think we can leave the problem for now and go on with other experiments. If we're not sure of the obtained SDR, then we can continue with several more iterations and see if the SDR changes dramatically or not.
3. Xhenis checked the Euclidean distance between several estimated sources with different SDR values and found out that the Euclidean distance is relatively small even the difference in terms of SDR is large. She thinks that maybe SDR is not a good evaluation parameter in this case. I examined this issue by plotting the images for different SDR and see that the difference could be very subtle if the SDR is large. 
4. I think the ideal case is to find cases where existing methods fail. For example, ICA can not work when the two sources are too close to Gaussian distribution. Getting the plug-and-play with Wavelet or TV denoiser is already our contribution.
5. To show the advantages of the dictionary learning methods (single or double dictionaries), we could use some toy examples to prove the concept. But it's important to show the performance of the oracle dictionary case: we somehow get the oracle dictionaries and improve the performance in some extreme cases. It seems, for now, the set5 in the image_hard might be a good example since the double dictionary is better than the single dictionary which is then better than the TV method.
6. On my side, I already have some experiments that show the advantages of double and single dictionary methods.
7. To show the performance of the oracle dictionary, we can do something like: we use synthesized images with are synthesized from a pre-learned dictionary with a fixed number of atoms. We use these images as original sources and use the same dictionary to do the projection during the separation. In this case, the dictionary-based method should be the best. Following the same logic, I think we can also show the advantages of the double dictionaries compared to the single dictionary method. Actually, this kind of experiment just shows that the proposed algorithm can capture the assumptions that we have.

### 14/09
Fangchen:
1. I use the building and nature images to learn two very different dictionaries and in this case, the dictionary-based separation performs way better than the TV-based method, and better than the single dictionary case. Actually, I think the single dictionary is the same thing as the TV-based method which is based only on source separation but with no other information about the sources.
2. This means if the two dictionaries are really different, the dictionary-based method should be a good choice.
3. So the question is whether the flip and non-flip dictionaries are diverse enough to improve the performance compared to only statistic-based separation.
4. Q1: Can we use some special document images to train special dictionaries that are diverse enough? Q2: With the trained dictionaries, can we do some special things to take advantage of the diversity in the dictionaries.
5. So the idea is that we have to exploit more the fact that we have recto-verso (flip-non flip) document images here.

### 16/09
Fangchen:
1. The flip non-flip dictionaries trained with the current method maybe don't have enough differences to improve the separation. One simple idea is to learn dictionaries that are suitable for one (flip) class of images but not the other (non-flip). We have to find a proper way to do that.
2. For now, we can also try with only one dictionary but flip the second source during the iterations. In this way, we are not exploiting the divergence between sources.
3. I found out that discriminative dictionary learning has a strong link with IVA. We will find out if there is already some existing work on it. And see if it can be applied to separation.
4. For now, I think it's OK to only use one dictionary but with flipping in each iteration.

### 23/09
Xhenis:
1. Xhenis presented the problem of the pic in the middle of the iterations with dictionary learning separation.  

Azeddine:
1. The separation problem is non-convex in nature. Is alternating optimization the best way of solving the problem?
2. SDR is used for 1d signal evaluation and for 2d images, we should of course use more adapted metrics for the evaluation. 
3. Xhenis can try with SSIM in the spatial domain.
4. To identify the origin of the behaviors of the pic, we can artificially add some randomness into the original images to see if the phenomenon still exists or not. It's a simple way to check the origin of the problem. Based on the same idea, we can try with some low-pass filters to filter out some high-frequency structures.
5. We can even try to evaluate the separation in each subband after the wavelet transform.
6. Does Tensor Decomposition has something to do with color image separation? 
7. It's a good idea to go to ICASSP2021.
8. Color image separation is a natural extension of what we do here.

Fangchen:
1. To solve the problem of the pic in the middle, it might due to the problem of the non-symmetric property of the estimated sources: one of the estimated sources could be very well estimated but not the other in the middle of the iterations.
2. In other to avoid this issue, it's important to look at the evaluation of the estimated mixing matrix.
3. We should also think about the good metric for document images

### 25/09
Fangchen:
1. It seems the column normalization constrain is not enough for the Gaussian sources separation. The unitary constraint is necessary in this case. So one of our contributions is that we show that this plug-and-play, along with the unitary constraint of the separation matrix, can separate Gaussian sources. It's good.
2. It would be perfect if we can emphasize our contributions to the flip and non-flip image separation. 
3. I tried with a diagonal measure of the estimated matrix, and it seems that the pic in the middle in the iteration is due to the unsymmetrical property of the sources (the two sources are different energy), and it's, of course, linked to the used mixing matrix. In order to fully understand the pic of the measure SDR, we have to first answer the question: it seems that the whitening process can directly separate the sources if the two sources are close to Gaussian, with a simple mixing matrix.
4. If the two sources are far from Gaussian, even with a simple mixing matrix, can whitening processing separate the sources?

### 28/09
We had a discussion with Karim.

Prof. Karim:
1. It is important to test the P(S) (meaning the denoising step) using synthetic images and some simple mixing matrices.
2. If our goal is to focus only on the 2 sources case, then it would be more efficient to create an algorithm adapted to this case. In two sources-two mixtures scenario, the mixing process and be seen as a rotation process where only one parameter is involved (the rotation angle).
3. Whitening may not be always good. It might be a good idea to start with some unitary mixing matrices to avoid doing the whitening pre-processing.

Prof. Azzedine:
1. Create one scenario with 2 simple images (triangle, circle for example), mix them, separate them to test the algorithm. It's a way to see if we have some problem in the code.
2. Create another scenario where we add blur and noise to the original sources before mixing them. This case would be more realistic. Test the separating algorithm. 

Fangchen:
1. I think the one important question is when the whitening processing can separate the sources. My guess is that it happens when the mixing matrix is symmetric. This has nothing to do with the distribution of the sources.
2. The distance to a diagonal matrix is a good measure to check the convergence. It's maybe important to show the two SDR values instead of the mean value.
3. It seems that the Nonlocal mean and BM3D can both separate Gaussian sources. I think it would be interesting to try with really Gaussian sources with kurtosis extremely small. But we maybe don't want to try with random noise because there is no structure in them.
4. The reason behind this is maybe that the penalty term in the existing denoising algorithms can very well capture the prior information of the source images. 
5. The difference between the different denoising algorithms for separation might be subtle.
6. "The sources cannot be Gaussian" is only true for ICA. Doing first a DCT transform and then using SCA can do the separation (the performance is not optimal). So this constraint is algorithm-dependent.
7. It seems that for non-Gaussian sources, the final distance to the diagonal matrix is really small. For Gaussian sources, it seems that there is some bottom line that can't be broken. Why? Find out some references for this?


## October 2020

### 07/10
Xhenis:
1. I tried to understand the behavior of SSIM. I considered 2 cases. 
2. Case 1: I take an example of a document image, add noise, apply the TV denoising, and check the SSIM. It behaves as expected: the SSIM between the original and noisy images is around 0.68. After denoising, SSIM increases to 0.72. 
3. Case 2: I take 2 document images, mix them using [1, 0.5], [0.5, 1] as the mixing matrix, whiten the mixtures, and then apply the dictionary learning to separate them. At each of these steps, I measure the SSIM. At each step, the SSIM is extremely low or negative. The mixed image has an SSIM of -0.047; the Whitened Mixture 0.001 (even though visually, the sources are separated), the estimated image -0.000031 (visually, the final estimated image is of worse quality than the previous step, the whitened mixture).
4.One possible reason for this behavior could be the small data range in which these images lie, compared to the original image.

Prof. Azzedine:
1. Conduct more experiments. Use simpler images. Also, use different full reference measures other than SSIM (such as BIQE, VIF).
2. Can we consider the mixture as a distortion? (In 1D the mixtures are not considered as distortion, but in the 2D case we can? )
3. Is there any mixing parameter that when it increases, the difficulty of the separability increases. Prof. Feng thinks that the angle of the rotation of the mixing matrix can be this parameter. 
4. Check if the SSIM I am using has parameters we can tune to give different weights to luminance, contrast, structure. Also, wavelet-based SSIM could be a good idea.

Prof. Feng:
1. Understand how SSIM works, experiment on signals that have different scales. Maybe the abnormal behavior lies there. 
2. For the rotation matrix, there are some cases we should not consider for the document images, namely theta for which the mixing matrix is negative.

### 12/10
Fangchen: 
1. For the SSIM, for now, we can only compare the original image between the degraded version with an additive distortion. Therefore, when using this measure for the separation task, we need to normalize the mixing coefficient before the original image to meet the above condition.
2. For our experiments presented for ICASSP2021, we can record every measurement that we want, but in the paper, we have to choose the measurement which can help us sell the proposed ideas.
3. Xhenis can use this "normalized" SSIM to see the evaluation of the separation methods. Normally, BM3D, Nonlocal, and dictionary learning methods are faster in terms of the used iterations.

Xhenis:
1. Xhenis tried with other quality measurements (e.g. Multi-scale SSIM).

### 13/10
Fangchen:
1. Xhenis shows the separation performance of TV with different weighting parameters. The evaluation of the estimated demixing matrix is good, but there is some problem with the SSIM because of the permutation and the scaling ambiguity.

### 14/10
Azeddine:
1. SSIM is not a suitable measure for simple images. When we divide the images into blocks, we may encounter zeros mean and zero variance cases which can make the final value of SSIM very biased. For simple images, MSE and PSNR may be better than SSIM.
2. To avoid this problem, we can try with images with additive Gaussian noise and some blur effects.
3. The evaluation methods are for 1d signals are in general not suitable for 2d images. 
4. For the conference paper, in the Introduction part, we talk about the general context, motivations, state-of-the-art methods, main contributions, and the structure of the paper.
5. We then talk about the proposed approaches and concentrate on document image restoration.
6. In the experiment part, we should illustrate at least 3 pairs of document images and some other natural images to should that the proposed approaches are not limited to document images.
7. In the conclusion part, we should not repeat the Abstract but have some concluding remarks and open to perspectives.

Fangchen:
1. For determined noiseless separation, we only estimate the separation matrix, and the estimated sources are obtained by multiplying the separation matrix to the mixtures.
2. The whitening process can do the separation when the mixing matrix is easy in terms of the rotation angle. 
3. In the experiments, we should exploit the separation results of the proposed approaches with different parameters in the algorithms. We should try with different rotation angles of the mixing matrix. 
4. Then for the document image restoration, the extra constraint of the mixing matrix (positivity constraint) reduces the range of the possible rotation angle.

### 16/10
Fangchen:
1. According to Xhenis's experiments, SSIM is a better measure than SDR for image separation. For example, for different rotation angles, SSIM clearly reveals the better separation (bigger SSIM) for easy mixtures (small rotation angle) and worse separation for difficult mixtures.
2. BM3D and Nonlocal means are two denoisers that exploit non-local characteristics of images, and they lead to very fast separation (in terms of the estimated matrix). It's an important observation and could be one of the contributions of the paper.
3. Dictionary-learning doesn't have very good denoising performance here. Therefore it performs worse than BM3D and Nonlocal mean with or without flipping the image when we consider the real document mixing condition (positivity of the mixing matrix). Maybe we will use other dictionary learning methods? Or we can play with the parameters of the dictionary-learning method (the size of the dictionary, the value of the weigh, etc)?  
4. I changed the dataset based on which we learn the dictionary: I apply BM3D and/or Nonlocal mean denoiser with proper sigma, and I then learn the dictionary from the denoised dataset to do the separation. The result is comparable with the results of BM3D or Nonlocal.

### 26/10
Fangchen:
1. After the paper of ICASSP2021, Xhenis concentrates on the report now. The deadline for the report and the slides is 16 November.
2. Xhenis can use all the available materials (the monthly reports, the note of Notion, the ICASSP paper, and this note). 
3. After the report, Xhenis can work on the color image separation and more advanced image quality evaluation. 
4. All in a larger point of view, we could start to do some investigations on medical imaging.
5. On the research side, we can investigate more on dictionary learning and maybe the VGG network.

### 28/10
Xhenis:

1. I should adapt the structure of the report. Add Problem Statement, Motivation, Challenges in Introduction. Rename 'Mathematical Model'. Add 'Theoretical background' as a section.
2. Add a small description of the Lab. 
3. Justify why I did not address the application of medical images.
4. We should aim for the journal paper. The work on the report will be very useful. Although we need to be more convincing (more experiments on different sets, other metrics for evaluation).

## November 2020

### 12/11
Azeddine:
1. For the Ph.D. position, Prof. Faouzi Alaya Cheikh is applying a project that can potentially have the full grant. But we still going to apply for the semi-grand of USPN.
2. The stay of Norway-France can be discussed later for the Ph.D. position.
3. For the proposal, Xhenis should put Prof. Faouzi Alaya Cheikh as one of the co-supervisors. She should also complete the proposal. The research direction is so far too short and Xhenis should better explain the approach and the motivation behind it. She will also make the work plan (e.g. targeted conferences and journals) as shown in the previous proposals.
4. For the master report, Xhenis can add more mathematical details about the denoising methods to show her skills related to applied mathematics which can also break the monotony of the report. Xhenis will also put important things about each notion such that the report becomes more pedagogical.  
5. We should have more regular meetings each week. We will first of all have a meeting next Monday. We will then discuss what to do in the last three weeks.


### 16/11
During today's meeting, possible directions for the continuance of the internship were proposed:
1. Extend the research on color images.
2. Extend the experiments (using more images, more metrics to assess the quality of the separation, compare to previous state-of-the-art methods), in order to aim for a journal paper.
3. Propose a no-reference IQA, so we could potentially use real (non-synthesized) image mixtures for our algorithm.

A study of the current state-of-the-art methods for these cases should be conducted.

Also, a possible extension of the internship until January was discussed. Mr. Beghdadi will check which documents and needed for this procedure.

### 20/11
Administration:
1. Azeddine asks for information about the project in Norway.
2. Xhenis asks for information about the "convention de stage"
3. If Xhenis can not continue as an intern, she can be recruited as a part-time engineer assistant. The part-time is only for salary purposes in the remote working scenario.

Color image:
1. Xhenis mentioned something about RGBA channels. What is this A channel? What does the function Imageshow do for RGBA images?
2. There are very few references about color image separation which is good news because we are on a very new path of research.
3. However, we can always get inspired by other color image processing problems such as segmentation and restoration where the color space HSV and LAB are usually used.
4. As in the acquisition step, the color images are captured in RGB spaces, it's a natural idea to start investigations on RGB channels.
5. Working independently in each channel (RGB) is highly questionable as images are usually very correlated in these channels. Actually, the work on the different color space aim at "decorrelate" these channels.
6. Besides the bibliographic study, Xhenis can start doing some experiments with mixtures in RGB space and separation in different color spaces. These studies can give us insights into the performance of different color spaces in terms of the separation property.

 
### 24/11
Administration:
1. Xhenis talked to the administration office of the university and they informed her that it is not legal to extend an internship contract. So an option would be to hire her as a part-time assistant engineer. Possible start in January.
2. Mr. Beghdadi will discuss the possibility to do a CIFRE with the subject in blind color image separation (possible application to mammography).
3. Meanwhile Xhenis asked Mr. Feng and Mr. Beghdadi for recommendation letters to help her in the job search.

Color image:
1. Xhenis presented slides on color old documents and the separation on different channels using RGB and HSV color space.
2. Problems with scaling ambiguity and display of the images in their respective channels.
3. Xhenis needs to do a tutorial on color spaces and see which color spaces are more appropriate in segmentation, image quality enhancement (denoising, contrast enhancement). Add 'color section' accordingly to the ICASSP paper.
4. Eventually some comparison between previous existing methods and our method for BSS should be made if we want to aim for a journal paper.

### 27/11
Administration:
1. Azeddine gives his recommendation letter to Xhenis.
2. Azeddine asks about the CIFRE opportunity.
3. Xhenis provides the email addresses of the head of the master so that Azeddine can talk with him or her.

Color image:
1. Xhenis presents about color space and different applications (segmentation and denoising).
2. Xhenis corrects her first presentation by paying attention to the scaling issue of the estimated components.
3. Xhenis continue the research on color space in some existing papers and study the color image mixing model.
 
## December 2020
### 01/12
Color image:
1. Xhenis showed the display issue of HSV and LAB. The H channel in HSV colorspace has some block problem.
2. Xhenis thinks that most of the color image denoising algorithms are in RGB space.
3. Azeddien discussed the invertibility issue of the HSV-RGB transform.
4. Azeddine suggests the Xhenis uses some photos of text images to see if the block problem in HSV is due to the compression.
5. Fangchen proposes that Xhenis does a rehearsal for the scientific day's presentation.

### 08/12
Administration:
1. Xhenis wants to know the procedure for January but we're still waiting for some news.

Journal paper:
1. We extend the journal paper by adding content on color image processing
2. Xhenis wants to firstly fix the scaling problem before attacking the real-world data.
3. Azeddine proposes to use some clean images from one dataset as a reference for the separation evaluation of degraded images in the same dataset.
4. Or, we can just apply the developed method to some real-world images and just show the results without comparing them with other methods. 
5. Xhenis can now provide a skeleton of the journal paper and Azeddine will help with the organization. 

