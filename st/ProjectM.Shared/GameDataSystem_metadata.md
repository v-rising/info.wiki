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
		File Offset 0x04B22400
		Ram Offset 0x184b23000
		Virtual Method Slot: 65535

	Method: set_ItemHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B22490
		Ram Offset 0x184b23090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
	Method: get_ItemHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
		File Offset 0x0233A5A0
		Ram Offset 0x18233b1a0
		Virtual Method Slot: 65535

	Method: set_ItemGroupHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B22480
		Ram Offset 0x184b23080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
			Default Value: 
	Method: get_ItemGroupHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemDataDropGroup>
		File Offset 0x04B223F0
		Ram Offset 0x184b22ff0
		Virtual Method Slot: 65535

	Method: set_DropTableDataHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B22470
		Ram Offset 0x184b23070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.DropTableData>
			Default Value: 
	Method: get_DropTableDataHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.DropTableData>
		File Offset 0x04B223E0
		Ram Offset 0x184b22fe0
		Virtual Method Slot: 65535

	Method: set_BlueprintHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B22460
		Ram Offset 0x184b23060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.BlueprintData>
			Default Value: 
	Method: get_BlueprintHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.BlueprintData>
		File Offset 0x04B223D0
		Ram Offset 0x184b22fd0
		Virtual Method Slot: 65535

	Method: set_RecipeHashLookupMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B224A0
		Ram Offset 0x184b230a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RecipeData>
			Default Value: 
	Method: get_RecipeHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RecipeData>
		File Offset 0x04B22430
		Ram Offset 0x184b23030
		Virtual Method Slot: 65535

	Method: set_UpgradeHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B224D0
		Ram Offset 0x184b230d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.UpgradeData>
			Default Value: 
	Method: get_UpgradeHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.UpgradeData>
		File Offset 0x02748D20
		Ram Offset 0x182749920
		Virtual Method Slot: 65535

	Method: set_CastleClaimHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446EC20
		Ram Offset 0x18446f820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleClaimData>
			Default Value: 
	Method: get_CastleClaimHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleClaimData>
		File Offset 0x0446EBF0
		Ram Offset 0x18446f7f0
		Virtual Method Slot: 65535

	Method: set_CastleDestroyHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039F3BE0
		Ram Offset 0x1839f47e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleDestroyData>
			Default Value: 
	Method: get_CastleDestroyHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.CastleDestroyData>
		File Offset 0x039F3AB0
		Ram Offset 0x1839f46b0
		Virtual Method Slot: 65535

	Method: set_StationBonusLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B224C0
		Ram Offset 0x184b230c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
			Default Value: 
	Method: get_StationBonusLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.StationBonusData>
		File Offset 0x02D16B60
		Ram Offset 0x182d17760
		Virtual Method Slot: 65535

	Method: set_RepairstationDataHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C7A3E0
		Ram Offset 0x181c7afe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RepairstationData>
			Default Value: 
	Method: get_RepairstationDataHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.RepairstationData>
		File Offset 0x01C79AF0
		Ram Offset 0x181c7a6f0
		Virtual Method Slot: 65535

	Method: set_AltarstationDataHashLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B22450
		Ram Offset 0x184b23050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.Altarstation>
			Default Value: 
	Method: get_AltarstationDataHashLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.Altarstation>
		File Offset 0x011D2F20
		Ram Offset 0x1811d3b20
		Virtual Method Slot: 65535

	Method: set_RoofCategoryLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B224B0
		Ram Offset 0x184b230b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
			Default Value: 
	Method: get_RoofCategoryLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<System.Int32, Unity.Entities.Entity>
		File Offset 0x04B22440
		Ram Offset 0x184b23040
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1E030
		Ram Offset 0x184b1ec30
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1E6A0
		Ram Offset 0x184b1f2a0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04B1E960
		Ram Offset 0x184b1f560
		Virtual Method Slot: 13

	Method: RegisterManagedDataLookup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1FA80
		Ram Offset 0x184b20680
		Virtual Method Slot: 65535

	Method: RegisterItems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1F5F0
		Ram Offset 0x184b201f0
		Virtual Method Slot: 65535

	Method: RegisterItemGroups:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1F460
		Ram Offset 0x184b20060
		Virtual Method Slot: 65535

	Method: RegisterDropTableDatas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1F2D0
		Ram Offset 0x184b1fed0
		Virtual Method Slot: 65535

	Method: RegisterRecipes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1FC70
		Ram Offset 0x184b20870
		Virtual Method Slot: 65535

	Method: RegisterCastleData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1EDF0
		Ram Offset 0x184b1f9f0
		Virtual Method Slot: 65535

	Method: RegisterBlueprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1EB70
		Ram Offset 0x184b1f770
		Virtual Method Slot: 65535

	Method: RegisterStationBonuses:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B208A0
		Ram Offset 0x184b214a0
		Virtual Method Slot: 65535

	Method: RegisterRepairstationData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B20550
		Ram Offset 0x184b21150
		Virtual Method Slot: 65535

	Method: RegisterAltarstationData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B1E9E0
		Ram Offset 0x184b1f5e0
		Virtual Method Slot: 65535

	Method: RegisterRoofCategories:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04B206E0
		Ram Offset 0x184b212e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B22350
		Ram Offset 0x184b22f50
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04B1BFA0
		Ram Offset 0x184b1cba0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRegisterManagedDataLookup_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B21890
		Ram Offset 0x184b22490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterItems_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B21590
		Ram Offset 0x184b22190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterItems_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B216F0
		Ram Offset 0x184b222f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterItemGroups_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B213F0
		Ram Offset 0x184b21ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterDropTableDatas_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B21250
		Ram Offset 0x184b21e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRecipes_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B219F0
		Ram Offset 0x184b225f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRecipes_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B21B90
		Ram Offset 0x184b22790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRecipes_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B21D20
		Ram Offset 0x184b22920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterCastleData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B20D70
		Ram Offset 0x184b21970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterCastleData_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B20F10
		Ram Offset 0x184b21b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterCastleData_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B210B0
		Ram Offset 0x184b21cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterBlueprints_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B20BD0
		Ram Offset 0x184b217d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterStationBonuses_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B221B0
		Ram Offset 0x184b22db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRepairstationData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B21EB0
		Ram Offset 0x184b22ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterAltarstationData_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B20A30
		Ram Offset 0x184b21630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRegisterRoofCategories_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04B22050
		Ram Offset 0x184b22c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_RegisterItems_LambdaJob0_RunWithoutJobSystem_00000B0D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BD20
		Ram Offset 0x184b1c920
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterItems_LambdaJob1_RunWithoutJobSystem_00000B16$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BD70
		Ram Offset 0x184b1c970
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterItemGroups_LambdaJob0_RunWithoutJobSystem_00000B1F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BCD0
		Ram Offset 0x184b1c8d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterDropTableDatas_LambdaJob0_RunWithoutJobSystem_00000B28$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BC80
		Ram Offset 0x184b1c880
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRecipes_LambdaJob0_RunWithoutJobSystem_00000B31$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BDC0
		Ram Offset 0x184b1c9c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRecipes_LambdaJob1_RunWithoutJobSystem_00000B3A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BE10
		Ram Offset 0x184b1ca10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRecipes_LambdaJob2_RunWithoutJobSystem_00000B43$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BE60
		Ram Offset 0x184b1ca60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterCastleData_LambdaJob0_RunWithoutJobSystem_00000B4C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BB90
		Ram Offset 0x184b1c790
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterCastleData_LambdaJob1_RunWithoutJobSystem_00000B55$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BBE0
		Ram Offset 0x184b1c7e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterCastleData_LambdaJob2_RunWithoutJobSystem_00000B5E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BC30
		Ram Offset 0x184b1c830
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterBlueprints_LambdaJob0_RunWithoutJobSystem_00000B67$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BB40
		Ram Offset 0x184b1c740
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterStationBonuses_LambdaJob0_RunWithoutJobSystem_00000B70$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BF50
		Ram Offset 0x184b1cb50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRepairstationData_LambdaJob0_RunWithoutJobSystem_00000B79$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BEB0
		Ram Offset 0x184b1cab0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterAltarstationData_LambdaJob0_RunWithoutJobSystem_00000B82$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BAF0
		Ram Offset 0x184b1c6f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RegisterRoofCategories_LambdaJob0_RunWithoutJobSystem_00000B8B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B1BF00
		Ram Offset 0x184b1cb00
		Virtual Method Slot: 65535
