Type: JumpFromCliffsTravelBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single height = this.Height
		System.Single maxSearchAngle = this.MaxSearchAngle
		ulong local7 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.JumpFromCliffsTravelBuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.JumpFromCliffsTravelBuff>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.LifeTime>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelBuffComponent
	System.Void .ctor()
		this.Height = 0.5
		this.MaxSearchAngle = 45

		base..ctor()
		return


