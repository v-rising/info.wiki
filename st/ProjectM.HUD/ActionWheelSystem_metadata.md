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
		File Offset 0x00D80670
		Ram Offset 0x180d81270
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D80850
		Ram Offset 0x180d81450
		Virtual Method Slot: 6

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D80980
		Ram Offset 0x180d81580
		Virtual Method Slot: 13

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7E3F0
		Ram Offset 0x180d7eff0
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
		File Offset 0x00D7E6C0
		Ram Offset 0x180d7f2c0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: DoAction:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7E280
		Ram Offset 0x180d7ee80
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
		File Offset 0x00D80720
		Ram Offset 0x180d81320
		Virtual Method Slot: 9

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00D7E560
		Ram Offset 0x180d7f160
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__7_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D80C10
		Ram Offset 0x180d81810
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
		File Offset 0x00D80C80
		Ram Offset 0x180d81880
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
		File Offset 0x00D80140
		Ram Offset 0x180d80d40
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D80E50
		Ram Offset 0x180d81a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D80FB0
		Ram Offset 0x180d81bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetLocalUser_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00D80CF0
		Ram Offset 0x180d818f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_GetLocalUser_LambdaJob0_RunWithoutJobSystem_0000150A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D800F0
		Ram Offset 0x180d80cf0
		Virtual Method Slot: 65535
