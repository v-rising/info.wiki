Type: ProjectM.UI.SpawnMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.SpawnMenuMapper/<>c
		ProjectM.UI.SpawnMenuMapper/<>c__DisplayClass15_0
		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.SpawnMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ButtonKeyValue
		Type: StunLocalization.LocalizedKeyValue
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ExitTime
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _ExitCountDown
		Type: System.Boolean
		Offset in Defining Type: 0x74
		Has Default: False

	Field: _IsQuickStartup
		Type: System.Boolean
		Offset in Defining Type: 0x75
		Has Default: False

	Field: _HasCompletedRotationCameraTutorial
		Type: System.Boolean
		Offset in Defining Type: 0x76
		Has Default: False

	Field: _StartDelayTimer
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _LocalUserAccessor
		Type: SingletonAccessor`1<ProjectM.Network.LocalUser>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C426C0
		Ram Offset 0x180c432c0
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
		File Offset 0x00C42700
		Ram Offset 0x180c43300
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C42CD0
		Ram Offset 0x180c438d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C42E80
		Ram Offset 0x180c43a80
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C42EC0
		Ram Offset 0x180c43ac0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0082C800
		Ram Offset 0x18082d400
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C43070
		Ram Offset 0x180c43c70
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C42780
		Ram Offset 0x180c43380
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00C43420
		Ram Offset 0x180c44020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00C43580
		Ram Offset 0x180c44180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00C43710
		Ram Offset 0x180c44310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000B34$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C42730
		Ram Offset 0x180c43330
		Virtual Method Slot: 65535
