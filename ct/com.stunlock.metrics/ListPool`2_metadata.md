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
		File Offset 0x01D844C0
		Ram Offset 0x181d856c0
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
		File Offset 0x01D83DD0
		Ram Offset 0x181d84fd0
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
		File Offset 0x01D838E0
		Ram Offset 0x181d84ae0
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
		File Offset 0x01D83BA0
		Ram Offset 0x181d84da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: ReturnList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D841D0
		Ram Offset 0x181d853d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listNode
			Type: StunMetrics.Collections.ListNodeId
			Default Value: 
	Method: Do:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02663F10
		Ram Offset 0x182665110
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
		File Offset 0x02664010
		Ram Offset 0x182665210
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
		File Offset 0x02663F60
		Ram Offset 0x182665160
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