Type: ProjectM.TopdownCameraSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.TopdownCameraSystem/CameraUpdateJob
		ProjectM.TopdownCameraSystem/<>c__DisplayClass12_0
		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_UpdateCameraInputs
		ProjectM.TopdownCameraSystem/ProjectM.<>c__DisplayClass_TopdownCameraJob

	Field: _LastRealTime
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ZoomModifierSystem
		Type: ProjectM.Sequencer.ZoomModifierSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _FreezeMouseInputQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _TimeScaleAccessor
		Type: SingletonAccessor`1<ProjectM.TimeScale>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>UpdateCameraInputs_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>UpdateCameraInputs_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>TopdownCameraJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>TopdownCameraJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_1
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _SingletonEntityQuery_BuildMenuState_2
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0390F6F0
		Ram Offset 0x1839108f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0390F840
		Ram Offset 0x183910a40
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0390F880
		Ram Offset 0x183910a80
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E08C80
		Ram Offset 0x181e09e80
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02748AF0
		Ram Offset 0x182749cf0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0390F8D0
		Ram Offset 0x183910ad0
		Virtual Method Slot: 13

	Method: UpdateCameraInputs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03910270
		Ram Offset 0x183911470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cameraData
			Type: ProjectM.TopdownCamera
			Default Value: 
		Parameter 1:
			Name: freezeMouseInputs
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: cameraState
			Type: ProjectM.TopdownCameraState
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
		File Offset 0x0390F2D0
		Ram Offset 0x1839104d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateCameraInputs_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x039100A0
		Ram Offset 0x1839112a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTopdownCameraJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0390FE30
		Ram Offset 0x183911030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TopdownCameraJob_RunWithoutJobSystem_000000CD$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0390F280
		Ram Offset 0x183910480
		Virtual Method Slot: 65535
