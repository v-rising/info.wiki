Type: StunShared.UI.UI_Cache`1:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Prefab
		Type: T
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Parent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <Elements>k__BackingField
		Type: System.Collections.Generic.List`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _CachedEntries
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: usedElementIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: usedElementsLastFrame
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Elements:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<T>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_Elements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0456D350
		Ram Offset 0x18456e550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefab
			Type: T
			Default Value: 
		Parameter 1:
			Name: parent
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 2:
			Name: cachedEntries
			Type: System.Int32
			Default Value: -1
		Parameter 3:
			Name: preInstantiatedEntries
			Type: System.Collections.Generic.List`1<T>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0456D500
		Ram Offset 0x18456e700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: prefabs
			Type: T[]
			Default Value: 
	Method: SetParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: UnityEngine.RectTransform
			Default Value: 
	Method: StartUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0456D340
		Ram Offset 0x18456e540
		Virtual Method Slot: 65535

	Method: GetElement:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0456D160
		Ram Offset 0x18456e360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 0
	Method: InstantiateElement:
		Accessibility: Private
		Return Type: T
		File Offset 0x0456D270
		Ram Offset 0x18456e470
		Virtual Method Slot: 65535

	Method: EndUpdate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0456D0B0
		Ram Offset 0x18456e2b0
		Virtual Method Slot: 65535

	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0456CF00
		Ram Offset 0x18456e100
		Virtual Method Slot: 65535
