Type: ProjectM.Presentation.CloudCookieSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.CloudCookieSystem/<>c__DisplayClass4_0
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudShadows
		ProjectM.Presentation.CloudCookieSystem/ProjectM.Presentation.<>c__DisplayClass_TransformAndCullCloudLights

	Field: _Clouds
		Type: Unity.Collections.NativeList`1<ProjectM.CloudInProjectionSpace>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CloudCookieLight
		Type: ProjectM.CloudCookieLight
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>TransformAndCullCloudShadows_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>TransformAndCullCloudShadows_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>TransformAndCullCloudLights_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>TransformAndCullCloudLights_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_5
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_6
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0140A750
		Ram Offset 0x18140b350
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0140A7E0
		Ram Offset 0x18140b3e0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0140A820
		Ram Offset 0x18140b420
		Virtual Method Slot: 13

	Method: CalculateCloud:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01409E10
		Ram Offset 0x18140aa10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cloudCookie
			Type: ProjectM.CloudCookie
			Default Value: 
		Parameter 1:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
		Parameter 2:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 3:
			Name: lightRight
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: result
			Type: ProjectM.CloudInProjectionSpace
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0140A160
		Ram Offset 0x18140ad60
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0140B410
		Ram Offset 0x18140c010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTransformAndCullCloudShadows_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0140B740
		Ram Offset 0x18140c340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTransformAndCullCloudLights_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0140B570
		Ram Offset 0x18140c170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TransformAndCullCloudShadows_RunWithoutJobSystem_00000165$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0140A110
		Ram Offset 0x18140ad10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TransformAndCullCloudLights_RunWithoutJobSystem_0000016E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0140A0C0
		Ram Offset 0x18140acc0
		Virtual Method Slot: 65535
