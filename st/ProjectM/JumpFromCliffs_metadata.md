Type: ProjectM.JumpFromCliffs:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: LastTranslation
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: JumpDownTravelBuffPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: JumpUpBuffPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CheckAgainstMapFlags
		Type: ProjectM.Tiles.MapCollisionFlags
		Offset in Defining Type: 0x14
		Has Default: False

	Field: IsInJump
		Type: System.Boolean
		Offset in Defining Type: 0x15
		Has Default: False

	Field: AllowJump
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x16
		Has Default: False

	Field: BlockJump
		Type: ProjectM.ModifiableBool
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: MaxDot
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x20
		Has Default: False
