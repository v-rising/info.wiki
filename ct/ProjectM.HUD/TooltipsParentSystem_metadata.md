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
		File Offset 0x027C3840
		Ram Offset 0x1827c4a40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027C38F0
		Ram Offset 0x1827c4af0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027C3E60
		Ram Offset 0x1827c5060
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__3_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027C3AA0
		Ram Offset 0x1827c4ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x027C36B0
		Ram Offset 0x1827c48b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x027C3D00
		Ram Offset 0x1827c4f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 