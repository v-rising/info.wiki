Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume/Server

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BuffType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConsumeSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ImpactDamage
		Type: ProjectM.DealDamageParameters_Editor
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AreaDamage
		Type: ProjectM.DealDamageParameters_Editor
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D413D0
		Ram Offset 0x180d41fd0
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
		File Offset 0x00D415C0
		Ram Offset 0x180d421c0
		Virtual Method Slot: 65535
