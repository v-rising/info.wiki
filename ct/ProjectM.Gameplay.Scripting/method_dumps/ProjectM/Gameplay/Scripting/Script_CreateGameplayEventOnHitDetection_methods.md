Type: Script_CreateGameplayEventOnHitDetection


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection
	ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray get_EventIds()
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray gameplayEventId_EditorArray = new ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray()

		gameplayEventId_EditorArray..ctor()
		ProjectM.GameplayEventId_Editor gameplayEventId = this.GameplayEventId

		gameplayEventId_EditorArray.Add(gameplayEventId) //(T item)
		return gameplayEventId_EditorArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection
	System.Void AddEventId(ProjectM.GameplayEventId_Editor eventId)
		this.GameplayEventId = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Scripting.HitFilter targetHitFilter = this.TargetHitFilter
		ProjectM.MainEntityCategory targetMainCategory = this.TargetMainCategory
		ProjectM.MaterialCategory targetMaterialCategory = this.TargetMaterialCategory
		System.Boolean multipleHits = this.MultipleHits

		ProjectM.GameplayEventId gameplayEventId = .Convert()

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection_DataServer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection
	System.Void .ctor()

		base..ctor()
		return


