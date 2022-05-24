Type: ProjectM.FileUserList:
	Base Class: 
		System.Object

	Interfaces:
		System.Collections.Generic.IEnumerable`1<System.UInt64>
		System.Collections.IEnumerable

	Nested Types:
		ProjectM.FileUserList/<>c

	Field: _Set
		Type: System.Collections.Generic.HashSet`1<System.UInt64>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _FileInfo
		Type: System.IO.FileInfo
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D4750
		Ram Offset 0x1829d5950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D4280
		Ram Offset 0x1829d5480
		Virtual Method Slot: 65535

	Method: Save:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D4520
		Ram Offset 0x1829d5720
		Virtual Method Slot: 65535

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D4110
		Ram Offset 0x1829d5310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: System.UInt64
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D44C0
		Ram Offset 0x1829d56c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: System.UInt64
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D4170
		Ram Offset 0x1829d5370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: System.UInt64
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<System.UInt64>
		File Offset 0x029D41D0
		Ram Offset 0x1829d53d0
		Virtual Method Slot: 4

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x029D41D0
		Ram Offset 0x1829d53d0
		Virtual Method Slot: 5
