Type: ProjectM.Presentation.ProxyPrefabSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.ProxyPrefabSystem/<>c__DisplayClass10_0
		ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0

	Field: _NewModelQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RemoveModelQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RemoveDisabledModelQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _UpdateTransformQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Parent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _IsEditingScene
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>AddModels_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>AddModels_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_13
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0141A830
		Ram Offset 0x18141b430
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0141AB60
		Ram Offset 0x18141b760
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0141AC10
		Ram Offset 0x18141b810
		Virtual Method Slot: 13

	Method: UpdateInstantiatedTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0141B020
		Ram Offset 0x18141bc20
		Virtual Method Slot: 65535

	Method: AddModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01419E20
		Ram Offset 0x18141aa20
		Virtual Method Slot: 65535

	Method: RemoveModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0141AC70
		Ram Offset 0x18141b870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: query
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0141A6A0
		Ram Offset 0x18141b2a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddModels_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0141AE20
		Ram Offset 0x18141ba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddModels_LambdaJob0_RunWithoutJobSystem_0000020D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0141A650
		Ram Offset 0x18141b250
		Virtual Method Slot: 65535
