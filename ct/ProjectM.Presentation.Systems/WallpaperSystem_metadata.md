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
		File Offset 0x021FEAA0
		Ram Offset 0x1821ffca0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021FEB40
		Ram Offset 0x1821ffd40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021FEB80
		Ram Offset 0x1821ffd80
		Virtual Method Slot: 13

	Method: UpdatePreviews:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02201540
		Ram Offset 0x182202740
		Virtual Method Slot: 65535

	Method: UpdateActive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02200DD0
		Ram Offset 0x182201fd0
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
		File Offset 0x021FDF80
		Ram Offset 0x1821ff180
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <UpdatePreviews>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02200890
		Ram Offset 0x182201a90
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
		File Offset 0x021FE340
		Ram Offset 0x1821ff540
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FFA70
		Ram Offset 0x182200c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FFBD0
		Ram Offset 0x182200dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FFDD0
		Ram Offset 0x182200fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FFFD0
		Ram Offset 0x1822011d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob4_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02200210
		Ram Offset 0x182201410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob5_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02200450
		Ram Offset 0x182201650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdatePreviews_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02200690
		Ram Offset 0x182201890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000284$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021FE160
		Ram Offset 0x1821ff360
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_0000028B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021FE1B0
		Ram Offset 0x1821ff3b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000294$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021FE200
		Ram Offset 0x1821ff400
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_0000029D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021FE250
		Ram Offset 0x1821ff450
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob4_RunWithoutJobSystem_000002A6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021FE2A0
		Ram Offset 0x1821ff4a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob5_RunWithoutJobSystem_000002AF$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021FE2F0
		Ram Offset 0x1821ff4f0
		Virtual Method Slot: 65535
