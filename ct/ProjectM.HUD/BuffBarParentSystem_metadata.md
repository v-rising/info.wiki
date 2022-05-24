Type: ProjectM.UI.BuffBarParentSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.BuffBarParentSystem/<>c__DisplayClass4_0
		ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Buffs
		Type: System.Collections.Generic.List`1<BuffBarEntry/Data>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Debuffs
		Type: System.Collections.Generic.List`1<BuffBarEntry/Data>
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

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB84B0
		Ram Offset 0x181cb96b0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB8510
		Ram Offset 0x181cb9710
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB89B0
		Ram Offset 0x181cb9bb0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01CB8280
		Ram Offset 0x181cb9480
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CB8820
		Ram Offset 0x181cb9a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 