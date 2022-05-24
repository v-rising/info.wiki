Type: AbilityGroupComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Exception exception = new System.Exception()

		exception..ctor("Conversion only supported in-editor") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AbilityGroupState>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.AbilityStateBuffer>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		ProjectM.AbilityGroupComponent/WeakAbilitiesArray abilitySlotPrefabs = this.AbilitySlotPrefabs

		System.Int32 length = abilitySlotPrefabs.Length

		if (length > 1)

		    syncedCollection.Include<ProjectM.AbilityGroupComboState>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityGroupComponent
	System.Void .ctor()
		ProjectM.AbilityGroupComponent/AbilitiesArray abilitiesArray = new ProjectM.AbilityGroupComponent/AbilitiesArray()

		abilitiesArray..ctor()
		this.AbilitySlots = abilitiesArray
		ProjectM.AbilityGroupComponent/WeakAbilitiesArray weakAbilitiesArray = new ProjectM.AbilityGroupComponent/WeakAbilitiesArray()

		weakAbilitiesArray..ctor()
		this.AbilitySlotPrefabs = weakAbilitiesArray

		base..ctor()
		return


