Type: ProjectM.Script_SalvageOnGameplayEvent:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:
		ProjectM.IOnGameplayEvent

	Nested Types:
		ProjectM.Script_SalvageOnGameplayEvent/Server
		ProjectM.Script_SalvageOnGameplayEvent/Client

	Field: SalvageEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ImpactMapping
		Type: ProjectM.ImpactEffectsMappingAsset
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ImpactDefaultSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ScreenshakeSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_EventIds:
		Accessibility: Public
		Return Type: ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray
		File Offset 0x02513AB0
		Ram Offset 0x182514cb0
		Virtual Method Slot: 8

	Method: AddEventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02489690
		Ram Offset 0x18248a890
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventId
			Type: ProjectM.GameplayEventId_Editor
			Default Value: 
	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025139E0
		Ram Offset 0x182514be0
		Virtual Method Slot: 7

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
