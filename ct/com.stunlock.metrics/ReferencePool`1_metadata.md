Type: StunMetrics.Collections.ReferencePool`1:
	Base Class: 
		System.Object

	Interfaces:

	Field: _ResizeLock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _IdCollection
		Type: StunMetrics.Collections.SafeIdCollection_RWLock
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Locks
		Type: StunShared.SpinLock[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Objects
		Type: TValue[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IsResizeable
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Capacity:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C58970
		Ram Offset 0x181c59b70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0576DFB0
		Ram Offset 0x18576f1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: resizeable
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: individualReferenceLocks
			Type: System.Boolean
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05769A80
		Ram Offset 0x18576ac80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Internal_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C56A40
		Ram Offset 0x181c57c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x0576AC60
		Ram Offset 0x18576be60
		Virtual Method Slot: 65535

	Method: New:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x0576B110
		Ram Offset 0x18576c310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: TValue
			Default Value: 
	Method: Internal_New:
		Accessibility: Private
		Return Type: StunMetrics.DataId
		File Offset 0x05765300
		Ram Offset 0x185766500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: TValue
			Default Value: 
	Method: Internal_VerifySize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05767CE0
		Ram Offset 0x185768ee0
		Virtual Method Slot: 65535

	Method: Return:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0576BC60
		Ram Offset 0x18576ce60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataId
			Type: StunMetrics.DataId
			Default Value: 
	Method: Internal_Return:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05765C80
		Ram Offset 0x185766e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetCopy:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x057611A0
		Ram Offset 0x1857623a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Internal_GetCopy:
		Accessibility: Private
		Return Type: TValue
		File Offset 0x05762E90
		Ram Offset 0x185764090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x057606D0
		Ram Offset 0x1857618d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`1<TValue>
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D2A610
		Ram Offset 0x183d2b810
		Virtual Method Slot: 5

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`2<TValue, T1>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D29260
		Ram Offset 0x183d2a460
		Virtual Method Slot: 6

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`3<TValue, T1, T2>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D28E40
		Ram Offset 0x183d2a040
		Virtual Method Slot: 7

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`4<TValue, T1, T2, T3>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
		Parameter 4:
			Name: param3
			Type: T3
			Default Value: 
	Method: Internal_Do:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x057624D0
		Ram Offset 0x1857636d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`1<TValue>
			Default Value: 
	Method: Internal_Do:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D2EA70
		Ram Offset 0x183d2fc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`2<TValue, T1>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
	Method: Internal_Do:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D2D830
		Ram Offset 0x183d2ea30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`3<TValue, T1, T2>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
	Method: Internal_Do:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D2D380
		Ram Offset 0x183d2e580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`4<TValue, T1, T2, T3>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
		Parameter 4:
			Name: param3
			Type: T3
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: TResult
		File Offset 0x03D2C920
		Ram Offset 0x183d2db20
		Virtual Method Slot: 8

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`2<TValue, TResult>
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: TResult
		File Offset 0x03D2B310
		Ram Offset 0x183d2c510
		Virtual Method Slot: 9

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`3<TValue, T1, TResult>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: TResult
		File Offset 0x03D2BCE0
		Ram Offset 0x183d2cee0
		Virtual Method Slot: 10

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`4<TValue, T1, T2, TResult>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: TResult
		File Offset 0x03D2B780
		Ram Offset 0x183d2c980
		Virtual Method Slot: 11

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`5<TValue, T1, T2, T3, TResult>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
		Parameter 4:
			Name: param3
			Type: T3
			Default Value: 
	Method: Internal_Get:
		Accessibility: Private
		Return Type: TResult
		File Offset 0x03D31010
		Ram Offset 0x183d32210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`2<TValue, TResult>
			Default Value: 
	Method: Internal_Get:
		Accessibility: Private
		Return Type: TResult
		File Offset 0x03D2F960
		Ram Offset 0x183d30b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`3<TValue, T1, TResult>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
	Method: Internal_Get:
		Accessibility: Private
		Return Type: TResult
		File Offset 0x03D303E0
		Ram Offset 0x183d315e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`4<TValue, T1, T2, TResult>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
	Method: Internal_Get:
		Accessibility: Private
		Return Type: TResult
		File Offset 0x03D2FB40
		Ram Offset 0x183d30d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: refFunc
			Type: StunMetrics.Collections.RefFuncDelegate`5<TValue, T1, T2, T3, TResult>
			Default Value: 
		Parameter 2:
			Name: param1
			Type: T1
			Default Value: 
		Parameter 3:
			Name: param2
			Type: T2
			Default Value: 
		Parameter 4:
			Name: param3
			Type: T3
			Default Value: 