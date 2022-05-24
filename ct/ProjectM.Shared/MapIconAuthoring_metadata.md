Type: ProjectM.MapIconAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IsSiegeWeapon
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ShowOnMinimap
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: ClampOnMinimap
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Field: ShowOutsideVision
		Type: System.Boolean
		Offset in Defining Type: 0x1B
		Has Default: False

	Field: ShowObjectRotation
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RequiresReveal
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: SkipRevealForDestroy
		Type: System.Boolean
		Offset in Defining Type: 0x1E
		Has Default: False

	Field: SkipRevealForMove
		Type: System.Boolean
		Offset in Defining Type: 0x1F
		Has Default: False

	Field: RevealDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RenderOrder
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: HeaderLocalizedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SubHeaderLocalizedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: NormalState
		Type: ProjectM.MapIconState
		Offset in Defining Type: 0x48
		Has Default: False

	Field: HoverState
		Type: ProjectM.MapIconState
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: VisualOverrides
		Type: ProjectM.MapIconStates[]
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: FadeDuration
		Type: System.Single
		Offset in Defining Type: 0x100
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592830
		Ram Offset 0x182593a30
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592AD0
		Ram Offset 0x182593cd0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02592B90
		Ram Offset 0x182593d90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02592CD0
		Ram Offset 0x182593ed0
		Virtual Method Slot: 65535
