Type: ProjectM.ManagedPerkData:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Description
		Type: ProjectM.UI.LocalizedStringBuilderBase
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Value
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LootValue
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: ID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x48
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
