Type: Script_CreateGameplayEventOnDamageDealt


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt
	ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray get_EventIds()
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray gameplayEventId_EditorArray = new ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray()

		gameplayEventId_EditorArray..ctor()
		ProjectM.GameplayEventId_Editor gameplayEventId = this.GameplayEventId

		gameplayEventId_EditorArray.Add(gameplayEventId) //(T item)
		return gameplayEventId_EditorArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt
	System.Void AddEventId(ProjectM.GameplayEventId_Editor eventId)
		this.GameplayEventId = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Boolean filterByEntityCategory = this.FilterByEntityCategory
		ProjectM.MainEntityCategory targetMainCategory = this.TargetMainCategory
		ProjectM.UnitCategory targetUnitCategory = this.TargetUnitCategory
		System.Boolean filterByUnitCategory = this.FilterByUnitCategory
		ulong local10 = 0

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealt
	System.Void .ctor()

		base..ctor()
		return


