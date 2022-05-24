Type: ProjectM.ManagedMapIconData:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Field: PrefabGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: VisualOverrides
		Type: ProjectM.MapIconStates[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: NormalState
		Type: ProjectM.MapIconState
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HoverState
		Type: ProjectM.MapIconState
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HeaderLocalizedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: SubHeaderLocalizedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: ShowObjectRotation
		Type: System.Boolean
		Offset in Defining Type: 0xF0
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
