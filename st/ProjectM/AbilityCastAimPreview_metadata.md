Type: ProjectM.AbilityCastAimPreview:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: AimPreviewPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SpecificAimPreviewTarget
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: AimPreviewInstance
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ShowForNonLocal
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False
