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
		File Offset 0x02D61830
		Ram Offset 0x182d62a30
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D61B60
		Ram Offset 0x182d62d60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D61C10
		Ram Offset 0x182d62e10
		Virtual Method Slot: 13

	Method: UpdateInstantiatedTransforms:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D62020
		Ram Offset 0x182d63220
		Virtual Method Slot: 65535

	Method: AddModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D60E20
		Ram Offset 0x182d62020
		Virtual Method Slot: 65535

	Method: RemoveModels:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D61C70
		Ram Offset 0x182d62e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: query
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D616A0
		Ram Offset 0x182d628a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAddModels_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D61E20
		Ram Offset 0x182d63020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_AddModels_LambdaJob0_RunWithoutJobSystem_0000020D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D61650
		Ram Offset 0x182d62850
		Virtual Method Slot: 65535
