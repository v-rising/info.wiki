Type: EnergyComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.EnergyComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		System.Single maxEnergy = this.MaxEnergy
		System.UInt16 _Identifier = modifiableFloat._Identifier

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier2 = modifiableFloat2._Identifier

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier3 = modifiableFloat3._Identifier

		System.Boolean boolean = .AddComponentData<ProjectM.Energy>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EnergyComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Energy>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EnergyComponent
	System.Void .ctor()
		this.MaxEnergy = 100

		base..ctor()
		return


