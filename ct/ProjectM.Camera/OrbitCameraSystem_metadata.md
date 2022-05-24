Type: ProjectM.OrbitCameraSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.OrbitCameraSystem/OrbitInputs
		ProjectM.OrbitCameraSystem/CameraUpdateJob
		ProjectM.OrbitCameraSystem/<>c__DisplayClass7_0
		ProjectM.OrbitCameraSystem/ProjectM.<>c__DisplayClass_OrbitCameraJob

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OrbitCameraJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OrbitCameraJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0390D1D0
		Ram Offset 0x18390e3d0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0226D450
		Ram Offset 0x18226e650
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E0D380
		Ram Offset 0x181e0e580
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
		File Offset 0x0390D010
		Ram Offset 0x18390e210
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0390D200
		Ram Offset 0x18390e400
		Virtual Method Slot: 13

	Method: UpdateInputs:
		Accessibility: Private
		Return Type: ProjectM.OrbitCameraSystem/OrbitInputs
		File Offset 0x0390D740
		Ram Offset 0x18390e940
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0390D0C0
		Ram Offset 0x18390e2c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOrbitCameraJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0390D4D0
		Ram Offset 0x18390e6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OrbitCameraJob_RunWithoutJobSystem_000000A2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0390D070
		Ram Offset 0x18390e270
		Virtual Method Slot: 65535
