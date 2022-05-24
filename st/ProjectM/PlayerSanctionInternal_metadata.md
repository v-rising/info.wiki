Type: Epic.OnlineServices.Sanctions.PlayerSanctionInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_TimePlaced
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Action
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TimeExpires
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ReferenceId
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_TimePlaced:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00DB49C0
		Ram Offset 0x180db55c0
		Virtual Method Slot: 65535

	Method: set_TimePlaced:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_Action:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04816380
		Ram Offset 0x184816f80
		Virtual Method Slot: 65535

	Method: set_Action:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04816460
		Ram Offset 0x184817060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_TimeExpires:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_TimeExpires:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A1F020
		Ram Offset 0x181a1fc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: get_ReferenceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x048163F0
		Ram Offset 0x184816ff0
		Virtual Method Slot: 65535

	Method: set_ReferenceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048164D0
		Ram Offset 0x1848170d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04816200
		Ram Offset 0x184816e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Sanctions.PlayerSanction
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048162F0
		Ram Offset 0x184816ef0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04816190
		Ram Offset 0x184816d90
		Virtual Method Slot: 5
