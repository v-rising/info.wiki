Type: BakedTerrainDeclareReferenceConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrainDeclareReferenceConversionSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Terrain.BakedTerrain>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrainDeclareReferenceConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrainDeclareReferenceConversionSystem
	System.Void <OnUpdate>b__0_0(ProjectM.Terrain.BakedTerrain terrain)

		UnityEngine.GameObject gameObject = terrain.gameObject
		ProjectM.Terrain.TerrainTileMapData rawTerrain = terrain.RawTerrain

		base.DeclareAssetDependency(gameObject, rawTerrain) //(GameObject target, Object dependsOn)

		UnityEngine.GameObject gameObject2 = terrain.gameObject
		ProjectM.Terrain.TerrainTileMapData rawTerrain2 = terrain.RawTerrain
		SurfacePalette surfacePalette = rawTerrain2.SurfacePalette

		base.DeclareAssetDependency(gameObject2, surfacePalette) //(GameObject target, Object dependsOn)

		UnityEngine.GameObject gameObject3 = terrain.gameObject
		ProjectM.Terrain.TerrainTileMapData rawTerrain3 = terrain.RawTerrain
		SurfacePalette surfacePalette2 = rawTerrain3.SurfacePalette
		ProjectM.ConversionSettingsAsset conversionSettings = surfacePalette2.ConversionSettings

		base.DeclareAssetDependency(gameObject3, conversionSettings) //(GameObject target, Object dependsOn)
		ProjectM.Terrain.TerrainTileMapData rawTerrain4 = terrain.RawTerrain
		SurfacePalette surfacePalette3 = rawTerrain4.SurfacePalette
		ProjectM.ConversionSettingsAsset conversionSettings2 = surfacePalette3.ConversionSettings

		base.DeclareReferencedAsset(conversionSettings2) //(Object asset)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BakedTerrainDeclareReferenceConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


