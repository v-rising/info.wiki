Type: TutorialCompletePointAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TutorialCompletePointAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent linkedTutorialAchievement = this.LinkedTutorialAchievement
		System.Single triggerRange = this.TriggerRange

		System.Int32 guidHash = linkedTutorialAchievement.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.TutorialCompletePoint>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TutorialCompletePointAuthoring
	System.Void .ctor()

		base..ctor()
		return


