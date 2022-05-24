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
		File Offset 0x00F8F410
		Ram Offset 0x180f90010
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F8F680
		Ram Offset 0x180f90280
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F8F6C0
		Ram Offset 0x180f902c0
		Virtual Method Slot: 6

	Method: HandleUpgradeButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8EC30
		Ram Offset 0x180f8f830
		Virtual Method Slot: 65535

	Method: HandleClaimButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8E320
		Ram Offset 0x180f8ef20
		Virtual Method Slot: 65535

	Method: HandleDestroyButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8E7D0
		Ram Offset 0x180f8f3d0
		Virtual Method Slot: 65535

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F8FCB0
		Ram Offset 0x180f908b0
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
		File Offset 0x00F8F810
		Ram Offset 0x180f90410
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F90330
		Ram Offset 0x180f90f30
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8FDD0
		Ram Offset 0x180f909d0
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
		File Offset 0x00F8F000
		Ram Offset 0x180f8fc00
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00F90070
		Ram Offset 0x180f90c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00F901D0
		Ram Offset 0x180f90dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 