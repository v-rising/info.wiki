Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/RectData
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/StateOnScreenPrefab
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/AggroOnScreenPrefab
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_0
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/<>c__DisplayClass18_1
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1

	Static Field: LABEL_COLOR
		Type: UnityEngine.Color
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _PickerButtonPrefab
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Instances
		Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CanvasGO
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Rects
		Type: Unity.Collections.NativeList`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/RectData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Elements
		Type: System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TextGenerator
		Type: UnityEngine.TextGenerator
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _TextGenerationSettings
		Type: UnityEngine.TextGenerationSettings
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>FindPrefabs_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>FindPrefabs_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>FindPrefabs_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>FindPrefabs_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _SingletonEntityQuery_ShowAi_10
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0246CF00
		Ram Offset 0x18246e100
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0246D150
		Ram Offset 0x18246e350
		Virtual Method Slot: 9

	Method: CreateResources:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0246BED0
		Ram Offset 0x18246d0d0
		Virtual Method Slot: 65535

	Method: DestroyResources:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0246C010
		Ram Offset 0x18246d210
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0246D1A0
		Ram Offset 0x18246e3a0
		Virtual Method Slot: 13

	Method: FindPrefabs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246C0D0
		Ram Offset 0x18246d2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: showAi
			Type: ProjectM.ShowAi
			Default Value: 
		Parameter 1:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: CreateButtonsFromElements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0246B910
		Ram Offset 0x18246cb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forceWidth
			Type: System.Nullable`1<System.Single>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0246D8A0
		Ram Offset 0x18246eaa0
		Virtual Method Slot: 65535

	Method: <FindPrefabs>g__FormatFloat|18_1:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x0246D430
		Ram Offset 0x18246e630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <FindPrefabs>g__FormatDouble|18_2:
		Accessibility: Assembly
		Return Type: System.String
		File Offset 0x0246D3F0
		Ram Offset 0x18246e5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Double
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0246CC70
		Ram Offset 0x18246de70
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFindPrefabs_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0246D470
		Ram Offset 0x18246e670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindPrefabs_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0246D6A0
		Ram Offset 0x18246e8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FindPrefabs_LambdaJob0_RunWithoutJobSystem_000006B8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246CBD0
		Ram Offset 0x18246ddd0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindPrefabs_LambdaJob1_RunWithoutJobSystem_000006C1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0246CC20
		Ram Offset 0x18246de20
		Virtual Method Slot: 65535
