Type: ProjectM.PreviewPlacementBuffSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.PreviewPlacementBuffSystem/TileModelData

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TileModelSpatialLookupMap
		Type: ProjectM.Tiles.TileModelSpatialLookupMap
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _RequiredPrefabs
		Type: Unity.Collections.NativeList`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ValidComponents
		Type: System.Collections.Generic.HashSet`1<Unity.Entities.ComponentType>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _DebugOffsetY
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_21
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020408B0
		Ram Offset 0x182041ab0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x020414D0
		Ram Offset 0x1820426d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02041530
		Ram Offset 0x182042730
		Virtual Method Slot: 13

	Method: ConvertPreviewOnDemand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: CreatePreview:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0203F7C0
		Ram Offset 0x1820409c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: buff
			Type: ProjectM.PreviewPlacementBuff
			Default Value: 
		Parameter 2:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
	Method: CreatePreviewForAttachedChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0203F0A0
		Ram Offset 0x1820402a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: existingEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: previewEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: checkedEntities
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
	Method: UpdatePreviewPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02042230
		Ram Offset 0x182043430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: buff
			Type: ProjectM.PreviewPlacementBuff
			Default Value: 
	Method: UpdatePreviewPositionsForAttachedChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02043130
		Ram Offset 0x182044330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityToMove
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: oldTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 2:
			Name: oldRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 3:
			Name: newTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 4:
			Name: newRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 5:
			Name: checkedEntities
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
	Method: GetPreviewPositionsForAttachedChildrenRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0203FFD0
		Ram Offset 0x1820411d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: oldTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 2:
			Name: oldRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 3:
			Name: newTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 4:
			Name: newRotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 5:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 6:
			Name: tileModelsToMove
			Type: Unity.Collections.NativeList`1<ProjectM.PreviewPlacementBuffSystem/TileModelData>
			Default Value: 
		Parameter 7:
			Name: checkedEntities
			Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
			Default Value: 
	Method: InstantiateNetworkedChildrenAndStripPreview:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02040610
		Ram Offset 0x182041810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: previewEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SpawnNetworkedPrefabChildrenRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02041970
		Ram Offset 0x182042b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: spawnedNestedEntities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: StripComponentsRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02041F70
		Ram Offset 0x182043170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: componentTypesResult
			Type: Unity.Collections.NativeList`1<Unity.Entities.ComponentType>
			Default Value: 
	Method: DestroyHiddenChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0203FD00
		Ram Offset 0x182040f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DestroyPreviewBuffPreview:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0203FEF0
		Ram Offset 0x1820410f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: previewBuff
			Type: ProjectM.PreviewPlacementBuff
			Default Value: 
	Method: DestroyCastleBuildingAttachedChildren:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0203FB40
		Ram Offset 0x182040d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: checkedEntities
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, System.Boolean>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02040800
		Ram Offset 0x182041a00
		Virtual Method Slot: 4
