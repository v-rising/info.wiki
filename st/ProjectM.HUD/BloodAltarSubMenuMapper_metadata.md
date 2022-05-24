Type: ProjectM.UI.BloodAltarSubMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.BloodAltarSubMenuMapper/BloodAltarTarget
		ProjectM.UI.BloodAltarSubMenuMapper/<>c__DisplayClass14_0
		ProjectM.UI.BloodAltarSubMenuMapper/<>c
		ProjectM.UI.BloodAltarSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: LEVEL_DIFF_WHEN_UNKNOWN
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BuffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _VBloodUnitsQuery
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

	Field: _HuntData
		Type: System.Collections.Generic.List`1<BloodAltarHuntEntry/Data>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _UnlockPowersData
		Type: System.Collections.Generic.List`1<ResearchEntry/Data>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _UnlockStructuresData
		Type: System.Collections.Generic.List`1<ResearchEntry/Data>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _UnlockRecipesData
		Type: System.Collections.Generic.List`1<ResearchEntry/Data>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_9
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00731FA0
		Ram Offset 0x180732ba0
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
		File Offset 0x00732910
		Ram Offset 0x180733510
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
		File Offset 0x00732350
		Ram Offset 0x180732f50
		Virtual Method Slot: 13

	Method: AlreadyAdded:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00731BB0
		Ram Offset 0x1807327b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unlockData
			Type: System.Collections.Generic.List`1<ResearchEntry/Data>
			Default Value: 
		Parameter 1:
			Name: guid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00732B90
		Ram Offset 0x180733790
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00731D90
		Ram Offset 0x180732990
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00732A30
		Ram Offset 0x180733630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 