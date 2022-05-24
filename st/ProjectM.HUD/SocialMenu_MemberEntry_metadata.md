Type: ProjectM.UI.SocialMenu_MemberEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.SocialMenu_MemberEntry/Data

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Status
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Motion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x88
		Has Default: False

	Field: MutedIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SpeakingIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LKey_Status_Muted
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LKey_Status_Speaking
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: UserEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00C41D50
		Ram Offset 0x180c42950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.SocialMenu_MemberEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.SocialMenu_MemberEntry/Data
			Default Value: 
		Parameter 2:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.SocialMenu_MemberEntry, ProjectM.UI.SocialMenu_MemberEntry/Data>
			Default Value: 
		Parameter 3:
			Name: showPanel
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
