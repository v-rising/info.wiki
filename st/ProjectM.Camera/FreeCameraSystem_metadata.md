Type: ProjectM.FreeCameraSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.FreeCameraSystem/FreeInputs
		ProjectM.FreeCameraSystem/CameraUpdateJob
		ProjectM.FreeCameraSystem/<>c__DisplayClass10_0
		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_FreeCameraJob
		ProjectM.FreeCameraSystem/ProjectM.<>c__DisplayClass_RayCastTarget

	Field: _LastRealTime
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TimeScaleAccessor
		Type: SingletonAccessor`1<ProjectM.TimeScale>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>FreeCameraJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>FreeCameraJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>RayCastTarget_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>RayCastTarget_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E46E80
		Ram Offset 0x181e47a80
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E46F00
		Ram Offset 0x181e47b00
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E46F40
		Ram Offset 0x181e47b40
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01067070
		Ram Offset 0x181067c70
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x01E46C20
		Ram Offset 0x181e47820
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E46F90
		Ram Offset 0x181e47b90
		Virtual Method Slot: 13

	Method: UpdateInputs:
		Accessibility: Private
		Return Type: ProjectM.FreeCameraSystem/FreeInputs
		File Offset 0x01E47920
		Ram Offset 0x181e48520
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E46CD0
		Ram Offset 0x181e478d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFreeCameraJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E47470
		Ram Offset 0x181e48070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRayCastTarget_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E476E0
		Ram Offset 0x181e482e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FreeCameraJob_RunWithoutJobSystem_0000001D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E46C80
		Ram Offset 0x181e47880
		Virtual Method Slot: 65535
