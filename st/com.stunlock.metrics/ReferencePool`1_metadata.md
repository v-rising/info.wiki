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
		File Offset 0x0499B0A0
		Ram Offset 0x18499bca0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0515EDE0
		Ram Offset 0x18515f9e0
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
		File Offset 0x0515AFF0
		Ram Offset 0x18515bbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Internal_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04998200
		Ram Offset 0x184998e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: New:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x0515C080
		Ram Offset 0x18515cc80
		Virtual Method Slot: 65535

	Method: New:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x0515C530
		Ram Offset 0x18515d130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: TValue
			Default Value: 
	Method: Internal_New:
		Accessibility: Private
		Return Type: StunMetrics.DataId
		File Offset 0x05156E00
		Ram Offset 0x185157a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: TValue
			Default Value: 
	Method: Internal_VerifySize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x051596D0
		Ram Offset 0x18515a2d0
		Virtual Method Slot: 65535

	Method: Return:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0515CE40
		Ram Offset 0x18515da40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataId
			Type: StunMetrics.DataId
			Default Value: 
	Method: Internal_Return:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05157780
		Ram Offset 0x185158380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetCopy:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x051534E0
		Ram Offset 0x1851540e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Internal_GetCopy:
		Accessibility: Private
		Return Type: TValue
		File Offset 0x05154DF0
		Ram Offset 0x1851559f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05152B50
		Ram Offset 0x185153750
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
		File Offset 0x021B1E30
		Ram Offset 0x1821b2a30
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
		File Offset 0x021B0A80
		Ram Offset 0x1821b1680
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
		File Offset 0x021B0660
		Ram Offset 0x1821b1260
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
		File Offset 0x05154570
		Ram Offset 0x185155170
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
		File Offset 0x021B6290
		Ram Offset 0x1821b6e90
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
		File Offset 0x021B5050
		Ram Offset 0x1821b5c50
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
		File Offset 0x021B4BA0
		Ram Offset 0x1821b57a0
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
		File Offset 0x021B4140
		Ram Offset 0x1821b4d40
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
		File Offset 0x021B2B30
		Ram Offset 0x1821b3730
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
		File Offset 0x021B3500
		Ram Offset 0x1821b4100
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
		File Offset 0x021B2FA0
		Ram Offset 0x1821b3ba0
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
		File Offset 0x021B8830
		Ram Offset 0x1821b9430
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
		File Offset 0x021B7180
		Ram Offset 0x1821b7d80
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
		File Offset 0x021B7C00
		Ram Offset 0x1821b8800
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
		File Offset 0x021B7360
		Ram Offset 0x1821b7f60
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