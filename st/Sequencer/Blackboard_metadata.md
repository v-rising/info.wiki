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
		File Offset 0x0455DDD0
		Ram Offset 0x18455e9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardBuffer
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455DD30
		Ram Offset 0x18455e930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardArray
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455DED0
		Ram Offset 0x18455ead0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardArray
			Type: Unity.Collections.NativeSlice`1<System.Byte>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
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
		File Offset 0x02BA3B30
		Ram Offset 0x182ba4730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registerIndex
			Type: System.Int32
			Default Value: 
	Method: WriteRegister:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BA3BD0
		Ram Offset 0x182ba47d0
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
		File Offset 0x0455DA80
		Ram Offset 0x18455e680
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
		File Offset 0x02BA37E0
		Ram Offset 0x182ba43e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromRegisterIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: toRegisterIndex
			Type: System.Int32
			Default Value: 