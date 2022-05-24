Type: GetOwnerRotationComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerRotationComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single offsetDegreesClockwise = this.OffsetDegreesClockwise
		ulong local5 = 0
		ProjectM.GetRotationType type = this.Type
		ProjectM.GetOwnerRotationComponent/GetRotationSource rotationSource = this.RotationSource
		System.Boolean inverseRotation = this.InverseRotation

		System.Boolean boolean = .AddComponentData<ProjectM.GetOwnerRotation>()

		if (this.OnlyOnSpawn != False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.GetOwnerRotationOnlyOnSpawnTag>(entity) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerRotationComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)



	Generated Pseudocode:

	Declaring Type: ProjectM.GetOwnerRotationComponent
	System.Void .ctor()
		this.OnlyOnSpawn = True

		base..ctor()
		return


