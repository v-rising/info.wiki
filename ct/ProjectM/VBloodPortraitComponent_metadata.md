Type: VBloodPortraitComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: HeadPortrait
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FullBodyPortrait
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HeadCamTranslation
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HeadCamRotationEuler
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x34
		Has Default: False

	Field: HeadUnitTranslation
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HeadUnitRotationEuler
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: HeadUnitScale
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x58
		Has Default: False

	Field: CurrentAnimationTimeHead
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: CurrentClipIndexHead
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: BodyCamTranslation
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: BodyCamRotationEuler
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x78
		Has Default: False

	Field: BodyUnitTranslation
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x84
		Has Default: False

	Field: BodyUnitRotationEuler
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x90
		Has Default: False

	Field: BodyUnitScale
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: CurrentAnimationTimeBody
		Type: System.Single
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: CurrentClipIndexBody
		Type: System.Int32
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: MaskColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: AbilityLayerIndex
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: HybModelIndex
		Type: System.Int32
		Offset in Defining Type: 0xC4
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026DC290
		Ram Offset 0x1826dd490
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
		File Offset 0x026DC370
		Ram Offset 0x1826dd570
		Virtual Method Slot: 65535
