Type: KnockbackComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.KnockbackComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Knockback>()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		System.Boolean boolean2 = .AddComponentData<ProjectM.Dash>()

		System.Boolean boolean3 = .AddComponentData<ProjectM.DashSpawn>()

		System.Boolean boolean4 = .AddComponentData<ProjectM.Age>()

		System.Boolean boolean5 = .AddComponentData<ProjectM.LifeTime>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.KnockbackComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Dash>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.LifeTime>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KnockbackComponent
	System.Void .ctor()
		this.Speed = 10
		this.Range = 5
		this.RotationMode = 2

		base..ctor()
		return


