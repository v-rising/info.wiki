Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server
		ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Client

	Field: TickRateServer
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TickRateClient
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ServerTickEvent
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TargetFilterCondition
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: BoxSize
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x40
		Has Default: False

	Field: BoxOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: DamageParameters
		Type: ProjectM.DealDamageParameters_Editor
		Offset in Defining Type: 0x58
		Has Default: False

	Field: HealParameters
		Type: ProjectM.HealUtility/DealHealingParameters_Editor
		Offset in Defining Type: 0x88
		Has Default: False

	Field: SelfHealParameters
		Type: ProjectM.HealUtility/DealHealingParameters_Editor
		Offset in Defining Type: 0x98
		Has Default: False

	Field: AllyHitSequences
		Type: ProjectM.Sequencer.SequenceField[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: NonAllyHitSequences
		Type: ProjectM.Sequencer.SequenceField[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3E5A0
		Ram Offset 0x180d3f1a0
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
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
