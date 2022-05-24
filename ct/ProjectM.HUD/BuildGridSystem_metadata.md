Type: ProjectM.UI.BuildGridSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.BuildGridSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: BuildGridEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PreviewBuffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ShowBuildGridQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB8E80
		Ram Offset 0x181cba080
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CB8F90
		Ram Offset 0x181cba190
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__4_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB9110
		Ram Offset 0x181cba310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: previewPlacementBuff
			Type: ProjectM.PreviewPlacementBuff
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01CB8CF0
		Ram Offset 0x181cb9ef0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CB91D0
		Ram Offset 0x181cba3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 