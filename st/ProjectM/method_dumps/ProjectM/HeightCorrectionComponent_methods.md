Type: HeightCorrectionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		System.Boolean boolean = .AddComponentData<ProjectM.Height>()

		this.OnConvert()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Height>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HeightCorrectionComponent
	System.Void .ctor()

		base..ctor()
		return


