Type: ImprisonedBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> teleportBuffPrefab = this.TeleportBuffPrefab

		ProjectM.PrefabGUID prefabGUID = teleportBuffPrefab.GetPrefabGUID()

		System.Boolean boolean = .AddComponentData<ProjectM.ImprisonedBuff>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ImprisonedBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


