Type: ProjectM.UI.UIDataSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.UIDataSystem/LocalUserData
		ProjectM.UI.UIDataSystem/UIComponents
		ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0

	Field: LocalUser
		Type: ProjectM.UI.UIDataSystem/LocalUserData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UI
		Type: ProjectM.UI.UIDataSystem/UIComponents
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ServerTime
		Type: System.Nullable`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: DayNightCycle
		Type: System.Nullable`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: HybridCameraData
		Type: System.Nullable`1<ProjectM.HybridCameraData>
		Offset in Defining Type: 0x170
		Has Default: False

	Field: TopdownCameraState
		Type: System.Nullable`1<ProjectM.TopdownCameraState>
		Offset in Defining Type: 0x22C
		Has Default: False

	Field: CharacterHUDs
		Type: ProjectM.CharacterHUDEntryCollection
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: <>TryInitializeCanvasBase_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2F0
		Has Default: False

	Field: <>TryInitializeCanvasBase_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x300
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_39
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x308
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_40
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x318
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_41
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x328
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027C9FE0
		Ram Offset 0x1827cb1e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027CA040
		Ram Offset 0x1827cb240
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027CA0F0
		Ram Offset 0x1827cb2f0
		Virtual Method Slot: 13

	Method: TryInitializeCanvasBase:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CA4F0
		Ram Offset 0x1827cb6f0
		Virtual Method Slot: 65535

	Method: TryInitializeBottomBar:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CA260
		Ram Offset 0x1827cb460
		Virtual Method Slot: 65535

	Method: UpdateLocalUserData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CA800
		Ram Offset 0x1827cba00
		Virtual Method Slot: 65535

	Method: UpdateSingletons:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CAAD0
		Ram Offset 0x1827cbcd0
		Virtual Method Slot: 65535

	Method: UpdateSingleton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02F27260
		Ram Offset 0x182f28460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: singleton
			Type: System.Nullable`1<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <TryInitializeCanvasBase>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CA680
		Ram Offset 0x1827cb880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x027C9C80
		Ram Offset 0x1827cae80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTryInitializeCanvasBase_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x027CA6A0
		Ram Offset 0x1827cb8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 