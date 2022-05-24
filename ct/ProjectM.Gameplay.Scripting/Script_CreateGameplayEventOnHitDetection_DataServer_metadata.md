Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TargetMainCategory
		Type: ProjectM.MainEntityCategory
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetMaterialCategory
		Type: ProjectM.MaterialCategory
		Offset in Defining Type: 0x1
		Has Default: False

	Field: TargetHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x2
		Has Default: False

	Field: MultipleHits
		Type: System.Boolean
		Offset in Defining Type: 0x3
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x4
		Has Default: False
