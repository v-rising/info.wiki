Type: ProjectM.GlobalWorldVFXInstanceSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.GlobalWorldVFXInstanceSystem/<>c__DisplayClass29_0

	Static Field: _MaxManagers
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 25

	Static Field: _UpdateFrequency
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.5

	Static Field: _MaxSpawnRange
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: _PositionAttribute
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _FrameRate
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 30

	Static Field: _SpawnAttribute
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _BoundsAttribute
		Type: UnityEngine.VFX.Utility.ExposedProperty
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _WorldVFXManagerParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _AddedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _UpdateQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _RemovedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: _ManagerIndexToNumEntitiesHashMap
		Type: Unity.Collections.NativeHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _ManagerIndexToVFXListIndex
		Type: Unity.Collections.NativeHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SpawnEventQueue
		Type: Unity.Collections.NativeList`1<ProjectM.DynamicWorldVFXSpawnEvent>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _BusyManagers
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _AvailableManagerIndices
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _OriginalManagerPrefabs
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _WorldVFXManagers
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _ManagedVFXSystems
		Type: System.Collections.Generic.List`1<UnityEngine.VFX.VisualEffect>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _ManagerEventAttributes
		Type: System.Collections.Generic.List`1<UnityEngine.VFX.VFXEventAttribute>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _MaxSpawnRangeSq
		Type: System.Single
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0486D1E0
		Ram Offset 0x18486dde0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0486DA80
		Ram Offset 0x18486e680
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0486DB20
		Ram Offset 0x18486e720
		Virtual Method Slot: 13

	Method: AddSpawns:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0486C9E0
		Ram Offset 0x18486d5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: elapsedTime
			Type: System.Single
			Default Value: 
	Method: RemoveSpawns:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0486DE10
		Ram Offset 0x18486ea10
		Virtual Method Slot: 65535

	Method: GetOrCreateWorldVFXManagerIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0486CD90
		Ram Offset 0x18486d990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vfxPrefab
			Type: UnityEngine.GameObject
			Default Value: 
	Method: GetFirstFreeIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0486CC00
		Ram Offset 0x18486d800
		Virtual Method Slot: 65535

	Method: SendSpawnEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0486E650
		Ram Offset 0x18486f250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnEvent
			Type: ProjectM.DynamicWorldVFXSpawnEvent
			Default Value: 
		Parameter 1:
			Name: playerPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0486CCA0
		Ram Offset 0x18486d8a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0486E9D0
		Ram Offset 0x18486f5d0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
