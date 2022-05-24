Type: TeleportBuffAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Boolean setCameraRotationOnTeleport = this.SetCameraRotationOnTeleport

		System.Boolean boolean = .AddComponentData<ProjectM.TeleportBuff>(entity, local4) //(Entity entity, T componentData)

		System.Boolean boolean2 = .AddComponentData<ProjectM.Age>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TeleportBuff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffAuthoring
	System.Void .ctor()
		this.Duration = 1
		this.SetCameraRotationOnTeleport = True

		base..ctor()
		return


