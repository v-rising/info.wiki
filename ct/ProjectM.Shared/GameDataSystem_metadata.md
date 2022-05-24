Type: ProjectM.GameDataSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.GameDataSystem/<>c__DisplayClass59_0
		ProjectM.GameDataSystem/<>c__DisplayClass60_0
		ProjectM.GameDataSystem/<>c__DisplayClass61_0
		ProjectM.GameDataSystem/<>c__DisplayClass62_0
		ProjectM.GameDataSystem/<>c__DisplayClass63_0
		ProjectM.GameDataSystem/<>c__DisplayClass64_0
		ProjectM.GameDataSystem/<>c__DisplayClass65_0
		ProjectM.GameDataSystem/<>c__DisplayClass66_0
		ProjectM.GameDataSystem/<>c__DisplayClass67_0
		ProjectM.GameDataSystem/<>c__DisplayClass68_0
		ProjectM.GameDataSystem/<>c__DisplayClass69_0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterManagedDataLookup_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItems_LambdaJob1
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterItemGroups_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterDropTableDatas_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob2
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob2
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterBlueprints_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterStationBonuses_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRepairstationData_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterAltarstationData_LambdaJob0
		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRoofCategories_LambdaJob0

	Field: _RegisterManagedDataQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _WorldTypeAccessor
		Type: SingletonAccessor`1<ProjectM.WorldTypeSingleton>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerGameBalanceAccessor
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _OriginalRecipeDurations
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,System.Single>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ManagedDataLookupMap
		Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabLookupKey,System.Object>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <ItemHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <ItemGroupHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <DropTableDataHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <BlueprintHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.BlueprintData>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <RecipeHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <UpgradeHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.UpgradeData>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <CastleClaimHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.CastleClaimData>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <CastleDestroyHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.CastleDestroyData>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <StationBonusLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <RepairstationDataHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RepairstationData>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <AltarstationDataHashLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Altarstation>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <RoofCategoryLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: RandomLocalizationKeys
		Type: RandomLocalizationKeys
		Offset in Defining Type: 0x120
		Has Default: False

	Field: <>RegisterManagedDataLookup_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>RegisterManagedDataLookup_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x138
		Has Default: False

	Field: <>RegisterItems_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x140
		Has Default: False

	Field: <>RegisterItems_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x150
		Has Default: False

	Field: <>RegisterItems_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x158
		Has Default: False

	Field: <>RegisterItems_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x168
		Has Default: False

	Field: <>RegisterItemGroups_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x170
		Has Default: False

	Field: <>RegisterItemGroups_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x180
		Has Default: False

	Field: <>RegisterDropTableDatas_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x188
		Has Default: False

	Field: <>RegisterDropTableDatas_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x198
		Has Default: False

	Field: <>RegisterRecipes_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: <>RegisterRecipes_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: <>RegisterRecipes_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: <>RegisterRecipes_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: <>RegisterRecipes_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: <>RegisterRecipes_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: <>RegisterCastleData_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: <>RegisterCastleData_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: <>RegisterCastleData_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x200
		Has Default: False

	Field: <>RegisterCastleData_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x210
		Has Default: False

	Field: <>RegisterCastleData_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x218
		Has Default: False

	Field: <>RegisterCastleData_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x228
		Has Default: False

	Field: <>RegisterBlueprints_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x230
		Has Default: False

	Field: <>RegisterBlueprints_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x240
		Has Default: False

	Field: <>RegisterStationBonuses_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x248
		Has Default: False

	Field: <>RegisterStationBonuses_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x258
		Has Default: False

	Field: <>RegisterRepairstationData_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x260
		Has Default: False

	Field: <>RegisterRepairstationData_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x270
		Has Default: False

	Field: <>RegisterAltarstationData_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x278
		Has Default: False

	Field: <>RegisterAltarstationData_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x288
		Has Default: False

	Field: <>RegisterRoofCategories_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x290
		Has Default: False

	Field: <>RegisterRoofCategories_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2A0
		Has Default: False

	Method: get_ManagedDataRegistry:
		Accessibility: Public
		Return Type: ProjectM.ManagedDataRegistry
		File Offset 0x029DF840
		Ram Offset 0x1829e0a40
		Virtual Method Slot: 65535

	Method: set_ItemHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF920
		Ram Offset 0x1829e0b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
	Method: get_ItemHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
		File Offset 0x00DCCAB0
		Ram Offset 0x180dcdcb0
		Virtual Method Slot: 65535

	Method: set_ItemGroupHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF910
		Ram Offset 0x1829e0b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
			Default Value: 
	Method: get_ItemGroupHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
		File Offset 0x029DF830
		Ram Offset 0x1829e0a30
		Virtual Method Slot: 65535

	Method: set_DropTableDataHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF900
		Ram Offset 0x1829e0b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.DropTableData>
			Default Value: 
	Method: get_DropTableDataHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.DropTableData>
		File Offset 0x029DF820
		Ram Offset 0x1829e0a20
		Virtual Method Slot: 65535

	Method: set_BlueprintHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF8D0
		Ram Offset 0x1829e0ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.BlueprintData>
			Default Value: 
	Method: get_BlueprintHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.BlueprintData>
		File Offset 0x029DF7F0
		Ram Offset 0x1829e09f0
		Virtual Method Slot: 65535

	Method: set_RecipeHashLookupMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029DF930
		Ram Offset 0x1829e0b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RecipeData>
			Default Value: 
	Method: get_RecipeHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RecipeData>
		File Offset 0x029DF870
		Ram Offset 0x1829e0a70
		Virtual Method Slot: 65535

	Method: set_UpgradeHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF970
		Ram Offset 0x1829e0b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.UpgradeData>
			Default Value: 
	Method: get_UpgradeHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.UpgradeData>
		File Offset 0x029DF8B0
		Ram Offset 0x1829e0ab0
		Virtual Method Slot: 65535

	Method: set_CastleClaimHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF8E0
		Ram Offset 0x1829e0ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleClaimData>
			Default Value: 
	Method: get_CastleClaimHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleClaimData>
		File Offset 0x029DF800
		Ram Offset 0x1829e0a00
		Virtual Method Slot: 65535

	Method: set_CastleDestroyHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF8F0
		Ram Offset 0x1829e0af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleDestroyData>
			Default Value: 
	Method: get_CastleDestroyHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleDestroyData>
		File Offset 0x029DF810
		Ram Offset 0x1829e0a10
		Virtual Method Slot: 65535

	Method: set_StationBonusLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF960
		Ram Offset 0x1829e0b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
			Default Value: 
	Method: get_StationBonusLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
		File Offset 0x029DF8A0
		Ram Offset 0x1829e0aa0
		Virtual Method Slot: 65535

	Method: set_RepairstationDataHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF940
		Ram Offset 0x1829e0b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RepairstationData>
			Default Value: 
	Method: get_RepairstationDataHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RepairstationData>
		File Offset 0x029DF880
		Ram Offset 0x1829e0a80
		Virtual Method Slot: 65535

	Method: set_AltarstationDataHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF8C0
		Ram Offset 0x1829e0ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.Altarstation>
			Default Value: 
	Method: get_AltarstationDataHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.Altarstation>
		File Offset 0x029DF7E0
		Ram Offset 0x1829e09e0
		Virtual Method Slot: 65535

	Method: set_RoofCategoryLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DF950
		Ram Offset 0x1829e0b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
	Method: get_RoofCategoryLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
		File Offset 0x029DF890
		Ram Offset 0x1829e0a90
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029DB440
		Ram Offset 0x1829dc640
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029DBAB0
		Ram Offset 0x1829dccb0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029DBD70
		Ram Offset 0x1829dcf70
		Virtual Method Slot: 13

	Method: RegisterManagedDataLookup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DCE90
		Ram Offset 0x1829de090
		Virtual Method Slot: 65535

	Method: RegisterItems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DCA00
		Ram Offset 0x1829ddc00
		Virtual Method Slot: 65535

	Method: RegisterItemGroups:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DC870
		Ram Offset 0x1829dda70
		Virtual Method Slot: 65535

	Method: RegisterDropTableDatas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DC6E0
		Ram Offset 0x1829dd8e0
		Virtual Method Slot: 65535

	Method: RegisterRecipes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DD080
		Ram Offset 0x1829de280
		Virtual Method Slot: 65535

	Method: RegisterCastleData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DC200
		Ram Offset 0x1829dd400
		Virtual Method Slot: 65535

	Method: RegisterBlueprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DBF80
		Ram Offset 0x1829dd180
		Virtual Method Slot: 65535

	Method: RegisterStationBonuses:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DDCB0
		Ram Offset 0x1829deeb0
		Virtual Method Slot: 65535

	Method: RegisterRepairstationData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DD960
		Ram Offset 0x1829deb60
		Virtual Method Slot: 65535

	Method: RegisterAltarstationData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DBDF0
		Ram Offset 0x1829dcff0
		Virtual Method Slot: 65535

	Method: RegisterRoofCategories:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029DDAF0
		Ram Offset 0x1829decf0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029DF760
		Ram Offset 0x1829e0960
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x029D93B0
		Ram Offset 0x1829da5b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRegisterManagedDataLookup_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DECA0
		Ram Offset 0x1829dfea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterItems_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DE9A0
		Ram Offset 0x1829dfba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterItems_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DEB00
		Ram Offset 0x1829dfd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterItemGroups_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DE800
		Ram Offset 0x1829dfa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterDropTableDatas_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DE660
		Ram Offset 0x1829df860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRecipes_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DEE00
		Ram Offset 0x1829e0000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRecipes_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DEFA0
		Ram Offset 0x1829e01a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRecipes_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DF130
		Ram Offset 0x1829e0330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterCastleData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DE180
		Ram Offset 0x1829df380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterCastleData_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DE320
		Ram Offset 0x1829df520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterCastleData_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DE4C0
		Ram Offset 0x1829df6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterBlueprints_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DDFE0
		Ram Offset 0x1829df1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterStationBonuses_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DF5C0
		Ram Offset 0x1829e07c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRepairstationData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DF2C0
		Ram Offset 0x1829e04c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterAltarstationData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DDE40
		Ram Offset 0x1829df040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRoofCategories_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x029DF460
		Ram Offset 0x1829e0660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_RegisterItems_LambdaJob0_RunWithoutJobSystem_00000B0D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9130
		Ram Offset 0x1829da330
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterItems_LambdaJob1_RunWithoutJobSystem_00000B16$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9180
		Ram Offset 0x1829da380
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterItemGroups_LambdaJob0_RunWithoutJobSystem_00000B1F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D90E0
		Ram Offset 0x1829da2e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterDropTableDatas_LambdaJob0_RunWithoutJobSystem_00000B28$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9090
		Ram Offset 0x1829da290
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRecipes_LambdaJob0_RunWithoutJobSystem_00000B31$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D91D0
		Ram Offset 0x1829da3d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRecipes_LambdaJob1_RunWithoutJobSystem_00000B3A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9220
		Ram Offset 0x1829da420
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRecipes_LambdaJob2_RunWithoutJobSystem_00000B43$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9270
		Ram Offset 0x1829da470
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterCastleData_LambdaJob0_RunWithoutJobSystem_00000B4C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D8FA0
		Ram Offset 0x1829da1a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterCastleData_LambdaJob1_RunWithoutJobSystem_00000B55$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D8FF0
		Ram Offset 0x1829da1f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterCastleData_LambdaJob2_RunWithoutJobSystem_00000B5E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9040
		Ram Offset 0x1829da240
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterBlueprints_LambdaJob0_RunWithoutJobSystem_00000B67$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D8F50
		Ram Offset 0x1829da150
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterStationBonuses_LambdaJob0_RunWithoutJobSystem_00000B70$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9360
		Ram Offset 0x1829da560
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRepairstationData_LambdaJob0_RunWithoutJobSystem_00000B79$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D92C0
		Ram Offset 0x1829da4c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterAltarstationData_LambdaJob0_RunWithoutJobSystem_00000B82$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D8F00
		Ram Offset 0x1829da100
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRoofCategories_LambdaJob0_RunWithoutJobSystem_00000B8B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D9310
		Ram Offset 0x1829da510
		Virtual Method Slot: 65535
