Type: ProjectM.PreviewPlacementBuff:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PreviewEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: EditingEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TransformingEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BlueprintPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PreviewPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PlacementMode
		Type: ProjectM.PlacementMode
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Rotation
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MouseWorldPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MouseWorldPositionPlayerPlaneTerrainProjection
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: LastSnappedPosition
		Type: System.Nullable`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LastRotation
		Type: System.Nullable`1<UnityEngine.Quaternion>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: AutoSnapToPoints
		Type: System.Boolean
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: AutoSnapToGrid
		Type: System.Boolean
		Offset in Defining Type: 0x6D
		Has Default: False

	Method: CreatePreviewSequence:
		Accessibility: Public
		Return Type: ProjectM.PreviewPlacementSequence
		File Offset 0x020433A0
		Ram Offset 0x1820445a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: blueprintPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: previewInstance
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: isPlacementValid
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 