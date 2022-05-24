Type: BloodMoonBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffPrefab = this.BuffPrefab

		System.Int32 guidHash = buffPrefab.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.BloodMoonBuff>()
		ulong local8 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.BloodMoonBuffState>(entity, local8) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TakeDamageInSun>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonBuffComponent
	System.Void .ctor()

		base..ctor()
		return


