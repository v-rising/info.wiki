Type: RoofTileAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTileAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Roofs.RoofCategoryType roofCategory = this.RoofCategory
		ProjectM.Roofs.TileBlobRootType tileBlobType = this.TileBlobType
		ProjectM.Terrain.OrthogonalRotation rotationOffset = this.RotationOffset

		System.Boolean boolean = .AddComponentData<ProjectM.Roofs.RoofTileData>()

		System.Boolean boolean2 = .AddComponent<ProjectM.Roofs.RoofInstanceTypeId>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTileAuthoring
	System.Void .ctor()

		base..ctor()
		return


