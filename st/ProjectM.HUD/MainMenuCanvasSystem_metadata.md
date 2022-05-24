Type: ProjectM.UI.MainMenuCanvasSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.MainMenuCanvasSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01068020
		Ram Offset 0x181068c20
		Virtual Method Slot: 13

	Method: HideIfDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCC900
		Ram Offset 0x180fcd500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: disableElement
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01068160
		Ram Offset 0x181068d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: canvas
			Type: ProjectM.UI.MainMenuCanvasBase
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01067E20
		Ram Offset 0x181068a20
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010681B0
		Ram Offset 0x181068db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 