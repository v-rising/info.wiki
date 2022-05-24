Type: Stunlock.Sequencer.Blackboard:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _Data
		Type: System.Void*
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E83290
		Ram Offset 0x185e84490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardBuffer
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E831F0
		Ram Offset 0x185e843f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardArray
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E83390
		Ram Offset 0x185e84590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardArray
			Type: Unity.Collections.NativeSlice`1<System.Byte>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardPtr
			Type: System.Void*
			Default Value: 
		Parameter 1:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: ReadRegister:
		Accessibility: Public
		Return Type: T
		File Offset 0x04841590
		Ram Offset 0x184842790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registerIndex
			Type: System.Int32
			Default Value: 
	Method: WriteRegister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04841630
		Ram Offset 0x184842830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registerIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: CopyRegister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E82F40
		Ram Offset 0x185e84140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromRegisterIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: toRegisterIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: registerType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: CopyRegister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04841240
		Ram Offset 0x184842440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromRegisterIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: toRegisterIndex
			Type: System.Int32
			Default Value: 