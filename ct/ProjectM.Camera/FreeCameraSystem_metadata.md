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
		File Offset 0x03907DD0
		Ram Offset 0x183908fd0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03907E50
		Ram Offset 0x183909050
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03907E90
		Ram Offset 0x183909090
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02849060
		Ram Offset 0x18284a260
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
		File Offset 0x03907B70
		Ram Offset 0x183908d70
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03907EE0
		Ram Offset 0x1839090e0
		Virtual Method Slot: 13

	Method: UpdateInputs:
		Accessibility: Private
		Return Type: ProjectM.FreeCameraSystem/FreeInputs
		File Offset 0x03908870
		Ram Offset 0x183909a70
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
		File Offset 0x03907C20
		Ram Offset 0x183908e20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFreeCameraJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x039083C0
		Ram Offset 0x1839095c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRayCastTarget_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x03908630
		Ram Offset 0x183909830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FreeCameraJob_RunWithoutJobSystem_0000001D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03907BD0
		Ram Offset 0x183908dd0
		Virtual Method Slot: 65535
