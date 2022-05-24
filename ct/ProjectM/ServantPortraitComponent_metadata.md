Type: ProjectM.Portrait.ServantPortraitComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: NormalPortrait
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x18
		Has Default: False

	Field: VampirePortrait
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NormalUnitPortraitData
		Type: ProjectM.Portrait.UnitPortraitData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: VampireUnitPortraitData
		Type: ProjectM.Portrait.UnitPortraitData
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PortraitEnvironment
		Type: ProjectM.Portrait.PortraitEnvironmentData
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E59C70
		Ram Offset 0x181e5ae70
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
