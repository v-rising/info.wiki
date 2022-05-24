Type: TargetAoEComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoEComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local6 = 0
		local5 = local8
		local5 = local11
		local5 = local13
		  = .
		System.Boolean useRandomOffset = this.UseRandomOffset
		System.Boolean findValidPositionFromMax = this.FindValidPositionFromMax
		local4 = local7
		local10 = local12
		local4 = local9
		local4 = local14

		System.Boolean boolean = .AddComponentData<ProjectM.TargetAoE>()

		Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger> dynamicBuffer = .AddBuffer<ProjectM.HitTrigger>(entity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoEComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.TargetAoE>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TargetAoEComponent
	System.Void .ctor()
		this.MaxRange = 10
		this.MinTime = 1
		this.MaxTime = 2
		this.ThrowMaxHeightDiff = 6
		this.MapCollisionRadius = 0.25

		base..ctor()
		return


