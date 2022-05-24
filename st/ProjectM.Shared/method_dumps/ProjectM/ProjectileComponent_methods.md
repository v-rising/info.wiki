Type: ProjectileComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single speed = this.Speed
		System.Single range = this.Range
		  = .
		range = local8
		range = speed
		range = local9

		System.Boolean boolean = .AddComponentData<ProjectM.Projectile>()
		speed = local13
		speed = local14

		System.Boolean boolean2 = .AddComponentData<ProjectM.SpellMovement>()
		ulong local18 = 0

		System.Boolean boolean3 = .AddComponentData<ProjectM.ProjectileDestroyData>(entity, local18) //(Entity entity, T componentData)
		ulong local21 = 0

		System.Boolean boolean4 = .AddComponentData<ProjectM.Age>(entity, local18) //(Entity entity, T componentData)
		System.Single overrideLifetime = this.OverrideLifetime

		if (overrideLifetime <= local21)
		endif
        

		System.Boolean boolean5 = .AddComponentData<ProjectM.LifeTime>(entity, local18) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger> dynamicBuffer = .AddBuffer<ProjectM.HitTrigger>(entity) //(Entity entity)

		System.Boolean boolean6 = .AddComponent<ProjectM.Velocity>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Exclude<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Exclude<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.ProjectileDestroyData>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.SpellMovement>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.LifeTime>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProjectileComponent
	System.Void .ctor()
		this.Speed = 10
		this.Range = 10
		this.CurveXLoops = 1
		this.SetRotationEveryFrame = True

		base..ctor()
		return


