Type: DashComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DashComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local7 = 0
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		System.Boolean boolean = .AddComponentData<ProjectM.Dash>()

		System.Boolean boolean2 = .AddComponentData<ProjectM.DashSpawn>()

		System.Boolean boolean3 = .AddComponentData<ProjectM.Age>()

		System.Boolean boolean4 = .AddComponentData<ProjectM.LifeTime>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DashComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Dash>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DashComponent
	System.Void .ctor()
		this.Speed = 1
		this.MinRange = 3
		this.MaxRange = 3
		this.Range = 3
		this.RotationMode = 1

		base..ctor()
		return


