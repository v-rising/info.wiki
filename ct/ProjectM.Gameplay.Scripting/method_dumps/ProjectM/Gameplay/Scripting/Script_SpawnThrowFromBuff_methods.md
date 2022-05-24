Type: Script_SpawnThrowFromBuff


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowFromBuff
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent clusterPrefab = this.ClusterPrefab
		ulong local5 = 0

		System.Int32 guidHash = clusterPrefab.GuidHash
		System.Single offsetAngle = this.OffsetAngle
		System.Single local9 = offsetAngle * 0.017453292
		System.Single randomAngle = this.RandomAngle
		System.Single local11 = randomAngle * 0.017453292
		System.Int32 count = this.Count
		System.Boolean individualRandom = this.IndividualRandom
		System.Boolean alwaysMaxRange = this.AlwaysMaxRange
		local9 = local11

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.SpawnThrowFromBuff_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowFromBuff
	System.Void .ctor()
		this.Count = 3

		base..ctor()
		return


