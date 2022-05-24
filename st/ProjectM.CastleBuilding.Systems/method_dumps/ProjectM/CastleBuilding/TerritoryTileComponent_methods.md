Type: TerritoryTileComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryTileComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		UnityEngine.MeshRenderer mesh = this.Mesh

		Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(mesh) //(Component component)
		UnityEngine.MeshRenderer sideMesh = this.SideMesh

		Unity.Entities.Entity primaryEntity2 = conversionSystem.GetPrimaryEntity(sideMesh) //(Component component)

		System.Boolean boolean = .AddComponentData<ProjectM.CastleBuilding.TerritoryTile>()

		System.Boolean boolean2 = .AddComponentData<ProjectM.Presentation.ShaderProperty_DrawLine>()

		System.Boolean boolean3 = .AddComponentData<ProjectM.Presentation.ShaderProperty_IsAlly>()

		System.Boolean boolean4 = .AddComponentData<ProjectM.Presentation.ShaderProperty_IsAlly>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerritoryTileComponent
	System.Void .ctor()

		base..ctor()
		return


