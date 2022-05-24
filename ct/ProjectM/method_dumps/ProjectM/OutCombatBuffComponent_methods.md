Type: OutCombatBuffComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.OutCombatBuffComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single bloodDrainValue_WhileStandStill = this.BloodDrainValue_WhileStandStill
		ProjectM.ModificationId modificationId = this.ModificationId

		System.Boolean boolean = .AddComponentData<ProjectM.OutCombatBuff>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OutCombatBuffComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OutCombatBuffComponent
	System.Void .ctor()

		base..ctor()
		return


