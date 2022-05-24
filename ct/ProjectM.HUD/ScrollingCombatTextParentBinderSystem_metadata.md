Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.ScrollingCombatTextParentBinderSystem/<>c__DisplayClass13_0
		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1

	Static Field: MaxLifeTime
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Field: _Entries
		Type: Unity.Collections.NativeList`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SctMessagesToDestroy
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _HudCanvas
		Type: UnityEngine.Canvas
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _SCTQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_36
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_37
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: get_Entries:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData>
		File Offset 0x030A77D0
		Ram Offset 0x1830a89d0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030A67D0
		Ram Offset 0x1830a79d0
		Virtual Method Slot: 5

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030A6AC0
		Ram Offset 0x1830a7cc0
		Virtual Method Slot: 7

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030A6A60
		Ram Offset 0x1830a7c60
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030A6BB0
		Ram Offset 0x1830a7db0
		Virtual Method Slot: 13

	Method: TryMergeSCTTexts:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x030A7150
		Ram Offset 0x1830a8350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entries
			Type: Unity.Collections.NativeList`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData>
			Default Value: 
		Parameter 1:
			Name: newEntry
			Type: ProjectM.UI.ScrollingCombatTextParentMapper/EntryData
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: sctMessagesToDestroy
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: sctEntryList
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: addValue
			Type: System.Single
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
		File Offset 0x030A6360
		Ram Offset 0x1830a7560
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x030A74E0
		Ram Offset 0x1830a86e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x030A7640
		Ram Offset 0x1830a8840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 