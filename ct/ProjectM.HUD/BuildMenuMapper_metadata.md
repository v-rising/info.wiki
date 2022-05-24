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
		File Offset 0x01CBD2B0
		Ram Offset 0x181cbe4b0
		Virtual Method Slot: 65535

	Method: GetSelectedTag:
		Accessibility: Private
		Return Type: ProjectM.UI.BuildMenuTagBlob
		File Offset 0x01CBD300
		Ram Offset 0x181cbe500
		Virtual Method Slot: 65535

	Method: TryGetManagedCompositionData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC1CB0
		Ram Offset 0x181cc2eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.UI.ManagedBuildMenuCompositionData
			Default Value: 
	Method: TryGetManagedTagData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC1D30
		Ram Offset 0x181cc2f30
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
		File Offset 0x01CC1BB0
		Ram Offset 0x181cc2db0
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
		File Offset 0x01CBCE20
		Ram Offset 0x181cbe020
		Virtual Method Slot: 65535

	Method: IsHovered:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CBD650
		Ram Offset 0x181cbe850
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CBCF00
		Ram Offset 0x181cbe100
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
		File Offset 0x01CBD370
		Ram Offset 0x181cbe570
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CBE5F0
		Ram Offset 0x181cbf7f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CBEAE0
		Ram Offset 0x181cbfce0
		Virtual Method Slot: 9

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CBEBE0
		Ram Offset 0x181cbfde0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CBEE30
		Ram Offset 0x181cc0030
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CBF010
		Ram Offset 0x181cc0210
		Virtual Method Slot: 13

	Method: IsWallpaperSelected:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CBD6F0
		Ram Offset 0x181cbe8f0
		Virtual Method Slot: 65535

	Method: UpdateTooltip:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC76A0
		Ram Offset 0x181cc88a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: StartOrUpdateWallpaperOperation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC09B0
		Ram Offset 0x181cc1bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: wallpaperBlueprint
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: EndWallpaperOperation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CBC860
		Ram Offset 0x181cbda60
		Virtual Method Slot: 65535

	Method: TempUpdatePick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC0C60
		Ram Offset 0x181cc1e60
		Virtual Method Slot: 65535

	Method: UpdateAtStartOfFrame:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC2D10
		Ram Offset 0x181cc3f10
		Virtual Method Slot: 65535

	Method: SetSelectedCategory:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC0400
		Ram Offset 0x181cc1600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetSelectedTag:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC05B0
		Ram Offset 0x181cc17b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: TryFindBuildMenu:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC0E10
		Ram Offset 0x181cc2010
		Virtual Method Slot: 65535

	Method: OnBuildMenuEnabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CBD7E0
		Ram Offset 0x181cbe9e0
		Virtual Method Slot: 65535

	Method: OnBuildMenuDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CBD730
		Ram Offset 0x181cbe930
		Virtual Method Slot: 65535

	Method: DisableBuildingFromInventoryItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CBAF20
		Ram Offset 0x181cbc120
		Virtual Method Slot: 65535

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC1A70
		Ram Offset 0x181cc2c70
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
		File Offset 0x01CC45F0
		Ram Offset 0x181cc57f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryFindTransformTarget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC1480
		Ram Offset 0x181cc2680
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
		File Offset 0x01CC18C0
		Ram Offset 0x181cc2ac0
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
		File Offset 0x01CC4A30
		Ram Offset 0x181cc5c30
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
		File Offset 0x01CC1FC0
		Ram Offset 0x181cc31c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoverTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetEditingEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC1810
		Ram Offset 0x181cc2a10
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
		File Offset 0x01CBAC60
		Ram Offset 0x181cbbe60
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
		File Offset 0x01CC02B0
		Ram Offset 0x181cc14b0
		Virtual Method Slot: 65535

	Method: DoLineOfSightRequirementChecks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CBC490
		Ram Offset 0x181cbd690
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
		File Offset 0x01CC5D80
		Ram Offset 0x181cc6f80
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
		File Offset 0x01CC1E60
		Ram Offset 0x181cc3060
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
		File Offset 0x01CBA200
		Ram Offset 0x181cbb400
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
		File Offset 0x01CC2DB0
		Ram Offset 0x181cc3fb0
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
		File Offset 0x01CBCAC0
		Ram Offset 0x181cbdcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: structurePrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: StructureContainsBlueprint:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC0BC0
		Ram Offset 0x181cc1dc0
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
		File Offset 0x01CC0B00
		Ram Offset 0x181cc1d00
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
		File Offset 0x01CC7CE0
		Ram Offset 0x181cc8ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddResourceCosts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB9B30
		Ram Offset 0x181cbad30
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
		File Offset 0x01CBAFC0
		Ram Offset 0x181cbc1c0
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
		File Offset 0x01CBD3E0
		Ram Offset 0x181cbe5e0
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
		File Offset 0x01CBD160
		Ram Offset 0x181cbe360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blueprintPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: UpdatePlacementIfPrefabChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC5C70
		Ram Offset 0x181cc6e70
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
		File Offset 0x01CBCC10
		Ram Offset 0x181cbde10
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
		File Offset 0x01CBA9D0
		Ram Offset 0x181cbbbd0
		Virtual Method Slot: 65535

	Method: ClearEditing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CBAAA0
		Ram Offset 0x181cbbca0
		Virtual Method Slot: 65535

	Method: AddStandardPlaceCancelRotateInputContexts:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CBA010
		Ram Offset 0x181cbb210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: UpdateInputContext:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC4BE0
		Ram Offset 0x181cc5de0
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
		File Offset 0x01CC8370
		Ram Offset 0x181cc9570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: AddStandardBuildMenuError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CB9F30
		Ram Offset 0x181cbb130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localizationKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: UpdatePreviewPlacementSequences:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC6870
		Ram Offset 0x181cc7a70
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
		File Offset 0x01CBAB60
		Ram Offset 0x181cbbd60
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
		File Offset 0x01CBC970
		Ram Offset 0x181cbdb70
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
		File Offset 0x01CBC8C0
		Ram Offset 0x181cbdac0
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
		File Offset 0x01CBCA10
		Ram Offset 0x181cbdc10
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
		File Offset 0x01CC4150
		Ram Offset 0x181cc5350
		Virtual Method Slot: 65535

	Method: ShouldShowCategory:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC0800
		Ram Offset 0x181cc1a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: ProjectM.UI.BuildMenuCategoryBlob
			Default Value: 
	Method: UpdateBuildingTags:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC43A0
		Ram Offset 0x181cc55a0
		Virtual Method Slot: 65535

	Method: ShouldShowTag:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC0910
		Ram Offset 0x181cc1b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: ProjectM.UI.BuildMenuTagBlob
			Default Value: 
	Method: ShouldHighlightButton:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC06E0
		Ram Offset 0x181cc18e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: ProjectM.UI.BuildMenuTagBlob
			Default Value: 
	Method: ShouldHighlightButton:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01CC0640
		Ram Offset 0x181cc1840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: category
			Type: ProjectM.UI.BuildMenuCategoryBlob
			Default Value: 
	Method: TryStartBuildingFromInventoryItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CC2220
		Ram Offset 0x181cc3420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemId
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CC9820
		Ram Offset 0x181ccaa20
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01CBD8B0
		Ram Offset 0x181cbeab0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTempUpdatePick_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CC24B0
		Ram Offset 0x181cc36b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTryFindBuildMenu_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CC2640
		Ram Offset 0x181cc3840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CC27A0
		Ram Offset 0x181cc39a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CC2970
		Ram Offset 0x181cc3b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateUnlockedBlueprints_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01CC2B40
		Ram Offset 0x181cc3d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DoPlacementRequest_RunWithoutJobSystem_000005C7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CBD510
		Ram Offset 0x181cbe710
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0_RunWithoutJobSystem_000005CE$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CBD560
		Ram Offset 0x181cbe760
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob1_RunWithoutJobSystem_000005D7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CBD5B0
		Ram Offset 0x181cbe7b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2_RunWithoutJobSystem_000005E0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CBD600
		Ram Offset 0x181cbe800
		Virtual Method Slot: 65535
