# 前言

## 类名

esri/core/Accessor

## 子类

Action , AddressCandidate , ApplicationProperties , AreasAndLengthsParameters , AuthoringInfo , AuthoringInfoVisualVariable , Basemap , BasemapGalleryItem , BasemapGalleryViewModel , BasemapToggleViewModel , BufferParameters , Callout3D , Camera , ClosestFacilityParameters , ClosestFacilitySolveResult , Collection , ColorSlider , CompassViewModel , CoordinateConversionViewModel , Credential , DataFile , DataLayer , Date , DensifyParameters , DirectionsFeatureSet , DirectionsViewModel , DistanceParameters , Domain , Draw , DrawAction , Edges3D , Environment , ExpandViewModel , FeatureSet , FeatureTemplate , FeatureType , FeatureViewModel , Field , FindParameters , FindResult , Font , FullscreenViewModel , GPMessage , GeneralizeParameters , Geometry , Graphic , Ground , GroundView , HandleOwner , Handles , HeightModelInfo , HomeViewModel , IdentifyParameters , IdentifyResult , ImageMeshColor , ImageParameters , ImageServiceIdentifyParameters , ImageServiceIdentifyResult , InitialViewProperties , InitialViewProperties , JobInfo , KMLSublayer , LOD , LabelClass , Layer , LayerListViewModel , LayerView , LegendLayer , LengthsParameters , Lighting , LinearUnit , LocalBasemapsSource , LocateViewModel , Map , MapImage , MeshComponent , MosaicRule , NAMessage , NavigationToggleViewModel , OAuthInfo , OffsetParameters , ParameterValue , PixelBlock , PointCloudRenderer , PopupTemplate , PopupViewModel , Portal , PortalFolder , PortalGroup , PortalItem , PortalQueryParams , PortalQueryResult , PortalRating , PortalUser , Presentation , PrintParameters , PrintTemplate , PrintViewModel , ProjectParameters , Query , RasterData , RasterFunction , RelationParameters , Relationship , RelationshipQuery , Renderer , RouteParameters , RouteResult , ScaleBarViewModel , ScreenPoint , Search , SearchLayer , SearchLayerField , SearchViewModel , ServerInfo , ServiceAreaParameters , ServiceAreaSolveResult , SizeSlider , SketchViewModel , Slide , SpatialReference , StatisticDefinition , Sublayer , Symbol , Symbol3DLayer , Task , TemplateOptions , TileInfo , TileMatrixSet , TrackViewModel , TrimExtendParameters , UI , UnivariateColorSizeSlider , ValueMeshColor , View , ViewAnimation , Viewing , Viewpoint , WMSSublayer , WMTSStyle , WMTSSublayer , Widget , ZoomViewModel

## 产生时间

从4.0(ArcGIS API for JavaScript 4.0)版本开始有这个对象

## 说明

`Accessor`是一个抽象类，它促进对实例属性的访问，以及监视属性更改的机制。`Accessor`的每个子类都定义了可以直接访问或使用`get()`和`set()`方法访问的属性。可以使用`watch()`方法监视属性的更改。

> Accessor is an abstract class that facilitates the access to instance properties as well as a mechanism to watch for property changes. Every sub-class of Accessor defines properties that are directly accessible or by using the get() and set() methods. It is possible to watch for a property changes by using the watch() method.

## 可参考

- [指南 - 实现访问器](https://developers.arcgis.com/javascript/latest/guide/implementing-accessor/index.html)

- [指南 - 使用属性](https://developers.arcgis.com/javascript/latest/guide/working-with-props/index.html)

- [TypeScript设置](https://developers.arcgis.com/javascript/latest/guide/typescript-setup/index.html)