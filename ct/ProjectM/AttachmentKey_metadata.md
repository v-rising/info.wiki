Type: ProjectM.AttachmentKey:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.AttachmentKey>

	Field: CustomizationIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EquipmentPrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: CustomizationCategory
		Type: ProjectM.CustomizationCategoryEnum
		Offset in Defining Type: 0x8
		Has Default: False

	Field: IsEquipment
		Type: System.Boolean
		Offset in Defining Type: 0x9
		Has Default: False

	Method: CreateEquipmentKey:
		Accessibility: Public
		Return Type: ProjectM.AttachmentKey
		File Offset 0x022D31B0
		Ram Offset 0x1822d43b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CreateCustomizationKey:
		Accessibility: Public
		Return Type: ProjectM.AttachmentKey
		File Offset 0x022D3180
		Ram Offset 0x1822d4380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: categoryEnum
			Type: ProjectM.CustomizationCategoryEnum
			Default Value: 
		Parameter 1:
			Name: customizationIndex
			Type: System.Int32
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022D3260
		Ram Offset 0x1822d4460
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.AttachmentKey
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022D31E0
		Ram Offset 0x1822d43e0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x022D32F0
		Ram Offset 0x1822d44f0
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D3360
		Ram Offset 0x1822d4560
		Virtual Method Slot: 3

	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022D33D0
		Ram Offset 0x1822d45d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.AttachmentKey
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.AttachmentKey
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022D3260
		Ram Offset 0x1822d4460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.AttachmentKey
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.AttachmentKey
			Default Value: 