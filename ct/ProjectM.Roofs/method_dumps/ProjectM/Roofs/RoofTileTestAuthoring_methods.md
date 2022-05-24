Type: RoofTileTestAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTileTestAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		UnityEngine.GameObject floorPrefab = this.FloorPrefab

		Unity.Entities.Entity entity = conversionSystem.TryGetPrimaryEntity(floorPrefab) //(Object uobject)
		UnityEngine.GameObject wallPrefab = this.WallPrefab

		Unity.Entities.Entity entity2 = conversionSystem.TryGetPrimaryEntity(wallPrefab) //(Object uobject)

		System.Boolean boolean = .AddComponentData<ProjectM.Roofs.RoofTestData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTileTestAuthoring
	System.Void .ctor()

		base..ctor()
		return


