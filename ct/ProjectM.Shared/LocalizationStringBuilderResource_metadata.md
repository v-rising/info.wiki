Type: ProjectM.UI.LocalizationStringBuilderResource:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.UI.LocalizationStringBuilderResource/ResourceType
		ProjectM.UI.LocalizationStringBuilderResource/ReferenceType
		ProjectM.UI.LocalizationStringBuilderResource/NumericFormat

	Field: Key
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Type
		Type: ProjectM.UI.LocalizationStringBuilderResource/ResourceType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RefType
		Type: ProjectM.UI.LocalizationStringBuilderResource/ReferenceType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: NumFormat
		Type: ProjectM.UI.LocalizationStringBuilderResource/NumericFormat
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConstantValue
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ObjectReference
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FieldReference
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Component
		Type: UnityEngine.Object
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Modifiers
		Type: System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: GetValueFromFieldPath:
		Accessibility: Assembly
		Return Type: System.Object
		File Offset 0x02585E20
		Ram Offset 0x182587020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
		Parameter 1:
			Name: c
			Type: UnityEngine.Object
			Default Value: 
		Parameter 2:
			Name: fields
			Type: System.String[]
			Default Value: 
	Method: GetValue:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02586500
		Ram Offset 0x182587700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
	Method: GetModifiedFloat:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02585BD0
		Ram Offset 0x182586dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inValue
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
	Method: GetModifiedInt:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02585CF0
		Ram Offset 0x182586ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inValue
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
	Method: GetModifiedByte:
		Accessibility: Private
		Return Type: System.Byte
		File Offset 0x02585A90
		Ram Offset 0x182586c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inValue
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: sourceObject
			Type: UnityEngine.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
