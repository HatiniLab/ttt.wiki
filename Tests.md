
class Image;
class Tissue;
class Frame;
class Clip;

class TimeLapse;

TimeLapseMapper<FrameFunctor>

TimeLapseReducer<FrameFunctor>

DeconvolutionFunctor<TInputImage,TOutputImage>

TestTimelapseBasedProcessing

  INPUT  TimeLapse observedTimeLapse;
  OUTPUT TimeLapse estimatedTimeLapse;

  typedef RichardsonLucyDeconvolutionFunctor<TimeLapse::FrameType> FrameDeconvoluter;
  TimeLapseMapper<FrameDeconvoluter> deconvolutionMapper;
  deconvolutionMapper.map(observedTimeLapse,estimatedTimeLapse);

  typedef HessianFunctor<Timelapse::FrameType> FrameHessian;
  typedef HessianFunctor::HessianType HessianType;

  TimeLapseMapper<FrameHessian> frameHessianMapper;
  HessianTimeLapse frameHessian;
  deconvolutionMapper.map(estimatedTimeLapse,frameHessian);

  TimeLapseMapper<PlatenessHessian> framePlatenessMapper;
  TimeLapseMapper<VertexnessHessian> frameVertexnessMapper;

  TimeLapseMapper<AJGraphInitializer> frameTissueInitializationMapper;
  TimeLapseMapper<HessianAJEdgeInference> frameAJEdgeInferenceMapper;

  TimeLapseMapper<CellGraphInitializer> ajGraphToCellGraphMapper;

  TimelapseBinaryMapper<CellCorrespondenceBinaryFunctor> cellCorrespondenceMapper;

  SumReducer<TimeLapse::FrameType> reducer;

  FrameType frame = reducer.reduce(estimatedTimeLapse);

EndTest

TestFrameDeconvoluter;
....
EndTest

TestDiffusion
  typedef
EndTest

TestObjectFilters

  FrameType inputImage;
  HessianType ouputImage;

  typedef itk::ImageToHessianImageFilter<FrameType,HessianType> HessianCalculator;

  typedef ttt::HessianToHessianMeasurementImageFilter<PlatenessFunctorType> PlatenessFunctor;

  typedef ttt::HessianToHessianMeasurementImageFilter<VertexnessFunctorType> PlatenessFunctor;

  HessianCalculator --> PlatenessFunctor

                        VertexnessFunctor
EndTest;

TestAJGraph

  typedef LocalMaximaGraphInitializer<FrameType,AJGraphType> AJVertexInitializer;

EndTest;

TestAJEdges
  INPUT objectnessImage,ajVertices;

  typedef VoronoiRegionsFilter<InputImage> VoronoiRegionExtractor;

  typedef LevelsetSuperVertexExtractor<VoronoiRegionExtractor> SuperVertexExtractor;

  typedef SupervertexAJEdgeInitializer<SuperVertexType,AJGraphType> AJEdgeInitializer;

EndTest

TestCellGraph
  typedef AJGraphToCellGraph<SuperVertexType,AJGraphType> AJGraphToCellGraph;
EndTest

TestCellCorrespondences
  typedef AJGraphToCellGraph
EndTest
