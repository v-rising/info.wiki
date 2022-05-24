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
		File Offset 0x00DB18B0
		Ram Offset 0x180db24b0
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB1600
		Ram Offset 0x180db2200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB2180
		Ram Offset 0x180db2d80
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
		File Offset 0x00DB2140
		Ram Offset 0x180db2d40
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
		File Offset 0x00DB1540
		Ram Offset 0x180db2140
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedKeyValue
		File Offset 0x00DB14D0
		Ram Offset 0x180db20d0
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
		File Offset 0x00DB1070
		Ram Offset 0x180db1c70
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
		File Offset 0x00DB1170
		Ram Offset 0x180db1d70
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
		File Offset 0x00DB13B0
		Ram Offset 0x180db1fb0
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
		File Offset 0x00DB0F50
		Ram Offset 0x180db1b50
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
		File Offset 0x00DB1290
		Ram Offset 0x180db1e90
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
		File Offset 0x01B5A080
		Ram Offset 0x181b5ac80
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
		File Offset 0x00DB1C90
		Ram Offset 0x180db2890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.String
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB1C50
		Ram Offset 0x180db2850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB1DA0
		Ram Offset 0x180db29a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Int32
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB1EA0
		Ram Offset 0x180db2aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB1FA0
		Ram Offset 0x180db2ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01B5A180
		Ram Offset 0x181b5ad80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: T
			Default Value: 
	Method: GetValueString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00DB1930
		Ram Offset 0x180db2530
		Virtual Method Slot: 65535

	Method: UpdateFormat:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB1B00
		Ram Offset 0x180db2700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 