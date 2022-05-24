Type: PropertyBagRegistry


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.PropertyBagRegistry
	static System.Void Initialize()
		Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag projectM_Terrain_ChunkBlocksetLookup_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag()

		projectM_Terrain_ChunkBlocksetLookup_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag/BaseBlockLookup_Property baseBlockLookup_Property = new Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag/BaseBlockLookup_Property()

		baseBlockLookup_Property..ctor()

		projectM_Terrain_ChunkBlocksetLookup_PropertyBag.AddProperty<ProjectM.Terrain.BaseBlockLookup>(baseBlockLookup_Property) //(Property`2 property)
		Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag/FullTileTypeLookup_Property fullTileTypeLookup_Property = new Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag/FullTileTypeLookup_Property()

		fullTileTypeLookup_Property..ctor()

		projectM_Terrain_ChunkBlocksetLookup_PropertyBag.AddProperty<ProjectM.Terrain.TileTypeLookup>(fullTileTypeLookup_Property) //(Property`2 property)
		Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag/BaseTileTypeLookup_Property baseTileTypeLookup_Property = new Unity.Properties.Generated.ProjectM_Terrain_ChunkBlocksetLookup_PropertyBag/BaseTileTypeLookup_Property()

		baseTileTypeLookup_Property..ctor()

		projectM_Terrain_ChunkBlocksetLookup_PropertyBag.AddProperty<ProjectM.Terrain.TileTypeLookup>(baseTileTypeLookup_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.ChunkBlocksetLookup>(projectM_Terrain_ChunkBlocksetLookup_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag projectM_Terrain_BaseBlockLookup_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag()

		projectM_Terrain_BaseBlockLookup_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag/BaseBlocks_Property baseBlocks_Property = new Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag/BaseBlocks_Property()

		baseBlocks_Property..ctor()

		projectM_Terrain_BaseBlockLookup_PropertyBag.AddProperty<Unity.Collections.NativeHashMap`2<System.UInt32,Unity.Entities.Entity>>(baseBlocks_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.BaseBlockLookup>(projectM_Terrain_BaseBlockLookup_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.Unity_Collections_NativeHashMap_2_System_UInt32_Unity_Entities_Entity__PropertyBag unity_Collections_NativeHashMap_2_System_UInt32_Unity_Entities_Entity__PropertyBag = new Unity.Properties.Generated.Unity_Collections_NativeHashMap_2_System_UInt32_Unity_Entities_Entity__PropertyBag()

		unity_Collections_NativeHashMap_2_System_UInt32_Unity_Entities_Entity__PropertyBag..ctor()

		Unity.Properties.PropertyBag.Register<Unity.Collections.NativeHashMap`2<System.UInt32,Unity.Entities.Entity>>(unity_Collections_NativeHashMap_2_System_UInt32_Unity_Entities_Entity__PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag projectM_Terrain_TileTypeLookup_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag()

		projectM_Terrain_TileTypeLookup_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/PersistentTileTypeByIndex_Property persistentTileTypeByIndex_Property = new Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/PersistentTileTypeByIndex_Property()

		persistentTileTypeByIndex_Property..ctor()

		projectM_Terrain_TileTypeLookup_PropertyBag.AddProperty<Unity.Collections.NativeArray`1<ProjectM.Terrain.BlockCornerConfiguration>>(persistentTileTypeByIndex_Property) //(Property`2 property)
		Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/TypeToIndex_Property typeToIndex_Property = new Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/TypeToIndex_Property()

		typeToIndex_Property..ctor()

		projectM_Terrain_TileTypeLookup_PropertyBag.AddProperty<Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16>>(typeToIndex_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.TileTypeLookup>(projectM_Terrain_TileTypeLookup_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.Unity_Collections_NativeArray_1_ProjectM_Terrain_BlockCornerConfiguration__PropertyBag unity_Collections_NativeArray_1_ProjectM_Terrain_BlockCornerConfiguration__PropertyBag = new Unity.Properties.Generated.Unity_Collections_NativeArray_1_ProjectM_Terrain_BlockCornerConfiguration__PropertyBag()

		if (constant105 == 0)
		endif
        

		unity_Collections_NativeArray_1_ProjectM_Terrain_BlockCornerConfiguration__PropertyBag..ctor()

		Unity.Properties.PropertyBag.Register<Unity.Collections.NativeArray`1<ProjectM.Terrain.BlockCornerConfiguration>>(unity_Collections_NativeArray_1_ProjectM_Terrain_BlockCornerConfiguration__PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.Unity_Collections_NativeHashMap_2_ProjectM_Terrain_BlockCornerConfiguration_System_UInt16__PropertyBag unity_Collections_NativeHashMap_2_ProjectM_Terrain_BlockCornerConfiguration_System_UInt16__PropertyBag = new Unity.Properties.Generated.Unity_Collections_NativeHashMap_2_ProjectM_Terrain_BlockCornerConfiguration_System_UInt16__PropertyBag()

		unity_Collections_NativeHashMap_2_ProjectM_Terrain_BlockCornerConfiguration_System_UInt16__PropertyBag..ctor()

		Unity.Properties.PropertyBag.Register<Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16>>(unity_Collections_NativeHashMap_2_ProjectM_Terrain_BlockCornerConfiguration_System_UInt16__PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorBinding_PropertyBag projectM_Terrain_TerrainEditorBinding_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorBinding_PropertyBag()

		projectM_Terrain_TerrainEditorBinding_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorBinding_PropertyBag/TerrainEditor_Property terrainEditor_Property = new Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorBinding_PropertyBag/TerrainEditor_Property()

		terrainEditor_Property..ctor()

		projectM_Terrain_TerrainEditorBinding_PropertyBag.AddProperty<ProjectM.Terrain.TerrainEditorWindowBinding>(terrainEditor_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.TerrainEditorBinding>(projectM_Terrain_TerrainEditorBinding_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorWindowBinding_PropertyBag projectM_Terrain_TerrainEditorWindowBinding_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorWindowBinding_PropertyBag()

		projectM_Terrain_TerrainEditorWindowBinding_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorWindowBinding_PropertyBag/TerrainEntity_Property terrainEntity_Property = new Unity.Properties.Generated.ProjectM_Terrain_TerrainEditorWindowBinding_PropertyBag/TerrainEntity_Property()

		terrainEntity_Property..ctor()

		projectM_Terrain_TerrainEditorWindowBinding_PropertyBag.AddProperty<Unity.Entities.Entity>(terrainEntity_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.TerrainEditorWindowBinding>(projectM_Terrain_TerrainEditorWindowBinding_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.Unity_Entities_Entity_PropertyBag unity_Entities_Entity_PropertyBag = new Unity.Properties.Generated.Unity_Entities_Entity_PropertyBag()

		unity_Entities_Entity_PropertyBag..ctor()
		Unity.Properties.Generated.Unity_Entities_Entity_PropertyBag/Index_Property index_Property = new Unity.Properties.Generated.Unity_Entities_Entity_PropertyBag/Index_Property()

		index_Property..ctor()

		unity_Entities_Entity_PropertyBag.AddProperty<System.Int32>(index_Property) //(Property`2 property)
		Unity.Properties.Generated.Unity_Entities_Entity_PropertyBag/Version_Property version_Property = new Unity.Properties.Generated.Unity_Entities_Entity_PropertyBag/Version_Property()

		version_Property..ctor()

		unity_Entities_Entity_PropertyBag.AddProperty<System.Int32>(version_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<Unity.Entities.Entity>(unity_Entities_Entity_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_BlocksetAsset_PropertyBag projectM_Terrain_BlocksetAsset_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_BlocksetAsset_PropertyBag()

		projectM_Terrain_BlocksetAsset_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_BlocksetAsset_PropertyBag/RawBlockset_Property rawBlockset_Property = new Unity.Properties.Generated.ProjectM_Terrain_BlocksetAsset_PropertyBag/RawBlockset_Property()

		rawBlockset_Property..ctor()

		projectM_Terrain_BlocksetAsset_PropertyBag.AddProperty<ProjectM.Terrain.BlockSetData>(rawBlockset_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.BlocksetAsset>(projectM_Terrain_BlocksetAsset_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_TerrainPrefab_PropertyBag projectM_Terrain_TerrainPrefab_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_TerrainPrefab_PropertyBag()

		projectM_Terrain_TerrainPrefab_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_TerrainPrefab_PropertyBag/Prefab_Property prefab_Property = new Unity.Properties.Generated.ProjectM_Terrain_TerrainPrefab_PropertyBag/Prefab_Property()

		prefab_Property..ctor()

		projectM_Terrain_TerrainPrefab_PropertyBag.AddProperty<ProjectM.Terrain.TerrainTileMapData>(prefab_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.TerrainPrefab>(projectM_Terrain_TerrainPrefab_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldAssetData_PropertyBag projectM_Terrain_ManagedWorldAssetData_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldAssetData_PropertyBag()

		projectM_Terrain_ManagedWorldAssetData_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldAssetData_PropertyBag/SurfacePalette_Property surfacePalette_Property = new Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldAssetData_PropertyBag/SurfacePalette_Property()

		surfacePalette_Property..ctor()

		projectM_Terrain_ManagedWorldAssetData_PropertyBag.AddProperty<SurfacePalette>(surfacePalette_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.ManagedWorldAssetData>(projectM_Terrain_ManagedWorldAssetData_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldZoneData_PropertyBag projectM_Terrain_ManagedWorldZoneData_PropertyBag = new Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldZoneData_PropertyBag()

		projectM_Terrain_ManagedWorldZoneData_PropertyBag..ctor()
		Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldZoneData_PropertyBag/ProjectionMatrix_Property projectionMatrix_Property = new Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldZoneData_PropertyBag/ProjectionMatrix_Property()

		projectionMatrix_Property..ctor()

		projectM_Terrain_ManagedWorldZoneData_PropertyBag.AddProperty<Unity.Mathematics.float4x4>(projectionMatrix_Property) //(Property`2 property)
		Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldZoneData_PropertyBag/MapTexture_Property mapTexture_Property = new Unity.Properties.Generated.ProjectM_Terrain_ManagedWorldZoneData_PropertyBag/MapTexture_Property()

		mapTexture_Property..ctor()

		projectM_Terrain_ManagedWorldZoneData_PropertyBag.AddProperty<UnityEngine.Texture2D>(mapTexture_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<ProjectM.Terrain.ManagedWorldZoneData>(projectM_Terrain_ManagedWorldZoneData_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag unity_Mathematics_float4x4_PropertyBag = new Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag()

		unity_Mathematics_float4x4_PropertyBag..ctor()
		Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c0_Property c0_Property = new Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c0_Property()

		c0_Property..ctor()

		unity_Mathematics_float4x4_PropertyBag.AddProperty<Unity.Mathematics.float4>(c0_Property) //(Property`2 property)
		Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c1_Property c1_Property = new Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c1_Property()

		c1_Property..ctor()

		unity_Mathematics_float4x4_PropertyBag.AddProperty<Unity.Mathematics.float4>(c1_Property) //(Property`2 property)
		Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c2_Property c2_Property = new Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c2_Property()

		c2_Property..ctor()

		unity_Mathematics_float4x4_PropertyBag.AddProperty<Unity.Mathematics.float4>(c2_Property) //(Property`2 property)
		Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c3_Property c3_Property = new Unity.Properties.Generated.Unity_Mathematics_float4x4_PropertyBag/c3_Property()

		c3_Property..ctor()

		unity_Mathematics_float4x4_PropertyBag.AddProperty<Unity.Mathematics.float4>(c3_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<Unity.Mathematics.float4x4>(unity_Mathematics_float4x4_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag unity_Mathematics_float4_PropertyBag = new Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag()

		unity_Mathematics_float4_PropertyBag..ctor()
		Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/x_Property x_Property = new Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/x_Property()

		x_Property..ctor()

		unity_Mathematics_float4_PropertyBag.AddProperty<System.Single>(x_Property) //(Property`2 property)
		Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/y_Property y_Property = new Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/y_Property()

		y_Property..ctor()

		unity_Mathematics_float4_PropertyBag.AddProperty<System.Single>(y_Property) //(Property`2 property)
		Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/z_Property z_Property = new Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/z_Property()

		z_Property..ctor()

		unity_Mathematics_float4_PropertyBag.AddProperty<System.Single>(z_Property) //(Property`2 property)
		Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/w_Property w_Property = new Unity.Properties.Generated.Unity_Mathematics_float4_PropertyBag/w_Property()

		w_Property..ctor()

		unity_Mathematics_float4_PropertyBag.AddProperty<System.Single>(w_Property) //(Property`2 property)

		Unity.Properties.PropertyBag.Register<Unity.Mathematics.float4>(unity_Mathematics_float4_PropertyBag) //(ContainerPropertyBag`1 propertyBag)
		return


