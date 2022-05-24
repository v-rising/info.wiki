Type: ProjectM.WorldVFXSpawnAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: SpawnedVisualEffect
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: VFXSpawnTranslationOffsets
		Type: System.Collections.Generic.List`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: VFXSpawnScale
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpawnCooldownOffsetRange
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x34
		Has Default: False

	Field: SpawnCooldown
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A70FF0
		Ram Offset 0x184a71bf0
		Virtual Method Slot: 4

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
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A71210
		Ram Offset 0x184a71e10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A713A0
		Ram Offset 0x184a71fa0
		Virtual Method Slot: 65535
