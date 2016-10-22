## Startup

`--init` supplies the image to use as the initial state in iteration 1. It is often set to be the same as the content image. If not specified, `style_transfer` will use a uniform noise initialization. The image is automatically resized to the same size and aspect ratio as the content image.

`--state` supplies the optimizer internal state (last iterate, momentum, step count, etc.) to be loaded at the start of rendering. It can be used to continue rendering where an interrupted or completed render left off. `style_transfer` will automatically, on Ctrl-C or completion, save a `.state` file with the same name as the output image. Python 2 and Python 3 cannot load each other's states, and the Adam and L-BFGS optimizers cannot load each others' states.

TODO: explain what this is good for.

## General rendering

`-i` (or `--iterations`) supplies the number of iterations to use. It takes multiple values, for example `-i 200 150 100 -s 256 384 512 768` will perform 200 iterations at 256px, 150 iterations at 384px, and 100 iterations at all further scales. The default is 300, but you may want to lower it for scales past the first. The higher resolution the first scale is, the longer it will take to converge and values past 300 may be necessary.

`-s` (or `--size`) supplies the size in pixels of each subsequent rendering scale. Content and `--init` images will be resized smaller or larger to fit into a square of that size. Style images will be resized smaller but not larger. For best quality I recommend to start with a small size, such as 256px, and proceed upward doubling the size every two steps. For example, `-s 250 375 500 750 1000` will render at 250px followed by 375px etc. `style_transfer` will resize its internal state at the end of each scale to the new rendering scale, providing a high quality initial state for the new scale.

`-ss` (or `--style-scale`) TODO

`--style-scale-up` Allow scaling the style image up. TODO

## Optimizer

`-o` (or `--optimizer`) Selects between the Adam first-order (gradient-descent) optimizer and the L-BFGS second-order (Quasi-Newton) optimizer. The default is Adam since it is far better tested. L-BFGS also does not work well with Deep Dream without `--shift-loss` since Deep Dream can make the loss value become negative, which causes L-BFGS's line search to fail. L-BFGS probably needs slightly fewer iterations for similar results, produces lower-noise images without using averaging, and produces slightly sharper images with averaging. It may or may not, in the end, produce subjectively better quality images. L-BFGS can also be CPU-hungry at higher resolutions: the current implementation of the optimizer is limited to one CPU core and it can become bottlenecked.

`-st` (or `--step-size`) (*Adam only*) supplies the maximum amount the image may change per iteration. The default of 15 would let a pixel move from RGB (60, 60, 60) to RGB (75, 75, 75) at most (where 0 is black and 255 is white). In [jcjohnson/neural-style](https://github.com/jcjohnson/neural-style) it is referred to as the 'learning rate'. Lowering the step size will require more iterations to reach convergence but may provide a better quality render. Raising it will have the opposite effect and is not recommended.

`--avg-decay` To reduce image noise and reduce the dependence of the outcome on the final iteration, `style_transfer` computes each displayed and saved iterate as a weighted average of all prior iterates ("polynomial-decay averaging"). This parameter controls that weighting. At the lowest value of 0, `style_transfer` will apply an equal weight to all previous iterates, and the more the value is raised the more the averaging will be biased toward later iterates. Raising the value from the default of 1 (linear weight decay) will make the image require fewer iterations but may increase image noise. 0-3 is a reasonable range. L-BFGS is less noisy than Adam and can be used with a higher value (I'd recommend 3).

`--init-with-avg` By default, each new scale is initialized with the last non-averaged iterate from the previous scale, regardless of the averaging settings. Thus, averaging occurs only over the last scale. This option initializes each new scale with the last averaged iterate from the previous scale, which may or may not provide a better final result.

`--no-averaging` Disables averaging of successive iterates. Provides the fastest convergence to the final solution, at the cost of image noise. Adam looks far worse with this option than L-BFGS and it is not recommended to disable averaging while using Adam, except for debugging purposes.

`--shift-loss` adds the given value to the calculated loss. It can be used so that Deep Dream does not make the loss go negative, which allows L-BFGS to work better with Deep Dream.

## Loss function

`-cw` (or `--content-weight`) supplies a weighting factor that makes the render look more like the original content image and less stylized. The value may need to be adjusted from the default 0.05 to provide a similar visual content/style balance using a different model or set of content layers.

`-dw` (or `--dd-weight`) supplies the [Deep Dream](https://en.wikipedia.org/wiki/DeepDream) weighting factor. Reasonable values are 1x to 2x the content weight. If you are using L-BFGS, use `--shift-loss` to make sure the loss value does not go negative.

`-tw` (or `--tv-weight`) applies a spatial smoothness constraint ([total variation](https://en.wikipedia.org/wiki/Total_variation_denoising)) to the rendered image. It works by penalizing pixels which are more different from their neighbors, causing the optimizer to reduce this penalty. The default value of 0.5 is probably OK for most purposes. Lowering the value will result in a sharper, noisier image that takes more iterations to become smoother. Raising the value will result in a blurrier, smoother image that becomes more smooth after fewer iterations.

`-tp` (or `--tv-power`) supplies the exponent for the smoothness constraint. Reasonable values are 1.5-2.5, with lower values than the default 2 causing the smoothing to tend more toward preserving edges and creating flat patches of similar color.

`-pw` (or `--p-weight`) applies a pixel magnitude constraint to the rendered image (a [p-norm](https://en.wikipedia.org/wiki/Norm_(mathematics)#p-norm) [regularizer](https://en.wikipedia.org/wiki/Regularization_(mathematics))). It works by penalizing pixels which are extremely far from medium gray, causing the optimizer to keep the pixel values roughly between RGB 0-255 to reduce this penalty. Increasing it from the default 0.05 can be helpful for Deep Dream, supplying more negative feedback to balance Deep Dream's positive feedback. It moderates Deep Dream's often-garish contrast and allows it to converge to a solution rather than diverging. Generally the higher the Deep Dream weight, the more you want to raise the p-norm weight from the default.

`-pp` (or `--p-power`) supplies the exponent ('p') for the p-norm regularizer. The default is 6. TODO

`--content-layers` The default set is {`conv4_2`}.

`--style-layers` The default set is {`conv1_1`, `conv2_1`, `conv3_1`, `conv4_1`, `conv5_1`}.

`--dd-layers` The default set is empty.

etc.
