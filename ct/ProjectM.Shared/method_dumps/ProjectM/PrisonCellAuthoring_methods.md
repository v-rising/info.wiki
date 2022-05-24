Type: PrisonCellAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PrisonCellAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> buff_PsychicForm = this.Buff_PsychicForm
		StunLocalization.LocalizationKey lKey_RequiresPsychicForm = this.LKey_RequiresPsychicForm

		ProjectM.PrefabGUID prefabGUID = buff_PsychicForm.GetPrefabGUID()

		System.Boolean boolean = .AddComponentData<ProjectM.PrisonCell>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrisonCellAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.PrisonCell>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrisonCellAuthoring
	System.Void .ctor()

		base..ctor()
		return


