Type: ModifyBloodDrainBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		local4 = local5

		System.Boolean boolean = .AddComponentData<ProjectM.ModifyBloodDrainBuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyBloodDrainBuffComponent
	System.Void .ctor()
		this.AffectBloodValue = True

		base..ctor()
		return


