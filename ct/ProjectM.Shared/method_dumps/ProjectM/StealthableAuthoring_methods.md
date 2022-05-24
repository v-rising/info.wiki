Type: StealthableAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.StealthableAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.Create()
		System.Boolean local10 = modifiableBool2._BaseValue

		ProjectM.ModifiableInt modifiableInt = ProjectM.ModifiableInt.Create()
		System.UInt16 _Identifier = modifiableInt._Identifier

		System.Boolean boolean = .AddComponentData<ProjectM.Stealthable>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StealthableAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Stealthable>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StealthableAuthoring
	System.Void .ctor()

		base..ctor()
		return


