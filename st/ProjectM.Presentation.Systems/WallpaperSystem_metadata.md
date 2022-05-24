Type: ProjectM.Presentation.WallpaperSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.WallpaperSystem/WallpaperToInstantiate
		ProjectM.Presentation.WallpaperSystem/<>c__DisplayClass5_0
		ProjectM.Presentation.WallpaperSystem/<>c
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob4
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob5
		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_UpdatePreviews_LambdaJob0

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WallpapersToInstantiate
		Type: Unity.Collections.NativeList`1<ProjectM.Presentation.WallpaperSystem/WallpaperToInstantiate>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnUpdate_LambdaJob4_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob5_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>UpdatePreviews_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>UpdatePreviews_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_14
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _SingletonEntityQuery_SyncedServerDebugSettings_15
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AD23B0
		Ram Offset 0x180ad2fb0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AD2450
		Ram Offset 0x180ad3050
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AD2490
		Ram Offset 0x180ad3090
		Virtual Method Slot: 13

	Method: UpdatePreviews:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AD4E50
		Ram Offset 0x180ad5a50
		Virtual Method Slot: 65535

	Method: UpdateActive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AD46E0
		Ram Offset 0x180ad52e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: ownerEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
		Parameter 3:
			Name: currentStyleIndex
			Type: System.Byte
			Default Value: 
		Parameter 4:
			Name: targetStyleIndex
			Type: System.Byte
			Default Value: 
		Parameter 5:
			Name: orientationIndexOffset
			Type: System.Byte
			Default Value: 
		Parameter 6:
			Name: orientationsPerStyle
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: orientationId
			Type: ProjectM.WallpaperOrientation
			Default Value: 
		Parameter 8:
			Name: instanceBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer>
			Default Value: 
		Parameter 9:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 10:
			Name: entityCommandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
		Parameter 11:
			Name: styles
			Type: ProjectM.WallpaperStyles
			Default Value: 
		Parameter 12:
			Name: activeOverrideIndex
			Type: System.Byte
			Default Value: 
		Parameter 13:
			Name: overriddenOrientationId
			Type: ProjectM.WallpaperOrientation
			Default Value: 
		Parameter 14:
			Name: forceDamaged
			Type: System.Boolean
			Default Value: 
		Parameter 15:
			Name: wallpapersToInstantiate
			Type: Unity.Collections.NativeList`1<ProjectM.Presentation.WallpaperSystem/WallpaperToInstantiate>
			Default Value: 
	Method: GetRotation:
		Accessibility: Private
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x00AD1890
		Ram Offset 0x180ad2490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentRotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: orientationId
			Type: ProjectM.WallpaperOrientation
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <UpdatePreviews>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AD41A0
		Ram Offset 0x180ad4da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 2:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00AD1C50
		Ram Offset 0x180ad2850
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD3380
		Ram Offset 0x180ad3f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD34E0
		Ram Offset 0x180ad40e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD36E0
		Ram Offset 0x180ad42e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD38E0
		Ram Offset 0x180ad44e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD3B20
		Ram Offset 0x180ad4720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob5_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD3D60
		Ram Offset 0x180ad4960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdatePreviews_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD3FA0
		Ram Offset 0x180ad4ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000284$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AD1A70
		Ram Offset 0x180ad2670
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000028B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AD1AC0
		Ram Offset 0x180ad26c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000294$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AD1B10
		Ram Offset 0x180ad2710
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_0000029D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AD1B60
		Ram Offset 0x180ad2760
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob4_RunWithoutJobSystem_000002A6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AD1BB0
		Ram Offset 0x180ad27b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob5_RunWithoutJobSystem_000002AF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AD1C00
		Ram Offset 0x180ad2800
		Virtual Method Slot: 65535
