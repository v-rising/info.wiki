Type: ProjectM.UnityReflectionUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.UnityReflectionUtilities/<>c

	Method: IsGameObjectOrComponentType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE4E10
		Ram Offset 0x180fe5a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsWeakAssetReference:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE5010
		Ram Offset 0x180fe5c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsAssetType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE4C90
		Ram Offset 0x180fe5890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: TryGetEnumerableType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE50A0
		Ram Offset 0x180fe5ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enumerableOuterType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: enumerableInnerType
			Type: System.Type
			Default Value: 
	Method: TypeOrEnumeratedTypeIsAssignableFrom:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE5710
		Ram Offset 0x180fe6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeToTest
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: baseType
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: assignableType
			Type: System.Type
			Default Value: 
	Method: IsEnumerableNonAsset:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE4D90
		Ram Offset 0x180fe5990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: allowOnlyAssetEnumerable
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: enumerableType
			Type: System.Type
			Default Value: 
	Method: IsUnityValueNull:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE4F10
		Ram Offset 0x180fe5b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: GetFieldIncludeBaseTypes:
		Accessibility: Public
		Return Type: System.Reflection.FieldInfo
		File Offset 0x00FE4990
		Ram Offset 0x180fe5590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: field
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: flags
			Type: System.Reflection.BindingFlags
			Default Value: 
	Method: GetFieldsIncludeBaseTypes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Reflection.FieldInfo>
		File Offset 0x00FE4C10
		Ram Offset 0x180fe5810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: flags
			Type: System.Reflection.BindingFlags
			Default Value: 
	Method: GetFieldsIncludeBaseTypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FE4AD0
		Ram Offset 0x180fe56d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: flags
			Type: System.Reflection.BindingFlags
			Default Value: 
		Parameter 2:
			Name: fields
			Type: System.Collections.Generic.List`1<System.Reflection.FieldInfo>
			Default Value: 