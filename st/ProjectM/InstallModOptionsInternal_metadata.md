Type: Epic.OnlineServices.Mods.InstallModOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Mod
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_RemoveAfterExit
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD59A0
		Ram Offset 0x184ad65a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: set_Mod:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD5A10
		Ram Offset 0x184ad6610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Mods.ModIdentifier
			Default Value: 
	Method: set_RemoveAfterExit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD5A90
		Ram Offset 0x184ad6690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD5820
		Ram Offset 0x184ad6420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Mods.InstallModOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD5910
		Ram Offset 0x184ad6510
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD57B0
		Ram Offset 0x184ad63b0
		Virtual Method Slot: 5
