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
		File Offset 0x02744690
		Ram Offset 0x182745890
		Virtual Method Slot: 4

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02744010
		Ram Offset 0x182745210
		Virtual Method Slot: 65535

	Method: ToggleCategory:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02744AC0
		Ram Offset 0x182745cc0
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
		File Offset 0x027441C0
		Ram Offset 0x1827453c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: researchGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: HoveredReserach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02744000
		Ram Offset 0x182745200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: IsSelected:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x027441D0
		Ram Offset 0x1827453d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: research
			Type: ResearchEntry
			Default Value: 
	Method: IsSelected:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02744240
		Ram Offset 0x182745440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: research
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: SelectedResearch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FEE660
		Ram Offset 0x180fef860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: research
			Type: ResearchEntry
			Default Value: 
	Method: GetSelectedResearch:
		Accessibility: Public
		Return Type: ResearchEntry
		File Offset 0x02551050
		Ram Offset 0x182552250
		Virtual Method Slot: 65535

	Method: UpdateTechTree:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02744C10
		Ram Offset 0x182745e10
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
		File Offset 0x027442F0
		Ram Offset 0x1827454f0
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
		File Offset 0x02743BC0
		Ram Offset 0x182744dc0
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
		File Offset 0x02743F80
		Ram Offset 0x182745180
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02745C80
		Ram Offset 0x182746e80
		Virtual Method Slot: 65535
