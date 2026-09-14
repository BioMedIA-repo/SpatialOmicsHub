# SpatialOmics
ST methods, a collection of literature reviews and code implementations.

## Table of Contents

- [Spatial Clustering & Spatial Trajectory Inference](#spatial-clustering--spatial-trajectory-inference)
- [Spatially Variable Gene Detection, Gene Expression Prediction & Generative Spatial Omics](#spatially-variable-gene-detection-gene-expression-prediction--generative-spatial-omics)
- [Cell Type Deconvolution & Cell-Cell Communication](#cell-type-deconvolution--cell-cell-communication)
- [Multi-Slice Alignment & Three-Dimensional Tissue Reconstruction](#multi-slice-alignment--three-dimensional-tissue-reconstruction)
- [Unified Frameworks & Spatial Multi-Omics Integration](#unified-frameworks--spatial-multi-omics-integration)
- [Benchmarks, Challenges & Future Directions](#benchmarks-challenges--future-directions)

### Spatial Clustering & Spatial Trajectory Inference

Methods for identifying spatial domains, cell types, and cellular niches, as well as methods for reconstructing continuous developmental or cell-state transitions from spatial measurements.

- Spatial clustering and spatial domain identification
- Spatial trajectory inference
- Spatial pseudotime and RNA velocity
- Optimal transport and population-level transition modeling
- Challenges in boundary preservation, spatial smoothing, uncertainty, and biological validation

### Spatially Variable Gene Detection, Gene Expression Prediction & Generative Spatial Omics

Methods for identifying spatially structured genes, predicting unmeasured molecular information, and generating synthetic spatial omics data.

- Spatially variable gene detection
- Global, local, periodic, and spatial-domain-specific expression patterns
- Gene expression prediction and spatial resolution enhancement
- Histology-based prediction and reference-assisted gene imputation
- Spatial transcriptomics simulation and virtual tissue generation
- Challenges in statistical calibration, reference mismatch, information leakage, and external generalization

### Cell Type Deconvolution & Cell-Cell Communication

Methods for estimating cell-type composition in mixed spatial locations and inferring potential intercellular communication from spatial organization and molecular relationships.

- Cell-type deconvolution
- Reference-based and reference-free approaches
- Probabilistic mapping, matrix factorization, and deep learning methods
- Spatial cell-cell communication inference
- Ligand-receptor relationships, spatial co-expression, and downstream target-gene evidence
- Challenges in uncertainty propagation and experimental validation

### Multi-Slice Alignment & Three-Dimensional Tissue Reconstruction

Methods for aligning serial tissue sections, reconstructing three-dimensional tissue architecture, and extending spatial omics analysis from two-dimensional sections to three-dimensional tissue structures.

- Multi-slice spatial registration
- Partial and diffeomorphic alignment
- Multimodal spatial correspondence
- Three-dimensional tissue reconstruction
- Virtual-section generation and downstream 3D spatial analysis
- Challenges in deformation modeling, resolution mismatch, tissue geometry, and anatomical validation

### Unified Frameworks & Spatial Multi-Omics Integration

Methods that integrate spatial transcriptomics with histology, proteomics, epigenomics, imaging, and other molecular modalities through task-specific or unified computational frameworks.

- Task-specific spatial multi-omics integration
- Paired and unpaired multimodal integration
- Cross-modality alignment and resolution reconciliation
- Spatial foundation models
- From task-specific integration to general spatial representations
- Challenges in modality heterogeneity, transferability, pretraining data, and causal modeling

### Benchmarks, Challenges & Future Directions

This section examines how spatial omics methods should be evaluated and summarizes the major theoretical, computational, and translational challenges facing the field.

- Dataset and benchmarking construction
- Synthetic data and virtual simulation
- Orthogonal validation and multiplexed measurements
- Lack of comprehensive biological ground truth
- Multimodal misalignment and spatial resolution mismatch
- Computational scalability for large spatial omics datasets
- The tradeoff between spatial smoothing and sharp tissue boundaries
- Uncertainty propagation across computational pipelines
- The gap between correlational inference and causal regulation
- Future directions in causal spatial omics, four-dimensional modeling, foundation models, virtual tissues, and clinical translation
