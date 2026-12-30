# DDAG-Net
Our work: DDAG-Net JSTARS_2027

Hyperspectral image classification with limited labeled
samples remains challenging because spatial dependencies
and spectral characteristics are often inadequately modeled and
integrated. To address this limitation, we propose a spatial–
spectral collaborative classification comprising three complementary
modules. First, a dual-dictionary discriminative learning
module constructs class-specific and globally shared dictionaries
and employs sparse coding to separate discriminative information
from shared background components. Channel attention
subsequently recalibrates the resulting features to emphasize
informative spectral channels and suppress redundancy. Second,
a dynamic graph evolution module captures spatial dependencies
by representing superpixels as graph nodes. The initial graph
topology is constructed from dual-dictionary sparse features
and adaptively updated through dynamic graph convolution.
Laplacian regularization and spatial attention are incorporated
to enhance spatial continuity and reduce salt-and-pepper noise
in classification maps. Finally, a spatial–spectral adaptive fusion
module projects pixel-level spectral features and superpixel-level
spatial features into a unified feature space. A learnable fusion
layer combines the aligned spectral and spatial features for
classification. Experiments on four public hyperspectral datasets
demonstrate that the proposed framework consistently outperforms
representative competing methods under limited training
samples. Ablation studies further validate the effectiveness of
the three modules. These results demonstrate that integrating
discriminative sparse representations, adaptive spatial dependency
modeling, and spatial–spectral feature fusion improves
classification performance and robustness when labeled samples
are scarce. The code will be made available at https://github.com/HSI-classification/DDAG_Net.
