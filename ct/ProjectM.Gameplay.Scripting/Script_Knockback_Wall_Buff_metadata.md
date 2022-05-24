Type: ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff/Server

	Field: HitRadius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BuffDuration
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: HitOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BuffType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TriggerSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02511B40
		Ram Offset 0x182512d40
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
		File Offset 0x02511C50
		Ram Offset 0x182512e50
		Virtual Method Slot: 65535
