Type: ProjectM.Terrain.BaseBlockVariantBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: BaseBlockTypeId
		Type: ProjectM.Terrain.BaseBlockTypeId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PrefabEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RotationOffset
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TranslationOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnRateFactor
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: get_Invalid:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BaseBlockVariantBuffer
		File Offset 0x028AC8E0
		Ram Offset 0x1828adae0
		Virtual Method Slot: 65535
