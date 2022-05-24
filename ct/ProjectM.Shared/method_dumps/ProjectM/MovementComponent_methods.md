Type: MovementComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.MovementComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 120 = 120

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier = modifiableFloat._Identifier

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()
		ulong local12 = 0

		System.Boolean boolean = entity.AddComponentData<ProjectM.Movement>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MovementComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Movement>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MovementComponent
	System.Void .ctor()
		this.Value = 7

		base..ctor()
		return


