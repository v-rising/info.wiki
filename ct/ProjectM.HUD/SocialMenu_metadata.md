Type: ProjectM.UI.SocialMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.SocialMenu/SocialMenuMemberData

	Field: SocialMenuMemberEntryData
		Type: ProjectM.UI.SocialMenu/SocialMenuMemberData
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Speaking
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ConnectedToVoiceChat
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: NotConnectedToVoiceChat
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: ConnectionStatus
		Type: LocalizedText
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: NotConnectedInfo
		Type: LocalizedText
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: NoVoipServerInfo
		Type: LocalizedText
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Social_MemberEntryParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: Social_MemberEntries
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.SocialMenu_MemberEntry,ProjectM.UI.SocialMenu_MemberEntry/Data>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: Social_MemberEntryPrefab
		Type: ProjectM.UI.SocialMenu_MemberEntry
		Offset in Defining Type: 0xF8
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238C080
		Ram Offset 0x18238d280
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__11_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0238C190
		Ram Offset 0x18238d390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.SocialMenu_MemberEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.SocialMenu_MemberEntry/Data
			Default Value: 