Type: ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume/Server

	Field: InputType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PlacementCheckPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConvertSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: FailedConvertSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ConvertOutputs
		Type: ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry_Editor[]
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250FD60
		Ram Offset 0x182510f60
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
