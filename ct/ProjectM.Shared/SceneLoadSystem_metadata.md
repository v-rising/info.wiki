Type: ProjectM.SceneLoadSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SceneLoadSystem/WaitForTargetSceneLoad
		ProjectM.SceneLoadSystem/<>c__DisplayClass14_0
		ProjectM.SceneLoadSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _SceneSystem
		Type: Unity.Scenes.SceneSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WaitForLoadQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _WaitingForScenes
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _HasQueuedRequestThisFrame
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: get_WaitingForScenes:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		File Offset 0x01F9AAD0
		Ram Offset 0x181f9bcd0
		Virtual Method Slot: 65535

	Method: LoadSceneAsync:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EDA740
		Ram Offset 0x182edb940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: subScene
			Type: Unity.Scenes.SubScene
			Default Value: 
		Parameter 1:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: waitForSceneLoad
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: loadToTargetWorld
			Type: ProjectM.LoadToTargetWorld
			Default Value: 
		Parameter 4:
			Name: loadParameters
			Type: Unity.Scenes.SceneSystem/LoadParameters
			Default Value: 
	Method: WarmupSceneWithoutLoading:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EDB6D0
		Ram Offset 0x182edc8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: subScene
			Type: Unity.Scenes.SubScene
			Default Value: 
		Parameter 1:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: waitForSceneLoad
			Type: System.Boolean
			Default Value: 
	Method: GetSceneName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02EDA670
		Ram Offset 0x182edb870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneGUID
			Type: Unity.Entities.Hash128
			Default Value: 
		Parameter 1:
			Name: tag
			Type: System.String
			Default Value: 
	Method: WarmupSceneWithoutLoading:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EDB8F0
		Ram Offset 0x182edcaf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneGUID
			Type: Unity.Entities.Hash128
			Default Value: 
		Parameter 1:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: waitForSceneLoad
			Type: System.Boolean
			Default Value: 
	Method: IsLoading:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EDA6F0
		Ram Offset 0x182edb8f0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EDB150
		Ram Offset 0x182edc350
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EDB1F0
		Ram Offset 0x182edc3f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EDB230
		Ram Offset 0x182edc430
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02EDAF50
		Ram Offset 0x182edc150
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02EDB570
		Ram Offset 0x182edc770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 