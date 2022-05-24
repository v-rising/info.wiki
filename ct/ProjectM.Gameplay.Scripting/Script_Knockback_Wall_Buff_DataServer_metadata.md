Type: ProjectM.Gameplay.Scripting.Script_Knockback_Wall_Buff_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: HitRadius
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: HitOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BuffDuration
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BuffType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: TriggerSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LastPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x1C
		Has Default: False
