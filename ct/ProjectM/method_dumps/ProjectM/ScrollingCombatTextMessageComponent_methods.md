Type: ScrollingCombatTextMessageComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessageComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.ScrollingCombatTextMessage>()
		ulong local8 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.UI.ScrollingCombatText>(entity, local8) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessageComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ScrollingCombatTextMessage>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ScrollingCombatTextMessageComponent
	System.Void .ctor()

		base..ctor()
		return


