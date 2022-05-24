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
		File Offset 0x02D28050
		Ram Offset 0x182d29250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<System.String>
			Default Value: 
	Method: remove_OnWrite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D28170
		Ram Offset 0x182d29370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Action`1<System.String>
			Default Value: 
	Method: get_CanRead:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 7

	Method: get_CanSeek:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 8

	Method: get_CanWrite:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 9

	Method: Flush:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D27D00
		Ram Offset 0x182d28f00
		Virtual Method Slot: 19

	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x02D280F0
		Ram Offset 0x182d292f0
		Virtual Method Slot: 10

	Method: get_Position:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x02D28130
		Ram Offset 0x182d29330
		Virtual Method Slot: 11

	Method: set_Position:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D28210
		Ram Offset 0x182d29410
		Virtual Method Slot: 12

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Read:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02D27DD0
		Ram Offset 0x182d28fd0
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
		File Offset 0x02D27E10
		Ram Offset 0x182d29010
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
		File Offset 0x02D27E50
		Ram Offset 0x182d29050
		Virtual Method Slot: 27

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D27E90
		Ram Offset 0x182d29090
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
		File Offset 0x02D27FF0
		Ram Offset 0x182d291f0
		Virtual Method Slot: 65535
