Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Pulverize:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Pulverize/Server

	Field: EmpowerBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PulverizeChance
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PulverizeDamage
		Type: ProjectM.DealDamageParameters
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Sequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x98
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3E030
		Ram Offset 0x180d3ec30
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
		File Offset 0x00D3E1A0
		Ram Offset 0x180d3eda0
		Virtual Method Slot: 65535
