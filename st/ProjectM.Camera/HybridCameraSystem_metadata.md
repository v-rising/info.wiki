Type: ProjectM.HybridCameraSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.HybridCameraSystem/<>c
		ProjectM.HybridCameraSystem/<>c__DisplayClass4_0
		ProjectM.HybridCameraSystem/<>c__DisplayClass4_1
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_DestroyCameras
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_NewCamera
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_AddScreenShakes
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdatePlaybackCamera
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCamera
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraData
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_UpdateVolumeAnchor
		ProjectM.HybridCameraSystem/ProjectM.<>c__DisplayClass_WriteCameraShaderProperties

	Static Field: _Planes
		Type: UnityEngine.Plane[]
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _FrustrumPlanes
		Type: UnityEngine.Vector4[]
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _PlaybackSingletonAccessor
		Type: SingletonAccessor`1<ProjectM.CameraSweepPlaybackActive>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ClientDebugSettings
		Type: ProjectM.ClientDebugSettings
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>DestroyCameras_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>DestroyCameras_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>NewCamera_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>NewCamera_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>AddScreenShakes_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>AddScreenShakes_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>UpdatePlaybackCamera_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>UpdatePlaybackCamera_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>UpdateCamera_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>UpdateCamera_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>UpdateCameraData_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>UpdateCameraData_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>UpdateVolumeAnchor_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>UpdateVolumeAnchor_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>WriteCameraShaderProperties_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>WriteCameraShaderProperties_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E48DB0
		Ram Offset 0x181e499b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E48E00
		Ram Offset 0x181e49a00
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E48F40
		Ram Offset 0x181e49b40
		Virtual Method Slot: 13

	Method: ConstructFrustumPlanes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E47A90
		Ram Offset 0x181e48690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
		Parameter 1:
			Name: planeNormals
			Type: UnityEngine.Vector4[]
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
		File Offset 0x01E4AB00
		Ram Offset 0x181e4b700
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E47D10
		Ram Offset 0x181e48910
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDestroyCameras_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E49F20
		Ram Offset 0x181e4ab20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForNewCamera_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E4A0B0
		Ram Offset 0x181e4acb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForAddScreenShakes_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E49D50
		Ram Offset 0x181e4a950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdatePlaybackCamera_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E4A610
		Ram Offset 0x181e4b210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCamera_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E4A440
		Ram Offset 0x181e4b040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCameraData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E4A270
		Ram Offset 0x181e4ae70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateVolumeAnchor_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E4A7E0
		Ram Offset 0x181e4b3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForWriteCameraShaderProperties_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E4A970
		Ram Offset 0x181e4b570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 