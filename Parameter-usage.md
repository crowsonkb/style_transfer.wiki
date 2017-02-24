## Startup

`--init-image` supplies the image to use as the initial state in iteration 1. It is often set to be the same as the content image. If not specified, `style_transfer` will use a uniform noise initialization. The image is automatically resized to the same size and aspect ratio as the content image. If an initial image is specified that is close to a solution (i.e. you are resuming iteration) consider setting the step size (`-st`) to lower than the default 15 to prevent noise accumulation.

TODO: explain what this is good for.

## General rendering

`-i` (or `--iterations`) supplies the number of iterations to use. It takes multiple values, for example `-i 200 150 100` will perform 200 iterations at the first scale, 150 iterations at the second scale, and 100 iterations at all further scales. The default is 200 for the first scale and 100 for subsequent scales.

`-s` (or `--size`) supplies the size in pixels of the output image. The default is 256.

`--min-size` controls the size in pixels of the first and smallest rendering scale. The default is 182. Rendering will start at a scale no smaller than `--min-size` and continue through subsequent scales, each one sqrt(2) larger. That is, `-s 1024` will render at a scale of 256px followed by 362, 512, 724, and 1024 px. The next smallest scale, 181px, is excluded by `--min-size`=182. Content and init images will be resized smaller or larger to fit into a square of the current scale's size. Style images will be resized proportionally smaller but not larger unless `--style-scale-up` is specified. `style_transfer` will resize its internal state at the end of each scale to the new rendering scale, providing a high quality initial state for the new scale.

N.B.: If the initial scale is set to too much larger than 256, it may take more than the default 200 iterations to converge and you will want to raise the value of `-i`.

`-ss` (or `--style-scale`) TODO

`--style-scale-up` Allow scaling the style image up. TODO

`--tile-size` sets the maximum size of a rendering tile. The default is 512. It is recommended to set it no smaller than `--min-size`. If an image is bigger than the tile size it will be broken up into tiles which are rendered, potentially in parallel, on one or more available GPUs. The maximum GPU memory usage is controlled by the tile size, so it should be lowered if the image fails to fit into GPU memory.

## Optimizer

`-o` (or `--optimizer`) selects between the Adam and L-BFGS optimizers. The Adam optimizer is the default, and it tends to produce smoother but slightly less detailed images.

`-st` (or `--step-size`), valid for the Adam optimizer only, supplies the maximum amount the image may change per iteration. The default of 15 would let a pixel move from RGB (60, 60, 60) to RGB (75, 75, 75) at most (where 0 is black and 255 is white). In [jcjohnson/neural-style](https://github.com/jcjohnson/neural-style) it is referred to as the 'learning rate'. Lowering the step size will require more iterations to reach convergence but may provide a better quality render. Raising it will have the opposite effect and is not recommended. If an initial image is specified that is close to a solution (i.e. you are resuming iteration) consider setting the step size to lower than the default 15 to prevent noise accumulation.

`-sd` (or `--step-decay`) controls Adam's decrease of the step size over time. It takes two arguments, gamma and power, which are 0.05 and 0.5 by default. The formula for step size is st / (1 + gamma * i)^power, where 'st' is the starting value given by `--st` and 'i' is the step number (counting from 0). Lowering gamma will cause the step size to decay slower, while lowering power will cause the step size to decay *proportionately* less each step. 'i' is reset back to 0 every time rendering of a new scale starts.

For reference, with the default values step_size=15, gamma=0.05 and power=0.5, the step size starts at 15, reaches 6.12 at iteration 100, and reaches 4.52 on iteration 200. Also note that setting either gamma or power to 0 disables step size decay.

`--avg-window` controls Adam's averaging window size. This implementation of the Adam optimizer uses iterate averaging to reduce image noise. With the default of 20, each iterate displayed in the user interface and written to disk will be the mean of about the last 20 underlying iterates. Raising it will increase image smoothness at the expense of convergence speed; lowering it has the reverse effect.

## Loss function

`-cw` (or `--content-weight`) supplies a weighting factor that makes the render look more like the original content image and less stylized. The value may need to be adjusted from the default 0.05 to provide a similar visual content/style balance using a different model or set of content layers.

`-dw` (or `--dd-weight`) supplies the [Deep Dream](https://en.wikipedia.org/wiki/DeepDream) weighting factor. Reasonable values are 1x to 2x the content weight.

`-pw` (or `--p-weight`) applies a pixel magnitude constraint to the rendered image (a [p-norm](https://en.wikipedia.org/wiki/Norm_(mathematics)#p-norm) [regularizer](https://en.wikipedia.org/wiki/Regularization_(mathematics))). It works by penalizing pixels which are extremely far from medium gray, causing the optimizer to keep the pixel values roughly between RGB 0-255 to reduce this penalty. Increasing it from the default 2 can be helpful for Deep Dream, supplying more negative feedback to balance Deep Dream's positive feedback. It moderates Deep Dream's often-garish contrast and allows it to converge to a solution rather than diverging. Generally the higher the Deep Dream weight, the more you want to raise the p-norm weight from the default.

`-pp` (or `--p-power`) supplies the exponent ('p') for the p-norm regularizer. The default is 6. TODO

## Denoiser

`-d` (or `--denoiser`) selects between the default fast total variation denoiser and the more CPU-hungry but higher quality wavelet denoiser.

`-tw` (or `--tv-weight`) applies a spatial smoothness constraint ([total variation](https://en.wikipedia.org/wiki/Total_variation_denoising)) to the rendered image. It works by penalizing pixels which are more different from their neighbors, causing the optimizer to reduce this penalty. The default value of 5 is probably OK for most purposes. Lowering the value will result in a sharper, noisier image that takes more iterations to become smoother. Raising the value will result in a blurrier, smoother image that becomes more smooth after fewer iterations.

`-tp` (or `--tv-power`) supplies the exponent for the smoothness constraint. Reasonable values are 1-2.5, with lower values than the default 2 causing the smoothing to tend more toward preserving edges and creating flat patches of similar color.

`-wt` (or `--wt-type`) specifies which wavelet type to use for denoising. `style_transfer` uses [PyWavelets](http://www.pybytes.com/pywavelets/) as its discrete wavelet library, and there is a list of supported wavelet types [here](http://wavelets.pybytes.com). The default is `db4`.

`-ww` (or `--wt-weight`) specifies the wavelet denoising strength. The default is 15 and reasonable values are probably between 10 and 20.

`-wp` (or `--wt-power`) specifies the p-norm exponent for wavelet denoising. The denoiser works by applying an L1, L2, or custom exponent penalty to the detail coefficients. Setting this to 1 will perform [soft thresholding](http://www.numerical-tours.com/matlab/denoisingwav_1_wavelet_1d/#19) on the wavelet coefficients. Higher values tend to produce smoother results, though, and it is reasonable to set it as high as 3. The default is 2.5.

## Etc

`--content-layers` The default set is {`conv4_2`}.

`--style-layers` The default set is {`conv1_1`, `conv2_1`, `conv3_1`, `conv4_1`, `conv5_1`}.

`--dd-layers` The default set is empty.

etc.