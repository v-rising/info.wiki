Type: ProjectM.UI.PylonstationSubMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.PylonstationSubMenuMapper/RefinementstationTarget
		ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget
		ProjectM.UI.PylonstationSubMenuMapper/<>c__DisplayClass23_0
		ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _RecipesDatas
		Type: System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _FloorPenaltiesData
		Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _FountainPenaltiesData
		Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InventoryDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: pylonPenalties
		Type: Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: floorPenalties
		Type: Unity.Collections.FixedList64`1<ProjectM.CastlePenaltyRange/StructData>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: heartLimits
		Type: Unity.Collections.FixedList64`1<ProjectM.HeartLevelLimit/StructData>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.PylonstationSubMenu
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _MenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x140
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x158
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_17
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x178
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278BDA0
		Ram Offset 0x18278cfa0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278C010
		Ram Offset 0x18278d210
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278C050
		Ram Offset 0x18278d250
		Virtual Method Slot: 6

	Method: HandleUpgradeButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278B5C0
		Ram Offset 0x18278c7c0
		Virtual Method Slot: 65535

	Method: HandleClaimButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278ACB0
		Ram Offset 0x18278beb0
		Virtual Method Slot: 65535

	Method: HandleDestroyButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278B160
		Ram Offset 0x18278c360
		Virtual Method Slot: 65535

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0278C640
		Ram Offset 0x18278d840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0278C1A0
		Ram Offset 0x18278d3a0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0278CCC0
		Ram Offset 0x18278dec0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0278C760
		Ram Offset 0x18278d960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.PylonstationSubMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0278B990
		Ram Offset 0x18278cb90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0278CA00
		Ram Offset 0x18278dc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0278CB60
		Ram Offset 0x18278dd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 