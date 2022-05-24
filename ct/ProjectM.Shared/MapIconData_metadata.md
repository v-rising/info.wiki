Type: ProjectM.MapIconData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: IsSiegeWeapon
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ShowOnMinimap
		Type: System.Boolean
		Offset in Defining Type: 0x1
		Has Default: False

	Field: ClampOnMinimap
		Type: System.Boolean
		Offset in Defining Type: 0x2
		Has Default: False

	Field: ShowOutsideVision
		Type: System.Boolean
		Offset in Defining Type: 0x3
		Has Default: False

	Field: RequiresReveal
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SkipRevealForDestroy
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Field: SkipRevealForMove
		Type: System.Boolean
		Offset in Defining Type: 0x6
		Has Default: False

	Field: RevealDistance
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RenderOrder
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: HeaderLocalizedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SubHeaderLocalizedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x20
		Has Default: False

	Field: TargetUser
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x30
		Has Default: False
