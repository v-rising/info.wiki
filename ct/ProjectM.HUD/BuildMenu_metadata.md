Type: ProjectM.UI.BuildMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		UnityEngine.EventSystems.IPointerEnterHandler
		UnityEngine.EventSystems.IEventSystemHandler
		UnityEngine.EventSystems.IPointerExitHandler
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.BuildMenu/<>c

	Field: BuldingStructureSelectionGroup
		Type: ProjectM.UI.BuildMenu_StructureSelectionGroup
		Offset in Defining Type: 0x70
		Has Default: False

	Field: BuildingCategorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_CategoryEntry,ProjectM.UI.BuildMenu_CategoryEntry/Data>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: BuildingTagSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.BuildMenu_TagEntry,ProjectM.UI.BuildMenu_TagEntry/Data>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Motion2DBinding
		Type: StunShared.UI.Motion2DBinding
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ScrollRect
		Type: UnityEngine.UI.ScrollRect
		Offset in Defining Type: 0x98
		Has Default: False

	Field: CompositionAsset
		Type: ProjectM.WeakAssetReference`1<ProjectM.UI.BuildMenuCompositionAsset>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: StructureEntryPrefab
		Type: ProjectM.UI.BuildMenu_TopStructureEntry
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: StructureParent
		Type: UnityEngine.UI.HorizontalLayoutGroup
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: BuildingCategoryPrefab
		Type: ProjectM.UI.BuildMenu_CategoryEntry
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: BuildingCategoryParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: BuildingTagPrefab
		Type: ProjectM.UI.BuildMenu_TagEntry
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: BuildingTagParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: ItemBuildModeHiddenUI
		Type: UnityEngine.GameObject[]
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Motion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: HoveredMotions
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: PlacementFeedback
		Type: ProjectM.UI.PlacementFeedbackElement
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: LKey_SelectFilter
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LKey_SelectCategory
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LKey_SelectStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LKey_BuildStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x130
		Has Default: False

	Field: LKey_CancelBuilding
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x140
		Has Default: False

	Field: LKey_PickupStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x150
		Has Default: False

	Field: LKey_DismantleStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x160
		Has Default: False

	Field: Lkey_RepairStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x170
		Has Default: False

	Field: LKey_PlaceStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LKey_ReturnStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x190
		Has Default: False

	Field: LKey_RotateLeft
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: LKey_RotateRight
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: LKey_MissingKnowledge
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: LKey_CantDismantleStructure
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: LKey_UnableToInterWithEnemyStructures
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: LKey_AlreadyEditedByAnoherPlayer
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: LKey_IsBeingDissmantled
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x200
		Has Default: False

	Field: LKey_OutsideCastleArea
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x210
		Has Default: False

	Field: LKey_CloseToEnemyPlayer
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x220
		Has Default: False

	Field: LKey_EnemyCastleArea
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x230
		Has Default: False

	Field: LKey_BlockedBy
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x240
		Has Default: False

	Field: LKey_Environment
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x250
		Has Default: False

	Field: LKey_Road
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x260
		Has Default: False

	Field: LKey_Unit
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x270
		Has Default: False

	Field: LKey_Requires
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x280
		Has Default: False

	Field: LKey_Wall
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x290
		Has Default: False

	Field: LKey_Floor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: LKey_Pillar
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2B0
		Has Default: False

	Field: LKey_Entrance
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2C0
		Has Default: False

	Field: LKey_Ground
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2D0
		Has Default: False

	Field: LKey_BlockedByParent
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: LKey_OutOfRange
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2F0
		Has Default: False

	Field: LKey_CastleAttackedOrSieged
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x300
		Has Default: False

	Field: LKey_ContainsServant
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x310
		Has Default: False

	Field: LKey_ContainsPrisoner
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x320
		Has Default: False

	Field: LKey_ThroneHasActiveMissions
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x330
		Has Default: False

	Field: LKey_RequiresConnectedCastleHeart
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x340
		Has Default: False

	Field: LKey_RequiresNoConnectedFloors
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x350
		Has Default: False

	Field: LKey_CanNotBeMoved
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x360
		Has Default: False

	Field: LKey_ToCloseToAnotherCastle
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x370
		Has Default: False

	Field: LKey_MustMoveWithSameCastle
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x380
		Has Default: False

	Field: LKey_RequiresIntactCastleHeartConnection
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x390
		Has Default: False

	Field: LKey_ReachedCastleLimit
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3A0
		Has Default: False

	Field: LKey_BlockedByInteraction
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3B0
		Has Default: False

	Field: LKey_Wallpaper_PrimaryInputInfo
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3C0
		Has Default: False

	Field: LKey_Wallpaper_Error_SameBlueprint
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3D0
		Has Default: False

	Field: LKey_Wallpaper_Error_CannotAfford
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3E0
		Has Default: False

	Field: HideHUDElements
		Type: ProjectM.UI.HUDElementType
		Offset in Defining Type: 0x3F0
		Has Default: False

	Field: HideHUDElementsForInventoryBuildings
		Type: ProjectM.UI.HUDElementType
		Offset in Defining Type: 0x3F4
		Has Default: False

	Field: UiSoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x3F8
		Has Default: False

	Field: FilterClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x400
		Has Default: False

	Field: CategoryClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x404
		Has Default: False

	Field: StructureActiveClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x408
		Has Default: False

	Field: StructureInactiveClickSound
		Type: ProjectM.UISoundType
		Offset in Defining Type: 0x40C
		Has Default: False

	Field: <Hovered>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x410
		Has Default: False

	Field: _BuildMenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x414
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x420
		Has Default: False

	Field: UsedErrorTexts
		Type: System.Collections.Generic.List`1<StunLocalization.LocalizationKey>
		Offset in Defining Type: 0x428
		Has Default: False

	Field: _AnimationTime
		Type: System.Single
		Offset in Defining Type: 0x430
		Has Default: False

	Field: AnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x434
		Has Default: False

	Method: get_Hovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01CCA2C0
		Ram Offset 0x181ccb4c0
		Virtual Method Slot: 65535

	Method: set_Hovered:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CCA2D0
		Ram Offset 0x181ccb4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC9BC0
		Ram Offset 0x181ccadc0
		Virtual Method Slot: 4

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC9AC0
		Ram Offset 0x181ccacc0
		Virtual Method Slot: 65535

	Method: OnHudDisabled:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CC9B00
		Ram Offset 0x181ccad00
		Virtual Method Slot: 65535

	Method: OnAddToEntity:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CC9A50
		Ram Offset 0x181ccac50
		Virtual Method Slot: 5

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetInventoryItemBuildMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CC9B20
		Ram Offset 0x181ccad20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: OnPointerEnter:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CC9B10
		Ram Offset 0x181ccad10
		Virtual Method Slot: 9

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: OnPointerExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CC9B00
		Ram Offset 0x181ccad00
		Virtual Method Slot: 10

		Parameter 0:
			Name: eventData
			Type: UnityEngine.EventSystems.PointerEventData
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CCA1D0
		Ram Offset 0x181ccb3d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CCA240
		Ram Offset 0x181ccb440
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__81_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CCA150
		Ram Offset 0x181ccb350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_CategoryEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.BuildMenu_CategoryEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__81_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01CCA190
		Ram Offset 0x181ccb390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.BuildMenu_TagEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.BuildMenu_TagEntry/Data
			Default Value: 