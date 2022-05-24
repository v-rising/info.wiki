Type: ProjectM.ShowOnBuffBarData:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Field: UseParentNameAndDescription
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Header
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Description
		Type: ProjectM.UI.LocalizedStringBuilderBase
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x40
		Has Default: False

	Method: System.ICloneable.Clone:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
