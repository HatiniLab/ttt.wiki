#Introduction
Hessian filters measure second order spatial derivatives around voxels. The eigenvalue analysis of the Hessian Matrix provides a local base to represent changes in local intensity. According to the magnitude of the eigenvalues, different structures are defined:
1. Blobs
2. Plates
3. Tubes

#Blob Detection.
Blobdetectiontest
#Plate Detection. Medial surfaces.
Platedetectiontest
#Tube Detection. Medial axis.
Tubedetectiontest
# Multiscale detection
MultiscaleDetectionTest
Diffusion based feature enhancement
Anisotropic diffusion
Plate/Tube enhancing diffusion
PlateEnhancementDiffusionTest


TestObjectFilters

  FrameType inputImage;
  HessianType ouputImage;

  typedef itk::ImageToHessianImageFilter<FrameType,HessianType> HessianCalculator;

  typedef ttt::HessianToHessianMeasurementImageFilter<PlatenessFunctorType> PlatenessFunctor;

  typedef ttt::HessianToHessianMeasurementImageFilter<VertexnessFunctorType> PlatenessFunctor;

  HessianCalculator --> PlatenessFunctor

                        VertexnessFunctor
EndTest;
