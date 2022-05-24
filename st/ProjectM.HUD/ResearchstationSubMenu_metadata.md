Type: ProjectM.UI.ResearchstationSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.ResearchstationSubMenu/<>c__DisplayClass24_0
		ProjectM.UI.ResearchstationSubMenu/<>c

	Field: CastleFloorsLocalizationKeys
		Type: ProjectM.UI.CastleFloorsLocalizationKeys
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x78
		Has Default: False

	Field: TooltipAnchor
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ResearchstationName
		Type: LocalizedText
		Offset in Defining Type: 0x88
		Has Default: False

	Field: StationDescription
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: VerticalLayoutGroup
		Type: UnityEngine.UI.VerticalLayoutGroup
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Button_Discover
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ButtonDiscoverText
		Type: LocalizedText
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: DiscoverCost
		Type: ProjectM.UI.WorkstationRequirementEntry
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Prefab_ResearchEntry
		Type: ResearchEntry
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: Parent_Cost
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: List_ResearchCost
		Type: System.Collections.Generic.List`1<ProjectM.UI.WorkstationRequirementEntry>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: Button_Research
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: ButtonText
		Type: LocalizedText
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LKey_StatusOutputFull
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LKey_Researchable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LKey_Learn
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LKey_Insertable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x120
		Has Default: False

	Field: ResearchCategories
		Type: System.Collections.Generic.List`1<ResearchGroupEntry>
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _SelectedReserach
		Type: ResearchEntry
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _HoveredReserach
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x138
		Has Default: False

	Field: StoredTreeEntries
		Type: System.Collections.Generic.List`1<ResearchEntry>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _CachedResearchCosts
		Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>>
		Offset in Defining Type: 0x148
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F1D8D0
		Ram Offset 0x180f1e4d0
		Virtual Method Slot: 4

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F1D250
		Ram Offset 0x180f1de50
		Virtual Method Slot: 65535

	Method: ToggleCategory:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F1DD00
		Ram Offset 0x180f1e900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teachCategory
			Type: ProjectM.TechCateogry
			Default Value: 
		Parameter 1:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F1D400
		Ram Offset 0x180f1e000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: researchGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: HoveredReserach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1D240
		Ram Offset 0x180f1de40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsSelected:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F1D410
		Ram Offset 0x180f1e010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: research
			Type: ResearchEntry
			Default Value: 
	Method: IsSelected:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F1D480
		Ram Offset 0x180f1e080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: research
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SelectedResearch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D7A120
		Ram Offset 0x180d7ad20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: research
			Type: ResearchEntry
			Default Value: 
	Method: GetSelectedResearch:
		Accessibility: Public
		Return Type: ResearchEntry
		File Offset 0x00D79D20
		Ram Offset 0x180d7a920
		Virtual Method Slot: 65535

	Method: UpdateTechTree:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1DE50
		Ram Offset 0x180f1ea50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: researchstationMenuMapper
			Type: ProjectM.UI.ResearchstationMenuMapper
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 5:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 6:
			Name: researchstationEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetSelectedResearch:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F1D530
		Ram Offset 0x180f1e130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ResearchEntry
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 4:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: FetchRewardData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F1CE00
		Ram Offset 0x180f1da00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryId
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 4:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 5:
			Name: data
			Type: ResearchEntry/Data
			Default Value: 
	Method: ForceRefreshLayout:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00F1D1C0
		Ram Offset 0x180f1ddc0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F1EEC0
		Ram Offset 0x180f1fac0
		Virtual Method Slot: 65535
