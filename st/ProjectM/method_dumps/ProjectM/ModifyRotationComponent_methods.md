Type: ModifyRotationComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyRotationComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.MinMaxValue activeTimeline = this.ActiveTimeline
		System.Single single = this.OffsetRotation.z
		  = activeTimeline * .
		ulong local18 = 0
		ulong local19 = 0

		if (local18 > local19)
		    System.Single single2 = this.OffsetRotation.z

		    [instruction error - managed method being called is null]
		      = single2.

		    ..ctor()
		else
		endif
        

		System.Boolean boolean = .AddComponentData<ProjectM.ModifyRotation>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyRotationComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyRotationComponent
	System.Void .ctor()
		this.Value = 1

		base..ctor()
		return


