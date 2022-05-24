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
		File Offset 0x00FCD840
		Ram Offset 0x180fce440
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FCD8A0
		Ram Offset 0x180fce4a0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FCD950
		Ram Offset 0x180fce550
		Virtual Method Slot: 13

	Method: TryInitializeCanvasBase:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCDD50
		Ram Offset 0x180fce950
		Virtual Method Slot: 65535

	Method: TryInitializeBottomBar:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCDAC0
		Ram Offset 0x180fce6c0
		Virtual Method Slot: 65535

	Method: UpdateLocalUserData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCE060
		Ram Offset 0x180fcec60
		Virtual Method Slot: 65535

	Method: UpdateSingletons:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCE330
		Ram Offset 0x180fcef30
		Virtual Method Slot: 65535

	Method: UpdateSingleton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019D14C0
		Ram Offset 0x1819d20c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: singleton
			Type: System.Nullable`1<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <TryInitializeCanvasBase>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FCDEE0
		Ram Offset 0x180fceae0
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
		File Offset 0x00FCD4E0
		Ram Offset 0x180fce0e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTryInitializeCanvasBase_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00FCDF00
		Ram Offset 0x180fceb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 