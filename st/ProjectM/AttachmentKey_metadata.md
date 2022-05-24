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
		File Offset 0x04939CA0
		Ram Offset 0x18493a8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CreateCustomizationKey:
		Accessibility: Public
		Return Type: ProjectM.AttachmentKey
		File Offset 0x04939C70
		Ram Offset 0x18493a870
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
		File Offset 0x04939D50
		Ram Offset 0x18493a950
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.AttachmentKey
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04939CD0
		Ram Offset 0x18493a8d0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04939DE0
		Ram Offset 0x18493a9e0
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04939E50
		Ram Offset 0x18493aa50
		Virtual Method Slot: 3

	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04939EC0
		Ram Offset 0x18493aac0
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
		File Offset 0x04939D50
		Ram Offset 0x18493a950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.AttachmentKey
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.AttachmentKey
			Default Value: 