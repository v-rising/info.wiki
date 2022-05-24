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
		File Offset 0x00BD09C0
		Ram Offset 0x180bd15c0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049392D0
		Ram Offset 0x184939ed0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04939340
		Ram Offset 0x184939f40
		Virtual Method Slot: 9

	Method: GetFreeParentIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04939210
		Ram Offset 0x184939e10
		Virtual Method Slot: 65535

	Method: ReturnId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04939380
		Ram Offset 0x184939f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
