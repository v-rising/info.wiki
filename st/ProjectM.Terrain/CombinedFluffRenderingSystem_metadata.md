Type: ProjectM.Terrain.CombinedFluffRenderingSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_0
		ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_1
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateVisibility

	Static Field: IDEAL_COMBINED_VERTEX_COUNT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10000

	Static Field: INSTANCES_PER_BATCH
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: MAX_BATCHES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8192

	Static Field: MAX_INSTANCES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 524288

	Static Field: MAX_UPLOAD_BATCHES_PLAYER
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 128

	Static Field: MAX_UPLOAD_BATCHES_EDITOR
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1024

	Static Field: MAX_UPLOAD_INSTANCES_PLAYER
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8192

	Static Field: MAX_UPLOAD_INSTANCES_EDITOR
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 65536

	Static Field: PayloadBuffer
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: PayloadAllocationBuffer
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: FluffTransformBuffer
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: FluffVisibilityBuffer
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: _InstancedMeshToCombinedMesh
		Type: System.Collections.Generic.Dictionary`2<UnityEngine.Mesh,UnityEngine.Mesh>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InstancedMaterialToCombinedMaterial
		Type: System.Collections.Generic.Dictionary`2<UnityEngine.Material,UnityEngine.Material>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PayloadNativeArray
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffInstanceData>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PayloadAllocationNativeArray
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffUploadData>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _FluffVisibilityData
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _FreeIndexes
		Type: Unity.Collections.NativeQueue`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _PayloadComputeBuffer
		Type: UnityEngine.ComputeBuffer
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PayloadAllocationComputeBuffer
		Type: UnityEngine.ComputeBuffer
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _FullTransformBuffer
		Type: UnityEngine.ComputeBuffer
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _FullVisibilityComputeBuffer
		Type: UnityEngine.ComputeBuffer
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _UploadShader
		Type: UnityEngine.ComputeShader
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _AddQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _RemoveQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ReUploadQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _DisabledQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _LastAllocatedIndex
		Type: System.Int32
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _CombinedRenderMeshesForUpload
		Type: System.Collections.Generic.List`1<System.ValueTuple`2<Unity.Entities.ArchetypeChunk,Unity.Rendering.RenderMesh>>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _WorldTypeAccessor
		Type: SingletonAccessor`1<ProjectM.WorldTypeSingleton>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x108
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x120
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x138
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x140
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x150
		Has Default: False

	Field: <>SetDataOnUploads_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x158
		Has Default: False

	Field: <>UpdateVisibility_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>UpdateVisibility_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x170
		Has Default: False

	Method: CalculateInstancesInOneMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0180A1B0
		Ram Offset 0x18180adb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: meshVertexCount
			Type: System.Int32
			Default Value: 
	Method: GetUploadCounts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0180A740
		Ram Offset 0x18180b340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxUploadBatches
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxUploadInstances
			Type: System.Int32
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0180B360
		Ram Offset 0x18180bf60
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0180B7E0
		Ram Offset 0x18180c3e0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0180B8C0
		Ram Offset 0x18180c4c0
		Virtual Method Slot: 13

	Method: CombineMesh:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0180A1D0
		Ram Offset 0x18180add0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mesh
			Type: UnityEngine.Mesh
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: combinedMesh
			Type: UnityEngine.Mesh
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0180DE20
		Ram Offset 0x18180ea20
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0180A980
		Ram Offset 0x18180b580
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0180D3E0
		Ram Offset 0x18180dfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0180D5A0
		Ram Offset 0x18180e1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0180D770
		Ram Offset 0x18180e370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0180D940
		Ram Offset 0x18180e540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateVisibility_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0180DBB0
		Ram Offset 0x18180e7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000031C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0180A7A0
		Ram Offset 0x18180b3a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000325$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0180A7F0
		Ram Offset 0x18180b3f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_0000032E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0180A840
		Ram Offset 0x18180b440
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_00000337$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0180A890
		Ram Offset 0x18180b490
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetDataOnUploads_RunWithoutJobSystem_0000033F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0180A8E0
		Ram Offset 0x18180b4e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateVisibility_RunWithoutJobSystem_00000346$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0180A930
		Ram Offset 0x18180b530
		Virtual Method Slot: 65535
