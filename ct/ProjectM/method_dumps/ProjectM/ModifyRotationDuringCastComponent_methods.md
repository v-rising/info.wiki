Type: ModifyRotationDuringCastComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyRotationDuringCastComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.ModifyRotation postCastRotationData = this.PostCastRotationData
		System.Boolean snapToDirection = this.CastRotationData.SnapToDirection
		System.Boolean flipY = this.PostCastRotationData.Curve.FlipY
		ulong local8 = 0
		System.Boolean snapToAimOnCast = this.SnapToAimOnCast

		System.Boolean boolean = .AddComponentData<ProjectM.ModifyRotationDuringCast>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyRotationDuringCastComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyRotationDuringCastComponent
	System.Void .ctor()
		ulong local1 = 0
		this.SnapToAimOnCast = True
		this.CastRotationData = 
		this.CastRotationData.Curve.FlipY = 
		this.CastRotationData.PreviousTargetDirection = 
		this.CastRotationData.OffsetRotation = 
		this.PostCastRotationData = 
		this.PostCastRotationData.Curve.FlipY = 
		this.CastRotationData.SnapToDirection = local1
		this.PostCastRotationData.PreviousTargetDirection = 
		this.PostCastRotationData.OffsetRotation = 
		this.PostCastRotationData.SnapToDirection = local1

		base..ctor()
		return


