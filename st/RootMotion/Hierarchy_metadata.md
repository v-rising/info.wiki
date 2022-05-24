Type: RootMotion.Hierarchy:
	Base Class: 
		System.Object

	Interfaces:

	Method: HierarchyIsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B7080
		Ram Offset 0x1839b7c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bones
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: ContainsDuplicate:
		Accessibility: Public
		Return Type: UnityEngine.Object
		File Offset 0x039B6900
		Ram Offset 0x1839b7500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: objects
			Type: UnityEngine.Object[]
			Default Value: 
	Method: IsAncestor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B7120
		Ram Offset 0x1839b7d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: ancestor
			Type: UnityEngine.Transform
			Default Value: 
	Method: ContainsChild:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B67F0
		Ram Offset 0x1839b73f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: child
			Type: UnityEngine.Transform
			Default Value: 
	Method: AddAncestors:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B6580
		Ram Offset 0x1839b7180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: blocker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: array
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GetAncestor:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x039B6A30
		Ram Offset 0x1839b7630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: minChildCount
			Type: System.Int32
			Default Value: 
	Method: GetFirstCommonAncestor:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x039B6EF0
		Ram Offset 0x1839b7af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t1
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: t2
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetFirstCommonAncestor:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x039B6D20
		Ram Offset 0x1839b7920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transforms
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: GetFirstCommonAncestorRecursive:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x039B6B50
		Ram Offset 0x1839b7750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: transforms
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: IsCommonAncestor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B7290
		Ram Offset 0x1839b7e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: transforms
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
