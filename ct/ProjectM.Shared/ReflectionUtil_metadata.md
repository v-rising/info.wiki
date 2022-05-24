Type: ProjectM.ReflectionUtil:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
		ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
		ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
		ProjectM.ReflectionUtil/<GetAllFields>d__14`1
		ProjectM.ReflectionUtil/<GetAllFields>d__15
		ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
		ProjectM.ReflectionUtil/<GetAllProperties>d__17

	Static Field: _allAssemblies
		Type: System.Reflection.Assembly[]
		Offset in Defining Type: 0x74D80E8
		Has Default: False

	Method: get_AllAssemblies:
		Accessibility: Public
		Return Type: System.Reflection.Assembly[]
		File Offset 0x02BDB4B0
		Ram Offset 0x182bdc6b0
		Virtual Method Slot: 65535

	Method: GetAllTypesWithAttributeAsEnumerable:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x02BDB360
		Ram Offset 0x182bdc560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assembly
			Type: System.Reflection.Assembly
			Default Value: 
		Parameter 1:
			Name: attribute
			Type: System.Type
			Default Value: 
	Method: GetAllTypesWithAttribute:
		Accessibility: Public
		Return Type: System.Type[]
		File Offset 0x02BDB3F0
		Ram Offset 0x182bdc5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assembly
			Type: System.Reflection.Assembly
			Default Value: 
		Parameter 1:
			Name: attribute
			Type: System.Type
			Default Value: 
	Method: GetNestedObject:
		Accessibility: Public
		Return Type: T
		File Offset 0x03FBFD70
		Ram Offset 0x183fc0f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.String
			Default Value: 
	Method: GetFieldOrProperty:
		Accessibility: Public
		Return Type: T
		File Offset 0x03FBF8F0
		Ram Offset 0x183fc0af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetField:
		Accessibility: Public
		Return Type: T
		File Offset 0x03FBFAF0
		Ram Offset 0x183fc0cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetProperty:
		Accessibility: Public
		Return Type: T
		File Offset 0x03FBFEC0
		Ram Offset 0x183fc10c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: SetFieldOrProperty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03FC0130
		Ram Offset 0x183fc1330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value
			Type: T
			Default Value: 
		Parameter 3:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: SetField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03FC0350
		Ram Offset 0x183fc1550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value
			Type: T
			Default Value: 
		Parameter 3:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: SetProperty:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03FC0570
		Ram Offset 0x183fc1770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value
			Type: T
			Default Value: 
		Parameter 3:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetAllFieldsOrProperties:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<T>
		File Offset 0x03FBF860
		Ram Offset 0x183fc0a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetAllFieldsOrProperties:
		Accessibility: Public
		Return Type: System.Collections.IEnumerable
		File Offset 0x02BDB1E0
		Ram Offset 0x182bdc3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetAllFields:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<T>
		File Offset 0x03FBF860
		Ram Offset 0x183fc0a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetAllFields:
		Accessibility: Public
		Return Type: System.Collections.IEnumerable
		File Offset 0x02BDB260
		Ram Offset 0x182bdc460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetAllProperties:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<T>
		File Offset 0x03FBF860
		Ram Offset 0x183fc0a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52
	Method: GetAllProperties:
		Accessibility: Public
		Return Type: System.Collections.IEnumerable
		File Offset 0x02BDB2E0
		Ram Offset 0x182bdc4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52