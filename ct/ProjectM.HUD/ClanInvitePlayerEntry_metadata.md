Type: ProjectM.UI.ClanInvitePlayerEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.ClanInvitePlayerEntry/Data

	Field: Text
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: RightPanel
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x78
		Has Default: False

	Field: InviteParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x80
		Has Default: False

	Field: InputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x88
		Has Default: False

	Field: PanelButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x90
		Has Default: False

	Field: InviteButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x98
		Has Default: False

	Field: CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Motion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: LKey_InvitePlayer
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LKey_PendingInvite
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: ShowInvitePanel
		Type: System.Boolean
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: OnShowInvitePanel
		Type: UnityEngine.Events.UnityAction
		Offset in Defining Type: 0xD8
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299CC70
		Ram Offset 0x18299de70
		Virtual Method Slot: 4

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299CDE0
		Ram Offset 0x18299dfe0
		Virtual Method Slot: 65535

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0299C960
		Ram Offset 0x18299db60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ClanInvitePlayerEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ClanInvitePlayerEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanInvitePlayerEntry, ProjectM.UI.ClanInvitePlayerEntry/Data>
			Default Value: 
		Parameter 4:
			Name: showPanel
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__12_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299CD70
		Ram Offset 0x18299df70
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__12_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0299CDD0
		Ram Offset 0x18299dfd0
		Virtual Method Slot: 65535
