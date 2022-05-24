Type: Script_EvenSpreadCluster


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> clusterAsset = this.ClusterAsset
		ulong local5 = 0

		ProjectM.PrefabGUID prefabGUID = clusterAsset.GetPrefabGUID()
		System.Single offsetAngle = this.OffsetAngle
		System.Single local9 = offsetAngle * 0.017453292
		System.Single randomAngle = this.RandomAngle
		System.Single local11 = randomAngle * 0.017453292
		System.Int32 count = this.Count
		System.Boolean individualRandom = this.IndividualRandom
		System.Boolean useAimDirection = this.UseAimDirection
		System.Boolean alwaysMaxRange = this.AlwaysMaxRange
		System.Boolean onSpawn = this.OnSpawn
		local9 = local11
		System.Boolean onDestroy = this.OnDestroy

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.EvenSpreadCluster_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster
	System.Void .ctor()
		this.Count = 3
		this.UseAimDirection = True
		this.OnDestroy = True

		base..ctor()
		return


