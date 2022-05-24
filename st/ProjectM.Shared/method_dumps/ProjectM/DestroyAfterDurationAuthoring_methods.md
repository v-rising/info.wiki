Type: DestroyAfterDurationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyAfterDurationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.GameplayConditionGroupData_Editor_Parent condition = this.Condition
		ulong local5 = 0
		System.Single duration = this.Duration

		System.Int32 int32 = condition.Convert()

		System.Boolean boolean = .AddComponentData<ProjectM.DestroyAfterDuration>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyAfterDurationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.DestroyAfterDuration>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyAfterDurationAuthoring
	System.Void .ctor()

		base..ctor()
		return


