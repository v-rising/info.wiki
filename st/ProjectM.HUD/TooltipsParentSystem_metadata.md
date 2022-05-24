Type: ProjectM.UI.TooltipsParentSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.TooltipsParentSystem/<>c
		ProjectM.UI.TooltipsParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _TooltipsParent
		Type: ProjectM.UI.TooltipsParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TooltipEntryDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipEntry/Data>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FC7090
		Ram Offset 0x180fc7c90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FC7140
		Ram Offset 0x180fc7d40
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC76B0
		Ram Offset 0x180fc82b0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__3_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC72F0
		Ram Offset 0x180fc7ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00FC6F00
		Ram Offset 0x180fc7b00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00FC7550
		Ram Offset 0x180fc8150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 