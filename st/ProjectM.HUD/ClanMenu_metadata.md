Type: ProjectM.UI.ClanMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.ClanMenu/StateToView
		ProjectM.UI.ClanMenu/MemberContextMenuData

	Field: Views
		Type: ProjectM.UI.ClanMenu/StateToView[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: CreateOrEditClan_NameInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x78
		Has Default: False

	Field: CreateOrEditClan_NameInputFieldErrorText
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: CreateOrEditClan_MottoInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CreateOrEditClan_MottoInputFieldErrorText
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: CreateOrEditClan_HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: CreateOrEditClan_CreateClanButtonText
		Type: LocalizedText
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: NoClan_CreateClanButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: CreateOrEditClan_CreateClanButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: CreateOrEditClan_CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: InClan_ClanNameText
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: InClan_ClanMottoText
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: InClan_EditMottoParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: InClan_EditMottoInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: InClan_EditMottoConfirmButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: InClan_EditMottoCancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: InClan_MemberEntryParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: InClan_LeaveClanButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: InClan_EditClanButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x100
		Has Default: False

	Field: InClan_InvitePlayerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x108
		Has Default: False

	Field: InClan_MemberCountText
		Type: LocalizedText
		Offset in Defining Type: 0x110
		Has Default: False

	Field: InClan_OnlineMembersText
		Type: LocalizedText
		Offset in Defining Type: 0x118
		Has Default: False

	Field: InClan_LeaveClanPopupPrefab
		Type: ProjectM.UI.ClanMenu_LeaveClanPopup
		Offset in Defining Type: 0x120
		Has Default: False

	Field: InClan_InvitePlayerPopupPrefab
		Type: ProjectM.UI.ClanMenu_InvitePlayerPopup
		Offset in Defining Type: 0x128
		Has Default: False

	Field: InClan_MemberEntryPrefab
		Type: ProjectM.UI.ClanMenu_MemberEntry
		Offset in Defining Type: 0x130
		Has Default: False

	Field: MemberContextMenu
		Type: ProjectM.UI.ClanMenu/MemberContextMenuData
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LKey_CreateClan_Confirm
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x198
		Has Default: False

	Field: LKey_EditClan_Confirm
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: LKey_InvalidInput_AllSpaces
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: LKey_CreateClan
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: LKey_EditClan
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: LKey_ClanName
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: LKey_ClanMotto
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: InClan_MemberEntries
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanMenu_MemberEntry,ProjectM.UI.ClanMenu_MemberEntry/Data>
		Offset in Defining Type: 0x208
		Has Default: False

	Method: AnyInputFieldFocused:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x010F9E50
		Ram Offset 0x1810faa50
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FA1E0
		Ram Offset 0x1810fade0
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__37_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010FA2F0
		Ram Offset 0x1810faef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ClanMenu_MemberEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ClanMenu_MemberEntry/Data
			Default Value: 