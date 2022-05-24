Type: MountableAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.MountableAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent mountBuff = this.MountBuff

		System.Int32 guidHash = mountBuff.GuidHash

		System.Boolean boolean = mountBuff.AddComponentData<ProjectM.Mountable>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountableAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Mountable>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountableAuthoring
	System.Void .ctor()
		this.MaxSpeedRange = 1088421888
		this.MaxSpeedRange.y = 10
		this.AccelerationRange = 1082130432
		this.AccelerationRange.y = 6
		this.RotationRange = 1082130432
		this.RotationRange.y = 6

		base..ctor()
		return


