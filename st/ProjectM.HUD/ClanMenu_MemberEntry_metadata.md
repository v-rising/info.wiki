Type: ProjectM.UI.ClanMenu_MemberEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.ClanMenu_MemberEntry/Data

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: You
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Location
		Type: LocalizedText
		Offset in Defining Type: 0x88
		Has Default: False

	Field: RoleIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Motion
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0x98
		Has Default: False

	Field: NameColor_You
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: NameColor_NotYou
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Alpha_Online
		Type: System.Single
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Alpha_Offline
		Type: System.Single
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: RoleIcon_Leader
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: RoleIcon_Officer
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: RoleIcon_Member
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LKey_Offline
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: UserEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x010F9FC0
		Ram Offset 0x1810fabc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.ClanMenu_MemberEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.ClanMenu_MemberEntry/Data
			Default Value: 
		Parameter 2:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ClanMenu_MemberEntry, ProjectM.UI.ClanMenu_MemberEntry/Data>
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
