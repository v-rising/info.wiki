Type: ProjectM.UnityReflectionUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.UnityReflectionUtilities/<>c

	Method: IsGameObjectOrComponentType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E1570
		Ram Offset 0x1827e2770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsWeakAssetReference:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E1770
		Ram Offset 0x1827e2970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsAssetType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E13F0
		Ram Offset 0x1827e25f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: TryGetEnumerableType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E1800
		Ram Offset 0x1827e2a00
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
		File Offset 0x027E1E70
		Ram Offset 0x1827e3070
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
		File Offset 0x027E14F0
		Ram Offset 0x1827e26f0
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
		File Offset 0x027E1670
		Ram Offset 0x1827e2870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: GetFieldIncludeBaseTypes:
		Accessibility: Public
		Return Type: System.Reflection.FieldInfo
		File Offset 0x027E10F0
		Ram Offset 0x1827e22f0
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
		File Offset 0x027E1370
		Ram Offset 0x1827e2570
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
		File Offset 0x027E1230
		Ram Offset 0x1827e2430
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