Type: ProjectM.CheckInSunSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CheckInSunSystem/CloudRectangle
		ProjectM.CheckInSunSystem/CloudHit
		ProjectM.CheckInSunSystem/<>c__DisplayClass9_0
		ProjectM.CheckInSunSystem/<>c__DisplayClass9_1
		ProjectM.CheckInSunSystem/<>c__DisplayClass9_2
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudShadows
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_TransformCloudLights
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_GatherCloudHits
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_DynamicClouds
		ProjectM.CheckInSunSystem/ProjectM.<>c__DisplayClass_RayCast

	Static Field: SAFE_IN_CLOUD_THRESHOLD
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.85

	Field: _CloudManager
		Type: CloudManager
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CloudsRectangles
		Type: Unity.Collections.NativeList`1<ProjectM.CheckInSunSystem/CloudRectangle>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CloudHits
		Type: Unity.Collections.NativeList`1<ProjectM.CheckInSunSystem/CloudHit>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>TransformCloudShadows_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>TransformCloudShadows_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>TransformCloudLights_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>TransformCloudLights_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>GatherCloudHits_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>GatherCloudHits_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>DynamicClouds_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>DynamicClouds_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>RayCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _SingletonEntityQuery_Sun_8
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A6D860
		Ram Offset 0x182a6ea60
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A6D9A0
		Ram Offset 0x182a6eba0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A6DA00
		Ram Offset 0x182a6ec00
		Virtual Method Slot: 13

	Method: SetIfInSun:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A6EBF0
		Ram Offset 0x182a6fdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: characterEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sunMultiplier
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: sunAddition
			Type: System.Single
			Default Value: 
	Method: TransformCloud:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A6ED60
		Ram Offset 0x182a6ff60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: cloudCookie
			Type: ProjectM.CloudCookie
			Default Value: 
		Parameter 2:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
		Parameter 3:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 4:
			Name: lightRight
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: cloudRectanglesList
			Type: Unity.Collections.NativeList`1<ProjectM.CheckInSunSystem/CloudRectangle>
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
		File Offset 0x02A6CE30
		Ram Offset 0x182a6e030
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A6F2E0
		Ram Offset 0x182a704e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTransformCloudShadows_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A6F810
		Ram Offset 0x182a70a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTransformCloudLights_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A6F640
		Ram Offset 0x182a70840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGatherCloudHits_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A6F150
		Ram Offset 0x182a70350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDynamicClouds_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A6EFC0
		Ram Offset 0x182a701c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRayCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02A6F440
		Ram Offset 0x182a70640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000000FA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A6CD40
		Ram Offset 0x182a6df40
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TransformCloudShadows_RunWithoutJobSystem_00000103$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A6CDE0
		Ram Offset 0x182a6dfe0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TransformCloudLights_RunWithoutJobSystem_0000010C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A6CD90
		Ram Offset 0x182a6df90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GatherCloudHits_RunWithoutJobSystem_00000115$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A6CCF0
		Ram Offset 0x182a6def0
		Virtual Method Slot: 65535
