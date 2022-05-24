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
		Offset in Defining Type: 0x2FBC3
		Has Default: False

	Method: get_AllAssemblies:
		Accessibility: Public
		Return Type: System.Reflection.Assembly[]
		File Offset 0x01211B70
		Ram Offset 0x181212770
		Virtual Method Slot: 65535

	Method: GetAllTypesWithAttributeAsEnumerable:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x01211A20
		Ram Offset 0x181212620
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
		File Offset 0x01211AB0
		Ram Offset 0x1812126b0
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
		File Offset 0x00557100
		Ram Offset 0x180557d00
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
		File Offset 0x00556C80
		Ram Offset 0x180557880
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
		File Offset 0x00556E80
		Ram Offset 0x180557a80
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
		File Offset 0x00557250
		Ram Offset 0x180557e50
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
		File Offset 0x005574C0
		Ram Offset 0x1805580c0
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
		File Offset 0x005576E0
		Ram Offset 0x1805582e0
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
		File Offset 0x00557900
		Ram Offset 0x180558500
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
		File Offset 0x00556BF0
		Ram Offset 0x1805577f0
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
		File Offset 0x012118A0
		Ram Offset 0x1812124a0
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
		File Offset 0x00556BF0
		Ram Offset 0x1805577f0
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
		File Offset 0x01211920
		Ram Offset 0x181212520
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
		File Offset 0x00556BF0
		Ram Offset 0x1805577f0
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
		File Offset 0x012119A0
		Ram Offset 0x1812125a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: bindingFlags
			Type: System.Reflection.BindingFlags
			Default Value: 52