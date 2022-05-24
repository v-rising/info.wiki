Type: WallRoofOrnamentAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.WallRoofOrnamentAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> ornamentPrefab = this.OrnamentPrefab

		ProjectM.PrefabGUID prefabGUID = ornamentPrefab.GetPrefabGUID()
		System.Boolean countWallAsRoofOpening = this.CountWallAsRoofOpening

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.WallRoofOrnament>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.WallRoofOrnamentAuthoring
	System.Void .ctor()
		this.CountWallAsRoofOpening = True

		base..ctor()
		return


