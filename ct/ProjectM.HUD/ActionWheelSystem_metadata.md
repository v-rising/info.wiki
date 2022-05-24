Type: ProjectM.UI.ActionWheelSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ActionWheelSystem/<>c__DisplayClass12_0
		ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.UI.ActionWheelSystem/ProjectM.UI.<>c__DisplayClass_GetLocalUser_LambdaJob0

	Field: _ActionWheel
		Type: ProjectM.UI.ActionWheel
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EmoteWheel
		Type: ProjectM.UI.ActionWheel
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ActionWheelDataList
		Type: System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _EmoteWheelDataList
		Type: System.Collections.Generic.List`1<ProjectM.UI.ActionWheelData>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>GetLocalUser_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>GetLocalUser_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_42
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02557930
		Ram Offset 0x182558b30
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02557B10
		Ram Offset 0x182558d10
		Virtual Method Slot: 6

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02557C40
		Ram Offset 0x182558e40
		Virtual Method Slot: 13

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025556B0
		Ram Offset 0x1825568b0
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
		File Offset 0x02555980
		Ram Offset 0x182556b80
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: DoAction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02555540
		Ram Offset 0x182556740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: actionType
			Type: ProjectM.UI.ActionWheelData/ActionType
			Default Value: 
		Parameter 2:
			Name: exitOnSameForm
			Type: System.Boolean
			Default Value: False
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025579E0
		Ram Offset 0x182558be0
		Virtual Method Slot: 9

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02555820
		Ram Offset 0x182556a20
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__7_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02557ED0
		Ram Offset 0x1825590d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: canvasBase
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: <OnUpdate>b__7_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02557F40
		Ram Offset 0x182559140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: canvasBase
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02557400
		Ram Offset 0x182558600
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02558110
		Ram Offset 0x182559310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02558270
		Ram Offset 0x182559470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetLocalUser_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02557FB0
		Ram Offset 0x1825591b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetLocalUser_LambdaJob0_RunWithoutJobSystem_0000150B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025573B0
		Ram Offset 0x1825585b0
		Virtual Method Slot: 65535
