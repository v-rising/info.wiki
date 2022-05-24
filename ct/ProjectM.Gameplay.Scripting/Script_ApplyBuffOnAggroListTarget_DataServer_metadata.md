Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: NewBuffEntity
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RandomTarget
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ExcludeBuffTarget
		Type: System.Boolean
		Offset in Defining Type: 0x9
		Has Default: False

	Field: LowPrioBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OnFailGameplayEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x10
		Has Default: False
