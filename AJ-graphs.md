AJ graphs represent the structure of the cell medioapical surface in an off-lattice mesh. We employ a graph (V,E) to represent the neighborhood relationships among the vertices in the mesh. The mesh is initialized based on the measurements given by [[Hessian filters]]
{{http://journals.plos.org/ploscompbiol/article/figure/image?size=large&id=info:doi/10.1371/journal.pcbi.1004124.g005|foo}}

TestAJGraph

  typedef LocalMaximaGraphInitializer<FrameType,AJGraphType> AJVertexInitializer;

EndTest;

TestAJEdges
  INPUT objectnessImage,ajVertices;

  typedef VoronoiRegionsFilter<InputImage> VoronoiRegionExtractor;

  typedef LevelsetSuperVertexExtractor<VoronoiRegionExtractor> SuperVertexExtractor;

  typedef SupervertexAJEdgeInitializer<SuperVertexType,AJGraphType> AJEdgeInitializer;

EndTest
