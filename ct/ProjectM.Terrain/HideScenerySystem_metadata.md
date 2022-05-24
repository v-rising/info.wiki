Type: ProjectM.Terrain.HideScenerySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.HideScenerySystem/CheckIfBlockedJob
		ProjectM.Terrain.HideScenerySystem/CheckIfNoLongerBlockedJob
		ProjectM.Terrain.HideScenerySystem/<>c__DisplayClass9_0
		ProjectM.Terrain.HideScenerySystem/ProjectM.Terrain.<>c__DisplayClass_GetAndConvertBlockersToWorldSpace

	Field: _DisabledSceneryObjectsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EnabledSceneryObjectsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _BlockersQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DisabledSceneryObjectsChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _LastFrameDependency
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Barrier
		Type: Unity.Entities.EntityCommandBufferSystem
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _GlobalCounter
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032E5A10
		Ram Offset 0x1832e6c10
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032E5D20
		Ram Offset 0x1832e6f20
		Virtual Method Slot: 13

	Method: GetAllBlockerAabbs:
		Accessibility: Private
		Return Type: Unity.Collections.NativeArray`1<Unity.Physics.Aabb>
		File Offset 0x032E5740
		Ram Offset 0x1832e6940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
