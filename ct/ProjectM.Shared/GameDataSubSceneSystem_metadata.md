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
		File Offset 0x029D80E0
		Ram Offset 0x1829d92e0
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
		File Offset 0x029D80C0
		Ram Offset 0x1829d92c0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029D82E0
		Ram Offset 0x1829d94e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029D8720
		Ram Offset 0x1829d9920
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029D8750
		Ram Offset 0x1829d9950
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
		File Offset 0x029D8260
		Ram Offset 0x1829d9460
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRemoveSceneTagOnGameDataSceneLoad_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029D8CD0
		Ram Offset 0x1829d9ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 