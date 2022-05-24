Type: StunMetrics.Collections.DictionaryPool`2:
	Base Class: 
		System.Object

	Interfaces:

	Field: _ResizeKeysLock
		Type: System.Threading.ReaderWriterLockSlim
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Dictionary
		Type: StunMetrics.Collections.SafeDictionary`2<TKey,StunMetrics.DataId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Pool
		Type: StunMetrics.Collections.ReferencePool`1<TValue>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Keys
		Type: TKey[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _PoolIsResizeable
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FDD130
		Ram Offset 0x181fddd30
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
			Name: equalityComparer
			Type: System.Collections.Generic.IEqualityComparer`1<TKey>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FDD6D0
		Ram Offset 0x181fde2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pool
			Type: StunMetrics.Collections.ReferencePool`1<TValue>
			Default Value: 
		Parameter 1:
			Name: dictionaryCapacity
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: equalityComparer
			Type: System.Collections.Generic.IEqualityComparer`1<TKey>
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x01FD8290
		Ram Offset 0x181fd8e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: added
			Type: System.Boolean
			Default Value: 
	Method: TryGetId:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FD9110
		Ram Offset 0x181fd9d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: dataId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x01FD8520
		Ram Offset 0x181fd9120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
		Parameter 2:
			Name: added
			Type: System.Boolean
			Default Value: 
	Method: TryGetKey:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FD98C0
		Ram Offset 0x181fda4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: key
			Type: TKey
			Default Value: 
	Method: VerifySize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FDBC10
		Ram Offset 0x181fdc810
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FD8BE0
		Ram Offset 0x181fd97e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Return:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FD9020
		Ram Offset 0x181fd9c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Return:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FD8DB0
		Ram Offset 0x181fd99b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FD6100
		Ram Offset 0x181fd6d00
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
		File Offset 0x00E389B0
		Ram Offset 0x180e395b0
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
		File Offset 0x00E38910
		Ram Offset 0x180e39510
		Virtual Method Slot: 6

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
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeDictionary`2/SafeEnumerator<TKey, StunMetrics.DataId>
		File Offset 0x01FD61B0
		Ram Offset 0x181fd6db0
		Virtual Method Slot: 65535

	Method: Get:
		Accessibility: Public
		Return Type: TResult
		File Offset 0x00E38AF0
		Ram Offset 0x180e396f0
		Virtual Method Slot: 7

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
		File Offset 0x00E38C10
		Ram Offset 0x180e39810
		Virtual Method Slot: 8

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
		File Offset 0x00E38C90
		Ram Offset 0x180e39890
		Virtual Method Slot: 9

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
		File Offset 0x00E38B60
		Ram Offset 0x180e39760
		Virtual Method Slot: 10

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