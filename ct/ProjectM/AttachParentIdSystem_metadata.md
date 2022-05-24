Type: ProjectM.AttachParentIdSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _FreeIndexes
		Type: Unity.Collections.NativeList`1<System.Int32>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CurrentIndex
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetHighestParentIdIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76B10
		Ram Offset 0x180c77d10
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022D27E0
		Ram Offset 0x1822d39e0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022D2850
		Ram Offset 0x1822d3a50
		Virtual Method Slot: 9

	Method: GetFreeParentIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x022D2720
		Ram Offset 0x1822d3920
		Virtual Method Slot: 65535

	Method: ReturnId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D2890
		Ram Offset 0x1822d3a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
