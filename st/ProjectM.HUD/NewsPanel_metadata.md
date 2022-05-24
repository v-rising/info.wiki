Type: ProjectM.UI.NewsPanel:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.NewsPanel/<>c__DisplayClass14_0

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AdsContentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NewsContentNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: NewsEntryPrefab
		Type: ProjectM.UI.NewsPanelEntry
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _AdsEntries
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _NewsEntries
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AdsEntry
		Type: ProjectM.UI.NewsPanelEntry
		Offset in Defining Type: 0x48
		Has Default: False

	Field: NewsEntry
		Type: ProjectM.UI.NewsPanelEntry
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ReadMoreNewsButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LK_OpenLinkInBrowser
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _NewsManagerSystem
		Type: ProjectM.UI.NewsManagerSystem
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _CurrentAdsIndex
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082FBB0
		Ram Offset 0x1808307b0
		Virtual Method Slot: 65535

	Method: TryGetSystem:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0082FDF0
		Ram Offset 0x1808309f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: ProjectM.UI.NewsManagerSystem
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082FE90
		Ram Offset 0x180830a90
		Virtual Method Slot: 65535

	Method: ShowTooltipIfHovered:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082FD60
		Ram Offset 0x180830960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
