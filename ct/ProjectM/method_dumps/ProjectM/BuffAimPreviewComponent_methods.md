Type: BuffAimPreviewComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffAimPreviewComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent aimPreview = this.AimPreview
		ulong local5 = 0

		System.Int32 guidHash = aimPreview.GuidHash
		ProjectM.PrefabGuidComponent dataSource = this.DataSource
		System.Boolean showForNonLocal = this.ShowForNonLocal
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(dataSource, local11) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent dataSource2 = this.DataSource

		    System.Int32 guidHash2 = dataSource2.GuidHash
		else
		    ulong local16 = 0

		    [instruction error - managed method being called is null]
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.BuffAimPreview>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffAimPreviewComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffAimPreviewComponent
	System.Void .ctor()

		base..ctor()
		return


