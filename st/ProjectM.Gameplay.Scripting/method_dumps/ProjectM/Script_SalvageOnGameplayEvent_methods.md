Type: Script_SalvageOnGameplayEvent


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_SalvageOnGameplayEvent
	ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray get_EventIds()
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray gameplayEventId_EditorArray = new ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray()

		gameplayEventId_EditorArray..ctor()
		ProjectM.GameplayEventId_Editor salvageEventId = this.SalvageEventId

		gameplayEventId_EditorArray.Add(salvageEventId) //(T item)
		return gameplayEventId_EditorArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_SalvageOnGameplayEvent
	System.Void AddEventId(ProjectM.GameplayEventId_Editor eventId)
		this.SalvageEventId = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_SalvageOnGameplayEvent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.GameplayEventId gameplayEventId = .Convert()
		ProjectM.ImpactEffectsMappingAsset impactMapping = this.ImpactMapping

		ProjectM.PrefabGUID prefabGUID = impactMapping.PrefabGUID
		ProjectM.Sequencer.SequenceField impactDefaultSequence = this.ImpactDefaultSequence

		ProjectM.SequenceGUID sequenceGUID = impactDefaultSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField screenshakeSequence = this.ScreenshakeSequence

		ProjectM.SequenceGUID sequenceGUID2 = screenshakeSequence.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.Script_SalvageOnGameplayEventData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_SalvageOnGameplayEvent
	System.Void .ctor()

		base..ctor()
		return


