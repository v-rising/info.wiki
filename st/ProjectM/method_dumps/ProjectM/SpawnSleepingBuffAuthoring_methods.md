Type: SpawnSleepingBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Boolean justSleeping = this.JustSleeping

		System.Boolean boolean = .AddComponentData<ProjectM.SpawnSleepingBuff>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.SpawnSleepingBuff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffAuthoring
	System.Void .ctor()

		base..ctor()
		return


