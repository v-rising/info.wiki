Type: ProjectM.Network.AdminEventAttribute:
	Base Class: 
		System.Attribute

	Interfaces:

	Field: MinRequiredLevel
		Type: ProjectM.AdminLevel
		Offset in Defining Type: 0x10
		Has Default: False

	Field: MinRequiredAuthMethod
		Type: ProjectM.AdminAuthMethod
		Offset in Defining Type: 0x14
		Has Default: False

	Field: UseSharedSystem
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022F2B00
		Ram Offset 0x1822f3d00
		Virtual Method Slot: 65535
