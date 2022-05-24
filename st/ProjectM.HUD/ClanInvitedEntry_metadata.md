Type: ProjectM.UI.ClanInvitedEntry:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.ClanInvitedEntry/Data

	Field: Text
		Type: LocalizedText
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ClanNameText
		Type: LocalizedText
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Accept
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Decline
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ClanEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x38
		Has Default: False

	Method: UpdateEntry:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x010F6000
		Ram Offset 0x1810f6c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Nullable`1<ProjectM.UI.ClanInvitedEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
