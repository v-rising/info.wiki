Type: ProjectM.CloudCookieAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Alpha
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Scale
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: TextureIndex
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: WrapMode
		Type: ProjectM.CloudWrapModeEnum
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ThresholdMode
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Field: MipLevel
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Speed
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Size
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CloudType
		Type: ProjectM.CloudTypeEnum
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InvertColors
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: VolumetricMultiplier
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A10070
		Ram Offset 0x184a10c70
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A10000
		Ram Offset 0x184a10c00
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0FEB0
		Ram Offset 0x184a10ab0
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
		File Offset 0x04A100E0
		Ram Offset 0x184a10ce0
		Virtual Method Slot: 65535
