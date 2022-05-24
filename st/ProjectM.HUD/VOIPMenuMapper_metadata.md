Type: ProjectM.UI.VOIPMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.VOIPMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.VOIPMenu
		Offset in Defining Type: 0x38
		Has Default: False

	Field: VOIPEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D8E50
		Ram Offset 0x1805d9a50
		Virtual Method Slot: 5

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D8FA0
		Ram Offset 0x1805d9ba0
		Virtual Method Slot: 6

	Method: ConnectClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005D8BA0
		Ram Offset 0x1805d97a0
		Virtual Method Slot: 65535

	Method: DisconnectClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005D8BF0
		Ram Offset 0x1805d97f0
		Virtual Method Slot: 65535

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
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D9120
		Ram Offset 0x1805d9d20
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__7_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005D9330
		Ram Offset 0x1805d9f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.VOIPMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x005D8C50
		Ram Offset 0x1805d9850
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x005D9500
		Ram Offset 0x1805da100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 