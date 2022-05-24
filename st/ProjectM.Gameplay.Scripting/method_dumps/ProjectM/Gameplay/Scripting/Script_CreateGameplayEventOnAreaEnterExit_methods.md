Type: Script_CreateGameplayEventOnAreaEnterExit


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single radius = this.Radius
		ulong local5 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		ProjectM.GameplayEventId gameplayEventId2 = .Convert()
		System.Single additionalExitRadius = this.AdditionalExitRadius
		ProjectM.Scripting.HitFilter targetHitFilter = this.TargetHitFilter
		System.Boolean exitOnDeath = this.ExitOnDeath

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_DataServer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_Entry>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit
	System.Void .ctor()
		this.Radius = 3
		this.AdditionalExitRadius = 0.5

		base..ctor()
		return


