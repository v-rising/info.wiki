Type: ProjectM.UI.ViewLocationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.ViewLocationSystem/<>c__DisplayClass7_0
		ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: <CurrentViewLocation>k__BackingField
		Type: ProjectM.UI.ViewLocation
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CurrentView
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CanvasBase
		Type: ProjectM.UI.MainMenuCanvasBase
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

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_CurrentViewLocation:
		Accessibility: Public
		Return Type: ProjectM.UI.ViewLocation
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_CurrentViewLocation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.UI.ViewLocation
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D9B70
		Ram Offset 0x1805da770
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x005D9BB0
		Ram Offset 0x1805da7b0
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
		File Offset 0x005D9830
		Ram Offset 0x1805da430
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x005D9F40
		Ram Offset 0x1805dab40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x005DA0A0
		Ram Offset 0x1805daca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 