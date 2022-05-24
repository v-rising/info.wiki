Type: CastTimeComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CastTimeComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local6 = 0
		System.Boolean hideCastBar = this.HideCastBar

		System.Boolean boolean = .AddComponentData<ProjectM.AbilityCastTimeData>()

		if (this.HoldToCast != False)
		    ulong local9 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.AbilityHoldToCastData>(entity, local9) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastTimeComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AbilityCastTimeData>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastTimeComponent
	System.Void .ctor()
		this.CastTime = 1
		this.PostCastTime = 0.3

		base..ctor()
		return


