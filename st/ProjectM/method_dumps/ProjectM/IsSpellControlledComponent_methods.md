Type: IsSpellControlledComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.IsSpellControlledComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()
		System.Boolean local7 = modifiableBool._BaseValue

		System.Boolean boolean = .AddComponentData<ProjectM.IsSpellControlled>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IsSpellControlledComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.IsSpellControlled>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.IsSpellControlledComponent
	System.Void .ctor()

		base..ctor()
		return


