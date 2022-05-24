Type: GlobalCastleManagerAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCastleManagerAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.DynamicBuffer`1<ProjectM.GlobalCastleManagerBuffer> dynamicBuffer = .AddBuffer<ProjectM.GlobalCastleManagerBuffer>()
		ProjectM.WeakAssetReference`1<ProjectM.CastleIslandAuthoring> castleIslandPrefab = this.CastleIslandPrefab

		ProjectM.PrefabGUID prefabGUID = castleIslandPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> castleTeamPrefab = this.CastleTeamPrefab

		ProjectM.PrefabGUID prefabGUID2 = castleTeamPrefab.GetPrefabGUID()

		System.Boolean boolean = .AddComponentData<ProjectM.GlobalCastleManager>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCastleManagerAuthoring
	System.Void .ctor()

		base..ctor()
		return


