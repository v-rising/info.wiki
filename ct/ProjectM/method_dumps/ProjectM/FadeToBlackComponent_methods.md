Type: FadeToBlackComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.CurveReference curve = this.Curve
		System.Single maxPadding = this.ActiveTimeline.MaxPadding

		System.Boolean boolean = .AddComponentData<ProjectM.FadeToBlack>()

		if (this.ManualFade != False)
		    System.Single manualFadeDurationIn = this.ManualFadeDurationIn
		    ulong local11 = 0
		    manualFadeDurationIn = local10

		    System.Boolean boolean2 = .AddComponentData<ProjectM.FadeToBlack_Manual>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		if (this.ManualFade != False)

		    syncedCollection.Include<ProjectM.FadeToBlack_Manual>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeToBlackComponent
	System.Void .ctor()

		base..ctor()
		return


