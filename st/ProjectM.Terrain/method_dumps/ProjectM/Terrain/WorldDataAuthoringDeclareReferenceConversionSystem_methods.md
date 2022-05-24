Type: WorldDataAuthoringDeclareReferenceConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldDataAuthoringDeclareReferenceConversionSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Terrain.WorldDataAuthoring>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldDataAuthoringDeclareReferenceConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldDataAuthoringDeclareReferenceConversionSystem
	System.Void <OnUpdate>b__0_0(ProjectM.Terrain.WorldDataAuthoring worldDataAuthoring)

		UnityEngine.GameObject gameObject = worldDataAuthoring.gameObject
		ProjectM.Terrain.WorldAsset worldAsset = worldDataAuthoring.WorldAsset

		base.DeclareAssetDependency(gameObject, worldAsset) //(GameObject target, Object dependsOn)

		UnityEngine.GameObject gameObject2 = worldDataAuthoring.gameObject
		ProjectM.Terrain.WorldAsset worldAsset2 = worldDataAuthoring.WorldAsset
		SurfacePalette surfacePalette = worldAsset2.SurfacePalette

		base.DeclareAssetDependency(gameObject2, surfacePalette) //(GameObject target, Object dependsOn)

		UnityEngine.GameObject gameObject3 = worldDataAuthoring.gameObject
		ProjectM.Terrain.WorldAsset worldAsset3 = worldDataAuthoring.WorldAsset
		SurfacePalette surfacePalette2 = worldAsset3.SurfacePalette
		ProjectM.ConversionSettingsAsset conversionSettings = surfacePalette2.ConversionSettings

		base.DeclareAssetDependency(gameObject3, conversionSettings) //(GameObject target, Object dependsOn)
		ProjectM.Terrain.WorldAsset worldAsset4 = worldDataAuthoring.WorldAsset
		SurfacePalette surfacePalette3 = worldAsset4.SurfacePalette
		ProjectM.ConversionSettingsAsset conversionSettings2 = surfacePalette3.ConversionSettings

		base.DeclareReferencedAsset(conversionSettings2) //(Object asset)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldDataAuthoringDeclareReferenceConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


