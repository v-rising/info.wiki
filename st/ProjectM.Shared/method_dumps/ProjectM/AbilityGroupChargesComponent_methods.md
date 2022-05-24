Type: AbilityGroupChargesComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupChargesComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 charges = this.Charges

		if (charges > 0)

		    System.Boolean boolean = .AddComponentData<ProjectM.AbilityChargesState>()
		    System.Single chargeUpTime = this.ChargeUpTime
		    ulong local8 = 0
		    System.Int32 charges2 = this.Charges
		    System.Boolean ignoreCooldownModifier = this.IgnoreCooldownModifier

		    System.Boolean boolean2 = .AddComponentData<ProjectM.AbilityChargesData>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupChargesComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AbilityChargesState>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupChargesComponent
	System.Void .ctor()

		base..ctor()
		return


