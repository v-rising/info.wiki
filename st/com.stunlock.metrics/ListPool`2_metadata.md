Type: StunMetrics.Collections.ListPool`2:
	Base Class: 
		System.Object

	Interfaces:

	Field: _ListSystem
		Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Data
		Type: StunMetrics.Collections.DictionaryPool`2<TKey,TValue>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x017ECBE0
		Ram Offset 0x1817ed7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listSystem
			Type: StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId>
			Default Value: 
		Parameter 1:
			Name: data
			Type: StunMetrics.Collections.DictionaryPool`2<TKey, TValue>
			Default Value: 
	Method: GetOrAdd:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x04E3AE00
		Ram Offset 0x184e3ba00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listStartNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 2:
			Name: added
			Type: System.Boolean
			Default Value: 
	Method: ForEach:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E3A910
		Ram Offset 0x184e3b510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listStartNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
		Parameter 1:
			Name: doRef
			Type: StunMetrics.Collections.RefActionDelegate`1<TValue>
			Default Value: 
	Method: GetListEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SafeEnumerator`2<StunMetrics.DataId, StunMetrics.Collections.ListSystem`1/Enumerator<StunMetrics.DataId>>
		File Offset 0x04E3ABD0
		Ram Offset 0x184e3b7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: ReturnList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E3B200
		Ram Offset 0x184e3be00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E43B10
		Ram Offset 0x180e44710
		Virtual Method Slot: 4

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
	Method: Get:
		Accessibility: Public
		Return Type: TResult
		File Offset 0x00E43C10
		Ram Offset 0x180e44810
		Virtual Method Slot: 5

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
		File Offset 0x00E43B60
		Ram Offset 0x180e44760
		Virtual Method Slot: 6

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