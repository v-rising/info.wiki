Type: ProjectM.FreeCameraComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: DefaultYaw
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DefaultPitch
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: BaseMovementSpeed
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LerpEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MouseRotationSensitivity
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SpeedChangeSensitivity
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: SpeedCrawlMultiplier
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SpeedBoostMultiplier
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: PositionLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RotationLerpStrength
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D66C0
		Ram Offset 0x1829d78c0
		Virtual Method Slot: 4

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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D6900
		Ram Offset 0x1829d7b00
		Virtual Method Slot: 65535
