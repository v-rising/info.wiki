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
		File Offset 0x03D5C920
		Ram Offset 0x183d5db20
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
		File Offset 0x03D5CEC0
		Ram Offset 0x183d5e0c0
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
		File Offset 0x03D581A0
		Ram Offset 0x183d593a0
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
		File Offset 0x03D58BA0
		Ram Offset 0x183d59da0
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
		File Offset 0x03D58430
		Ram Offset 0x183d59630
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
		File Offset 0x03D59350
		Ram Offset 0x183d5a550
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
		File Offset 0x03D5B6A0
		Ram Offset 0x183d5c8a0
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D587F0
		Ram Offset 0x183d599f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Return:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D58AB0
		Ram Offset 0x183d59cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: Return:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D58840
		Ram Offset 0x183d59a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D56010
		Ram Offset 0x183d57210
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
		File Offset 0x02658DB0
		Ram Offset 0x182659fb0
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
		File Offset 0x02658D10
		Ram Offset 0x182659f10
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
		File Offset 0x03D560C0
		Ram Offset 0x183d572c0
		Virtual Method Slot: 65535

	Method: Get:
		Accessibility: Public
		Return Type: TResult
		File Offset 0x02658EF0
		Ram Offset 0x18265a0f0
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
		File Offset 0x02659010
		Ram Offset 0x18265a210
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
		File Offset 0x02659090
		Ram Offset 0x18265a290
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
		File Offset 0x02658F60
		Ram Offset 0x18265a160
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