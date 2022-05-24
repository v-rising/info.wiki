Type: StunLocalization.LocalizedKeyValue:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: StringValue
		Type: StunLocalization.StringValue
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IntValue
		Type: StunLocalization.IntValue
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FloatValue
		Type: StunLocalization.FloatValue
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ObjectValue
		Type: StunLocalization.ObjectValue
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ValueType
		Type: System.Type
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Key
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0258B2D0
		Ram Offset 0x18258c4d0
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258B020
		Ram Offset 0x18258c220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258BBA0
		Ram Offset 0x18258cda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: kv1
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
		Parameter 1:
			Name: kv2
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258BB60
		Ram Offset 0x18258cd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: string1
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
		Parameter 1:
			Name: string2
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258AF60
		Ram Offset 0x18258c160
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x0258AEF0
		Ram Offset 0x18258c0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x0258AA90
		Ram Offset 0x18258bc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.String
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x0258AB90
		Ram Offset 0x18258bd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x0258ADD0
		Ram Offset 0x18258bfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x0258A970
		Ram Offset 0x18258bb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: format
			Type: System.String
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x0258ACB0
		Ram Offset 0x18258beb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: format
			Type: System.String
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x039D36A0
		Ram Offset 0x1839d48a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258B6B0
		Ram Offset 0x18258c8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.String
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258B670
		Ram Offset 0x18258c870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258B7C0
		Ram Offset 0x18258c9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Int32
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258B8C0
		Ram Offset 0x18258cac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258B9C0
		Ram Offset 0x18258cbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039D37A0
		Ram Offset 0x1839d49a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: T
			Default Value: 
	Method: GetValueString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0258B350
		Ram Offset 0x18258c550
		Virtual Method Slot: 65535

	Method: UpdateFormat:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258B520
		Ram Offset 0x18258c720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 