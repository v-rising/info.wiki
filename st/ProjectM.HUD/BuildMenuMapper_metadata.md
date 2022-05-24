Type: ProjectM.UI.BuildMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.BuildMenuMapper/IdentifiedPlacementOperation
		ProjectM.UI.BuildMenuMapper/<>c__DisplayClass50_0
		ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0
		ProjectM.UI.BuildMenuMapper/<>c__DisplayClass68_0
		ProjectM.UI.BuildMenuMapper/<>c
		ProjectM.UI.BuildMenuMapper/<>c__DisplayClass76_0
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TempUpdatePick_LambdaJob0
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequestWithDebug
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_DoPlacementRequest
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1
		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2

	Field: _AddedItemHashes
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ItemSlotDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TopStructureEntry_Data>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Requirements
		Type: System.Collections.Generic.List`1<ProjectM.UI.BlueprintRequirementEntry/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InventoryContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _InventoryErrorEntriesCache
		Type: System.Collections.Generic.List`1<ErrorContextEntry/Data>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _BuildingCategoryData
		Type: System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_CategoryEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _BuildingTagData
		Type: System.Collections.Generic.List`1<ProjectM.UI.BuildMenu_TagEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _UnlockedBlueprints
		Type: Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _HoveredBlueprints
		Type: Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _BuildMenuQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _BuildMenu
		Type: ProjectM.UI.BuildMenu
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _BuildMenuOperation
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _PreviewBuffEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _InputStateInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _ControllerLocalMousePosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x134
		Has Default: False

	Field: _ControllerWorldMousePosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x158
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _SelectedCategoryIndex
		Type: System.Int32
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: _SelectedTagIndex
		Type: System.Int32
		Offset in Defining Type: 0x1EC
		Has Default: False

	Field: _CategoryPreviouslySelectedTag
		Type: Unity.Collections.NativeHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _BuildingFromInventoryItem
		Type: System.Nullable`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x200
		Has Default: False

	Field: _WallpaperOperationEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x208
		Has Default: False

	Field: _WallpaperOperationEntityArchetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x210
		Has Default: False

	Field: _ServerSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x218
		Has Default: False

	Field: _PlacementFeedbackSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.HUD.BloodFountainPlacementFeedbackSettingsSingleton>
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _CompositionPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x238
		Has Default: False

	Field: <>TempUpdatePick_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x240
		Has Default: False

	Field: <>TempUpdatePick_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x250
		Has Default: False

	Field: <>TryFindBuildMenu_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x258
		Has Default: False

	Field: <>TryFindBuildMenu_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x268
		Has Default: False

	Field: <>DoPlacementRequestWithDebug_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x270
		Has Default: False

	Field: <>DoPlacementRequest_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x278
		Has Default: False

	Field: <>UpdateUnlockedBlueprints_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x280
		Has Default: False

	Field: <>UpdateUnlockedBlueprints_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x290
		Has Default: False

	Field: <>UpdateUnlockedBlueprints_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x298
		Has Default: False

	Field: <>UpdateUnlockedBlueprints_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2A8
		Has Default: False

	Field: <>UpdateUnlockedBlueprints_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2B0
		Has Default: False

	Field: <>UpdateUnlockedBlueprints_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2C0
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_10
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2C8
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_11
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2D8
		Has Default: False

	Field: _SingletonEntityQuery_BuildMenuPickedEntity_12
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2E8
		Has Default: False

	Method: GetSelectedCategory:
		Accessibility: Private
		Return Type: ProjectM.UI.BuildMenuCategoryBlob
		File Offset 0x0073BAA0
		Ram Offset 0x18073c6a0
		Virtual Method Slot: 65535

	Method: GetSelectedTag:
		Accessibility: Private
		Return Type: ProjectM.UI.BuildMenuTagBlob
		File Offset 0x0073BAF0
		Ram Offset 0x18073c6f0
		Virtual Method Slot: 65535

	Method: TryGetManagedCompositionData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x007404A0
		Ram Offset 0x1807410a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.UI.ManagedBuildMenuCompositionData
			Default Value: 
	Method: TryGetManagedTagData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00740520
		Ram Offset 0x180741120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: categoryIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: tagIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: result
			Type: ProjectM.UI.ManagedBuildMenuTagData
			Default Value: 
	Method: TryGetManagedCategoryData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x007403A0
		Ram Offset 0x180740fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: categoryIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.UI.ManagedBuildMenuCategoryData
			Default Value: 
	Method: GetCompositionBlob:
		Accessibility: Private
		Return Type: ProjectM.UI.BuildMenuCompositionBlob
		File Offset 0x0073B610
		Ram Offset 0x18073c210
		Virtual Method Slot: 65535

	Method: IsHovered:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073BE40
		Ram Offset 0x18073ca40
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0073B6F0
		Ram Offset 0x18073c2f0
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0073BB60
		Ram Offset 0x18073c760
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0073CDE0
		Ram Offset 0x18073d9e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0073D2D0
		Ram Offset 0x18073ded0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0073D3D0
		Ram Offset 0x18073dfd0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0073D620
		Ram Offset 0x18073e220
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0073D800
		Ram Offset 0x18073e400
		Virtual Method Slot: 13

	Method: IsWallpaperSelected:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073BEE0
		Ram Offset 0x18073cae0
		Virtual Method Slot: 65535

	Method: UpdateTooltip:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00745E90
		Ram Offset 0x180746a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: StartOrUpdateWallpaperOperation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073F1A0
		Ram Offset 0x18073fda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: wallpaperBlueprint
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: EndWallpaperOperation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073B050
		Ram Offset 0x18073bc50
		Virtual Method Slot: 65535

	Method: TempUpdatePick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073F450
		Ram Offset 0x180740050
		Virtual Method Slot: 65535

	Method: UpdateAtStartOfFrame:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00741500
		Ram Offset 0x180742100
		Virtual Method Slot: 65535

	Method: SetSelectedCategory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073EBF0
		Ram Offset 0x18073f7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetSelectedTag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073EDA0
		Ram Offset 0x18073f9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: TryFindBuildMenu:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073F600
		Ram Offset 0x180740200
		Virtual Method Slot: 65535

	Method: OnBuildMenuEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073BFD0
		Ram Offset 0x18073cbd0
		Virtual Method Slot: 65535

	Method: OnBuildMenuDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073BF20
		Ram Offset 0x18073cb20
		Virtual Method Slot: 65535

	Method: DisableBuildingFromInventoryItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00739710
		Ram Offset 0x18073a310
		Virtual Method Slot: 65535

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00740260
		Ram Offset 0x180740e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UpdateControllerMousePosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00742DE0
		Ram Offset 0x1807439e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryFindTransformTarget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073FC70
		Ram Offset 0x180740870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: transformTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetHoverTarget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007400B0
		Ram Offset 0x180740cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: hoverBlueprintTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: hoverEffectTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UpdateEditableModelEffect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00743220
		Ram Offset 0x180743e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoverBlueprintTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: hoverEffectTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: editOptions
			Type: ProjectM.UI.BuildMenuUtilities/ObjectEditOptions
			Default Value: 
	Method: TrySelectHoverTarget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007407B0
		Ram Offset 0x1807413b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoverTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetEditingEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00740000
		Ram Offset 0x180740c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreatePreviewPlacementBuff:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00739450
		Ram Offset 0x18073a050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: hasEditingEntity
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: isNewBuildingSelected
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: editingEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: transformTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: newBuildingPrefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: RemovePreviewPlacementBuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073EAA0
		Ram Offset 0x18073f6a0
		Virtual Method Slot: 65535

	Method: DoLineOfSightRequirementChecks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073AC80
		Ram Offset 0x18073b880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 2:
			Name: lineOfSightRequirementPassed
			Type: System.Boolean
			Default Value: 
	Method: UpdatePlacementResult:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00744570
		Ram Offset 0x180745170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: previewBuffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: placementOperation
			Type: ProjectM.UI.BuildMenuMapper/IdentifiedPlacementOperation
			Default Value: 
	Method: TryIdentifyPlacementOperation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00740650
		Ram Offset 0x180741250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transformTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: hoveredEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: hoveredEditOptions
			Type: ProjectM.UI.BuildMenuUtilities/ObjectEditOptions
			Default Value: 
		Parameter 3:
			Name: result
			Type: ProjectM.UI.BuildMenuMapper/IdentifiedPlacementOperation
			Default Value: 
	Method: AddStructureToUi:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007389F0
		Ram Offset 0x1807395f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structure
			Type: ProjectM.UI.BuildMenuStructureBlob
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
	Method: UpdateBlueprintRequirements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007415A0
		Ram Offset 0x1807421a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUserEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 3:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 4:
			Name: serverSettings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
		Parameter 5:
			Name: allRequirementsMet
			Type: System.Boolean
			Default Value: 
	Method: GetBuildMenuSortingOrder:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0073B2B0
		Ram Offset 0x18073beb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structurePrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: StructureContainsBlueprint:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073F3B0
		Ram Offset 0x18073ffb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structure
			Type: ProjectM.UI.BuildMenuStructureBlob
			Default Value: 
		Parameter 1:
			Name: blueprintPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: StructureContainsBlueprint:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073F2F0
		Ram Offset 0x18073fef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structure
			Type: ProjectM.UI.BuildMenuStructureBlob
			Default Value: 
		Parameter 1:
			Name: blueprintGuids
			Type: Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID>
			Default Value: 
	Method: UpdateUnlockedBlueprints:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007464D0
		Ram Offset 0x1807470d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddResourceCosts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00738320
		Ram Offset 0x180738f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 2:
			Name: buildCostsDisabled
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: allRequirementsMet
			Type: System.Boolean
			Default Value: 
	Method: DoInputs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007397B0
		Ram Offset 0x18073a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoveredEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: targetEditOptions
			Type: ProjectM.UI.BuildMenuUtilities/ObjectEditOptions
			Default Value: 
		Parameter 2:
			Name: placementOperation
			Type: ProjectM.BuildMenuPlacementOperation
			Default Value: 
		Parameter 3:
			Name: hasEditingEntity
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: editingEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: transformedEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: isNewBuildingSelected
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: newBuildingPrefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 8:
			Name: allRequirementsMet
			Type: System.Boolean
			Default Value: 
		Parameter 9:
			Name: lineOfSightRequirementPassed
			Type: System.Boolean
			Default Value: 
	Method: HasItemBuildingInInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0073BBD0
		Ram Offset 0x18073c7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: inventory
			Type: Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>
			Default Value: 
		Parameter 3:
			Name: itemBuildingType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: amount
			Type: System.Int32
			Default Value: 
	Method: GetExitBuildModeWhenBuilt:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073B950
		Ram Offset 0x18073c550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blueprintPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: UpdatePlacementIfPrefabChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00744460
		Ram Offset 0x180745060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: previewBuff
			Type: ProjectM.PreviewPlacementBuff
			Default Value: 
		Parameter 1:
			Name: hasEditingEntity
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: editingEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: isNewBuildingSelected
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: newBuildingPrefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetCanMoveRotateOrDismantle:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0073B400
		Ram Offset 0x18073c000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: previewBuff
			Type: ProjectM.PreviewPlacementBuff
			Default Value: 
		Parameter 1:
			Name: canMove
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: canRotate
			Type: System.Boolean
			Default Value: 
	Method: CancelEditing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007391C0
		Ram Offset 0x180739dc0
		Virtual Method Slot: 65535

	Method: ClearEditing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00739290
		Ram Offset 0x180739e90
		Virtual Method Slot: 65535

	Method: AddStandardPlaceCancelRotateInputContexts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00738800
		Ram Offset 0x180739400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: UpdateInputContext:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007433D0
		Ram Offset 0x180743fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: hoverTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: hasEditingEntity
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: isNewBuildingSelected
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: allResourceRequirementsMet
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 6:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: UpdaterPlacementErrorText:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00746B60
		Ram Offset 0x180747760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: AddStandardBuildMenuError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00738720
		Ram Offset 0x180739320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: UpdatePreviewPlacementSequences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00745060
		Ram Offset 0x180745c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 1:
			Name: allRequirementsMet
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: lineOfSightRequirementPassed
			Type: System.Boolean
			Default Value: 
	Method: CompareQuaternionAsTileRotation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00739350
		Ram Offset 0x180739f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotationA
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: rotationB
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: Float4AlmostEquals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073B160
		Ram Offset 0x18073bd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: valueA
			Type: Unity.Mathematics.float4
			Default Value: 
		Parameter 1:
			Name: valueB
			Type: Unity.Mathematics.float4
			Default Value: 
		Parameter 2:
			Name: decimals
			Type: System.Int32
			Default Value: 6
	Method: Float3AlmostEquals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073B0B0
		Ram Offset 0x18073bcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: valueA
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: valueB
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: decimals
			Type: System.Int32
			Default Value: 6
	Method: FloatAlmostEquals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073B200
		Ram Offset 0x18073be00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: valueA
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: valueB
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: decimals
			Type: System.Int32
			Default Value: 6
	Method: UpdateBuildingCategories:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00742940
		Ram Offset 0x180743540
		Virtual Method Slot: 65535

	Method: ShouldShowCategory:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073EFF0
		Ram Offset 0x18073fbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: ProjectM.UI.BuildMenuCategoryBlob
			Default Value: 
	Method: UpdateBuildingTags:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00742B90
		Ram Offset 0x180743790
		Virtual Method Slot: 65535

	Method: ShouldShowTag:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073F100
		Ram Offset 0x18073fd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: ProjectM.UI.BuildMenuTagBlob
			Default Value: 
	Method: ShouldHighlightButton:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073EED0
		Ram Offset 0x18073fad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: ProjectM.UI.BuildMenuTagBlob
			Default Value: 
	Method: ShouldHighlightButton:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0073EE30
		Ram Offset 0x18073fa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: ProjectM.UI.BuildMenuCategoryBlob
			Default Value: 
	Method: TryStartBuildingFromInventoryItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00740A10
		Ram Offset 0x180741610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemId
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00748010
		Ram Offset 0x180748c10
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0073C0A0
		Ram Offset 0x18073cca0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTempUpdatePick_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00740CA0
		Ram Offset 0x1807418a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryFindBuildMenu_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00740E30
		Ram Offset 0x180741a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00740F90
		Ram Offset 0x180741b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00741160
		Ram Offset 0x180741d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00741330
		Ram Offset 0x180741f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DoPlacementRequest_RunWithoutJobSystem_000005C7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0073BD00
		Ram Offset 0x18073c900
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0_RunWithoutJobSystem_000005CE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0073BD50
		Ram Offset 0x18073c950
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1_RunWithoutJobSystem_000005D7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0073BDA0
		Ram Offset 0x18073c9a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2_RunWithoutJobSystem_000005E0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0073BDF0
		Ram Offset 0x18073c9f0
		Virtual Method Slot: 65535
