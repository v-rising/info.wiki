Type: HealthBarHUDComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HealthBarHUDComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single healthAnimationTime = this.HealthAnimationTime
		healthAnimationTime = local4

		System.Boolean boolean = .AddComponentData<ProjectM.UI.HealthBarHUD>()
		ulong local10 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.AssignTeamColor>(entity, local10) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HealthBarHUDComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Health>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HealthBarHUDComponent
	System.Void .ctor()
		this.HealthAnimationTime = 0.125
		this.HealthAnimationDelay = 0.25

		base..ctor()
		return


