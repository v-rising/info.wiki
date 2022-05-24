Type: ProjectM.UI.VOIPMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: ConnectButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x70
		Has Default: False

	Field: DisconnectButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Status
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Coordinates
		Type: LocalizedText
		Offset in Defining Type: 0x88
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
