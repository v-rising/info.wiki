Type: ProjectM.UI.ResearchstationSubMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.ResearchstationSubMenuMapper/ResearchstationTarget
		ProjectM.UI.ResearchstationSubMenuMapper/<>c__DisplayClass11_0
		ProjectM.UI.ResearchstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _BonusDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ResearchDatas
		Type: System.Collections.Generic.Dictionary`2<ProjectM.TechCateogry,System.Collections.Generic.List`1<ResearchEntry/Data>>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CachedResearchCosts
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<CostData>>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _LastDataCount
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_18
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F1C600
		Ram Offset 0x180f1d200
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 9

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F1CA80
		Ram Offset 0x180f1d680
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
		File Offset 0x00F1C790
		Ram Offset 0x180f1d390
		Virtual Method Slot: 13

	Method: AffordToUnlock:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F1C250
		Ram Offset 0x180f1ce50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: researchCost
			Type: System.Collections.Generic.List`1<CostData>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1CD00
		Ram Offset 0x180f1d900
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00F1C3F0
		Ram Offset 0x180f1cff0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00F1CBA0
		Ram Offset 0x180f1d7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 