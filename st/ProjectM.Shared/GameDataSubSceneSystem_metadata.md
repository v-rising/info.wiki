Type: ProjectM.GameDataSubSceneSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.GameDataSubSceneSystem/HasRemovedSceneTags
		ProjectM.GameDataSubSceneSystem/<>c__DisplayClass11_0
		ProjectM.GameDataSubSceneSystem/ProjectM.<>c__DisplayClass_RemoveSceneTagOnGameDataSceneLoad

	Field: _MainQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SceneLoadSystem
		Type: ProjectM.SceneLoadSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SceneSystem
		Type: Unity.Scenes.SceneSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _SceneTagQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SceneSectionQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SceneTagWithSectionQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>RemoveSceneTagOnGameDataSceneLoad_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>RemoveSceneTagOnGameDataSceneLoad_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Method: LoadGameDataSubSceneAsync:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1ACD0
		Ram Offset 0x184b1b8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: subScene
			Type: Unity.Scenes.SubScene
			Default Value: 
		Parameter 1:
			Name: loadToTargetWorld
			Type: ProjectM.LoadToTargetWorld
			Default Value: 
		Parameter 2:
			Name: loadParameters
			Type: Unity.Scenes.SceneSystem/LoadParameters
			Default Value: 
	Method: IsLoading:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B1ACB0
		Ram Offset 0x184b1b8b0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1AED0
		Ram Offset 0x184b1bad0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1B310
		Ram Offset 0x184b1bf10
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1B340
		Ram Offset 0x184b1bf40
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04B1AE50
		Ram Offset 0x184b1ba50
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRemoveSceneTagOnGameDataSceneLoad_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B1B8C0
		Ram Offset 0x184b1c4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 