## The note for the conference paper icassp2021:
- We consider the image separation problem in the determined scenarios with the linear stationary mixing model.
- ICA methods use some higher-order statistics to search for independent components, therefore, can not work for Gaussian sources. We know that some image sources can be close to Gaussian distribution.
- Another criterion for image separation in the literature is the sparsity (SCA, GMCA) in the spatial domain or some transformed domain (wavelet, DCT, etc).   
- As an alternative to the independence criteria, the sparsity-based methods can work for Gaussian and non-Gaussian sources.
- We show through the plug-and-play that other more sophisticated approaches that capture the image characteristics can also be used for separation, along with the decorrelation constraint.
- We show the separation results by using Wavelet, TV, BM3D, and non-local mean denoiser. Wavelet and TV denoiser in the proposed framework is equivalent to some existing separation approaches. But BM3D and non-local mean denoiser have never been used for separation before. 
- Compared to Wavelet and TV denoiser, BM3D and non-local (especially BM3D) lead to faster separation (in terms of the evaluation of the estimated mixing matrix).
- We show the possibility of integrating some learning-based approaches in the framework. We show the results of using the dictionary-learning-based denoiser.  
- The advantage of learning approaches is that they're naturally more adapted for a certain class of images.
- We apply the proposed separation framework for the application of the old document restoration problem. 
- The dictionary learning-based method for this problem is that it is more rapid, especially in hard mixing conditions.

## Experiments:
- Illustration of the used denoisers: wavelet, TV, BM3D, Non-local mean, and dictionary-learning denoiser for old document with artificial Gaussian noise. We illustrate the smoothing effect when the chosen sigma is larger than the real one (or for clean images).
- In the general cases (not limited to old document images), comparison of the used denoiser for separation task. The difference may be their convergence speed. These experiments can be performed using different mixing matrix with different mixing levels. Normally, when the mixing level is high, more iterations are needed.
- For the document image problem, do we have extra constraints on the mixing matrix? If yes, in these particular conditions, we illustrate the separation performance of different denoisers. The difference may also be the convergence speed.
- For dictionary-learning denoiser, we can use only one dictionary. But we need to show that flipping one of the sources is better.

## Concrete experiments for the paper:
### Illustration: Mixed document images and separation results of one of the proposed method (e.g. dictionary-learning) in the first iterations.

### Xp1: The choosing of sigma
- For one method (e.g. BM3D)
- Use different fixed sigma (the value doesn't change from the beginning to the end) and do the comparison.
- Compare also with variant sigma (the value changes from big to small)
- We evaluate the separation as a function of the iterations (concentrate on the first few iterations). Evaluation method: mixing matrix evaluation, SSIM, etc
- In the end, we fix the strategy of choosing sigma

### Xp2: Different mixing angle
- We compare between the different angles of mixing in a general case (not limited document images)
- We stick to one separation method (e.g. BM3D)
- We evaluate the separation as a function of the iterations

### Xp3: Document image separation
- We choose one fixed mixing angle adapted to document images
- We fix the sigma strategy
- We evaluate the separation as a function of the iterations
- We compare between different methods (ICA, SCA, Wavelet, TV, BM3D, Nonlocal, dictionary-learning flip and non-flip)


