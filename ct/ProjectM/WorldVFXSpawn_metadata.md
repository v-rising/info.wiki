Type: ProjectM.WorldVFXSpawn:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Field: SpawnedVisualEffect
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x10
		Has Default: False

	Field: VFXSpawnTranslationOffsets
		Type: Unity.Mathematics.float3[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SpawnCooldownOffsetRange
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SpawnCooldown
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Clone:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x02729100
		Ram Offset 0x18272a300
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
