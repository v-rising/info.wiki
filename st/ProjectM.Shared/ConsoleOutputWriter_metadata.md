Type: ProjectM.ConsoleOutputWriter:
	Base Class: 
		System.IO.Stream

	Interfaces:

	Field: OnWrite
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: _LogBuffer
		Type: System.Text.StringBuilder
		Offset in Defining Type: 0xFFFFFFFF80000000
		Has Default: False

	Method: add_OnWrite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C73D0
		Ram Offset 0x1813c7fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<System.String>
			Default Value: 
	Method: remove_OnWrite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C74F0
		Ram Offset 0x1813c80f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<System.String>
			Default Value: 
	Method: get_CanRead:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 7

	Method: get_CanSeek:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 8

	Method: get_CanWrite:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 9

	Method: Flush:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C7080
		Ram Offset 0x1813c7c80
		Virtual Method Slot: 19

	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x013C7470
		Ram Offset 0x1813c8070
		Virtual Method Slot: 10

	Method: get_Position:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x013C74B0
		Ram Offset 0x1813c80b0
		Virtual Method Slot: 11

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C7590
		Ram Offset 0x1813c8190
		Virtual Method Slot: 12

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Read:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x013C7150
		Ram Offset 0x1813c7d50
		Virtual Method Slot: 28

		Parameter 0:
			Name: buffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: Seek:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x013C7190
		Ram Offset 0x1813c7d90
		Virtual Method Slot: 26

		Parameter 0:
			Name: offset
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: origin
			Type: System.IO.SeekOrigin
			Default Value: 
	Method: SetLength:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C71D0
		Ram Offset 0x1813c7dd0
		Virtual Method Slot: 27

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C7210
		Ram Offset 0x1813c7e10
		Virtual Method Slot: 30

		Parameter 0:
			Name: buffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C7370
		Ram Offset 0x1813c7f70
		Virtual Method Slot: 65535
