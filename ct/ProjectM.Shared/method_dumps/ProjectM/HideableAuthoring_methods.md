Type: HideableAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.HideableAuthoring
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.HideableAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Hideable>(entity, local4) //(Entity entity, T componentData)

		if (this.CopyFromAttachParent != False)
		    ulong local6 = 0

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Hideable_CopyFromAttachParent>(entity, local6) //(Entity entity, T componentData)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HideableAuthoring
	System.Void .ctor()

		base..ctor()
		return


